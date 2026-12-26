# Sizing and hit-rate mathematics

## Predict the hit rate from popularity

Web object popularity is often close to Zipf: the item of rank `i` gets a share proportional to `1 / i^α`. Real `α` is commonly 0.6 to 1.2. Estimate yours: plot log(count) against log(rank) and fit the slope over the middle.

Hit rate for 1,000,000 equal-size items, calculated here. "Ideal" caches exactly the most popular items (perfect LFU). "LRU" uses the Che approximation.

| Cached share | α=0.6 ideal / LRU | α=0.8 ideal / LRU | α=1.0 ideal / LRU | α=1.2 ideal / LRU |
|---|---|---|---|---|
| 0.1% | 6 / 1 | 21 / 10 | 52 / 40 | 82 / 76 |
| 1% | 16 / 6 | 36 / 23 | 68 / 59 | 91 / 88 |
| 5% | 30 / 17 | 52 / 39 | 79 / 72 | 95 / 93 |
| 10% | 40 / 26 | 61 / 49 | 84 / 78 | 97 / 95 |
| 20% | 52 / 39 | 71 / 61 | 89 / 84 | 98 / 97 |

Lessons:
- "Cache 20% and get 80%" holds only near α = 1. At α = 0.6 it gives about 39% with LRU.
- Policy matters most when the cache is small and the skew mild. At α = 1.2 it hardly matters.
- Returns are logarithmic: each doubling of memory adds a roughly constant number of points until the working set fits.

These figures assume static popularity, no TTL and no writes. Treat them as an upper bound.

## The Che approximation

For LRU of `C` items with request rate `λ_i` for item `i`, there is a *characteristic time* `T_C`, roughly how long an untouched item survives. Solve numerically:

`Σ_i (1 - e^(-λ_i * T_C)) = C`, then `h_i = 1 - e^(-λ_i * T_C)` and `h = Σ λ_i h_i / Σ λ_i`.

`T_C` is also the **eviction age** you can measure in production. Rule: *if your TTL is much shorter than the eviction age, TTL sets your hit rate and more memory is wasted. If it is much longer, memory sets it.* Check this before buying nodes.

TTL-side formulas are in `invalidation-ttl.md`.

## Miss-ratio curves from real traffic

A miss-ratio curve (MRC) plots miss ratio against cache size, and is the right input for a sizing decision.

- **Stack distance (Mattson, 1970).** For each access, count the distinct keys touched since the previous access to the same key. LRU of size `C` hits exactly when that distance is below `C`. One pass yields the whole curve.
- **SHARDS (FAST 2015).** Keep only keys with `hash(key) mod P < R` and scale distances by `P/R`. Sampling by *key*, not by request, preserves reuse. Rates around 1% or below are usually accurate.
- **Live alternative.** Track a ghost list of recently evicted keys and count misses that would have hit with X% more memory.

```python
def sampled(key, rate=0.01):
    return int.from_bytes(hashlib.blake2b(key.encode(), digest_size=8).digest(), "big") < rate * 2**64
# feed sampled keys to an LRU simulator whose capacity is rate * C
```
Look for the **knee**. If the curve is still falling steeply at your current size, add memory. If flat, spend effort on TTLs, key design or invalidation. Use a trace of at least several times the eviction age, including a weekly peak.

## Memory sizing, worked

20 million items, 40-byte keys, 500-byte values, Redis with a TTL:

1. Per item: 40 + 500 + ~100 bytes overhead (hash table entry, object header, string headers, expiry entry, allocator rounding) = 640 bytes. Overhead varies by version, and recent Redis and Valkey releases have cut it, so **load a sample and use `MEMORY USAGE`**.
2. Dataset: 20,000,000 x 640 = 12.8 GB.
3. Fragmentation at 1.2: 15.4 GB.
4. Headroom of 30% for copy-on-write during snapshots, replication and client buffers: 15.4 / 0.7 = **21.9 GB of RAM per copy**.
5. With one replica: 43.9 GB in total.

Set `maxmemory` near the dataset target, not near the RAM size. For small values overhead dominates: a 10-byte value under a 40-byte key with 100 bytes of overhead is 7% payload. Packing helps (`redis-data-structures.md`).

## Throughput and node count

Size for the tightest of four limits, then add failure headroom:

| Limit | Estimate |
|---|---|
| Memory | dataset / usable memory per node |
| CPU | peak ops/s / safe ops per shard (plan at about 50-60% of the benchmarked maximum) |
| Network | ops/s x average value size x 8, both directions, plus replication |
| Connections | instances x pool size x shards |

Example: 600,000 reads/s of 2 KB values. Network = 1.2 GB/s = 9.6 Gbit/s. At 60,000 ops/s planned per shard you need 10 shards. Each carries 0.96 Gbit/s, so a node with 1 Gbit/s *sustained* is already full. Cloud instances often advertise a burst figure, so check the baseline.

Then test N-1: losing one of 10 shards moves 11% more load to each survivor if the keys are redistributed, and raises origin load as worked out in `failure-modes.md`.

Prefer several medium shards to a few huge ones: faster fork, faster resync, smaller blast radius. Keeping a Redis shard below roughly 25 GB is a common operating guideline, not a limit.

## Is it worth the money

`value = (origin_cost_per_request * hits) - cache_cost - engineering_cost`

A cache that raises the hit rate from 98% to 99% halves origin load even though it sounds like one point. One that goes from 40% to 41% cuts it by 1.7%. Always convert to **misses removed**.

Marginal test for a memory increase: `misses_saved/s = rps * (missratio(C) - missratio(C + ΔC))`. Compare its worth with the price of ΔC.

## Measuring hit rate honestly

- Redis: `keyspace_hits / (keyspace_hits + keyspace_misses)` from `INFO stats`. It is cumulative since restart, so use deltas. It is server-wide, and `EXISTS` on an absent key counts as a miss.
- Client-side counters per key family are better. Separate hit, stale hit, negative hit, miss, error, bypass.
- With two tiers: `h_total = h1 + (1 - h1) * h2`. L1 at 60% and L2 at 90% give 96%. The L2 figure alone looks worse once L1 absorbs the easy hits, so do not read that as a regression.
- Weight by load cost. 99% on cheap lookups and 50% on a 3-second report is a bad cache.

- Report per request *and* per user or tenant. In Facebook's 2015 browser-cache study 25.5% of requests missed, yet 44.6% of users were seen with an empty cache. The method is in `http-caching.md`.
- Layered caches change the popularity curve: each layer absorbs the head, so the next sees flatter traffic and gains less from the same memory. Measure `α` at the layer you are sizing. Facebook studied this for photos ([announcement, 2014](https://code.facebook.com/posts/220956754772273/an-analysis-of-facebook-photo-caching/)); the page only lists the questions, so take the figures from the SOSP 2013 paper.

[Allegro](https://allegro.tech/2017/01/estimating-the-cache-efficiency-using-big-data.html) estimated efficiency from logged data (listed, not opened).

## Common sizing errors

- Sizing on total data rather than on the working set per TTL window.
- Averaging value size when the distribution has a long tail. Use the sum, or size classes.
- Forgetting that a replica doubles cost and that the fork needs spare memory.
- Testing with uniform random keys, which gives a pessimistic hit rate and hides hot shards. Use a recorded trace or a Zipfian generator.
- Testing with an already warm cache only.

## Deeper

Breslau et al., "Web Caching and Zipf-like Distributions" (INFOCOM 1999); Che, Tung and Wang (2002) for the approximation; Yang et al., "A large scale analysis of hundreds of in-memory cache clusters at Twitter" (OSDI 2020), which comes with open traces and is a good reality check on TTLs, object sizes and write-heavy clusters.
