# Infrastructure designs

Designs: key-value store, distributed cache, CDN, rate limiter, object store like S3, garbage collection. IDs are in `links-and-ids.md`; cloud platforms in `analytics-and-ops.md`.

Contents: [Key-value store](#design-a-key-value-store) · [Cache](#design-a-distributed-cache-like-memcached) · [CDN](#design-a-content-delivery-network) · [Rate limiter](#design-an-api-rate-limiter) · [Object store](#design-an-object-store-like-amazon-s3) · [Garbage collection](#design-a-garbage-collection-system)

## Design a key-value store

**Scope.** `get`, `put`, `delete` on keys up to 1 KB and values up to 1 MB; 10 TB of data growing to 100 TB; 500k reads/s and 100k writes/s; p99 under 10 ms; survive the loss of a node and a zone. Ask: must a read see the latest write? That decides between a leaderless quorum store and a leader per partition.

**Estimates.** 10 TB x 3 copies = 30 TB; at 2 TB used per node: 15 nodes. Request rate: (500k x 1 + 100k x 3) = 800k replica operations/s if reads touch one replica; at 40k per node that is 20 nodes. So take 24, 8 per zone. With quorum reads (R = 2) it becomes 1.3M operations/s and 33 nodes.

Then add room for failure. A [2026 walk-through](https://newsletter.systemdesign.one/p/key-value-store-system-design) sizes a shopping cart store: 10 billion keys of about 1 KB, 45 TB with copies and 50% overhead, peak 600k reads and 150k writes a second. Storage asks for 23 nodes. Traffic asks for 1.65M replica operations / 40k = 42. Surviving the loss of one of three zones at peak asks for 42 / (2/3) = 63, so 64. Throughput and failure, not terabytes, decide the size. (Slightly generous: with one copy per zone, a lost zone also takes its share of the writes with it, so 1.5M operations on the remaining nodes, 57 in total.) The 40k per node is an assumption in both places; benchmark it.

**Data model.** Record: key, value, version (vector clock or hybrid timestamp), expiry, tombstone flag. **API.**

```
GET /kv/{key}?consistency=one|quorum  -> 200 value, ETag: version
PUT /kv/{key}  If-Match: version      -> 200 | 412 changed since read
DELETE /kv/{key}
```

**High-level design.** Any node can coordinate. Hash the key to a partition, find its replicas on the ring, send to all N, and wait for W or R answers.

```
client -> coordinator -> replicas (3 zones): commit log -> memtable -> SSTables -> compaction
```

A quorum read asks one replica for the value and the second only for a hash of it; if they differ, fetch both, return the newer, and write it back. A client library that knows the partition map can skip the coordinator hop, at the price of refreshing the map.

*Control plane and data plane.* Membership, the partition map and rebalancing change a few times a day; gets and puts happen hundreds of thousands of times a second. Keep the map in a small consensus group and cached on every node, so that if the control plane is down, traffic continues and only adding nodes must wait ([same walk-through](https://newsletter.systemdesign.one/p/key-value-store-system-design)).

**Deep dives.**

- *Partitioning.* Consistent hashing with about 100-256 virtual nodes each ([White's 2007 simulation](http://www.tom-e-white.com/2007/11/consistent-hashing.html) of 10,000 objects on 10 nodes: 100-200 points per node keep the standard deviation at 5-10% of the mean load; in our rerun, a single point per node gives almost 90%). Use a hash that mixes well, not a language's default object hash. The alternative is a fixed count of partitions (for example 4,096) assigned to nodes. Fixed partitions are easier to move and back up. Adding a node to 24 moves about 1/25 of the data: 1.2 TB, or 100 minutes at 200 MB/s, so throttle it.
- *Replication and quorums.* N = 3, W = 2, R = 2 overlaps in at least one replica. W = 1 is faster and can lose an acknowledged write. If a replica is down, a neighbour can hold its write as a hint.
- *Conflicts.* Last-write-wins drops concurrent updates silently, and depends on clocks. Version vectors keep both siblings for the application to merge (a cart union). If that is unacceptable, use a Raft group per partition: one leader, linearizable writes, a few seconds unavailable during an election.
- *Compare-and-swap needs more than a quorum.* `If-Match` in a leaderless store is a trap: two coordinators can both read version 7, both find it matches, and both write. The walk-through promises 412 for the loser, and its free part does not say how. It takes one owner per key, or a consensus round per conditional write (Cassandra's lightweight transactions use Paxos, several round trips). R + W > N does not make reads linearizable either: during a write that has reached one replica, one reader can see the new value and a later one the old.
- *Ambiguous timeouts.* A write that timed out may have landed on one replica and may spread later. Retry with the same operation ID or version, never as a new change.
- *Repair.* Read repair for keys that are read; Merkle trees compare replicas and send only the different ranges for the rest.
- *Membership.* Gossip each second; suspicion levels rather than a hard timeout; explicit operator action to remove a node for good.
- *Storage engine.* Three families: a hash index gives one-step lookups and no range scans; a B-tree gives ranges and steady reads but updates pages in place; a log-structured merge tree turns random writes into sequential ones, which also suits SSDs. Bloom filters skip files that lack the key. Costs: compaction I/O and tombstones that must outlive repair (`gc_grace` in Cassandra), or deleted data comes back.
- *Hot keys.* Replicating or caching the key is the only fix; more partitions do not help one key.

**Bottlenecks and failures.** Compaction falling behind (growing file count, read latency up), a slow disk (hedged reads), network partition (choose: refuse the minority side, or accept and merge). Watch: p99 by partition, pending compaction, hint backlog, replica divergence, disk above 60%.

**Follow-ups.** Range scans (needs order-preserving partitions), multi-key transactions, TTL, secondary indexes, cross-region copies. *If asked for Redis specifically*: single-threaded command execution over in-memory structures; persistence by snapshot (RDB) and append-only file (`appendfsync everysec` risks about 1 s); asynchronous replication; 16,384 hash slots in cluster mode. [Dynamo paper](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf); depth in `sd-databases` and `sd-data-scaling`. *If you want to build a small one*, the [IKVS series](http://codecapsule.com/2012/11/07/ikvs-implementing-a-key-value-store-table-of-contents/) (2012-2016) records one engineer's path in a sensible order: compare existing stores, fix the API, choose the hash table, then adapt files to SSDs. We read only its contents page.

## Design a distributed cache like Memcached

**Scope.** `get`, `set`, `delete`, `incr`, TTL; values up to 1 MB; 1M operations/s; p99 under 1 ms in a zone; losing data is allowed, serving wrong data is not.

**Estimates.** 200M items x 500 B = 100 GB, plus about 60 B overhead each = 112 GB. With 64 GB nodes at 80%: 3 nodes for memory. Throughput: 1M/s at 200k per node = 5 nodes, 7 with spare. Network: 1M x 500 B = 500 MB/s = 4 Gbps over the fleet.

**Data model.** In each node: a hash table to items, and slab classes with an LRU list each. **API.** Text or binary protocol: `get k1 k2`, `set k flags ttl bytes`, `cas`.

**High-level design.** Servers do not know about each other. The client library or a proxy hashes the key to a node. A proxy (for example mcrouter-type) centralises routing, pools connections, and coalesces.

**Deep dives.**

- *Memory.* General allocation fragments, so use slabs: 1 MB pages divided into fixed chunks, with class sizes growing by 1.25x. Waste is at most about 20% per item. If traffic shifts to another size, pages must be rebalanced between classes ("slab calcification").
- *Eviction.* True LRU updates a list on each read and needs a lock. Segmented LRU (hot, warm, cold) with lazy bumps gets most of the hit rate.
- *Threads.* Event loop per thread; lock striping on hash buckets; or one shard per core with no locks.
- *Node loss.* With `hash mod n`, removing one of 7 nodes remaps about 6/7 of the keys, so the database sees nearly an empty cache; with consistent hashing about 1/7. Only the client library changes, not the server. A gutter pool of spare nodes with short TTLs can absorb a failed node, so the load does not fall on the survivors.
- *Consistency with the database.* Write the database, then *delete* the key; do not set it. Even so, a slow reader can set an old value after the delete. A lease token fixes it: a miss gets a token, a delete invalidates the token, and a set with a dead token is refused. Leases also limit refills to one client, which stops stampedes ([Scaling Memcache at Facebook](https://cs.uwaterloo.ca/~brecht/courses/854-Emerging-2014/readings/key-value/fb-memcached-nsdi-2013.pdf)). The other view: [Larson (2011)](http://lethain.com/introduction-to-architecting-systems-for-scale/) prefers to write the new value into the cache, because a deleted hot key invites a stampede. That is reasonable with one writer per key; with concurrent writers two sets can arrive in the wrong order and leave the old value.
- *Bulk changes.* `DELETE ... WHERE created_at < x` changes rows whose keys you do not know. Select the IDs first, delete the rows by primary key in batches, and drop each cache key after its batch commits. For search results and other fuzzy queries, rely on short TTLs instead. (The problem and the remedy are Larson's; he drops the keys before the rows, which leaves a gap in which a reader can cache a row that is about to go.)
- *One direction only.* Never save an object that came from the cache back to the database. The symptom is user data, such as an email address or password hash, that silently returns to an earlier value ([Hodges, 2013](https://www.somethingsimilar.com/2013/01/14/notes-on-distributed-systems-for-young-bloods/)).

**Bottlenecks.** Large multi-gets over many nodes with incast loss (cap concurrent requests), hot keys (local cache or key copies `k#1..k#8`), connection count (proxy). Watch: hit rate per key family, evictions, item age at eviction, p99. **Follow-ups.** Warm restart, regional replication by invalidation messages, compression, TTL jitter. Depth in `sd-caching`; code for LRU in `object-oriented-design.md`.

## Design a content delivery network

**Scope.** Serve customers' static and streaming content from near users, protect their origins, purge worldwide in seconds, terminate TLS. **Estimates.** 100 Tbps peak, 200 sites: 500 Gbps average per site and several Tbps at the large ones. At 100 Gbps per server: 1,000 busy servers, 1,500-2,000 installed. Requests: 100 Tbps / 8 / 100 KB average = 125M/s. At a 95% byte hit rate, origins supply 5 Tbps.

**Data model.** Config: `zone -> origins, cache rules, certificates`, pushed to all sites. Cache entry: key (host, path, chosen query and headers), metadata, body in chunks, tags. **API.** `PUT /zones/{id}/config`, `POST /zones/{id}/purge {urls | tags | prefix}`, log export.

**High-level design.**

```
client -> DNS or anycast -> nearest site: L4 balancer -> edge server (memory, SSD) -> regional tier -> shield -> origin
control plane: config, certificates, purge -> replicated log -> all sites;    logs -> stream -> analytics, billing
```

**Deep dives.**

- *Choosing the site.* Anycast announces one address everywhere and routing picks; it is simple and spreads attacks, but BGP picks by policy, not latency. DNS steering picks by the resolver's location (EDNS Client Subnet helps) and measured latency, but reacts only as fast as the TTL. Many networks mix both.
- *Inside a site.* Consistent hashing on the URL sends one object to one server, so the site's cache is the sum of its disks. The very hottest objects are copied to all servers.
- *Admission.* Most objects are requested once. Write to disk only on the second request within a period; it saves SSD wear and raises the hit rate.
- *Purge.* Push an event to all sites through a replicated stream; mark invalid by tag version instead of searching disks. Sites that were offline replay the stream before serving.
- *Origin protection.* Tiering, coalescing, `stale-while-revalidate`, `stale-if-error`, connection reuse.
- *Dynamic content.* Not cacheable, but it gains from TLS near the user and a warm connection over the backbone.

**Bottlenecks and failures.** A bad config reaches every site in seconds: validate, canary by site, and keep instant rollback, as global config pushes are the typical cause of total outages. A site loss shifts users to neighbours, which need spare capacity. Watch: hit rate by zone, origin errors, p95 to first byte by country, purge delay. **Follow-ups.** Code at the edge, DDoS scrubbing, private content with signed URLs, live video (`video.md`). Source: [Globally Distributed Content Delivery](https://figshare.com/articles/Globally_distributed_content_delivery/6605972).

## Design an API rate limiter

**Scope.** Limit by user, API key, address and endpoint; several rules at once; a clear response when limited; adds under 2 ms; a limiter failure must not take the API down.

**Estimates.** 100k requests/s x 2 rules = 200k counter operations/s, about 3-4 Redis shards with headroom. 10M active keys x 100 B = 1 GB.

| Algorithm | State | Bursts | Accuracy |
|---|---|---|---|
| Fixed window | 1 counter | Up to 2x across a boundary | Poor at edges |
| Sliding log | A timestamp per request | Exact | Exact, costly |
| Sliding window counter | 2 counters | Smoothed | Approximation, small error |
| Token bucket | tokens, time | Allowed up to capacity | Exact for its definition |
| Leaky bucket (queue) | queue | Smoothed out | Adds delay |

Recommend the token bucket: two numbers per key, and capacity and rate map to a sentence customers understand ("100 at once, 10 a second").

**Data model.** `rules(id, match, key_by, rate, capacity)`, `bucket:{rule}:{key} -> tokens, ts`. **API.** `check(key, rule, cost) -> allow, remaining, retry_after`. To the client: `429 Too Many Requests` with `Retry-After`.

**High-level design.** Gateway filter, local rule cache, shared Redis; check and decrement atomically in a script, because read-then-write from two gateways lets both through.

```lua
-- KEYS[1] bucket; ARGV: rate per second, capacity, cost
local t = redis.call('TIME'); local now = t[1] + t[2] / 1e6
local rate, cap, cost = tonumber(ARGV[1]), tonumber(ARGV[2]), tonumber(ARGV[3])
local s = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
local tokens = math.min(cap, (tonumber(s[1]) or cap) + (now - (tonumber(s[2]) or now)) * rate)
local ok = tokens >= cost
if ok then tokens = tokens - cost end
redis.call('HSET', KEYS[1], 'tokens', tostring(tokens), 'ts', tostring(now))
redis.call('PEXPIRE', KEYS[1], math.ceil(cap / rate * 1000) + 1000)
return { ok and 1 or 0, tostring(tokens), ok and 0 or math.ceil((cost - tokens) / rate * 1000) }
```

**Deep dives.** *Fail open or closed?* If Redis times out (budget 5 ms), allow with a rough local limit; for login and password reset, fail closed or use a strict local limit. *Less traffic*: gateways lease blocks of tokens (for example 50) and spend them locally; error is at most block x gateways. *Several regions*: split the quota, or accept separate limits per region; a global exact count costs a cross-region trip per call. *Choice of key*: many users share an address behind carrier NAT; use the account where possible, and a /64 prefix for IPv6.

**Case: four limiters at Stripe** ([their post](https://stripe.com/blog/rate-limiters); it shows no date, 2017 from memory). A rate limiter judges one user; a load shedder judges the state of the whole system. They run both kinds, token buckets on Redis:

| Limiter | Rule | Rejected in the month described |
|---|---|---|
| Request rate | N per second per user, short bursts allowed | Millions, mostly runaway test scripts |
| Concurrent requests | For example 20 in progress per user | 12,000; ended contention on CPU-heavy endpoints |
| Fleet usage shedder | Reserve a share (say 20%) for critical methods; other traffic over its 80% gets 503 | A very small fraction |
| Worker utilisation shedder | When a machine's workers back up, drop test traffic, then GETs, then POSTs, critical methods last | 100 |

What to copy: start with the first and add the rest when a problem calls for them. A concurrency limit catches what a rate cannot: slow calls that users retry. Shed and restore *slowly*, over minutes, or the system flaps. Catch every exception so that a limiter bug fails open, keep a kill switch, and run each new rule dark first to see whom it would block. Enforce the same limits in test mode, so that customers meet them before production. It does not transfer to callers who cannot slow down, such as live event streams: those need capacity.

**Bottlenecks.** One very hot key (local leases). Watch: limited share per rule, limiter latency, Redis errors, and customers always at the limit. **Follow-ups.** Shadow mode before enforcement, cost-based limits (a search costs 10 tokens), per-plan rules. Depth in `sd-traffic-management`.

## Design an object store like Amazon S3

**Scope.** Buckets; put, get, delete, list; objects from 1 B to 5 TB (the limit differs by provider and date); eleven nines of durability; strong read-after-write; versions, lifecycle rules. **Estimates.** 100 PB logical, average 1 MB: 100 billion objects. Metadata at 500 B each = 50 TB: a large database in itself. The object count depends entirely on the size mix: a [2026 walk-through](https://newsletter.systemdesign.one/p/aws-s3-system-design) takes 20% at 0.5 MB, 60% at 32 MB and 20% at 200 MB, an average of 59.3 MB, so its objects are few and large and 1 KB of metadata each comes to only 680 GB. Ask for the mix before you size the metadata store. With erasure coding 8+4 (1.5x): 150 PB raw; at 20 TB a disk: 7,500 disks, 10,000 at 75% full. 100k requests/s.

> Source corrections: that walk-through calls 100 PB the data to store, then multiplies by 40% utilisation and counts objects for 40 PB. For 100 PB of data the count is 1.7 billion, metadata 1.7 TB, and the disks must provide 250 PB before redundancy. It also sets a durability target of six nines. With 680M objects that permits about 680 lost objects a year; eleven nines permits one in roughly 150 years. Translate the nines into objects before you accept a target.

**Data model.**

```
objects(bucket, key, version_id) -> size, etag, checksum, state, chunk_list, acl      -- ordered by key
chunks(chunk_id) -> placement group, volume, offset, length;    uploads(upload_id, part_no) -> etag, chunks
```

**API.** `PUT/GET/HEAD/DELETE /{bucket}/{key}`, `Range` reads, multipart start/part/complete, `GET /{bucket}?prefix=&continuation-token=`, presigned URLs.

**High-level design.**

```
client -> front end (auth, checksum) -> metadata service (ordered, partitioned, consensus replicated)
                                 \-> placement -> storage nodes in 3+ zones (append-only volumes)
background: repair, scrub, compaction, lifecycle, garbage collection
```

**Deep dives.**

- *Write order.* Store the chunks durably first, then commit the metadata row. The commit is the moment the object exists. A crash leaves orphan chunks, which garbage collection removes.
- *Why metadata and data are apart.* Bytes never change once written, are huge, and are found by an opaque ID; names, tags and versions change, are small, and must be ordered and consistent. The data store never learns the name. It is the split between inode and blocks in a Unix file system, and it allows two engines with two scaling plans.
- *Placement.* One service holds the map of nodes, disks, racks and zones, fed by heartbeats every few seconds, and marks a node down after a grace period such as 15 s. Run it as a consensus group: 5 members survive 2 failures, 7 survive 3. Down is not the same as lost: wait minutes before you rebuild a node's data, or every reboot starts a storm of copying. Let front ends cache the map, so that a pause of this service does not stop writes.
- *Durability arithmetic.* Eight data and four parity fragments survive any 4 losses for 1.5x space; three copies survive 2 for 3x. Spread over 3 zones as 4+4+4, a whole zone may be lost. Durability then depends on repair time: a 20 TB disk rebuilt by hundreds of peers takes minutes to hours, while onto one new disk at 200 MB/s it takes 28 hours. Correlated faults (bad firmware, operator error) dominate in practice, hence versioning and delete protection.
- *Small objects.* Erasure coding a 4 KB object wastes I/O. Pack many into a log volume, replicate while hot, encode when the volume is sealed.
- *Listing.* Keys must be ordered to list by prefix, so partition by key range and split hot or large ranges. Sequential names (dates) concentrate writes on one range until it splits.
- *Bit rot.* Checksums end to end: client to front end, on disk, and on scrub.
- *Consistency.* One metadata leader per range gives strong reads after writes. Amazon S3 has had this for puts, gets and lists since December 2020.

**Bottlenecks and failures.** Metadata hot ranges, repair traffic after a rack loss (prioritise stripes with the fewest survivors), noisy tenants (quotas). Watch: stripes by number of missing fragments, scrub errors, range split rate. **Follow-ups.** Cross-region copy, tiers for cold data, event notifications, encryption keys per customer, object lock. Depth in `sd-storage`.

## Design a garbage collection system

Ask which one is meant: a language runtime, or unreferenced data in a storage system. Both ask "what is still reachable?" while the graph is changing.

### Garbage collection in a language runtime

**Scope.** Reclaim unreachable objects automatically; pauses under 10 ms on a 32 GB heap. **Estimates.** A service that allocates 1 GB/s with a 4 GB young space collects every 4 s. If 5% survives, copying 200 MB at 5 GB/s takes 40 ms on one thread and about 5 ms on 8.

| Technique | Good | Bad |
|---|---|---|
| Reference counting | Prompt, simple | Cycles leak; count updates on each write |
| Mark-sweep | Handles cycles; nothing moves | Fragmentation |
| Mark-compact | Dense heap, bump allocation | More passes; must update pointers |
| Copying | Cost follows the live data | Needs spare space |
| Generational | Most objects die young, so collect them often | Needs a write barrier for old-to-young pointers |

**Data model.** Heap as regions; mark bits; a remembered set of old-to-young pointers; roots are stacks, globals and registers. **API.** `allocate(size)`; barriers inserted by the compiler; tuning knobs for heap size and pause target.

**High-level design: tri-colour marking.** White = not seen, grey = seen but children not scanned, black = done. Start with grey roots; scan until no grey remains; white is garbage. Running at the same time as the program breaks it when a black object gets a pointer to a white one whose other references vanish. A write barrier restores the invariant, either by shading the new target (incremental update) or by recording the old value (snapshot at the beginning).

**Failure modes.** Allocation outpaces concurrent marking, so the collector falls back to a full pause (give more heap or start earlier); memory "leaks" through reachable caches; long pauses caused by swapping. **Follow-ups.** Weak references, finalisers (unreliable; close resources explicitly), regional collectors. 
**The smallest real collector.** [Baby's First Garbage Collector](http://journal.stuffwithstuff.com/2013/12/08/babys-first-garbage-collector/) (Nystrom, 2013) builds mark-sweep in about 100 lines of C, and is a good base if you are asked to code one:

1. *Roots* are the slots of the virtual machine's stack.
2. *Mark* sets a bit, then visits the fields. Test the bit first, or a cycle recurses for ever.
3. *Sweep* needs objects that the program can no longer reach, so the allocator threads every object onto its own linked list. Unmarked: unlink and free. Marked: clear the bit for next time.
4. *When to run*: after a number of allocations. Then set the next threshold to twice the survivors, so the heap grows and shrinks with live data and the cost per allocation stays roughly constant.

> Source correction: in the article's listing the trigger is `numObjects == maxObjects`, with the new limit set to survivors x 2. If a collection leaves *no* survivors, the limit becomes 0, the counter moves on to 1, and the test is never true again. We simulated it: one collection, then unlimited growth. Use `>=` and a minimum threshold. Also, recursive marking is safe on cycles but can still overflow the C stack on a very long chain; use an explicit work list, which is the grey set above.

### Garbage collection in distributed storage

**Scope.** Delete chunks that no file refers to, and *never* a live one. Being late by days is fine; one mistake is data loss. **Estimates.** 100 billion chunks x 32 B of ID = 3.2 TB, so compare sorted lists per partition, not one set in memory.

**Data model.** Live references from metadata snapshots; chunk inventory from storage nodes; `candidates(chunk_id, first_seen_unreferenced)`.

**High-level design.** Reference counts are tempting and fragile: a lost or repeated decrement corrupts for ever. Prefer mark and sweep:

1. Record a cut-off time T.
2. Take a consistent metadata snapshot after T, and stream all referenced chunk IDs into sorted partitions.
3. Merge-join with the inventory. Candidates are chunks that are unreferenced *and* created before T minus the longest possible upload time.
4. Move candidates to a trash state. After a grace period of days, check again and delete.

**Deep dives.** *Race with dedupe*: a writer finds an existing chunk and links to it just as the collector removes it. Make the writer take a lease or refresh a "last referenced" stamp in the same transaction, and refuse links to trashed chunks. *Safety rails*: stop if a run wants to delete more than, say, 5%; dry-run mode; limit rate. *Copy-forward*: space in append-only volumes returns only by rewriting live data, so choose volumes with the most garbage.

**Follow-ups.** Snapshots as extra roots, legal deletion deadlines, collection across regions.
