# Live interaction: comments, presence, counters

Designs: live comments on a video, online status (presence), a distributed counter for viewers, likes and unread badges. All three are small events that must reach many open connections, so they share one delivery platform. Build that once.

Contents: [Shared platform](#the-shared-real-time-platform) · [Live comments](#design-live-comments) · [Presence](#design-a-presence-platform) · [Distributed counter](#design-a-distributed-counter)

## The shared real-time platform

```
viewer <== SSE or WebSocket == gateway (local map: topic -> connections)
                                  |  "I have viewers for topic T"        ^
                                  v                                      | one copy per gateway
                           endpoint store (topic -> gateways)  <---  dispatcher  <--- publisher
                                                                       |
                                                                       +--> dispatchers in other regions
```

A topic is a video, a user's status, or a counter. The rules that make it scale, from the [live comment design](https://systemdesign.one/live-comment-system-design/) (2023), which credits LinkedIn and Facebook talks for them:

- **Two levels of subscription.** The gateway knows *which connections* watch a topic, in its own memory, because that knowledge dies with the connections anyway. The endpoint store knows only *which gateways* care. A viewer who scrolls past ten videos changes local memory ten times, and the shared store only when a gateway gains its first or loses its last viewer of a topic.
- **Stateless dispatchers.** Any dispatcher can handle any event: one lookup, then one call per interested gateway.
- **Broadcast between regions, subscribe inside them.** Each region keeps its own endpoint store. An event goes to a dispatcher in every region, which drops it if nobody there is watching. Subscribing across regions instead would send every scroll over the ocean.
- **Write locally, push globally.** Do not wait for database replication to carry an event to other continents, and do not poll all regions on each read.

**Size it by fan-out, not by message rate.** The article assumes 100,000 connections per gateway and 5,000 requests/s per dispatcher. With 80M viewers on one video, that is 800 gateways, so one comment costs 800 dispatcher calls, and one dispatcher delivers about 6 comments/s to that audience. This is why very large streams sample or batch: 100 ms batches turn any comment rate into at most 10 calls/s per gateway.

**Why not simply a broker with a topic per video?**

| Option | What breaks |
|---|---|
| Kafka topic per video | Joining and leaving consumer groups is slow, viewers scroll constantly, and in the end each gateway consumes nearly everything |
| Redis Pub/Sub | Works for moderate size. At-most-once, and classic Pub/Sub in a cluster is broadcast to all nodes (sharded Pub/Sub since Redis 7 is not) |
| Redis Streams | Keeps history, but memory-bound, and a crash can lose the last writes |
| Endpoint store plus direct calls | Best fit for very many, short-lived subscriptions; you operate it yourself |

The article rejects the first three outright. For a product with a few thousand concurrent viewers, Redis Pub/Sub is the right first version. Lost events are harmless if the client can fetch what it missed.

**Transport.** Server-sent events (SSE) suit one-way delivery: plain HTTP, automatic reconnect, and an event ID to resume from. Limits: text only, and six connections per browser and host on HTTP/1.1, which HTTP/2 removes. Use WebSocket when the client sends often too.

> Source corrections: the article subscribes with `PUT` plus `Accept: text/event-stream`. The browser's `EventSource` can only send `GET` and cannot set an `Authorization` header, so use `GET` with a cookie or a short-lived ticket, or a `fetch`-based reader. It also files SSE and WebSocket under "pull"; the client opens the connection, but the server pushes the events.

**Reconnect storms.** A deployment that closes 100,000 connections creates 100,000 new ones. Add jitter to reconnects, send clients to gateways with free capacity, and drain old gateways for hours rather than minutes so most connections end by themselves. The price is slow deployments.

## Design live comments

**Scope.** Viewers of a live video post comments and see others' within about 250 ms in a region; typing indicator; comment count; the feed changes as the user scrolls between videos. Out: replay in sync with the recording.

**Estimates.** Assumptions from the [article](https://systemdesign.one/live-comment-system-design/): 200M live videos a day with 10 comments each. That is 2 billion comments a day, 23k/s on average, and at 2 KB each 4 TB a day. The number that decides the design is the peak on one video: 80M viewers.

> Source correction: the article states 12,000 writes/s and 2 TB a day for the same inputs. 2 billion / 86,400 s is about 23,000/s, and 2 billion x 2 KB is 4 TB. Its 100:1 read ratio also hides the fan-out: one comment on the largest video is 80M deliveries.

**Data model.** `comments: partition (video_id, time_bucket), sort comment_id desc -> user_id, body, state` in a wide-column store, plus the last few hundred per live video in memory for people who join. A comment needs its own ID. Keeping only the text in a set would merge two viewers who both write "wow".

**API.** `POST /v1/videos/{id}/comments {client_id, body}` returns 201; `GET /v1/videos/{id}/comments/stream` (SSE, resumes from the last event ID); `GET /v1/videos/{id}/comments?before=`.

**High-level design.** `POST` goes to a comment service: check rate and moderation, persist, then hand the event to a dispatcher. Delivery is the shared platform above.

**Deep dives.**

- *Scrolling.* Subscribe when a video has been visible for a moment, unsubscribe when it leaves the screen. Expire subscriptions by heartbeat, since many clients vanish without a goodbye.
- *Joining late.* Open the stream first, then load the last 50 from the cache, then merge by comment ID. The other order leaves a gap. Coalesce those loads: at kick-off everyone asks for the same 50.
- *More than anyone can read.* Above roughly 10-20 lines/s, send each viewer a sample, and always include their own comment, the host's, and friends'. See also Twitch in `video.md`.
- *Many connections in one process.* An actor or event-loop model gives each connection a mailbox and uses threads only while there is something to send. Raise the file-descriptor and accept-backlog limits. Bound each mailbox, and drop the oldest entries for slow clients.
- *Typing indicator.* Ephemeral, never stored, sent at most every few seconds, and shown only for small audiences.

**Bottlenecks and failures.** Traffic rises steeply at the start and falls to nothing at the end, so autoscaling comes too late: pre-scale for known events. Endpoint store slow: dispatchers cache entries for a second or two. Dispatcher loss: retry on another. Shed typing indicators first, then sample harder. **Follow-ups.** Reactions (send counts, not events), pinned comments, moderation that removes a delivered comment (a delete event on the same stream).

## Design a presence platform

**Scope.** Show who among my contacts is online, and when the others were last active. **Estimates.** [Article's numbers](https://systemdesign.one/real-time-presence-platform-system-design/) (2023): 700M users, 100M online at once. One heartbeat each 30 s is 3.3M/s if it reaches a shared store, so most of the design is about not letting it. The cost of telling contacts is worked out in `messaging-and-email.md`.

**Data model.** `presence(user_id, connection_id -> gateway, epoch, last_seen, expires_at)`. A user is online while any connection is alive. The `last_seen` value outlives them.

**API.** `GET /v1/presence?users=` for the first screen; then `online {user, at}` and `offline {user, last_seen}` events on the existing connection.

**High-level design.** The client keeps one connection to a gateway. The gateway reports the connection to a presence service. That service owns a user by consistent hash, so exactly one process holds the user's timer.

**Deep dives.**

- *Coming online.* A heartbeat for a user with no live record means "just came online": write the record with an expiry slightly longer than the heartbeat interval, and publish one event. A heartbeat for a live record only extends it and publishes nothing.
- *Going offline.* Nothing arrives, so absence must be detected. Keep one delayed trigger per user and reset it on each heartbeat. When it fires, check the record again, and publish "offline" with the last-active time only if it has really expired. One lightweight actor per user holding this timer is a natural fit.
- *Flapping.* The timeout is a product decision. A phone in a train wants a minute; a home alarm wants seconds; a truck sensor in poor coverage wants many minutes. Any reconnect inside the window is invisible to others.
- *Late goodbyes.* A user moves from gateway A to B, and A's "closed" arrives after B's "open". Compare the connection ID or epoch, or the user appears offline while chatting.
- *Do not trust the browser to say goodbye.* An unload handler is a hint that speeds things up. Mobile browsers often skip it; `pagehide` and `visibilitychange` are more reliable, and the timer remains the truth.
- *Deploying.* Timers live in memory. Drain them or hand them over before stopping a presence node, or its users stay "online" for ever. After a crash, the new owner reloads records and starts timers from `expires_at`.

**A small version with Redis.** Two choices for up to perhaps a few hundred thousand users:

| Structure | How | Weakness |
|---|---|---|
| Rotating sets | Add each active user to the *current* and the *next* window's set; let old sets expire; `SINTER` with the friends set | Resolution is the window length; no last-active time |
| Sorted set by time | `ZADD online <now> user`; online means score > now - 60 s; a sweeper reads the expired range and publishes "offline" | One key to partition as it grows |

> Source corrections: a Redis expiry applies to a whole key, not to one member of a set, so a heartbeat cannot "refresh a user inside the set"; that is why the rotating sets or a sorted set are needed. Key-expiry notifications fire when Redis deletes the key, which may be later than the expiry. The article also recommends snapshot plus append-only persistence for the presence store. That is worth it for `last_seen`; the online state itself rebuilds within one heartbeat interval, so replicas are enough there.

**Bottlenecks.** Fan-out to contacts, reconnect storms, one very popular user. **Follow-ups.** "In a call" and "do not disturb" states, privacy settings (enforce on the server at subscribe time), several regions (each region owns its users and broadcasts only changes).

## Design a distributed counter

**Scope.** Show a number that very many clients change: current viewers of a page, likes, followers, unread notifications. Ask first *which of these it is*, because they need different designs:

| Counter | Correct idea |
|---|---|
| People here now | Not a counter at all, but a count of live leases. Never increment on enter and decrement on leave |
| Likes, votes, follows | A set of (user, item) rows is the truth; the number is derived |
| Views, plays | An event log aggregated in windows; approximate live, exact in batch |
| Unread badge | One small counter per user, reset on open; recompute when in doubt |
| Stock, quota, balance | A strongly consistent conditional update; this section does not apply |

**Estimates.** [Article's scale](https://systemdesign.one/distributed-counter-system-design/) (2023): 100M concurrent users, 300M at peak, reads 10 times writes. With a heartbeat per user every 30 s the counter service receives 10M/s at peak. If gateways with 100,000 connections each report one number per page, 3,000 gateways reporting each second is 3,000/s for the busiest page. Aggregating at the edge wins by three orders of magnitude.

**Data model.** For people here now: `viewers(page_id, gateway_id -> count, expires_at)`. For likes: `likes(item_id, user_id) PK` and `like_counts(item_id, shard -> n)`.

**API.** `PUT` and `DELETE /v1/items/{id}/like` (the user comes from the session; both are safe to repeat). `GET /v1/items/{id}/count` returns `{count, as_of}`, then updates on the live connection at most once a second.

**High-level design.** Each gateway owns one slot per page and *overwrites* it with its current number. The total is the sum of unexpired slots. If a gateway dies, its slot expires and its viewers disappear from the sum. No decrement can be lost, and a repeated report changes nothing.

**Deep dives.**

- *Write contention, in order of escalation.* (1) `UPDATE ... SET n = n + 1`, fine into the hundreds a second on one row. (2) Buffer in the app server and add in batches; a crash loses the buffer. (3) Split into N shards, write to a random one, sum on read; a random two-digit suffix gives 100 rows. Readers use a cached sum refreshed every second, never 100 reads per page view. (4) A log and a stream aggregator, with a batch recount as the reference.
- *Several regions.* A counter CRDT (a data type whose copies merge without conflict) gives each replica its own increment and decrement totals. A replica changes only its own entry; merging takes the larger value of each entry; the count is all increments minus all decrements. Order and repetition of replication messages stop mattering, and each region keeps counting through a partition. The gateway slots above follow the same principle: *one writer per slot*.
- *Growing identities.* Every replica that ever wrote leaves an entry. Count regions or stable shards as replicas, never servers with changing names. The article mentions handoff counters, which arrange replicas in tiers and retire old identities, for the case where that is impossible.
- *Retries.* A timeout after "add 1" leaves you not knowing whether it was applied. Either carry an operation ID and deduplicate, or make the write a statement of fact ("user 7 likes item 9", "gateway 3 has 412 viewers").
- *Approximation.* HyperLogLog counts *distinct* members in about 12 KB with under 1% standard error, and cannot remove a member. It fits unique visitors, not "here now".
- *Show less precision.* "12.4K" hides seconds of lag and spares updates. After the user's own action, change the number locally at once.

> Source corrections. (1) The article uses `PUT` with an "increment" action "because of idempotency". The verb does not make it so: two such requests add two. (2) It chooses a CRDT because updates must be idempotent. In a CRDT the *merge* is idempotent; a client that retries an increment is still counted twice, so you need the measures under *Retries* as well. (3) It says a grow-only counter needs a fixed number of replicas and that the version with decrements does not. The second is just two of the first, and both can keep a map with entries added over time. (4) The [live comment article](https://systemdesign.one/live-comment-system-design/) suggests HyperLogLog for the total number of comments. That is a plain count of events, exact in 8 bytes.

**Case: Cassandra counters at Ably**, as reported in the [counter article](https://systemdesign.one/distributed-counter-system-design/) (2023; no date given for the case). Counter columns promised race-free counting in several data centres. They had to live in tables of their own, and updates were not idempotent, so a retry after a timeout could not be made safe. The article treats that as the reason to rule them out. It does not matter for page views, where a small error is fine.

**Bottlenecks and failures.** One viral item (shards, cached sum), a partition between regions (each shows a lower number until it heals; say so in the interview), slots that expire during a pause of a healthy gateway (a brief dip; use an expiry of about three reports). Test it: cut the replicas apart, count on both sides, reconnect, and check that the totals agree. **Follow-ups.** Trending (`search-crawl-rank.md`), leaderboards (`games.md`), rate limits (`infrastructure.md`), and a nightly job that recounts from the truth and repairs drift.
