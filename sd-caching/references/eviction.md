# Eviction and admission policies

Contents: [Choosing](#choosing-a-policy) · [Classic policies](#classic-policies) · [Scan-resistant and adaptive](#scan-resistant-and-adaptive-policies) · [TinyLFU](#tinylfu-and-w-tinylfu) · [FIFO revival](#the-fifo-revival) · [Size and cost aware](#size-and-cost-aware-policies) · [Redis](#eviction-in-redis) · [Memcached](#eviction-in-memcached) · [Diagnosing](#diagnosing-eviction-problems) · [Deeper](#deeper)

Eviction picks a victim when space runs out. **Admission** decides whether a new item deserves space at all. Many modern gains come from admission, because in typical workloads a large share of objects is requested once and never again.

## Choosing a policy

| Workload | Policy | Why |
|---|---|---|
| Unknown, general web objects | LRU, or W-TinyLFU if the library has it | LRU is safe; W-TinyLFU is rarely worse |
| Stable popularity (catalogue, top content) | LFU with decay | Bursts do not displace steady favourites |
| Mixed with batch scans or crawlers | SLRU, 2Q, ARC, W-TinyLFU, S3-FIFO | One-time reads cannot flush the hot set |
| Popularity shifts fast (news, live events) | LRU, or LFU with short decay | Undecayed LFU protects yesterday's stars |
| Cyclic scan slightly larger than the cache | MRU or random | LRU gets a 0% hit rate here |
| Objects vary hugely in size (CDN, blobs) | Size-aware | One 1 GB file displaces a million 1 KB ones |
| Everything has a meaningful TTL | TTL-first, then LRU | Expired data is free space |
| Extreme throughput, many cores | FIFO variants, CLOCK, random sampling | No lock or list move on a hit |

A policy change moves the hit rate by a few points; more memory or a better key moves it more. Evaluate with your own trace (`sizing-hit-rate.md`) before arguing about algorithms.

## Classic policies

**LRU (least recently used).** A hash map plus a doubly linked list: a hit moves the node to the head, eviction takes the tail, both O(1). Weak spots: one scan flushes it, and each hit writes shared state, so the lock becomes the bottleneck on many cores.

```python
class LRU:
    def __init__(self, cap): self.cap, self.d = cap, OrderedDict()
    def get(self, k):
        if k not in self.d: return None
        self.d.move_to_end(k); return self.d[k]
    def put(self, k, v):
        self.d[k] = v; self.d.move_to_end(k)
        if len(self.d) > self.cap: self.d.popitem(last=False)
```

**LFU (least frequently used).** Evicts the lowest access count. O(1) is possible with a list of frequency buckets. Two traps: *pollution* (an item popular last month never leaves) and *cold-start unfairness* (a newcomer has count 1 and is evicted before it can prove itself). Real implementations decay counts and give newcomers a head start.

**FIFO.** Evicts the oldest *insertion*, ignoring access. No work on a hit. On its own it usually trails LRU. It also shows Belady's anomaly: more memory can occasionally mean more misses.

**LIFO.** Evicts the newest *insertion*. Almost never right.

**MRU (most recently used).** Evicts what was just touched. Right for loops: scanning blocks 1..N repeatedly with room for N-1, LRU always evicts the block needed next.

**Random replacement.** No metadata. Surprisingly close to LRU on skewed traffic, and immune to scan pathologies. Sampling a few and evicting the worst of them (what Redis does) gets near true LRU.

**CLOCK (second chance).** FIFO in a ring with one reference bit: the hand clears set bits and evicts the first clear one. Approximates LRU with no list movement. PostgreSQL's buffer manager uses a clock-sweep with a small usage counter.

**TTL.** Expiry, not replacement. It bounds staleness and frees space as a side effect, but it does not tell you what to drop when memory is full and nothing has expired. Lists of "eviction strategies" often include it, along with two-tier caching, which is a topology (`distributed-multitier.md`). One such list ([January 2025](https://blog.algomaster.io/p/7-cache-eviction-strategies)) is still useful for teaching, because it traces LRU, LFU and FIFO by hand on a cache of three entries. Read one line with care: it credits LRU with keeping *frequently* used items. LRU looks only at the last access, so one scan of cold keys pushes out an item read a thousand times.

> Source correction: one source says FIFO and LIFO evict by order of *access*. They go by order of insertion. Eviction by access order is LRU and MRU.

## Scan-resistant and adaptive policies

**SLRU (segmented LRU).** New items enter a *probationary* segment. A second hit promotes to *protected*. Overflow from protected drops back to the head of probationary rather than out. One-hit items never touch the protected data. Caffeine caps protected at 80%; tune it for your trace.

**2Q.** A short FIFO for first-timers, a main LRU, and a *ghost* list of recently evicted keys (no values). A miss found in the ghost list goes straight to main.

**ARC.** Two LRU lists (seen once, seen repeatedly) plus a ghost list for each. A ghost hit shifts the size balance toward that side, so it tunes itself. It was patented by IBM, which kept it out of some projects; the original US patent is reported to have expired, but have a lawyer confirm if it matters. ZFS uses a variant.

**LIRS.** Ranks by the gap between the last two accesses rather than by recency. Strong on loops, harder to implement.

**InnoDB's midpoint insertion** is SLRU in practice: new pages enter at 3/8 from the tail (`innodb_old_blocks_pct` = 37) and are promoted only if touched again after `innodb_old_blocks_time` (1,000 ms), so a table scan does not empty the buffer pool.

## TinyLFU and W-TinyLFU

TinyLFU ([paper, arXiv 1512.00727](https://arxiv.org/abs/1512.00727)) is an *admission filter*. On a miss with a full cache, compare the estimated frequency of the candidate with that of the victim, and keep the more popular one.

Making it cheap:
- **Count-min sketch** with 4-bit counters: several hashes per key, increment, take the minimum. A few bytes per cached entry instead of a full history.
- **Doorkeeper**: a Bloom filter absorbs first occurrences so one-hit items never use sketch counters.
- **Aging**: after a sample of W accesses, halve every counter. Old popularity fades geometrically.

Pure TinyLFU rejects new items that arrive in a burst. **W-TinyLFU** adds a small LRU *window* in front; items leaving it face the filter before entering an SLRU main region. Recalled, not in the article below: the window starts at 1% in Caffeine, which then **hill-climbs** its size on the observed hit rate, growing it for recency-heavy traffic.

**Concurrency, the part to copy** ([design of Caffeine, by its author, 2016](http://highscalability.com/blog/2016/1/25/design-of-a-modern-cache.html)). In most policies a read is a write to shared state. Splitting the lock by key helps little, because hot keys make some stripes contended. Caffeine borrows the commit log idea:
- Do the hash-table operation at once; record the policy update in a buffer and replay it in batches under a try-lock.
- **Read buffer:** striped ring buffers, with the stripe chosen by *thread*, not key, so a popular entry does not create contention. If a buffer is full the record is dropped and the value still returned. Losing some read history barely matters, since hot items are recorded often anyway.
- **Write buffer:** a queue that must not lose anything; each write schedules a drain.
- Events can replay out of order, so each entry carries a small life-cycle state machine to avoid dangling references.
- Reported cost: reads scale linearly with cores at about 33% of the bare hash table's throughput; writes pay about 10%.

**Expiry without a heap.** If all entries share one duration, a queue in write order (time to live) or access order (time to idle) is already sorted by expiry, so expiry is O(1). Per-entry durations need a priority queue, a timer wheel or a sweeper. Prefer a few fixed TTL classes in process.

Ristretto (Go) and Moka (Rust) follow similar ideas.

## The FIFO revival

- **S3-FIFO (SOSP 2023)**: a small FIFO (about 10%), a main FIFO (about 90%) and a ghost FIFO. An item leaving the small queue moves to main only if it was hit again; otherwise only its key goes to the ghost. A hit just sets a 2-bit counter.
- **SIEVE (NSDI 2024)**: one queue, one visited bit, and a hand that moves from tail to head, evicting the first unvisited item. Survivors stay in place, unlike CLOCK. Very little code. It is not scan-resistant, so its authors pitch it for web workloads rather than block I/O.

The insight is *quick demotion*: throw out one-hit items fast. The gain in multi-core throughput comes from not touching shared state on a hit.

## Size and cost aware policies

Object hit ratio and **byte hit ratio** are different goals. Evicting large objects raises the first and lowers the second. Protecting a database wants object hits; saving CDN egress wants byte hits.

- **GDSF**: `priority = L + frequency * cost / size`; evict the minimum and set `L` to the evicted priority, which ages the rest. `cost` can be recompute time, so a 2-second report outranks a 2 ms lookup.
- **AdaptSize (NSDI 2017)**: admits with probability `e^(-size/c)` and tunes `c`.
- **LHD (NSDI 2018)**: ranks by expected hits per byte per unit of time.
- Simple version: do not cache objects over a size limit, and keep separate pools per size class or cost class.

## Eviction in Redis

Policies in `maxmemory-policy` ([docs](https://redis.io/docs/latest/develop/reference/eviction/)):

| Policy | Candidates | Use |
|---|---|---|
| `noeviction` (default) | None; writes fail with OOM | Queues, locks, sessions you must keep |
| `allkeys-lru` | All | Default choice for a pure cache |
| `allkeys-lfu` | All | Stable popularity; scan-heavy traffic. Redis 4+ |
| `allkeys-random` | All | Uniform access |
| `volatile-lru`, `-lfu`, `-random` | Keys with a TTL | Mixed instance; prefer to split it |
| `volatile-ttl` | Keys with a TTL, soonest first | You encode value in the TTL |
| `allkeys-lrm`, `volatile-lrm` | Least recently *modified* | Redis 8.6+. Reads do not refresh age |

`volatile-*` behaves like `noeviction` when no key has a TTL. That is a classic outage: someone writes keys without expiry, memory fills, writes start failing.

**Approximation.** Redis samples `maxmemory-samples` keys (default 5) and keeps a pool of the best candidates. Raising it to 10 gets very close to true LRU for more CPU.

**LFU detail.** Each key has 24 bits: a 16-bit last-decay time in minutes and an 8-bit logarithmic counter. New keys start at 5. A hit increments with probability `1 / ((counter - 5) * lfu-log-factor + 1)`. With the default factor 10 the counter saturates at 255 after about a million hits. `lfu-decay-time` (default 1) is the number of minutes per decrement. Inspect with `OBJECT FREQ key`. Raise it when keys are read slowly but steadily, so that their counts do not decay between reads.

**Cost of eviction.** It runs inline before commands that add memory. If you insert faster than you evict, or evict a 10-million-element set, latency jumps. `lazyfree-lazy-eviction yes` moves large frees to a background thread. In Redis it still defaults to `no`; Valkey 8.0 and later defaults the `lazyfree-*` family to `yes`.

**Protected keys.** Redis 8.12 adds `BLESS SET key NO-EVICT` for individual keys. Before that, use a separate instance.

Replica output buffers and AOF buffers are not counted toward the eviction limit (`mem_not_counted_for_evict`), so leave room below physical memory.

## Eviction in Memcached

Eviction happens **within a slab class**, so memory can be free elsewhere while your size class evicts. Modern versions use a segmented LRU (HOT, WARM, COLD, optional TEMP) with a background crawler that removes expired items. See `memcached.md`.

## Diagnosing eviction problems

| Symptom | Cause | Fix |
|---|---|---|
| Hit rate falls at 02:00 nightly | Batch job or crawler scans through the cache | Bypass the cache for batch reads; LFU or SLRU |
| Evictions high, hit rate fine | Evicting one-hit items: healthy | Leave it |
| Evictions high, hit rate falling | Working set outgrew memory | Add memory, shrink values, check the miss-ratio curve |
| No evictions, hit rate low | TTL too short, or key fragmentation | Look at expirations and distinct keys per entity |
| `OOM command not allowed` | `noeviction`, or `volatile-*` without TTLs | Set the policy; audit keys lacking a TTL |
| Latency spikes with evictions | Freeing big keys inline | Lazy free; split big keys |
| Memory full but few keys | Fragmentation, client buffers, one big key | `INFO memory`, `MEMORY DOCTOR`, `redis-cli --bigkeys` |

Useful number: **eviction age** = idle time of victims. If typical victims were untouched for 3 days, memory is plentiful. If for 40 seconds, the cache is churning.

## Deeper

- **Belady's MIN** evicts the item used farthest in the future: the offline optimum for equal-size items. Compare your policy with it to see how much is left to gain. With variable sizes the optimum is NP-hard to compute.
- **Learned policies** (LRB, NSDI 2020; Meta's CacheLib work) approximate Belady with ML features. They pay off at CDN scale, where a point of byte hit rate is worth the CPU.
- Read an implementation: `evict.c` in [Redis](https://github.com/redis/redis), `BoundedLocalCache.java` in Caffeine.
- libCacheSim is an open-source simulator that covers most policies here. Check its repository for current support.
