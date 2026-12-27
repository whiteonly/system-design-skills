# Redis: speed, data structures, use cases and memory

Contents: [What it is](#what-redis-is-today) · [Why it is fast](#why-redis-is-fast) · [Data types](#data-types-and-when-to-use-them) · [Use cases](#use-cases-with-commands-and-caveats) · [Atomicity and pipelining](#atomicity-scripting-and-pipelining) · [Pub/Sub and Streams](#pubsub-and-streams) · [Memory tuning](#memory-tuning) · [Slow commands](#commands-that-hurt) · [Deeper](#deeper)

Persistence, replication, Sentinel and Cluster are in `redis-operations.md`. Version facts were checked against redis.io and the Redis and Valkey repositories in December 2026; check current docs for anything newer.

## What Redis is today

An in-memory server of typed data structures, with optional disk persistence. It can be a cache, a session store, a coordination point or a small primary database. Being durable *enough* depends on configuration, not on the product name.

- **Licence:** BSD through 7.2; RSALv2 or SSPLv1 from 7.4; from 8.0 AGPLv3 is a third option. **Valkey** is the BSD-licensed fork from 7.2.4 under the Linux Foundation, and several cloud vendors offer it. Compatible for core commands, but diverging: check features on both sides.
- **Modules:** Redis 8 folds search, JSON, time series and probabilistic types into the open-source distribution. RedisGraph has been retired, and RedisAI and RedisGears are no longer the recommended path. Older "Redis modules" lists still mention them.
- Alternatives with the same protocol: KeyDB, Dragonfly (multi-threaded, shared-nothing), and managed services.

## Why Redis is fast

1. **Memory.** RAM access is ~100 ns against ~100 us for a random SSD read (1,000x) and several ms for a spinning disk.
2. **One command-execution thread.** No locks, no context switches between commands, natural atomicity. The work per command is often under a microsecond, so the CPU is rarely the limit for small commands; system calls and network are.
3. **I/O multiplexing.** `epoll` or `kqueue` lets the event loop serve thousands of sockets.
4. **Suitable data structures.** Compact encodings for small collections, skip lists for ordered data, incremental rehashing so a growing table never stalls for long.
5. **A simple protocol** (RESP), cheap to parse, with pipelining.

The single thread explains the main operational rule: **one slow command delays every client.** A 50 ms `KEYS *` is a 50 ms outage.

Not strictly single-threaded: background threads close files, fsync and free memory; since 6.0 `io-threads` can parallelise socket reads, parsing and writes (off by default, `io-threads 1`). Command execution stays on the main thread. Consider I/O threads when CPU is dominated by networking or TLS and you have 4 or more cores; otherwise add shards.

Pipelining matters more than any of that. At 0.5 ms round trip, one connection issuing sequential commands gets 2,000 ops/s. In batches of 50 it can reach about 100,000.

## Data types and when to use them

| Type | Internal encoding | Good for | Complexity notes |
|---|---|---|---|
| String | int, embstr (≤44 bytes), raw | Cached blobs, counters, locks | `GET`, `SET`, `INCR` O(1); max 512 MB |
| Hash | listpack, then hash table | Objects with fields, carts | `HGET` O(1), `HGETALL` O(N) |
| List | quicklist of listpacks | Queues, recent items | Ends O(1), middle O(N) |
| Set | intset, listpack, hash table | Uniqueness, tags, relations | `SINTER` O(N*M) worst case |
| Sorted set | listpack, then skip list + hash table | Rankings, time indexes, rate limits | `ZADD`, `ZRANK` O(log N) |
| Bitmap (string) | Raw bits | Daily activity flags | `SETBIT` O(1), `BITCOUNT` O(N) |
| HyperLogLog | Sparse or dense, up to 12 KB | Unique counts | 0.81% standard error |
| Stream | Radix tree of listpacks | Event logs with consumer groups | `XADD` O(1) |
| Geo | Sorted set of geohashes | Nearby search | O(N + log M) |
| JSON, time series, Bloom, cuckoo, top-K, count-min, vector set | Module types; in core from Redis 8 | Documents, metrics, filters, similarity | See docs |

Small collections use the compact encoding until they pass a threshold: hash 512 entries or a 64-byte value; sorted set and set 128 entries or 64 bytes; integer-only sets 512. Conversion is **one way**: one long value converts the key, and it does not convert back. Check with `OBJECT ENCODING key`. Defaults vary by version (older releases used 128 for hashes).

## Use cases with commands and caveats

| Use | Commands | What the short version leaves out |
|---|---|---|
| Cache | `SET k v EX 600` | `patterns.md`, `failure-modes.md` |
| Session | `HSET sess:x ...`, `EXPIRE` | Use a `noeviction` instance; decide what a failover may lose |
| Lock | `SET lock token NX PX 30000`, release by compare | Efficiency only. For correctness you need fencing tokens: sd-consistency-transactions |
| Counter | `INCR`, `HINCRBY` | A retry after a timeout double counts |
| Rate limiter | `INCR` + `EXPIRE` in a script, or ZSET window | `INCR` then a crash before `EXPIRE` blocks a user forever: make it atomic. sd-traffic-management |
| ID generator | `INCRBY ids 1000` to reserve a block | Async replication: after failover, IDs can **repeat**. Skip ahead on promotion, or use Snowflake-style IDs |
| Shopping cart | `HINCRBY cart:42 sku 1` | Durable carts belong in a database |
| Retention, daily actives | `SETBIT active:2026-12-26 uid 1`, `BITOP AND` | Size follows the **highest** ID: 100 M IDs = 12.5 MB per day even if ten are active. Sparse IDs or hashes: use a set or HLL. Redis 8.12 adds opt-in Roaring bitmaps |
| Unique visitors | `PFADD`, `PFMERGE`, `PFCOUNT` | Approximate; cannot list members |
| Queue | `LMOVE src processing LEFT RIGHT` | Plain `LPOP` loses the job if the worker dies. Prefer Streams, or a real broker |
| Leaderboard | `ZADD`, `ZREVRANK`, `ZRANGE ... REV` | Ties sort by member name. Encode time in the score for first-come order; doubles are exact to 2^53 |
| Social relations | `SINTERCARD`, `SISMEMBER` | Large set operations block; cap them |
| Exact membership, huge set | `SADD seen:{low bits} id` | Memory per encoding below |
| Approximate membership | Bloom filter | About 1 false positive in a million costs 29 bits per ID |
| Dedup, idempotency | `SET req:id 1 NX EX 86400` | Eviction or failover forgets it: back it with a unique constraint |

### Recipe: protecting a database from expensive queries

[A 2024 walkthrough](https://newsletter.systemdesign.one/p/redis-use-cases) chains several of these uses into one admission path, which is more useful than any of them alone:

```
request -> cache by query hash -> hit: answer
                               -> miss: XADD to a stream -> worker takes a permit
                                          got it: run query, fill cache, XACK
                                          none left: requeue with a growing delay
```

It suits reports and dashboards, where the caller can poll or be notified; an interactive read should fail fast instead. What to add before building it:
- **A plain lock permits one holder.** To allow N queries, use a semaphore: a sorted set of holder ids scored by expiry, trimmed, counted and added to in one script.
- **Streams have no delayed delivery.** Keep postponed jobs in a sorted set scored by due time and move the due ones back with a script. Cap the attempts.
- **Collapse equal queries.** Identical misses queue identical jobs; `SET job:<hash> 1 NX EX 60` before the `XADD` stops that.
- **A query hash hides what it depends on.** No row change can find that key, so rely on a short TTL or tags (`invalidation-ttl.md`). Hash the normalised query, its parameters **and** the tenant or permission scope; otherwise one customer is shown another's result.

> Source correction: the walkthrough says a single thread means no locks are needed. That holds for one command or script. A `GET`, a decision in your code and a `SET` still race with other clients. Its limiter, a hash of counters counted down and then reset, also needs an expiry per field (`HEXPIRE`) or a scheduled reset; one key per window is simpler.

Atomic fixed-window limiter:
```lua
local n = redis.call('INCR', KEYS[1])
if n == 1 then redis.call('PEXPIRE', KEYS[1], ARGV[1]) end
return n
```

### Redis as a job queue: how it fails

**Case: Slack, 2017** ([source](https://slack.engineering/scaling-slacks-job-queue-687222e9d100)). 1.4 billion jobs a day, peaking at 33,000/s, on Redis lists. A slow database slowed the workers, the queue grew, and Redis hit its memory limit. New jobs were refused. Worse, *taking* a job also needed memory, because it was moved to an in-flight list, so the queue stayed stuck after the database recovered and had to be freed by hand.

What made it fragile:
- The buffer was RAM, so its size in *minutes of backlog* was small. Compute yours: `free memory / (net inflow x job size)`. At 10 GB free, 2 KB jobs and 10,000 jobs/s of excess, it is about 8 minutes.
- More workers meant more polling, so scaling up execution loaded the thing already overloaded.
- The chosen structures made dequeue cost grow with queue length: the longer the queue, the slower it drained.
- Every client connected to every Redis host.

The fix was to put Kafka *in front of* Redis instead of replacing it. Producers write to Kafka through a small HTTP gateway; a relay copies jobs to Redis at a configured rate, advances its Kafka offset only after Redis accepts, and retries while Redis is down. Backlog now sits on disk, and existing workers did not change. They rolled out with double writes and a relay that dropped its output, compared counts at each hop, and sent a heartbeat job through all 1,600 partitions every minute.

They accepted a small loss risk: the gateway waited for the Kafka leader only, and unclean leader election was enabled. Do not copy that for payments. The relay also re-encoded JSON, and Go and PHP escape characters differently, which matters if anything hashes or compares the payload.

Rules: alert on backlog in minutes to full, not on memory percent; keep a reserve so that consumers can always run; use a disk-backed log once a consumer outage may outlast that buffer (sd-messaging-events). [GitHub on moving persistent data out of Redis](https://githubengineering.com/moving-persistent-data-out-of-redis/) is related (listed, not opened).

**Hash or JSON string for an object?** Hash when you update or read single fields; string when you always read it whole (one allocation, compressible). Field-level TTL: `HEXPIRE` from Redis 7.4 and Valkey 9.0.

## Atomicity, scripting and pipelining

- **Pipeline:** saves round trips; other clients' commands can interleave. Keep batches to some thousands, since replies are buffered in memory.
- **`MULTI`/`EXEC`:** commands run without interleaving. There is **no rollback**: if the third command fails on a wrong type, the others stay applied.
- **`WATCH`:** optimistic check; `EXEC` returns null if a watched key changed. Poor under contention.
- **Lua (`EVALSHA`) and Functions (7.0+):** atomic and can branch. A long script blocks the server. Declare every key in `KEYS`, because Cluster requires them in one slot.
- **Compare-and-set without Lua:** `SET k v IFEQ old`, `IFDEQ digest` and `DELEX` from Redis 8.4.
- A client timeout does not mean the command did not run. Make retried writes idempotent.

## Pub/Sub and Streams

**Pub/Sub** delivers at most once. No storage: a disconnected or slow subscriber loses messages, and one whose output buffer passes the limit (32 MB hard, or 8 MB for 60 s by default) is disconnected. In a cluster, ordinary Pub/Sub floods all nodes; sharded Pub/Sub (`SPUBLISH`, 7.0+) stays within a slot's shard. Good for cache invalidation hints and presence, not for events you must process.

**Streams** store entries, and consumer groups track pending ones: `XADD`, `XREADGROUP`, `XACK`, `XAUTOCLAIM` for dead workers. At-least-once, so consumers must be idempotent. Bound the length with `XADD k MAXLEN ~ 1000000 * ...`. Everything stays in RAM and durability is that of Redis, so for long retention or replay choose Kafka (sd-messaging-events).

**Keyspace notifications** are Pub/Sub too, and an expiry event fires when Redis *deletes* the key, which may be later than its TTL. Do not build a scheduler on them.

**How keys expire:** lazily on access, plus an active cycle that samples keys with a TTL several times a second. Expired but untouched keys can hold memory for a while.

## Memory tuning

Work in this order:

1. **Measure.** `INFO memory`: `used_memory`, `used_memory_rss`, `mem_fragmentation_ratio`, `used_memory_dataset`. Then `redis-cli --bigkeys` and `--memkeys`. `MEMORY USAGE key`. For a full picture parse an RDB dump by key prefix.
2. **Delete what you do not need.** Keys without TTL are the usual surprise.
3. **Shrink values:** drop fields, use a binary format, compress above ~1 KB.
4. **Shrink overhead:** every top-level key costs tens of bytes beyond its data. Bucket small pairs into hashes:
   ```
   SET media:1155315 939       ->   HSET media:1155 315 939
   ```
   About 1,000 fields per bucket needs `hash-max-listpack-entries 1000`, trading a little CPU per lookup for a large saving. [Instagram's post](https://engineering.instagram.com/storing-hundreds-of-millions-of-simple-key-value-pairs-in-redis-1091ae80f74c) is the well-known example, and [Wattpad](http://engineering.wattpad.com/post/23244724794/store-more-stuff-memory-optimization-in-redis) covers similar ground. You lose per-pair TTL unless you use hash-field expiry. Redis 8.10 adds *compact hashes*, which store shared field names once.
5. **Allocator fragmentation.** Ratio above ~1.5 with a large dataset: `activedefrag yes` (off by default; starts at 100 MB and 10% waste). A ratio below 1 means the OS is **swapping**: fix at once.
6. **Client memory.** Slow readers and huge pipelines grow output buffers. Set `maxmemory-clients` (Redis 7+), e.g. `5%`.

**What each structure costs.** Deliveroo stored 10 million random 128-bit IDs, as 32-character hex, to answer "seen before?" ([benchmark, January 2017](https://deliveroo.engineering/2017/01/19/optimising-membership-queries.html)):

| Layout | Overhead per ID beyond the 32 bytes | Check-and-add |
|---|---|---|
| One key per ID (`SETNX`) | 63 bytes plus the key prefix | Fastest |
| Few large hashes or sets | ~70 bytes | Set ~5% slower, hash ~10% |
| Few large sorted sets | ~122 bytes | 10-25% slower |
| Many small hashes, under 512 fields | Close to zero at about 76 IDs per hash | Up to 15% slower near the limit |
| One set per ID | 194 bytes for each set | Worst case |

Decisions from it:
- Bucketing into compact hashes cut storage by about 65%. Too many buckets loses it again, since each key has its own cost.
- It works only if the total stays within about 10x of the plan; otherwise buckets outgrow the threshold and all convert. Put the bucket count in the key name so that you can migrate.
- If you only want to spread keys, use a few hundred plain sets: simpler to monitor and faster to restore.
- Store the 16 raw bytes, not 32 hex characters. That halves the payload before any trick.

Absolute numbers are from 2017 Redis with a single-threaded Ruby client. Small sets also have a compact form since then (see the threshold list above), so re-measure.

> Source correction: the post estimates 80 MB for a Bloom filter with a one-in-a-million error. The standard formula gives 28.8 bits per element, or 36 MB for 10 million IDs.

Recent releases have cut per-key overhead: see [Valkey 9.1 memory efficiency](https://valkey.io/blog/9.1-memory-efficiency/), and Redis 8.12's new encoding for large sorted sets. An upgrade may be the cheapest optimisation. Benchmark with your own data.

Transparent huge pages should be off for Redis (`never` or `madvise`): with copy-on-write they turn a small write into a 2 MB page copy.

## Commands that hurt

| Command | Problem | Instead |
|---|---|---|
| `KEYS *` | O(all keys) | `SCAN` |
| `HGETALL`, `SMEMBERS`, `LRANGE 0 -1` on big keys | O(N), large reply | `HSCAN`, `SSCAN`, ranges |
| `DEL` big key | Inline free | `UNLINK` |
| `FLUSHALL` | Blocks, and drops everything | `FLUSHALL ASYNC`; block it with ACLs |
| `SORT`, `SUNION`, `ZUNIONSTORE` on big inputs | CPU | Precompute, or run on a replica |
| `MONITOR` | Large slowdown | `SLOWLOG`, `HOTKEYS`, client metrics |
| Long Lua | Blocks | Smaller steps |

`SLOWLOG` records only execution time (10 ms threshold by default; lower it to 1 ms), not queueing or network. For the rest: `LATENCY DOCTOR` after `CONFIG SET latency-monitor-threshold 50`, `redis-cli --latency`, and `--intrinsic-latency 60` run on the server for host jitter.

## Deeper

- Source order for reading: `ae.c` (event loop), `server.c` (`call`, `processCommand`), `dict.c` (incremental rehash), `listpack.c`, `t_zset.c`, `evict.c`, in the [Redis repository](https://github.com/redis/redis).
- [Redis documentation](https://redis.com/) and [Redis University](https://university.redis.com/).
- **Scale case: Twitter, 2014** ([talk summary](http://highscalability.com/blog/2014/9/8/how-twitter-uses-redis-to-scale-105tb-ram-39mm-qps-10000-ins.html)). In one datacenter, timelines used about 40 TB, 30 million qps and over 6,000 instances; a B-tree type used about 65 TB, 9 million qps and over 4,000. Why Redis and not Memcached: a timeline is a large list with tiny appends and small page reads, and read-modify-write of whole blobs would fill the network (100,000 ops/s x 1 KB is already about 0.8 Gbit/s). Persistence was off.
  - A timeline held in one contiguous compact list needed a large reallocation on each growth, evicting many small timelines to make room, so write latency was unpredictable. They built a linked list of fixed-size compact blocks. Stock Redis lists have worked this way since quicklist arrived (3.2, recalled), so use stock lists today.
  - Their two custom types locked them to a fork of Redis 2.4 while 2.8 was current. Prefer a module, a script or a separate service to a fork.
  - Under a hard container memory limit, fragmentation gets the process killed. They reserved 10-20% extra. A cache that *rejects* requests at its limit degrades better than one that dies.
- Open questions: single-threaded shards against shared-nothing multi-threading; fork-free snapshots; memory-efficient indexes for tiny objects.
