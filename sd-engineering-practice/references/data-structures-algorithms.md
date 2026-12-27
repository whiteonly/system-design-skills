# Data structures and algorithms used in real systems

The question in system design is rarely "implement it". It is: which structure makes the dominant operation cheap, what does it cost in memory, and what happens at the edges.

## Everyday data structures

| Structure | Access | Insert/delete | Everyday use | System use and trap |
|---|---|---|---|---|
| Array | O(1) index | O(n) middle | Math, images | Columnar scans. Contiguous, so usually beats fancier structures below a few hundred items |
| List | O(1) dynamic array, O(n) linked | O(1) at a known node | Feeds | Linked lists chase pointers; each hop may be a ~100 ns cache miss |
| Stack | O(1) top | O(1) | Undo, call stack | Deep recursion overflows |
| Queue | O(1) ends | O(1) | Print jobs, game input | Bound it; ring buffer avoids allocation |
| Hash table | O(1) average | O(1) average | Caches, joins, dedupe | Resize pauses; no order; collision attacks need a keyed hash such as SipHash |
| Heap | O(1) min | O(log n) | Schedulers, top-K | Top 100 of 1B items: a heap of 100, O(n log 100) |
| Balanced tree | O(log n) | O(log n) | DOM (a plain tree), sorted maps | Range queries, which hashes cannot serve |
| Trie | O(key length) | O(key length) | Autocomplete, IP routing | Memory heavy; use radix/compressed forms |
| Suffix tree/array | O(pattern length) | Build O(n) | Substring search, genomics | A suffix tree can need 10-20 bytes per character; search engines use inverted indexes |
| Graph | Depends | Depends | Friends, routes | Adjacency lists; supernodes (celebrities) break traversals |
| R-tree | O(log n) typical | O(log n) | Nearby places | Overlapping boxes degrade it; PostGIS uses it over GiST |
| Vertex buffer | Sequential | Bulk | GPU rendering | A packed array, really a data layout lesson: batch transfers |

(The source says ten and lists eleven.)

**Hardware view**: L1 ~1 ns, L2 ~4 ns, L3 ~10-40 ns, DRAM ~80-100 ns, NVMe ~50-100 µs. Two O(1) structures can differ 50x because of layout. That is why flat, open-addressing hash maps (Swiss tables) replaced chained ones, and why column stores exist.

## Java collections hierarchy

```
Iterable ─ Collection ─┬─ List   ArrayList, LinkedList, CopyOnWriteArrayList
                       ├─ Set    HashSet, LinkedHashSet, TreeSet (SortedSet/NavigableSet)
                       └─ Queue  PriorityQueue, ArrayDeque (Deque), BlockingQueue impls
Map (separate root)    ─ HashMap, LinkedHashMap, TreeMap, ConcurrentHashMap, EnumMap
```

**Source correction**: `Collection` extends `Iterable`, and `Map` is part of the framework but is *not* a `Collection`. JDK 21 added `SequencedCollection` for types with a defined order.

| Need | Pick | Avoid |
|---|---|---|
| Sequence | `ArrayList` | `LinkedList`: ~24 B node per element plus misses |
| Stack or queue | `ArrayDeque` | `Stack` (synchronised, legacy) |
| Lookup | `HashMap`, presized | Mutable keys: changing a key after insert loses the entry |
| Sorted or range | `TreeMap` | Re-sorting a list |
| LRU cache | Caffeine; `LinkedHashMap` with access order for toys | Hand-written |
| Shared between threads | `ConcurrentHashMap` with `compute`/`merge` | `synchronizedMap`; check-then-act on any map |
| Read-mostly listeners | `CopyOnWriteArrayList` | It for frequent writes: O(n) copy each |
| Hand-off | `ArrayBlockingQueue` | `LinkedBlockingQueue` without capacity |

`HashMap`: load factor 0.75, so for 1M entries it needs 1M/0.75 = 1.33M slots, rounded up to 2^21 = 2,097,152. A bucket turns into a red-black tree at 8 entries when the table has at least 64 slots. `equals` and `hashCode` must agree. Iterators fail fast with `ConcurrentModificationException` on a best-effort basis; concurrent collections iterate weakly consistently.

## Algorithms for system design interviews

Ranked by how often they change a design (my grouping; the source ranks by stars in a picture).

**Know well**

| Algorithm | Solves | Used in | Limits |
|---|---|---|---|
| Consistent hashing | Adding a node moves ~1/N of keys rather than nearly all | Dynamo-style stores, CDNs, caches | Needs virtual nodes; hot keys remain |
| Token / leaky bucket | Rate limits with or without bursts | Gateways | Distributed counters are approximate |
| Bloom filter | "Definitely not present" in little memory | LSM reads, crawlers | False positives; no deletes in the basic form |
| Trie | Prefix lookup | Typeahead, routing tables | Precompute top-K at nodes |
| Geohash / quadtree / S2 / H3 | Nearby search as key lookup | Maps, ride hailing | Cell-edge neighbours; density skew |
| LSM tree, B+ tree | Write- or read-optimised storage | Most databases | Compaction; write amplification |
| Raft / Paxos | Agreement despite failures | etcd, Spanner, Kafka KRaft | Majority needed; latency of a quorum |

**Know the idea**: HyperLogLog, count-min sketch, Merkle trees (find differing replica ranges by comparing hashes top-down), rsync rolling checksum (send only changed blocks), hierarchical timing wheels (O(1) timers by the million, as in Kafka), operational transformation and CRDTs (collaborative editing), skip lists (Redis sorted sets).

**Useful extras**: reservoir sampling, t-digest/HDR histogram (mergeable percentiles; never average percentiles), Roaring bitmaps, HNSW (vector search), power-of-two-choices load balancing.

### Sizing formulas

**Bloom filter**: bits per key = -ln(p) / (ln 2)²; hash count k = bits x ln 2. At 1% error: 9.59 bits and k ≈ 7. One billion keys: 9.59 x 10^9 bits = 1.2 GB. At 0.1%: 14.4 bits, 1.8 GB. Overfilling is the silent failure: the error rate rises with no alarm, so track inserted count.

**HyperLogLog**: standard error = 1.04 / √m. With 16,384 registers: 0.81%, in 12 KB at 6 bits each, for any cardinality. Unions are lossless; intersections by inclusion-exclusion are poor when sets differ in size.

**Count-min sketch**: width = e/ε, depth = ln(1/δ). For ε = 0.001, δ = 0.01: 2,719 x 5 counters x 4 B = 54 KB. It only overestimates, by up to ε x total count, so it finds heavy hitters and is useless for rare items.

**B+ tree height**: with fan-out ~340 (8 KB page, ~24 B per entry), three levels cover 39M rows and four cover 13B. With upper levels cached, a point read is about one disk I/O.

**External merge sort**: 1 TB with 8 GB RAM gives 128 sorted runs, merged in one 128-way pass with ~64 MB buffers each. Total I/O is 4 TB (read, write, read, write), about 2.3 h at 500 MB/s. This is what Spark and MapReduce shuffles do in parallel.

```python
class Bloom:
    def __init__(self, n, p):
        self.m = math.ceil(-n * math.log(p) / math.log(2) ** 2)
        self.k = max(1, round(self.m / n * math.log(2)))
        self.bits = bytearray(self.m // 8 + 1)
    def _idx(self, key: bytes):
        d = hashlib.blake2b(key, digest_size=16).digest()
        a, b = int.from_bytes(d[:8], "big"), int.from_bytes(d[8:], "big") | 1
        return ((a + i * b) % self.m for i in range(self.k))   # double hashing
    def add(self, key):
        for i in self._idx(key): self.bits[i >> 3] |= 1 << (i & 7)
    def __contains__(self, key):
        return all(self.bits[i >> 3] >> (i & 7) & 1 for i in self._idx(key))
```

### Library sorting: what Timsort exploits

Real input is seldom random: logs arrive almost in order, and a list is often a sorted part plus a few additions. Timsort is a stable merge sort that finds existing order and pays only for the disorder. Outline, after a [walkthrough](https://newsletter.systemdesign.one/p/timsort-algorithm) (2026) with details added:

1. **Scan for a run**: a stretch already ascending, or strictly descending, which is reversed in place. It must be *strictly* descending, or reversing would swap equal items and break stability.
2. **Extend short runs** to a minimum of about 32-64 items with binary insertion sort, which is fast at that size because the data sits in cache.
3. **Merge neighbouring runs**, keeping their lengths balanced by rules on a small stack.
4. **Gallop**: when one side keeps winning, search ahead in steps of 1, 3, 7, 15 and then by binary search, and copy the whole block.

| | Timsort | Introsort / pdqsort |
|---|---|---|
| Sorted input | O(n) | pdqsort O(n); plain introsort O(n log n) |
| Worst case | O(n log n) | O(n log n) |
| Extra memory | Up to n/2 items | O(log n) |
| Stable | Yes | No |
| Best at | Nearly sorted data, costly comparisons | Random primitives in place |

Consequences: re-sorting a list after adding a few items is close to linear, so a hand-written merge is seldom worth it. Stability lets you sort by the secondary key and then by the primary one. An inconsistent comparator (random values, or `a - b` with overflow) gives wrong order or, in Java, the error "Comparison method violates its general contract".

**Source corrections.** The walkthrough cuts the input into fixed blocks and merges the two smallest runs. The real algorithm looks for natural runs first and may merge only *adjacent* ones, otherwise equal items would change order. Galloping (exponential, then binary search) is not another name for binary insertion. And it is not the fastest for every input: on random numbers an in-place quicksort variant or radix sort usually wins, which is why Java uses Timsort for objects but dual-pivot quicksort for primitives. The language list is also dated: Swift moved from introsort to a Timsort variant in version 5, and Python has used a different merge order (powersort) since 3.11.

## Nine algorithms behind everyday technology

| Algorithm | Core idea | Where it matters |
|---|---|---|
| Sorting | O(n log n) comparisons; Timsort/pdqsort in libraries; radix for fixed keys | Databases, merges, dedupe |
| Dijkstra | Greedy shortest path with a heap, non-negative weights | OSPF, maps (with A* and contraction hierarchies at continental scale) |
| Transformers | Attention weighs every token against every other, O(n²) in sequence length | LLMs, vision; see sd-ml-systems |
| Link analysis (PageRank) | A page's rank is the damped sum of its referrers' rank / out-degree | Search, fraud and influence graphs |
| RSA | Public-key operations modulo a product of two primes | Certificates, signatures; elliptic curves are smaller and faster |
| Integer factorisation | Hard classically, easy for a large quantum computer (Shor) | It is the *assumption* RSA rests on, and why post-quantum ML-KEM is being rolled out |
| Convolutional networks | Shared local filters, translation tolerant | Vision on phones and cameras |
| Huffman coding | Shorter codes for frequent symbols | DEFLATE, JPEG, HPACK; zstd pairs it with FSE |
| Secure hash (SHA-2/3) | One-way, collision resistant digest | Git, TLS, content addressing. Not for passwords: use Argon2id |

PageRank: `PR(p) = (1-d)/N + d x Σ PR(q)/L(q)`, d ≈ 0.85, iterated until stable; dangling pages need their rank redistributed.

## Selecting a structure: a procedure

1. List operations with rates: point read, range, insert, delete, top-K, membership, count distinct.
2. Is an approximate answer acceptable? Sketches save 100-10,000x memory.
3. Does it fit in RAM (count bytes per entry *with* overhead: a Java `HashMap` entry costs ~32-48 B before key and value objects)?
4. If not, is the workload write-heavy (LSM) or read/range-heavy (B+ tree)?
5. How is it sharded, and can partial results merge? Sums, HLL and t-digest merge; exact medians do not.
6. What is the worst case and who can trigger it: hash flooding, skewed trees, supernodes, regex?

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Fine in test, times out with real data | O(n²), or accidental list `contains` in a loop | Hash set; load test with production-size data |
| Periodic latency spike in a cache | Hash table resize | Presize; incremental rehash (Redis) |
| CPU attack by crafted keys | Collisions | Keyed hashing, input limits |
| Bloom filter stops helping | More keys than planned | Rebuild, scalable Bloom filter |
| One shard hot after adding nodes | No virtual nodes, or one hot key | More vnodes, split or cache the key |
| Memory 5-10x the raw data | Boxing and pointers | Primitive collections, flat arrays, off-heap |

## Level 5

CLRS and Skiena for foundations; Petrov, *Database Internals*, for on-disk structures. Papers: Karger (consistent hashing), Flajolet (HyperLogLog), O'Neil (LSM), Varghese and Lauck (timing wheels), Malkov and Yashunin (HNSW). Active areas: learned indexes, filters beyond Bloom (cuckoo, xor, ribbon), sketches for streaming.
