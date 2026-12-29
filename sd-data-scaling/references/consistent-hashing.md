# Consistent hashing

A way to assign keys to nodes so that changing the set of nodes moves few keys, and any client can compute the owner without asking a directory.

## The problem with modulo

`hash(key) % N` spreads keys evenly, but the result depends on N everywhere. From N to N+1 nodes, about N/(N+1) of keys change owner: 91% for 10 → 11. For a cache that is a near-total miss storm on the database behind it. For a store it is a near-total copy. The ideal is 1/(N+1), 9.1% here: only the new node's fair share.

## The ring

1. Treat the hash output, for example 0 to 2^64−1, as a circle.
2. Hash each node's identity to points on it.
3. A key belongs to the first node point at or after its own hash, wrapping at the end.

Adding a node takes over only the arc before its point; removing one hands its arc to the next. Lookup is a binary search over a sorted array: O(log(N·V)).

With one point per node, arcs are very uneven. For 100 nodes in the simulation below, the largest owned 5.8 times the average. A failed node also dumps its whole load on **one** neighbour, which may then fail too, and so on.

**Two measures from the original 1997 paper** explain what else is being optimised, as this [long introduction](https://systemdesign.one/consistent-hashing-explained/) (2022) recalls: *spread*, how many servers end up holding the same key, and *load*, how many distinct keys one server gets. Spread grows when clients disagree about the member list: with three versions in circulation, a key can sit on three caches, each a chance of a stale copy. On a ring, small disagreements move few keys; with modulo they move nearly all.

## Virtual nodes

Give each node V points. Arcs average out, a departing node's load is spread over many others, and a bigger machine can get more points (weights). The *node* is hashed many times (`node#0`, `node#1`, ...); a key is hashed once.

Imbalance falls as roughly 1/√V. Simulated share of the ring (one run each, MD5, equal weights):

| V per node | Std dev, 10 nodes | Max ÷ mean, 10 nodes | Max ÷ mean, 100 nodes |
|---|---|---|---|
| 1 | 57% | 1.88 | 5.79 |
| 10 | 30% | 1.46 | 1.70 |
| 100 | 6.6% | 1.13 | 1.30 |
| 1,000 | 1.7% | 1.03 | 1.06 |

This is balance of the *key space*. Popular keys add skew on top.

Cost of many vnodes: memory (100 nodes × 1,000 × ~16 bytes = 1.6 MB, trivial for a client), but for a **database** the count of ranges matters. Each range is a unit for repair and streaming, and with replication, more vnodes mean more node pairs share some range. With random placement and high V, almost any two simultaneous failures lose quorum for *some* keys. That is why Cassandra lowered the default `num_tokens` from 256 to 16 in 4.0, together with an allocator that places tokens deliberately.

**What Amazon learned from running a ring** ([Dynamo, 2007](https://www.allthingsdistributed.com/2007/10/amazons_dynamo.html)). The first version gave nodes random tokens, which also defined the data ranges. Three problems followed. A joining node made its peers scan their stores for the keys to hand over, which took nearly a day under holiday load. Every membership change altered ranges, so Merkle trees were recomputed. And there was no simple way to take a snapshot of the whole key space.

The final version divided the hash space into Q equal partitions, fixed for good, with Q/S tokens for each of S nodes. A partition is then one file: moving or archiving it is a copy. In a test with 30 nodes and three replicas, it balanced load best of the three schemes tried, with membership data three orders of magnitude smaller. The price is that joins and removals need coordination to keep the assignment even. This is the hash-slot design; prefer it for databases, and keep the free-form ring for caches. Riak took the same route: a [2011 write-up](http://www.paperplanes.de/2011/12/9/the-magic-of-consistent-hashing.html) by the author of a Riak handbook describes equal slices whose number is set at the start and practically never changes. That makes the data moved per join predictable, and turns "own" and "replicate" into the same act of claiming slices. The cost is that the slice count is a decision for the life of the cluster, and slices are equal in key space only: one slice holding a giant object is still giant. Stores that split a tablet by size, such as HBase, adapt to that but need coordination to do it.

Balance also depends on traffic. With 15% as the tolerance, about 20% of Dynamo's nodes were out of balance at low load and about 10% at high load, because more popular keys are active at peak and average out.

## Replication on a ring

Continue clockwise to the next RF **distinct physical** nodes, skipping vnodes of machines already chosen and, better, choosing different racks or zones. This list is the key's preference list. When a node is briefly down, the next one can accept writes with a hint (see leaderless in replication.md). When membership changes, a new owner must stream its data *before* it serves reads.

## Working code

Tested: 40,000 keys, 10 → 11 nodes. Moved: ring 8.9%, rendezvous 8.8%, jump 9.1%, modulo 90.9%.

```python
import bisect, hashlib

def h64(s: str) -> int:
    return int.from_bytes(hashlib.blake2b(s.encode(), digest_size=8).digest(), "big")

class Ring:
    def __init__(self, weights, vnodes=128):          # {"node-a": 1, "node-b": 2}
        pts = sorted((h64(f"{n}#{i}"), n)
                     for n, w in weights.items() for i in range(int(vnodes * w)))
        self.hashes = [p for p, _ in pts]
        self.owners = [n for _, n in pts]
        self.count = len(weights)

    def replicas(self, key, rf=1):
        out, i = [], bisect.bisect_left(self.hashes, h64(key))
        while len(out) < min(rf, self.count):
            node = self.owners[i % len(self.owners)]
            if node not in out:
                out.append(node)
            i += 1
        return out

def hrw(key, nodes, rf=1):                            # rendezvous
    return sorted(nodes, key=lambda n: h64(f"{n}|{key}"), reverse=True)[:rf]

def jump(key: int, buckets: int) -> int:              # Lamping and Veach
    b, j = -1, 0
    while j < buckets:
        b = j
        key = (key * 2862933555777941757 + 1) & 0xFFFFFFFFFFFFFFFF
        j = int((b + 1) * ((1 << 31) / ((key >> 33) + 1)))
    return b
```
Pass a well-mixed integer to `jump`. Hash a stable node *name*, not an IP that changes on redeploy.

**Hash quality decides the balance.** Short 32-bit hashes made for hash tables spread similar names poorly. With FNV-1a, `node#1` and `node#2` land close together, because only the last byte differs. Simulated for this file with 10 nodes and three naming styles, largest share of the ring ÷ mean:

| Points per node | FNV-1a, 32 bit | Same, plus a final mixing step | MD5, first 32 bits |
|---|---|---|---|
| 100 | 1.61-1.76 | 1.12-1.21 | 1.12-1.24 |
| 1,000 | 1.17-1.30 | 1.04-1.05 | 1.02-1.06 |

So at 100 points FNV gave one node 60-75% too much, and more points repair it only slowly. This matters because a 2026 [consistent hashing lesson](https://algomaster.io/learn/system-design/consistent-hashing) uses FNV-1a in its sample code. It does say to take Murmur or xxHash in production; follow that.

**Reviewing a ring you found online.** The [Java](https://github.com/ashishps1/awesome-system-design-resources/tree/main/implementations/java/consistent_hashing) and [Python](https://github.com/ashishps1/awesome-system-design-resources/tree/main/implementations/python/consistent_hashing) examples in the repository that links this lesson are fine for learning the lookup. Check these points before reusing them, or any similar class (the code was read, not run):

| Point | What happens there |
|---|---|
| Adding a node twice | Python inserts its points into the sorted list again, but removal deletes only one copy. Lookups that later reach a leftover point raise `KeyError`. A health check that re-adds a node is enough to start it. Return early if the node is known |
| Two nodes on one point | Java keeps 32-bit positions. The later node overwrites the earlier, and removing either deletes the point for both. With 100 nodes × 1,000 points expect about one such pair. Use 64 bits, and on removal check who owns the point. The lesson's own code has the same gap |
| Too few points | Both demos use 3 per node. For 6 nodes with 3 points, the largest share was 1.75 times the mean in the median of 2,000 simulated rings |
| Threads | Neither locks. A lookup during a change can see half a node, or fail. Swap an immutable copy, as described below |
| Text encoding | Java calls `getBytes()` without a charset, which before Java 18 depends on the machine. Name UTF-8, or two clients can disagree on non-ASCII keys |
| Names | `numReplicas` counts virtual nodes, not copies of the data. Neither class can return a list of replica nodes |

**Changing members while serving.** The introduction linked above keeps the ring in a balanced tree behind a readers-writer lock. Membership changes are rare and lookups constant, so a better default is what this class allows: build a new sorted array off to the side and swap one reference. Readers never lock and never see half a change.

**Multi-probe**, in the table below, reverses virtual nodes: one point per node, and the *key* is hashed k times; whichever probe lands closest to a node point wins. Memory drops from N·V to N points, and each lookup costs k searches.

## Choosing an algorithm

| Algorithm | Lookup | State | Balance | Limits | Fits |
|---|---|---|---|---|---|
| Ring + vnodes | O(log NV) | NV points | Good with large V | Tuning V | Peer-to-peer stores, caches |
| Rendezvous (HRW) | O(N) | Node list | Very good | Slow for thousands of nodes | Small pools, picking replicas; simplest correct choice |
| Jump | O(log N) | None | Near perfect | Nodes numbered 0..N−1, remove only the last | Numbered storage shards |
| Maglev table | O(1) | Table (65,537 is a common size) | Near perfect | Small extra movement on change | Packet load balancers |
| Multi-probe | O(k log N) | N points | Good | More hashing | Memory-limited clients |
| Fixed slots + map | O(1) | Slot table | Whatever you assign | Needs agreed map | Databases you operate |

The survey by [Damian Gryski](https://medium.com/@dgryski/consistent-hashing-algorithmic-tradeoffs-ef6b8e2fcae8) compares these families; [Tom White's post](http://www.tom-e-white.com/2007/11/consistent-hashing.html) is a classic introduction to the ring.

For a sharded database you run yourself, prefer **fixed slots with an explicit map**: you can place, weigh and move each slot on purpose, which a hash does not let you do. Facebook gave the same two reasons for explicit shards in its general platform ([2020](https://engineering.fb.com/production-engineering/scaling-services-with-shard-manager/)): hashing balances only when keys are many and small, and it cannot honour a placement rule such as "EU users in EU data centers". They saw it fit mainly distributed caches. The platform itself is in [partitioning.md](partitioning.md#hot-shards).

## Bounded loads

Plain consistent hashing ignores actual load. The bounded variant caps every node at `c × average` (c = 1.25 for example); if the owner is full, walk on to the next node. No node exceeds 25% over average, and a popular key spills to neighbours. The price is lower cache affinity and knowledge of current load. HAProxy offers it as `hash-balance-factor`; Envoy's ring hash and Maglev policies have a similar setting.

## Where it is used

- **Stores**: Cassandra, ScyllaDB, Riak. DynamoDB partitions by hash of the partition key, but as a managed service with split partitions and a metadata router; do not assume it is the ring of the 2007 Dynamo paper.
- **Caches**: memcached clients (ketama). Redis Cluster is *not* a ring: it uses CRC16 mod 16,384 slots.
- **Load balancing**: Maglev-style L4 balancers keep a connection on the same backend when balancer instances change. L7 proxies use it for session or cache affinity.
- **Stateful routing**: Discord finds the machines that host a given chat server this way (same 2022 introduction). It suits "which process holds this session", where a wrong answer costs a reload, not data.
- **CDN**: mapping objects to edge servers. Netflix describes [uniform consistent hashing for Open Connect](https://medium.com/netflix-techblog/distributing-content-to-open-connect-3e3e391d4dc9).

Name clash: Booking's [article on the hashing trick](https://booking.ai/dont-be-tricked-by-the-hashing-trick-192a6aae3087) is about feature hashing in machine learning, where collisions merge features. It is not about data placement.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Two clients send the same key to different nodes | Different member lists, hash, V, or byte encoding | One library with test vectors; membership from one source |
| Uneven ring despite 100 or more points per node | Weak 32-bit hash on similar names | 64-bit hash with good mixing; measure the shares |
| Miss storm after a deploy | Node names changed | Stable logical names |
| Flapping node moves data back and forth | Membership follows health checks | Separate "temporarily down" (skip) from "removed" (reassign) |
| Neighbour overload after a failure | Few vnodes | More vnodes or bounded load |
| One node hot with a balanced ring | Popular key | Local cache, replicate or salt the key ([partitioning.md](partitioning.md#hot-shards)) |
| Stale values after a node returns | Old cache content is valid again | Flush on rejoin, versioned keys, short TTL |
| Long bootstrap | Streaming data for new ranges | Add one node at a time, throttle, check disk headroom |

## What to monitor

Keys, bytes and requests per node as max ÷ mean; hash of the membership list on every client (must match); keys moved per change against the expected 1/N; streaming progress; cache hit rate for 30 minutes after each change.

**Source corrections.** Consistent hashing is sometimes said to spread data *more evenly* than ordinary hashing. It is less even; its benefit is limited movement, and vnodes only bring the balance back near modulo. The K/N moved keys figure is also the average for one node changing, not a guarantee. The 2011 article above credits consistent hashing with avoiding time-of-day hotspots and with near-linear growth; the first comes from hashing the key at all (modulo does it too), and the second holds only while no key is hot.
The 2022 introduction dismisses key-range partitioning as unable to scale; that is true of fixed boundaries only, and stores that split and move ranges automatically (Bigtable, Spanner, CockroachDB) scale well. It also names DynamoDB as a user of the ring, which confuses it with the 2007 Dynamo.
