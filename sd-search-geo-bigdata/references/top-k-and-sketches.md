# Top-K, trending and probabilistic sketches

## Scoping top-K

- **Exact or approximate?** Payouts need exact. "Trending" does not.
- **Window**: all time, tumbling (per hour), or sliding (last 60 minutes, moving each minute)?
- **K and cardinality**: top 100 of 10,000 items is a hash map. Top 100 of 1 billion needs design.
- **Dimensions**: global only, or by country × category? Each adds a separate top-K.
- **Freshness and read rate.**

First check: 10 M distinct keys at about 50 bytes each is 500 MB. **An exact hash map often fits.** Use sketches when key space × dimensions × windows does not.

## Architecture

```
events → log partitioned by item → counters per partition (exact or sketch + heap)
       → each emits its local top K' per minute → merger → store top K per window → API (cached)
raw events → lake → nightly exact recount → corrects published history
```

**Partition by item, not at random.** Then each item's full count is on one worker, and the global top K is contained in the union of local top Ks: exact with K' = K. With random partitioning, an item moderately popular on every worker can be missed.

**Hot items** (one video with 10% of traffic) overload a partition. Pre-aggregate at the producer or first stage for 1 to 10 s, so a million events become one `+1,000,000`. This two-stage approach fixes skew without breaking correctness.

**Sliding windows**: keep one bucket per minute, and window sum = add the newest, subtract the expired. For 60 minutes at 10 M active keys the worst case is 600 M counters, so use sketches per bucket or accept tumbling windows. Lazy trick: maintain exact counts only for candidates seen in recent local top lists.

**Serving**: results are tiny (K × windows × dimensions). Store in Redis or a table and cache for the refresh interval. A Redis sorted set (`ZINCRBY`, `ZREVRANGE`) alone handles up to some millions of members and around 10^5 updates/s per node, so it is a fair first version. Trim the tail, one key per time bucket, `ZUNIONSTORE` for windows. Leaderboards with "my rank" fit it well: `ZREVRANK` is O(log n).

**SQL version**: at moderate volume, `GROUP BY item ORDER BY count() DESC LIMIT 100` on an OLAP store with a minute rollup is the whole system. See [real-time analytics](real-time-analytics.md).

## Trending is not top-K

Top-K by volume always shows the same giants. Trending means *unusually high now compared with expected*.

| Score | Formula | Behaviour |
|---|---|---|
| Ratio | now / baseline | Noisy for small counts: 1 → 10 is 10× |
| Smoothed ratio | (now + a) / (baseline + a) | Good simple start |
| z-score | (now − μ) / √(σ² + ε) | Handles noisy items |
| Poisson | (now − λ) / √λ | Good for counts |
| Exponential decay | s = s · 2^(−Δt/h) + 1 | One number per item, no windows |
| Gravity (Hacker News style) | votes / (age_h + 2)^1.8 | Ranks fresh posts |

**Decay without rewriting every item**: store score in log or scaled time. Add `2^((t − t0)/h)` per event, never decay the old ones; order is preserved because all scores share the factor `2^(−(now − t0)/h)`. Reset t0 periodically to avoid overflow.

Example: with a half-life of 6 hours, 1,000 events now equal 16,000 events from 24 hours ago (2^4 = 16).

Production needs: minimum volume and minimum distinct users, seasonality ("good morning" trends daily, so compare with the same hour), clustering of variants, bot filtering, human review and blocklists, per-region baselines, and hysteresis so items do not flicker.

## Sketches

All are small, mergeable summaries with bounded error. *Mergeable* is what makes them useful: compute per partition and per minute, then combine.

| Question | Sketch | Error | Size example |
|---|---|---|---|
| Seen it? | Bloom, cuckoo | False positives only | 9.6 bits per item at 1% |
| How many distinct? | HyperLogLog | 1.04/√m | m = 16,384: 0.81%, 12 KB |
| How often did x occur? | Count-Min | Over-estimates by ≤ εN with probability 1 − δ | See below |
| Heaviest items? | Space-Saving, Misra-Gries | ≤ N / counters | 10,000 counters: ≤ 0.01% of N |
| Quantiles? | t-digest, DDSketch, KLL | Tail-accurate / relative value / rank error | A few KB |
| Set overlap? | Theta sketch, MinHash | Tunable | KBs |

Bloom filter details are in [web crawling](web-crawling.md).

### Count-Min sketch

d rows of w counters. Add: increment one counter per row by hash. Query: take the **minimum** over rows. Collisions only add, so it never under-counts (with non-negative updates).

`w = ⌈e/ε⌉`, `d = ⌈ln(1/δ)⌉`. For ε = 10^−5 and δ = 0.1%: w = 271,829 and d = 7, which is 1.9 M counters, 15.2 MB at 8 bytes. With N = 1 billion events the error is up to 10,000 per item: negligible for items with millions, meaningless for items with hundreds. So Count-Min suits **heavy hitters**, not the tail.

It cannot list items. Pair it with a min-heap of K candidates: after each update, if the estimate beats the heap minimum, insert or update. *Conservative update* (raise only the counters equal to the minimum) reduces error but prevents deletes and exact merging.

### Space-Saving

Keep m counters. Known item: increment. New item with no room: replace the smallest counter c, setting count c + 1 and error c. Any item with frequency above N/m is guaranteed to be present, and each entry carries its own error bound. Usually **better than Count-Min plus heap for top-K** at equal memory. ClickHouse `topK` and many stream libraries use filtered variants of it.

```python
def space_saving(stream, m):
    count, err = {}, {}
    for x in stream:
        if x in count: count[x] += 1
        elif len(count) < m: count[x], err[x] = 1, 0
        else:
            y = min(count, key=count.get)      # use a stream-summary list for O(1)
            c = count.pop(y); err.pop(y)
            count[x], err[x] = c + 1, c
    return sorted(((count[x], err[x], x) for x in count), reverse=True)
```

Item `a` is certainly above item `b` when `count[a] − err[a] > count[b]`.

### HyperLogLog

Hash each item; the first p bits pick a register, which keeps the longest run of leading zeros seen in the rest. A harmonic mean across registers estimates the count. Merge by taking the maximum per register, so daily sketches give weekly uniques. Intersections by inclusion-exclusion have large relative error when the overlap is small; use theta sketches. Redis `PFCOUNT` uses 12 KB and 0.81% standard error.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Popular item missing | Random partitioning, or K' too small | Partition by item; K' of several × K |
| Counts jump after restart | Replay without idempotence | Commit counts with offsets; recompute from the lake |
| Small items look large | Sketch over-filled | Wider sketch, new sketch per window |
| Trend list full of spam | Counting events | Count distinct trusted users |
| Boundary jumps on the hour | Tumbling windows | Decay, or finer sliding buckets |

**Monitor**: overlap of approximate and exact top K (nightly, target above 95%), estimated error εN beside the K-th count, partition skew, lag, churn of the list per refresh.

## Level 5 pointers

Metwally et al. (Space-Saving); Cormode and Muthukrishnan (Count-Min); Flajolet et al. (HyperLogLog) and Heule et al. (HLL++); Fagin's threshold algorithm for distributed top-K; Apache DataSketches for tested implementations. Open areas: sketches under adversarial input, differentially private heavy hitters.
