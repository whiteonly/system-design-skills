# More designs: consumer and commerce products

Designs: video meetings (Zoom), dating (Tinder), communities (Reddit), maps (Google Maps), nearby places (Yelp), flight booking, store builder (Shopify), digital wallet, instant payments (UPI).

These designs were written from general knowledge and the other `sd-*` skills. The source lists offer mostly videos for these problems, and none was watched. Every load figure is an assumption for practice unless a skill or source is named; product facts from memory are marked *recalled*.

Contents: [Video meetings](#design-a-video-meeting-service-like-zoom) · [Tinder](#design-a-dating-app-like-tinder) · [Reddit](#design-a-community-site-like-reddit) · [Google Maps](#design-google-maps) · [Yelp](#design-a-nearby-places-service-like-yelp) · [Flights](#design-a-flight-booking-service) · [Shopify](#design-a-store-builder-like-shopify) · [Wallet](#design-a-digital-wallet) · [UPI](#design-an-instant-payment-system-like-upi)

## Design a video meeting service like Zoom

**The hard part.** Media must arrive within about 200 ms, and what a server sends out grows with the *square* of the meeting if you forward everything. So the design is about choosing what not to send.

**Scope.** Create and join by link, audio, video, screen sharing, chat, recording. Quality: mouth to ear under 200 ms within a region; audio survives when video cannot; join in under 3 s. Sizes: usually 2-10 people, up to 1,000; larger audiences are a webinar (a broadcast; see `video.md`).

**Estimates.** 10M people in meetings at peak, 5 per meeting: 2M meetings. Each sends 1.5 Mbit/s and receives one large picture (1.2) and three small ones (3 x 0.2): 1.8 Mbit/s. Servers send 10M x 1.8 = **18 Tbit/s**: 1,800 machines at 10 Gbit/s each, before spare capacity. Signalling and metadata are tiny beside that. The bill is outgoing bandwidth, and the first saving is to send only what is on the screen.

**Data model.**

```
meetings(meeting_id PK, host_id, starts_at, settings, passcode_hash)
sessions(session_id PK, meeting_id, region, state, started_at)     UNIQUE (meeting_id) WHERE state='LIVE'
session_nodes(session_id, media_node, role)                        -- which servers carry it
participants(session_id, user_id, device_id, node, role, joined_at)     recordings(session_id, object_key, state)
```

**API.** `POST /v1/meetings`; `POST /v1/meetings/{id}/join` -> {token, media node, ICE servers}; then a WebSocket for offers, answers, mute, layout ("I show Ana large, Ben and Cem small"); media over UDP.

**High-level design.**

```
client -> API -> meeting service -> allocator (region, load) -> media node
client <=> signalling (WebSocket)          client <=> media node (SFU) over UDP; TURN over TCP/TLS if UDP is blocked
media node <=> media node in another region: one copy of each needed stream
media node -> recorder -> object storage -> transcode
```

**Deep dives.** (Mechanisms and the topology table: `webrtc.md` in `sd-networking`. Zoom's own approach: `video-pipelines.md` in `sd-case-studies`.)

- *Topology.* Mesh for 2 people. A forwarding server (SFU) for groups: no decoding, little CPU. A mixing server only for telephone dial-in and weak devices.
- *Different receivers.* Senders upload two or three qualities (simulcast) or layers (SVC). The server picks for each receiver from the layout message and the measured bandwidth. In a 1,000-person meeting with one large and eight small pictures, each receives 1.2 + 8 x 0.2 = 2.8 Mbit/s, together 2.8 Gbit/s: that fits one server, where forwarding all would not.
- *Audio.* Forward the three loudest speakers only. When bandwidth drops, reduce video first, then pause it; protect audio with redundancy.
- *Placing a meeting.* Start at the region of the first person who joins, since the host's profile may be wrong. The unique key above stops two first joiners from creating two sessions. When people join from another continent, add a node there and link the two, so the long distance is one managed path instead of many public ones.
- *Recording* is a hidden participant that receives streams and writes chunks. End-to-end encryption excludes it, along with transcription, so it is a mode with stated losses.

**Failures.** Media node dies: clients notice missing packets in 1-2 s, ask signalling for a new node and rejoin with the same token; a freeze of a few seconds. Do not have standby streams running for each meeting. Signalling down: running calls continue, and nobody can join. Region full: place new meetings in the next one. Wi-Fi to mobile: ICE restart, same session. Watch: join success and time, packet loss, freeze ratio, share of relayed calls, egress per participant.

**Follow-ups.** Breakout rooms (new sessions with moved participants), waiting room, live captions, webinar mode, the Monday 9:00 peak (joins, not media, are the spike: 20% of 10M within 2 minutes is 16,700/s).

## Design a dating app like Tinder

**The hard part.** Two people may like each other in the same second, and exactly one match must come out. Second: never show the same person twice, for a user with 10,000 swipes.

**Scope.** Profile with photos, a stack of nearby people who fit both sides' preferences, swipe, match, chat after a match (`messaging-and-email.md`). Quality: next card instantly; match shown to both in about a second; no exact location ever leaves the server.

**Estimates.** 20M daily users x 100 swipes = 2 billion: 23,000/s, peak 70,000/s. At 40 B a swipe: 80 GB a day, 29 TB a year. If 30% are likes: 600M a day. Stacks of 25 cards: 80M requests a day, 930/s. So swipes are the write load, and stacks are the compute load. Swipe history cannot be scanned for each stack.

**Data model.**

```
profiles(user_id PK, birth_date, gender, bio, photo_keys, last_active)     preferences(user_id, min_age, max_age, genders, max_km)
location_index(cell, shard -> user_id, coarse attributes)                  -- search index
pairs(lo, hi, lo_says, hi_says)  PK (lo, hi)                               -- the smaller user ID is lo
matches(lo, hi, created_at)      PK (lo, hi)                               seen(user_id -> filter)
```

**API.** `GET /v1/stack` -> 25 cards, `POST /v1/swipes [{target, choice, client_id}]` in small batches, `GET /v1/matches?cursor=`, WebSocket for a new match.

**High-level design.** `client -> swipe service -> pairs store (partitioned by pair) -> match event -> push, chat`; `client -> stack service -> location index -> filter (preferences both ways, seen, blocked) -> rank -> 25 cards`.

**Deep dive 1: the simultaneous like.** With one row per *direction*, both writers may look for the other's row before it is visible, and the match is lost. Put both opinions in **one row** and let the database order the writers:

```sql
INSERT INTO pairs (lo, hi, lo_says, hi_says) VALUES (:lo, :hi, :lo_choice, :hi_choice)   -- the other side is NULL
ON CONFLICT (lo, hi) DO UPDATE
  SET lo_says = COALESCE(EXCLUDED.lo_says, pairs.lo_says),
      hi_says = COALESCE(EXCLUDED.hi_says, pairs.hi_says)
RETURNING (lo_says = 'LIKE' AND hi_says = 'LIKE') IS TRUE AS matched;
```

Whoever comes second sees `matched`. A repeated swipe may see it again, so insert into `matches` with `ON CONFLICT DO NOTHING` and announce only when a row was inserted, through an outbox. The alternative is a stream partitioned by pair with one consumer per partition: same idea, one serial owner.

**Deep dive 2: not again.** A Bloom filter for 10,000 people at 1% error is 12 KB; for 20M active users 240 GB in a partitioned cache. A false positive hides 1% of candidates that you could have shown, which nobody notices. Rebuild it from the swipe history, and start a new one when it is full.

**Deep dive 3: the stack.** Find cells that cover the search radius, filter, take a few hundred candidates, rank by recent activity, chance of a *mutual* like, and fairness: without a limit on exposure, a few profiles get most of the views. Prepare the next stack while the current one is half used. How Tinder sharded its index by map cells is in `sd-case-studies` (`marketplaces-commerce.md`).

**Deep dive 4: location privacy.** An exact distance to a target from three chosen places gives away a home. Snap positions to a grid *before* computing the distance, and show "about 5 km"; rounding only the displayed number can be worked around by moving slightly.

**Failures.** Pairs store slow: the app keeps swipes in an outbox and sends them later. Index stale: a card of somebody who has left; harmless. Travellers: old and new cell briefly both hold the user, so check the profile's own version. Watch: swipe-to-match delay, empty stacks by area, share of repeated cards, reports per 1,000 users.

**Follow-ups.** "Who likes you" (index pairs by target), undo (only before a match), fake profiles and photo checks, blocking that also covers future stacks, deletion.

## Design a community site like Reddit

**The hard part.** Ranking that changes with every vote, read far more often than it is written, plus comment trees of 20,000 nodes. One popular thread receives votes, comments and views at the same time.

**Scope.** Communities, posts, nested comments, votes, sorted listings (hot, new, top), a home feed from joined communities. Quality: listing under 200 ms; a vote visible to the voter at once and to others in seconds; one vote per person.

**Estimates.** 50M daily users x 40 pages = 2 billion: 23,000 reads/s, peak 70,000/s. Votes: 4 a day each, 200M: 2,300/s, peak 7,000/s. Comments: 20M a day, 231/s, 500 B each: 10 GB a day. Posts: 2M a day, 23/s. Writes are modest; what hurts is that all of them fall on a few hundred hot threads.

**Data model.**

```
posts(post_id PK, community_id, author_id, title, body_ref, created_at, ups, downs, state)
comments(comment_id PK, post_id, parent_id, path, depth, author_id, body, ups, downs, state)     INDEX (post_id, path)
votes(post_id, user_id, value)  PK (post_id, user_id)          -- partition by post; same for comments
listings(community_id, sort -> ordered post IDs with rank)     -- cached, rebuilt from posts
memberships(user_id, community_id)
```

**API.** `GET /v1/c/{name}?sort=hot&cursor=`, `POST /v1/posts`, `POST /v1/posts/{id}/comments`, `PUT /v1/votes/{thing} {value: 1 | 0 | -1}` (a *set*, so a retry is harmless), `GET /v1/posts/{id}/comments?sort=best&cursor=`.

**High-level design.**

```
vote -> API -> vote queue partitioned by post -> worker: vote row + counters -> rank -> listing cache
page -> API -> listing cache -> post cache (many keys at once) -> my own votes -> page
```

**Deep dives.**

- *A rank that needs no refresh.* If the score decays with age, all posts change every second. The formula in Reddit's old open-source code (recalled) avoids it: `log10(max(|s|, 1)) x sign(s) + created_seconds / 45,000`, with s = ups - downs. The time part is fixed at creation, newer posts simply start higher. So a rank changes only on a vote. Reading: 45,000 s is 12.5 h, so a post needs ten times the votes to stand level with one 12.5 hours younger.
- *Comments by "best".* Sorting by average puts a comment with 5 of 5 above one with 90 of 100. Use the lower bound of the Wilson interval (95%): 0.57 for 5 of 5, and 0.83 for 90 of 100.
- *Counting votes.* The worker for the post reads the old value, writes the new one and adds the difference (`new - old`) to the counter in one transaction. Only one worker owns a post, so there is no lost update. A thread with 1,000 votes/s: combine votes for some hundred milliseconds and write the counter once.
- *One lock per listing* becomes the next limit; Reddit's queue once fell behind by hours for this reason and was split by community (case in `sd-case-studies`, `social-feeds.md`).
- *Comment tree.* `path` holds the chain of ancestor IDs, so one index range is one subtree. Load the best 200 with their ancestors, and put "load 340 more" markers with a cursor for the rest. Cache the *structure* (IDs, parents, scores) per post and sort order, and the bodies separately, because scores change and texts rarely do.
- *Home feed.* Merge at read time: the best 100 from each of 50 communities is 5,000 entries already in cache. There is no fan-out on write, since a community may have 30M members.

**Failures.** Cache of a hot thread lost: one request rebuilds, the others wait or get the old copy. Vote queue behind: pages work and scores are old; show the user's own vote from the vote store. Database replica late: a new comment seems to vanish, so add the author's own recent comment on the client. Watch: vote queue age, listing age, hottest partition, cache hits.

**Abuse.** Vote manipulation is part of the core: weigh votes by account age and behaviour, silently ignore suspicious ones, and blur displayed counts. **Follow-ups.** Moderation tools (removal is a state, not a delete), search, deleted parents ("[deleted]" keeps the tree), awards, live threads (`live-interaction.md`).

## Design Google Maps

The mechanisms are in `sd-search-geo-bigdata` (`maps-and-routing.md`): tiles, geocoding, routing algorithms, ETA. This is the shape of the interview answer.

**The hard part.** Choose one: routing on a graph of hundreds of millions of roads with weights that change every minute. Map display is a CDN problem and can be answered in three sentences.

**Scope.** Show the map, search an address, route with ETA, navigate with traffic. Out: Street View, reviews (that is Yelp, below), public transport.

**Estimates.**

| Flow | Sum | Decides |
|---|---|---|
| Tiles | 100M sessions x 30 tiles x 30 KB = 90 TB a day, 8.3 Gbit/s average | Static files on a CDN |
| Positions | 10M navigating, a batch every 15 s = 667,000 requests/s | A partitioned log, no database per ping |
| New routes | 200M a day = 2,300/s, peak 7,000/s; at 10 ms CPU 70 cores | Easy *after* precomputation |
| ETA refresh | 10M navigating, every 2 min = 83,000/s | More than ten times the route load: re-time the *existing* route, do not search again |
| Graph | 500M directed edges x 40 B = 20 GB | Fits in memory: copy the graph, do not shard one query |

**Data model.** `edges(edge_id, from, to, length, class, turn rules)`, `edge_speed(edge_id, minute -> speed)` and `edge_profile(edge_id, weekday, quarter hour -> usual speed)`, tiles as `version/z/x/y` objects, `places(place_id, names, point)`.

**API.** `GET /tiles/{version}/{z}/{x}/{y}`, `GET /v1/geocode?q=&near=`, `POST /v1/routes {origin, destination, mode, depart_at}` -> routes with geometry, steps, ETA; `POST /v1/positions` (batch); `POST /v1/routes/{id}/eta`.

**High-level design.**

```
map sources -> build -> vector tiles -> object store -> CDN -> client
phone positions -> log -> map matching -> speed per road and minute -> new weights -> routing servers
request -> geocoder -> routing servers (region in memory) -> ETA correction -> 3 alternatives -> client steers locally
```

**Deep dives.**

- *Why not Dijkstra.* A cross-country search visits most of the graph and takes seconds. Cut the graph into cells once, and precompute the best times between the border points of each cell. A query searches in detail only near start and end and jumps across the cells between. When traffic changes, only the affected cells are computed again, in seconds. (Customisable route planning; contraction hierarchies answer faster but dislike changing weights.)
- *Traffic from phones.* Noisy points must be matched to a road before they count. Require several different devices per road and minute, for quality and for privacy; otherwise use the profile.
- *ETA* uses the speed expected *when you arrive* at each road, not the speed now.
- *Navigation* runs on the phone from the downloaded route, so a tunnel does no harm. The server helps with new traffic only. Do not send everybody to the same side street.
- *Closed road.* A small overlay of closures is applied at query time, since it cannot wait for the next build.

**Failures.** Traffic pipeline stops: weights fall back to profiles after some minutes, and the display says so. Routing server restarts: loading 20 GB takes time, so keep spares and roll slowly. Bad map build: tiles and graph carry a version, so return to the last one. Watch: ETA error by region and hour, reroute rate, age of traffic, no-route rate.

**Follow-ups.** Offline areas (download tiles and the routing cells), several stops, tolls and avoid options, transit (a different algorithm on timetables), privacy of location history.

## Design a nearby places service like Yelp

**The hard part.** Not the spatial index, which is small. It is answering "open now, sushi, good, near me" in one query when city centres hold 10,000 places in a square kilometre and the countryside has one in 50.

**Scope.** Search by place and category, place page, reviews with photos, owners edit. Quality: search under 200 ms; a new review visible to its author at once, to others in a minute; edited opening hours within minutes.

**Estimates.** 100M daily users x 5 searches: 5,800/s, peak 17,000/s. 200M places: as `(cell, id)` pairs at 24 B, 4.8 GB, so the whole index fits in one machine's memory. Copy it for load; do not shard it. Reviews: 2M a day, 23/s. Reads against writes: 250 to 1. Place details at 2 KB: 400 GB, and photos in object storage behind a CDN.

**Data model.**

```
places(place_id PK, name, lat, lng, cell, categories[], price, hours, time_zone, rating_sum, rating_count, version)
reviews(review_id PK, place_id, user_id, stars, text, state, created_at)     UNIQUE (place_id, user_id)
search index: cell, categories, name tokens, price, rating, open intervals
```

**API.** `GET /v1/search?lat=&lng=&radius=&q=&open_now=&sort=&cursor=`, `GET /v1/places/{id}`, `PUT /v1/places/{id}/reviews/mine`, `POST /v1/photos/uploads` (signed URL).

**High-level design.** Two services: *search* (read only, index copies) and *places and reviews* (relational primary). Changes flow from the database through a change stream to the index. A result is a list of IDs filled from a place cache.

**Deep dives.** (Geohash, S2, quadtree and R-tree: `geospatial-indexing.md`.)

- *Density.* A fixed cell size returns 10,000 candidates in Manhattan and none in Nevada. Index each place at several cell levels. Start with the level that fits the radius; without a radius, start small and widen in rings until there are enough results. Stop by distance only when the next ring cannot contain anything nearer.
- *Cell borders.* The best result may be 20 m away in the next cell. Cover the circle with cells, then test the true distance.
- *Filters together.* Intersect the short list first: "sushi in this cell" before "open now". A search engine with geo filters does that and also handles names and spelling; choose it over a self-made grid as soon as text matters.
- *Open now.* Store opening times as weekly intervals in the place's local time, split at midnight, plus exceptions for holidays. Evaluate with the place's time zone at query time. A stored `is_open` flag would need 200M updates a day.
- *Rating.* Store sum and count, changed in the transaction that writes the review: an edit adds the difference. Sort by a value pulled toward the mean, `(20 x 3.7 + sum) / (20 + count)`: two reviews of 5.0 give 3.82, while 200 reviews averaging 4.5 give 4.43. Otherwise places with one friend's review win.
- *Cache.* Coordinates never repeat, so cache by cell, category and filters; compute distances from the exact position afterwards.

**Failures.** Index behind: a closed place still appears, so the place page reads the primary's data. Index broken: rebuild from the database beside the old one, then switch. One region down: any copy of the 4.8 GB index can answer. Watch: searches with no result by area, index delay, p95 by density, reviews held for checking.

**Follow-ups.** Fake reviews (state `HELD`, checks on device, timing and wording), personal ranking, duplicate places (match by name, phone, distance), search along a route, reservations (`commerce-and-money.md`).

## Design a flight booking service

**The hard part.** You sell something that others own. Price and seats live in airline systems, change by the minute, and answer slowly. The customer pays *you*, and the ticket may fail after that.

**Scope.** An agency such as Expedia: search flights from many suppliers, check the price, book for named passengers, pay, issue tickets, cancel. Quality: first results in 2 s, more until 8 s; no charge without a ticket or an automatic refund; the price shown is honest. Ask whether you are the agency or the *airline*; the airline's inventory is deep dive 4.

**Estimates.** 20M searches a day: 231/s, peak 1,000/s; each asks 10 suppliers: 2,300 calls/s, peak 10,000/s, open for 2-5 s. Bookings: one per 500 searches = 40,000 a day, **0.5/s**. So search is a caching and fan-out problem, and booking is a tiny, careful state machine. Results explode: 50 outward x 50 return flights are 2,500 trips, and with 3 fares each way 22,500, so rank and cut on the server.

**Data model.**

```
offers(offer_id, search_id, supplier, segments, fare_rules, price, expires_at)          -- cache, minutes
bookings(booking_id PK, user_id, state, total, currency, idempotency_key UNIQUE, version)
booking_items(booking_id, supplier, supplier_ref, segments, state, ticket_numbers, hold_expires)
passengers(booking_id, name_as_in_passport, birth_date, document_ref encrypted)
payments(booking_id, auth_ref, state)
```

**API.** `POST /v1/searches` -> ID, then results as a stream; `POST /v1/offers/{id}/price` (live check); `POST /v1/bookings {offer_id, passengers, expected_total}` with an idempotency key -> 202; `GET /v1/bookings/{id}`; `POST /v1/bookings/{id}/cancel`.

**High-level design.**

```
search -> cache -> fan-out to supplier adapters (own limits, time-outs, breakers) -> merge -> rank -> stream
book -> re-price -> hold seats at supplier -> authorise card -> issue ticket -> capture -> confirm
                    each step: state + outbox in one transaction; a worker drives and resumes it
```

**Deep dives.**

1. *Old prices.* Cache by route, dates and cabin for a few minutes, shorter when departure is near. Always ask the supplier again before payment. If the price differs from `expected_total`, return 409 with the new price and let the user decide.
2. *Order of steps.* Hold, then authorise, then ticket, then capture. If ticketing fails, void the authorisation; no money has moved. Capturing first turns each supplier error into a refund case.
3. *Unknown result.* The ticket call times out. Do not call again blindly: two tickets for one person cost real money. Look the booking up by your own reference, retry only when the supplier says that it has none, and after some minutes hand it to an agent. The user sees "confirming", not "failed".
4. *Airline inventory.* A plane of 180 seats is sold in nested fare classes: at most 40 at the lowest fare K, at most 100 in K and M together, 180 in all. With 20 K, 50 M and 30 Y sold, K has min(40 - 20, 100 - 70, 180 - 100) = 20 left, M has min(30, 80) = 30, Y has 80. Check and count in one transaction per flight and date. For connections, reserve all legs or none, always in the same order.
5. *Two suppliers in one trip.* Outward ticketed, return refused: there is no transaction across airlines. Hold both before ticketing either, ticket the riskier one first, and use the free cancellation period where one applies. Otherwise tell the customer openly that these are two contracts.

**Failures.** Supplier slow: show the others at 2 s, open the breaker, never wait for the last. Payment provider down: keep the hold and retry until `hold_expires`. Schedule change by the airline weeks later: suppliers send messages, so match, notify, offer alternatives. That is most of the real support work. Watch: price-change rate at checkout, ticketing failures by supplier, bookings in an unknown state by age, look-to-book ratio.

**Follow-ups.** Seat choice, price alerts (search again from cached results), multi-city, loyalty points, group bookings, passport data (encrypt, delete after the trip). Time: departures in local time with zone, "+1 day" arrivals.

## Design a store builder like Shopify

**The hard part.** Two million shops share one system, and any one of them may have a flash sale without telling you. Isolation decides everything: of data, of load, and of the merchant's own code.

**Scope.** Merchant creates a shop, adds products and a theme, connects a domain, sells; apps from other developers. Quality: storefront under 200 ms and 99.99%; checkout never oversells; one shop's sale or mistake does not touch others. Cart, stock and checkout as such are in `commerce-and-money.md`.

**Estimates.** 2M shops, 10 billion storefront requests a day: 116,000/s, peak 580,000/s. At 90% from the edge cache, 58,000/s reach servers. Orders: 10M a day, 116/s, and 2,300/s on a sale day. One celebrity shop: 100,000 checkouts in a minute, 1,700/s, **three quarters of the whole platform's sale-day peak on one shard**. Data: 50 MB a shop makes 100 TB; at 10,000 shops a cell that is 200 cells of 500 GB each.

**Data model.** Every table starts with the tenant: `shops(shop_id, plan, cell_id, state)`, `domains(host PK -> shop_id, certificate)`, `products(shop_id, product_id, ...)`, `inventory(shop_id, sku, location, on_hand, reserved)`, `orders(shop_id, order_id, ...)`, `themes(shop_id, version, files)`, `app_installs(shop_id, app_id, scopes, token_hash)`. The primary key is `(shop_id, ...)`: it keeps a shop's rows together and makes a query without a shop stand out.

**API.** Storefront by host name; admin `POST /v1/products` and similar with the shop taken *from the token*; signed webhooks to apps.

**High-level design.**

```
shopper -> edge (cache, TLS for 2M+ domains) -> router: host -> shop -> cell -> stateless web pool -> cell's database, cache, queue
merchant / apps -> admin API (limits per app and shop) -> same cell -> change stream -> search, webhooks, analytics
```

**Deep dives.** (Shopify's real pods and flash sales: `marketplaces-commerce.md` in `sd-case-studies`; the pattern: `cells.md` in `sd-architecture-microservices`.)

- *Cells.* A cell holds the complete state for its shops: database, cache, queue. One shared Redis for all cells brings back the single failure. Web servers may be shared, so a sale can borrow the whole fleet, with limits per shop.
- *Moving a shop.* The directory `shop -> cell` makes it possible: copy, follow the change log, block writes for some seconds, switch the directory, check counts, delete later. Use it to give big merchants a cell of their own *before* the sale.
- *Flash sale.* Product pages from the edge; a waiting room in front of checkout per shop; stock by conditional update, split in buckets for a single hot item. 1,700 checkouts/s on one cell is the number to load test.
- *Merchant code.* Themes are templates in a language that can only read given data and has limits on time, loops and output. Real code runs on the app developer's servers or in a sandbox. It must never run inside your own process.
- *Tenant leaks* are the worst bug. Take `shop_id` from the session, add it in the data layer rather than in each query, use row-level security as a second barrier, include it in each cache key, and test with two shops.
- *Domains.* Merchants point DNS at you; prove control, obtain and renew certificates automatically, and spread issuing over time because of the authority's limits.
- *Webhooks.* 10M orders x 5 apps = 50M deliveries a day, 580/s. One queue per app endpoint, so a dead app delays only itself.

**Failures.** One cell down: 0.5% of shops, restored from its standby. Directory down: routers keep a local copy, which rarely changes. Payment provider down: accept orders as pending, or offer another. Bad release: roll out by cell. Watch: checkout success per *shop* (an average hides one dead shop), top shops by load, cell balance, webhook age.

**Follow-ups.** Several stock locations, taxes and currencies, headless storefront API, fraud, bulk imports (low-priority queue), billing of merchants.

## Design a digital wallet

**The hard part.** Moving value between two balances exactly once, when they may be in different shards. And your numbers must equal real money in a bank.

**Scope.** Top up from a card or bank, send to a person, pay a merchant, withdraw, history. Quality: no lost or invented money; transfer under 1 s; balances never negative; every cent traceable. Say early that holding customers' money needs a licence or a partner bank.

**Estimates.** 50M users, 20M movements a day: 231/s, peak 2,300/s. Two entries each: 40M rows x 200 B = 8 GB a day, 2.9 TB a year. One strong relational primary carries the peak, and partitions by month carry the history. Do not shard on day one: with 16 shards by user, 15 of 16 transfers (94%) would cross shards.

**Data model.**

```
accounts(account_id PK, owner_id, type, currency, status)        -- user, merchant, fees, in_transit, bank
balances(account_id PK, available BIGINT CHECK (available >= 0), held BIGINT)       -- user accounts
transfers(transfer_id PK, sender_id, idempotency_key, request_hash, state, amount, created_at)   UNIQUE (sender_id, idempotency_key)
entries(entry_id, transfer_id, account_id, amount_signed, created_at)               -- append-only; sums to 0 per transfer
limits(owner_id, period, used)
```

**API.** `POST /v1/transfers {to, amount_minor, currency}` with an idempotency key, `POST /v1/topups`, `POST /v1/withdrawals`, `GET /v1/balance`, `GET /v1/entries?cursor=`. The sender comes from the session.

**High-level design.** `app -> API -> limits and risk -> ledger service (one database, short transactions) -> outbox -> notifications, analytics`; `payment provider and bank <-> top-up and withdrawal workers`; `daily files -> reconciliation`.

**Deep dive 1: transfer in one database.**

```sql
BEGIN;
INSERT INTO transfers (...) VALUES (...) ON CONFLICT (sender_id, idempotency_key) DO NOTHING;
-- 0 rows: a repeat. ROLLBACK; same request_hash -> stored result, other hash -> 422
SELECT 1 FROM balances WHERE account_id IN (:a, :b) ORDER BY account_id FOR UPDATE;   -- same order for all: no deadlock
UPDATE balances SET available = available - :amt WHERE account_id = :a AND available >= :amt;   -- 0 rows: ROLLBACK, too little money
UPDATE balances SET available = available + :amt WHERE account_id = :b;
INSERT INTO entries VALUES (..., :a, -:amt, ...), (..., :b, :amt, ...);
COMMIT;
```

The balance row is a cached sum of entries. A job compares them all the time, and any difference stops payouts for that account.

**Deep dive 2: across shards.** Two local transactions with an account in between. Shard A: debit the sender, credit `in_transit`, write an outbox event. Shard B: debit `in_transit`, credit the receiver, with `transfer_id` as a unique key so that a repeated event credits once. If B refuses (account closed), a new transfer in the other direction returns the money. The sum over all `in_transit` accounts must go back to zero, and its age is the alarm. A crash delays the money but does not lose it.

**Deep dive 3: money from outside.** A card top-up can be reversed weeks later, after the balance was spent. So: limits for new users, a waiting time before withdrawal, a separate account for what the user then owes. For a withdrawal, first move the amount to `held`, send with your own reference, and on a timeout ask for the status. Release the hold only on a definite "no".

**Deep dive 4: a merchant with 1,000 payments a second** is one hot row. Credits need no floor check, so insert entries only and add them up each second, or use sub-accounts. Debits stay strict. (`ledger.md` in `sd-payments-fintech`.)

**Failures.** Primary fails over: a synchronous standby, or acknowledged transfers may vanish. Notification lost: harmless, history is the truth. Provider file missing: do not guess, hold the reconciliation open. Fraud on an account: freeze (`status`), keep the entries. Watch: sum of all entries (must be 0), in-transit age, customers' total against money in the bank, idempotency conflicts, unknown withdrawals by age.

**Follow-ups.** Promotional balance (its own account with expiry), several currencies (`wallets-qr-fx.md`), QR payments, family accounts, statements, request money, limits by verification level.

## Design an instant payment system like UPI

**The hard part.** One payment is a conversation among four organisations, any of which may go silent after money has moved. There is no common transaction, so the design is a state machine for doubt.

**Scope.** You build the central *switch*: resolve an alias such as `ana@bank`, move money from any bank to any bank in seconds at any hour, report status, settle between banks, reconcile. Out: the apps, and the banks' own ledgers. The roles, the flow and India-specific rules are in `sd-payments-fintech` (`bank-rails.md`).

**Estimates.** That file cites more than 18.6 billion UPI payments in May 2025: 6,900/s on average over the month. Assume a peak of 3 times: 21,000/s. Each payment makes at least four request-and-answer legs through the switch (resolve, debit, credit, result), 8 messages: 168,000/s at peak. At 3 s each, 63,000 payments are open. If a bank with 20% of the traffic slows down to 30 s, its 4,200/s alone hold 126,000 more. Storage: 600M payments a day x 2 KB = 1.2 TB a day. Availability: four parties at 99.9% each give 99.6%, so most failures will not be yours, and you must be able to show whose they were.

**Data model.**

```
aliases(alias PK, provider_id, status)                    -- the provider maps it to an account
participants(bank_id, endpoints, certificates, limits, health)
payments(payment_id PK, payer_bank, payee_bank, amount, state, version, created_at, deadline)
legs(payment_id, leg, attempt, sent_at, answered_at, response_code)         -- evidence for disputes
settlement_positions(cycle_id, bank_id, net_amount)
```

`payment_id` comes from the payer's provider, is unique for ever, and travels in every message. Each bank uses it to remove duplicates.

**API.** `Pay(payment_id, payer, payee_alias, amount, encrypted_credential)` -> accepted; `Debit`, `Credit`, `Reverse` toward banks; `Status(payment_id)`; a signed result to both providers.

**High-level design.**

```
payer app -> payer provider -> SWITCH -> payee provider (resolve alias)
                                 |-> payer's bank: debit (checks the PIN)
                                 |-> payee's bank: credit
                                 |-> result to both providers;   log -> clearing -> settlement at the central bank
```

**Deep dive 1: states.** `RECEIVED -> RESOLVED -> DEBIT_SENT -> DEBITED -> CREDIT_SENT -> COMPLETED`; side exits `DECLINED`, `REVERSED` and `PENDING`. Write the state before sending each message. What silence means depends on where it falls:

| No answer from | Is the money gone? | Action |
|---|---|---|
| Payee provider (resolve) | No | Fail; the user may try again |
| Payer's bank (debit) | Unknown | Ask for the status; if none comes, send a reversal, which the bank must accept even when it never saw the debit, and which must block that debit if it arrives late |
| Payee's bank (credit) | Has left the payer; arrival unknown | `PENDING`. *Never* reverse the debit on your own: the credit may have worked, and the money would exist twice |
| Payer's provider (result) | Settled | It asks for the status later |

Doubt on the credit side is resolved by status questions, then by the banks' daily files, within a deadline set by rule.

**Deep dive 2: isolate slow banks.** Separate connection pools and a limit on open payments per bank. Above the limit, decline *before the debit*, with a clear "bank not available". A payment refused at once is better than one in doubt. Publish each bank's health, so apps can warn before the PIN is typed.

**Deep dive 3: status storms.** If 1% of 21,000/s end in doubt and each app asks every second for 5 minutes, that is 210 x 300 = 63,000 questions/s, three times the payments. Set a first delay, growing gaps and a maximum count; push results instead; answer from a read copy, separate from the payment path.

**Deep dive 4: settlement.** Users see money at once; banks settle net, several times a day. A owes B 100, B owes A 70, A owes C 20: gross 190, net A -50, B +30, C +20, and only 50 moves. The receiving bank has given credit in the meantime, so each bank has a cap on its net debt, backed by a deposit. Close a cycle by a number stamped on the payment, not by the clock of a server.

**Deep dive 5: two sites.** Partition by `payment_id` and give each payment one home site. Replicate each state change synchronously to a second site nearby. During a failover, the new home asks both banks about payments in progress instead of assuming.

**Failures.** Switch node lost: another continues from the stored state, and repeated messages carry the same ID. Bank sends the same answer twice: compare-and-set on `version`. Bank's file differs from yours: the entry goes to dispute with the `legs` rows as proof. Watch: success rate per bank *and leg*, payments in doubt by age, open payments per bank, net debt against the cap.

**Follow-ups.** Collect requests (a favourite of fraudsters, so limit them), recurring mandates, small payments without a PIN from a prepaid balance, payee name check before paying, risk score within a budget of 100 ms, links with other countries' systems.
