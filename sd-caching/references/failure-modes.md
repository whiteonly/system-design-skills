# How caches fail: stampede, penetration, avalanche, crash, hot and big keys

Contents: [Name the failure](#name-the-failure-first) · [Stampede](#stampede-one-hot-key-expires) · [Avalanche](#avalanche-many-keys-expire-together) · [Penetration](#penetration-the-key-exists-nowhere) · [Crash](#crash-the-cache-is-down-or-cold) · [Hot keys](#hot-keys) · [Big keys](#big-keys) · [Client-side failures](#client-side-failures) · [Alerts and drills](#alerts-and-drills)

## Name the failure first

| Name | Trigger | Signature in metrics | First-line fix |
|---|---|---|---|
| Stampede (breakdown, dog-pile, thundering herd) | One hot key expires or is deleted | Many identical queries at once | Single flight; serve stale |
| Avalanche | Many keys expire together, or a flush | Broad miss spike | TTL jitter; load limiting |
| Penetration (cache miss attack) | Requests for keys that do not exist | Low hit rate, database returns empty | Validate input; negative cache; filter |
| Crash | Cache unreachable or restarted empty | Hit rate to 0, or timeouts | Bounded fallback; load shedding; HA |
| Hot key | One key exceeds a shard's capacity | One node at 100% CPU or NIC, others idle | Local cache; key replicas |
| Big key | One huge value | Latency spikes, network bursts | Split it; `UNLINK`; compress |

> Source correction: one source uses "thundering herd" for many keys expiring together. Most literature uses it, like stampede, for many clients rushing one resource, and calls mass expiry an avalanche. Terms vary between teams, so ask which one is meant.

## Stampede: one hot key expires

Concurrent duplicate loads = request rate x load time. At 2,000 rps with a 500 ms query, one expiry starts **1,000 identical queries**, which slow the database, lengthen the load, and invite more.

Solutions, cheapest first:

**1. Single flight per process.** The first caller loads; the rest wait on its result. With 50 instances the worst case falls from 1,000 to 50, often enough on its own.
```go
v, err, _ := group.Do(key, func() (any, error) { return loadAndFill(ctx, key) })
```
Traps: one slow leader blocks all followers, so give followers a timeout. In Go the leader's cancelled context fails everybody, so detach it. Do not share mutable results.

**2. Lease or lock across processes.** One holder loads; others poll or serve stale. Use the lease scripts in `patterns.md`. This is an *efficiency* lock: if two holders occasionally load, nothing breaks, so a single-node `SET NX PX` is fine. Correctness locks belong in sd-consistency-transactions.

**3. Stale while revalidate.** Keep the value past its soft expiry, serve it, refresh once in the background. No one waits. This is the best default for hot keys. An explicit delete defeats it, so on invalidation *mark stale* rather than delete, if old data is tolerable for a few hundred milliseconds.

**4. Probabilistic early refresh (XFetch).** Each reader may volunteer to refresh before expiry, more likely as expiry nears. No locks.
```python
# delta: seconds the last load took, stored with the value; beta=1 by default
if time.time() - delta * beta * math.log(1.0 - random.random()) >= expiry:
    refresh()
```
`log` of a number in (0,1] is zero or negative, so the term moves "now" forward by a random amount scaled to the load cost. Source: Vattani, Chierichetti and Lowenstein, "Optimal Probabilistic Cache Stampede Prevention", VLDB 2015. Works best at high request rates.

**5. No expiry on hot keys, refreshed by a job or by events.** Reliable for a known, small list. If the refresher dies, data goes stale without a miss to reveal it, so store and alert on the refresh time. Keep an *eviction-safe* home for them too: no TTL does not mean Redis will not evict the key.

Proxies have this built in: nginx `proxy_cache_lock on` with `proxy_cache_use_stale updating` and `proxy_cache_background_update on`; Varnish coalesces requests and has grace mode.

## Avalanche: many keys expire together

Causes: bulk load with one TTL, `FLUSHALL`, a key-version bump, a slot or node loss, or midnight expiry (`EXPIREAT` end of day).

- Jitter TTLs. Check the resulting reload rate, not just that jitter exists (`invalidation-ttl.md`).
- Limit concurrent origin loads **globally per dependency**, with a semaphore or adaptive limiter. This is the control that works for every cause, including those you did not foresee.
- Prioritise: when the limiter is saturated, serve checkout and drop recommendations.
- Roll out version bumps by percentage: 1%, 10%, 50%, 100%, watching origin load. Read the old version as a fallback during the ramp.

## Penetration: the key exists nowhere

Every request for a nonexistent key misses the cache and reaches the database. It may be an attacker walking random IDs, a crawler, or a client bug.

1. **Reject impossible input** before any lookup: format, length, range, signed or encrypted IDs. A checksum in the ID rejects random guesses for free.
2. **Cache the absence** with a short TTL and a distinct marker. Weakness: an attacker using *unique* random keys fills memory with markers. Put markers in a separate, size-capped cache.
3. **Existence filter.** A Bloom filter says "definitely not" or "probably yes".

Bloom sizing: bits per element = `-ln(p) / (ln 2)^2`, hashes `k = bits * ln 2`.

| p | Bits per element | k | 100 M keys |
|---|---|---|---|
| 1% | 9.59 | 7 | 120 MB |
| 0.1% | 14.38 | 10 | 180 MB |

What the simple version leaves out:
- A false positive still reaches the database: at 1% and 50,000 bogus rps, 500 rps get through. Negative-cache those.
- **New keys must be added before they are readable**, or real users get "not found". Add to the filter first, then insert the row. A missed add is a false *negative* for the system.
- Standard filters cannot delete. Rebuild periodically from the database, or use a counting or cuckoo filter.
- Exceeding design capacity raises the false-positive rate quickly. Monitor fill, or use a scalable filter.
- Place it in process (fast, needs distribution) or in Redis (`BF.RESERVE`, `BF.EXISTS`; in core from Redis 8, earlier through the RedisBloom module).

4. **Rate-limit** clients with a high not-found ratio (sd-traffic-management, sd-security-identity).

## Crash: the cache is down or cold

Arithmetic comes first. At 50,000 rps and 98% hits, the database normally sees 1,000 rps. Without the cache it sees 50,000. If its limit is 5,000, no fallback code will save you; you can serve **10%** of traffic and must choose which.

**Fallback policy, in order:**
1. Short timeouts: about 20-50 ms for a same-zone cache, one retry at most.
2. Circuit breaker on the *cache client*, per node, so a hanging node does not hold every request thread. A gradual one is kinder to the origin than on/off: Uber counts errors per node in a sliding window and skips a share of requests proportional to the count, tripping fully only at the maximum.
3. A small in-process cache, even 1-5 s, absorbs the hottest keys.
4. Go to the origin through a **concurrency limiter** sized to what it can truly take.
5. Beyond that, degrade: stale copy, default value, reduced page, or fast 503 with `Retry-After`.

> Source correction: the advice that a circuit breaker should stop services reaching both the cache and the database turns a cache failure into a full outage. Break the path to the failed cache, and *limit* the path to the database rather than cutting it.

**Metastable failure.** After the trigger has gone, the system can stay down: an empty cache means a slow database, so loads time out, so nothing is ever cached, so it stays empty. Retries add to it. Exits: shed load to well below normal, let fills finish even after the client has gone, warm, then ramp up. (Bronson et al., "Metastable Failures in Distributed Systems", HotOS 2021.)

**Partial loss.** 10 nodes, 95% hit rate, one node lost: misses go from 5% to 5% + 9.5% = 14.5%, or **2.9x the database load**. Fewer, larger nodes make this worse. Provision the origin for the loss of at least one node.

**Prevention:** replicas with automatic failover across zones, a spare "gutter" pool with short TTLs that takes over failed nodes' keys (from the Facebook memcache paper), and warm-up (`distributed-multitier.md`). Do not reboot or resize every node at once.

**Fallback to another node has its own trap**: if clients rehash a dead node's keys onto neighbours, the extra load can take those down in turn, and returning nodes serve old data.

## Hot keys

One key lives on one shard. More shards do not help. A single Redis primary handles on the order of 100,000 simple ops/s without pipelining (benchmark yours), and the network often saturates first: 100 KB x 20,000 rps = 2 GB/s = 16 Gbit/s.

**Detect.** Redis 8.6+: `HOTKEYS START METRICS 2 CPU NET COUNT 10`, then `HOTKEYS GET`, `STOP`, `RESET`; it samples by CPU time and network bytes. Older: `redis-cli --hotkeys` (needs an LFU policy). `MONITOR` slows a busy server badly, so use it for seconds only, if at all. Best of all, count in the client library with a top-K sketch, since that sees every shard. For Memcached, sniff packets (`memcached.md`). A key can turn hot in two ways: more requests, or the same requests for a value that suddenly grew. Rank by bytes as well as by count. Box names the usual triggers as a runaway background job, a code change, and one customer's unusual activity.

**Fix reads:**
- In-process cache with a 1-5 s TTL. With 100 instances and a 1 s TTL, 500,000 rps becomes at most 100 rps to Redis. Usually sufficient.
- **Key replicas** (smearing): store `k#0..k#9`, read a random one, invalidate all ten. Etsy describes [cache smearing](https://codeascraft.com/2017/11/30/how-etsy-caches/).
- Read replicas, accepting lag.

**Fix writes** (a viral like counter): shard into `cnt:{id}:0..15`, increment a random one, sum on read, and cache the sum. Or aggregate in process and flush every second.

**Automate it.** Detection should switch on local caching for a key within seconds, because celebrity traffic does not wait for an on-call engineer.

## Big keys

A rule of thumb: strings over 10 KB deserve a look and over 1 MB are a problem; collections over about 5,000-10,000 elements need care.

Why they hurt: Redis runs commands one at a time, so a slow command blocks everyone.
- `DEL` of a collection with millions of elements frees each one on the main thread. Use `UNLINK`.
- `HGETALL`, `SMEMBERS`, `LRANGE 0 -1` are O(N) and fill the output buffer. Use `HSCAN`, `SSCAN`, `HMGET`.
- A 5 MB value read 100 times a second is 500 MB/s = 4 Gbit/s.
- It blocks slot migration while the key is serialised, unbalances shards, and cannot be split by adding nodes.
- Expiry or eviction of one frees it inline unless lazy freeing is on.
- For the effect on AOF, RDB and fork, see `redis-operations.md`.

**Find:** `redis-cli --bigkeys` (largest per type by element count), `--memkeys` (by bytes), `MEMORY USAGE key SAMPLES 0` for one key, or parse an RDB file offline. Valkey 8.1+ has `COMMANDLOG` types for large requests and large replies.

**Fix:** split by range or hash (`cart:42:{0..7}`), page a list into chunks, compress, store the body in object storage and cache a pointer, or trim on write (`LTRIM`, `XADD MAXLEN ~`). Migrate by writing both forms, reading new then old, and removing the old with `UNLINK`.

**Prevent:** reject oversized values in the client library. It is much easier than cleaning up later.

## Client-side failures

- **Pool exhaustion**: a slow cache holds connections, threads queue, and healthy endpoints fail too. Use separate pools and deadlines.
- **Reconnect storm**: thousands of clients reconnect with TLS after a failover and saturate the CPU. Use backoff with jitter and a connection cap.
- **Timeout below tail latency**: every slow reply becomes a miss plus a reconnect, adding load. Set it above p99.9 of a healthy cache. A fixed number ages badly, so Uber's cache layer [adjusts it continuously](https://www.uber.com/en-IN/blog/how-uber-serves-over-40-million-reads-per-second-using-an-integrated-cache) to the observed P99.99 under a fixed ceiling: about 0.01% of calls are cut off and go to the database. Keep the ceiling, or a slowing cache teaches the client to wait longer.
- **Wrong node list**: clients with different server lists read and write different nodes, which looks like random staleness.
- **Poisoned entry**: one bad value crashes every reader. Treat a decode failure as a miss, delete the key, count it.
- **Large multi-get fan-out**: with 100 keys over 50 nodes the request is as slow as the slowest node. If each has a 1% chance of being slow, `1 - 0.99^50 = 39%` of requests are slow.

## Alerts and drills

Alert on: misses/s against origin capacity, origin queue time, limiter rejections, busiest node's CPU and network against the median node, evictions/s change, cache client timeout rate, age of the oldest refresh for pinned keys.

Drill in a load test, then in production at low traffic: (1) kill one node, (2) flush one shard, (3) add 100 ms latency to the cache, which is usually worse than killing it, (4) bump a key version at 1%. Write down the traffic level the origin survives with no cache. If nobody knows that number, that is the first finding.

[Trivago learning Redis the hard way in production](http://tech.trivago.com/2017/01/25/learn-redis-the-hard-way-in-production/) is a field report (listed, not opened). General overload control is in sd-reliability.
