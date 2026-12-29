# Probabilistic and supporting data structures

These trade exactness for fixed, small memory. Use one when the exact answer needs memory proportional to the data and a known error is acceptable. The first question is always which *direction* the error goes.

| Question | Structure | Error direction | Mergeable |
|---|---|---|---|
| Have I seen this key? | Bloom, quotient, cuckoo, ribbon/xor filter | False positives only | Bloom and quotient: yes (same size and hashes) |
| How many distinct? | HyperLogLog | Either way, about ±1-2% | Yes |
| How often does this occur? | Count-min sketch | Over-count only | Yes |
| Which are most frequent? | Space-Saving, CMS + heap | Over-count; may include wrong tail items | Approximately |
| What is p99? | t-digest, DDSketch, KLL | Bounded rank or value error | Yes |
| How similar are two sets? | MinHash + LSH | Either way | Yes |
| Where do two copies differ? | Merkle tree | None in practice | n/a |

Mergeability is what makes them useful in distributed systems: each shard or hour computes a sketch, and combining sketches equals sketching the union.

## Bloom filter

A bit array of *m* bits and *k* hashes. Insert sets *k* bits; lookup reports "possibly present" only if all are set.

`p ≈ (1 − e^(−kn/m))^k`, best `k = (m/n) ln 2`, giving `m/n = 1.44 × log2(1/p)`.

| Target p | Bits per key | k |
|---|---|---|
| 10% | 4.8 | 3 |
| 1% | 9.6 | 7 |
| 0.1% | 14.4 | 10 |

One billion keys at 1%: 9.6 × 10⁹ bits = 1.2 GB. Each further factor of ten in accuracy costs 4.8 bits per key, whatever the key size.

Uses: skipping SSTables ([storage-engines.md](storage-engines.md#sstable-anatomy)), blocking lookups for keys that do not exist (cache penetration), semi-join pushdown, crawl deduplication.

Two more, from a 2026 [Bloom filter lesson](https://algomaster.io/learn/system-design/bloom-filters). A CDN (it names Akamai) stores an object only on its *second* request, using a filter of recently seen keys, so that one-time requests do not push out popular content. And servers can each fill a filter and OR the bit arrays, which equals one filter of all their items if size and hashes match. The first use needs rotation, because the filter only fills up: keep a current and a previous one, and check both.

What it saves: with 5 SSTables and an absent key, 5 disk reads become 5 × 0.01 = 0.05 on average.

Practical points:
- Over-filling degrades it. At twice the design count, a 1% filter (9.6 bits, k = 7) becomes 4.8 bits per key: (1 − e^(−1.46))^7 ≈ 16%. Size for the final count, or use scalable filters that add layers.
- No deletion; rebuild periodically, or use counting (4× the space) or cuckoo filters.
- **Counting filters** replace each bit with a small counter, raised on insert and lowered on delete. Two traps: deleting a key that was never inserted lowers other keys' counters and creates false *negatives*, and a counter that reaches its maximum must stay there rather than wrap.
- **Scalable filters** exist because a full filter cannot be rehashed: the keys are gone. A larger layer is stacked on top and lookups check every layer. The error rates of the layers add up, so each new one needs a stricter target than the last (for example half).
- **Under concurrency**, a filter split into shards with one lock each lets writers proceed in parallel ("striped"). Setting bits with atomic OR avoids locks altogether.
- Two hashes suffice: `h_i = h1 + i × h2`, but they must be **independent and wide**. The sample code in the lesson above takes both from 32-bit FNV-1a: h1 from the key, h2 from the key plus `#`. FNV works byte by byte, so h2 is a fixed function of h1, and only 2³² different bit patterns exist. An absent key whose h1 equals that of any stored key is always a false positive, whatever the filter size. For well-spread hashes that adds a floor of 1 − e^(−n/2³²):

  | Items | 1 M | 10 M | 100 M | 1 billion |
  |---|---|---|---|---|
  | False positives from this alone | 0.02% | 0.23% | 2.3% | 21% |

  So a "1%" filter for the lesson's own billion usernames would miss its target about twentyfold. Its Java and C++ versions also keep the bit count in a 32-bit `int`, which ends near 224 million items at 1%. Take both halves of one 128-bit hash (Murmur3, xxHash3) and use 64-bit sizes.
- A filter in front of a uniqueness check is always slightly old. "Absent" may be shown to the user as "available", but the unique constraint decides at insert.
- **Blocked** Bloom filters confine all bits to one cache line, costing slightly more space for one memory access.
- No use for range queries, except prefix filters.
- A false positive must only cost extra work. Never let one *deny* something, such as "username taken" or "email already sent", without an exact check.

For a drawn, bit-by-bit walk through insert, lookup and a false positive, see this [Bloom filter introduction](https://systemdesign.one/bloom-filters-explained/) (2023).

> Source correction: that introduction gives space as O(1) however many items are stored. Only the size of one *allocated* filter is fixed. For a given error rate the bits needed grow in step with the item count, 9.6 per key at 1%. It also lists "is this user ID taken" as a use without mentioning the exact check that must follow a positive.

## Cuckoo, xor and ribbon filters

- **Cuckoo**: stores short fingerprints in one of two buckets. Supports deletion (only of keys truly inserted) and touches two cache lines. Space is about `(log2(1/p) + 3) / 0.95` bits, 10.1 at 1%, close to Bloom there and better at low p. Inserts can fail when nearly full.
- **Xor / binary fuse / ribbon**: static, built once from all keys, about 1.1-1.25 × log2(1/p) bits. A good match for immutable files; RocksDB offers ribbon filters, trading CPU at build time for about 30% less memory.

## Quotient filter

A compact hash table of fingerprints. It does what a Bloom filter does and also supports deletion, growth without the original keys, and mostly sequential access, which suits flash and disk.

**Layout.** Hash the key once to a *p*-bit fingerprint. The top *q* bits (quotient) name one of 2^q slots; the other *r* bits (remainder) are what is stored. Keys sharing a quotient form a *run*, kept sorted next to each other; when a home slot is taken, remainders shift right. Three bits per slot are enough to undo the shifting:

| Bit | Meaning |
|---|---|
| `is_occupied` | Some stored key has *this slot number* as its quotient. Belongs to the slot, not to the remainder now sitting in it |
| `is_continuation` | This remainder is not the first of its run |
| `is_shifted` | This remainder is not in its home slot |

**Lookup.** If `is_occupied` at the home slot is 0, the key is definitely absent. Otherwise walk left to the start of the cluster, walk right counting runs until you reach yours, and compare remainders. Only an equal remainder means "possibly present".

**Growing.** Move one bit from remainder to quotient: twice the slots, no access to the keys. The fingerprint does not get longer, so growth is limited. False positives are about load × 2^−r, so each doubling that is filled up again doubles the error: r = 7 at 75% load gives 0.6%, and one doubling later 1.2%. Start with spare remainder bits.

**Cost.** (r + 3) ÷ load bits per key: 10 ÷ 0.75 = 13.3 at 0.6%, against 10.7 for Bloom at the same error, 25% more. This [2023 explanation](https://systemdesign.one/quotient-filter-explained/) puts the overhead near 20%. Clusters grow quickly when the table is nearly full, so keep the load below about 75-90%.

**Choose it** when a filter must live on flash, be merged, or grow in place. Otherwise Bloom is simpler, cuckoo is the more common choice for deletion, and ribbon is smaller for immutable files. As with cuckoo filters, delete only keys that were inserted, and store duplicates of equal fingerprints separately, or deleting one key removes another that shares its fingerprint.

> Source corrections: the linked explanation treats a set `is_occupied` bit as "might be a member" and tells you to probe onward when that bit is clear but the others are set. Both steps are wrong: the first skips the remainder comparison, and in the second case the answer is already "absent". It also says Elasticsearch uses quotient filters on SSTables. Lucene stores immutable segments with a term dictionary, not SSTables (recalled).

## HyperLogLog

Hash each item. The first *b* bits select one of `m = 2^b` registers; the register keeps the maximum count of leading zeros (plus one) seen in the rest. Rare patterns imply many distinct items; a harmonic mean across registers combines them.

**Intuition with phone numbers** (adapted from [this introduction](https://odino.org/my-favorite-data-structure-hyperloglog/), undated page). Remember only the longest run of leading zeros among the last five digits of everyone you meet. A run of 1 suggests about 10 people, a run of 3 about 1,000. Meeting the same person twice changes nothing, which is why duplicates are free. One early `00004` would ruin the estimate, so use another digit to choose one of ten buckets and combine the ten records. More buckets, less luck. Hashing makes the digits uniform whatever the input; a weak hash that follows a pattern in the input biases the result.

Standard error `1.04 / √m`. Redis uses m = 16,384 with 6-bit registers: 12 KB and 0.81% for any cardinality up to 2⁶⁴. Exact tracking of 100 M 8-byte IDs needs at least 800 MB.

```
PFADD uv:2026-12-25 user123
PFCOUNT uv:2026-12-25 uv:2026-12-26        # union, deduplicated
PFMERGE uv:2026-w52 uv:2026-12-25 uv:2026-12-26
```

- Daily uniques cannot be summed into weekly ones, but daily HLLs can be merged into one. This is the main reason to store sketches in rollups.
- Small counts are handled by sparse encoding and bias correction (HLL++).
- **Intersections are unreliable.** Two sets of 10 M sharing 100,000: the union is 19.9 M, whose error of 0.81% is 161,000, larger than the answer. Use theta sketches or exact bitmaps.
- Items cannot be removed, so no sliding windows without one sketch per slice.
- An attacker who can pick inputs and knows the hash can inflate estimates; use a keyed hash.

For dense integer IDs, consider **Roaring bitmaps** first: exact, compressed, with real intersections. In SQL: `approx_count_distinct` (BigQuery, Spark, others), the `hll` extension in Postgres.

What it saves in a query: the same post counts distinct users over 320.8 M rows in BigQuery. Exact gave 6,610,026 in 4.1 s and approximate gave 6,643,627 in 2.6 s, an error of 0.51%. Both processed 3.39 GB. The sketch saves memory and shuffle, not scanning, so on a bill by bytes scanned one query costs the same. The large saving comes from *storing* sketches per day and merging those instead of rereading rows.

## Count-min sketch

*d* rows of *w* counters; each item increments one counter per row, and the estimate is the minimum. With `w = e/ε` and `d = ln(1/δ)`, the over-count is at most `εN` with probability `1 − δ`, where N is the total of all counts.

For ε = 0.01%, δ = 1%: w = 27,183, d = 5, so 135,915 counters × 4 B = 544 KB. With N = 1 billion events, error is up to 100,000. Fine for heavy hitters, useless for the tail. Conservative update (raise only the counters at the minimum) reduces the error but prevents merging and deletion.

**Top-K**: CMS plus a heap, or **Space-Saving** with a fixed set of counters, which is simpler and guarantees any item above N/k is present. Uses: trending items, hot-key detection, abuse detection, and TinyLFU cache admission (sd-caching).

## Quantile sketches

Averages of percentiles are meaningless; these can be merged properly.

| Sketch | Guarantee | Notes |
|---|---|---|
| DDSketch | Relative *value* error (e.g. 1%) | Logarithmic buckets; good for latency |
| HDR histogram | Fixed significant digits over a set range | Very fast, more memory |
| t-digest | Accurate at the tails, no strict bound | Widely implemented |
| KLL | Rank error bound | Theory-backed; tails are weaker |
| Fixed histogram buckets | Bucket width | Prometheus classic; choose buckets around your objective |

A relative-error sketch with 1% accuracy covering 1 µs to 1 hour needs buckets of ratio γ = 1.01/0.99 = 1.0202: ln(3.6 × 10⁹)/ln(1.0202) ≈ 1,100 buckets, a few KB.

## Merkle trees

Hash each block, then hash pairs of hashes up to a root. Two replicas with equal roots are equal; otherwise descend only into differing branches: finding one bad range among 2²⁰ (about a million) needs about 20 levels of comparison instead of a million.

Used by Cassandra repair, Dynamo, Git, ZFS, and certificate transparency logs. In Cassandra the tree has limited depth, so a single differing row causes its whole leaf range to be streamed ("over-streaming"); repairing smaller token subranges improves this.

## Skip lists

A sorted linked list with express lanes: each node is promoted with probability p (Redis uses 1/4), giving expected O(log n) search. Compared with balanced trees, inserts are local and there is no rebalancing, so lock-free versions are practical. This is why LSM memtables use them. Redis pairs a skip list with a hash table for sorted sets: score order from one, O(1) member lookup from the other, and rank via span counts stored on links.

## Choosing and testing

1. Is the exact version affordable? One million 8-byte IDs is 8 MB. Then use a set.
2. Which wrong answer is harmful, and is there an exact check behind it?
3. Must it merge across shards or time? Fix size, seed and hash function up front; sketches with different parameters do not combine.
4. Must items expire or be deleted? Use one sketch per time slice.
5. Validate on real data against exact results, including skew, and record the observed error.

| Failure | Cause | Fix |
|---|---|---|
| False-positive rate climbs over months | More keys than designed | Track fill ratio (healthy is about 50% of bits set); rebuild |
| Merged result is nonsense | Different hash seeds or library versions | Version the sketch format |
| Real keys reported absent | Counting, quotient or cuckoo deletion of a key never inserted, or a filter rebuilt while writes continued | Delete only known keys; swap in a filter that includes in-flight writes |
| Heavy-hitter list misses items | Too few counters | Raise k by about 10× over the reported list |

## Monitoring

Items inserted vs design capacity, bit fill ratio, observed false positives (positive answers that the exact store rejects), sampled comparison against exact counts, and memory of all live sketches.
