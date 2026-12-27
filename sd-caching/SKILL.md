---
name: sd-caching
description: "Design, size, review and debug caches: whether to cache, cache-aside vs write-through vs write-back, invalidation, TTLs, eviction, stampedes, hot and big keys, multi-tier and multi-region caches, HTTP cache headers, Redis (data types, persistence, Sentinel, Cluster, memory) and Memcached. Use when someone says reads are slow, the database is overloaded by repeated queries, users see old data after an update, the hit rate dropped, or Redis is out of memory or spiking. For running a CDN use sd-traffic-management; for locks sd-consistency-transactions; for database internals sd-databases."
---

# Caching

A cache is a second copy of the truth. It buys speed and origin protection, and costs you staleness, a new failure mode and a cold start. Good cache design is mostly deciding **how wrong the copy may be, for how long, and what happens when it is empty**.

## How to work a problem here

1. **Name the goal.** Lower latency, protect the origin, or cut cost? Each has its own success number. A 95% hit rate does nothing for p99.
2. **Try to avoid it.** Missing index, N+1 query, over-fetching, no connection pool? Fix those first: they add no second copy.
3. **Get the numbers**, or state assumptions: reads/s and writes/s per key family, item count and size, skew, origin latency, and **origin capacity without the cache**.
4. **Ask for the staleness bound per data type.** "How long may this be wrong, and who is hurt?" Answers differ within one page: a title may lag minutes, a permission may not.
5. **Choose the layer**, the closest to the user that you can still invalidate.
6. **Choose a read pattern, a write pattern and an invalidation path.** Then walk through the races: a slow reader against a writer, a lagging replica, a crash between commit and delete.
7. **Size it.** Working set, overhead, headroom, node count. See whether TTL or memory limits the hit rate.
8. **Break it on paper.** Hot key expires; all keys expire; nonexistent keys; one node lost; everything lost; cache slow rather than down.
9. **Define metrics and a drill.** Misses/s against origin capacity, hit rate per key family, invalidation lag, sampled mismatch rate.

When *debugging*, go in this order: which layer answered, what key was used, when it was written, what should have invalidated it. Most "Redis is broken" reports are a wrong key, a missed invalidation path or a slow command.

Give a recommendation with the condition that would change it, not a list of options.

## Decision guide

### Should this be cached?

| Situation | Answer |
|---|---|
| Read many times per change, staleness tolerable | Yes |
| Hit rate would be below `cache latency / origin latency` | No: average latency gets worse |
| Read feeds a money, stock or permission decision | Read the source; or cache for display and re-check at commit |
| Mostly unique responses | No. Cache shared parts instead |
| Origin dies without the cache | Yes, but treat the cache as a critical dependency: replicas, load shedding, warm-up plan |
| Single-row reads by key from a well-sized database | Measure first. Wix found sub-millisecond MySQL reads and needed no cache |
| Nothing is cacheable but distant users are slow | Terminate connections near them instead (`distributed-multitier.md`) |

### Defaults, and what flips them

| Decision | Default | Flips when |
|---|---|---|
| Read pattern | Cache-aside | Many services duplicate the logic → read-through library |
| Write pattern | Commit to DB, **then delete** the key | Read straight after write → versioned set. Mergeable, loss-tolerant writes → write-back |
| Freshness | Delete on write **plus** a TTL backstop | Seconds of staleness are fine → TTL only. Several writers or manual SQL → add CDC |
| TTL | Longest harmless staleness, ±10% jitter | Hot key → 1-5 s already gives a high hit rate |
| Unit | Entity by ID; lists store IDs | Costly assembly → view model with tags |
| Eviction | LRU | Scans or stable popularity → LFU or W-TinyLFU |
| Stampede control | Single flight + serve stale | Stale not allowed → lease |
| Topology | One shared remote cache | Hot keys or very high rps → add a 1-10 s in-process tier |
| Engine | Redis or Valkey | Plain blobs, many cores, loss harmless → Memcached |
| Redis layout | Primary + replica with Sentinel or managed | Over ~25 GB, or one core saturated → Cluster |
| Redis persistence | Off for a pure cache | Cold start hurts → RDB. Data matters → AOF `everysec` + RDB |
| Multi-region | Independent regional caches, invalidated from the local replica's log | Failover needs warmth → replicate *keys* and refill locally. Rebuild is costly → replicate values |

### Symptom to cause

| Symptom | Look at first | File |
|---|---|---|
| Old data after an update, sometimes | Stale-fill race, replica lag | `patterns.md` |
| Old data after *every* update | Key mismatch, delete before commit | `invalidation-ttl.md` |
| Values flip on refresh | In-process copies disagree | `distributed-multitier.md` |
| Database spikes at regular times | Synchronised TTLs, or a hot key expiring | `failure-modes.md` |
| Low hit rate, few evictions | TTL too short, key fragmentation | `sizing-hit-rate.md` |
| Low hit rate, many evictions | Working set too large, scans | `eviction.md` |
| One node hot, the rest idle | Hot key: more requests, or a value that grew | `failure-modes.md` |
| Data repaired in the database, users still see it broken | Bad copies in a cache, or reloaded from a peer | `fundamentals.md` |
| Redis queue full and not draining | Dequeue needs memory too | `redis-data-structures.md` |
| Redis latency spikes | Slow command, big key, fork | `redis-operations.md` |
| `OOM command not allowed` | Eviction policy, keys without TTL | `eviction.md` |
| Browser or CDN shows the old version | `Cache-Control`, unversioned URLs | `http-caching.md` |

### Numbers worth keeping in mind

- `origin load = rps x (1 - h)`. From 99% to 95% is **five times** the load.
- `h = λT / (1 + λT)` for a key read λ times a second with TTL T.
- Duplicate loads in a stampede ≈ request rate x load time.
- Two tiers: `h = h1 + (1 - h1) x h2`.
- With independent TTLs, worst-case staleness is the **sum** along the path.

## Reference map

Read only what the question needs.

| File | Read when |
|---|---|
| `references/fundamentals.md` | Deciding whether, where and what to cache; key and value design; checklist; other API speedups. Cases: Wix, Flipkart, SoundCloud builds |
| `references/patterns.md` | Choosing or reviewing cache-aside, read/write-through, write-around, write-back, refresh-ahead; any race condition; lease and version scripts; Guava and Caffeine traps. Cases: Uber CacheFront, eBay prefetch |
| `references/invalidation-ttl.md` | Setting TTLs; stale data; tags, generations, CDC; invalidating in-process caches; measuring consistency (Meta Polaris) |
| `references/eviction.md` | LRU, LFU, SLRU, ARC, TinyLFU, S3-FIFO; Redis `maxmemory-policy`; churn |
| `references/failure-modes.md` | Stampede, penetration, avalanche, cache down, hot keys, big keys; drills |
| `references/sizing-hit-rate.md` | Memory and node estimates, Zipf tables, miss-ratio curves, cost case |
| `references/distributed-multitier.md` | Consistent hashing, near cache + remote, flash tiers, object-storage caches, warming, multi-region, platform teams. Cases: ClickHouse, Wix, Twitter's platform |
| `references/http-caching.md` | `Cache-Control`, ETag, `Vary`, what browser caches are worth, nginx and Varnish, service workers, cache poisoning |
| `references/redis-data-structures.md` | Why Redis is fast, type choice, use-case recipes, shielding a database from heavy queries, Redis as a queue, Lua, Streams, memory per structure, slow commands. Cases: Slack, Deliveroo, Twitter |
| `references/redis-operations.md` | RDB and AOF, replication, Sentinel, Cluster, config, monitoring, rolling a fleet, incidents, version history |
| `references/memcached.md` | Memcached against Redis, slabs, meta commands, extstore, scaling |
| `references/sources.md` | All source links by company and technology. Search it, do not read it whole |

## Going deeper

| Level | What it covers | Where |
|---|---|---|
| 1 Concept | What it is, when to use it | This file; opening section of each reference |
| 2 Mechanism | Races, algorithms, formulas | `patterns.md`, `eviction.md`, `sizing-hit-rate.md` |
| 3 Implementation | Lua, config, client code, headers | Code blocks in `patterns.md`, `http-caching.md`, `redis-*.md`, `memcached.md` |
| 4 Production | Failure, limits, monitoring, drills | `failure-modes.md`; incident and monitoring tables in the Redis and Memcached files |
| 5 Frontier | Papers, source code, open problems | "Deeper" sections, then primary sources |

If the user keeps asking for more, go down one level at a time and tie each step to their numbers. When the files run out:
1. Search `references/sources.md` for a company or technology and open the link.
2. Open official docs for versions, defaults and limits: redis.io, valkey.io, docs.memcached.org, the RFCs. Redis and Valkey change several times a year and now differ.
3. Read the source or the paper named in the "Deeper" section.
4. **Say which claims you checked and which you recall.** In the reference files, a case told with figures and a link comes from the linked article. A link marked "listed, not opened", a bare title, or an entry that appears only in `sources.md` was not read, so open it before describing it.

Good directions at level 5: replay the user's own trace through a simulator; model the invalidation protocol in TLA+; read `evict.c` or Caffeine's source; compare against Belady's optimum.

## Common mistakes

1. **Deleting the key before the commit, or inside the transaction.** Readers refill the old value.
2. **Updating the cache instead of deleting it, without a version check.** Concurrent writers leave the older value.
3. **No TTL because "we invalidate".** One lost delete is then wrong for ever.
4. **Calling write-through consistent.** Two systems without a shared order can always disagree.
5. **Never testing an empty cache.** The origin was last sized before the cache existed.
6. **Falling back to the database without a limit.** This turns a cache incident into a database outage.
7. **Leaving the tenant, locale or permission scope out of the key.** That is a data leak.
8. **One Redis for cache, sessions and queues.** They need opposite eviction and persistence settings.
9. **`volatile-*` eviction with keys lacking a TTL.** Memory fills and writes fail.
10. **Adding shards to fix a hot key.** One key lives on one shard.
11. **Trusting Redis replication for durability.** It is asynchronous; failover can drop acknowledged writes, locks and counters.
12. **Watching a global hit ratio.** Watch misses per second by key family.
13. **Reading `no-cache` as "do not store".** That is `no-store`.
14. **Changing the key version or hash ring for 100% of traffic at once.** That is a self-made avalanche.
15. **Reaching for a new eviction algorithm** before checking whether TTL, not memory, limits the hit rate.
16. **Shipping a cache nobody can look into.** Have "show this key" and "drop this family" ready before the first corrupt entry.
17. **Adding nodes before shrinking values.** Binary encoding, small integer IDs and deduplication took one catalogue from terabytes to about 100 GB (`fundamentals.md`).
18. **Trusting one node's cache when compute is elastic.** Every scale-out starts cold; share the cache.

## Related skills

- **sd-traffic-management**: CDN operation, load balancing, rate limiting
- **sd-consistency-transactions**: distributed locks, fencing, consistency models
- **sd-databases**: buffer pools, indexes, query tuning
- **sd-data-scaling**: sharding, replication, consistent hashing in depth
- **sd-reliability**: circuit breakers, load shedding, metastable failure
- **sd-messaging-events**: queues and logs, when Redis lists or Streams are not enough
- **sd-api-design**: ETags for concurrency, pagination
- **sd-observability**: metrics and alert design
- **sd-core-principles**: latency numbers and estimation
- **sd-security-identity**: cache poisoning, session security
- **sd-case-studies**: whole systems that use these caches
- **system-design**: router for everything else
