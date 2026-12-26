# Location

Designs: ride hailing (Uber), food delivery (DoorDash), item finding (AirTags), street-view blurring. Spatial index theory lives in `sd-search-geo-bigdata`.

## Design a ride-hailing service like Uber

**Scope.** Rider sees nearby cars with price and ETA, requests a ride, follows the driver. Driver accepts or declines, starts and ends the trip. Extended: rating, payment, surge pricing. Quality: match in under 10 s; one driver never has two active trips; the trip record is durable; a failure in one city stays there.

**Estimates.** 100M daily app users, 10M trips a day (116/s, peak about 600/s). 1M drivers online, one ping every 4 s: 250k location writes/s, 25 MB/s at 100 B. Live positions: 100 MB. Ping history: 2.2 TB a day. A trip row of 2 KB: 20 GB a day. The dominant load is pings; the hardest correctness problem is matching.

**Data model.**

```
driver_live(driver_id -> lat, lng, heading, cell, status, version, updated_at)    -- memory, by city
cell_index(cell -> set of driver_id)                                              -- memory
trips(trip_id PK, rider_id, driver_id NULL, state, pickup, dropoff, quote_id, version, times...)
offers(offer_id, trip_id, driver_id, expires_at, state)
quotes(quote_id, price, surge, expires_at)
location_log -> stream -> object storage
```

Trips need transactions: use a relational store partitioned by city or region. Live positions need speed and may be lost: a restarted node refills within 4 s.

**API.**

```
WS  driver -> {lat, lng, heading, ts, seq}        WS server -> offer, trip updates
POST /v1/quotes {pickup, dropoff}                  -> {quote_id, price, eta, expires_at}
POST /v1/trips  {quote_id, payment_method}  Idempotency-Key   -> 201 {trip_id, state: MATCHING}
POST /v1/offers/{id}/accept | /decline
POST /v1/trips/{id}/start | /complete | /cancel
```

**High-level design.**

```
driver app <=> gateway -> location service (by city) -> live index (memory) + stream
rider app  -> quote service (routing ETA, pricing)
           -> trip service -> dispatch service -> candidates -> ETA -> score -> offer -> driver
trip events -> notifications, payment, ratings, analytics
```

**Deep dive 1: finding nearby drivers.** A range query on `lat BETWEEN` and `lng BETWEEN` can use an index on only one dimension well, so it reads a whole strip of the planet.

| Index | Strength | Weakness |
|---|---|---|
| Geohash prefix | Any ordered store works | Neighbours across a cell edge share no prefix: query the cell and its 8 neighbours; cell width shrinks toward the poles |
| Quadtree | Cells adapt to density | Rebalancing under 250k updates/s; awkward to distribute |
| Hilbert curve order | One sortable number per point; keeps neighbours together better than geohash order | Near in space can still be far on the line, so a plus-or-minus range is wrong |
| H3 hexagons, S2 cells | Even neighbour distance (H3), exact hierarchy (S2) | A library to adopt |
| PostGIS R-tree | Exact shapes and distance | Heavy for constantly moving points |

The Hilbert trap in numbers, from [a course example](https://interviewready.io/learn/system-design-course/location_based_databases/location_representation): seen from position 29, positions 18 and 40 are both 11 steps away along the curve, yet one is next door and the other far off. So compute which curve *ranges* cover the search circle, scan those, and filter by true distance. S2 works this way. For a quadtree, split a node only when it holds more than a set number of points, and set a maximum depth, or one dense city makes a very deep branch.

For moving drivers use a grid hash: `cell -> set`. A ping changes the index only when the car crosses a cell border. With cells around 1 km and city speeds of 30 km/h, that is about every 2 minutes, so 250k pings/s cause roughly 8k index moves/s. Search the rider's cell, then rings outward until there are enough candidates. Then rank by *road ETA*, not straight-line distance: a driver across a river is close and useless.

> Source corrections: geohash neighbours must include the adjacent cells, not just a prefix match. In a bounding-box query, R must be converted from metres to degrees separately for each axis, because a degree of longitude shrinks with the cosine of the latitude. Straight-line (Euclidean) distance on raw latitude and longitude is wrong for the same reason; use the haversine formula. A single mutex around matching would serialise a whole city; use the conditional update below.

**Deep dive 2: matching without double booking.** An offer reserves the driver for about 15 s with a conditional write.

```sql
UPDATE drivers SET state='OFFERED', offer_id=:offer, state_until=now()+interval '15 seconds', version=version+1
WHERE driver_id=:d AND (state='AVAILABLE' OR (state='OFFERED' AND state_until < now()));
-- 1 row: send the offer.  0 rows: someone else won, take the next candidate.

-- on accept, in one transaction:
UPDATE trips   SET state='ACCEPTED', driver_id=:d WHERE trip_id=:t AND state='MATCHING';
UPDATE drivers SET state='ON_TRIP'                WHERE driver_id=:d AND offer_id=:offer AND state='OFFERED';
-- both must change exactly 1 row, else roll back
```

Offer one driver at a time (fair, slower) or a few at once and take the first acceptance (faster, annoys drivers who lose). Larger marketplaces *batch*: collect requests and drivers for 2-5 s in an area and solve an assignment that minimises total pickup time. Partition dispatch by city or cell group, with one owner per partition, so most conflicts disappear before the database.

**Deep dive 3: trip state machine.** `MATCHING -> ACCEPTED -> ARRIVED -> IN_PROGRESS -> COMPLETED`, plus `CANCELLED` from the first three and `NO_DRIVER` from the first. Each change is a compare-and-set on state, and writes an outbox event in the same transaction. The driver's phone must finish a trip offline and sync it later.

**Deep dive 4: ETA and price.** ETA = shortest path on a road graph with live speeds from the pings, using contraction hierarchies or a similar precomputation, then a model for the correction. Surge: per cell, compare open requests with free drivers over a few minutes, smooth across neighbouring cells and time, cap it, and lock the shown price in the quote for a few minutes.

**Live tracking.** Push the driver position to one rider: 10M trips x 20 min / 1,440 min is 139k active trips on average, perhaps 400k at peak, so about 100k messages/s through the gateway at one every 4 s. Interpolate on the client.

**Bottlenecks and failures.**

| Failure | Effect | Response |
|---|---|---|
| Location node lost | Drivers in some cells vanish for seconds | Replica, or refill from the next pings |
| Stadium exit | One cell gets thousands of requests | Smaller cells; batch matching; pickup zones; surge |
| Routing down | No ETAs | Straight-line distance x a city factor |
| Payment down | Trip cannot be charged | Complete the trip; charge asynchronously with retries |
| Region down | A city cannot dispatch | Cities assigned to regions; fail over by city; apps hold trip state |

Watch: ping age p99, time to match, offer acceptance, cancel rate, ETA error, by city. **Follow-ups.** Shared rides (insert a stop if the detour is below a limit), scheduled rides, fraud such as fake GPS, driver payouts, airports with queues. [How Uber scales its market platform](http://highscalability.com/blog/2015/9/14/how-uber-scales-their-real-time-market-platform.html).

## Design a food delivery service like DoorDash

Three sides instead of two (eater, restaurant, courier) and a kitchen whose timing you do not control.

**Scope.** Browse open restaurants that deliver to me, order and pay, restaurant accepts, courier picks up and delivers, live tracking. **Estimates.** 5M orders a day, most within 4 hours of meals: average 58/s, peak about 5M x 0.6 / 14,400 s = 208/s. Browsing at 50 views per order: 250M a day, 2,900/s average, 10k/s peak. 300k couriers at 5 s: 60k pings/s.

**Data model.** `restaurants(id, location, delivery_zone polygon, hours, prep_model)`, `menus(restaurant_id, version, items json)`, `orders(order_id, state, items snapshot, totals, promised_at)`, `deliveries(delivery_id, order_ids[], courier_id, stops[])`. Snapshot item names and prices in the order, since menus change.

**API.** `GET /v1/restaurants?lat=&lng=&q=`, `GET /v1/restaurants/{id}/menu`, `POST /v1/orders` with an idempotency key and the expected total (409 if the price changed), WebSocket tracking.

**High-level design.** Discovery service (search index plus geo filter, cached by cell), order service (state machine), restaurant gateway (tablet or point-of-sale integration), dispatch, payment, notifications. An event log links them.

**Deep dives.**

- *Who delivers here?* Precompute the zones: map each restaurant's polygon to grid cells, then `cell -> restaurant IDs`. A query is a key lookup followed by an exact point-in-polygon test for border cells.
- *When to send the courier.* Dispatch at `ready_time - travel_time`. Predict preparation time per restaurant, basket and hour. Too early wastes courier minutes; too late gives cold food. Re-plan when the kitchen slips.
- *Batching.* One courier takes two orders from close restaurants if neither promise breaks: a vehicle-routing problem, solved with heuristics every few seconds per zone.
- *Order saga.* Authorise the card, get restaurant acceptance, capture on pickup or delivery. Each step has a compensation: a rejection voids the authorisation. (`sd-consistency-transactions`)
- *Overload.* When a zone has too few couriers, lengthen promised times, shrink the radius, then pause restaurants, in that order.

**Bottlenecks.** Meal peaks, flaky restaurant tablets (time out after a few minutes and call by phone), menu sync. Watch: late rate, courier wait at the restaurant, rejection rate, missing-item refunds. **Follow-ups.** Group orders, grocery with substitutions, promotions, proof of delivery. DoorDash and Uber publish on [their](https://doordash.engineering/) [blogs](https://eng.uber.com/).

## Design an item tracker like AirTags

**Scope.** Find an item with no GPS and no cellular radio, over a crowd of phones. Requirements that decide the design: the operator must not learn where items are, finders stay anonymous, the owner is the only reader, and the tag cannot be used to stalk people. A year on a coin cell.

**Estimates.** 100M tags, each away from its owner 30% of the time, seen every 15 min when in a populated area: 30M x 96 = 2.9 billion reports a day, 33k/s. At 200 B: 580 GB a day; kept 7 days: 4 TB. Small data and heavy cryptography.

**How it works.**

1. *Pairing.* The tag and the owner's phone share a secret, from which both derive the same sequence of key pairs.
2. *Beacon.* The tag sends a Bluetooth Low Energy advert with the current *public* key. The key rotates (about every 15 min near the owner, daily when separated, as reported by published analyses; check current docs), so an observer cannot link sightings over time.
3. *Finder.* A stranger's phone hears the advert, takes its own GPS position, encrypts it to that public key, and uploads it under the hash of the key. The finder's identity is not attached.
4. *Owner.* The phone recomputes the recent public keys, asks the server for reports by hash, downloads ciphertext, and decrypts locally.
5. *Close range.* Ultra-wideband measures distance and direction within roughly 10 m; the speaker helps too.

**Data model.** `reports(key_hash, ts, ciphertext)` with a TTL, partitioned by `key_hash`. The server cannot join two hashes to one tag. **API.** `POST /reports` (batched by finders), `POST /reports/query {key_hashes[]}`.

**High-level design.** Finder phones batch uploads to a stateless ingest tier and a key-value store. Owner queries are multi-gets: 7 days of 15-min keys is 672 hashes. Pad and batch queries so that traffic patterns say less.

**Deep dives.** *Stalking defence*: a phone that sees the same unknown separated tag moving with it over time warns its user; the tag also makes a sound after a random delay away from the owner. This needs the identifier to stay stable for a while, which conflicts with unlinkability, hence the slower rotation when separated. Apple and Google agreed on a common cross-platform alert format. *Fake reports*: anybody can encrypt to a public key, so locations are hints. *Battery*: advertising every 2 s at microamps, never listening for long.

**Bottlenecks and limits.** Sparse areas have no finders; a report shows where the finder was, tens of metres off; popular places produce duplicate reports (drop at the finder with a cooldown). **Follow-ups.** Sharing an item with family (share the key material, and rotate it on removal), lost mode with an NFC page, law-enforcement requests (the server holds ciphertext only).

> Source note: "securely relays the location to iCloud" is right but skips the point worth making in an interview, which is that the report is encrypted to the owner, so the relay cannot read it.

## Design face and licence-plate blurring for street imagery

**Scope.** Blur every face and plate in street-level images before publication; let the public ask for more blurring. A miss is a privacy breach and a false blur is cosmetic, so favour recall. Offline processing within days is fine.

**Estimates.** 10M panoramas a day x 8 crops = 80M crops, 926/s. At 50 ms of GPU time each: 46 GPUs busy, about 70 with headroom. Storage: 10M x 10 MB = 100 TB a day raw. A backfill of 10 billion panoramas at the same rate takes 1,000 days, so a better model needs either far more GPUs or prioritised reprocessing.

**Data model.** `images(image_id, raw_key, published_key, captured_at, location, model_version, state)`, `detections(image_id, box, class, score, model_version)`, `requests(request_id, image_id, region, status)`. **API.** Internal: `POST /process`. Public: `GET /pano/{id}/{zoom}/{x}/{y}` for tiles, `POST /pano/{id}/blur-requests`.

**High-level design.**

```
training: labelled boxes -> clean, augment (night, angle, region) -> train detector -> evaluate -> registry
blurring: raw store (restricted) -> queue -> crop + detect at several scales -> merge boxes -> blur -> tiles -> public store
serving:  client -> edge -> public tiles
```

**Deep dives.**

- *Detector choice.* Two-stage detectors have been stronger on small objects; one-stage detectors are faster. Since the job is offline and plates are small, take accuracy, and run overlapping high-resolution crops with non-maximum suppression across the seams.
- *Threshold.* Set it by the target recall (say 99%+ on a stratified test set), then accept the resulting false blurs. Report recall by region, lighting and skin tone, not only on average.
- *Irreversible blur.* Light Gaussian blur or pixelation can be partly reversed for structured text like plates. Fill or downsample strongly, add noise, and re-encode so that no original pixels remain in the published file or its thumbnails.
- *Temporal consistency.* Consecutive frames see the same car. If one frame detects a plate, project the box to its neighbours.
- *Raw access.* The originals are the sensitive asset: separate account, short retention, audited access.

**Bottlenecks and failures.** GPU queue age, a silent model regression (canary on a fixed labelled set before rollout; keep `model_version` per image for targeted reprocessing), purge delay after a public request (publish under new keys and invalidate the edge). **Follow-ups.** Active learning from user requests, on-device blurring in the capture car, video. More on the learning side in `sd-ml-systems`.
