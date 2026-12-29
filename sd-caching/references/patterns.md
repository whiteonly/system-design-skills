# Read and write patterns, with their races

Contents: [Choosing](#choosing-a-pattern) · [Cache-aside](#cache-aside) · [Read-through](#read-through) · [Write-through](#write-through) · [Write-around](#write-around) · [Write-back](#write-back-write-behind) · [Refresh-ahead](#refresh-ahead) · [The race catalogue](#the-race-catalogue) · [Fixes with code](#fixes-with-code) · [Integrated caches](#integrated-caches) · [Verifying a design](#verifying-a-design)

## Choosing a pattern

A design picks one read pattern **and** one write pattern.

| Pattern | Side | Who talks to the database | Staleness | Data loss risk | Pick when |
|---|---|---|---|---|---|
| Cache-aside | Read | Application | Until invalidated or TTL | None | Default. Works with any store, survives cache loss |
| Read-through | Read | Cache or library | Same | None | Many services need identical logic; you want built-in request collapsing |
| Write-through | Write | Cache, synchronously | Small, not zero | None | Data is read soon after it is written |
| Write-around | Write | Application, skipping the cache | Until old entry goes | None | Written far more often than read (logs, uploads) |
| Write-back | Write | Cache, later | Database lags the cache | **Yes** | Very high write rates that merge well: counters, presence, view counts |
| Refresh-ahead | Read | Cache, before expiry | Bounded by refresh period | None | A small, predictable hot set with a slow origin |

Common pairings:
- **Cache-aside + write to DB then delete the key.** The standard answer. This is write-around plus explicit invalidation.
- **Read-through + write-through.** Clean when one library or service owns all access.
- **Cache-aside + refresh-ahead for the top keys.** When p99 matters.

> Source corrections, to a short [comparison of five patterns (2023)](https://newsletter.systemdesign.one/p/caching-patterns): it lists cache-aside, read-through, write-through, write-back and write-around as alternatives, but the first two are read paths and the rest write paths. It credits write-through with consistency; see the limits below. And it keeps write-back for data whose durability does not matter, which is true only while the buffer is plain memory; with a durable log as the buffer it is an ordinary asynchronous write.

What flips the default: if writes are immediately re-read by the same user, prefer updating the cache with a versioned write. If the origin cannot absorb the write rate, consider write-back, or a queue in front of the database, which is usually safer (see sd-messaging-events).

## Cache-aside

The application looks in the cache, loads from the database on a miss, stores the result, returns it. Only requested data is cached, and the cache failing does not stop reads.

```python
def get_user(uid):
    key = f"user:v2:{uid}"
    try:
        raw = cache.get(key)                 # client timeout ~20-50 ms, no long retries
    except CacheError:
        return load_with_limit(uid)          # bounded concurrency, see failure-modes.md
    if raw == NEGATIVE:
        return None
    if raw is not None:
        return decode(raw)
    user = db.fetch_user(uid)
    ttl = jitter(600) if user else 30        # short TTL for "not found"
    cache.set(key, encode(user) if user else NEGATIVE, ex=ttl)
    return user
```

Costs: a miss is three sequential steps (lookup, load, store). Do the store asynchronously if the write latency shows. A new or replaced node starts empty. Stampede protection is your job.

> Source correction: the widely copied sample passes a format string and the ID as two arguments to `cache.get`, so it never builds the right key, and it stores without a TTL. Always set a TTL, even when you invalidate explicitly: it is what bounds the damage when an invalidation is lost.

> Source correction: the read function in a 2026 [lesson on caching strategies](https://algomaster.io/learn/system-design/caching-strategies) stores the database result even when it is empty, then tests the cached value with `is not None`. If the client library returns the stored empty value as `None`, a missing product looks like a miss each time and always reaches the database. The `NEGATIVE` marker above prevents that. The same lesson describes write-through as cache first, database second; see the correction under [Write-through](#write-through).

**Write side: database first, then delete.** Delete rather than set, because:
- two concurrent writers can apply database and cache updates in opposite orders and leave the older value cached (race R3);
- deleting twice is harmless;
- you do not pay to build values that nobody reads.

Set instead of delete only with a version check, or when a miss on that key would be a stampede.

## Read-through

The caller asks only the cache; the cache calls a registered loader on a miss. Same staleness as cache-aside; the difference is **where the logic lives**. In-process libraries such as Guava and Caffeine provide this, with one load per key per process:

```java
LoadingCache<Long, User> users = Caffeine.newBuilder()
    .maximumWeight(64L << 20).weigher((Long k, User u) -> u.sizeBytes())
    .expireAfterWrite(Duration.ofMinutes(10))
    .refreshAfterWrite(Duration.ofMinutes(1))   // serves old value while one thread reloads
    .recordStats()
    .build(id -> repo.load(id));
```

Behaviour that surprises people, from the [Guava cache guide](https://github.com/google/guava/wiki/CachesExplained) (Caffeine's API is modelled on it):
- **`refreshAfterWrite` is lazy.** It only makes an entry *eligible*; the next read triggers the reload. Pair it with a longer `expireAfterWrite`, so that an entry nobody reads can expire instead of being served very old to the next visitor. In Guava the refresh is asynchronous only if you override `reload`.
- **A failed refresh is silent.** The old value stays and the exception is logged and swallowed. Alert on refresh failures yourself.
- **Guava does not remove expired entries on time.** Cleanup happens in small steps during writes, and occasionally reads. In a cache that is rarely written, schedule `cleanUp()`.
- **Weights are computed once**, when the entry is created. A value that grows later is not re-weighed. Entries can also be evicted slightly before the size limit is reached.
- **`weakKeys` compares keys with `==`**, not `equals`. Soft values are discouraged in favour of a size limit, because their eviction depends on garbage collection.
- **Removal listeners run inline by default** in Guava, so closing a connection there slows ordinary cache calls. Make them asynchronous.
- **`getAll` loads one key at a time** unless you override `loadAll`. That is a hidden N+1.
- If the loading thread is interrupted, *every* waiter on that key gets the exception.
- Test expiry with an injected `Ticker`, not with `sleep`.

[Caffeine](https://github.com/ben-manes/caffeine/) 3.x needs Java 11 or later; use 2.x below that. It is the usual choice for new JVM code, and ships adapters for Guava and JCache plus a trace simulator.

Plain Redis and Memcached do not read through by themselves; a proxy, a library or a managed product has to do it. A shared cache that all nodes use is "global" by topology, but who fills it is a separate choice.

Watch: loader exceptions (cache them briefly or every caller retries), loader timeouts, and loaders that call back into the same cache (deadlock or recursive-update errors in some libraries).

## Write-through

A write goes to the cache layer, which writes the database synchronously before acknowledging. Reads after writes are warm. Write latency is the sum of both.

It fills the cache with data nobody may read (use a TTL), and new nodes are empty until keys are written again (pair with cache-aside or read-through).

> Source correction: sources describe write-through as fully consistent and never stale. That holds only when **one serialisation point per key** orders both writes. With two systems and no shared transaction, a crash between the writes or two concurrent writers leaves them different. If the cache is updated first and the database write then fails, readers see a value that was never committed. Write the database first, then the cache, conditionally on version.

DynamoDB Accelerator (DAX) is a known managed read/write-through example: it writes the table first and then its item cache. Its query cache is separate and is not updated by item writes, so check that behaviour in the current docs before relying on it.

## Write-around

Writes go only to the database. Reads fill the cache. It avoids polluting the cache with cold writes. The first read after a write misses, so it suits data that is rarely read back at once.

By itself it does **not** keep the cache fresh: an entry cached before the write stays stale until its TTL. "Write-around plus cache-aside keeps data current" is true only if the write also deletes the key.

## Write-back (write-behind)

Acknowledge once the cache has the write; flush to the database later, in batches. Gains: low write latency, absorbed bursts, and coalescing. If a counter is bumped 1,000 times per second and flushed each second, the database sees 1 write instead of 1,000.

What you must build:
- **Durable buffer.** Redis replication is asynchronous, so a failover can lose acknowledged writes. Use a log (Kafka, Redis Streams with AOF, or a table) if loss matters.
- **Dirty tracking** that survives eviction. If the eviction policy can drop a dirty key, you lose data silently. Use `noeviction`, or store dirty state elsewhere.
- **Ordered, idempotent flush** per key: write absolute values with a version, or increments with a batch ID.
- **Backpressure.** If the database falls behind, dirty data grows until memory runs out. Cap it and slow the writers.
- **Reader rules.** Anything reading the database directly (analytics, other services) sees the past.

Crash-safe counter flush: move the live hash aside atomically, then apply it with an idempotency key.

```
RENAME views:{live} views:{live}:batch:1717        # atomic; new increments start a new hash
-- worker: HGETALL the batch, then in ONE database transaction:
--   INSERT INTO flushed(batch_id) VALUES (1717);   unique key: a repeat aborts
--   UPDATE posts SET views = views + ? WHERE id = ?;
UNLINK views:{live}:batch:1717                      # only after commit
```
`RENAME` fails if the key is missing, so treat that as an empty batch. On start-up, look for leftover batches and process them first. In a cluster both names must share the hash tag, as above.

A loss window of N seconds is often fine for likes, never for orders or money.

## Refresh-ahead

Reload an entry before it expires so readers never wait. Three forms:
1. **On access near expiry**: if remaining TTL is below a threshold, return the current value and start one background reload. Cold keys cost nothing.
2. **Scheduled**: a job refreshes a known list (home page, top 1,000 products). Simple and predictable. If the job stops, entries expire, so alert on refresh age.
3. **Predictive prefetch**: load what will probably be asked next, such as page 2, or the items in a search result. Measure precision = prefetched items used / prefetched items. Low precision adds origin load and evicts useful data.

**Case: eBay item pages, 2020** ([source](https://tech.ebayinc.com/engineering/prefetch-caching-of-ebay-items/)). Most item-page visits come from search results. While the search service is still building its answer, it asynchronously asks for the top 5 or 10 items to be rendered into Memcached, and flags them so that the item service knows to look there. The user's reading time hides the work. Those few items covered about 70% of search-to-item traffic, a hit saved about 400 ms, and above-the-fold rendering improved about 10% overall. What made it safe:
- **TTL from behaviour:** a few minutes, set from how long people stay on a results page.
- **Validate on read:** the entry stores the item and user state, and is rejected if the seller revised the item, or the sign-in state, locale or the user's relation to the item changed.
- **Do not prefetch** what will change at once, such as auctions ending in minutes.
- **Fail open:** no replicas and no persistence, a 15 ms read budget, and any miss takes the normal path.

The entries are per user, so nobody else reuses them. Sharing the common part across users was listed as the next step, and is where to start if you have fewer servers to spend.

A key hit less than about once per refresh period gains nothing, so refresh only what is hot.

## The race catalogue

`v1` is the old value, `v2` the new.

**R1. Stale fill (the classic cache-aside race).**
```
Reader: miss -> SELECT returns v1 ............................ SET v1   <- stale until TTL
Writer:                          COMMIT v2 -> DEL key
```
Needs a miss that overlaps a write, and a reader slower than the writer's commit plus delete. Rare per request, routine at scale. GC pauses and slow serialisation widen it.

**R2. Delete before commit.** The writer deletes, a reader misses and re-caches v1, then the writer commits v2. Far likelier than R1. The same bug appears when code invalidates **inside** the transaction. Invalidate in an after-commit hook.

**R3. Set after write, reordered.** Writer A commits v1, writer B commits v2, B sets the cache, A sets the cache. v1 stays.

**R4. Replica lag.** The writer commits on the primary and deletes the key. A reader misses, loads v1 from a lagging replica and caches it. The delete happened in the right order and it still went stale.

**R5. Lost invalidation.** The process dies, or the cache is unreachable, between commit and delete.

**R6. Failover resurrection.** The delete is acknowledged by the Redis primary, which dies before replicating it. The promoted replica still holds v1. The same can happen when clients temporarily fail over to a backup pool and later return to nodes with old data.

**R7. Multi-key skew.** Two related keys invalidate at different moments, so a reader combines old and new. Cache them as one value, or put a shared version in both.

| Fix | R1 | R2 | R3 | R4 | R5 | R6 |
|---|---|---|---|---|---|---|
| Delete after commit | | Yes | Yes (no set) | | | |
| Leases (with delete after commit) | Yes | Yes | Yes | Partly | | |
| Versioned set | Yes | Yes | Yes | Yes | | Partly |
| Delayed second delete | Mostly | Mostly | | If delay > lag | | |
| Change data capture (CDC) from the log | | Yes | Yes | If read after apply | Yes | |
| Short TTL | Bounds all of them | | | | | |

## Fixes with code

### Versioned set

Give each row a monotonic version (a `version` column bumped in the same transaction, not a wall-clock timestamp). Store it with the value and refuse to go backwards. On invalidation write a **tombstone carrying the new version**, so a late v1 fill is refused.

```lua
-- KEYS[1]=hash key; ARGV: version, body ('' = tombstone), ttl_ms
local cur = tonumber(redis.call('HGET', KEYS[1], 'v') or '-1')
local new = tonumber(ARGV[1])
if new < cur then return 0 end
if new == cur and ARGV[2] == '' then return 0 end   -- never blank out a live value of the same version
redis.call('HSET', KEYS[1], 'v', ARGV[1], 'b', ARGV[2])
redis.call('PEXPIRE', KEYS[1], ARGV[3])
return 1
```
A reader that finds an empty body treats it as a miss. The tombstone TTL must exceed the longest possible fill plus replica lag; a minute is typical. Lua numbers are doubles, so versions are exact only up to 2^53. This handles R4 because a lagging replica returns a lower version than the tombstone. If the entry was evicted, protection for that key is gone, so keep the TTL backstop.

### Leases

Facebook's memcache paper ([Scaling Memcache at Facebook, NSDI 2013](https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/nishtala)) introduced these: a miss hands out a token, only its holder may fill, and a delete voids it. One mechanism fixes both stale fills and stampedes. In Redis:

```lua
-- READ   KEYS: value, lease   ARGV: token, lease_ms
local v = redis.call('GET', KEYS[1])
if v then return {'HIT', v} end
if redis.call('SET', KEYS[2], ARGV[1], 'NX', 'PX', ARGV[2]) then return {'FILL'} end
return {'WAIT'}
```
```lua
-- FILL   KEYS: value, lease   ARGV: token, body, ttl_ms
if redis.call('GET', KEYS[2]) ~= ARGV[1] then return 0 end   -- voided or expired: do not store
redis.call('SET', KEYS[1], ARGV[2], 'PX', ARGV[3])
redis.call('DEL', KEYS[2])
return 1
```
```
UNLINK {user:42}:v {user:42}:lease      # INVALIDATE, after commit
```
`WAIT` callers sleep 20-50 ms with jitter and retry, or serve a stale copy. Set the lease longer than the p99.9 load time. If it expires early, the fill is simply refused, which is safe. Both keys need one hash tag in a cluster. Memcached's meta protocol has this built in (`memcached.md`).

### Delayed double delete

Delete, then delete again after a delay longer than replica lag plus the slowest fill, e.g. 1-2 s. It is a heuristic: easy to add to old code, no guarantee. Send the second delete through a durable delayed queue, not an in-memory timer.

### Invalidate from the database log

Tail the binlog or WAL (Debezium, Maxwell or similar) and delete keys as commits appear. It cannot be forgotten by a code path, and it survives crashes (R5). It adds lag, usually well under a second but unbounded when the pipeline stalls, so monitor it. Combine: the application deletes at once for freshness, CDC deletes again for certainty. Details in `invalidation-ttl.md`.

### Read your own writes

After a user writes, for a few seconds route that user's reads to the primary or bypass the cache, or return the new state in the write response and let the client show it. Cheaper than making the cache consistent for everybody.

## Integrated caches

Putting the cache inside the data access layer lets one team solve the races once. Consider this once several teams have hand-written the same invalidation code. Facebook's TAO (USENIX ATC 2013) is a graph-aware write-through cache in front of MySQL.

**Case: Uber CacheFront** ([Uber, February 2024](https://www.uber.com/en-IN/blog/how-uber-serves-over-40-million-reads-per-second-using-an-integrated-cache)). Docstore is Uber's MySQL-based database. Each team ran its own Redis and its own invalidation, and a region failover met a cold cache. Uber put Redis behind the stateless query layer, so clients changed nothing. Over 40 million reads/s used it at the time of writing. One of the largest early use cases ran above 6 million rps; serving it from storage would have needed about 60,000 CPU cores, against 3,000 Redis cores with the cache. P75 latency fell 75% and P99.9 by more than 67%. (The post gives that use case's hit rate as 99% in one place and 99.9% in another. That is a tenfold difference in misses, so do not size from it.)

Decisions worth copying:
- **Start with the commonest simple query.** Point reads by primary key were over half of traffic, so only those were cached first.
- **Opt-in per database, table or request.** An eater's cart bypasses the cache; a restaurant menu uses it.
- **CDC does the invalidation.** An update with a `WHERE` filter does not reveal which rows it hits until it has run, so the write path cannot know what to delete. A binlog consumer deletes or upserts the rows, which cut staleness from minutes (default TTL 5 minutes) to seconds, and only committed data is ever seen.
- **Versioned set in Lua.** Reader fills and CDC writes race, so a script compares row timestamps and keeps the newer one. Prefer a counter if two updates can share a timestamp.
- **An explicit invalidate call after a point write** for callers that must read their own writes. It cannot cover filtered updates.
- **Shadow comparison.** Some cached reads are compared with the database and mismatches are emitted as metrics. They report 99.99% consistency.
- **Shard the cache by a different key from the database.** Losing one Redis cluster then spreads its misses over all database shards instead of flooding one.
- **Adaptive timeouts and a proportional breaker**: `failure-modes.md`. **Cross-region warming by key**: `distributed-multitier.md`.

It does not transfer to a small estate: it needs an owned query layer, a CDC pipeline and a team on call for both.

**Data grids** (Hazelcast, Ignite, Infinispan) offer read-through, write-through and write-behind as configuration. In Hazelcast one property, `write-delay-seconds`, switches a map store from write-through (0) to write-behind (above 0), so a one-character change can introduce data loss; review it like code ([Hazelcast, 2020](https://hazelcast.com/blog/a-hitchhikers-guide-to-caching-patterns/)). Two traps from [a 2014 Hazelcast introduction](http://www.slideshare.net/tmatyashovsky/from-cache-to-in-memory-data-grid-introduction-to-hazelcast): a map store must not call distributed map operations, or it can deadlock; and write-behind updates happen outside the cache transaction, so they can conflict with another program writing the same table.

> Source correction: the Hazelcast post recommends read-through and write-through as the solid defaults and says they free the code from failure handling. The handling moves into the cache provider; the crash window between two systems remains. It also illustrates refresh-ahead with CDC. CDC is push-based updating triggered by a change; refresh-ahead is triggered by time or access.

> Source note: the AWS link often cited for lazy loading against write-through ([ElastiCache strategies](http://docs.aws.amazon.com/AmazonElastiCache/latest/UserGuide/Strategies.html)) now lands on the general product introduction, which says nothing about strategies.

## Verifying a design

- **Measure inconsistency.** Sample 0.1% of hits, re-read from the primary, compare versions, and emit mismatch rate and staleness age. Without this number, "the cache is consistent" is a guess. Re-check after a delay before counting a mismatch, or in-flight writes look like bugs.
- **At scale, check on change instead of sampling reads**: Meta's Polaris, and a small version of it, are in `invalidation-ttl.md`.
- **Test the race.** Pause a reader between load and set (fault injection or a debugger hook), commit a write, resume, assert the cache is not v1.
- **Model it.** A TLA+ or similar model of one key, two readers and one writer is under 100 lines and finds R1-R4 quickly.
- Open problem: strict linearizability through a cache needs either synchronous invalidation of every copy or leases that delay writes. That is why most systems settle for bounded staleness. For consistency models themselves see sd-consistency-transactions.
