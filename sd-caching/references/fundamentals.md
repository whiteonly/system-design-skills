# Whether, where and what to cache

Contents: [What a cache buys](#what-a-cache-buys) · [Should you cache at all](#should-you-cache-at-all) · [Cache layers](#cache-layers-from-client-to-disk) · [What unit to cache](#what-unit-to-cache) · [Key design](#key-design) · [Value encoding](#value-encoding) · [Considerations checklist](#considerations-checklist) · [Caching next to other API speedups](#caching-next-to-other-api-speedups) · [Going further](#going-further)

## What a cache buys

A cache keeps a copy of something expensive close to whoever needs it. It pays off through two kinds of locality: temporal (asked for again soon) and, for block-oriented caches such as CPU caches and buffer pools, spatial (neighbours asked for next).

Three separate benefits. Name which one you want, because each has a different success metric:

| Goal | Formula | Judge by |
|---|---|---|
| Latency | `L_avg = L_cache + (1 - h) * L_origin` | p50 and p99, not the average |
| Origin protection | `origin_rps = rps * (1 - h)` | peak origin load, **including when the cache is cold** |
| Cost | origin spend avoided minus cache spend and engineering time | money per month |

Worked: cache 1 ms, database 20 ms. `h = 0.90` gives 3 ms average; `h = 0.99` gives 1.2 ms. But at `h = 0.95` one request in twenty still takes the slow path, so **p99 stays a database latency until the hit rate passes 99%**. A cache is not a p99 fix for a slow query unless you also refresh ahead.

At 50,000 rps, `h = 0.99` sends 500 rps to the origin and `h = 0.95` sends 2,500. A four-point drop in hit rate is a fivefold rise in load. Alert on miss *rate per second*, not on hit ratio alone.

A high ratio can still leave a large absolute load: 10 million rps at 95% is 500,000 rps at the origin ([caching lesson, 2026](https://algomaster.io/learn/system-design/what-is-caching)). And that is the *warm* figure. If the same origin is sized for 600,000 rps, it fails as soon as the hit rate falls below 94%. Work out that break-even rate for your own system, and compare it with what one lost cache node does.

**Cache terms.** Hit: served from the cache. Miss: not present, or present but unusable. Compulsory miss: first ever access. Capacity miss: evicted for space. Conflict miss: evicted by placement limits (slabs, set associativity). Coherence miss: invalidated by a write. Classifying the misses tells you the fix: capacity needs memory or a better policy; coherence needs a different invalidation scheme; compulsory needs warming or prefetch.

> Source correction: one source calls hits "hot, warm or cold" by which CPU level (L1 to L3) served them. In system design practice a cold cache means an *empty or unrepresentative* one, typically after a restart, and a warm cache has its working set loaded.

## Should you cache at all

First try to remove the need: a missing index, an N+1 query, over-fetching, or a read replica is often cheaper than a second copy of the truth.

**Case: Wix removed its cache.** Early Wix ran two Tomcat servers with a replicated in-process Ehcache, added on the assumption that MySQL was slow. An editor release wrote corrupt site definitions. The team rolled back and repaired the database, yet users still saw broken sites, because the cache held the corrupt copies and had no way to inspect them. Restarting one server did not help: it copied the bad state back from its peer. Only stopping both cleared it, which meant downtime. They then measured MySQL and found sub-millisecond reads by primary key or index without joins, given enough memory, even on tables of over 100 million rows, and concluded they needed no cache ([Wix, To Cache or Not to Cache](https://www.wix.engineering/post/scaling-to-100m-to-cache-or-not-to-cache)). It does not transfer when the expensive part is a join, an aggregate, a remote call or sheer read volume.

Four questions from that post to answer before adding any cache: how is it invalidated, how do you *look at* a cached value, does the system survive an empty cache, and what does the cache itself cost per request? The second is the one people forget. Have a "show this key" and a "drop this key or family" command before launch.

Cache when most of these hold:
- The same item is read many times between changes. With write rate `w` and read rate `r` per key, write-invalidated caching tops out at `h = r / (r + w)`. At one write per read, that is 50%.
- The cache is much faster than the origin. A look-aside cache reduces average latency only if `h > L_cache / L_origin`. With 1 ms against 20 ms you need 5%; against a 2 ms indexed lookup you need 50%.
- Some staleness is acceptable, and you can state the bound in seconds and who is harmed by it.
- Access is skewed. Uniform access over a large keyspace gives a hit rate roughly equal to the fraction of data cached.

Do not cache, or be very careful, when:
- The read feeds a decision that must be correct: balance checks, stock decrement, permission revocation. Read the source of truth, or make the cached read advisory and re-check at commit.
- Every response is unique (highly personalised, ad hoc filters).
- The origin cannot survive a cold cache. The cache is then a **required dependency** and needs the availability work of a primary store. Decide this deliberately. See `failure-modes.md`.

The opposite design is worth knowing too. **Anti-caching** (DeBrabant et al., VLDB 2013, [notes](https://www.the-paper-trail.org/post/2014-06-06-paper-notes-anti-caching/)) makes memory the primary home of a row and disk the place for cold ones, so there is one copy and no coherence problem. The database keeps an LRU chain of *tuples*, and under memory pressure packs the coldest into a fixed-size block on disk. A transaction that touches evicted rows first scans for everything it will need, aborts, fetches those blocks in parallel, then restarts. Two lessons carry over to ordinary caches: evicting whole pages keeps cold rows that happen to sit beside hot ones, and updating the LRU chain for only a *sample* of accesses is enough, since hot items still reach the front. Costs: the location of every evicted row stays in memory, and blocks need compaction when only some rows are read back.

## Cache layers from client to disk

| Layer | Typical latency* | Who controls invalidation | Good for | Trap |
|---|---|---|---|---|
| Browser, mobile app | ~0 | Nobody, once sent. Only a new URL or expiry | Versioned assets, API GETs | You cannot recall a bad `max-age` |
| Service worker | ~0 | Your script | Offline shell, fast boot | Old worker keeps serving old app |
| DNS resolver | ~0-50 ms | TTL | Name lookups | Some resolvers stretch TTLs |
| CDN edge | 5-50 ms | Purge API, tags | Static files, public pages and APIs | Personal data cached under a shared key |
| Reverse proxy (Varnish, nginx) | 1-5 ms | Purge, ban, grace | Whole responses, collapsing duplicates | Cookies silently disable it |
| In-process | 50 ns-1 us | Per instance | Tiny, very hot, slow-changing data | N copies disagree; GC pressure |
| Shared remote (Redis, Memcached) | 0.2-1 ms same zone | Your code | Objects, sessions, counters | Network, serialisation, hot keys |
| Database buffer pool | ~us in memory, ~0.1 ms SSD | The database | Pages | Large scans evict the working set |
| Materialized view, summary table | Query time | Refresh policy | Aggregates | Refresh cost and lag |
| OS page cache | ~us | Kernel | Files, log segments | Dirty-page flush stalls |

*Orders of magnitude for reasoning. Measure your own.

Notes on the edge cases sources list as caches:
- **Kafka** retains a log and serves recent segments from the page cache; **Elasticsearch** builds a derived index. Neither is a cache in the evict-and-refill sense, but both are derived copies, so the same question applies: how does it lag, and how is it rebuilt?
- **Client caches** are where a large share of web wins are; measurements in `http-caching.md`. Slack's service worker, also in `http-caching.md`, is a client-side boot example.
- **Build caches** follow identical rules: the key is a hash of the inputs, so a miss is usually an input that differs without mattering. SoundCloud's Android team found three ([part 2 of its series](https://developers.soundcloud.com/blog/gradle-remote-build-cache-misses-part-2)): empty source directories, which Git ignores but Gradle counted; a generated file with the author's absolute path in a comment; and annotation processors that emitted lists in a different order on CI. They normalised the generated file and made the build *fail* on empty directories, because nobody read the wiki page. Average build time fell from 49.55 s to 36.84 s (26%) over four months in which the code also grew. The general method: take one request that should have hit, dump the key inputs on both sides, and diff them.

Every layer you add multiplies worst-case staleness: with independent TTLs, a value can be as old as the **sum** of the TTLs on the path. Browser 60 s + CDN 300 s + Redis 600 s allows 16 minutes. For HTTP, shared caches send `Age`, so downstream layers subtract time already spent; application layers do not do this unless you build it.

## What unit to cache

| Unit | Hit rate | Invalidation | Use when |
|---|---|---|---|
| Raw query result, key = hash(SQL + params) | Low, fragmented by parameters | Hard: any touched row affects unknown queries | Report-style queries with a TTL and tolerated lag |
| Row or entity by ID | High, shared by many pages | Easy: one write, one key | Default choice |
| Assembled object or view model | Medium | Must know every contributing entity | Expensive joins, fan-out calls |
| ID list + entities (two steps) | High | List and entities invalidate separately | Feeds, search results, category pages |
| Rendered fragment or page | High if anonymous | Tags or short TTL | Public content |
| Negative result ("not found") | n/a | On create | Lookups that often miss |

**ID list plus entities** is the most useful trick here: cache `feed:42 -> [9,7,3]` and `post:9` separately, then `MGET`. An edited post invalidates one key rather than every list holding it. Watch for the partial miss: load the missing IDs in one batched query, never one by one.

Avoid caching to local files on app servers. Copies diverge between instances, vanish on autoscale and complicate deploys. Local SSD is fine when it is a managed tier with a size cap over immutable files; `distributed-multitier.md` has the ClickHouse example and the point at which even that had to become a shared service.

## Key design

Pattern: `{service}:{schema_version}:{entity}:{id}[:{variant}]`, e.g. `cat:v3:product:8812:en-GB`.

- **Put everything that changes the answer into the key**: tenant, locale, currency, feature-flag cohort, permission scope, page size. A missing tenant or user ID is a data leak, not a stale read. Test it.
- **Leave everything else out.** Sort parameters, lower-case, drop tracking parameters. Unneeded dimensions multiply: 5 locales x 4 currencies x 3 experiments = 60 copies of each item.
- **Version the schema in the key.** During a rolling deploy, old and new code run together; unversioned entries crash or corrupt one of them. A version bump is a full cold start for that entity, so ramp it.
- Keep keys short but readable. 100 million keys at 40 extra bytes is 4 GB.
- Hash long or user-supplied keys (SHA-256, not a 32-bit hash: at 100,000 keys a 32-bit hash has about a 69% chance of at least one collision). Memcached caps keys at 250 bytes with no whitespace.
- Cluster co-location: `{user:42}:profile` and `{user:42}:prefs` share a Redis slot. Use sparingly, because it also concentrates load.

## Value encoding

- Measure serialisation. For multi-kilobyte objects, JSON encode and decode often costs more CPU than the network round trip. Protobuf, MessagePack or similar shrink both.
- Compress above roughly 1 KB with LZ4 or zstd. Below that, headers and CPU eat the gain. zstd with a trained dictionary helps many small, similar objects.
- Store an envelope: `{schema, created_at, source_version, soft_expiry, body}`. Without `source_version` and `soft_expiry` you cannot do safe fills or stale-serving later.
- Never deserialise native object formats (pickle, Java serialisation) from a shared cache: write access to the cache becomes code execution.
- Choose types on purpose: integers and enums instead of strings, UUIDs as 16 bytes instead of 36 characters.

**Case: shrink the data before adding nodes (Flipkart, 2021,** [part 2 of its series](https://blog.flipkart.tech/ratings-reviews-flipkart-part-2-574ab08e75cf)**).** Product reviews could be sorted and filtered by aspect and language. Each language x aspect x sort order had its own Redis sorted set of review UUIDs, about half a terabyte of index alone. Changes:
- A review is always read within its product, so a per-product integer replaced the UUID: about 2 bytes instead of 36.
- Identical orderings across languages were stored once, as were fields that do not depend on language.
- Lists became plain compressed integer arrays, sliced in application memory. No sorted sets were needed.
- Bodies were stored in binary (Avro) and compressed, and only the first 10 pages were cached.

A few terabytes became about 100 GB on three machines. That was small enough for an in-process Caffeine tier with a hit rate above 95% at sale peaks; p99 fell from 400 ms to 10 ms, and throughput per host rose about fivefold. Left open at the time: cold starts of that in-process tier, and pushing updates to every instance. It transfers when lists are short and read whole; keep the sorted set if one product has millions of entries or the order changes constantly.

> Source correction: the post calls paging a sorted set by index O(1). `ZRANGE` is O(log N + M). It also reports 1,000 review numbers in 0.3 KB; an *arbitrary* order of 1,000 distinct items needs about 1.07 KB, so expect that figure only for nearly sorted lists.

## Considerations checklist

1. Which goal: latency, protection, cost? What number proves success?
2. Read:write ratio and skew per key family, measured from logs.
3. Staleness bound per family, agreed with the product owner.
4. Read and write pattern (`patterns.md`) and invalidation path (`invalidation-ttl.md`).
5. Size of the working set, and what gets evicted first (`eviction.md`, `sizing-hit-rate.md`).
6. Behaviour when the cache is slow, down, or empty (`failure-modes.md`).
7. Isolation: separate instances for cache data and for data you cannot lose, since they need opposite eviction and persistence settings.
8. Security: tenant in key, TLS and ACLs, no PII beyond its retention period. Deletion requests must reach caches too.
9. Metrics: hit ratio per key family, misses/s, latency p50/p99, throughput, evictions/s, expirations/s, invalidations/s and their lag, memory used against limit, fragmentation, CPU of the busiest core, network in and out, connections.

A single global hit ratio hides everything. One popular family at 99.9% can mask a new family at 5%.

## Caching next to other API speedups

Order by cost and risk. Caching is rarely the first step.

| Technique | Fixes | Do it before caching? |
|---|---|---|
| Fix query, add index, remove N+1 | Slow origin | Yes |
| Connection pooling | Handshake per request (TCP + TLS + auth can be several round trips) | Yes |
| Pagination, preferably by cursor | Huge responses, memory spikes | Yes; it also makes responses cacheable |
| Payload compression | Transfer time on slow links | Usually; skip for tiny or already compressed bodies |
| Asynchronous logging and side effects | Disk or network I/O in the request path | Yes; bound the buffer and accept that a crash loses the tail |
| Caching | Repeated identical work | After the above |

Pooling trap: a pool too large moves the queue into the database. Little's law gives the size: 2,000 queries/s at 5 ms each needs 10 busy connections, plus headroom, not 500.

## Going further

- Trace-driven estimates before building: replay access logs through a simulator (`sizing-hit-rate.md`). [Allegro estimated cache efficiency from logged data](https://allegro.tech/2017/01/estimating-the-cache-efficiency-using-big-data.html).
- [Yelp on caching internal service calls](https://engineeringblog.yelp.com/2018/03/caching-internal-service-calls-at-yelp.html) and [DoorDash on standardising microservice caching](https://doordash.engineering/2023/10/19/how-doordash-standardized-and-improved-microservices-caching/): the organisational level, where one shared library beats thirty hand-rolled clients.
- Libraries: Guava and Caffeine, with their traps, under "Read-through" in `patterns.md`.
- Older overviews for vocabulary: [Horicky on design patterns](http://horicky.blogspot.com/2010/10/scalable-system-design-patterns.html), [Larson on systems at scale](http://lethain.com/introduction-to-architecting-systems-for-scale/), [Microsoft's caching guide](https://docs.microsoft.com/en-us/previous-versions/msp-n-p/dn589802(v%3dpandp.10)).
