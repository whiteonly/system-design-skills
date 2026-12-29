# Distributed, multi-tier and multi-region caches

## Topologies

| Topology | Capacity | Read latency | Consistency | Use when |
|---|---|---|---|---|
| In-process, independent copies | One heap | ~100 ns | Copies disagree | Small, hot, slow-changing |
| Replicated (every node holds all) | One node | ~100 ns | Writes fan out to N | Small, read-dominated reference data |
| Shared remote, partitioned | Sum of nodes | 0.2-1 ms | One copy per key | Default at scale |
| Embedded data grid | Sum of heaps | ~100 ns local, else network | Product-specific | JVM estates wanting compute near data |
| Sidecar or proxy (mcrouter, Envoy, twemproxy) | Backing pool | Adds a small hop | Same as pool | Many languages, connection pooling, uniform policy |

**On the app servers or on its own machines?** A 2024 [introduction to distributed caching](https://blog.algomaster.io/p/distributed-caching) compares the two by cost, latency and isolation. Memory decides more often. Take 20 app servers with 2 GB to spare on each:

| Layout | Distinct data held | Effect of a deploy |
|---|---|---|
| Independent copy per server | about 2 GB, stored 20 times | Each restart empties one copy |
| Same 40 GB as a shared partitioned pool | about 40 GB | None on the cache |

Independent copies win only if the hot set fits in 2 GB and some disagreement is acceptable. Otherwise use the pool, with a small local tier in front.

**Losing a node.** With 10 equal nodes, no replicas and a 95% hit rate, one loss drops the rate to 0.9 × 95 = 85.5%. Misses go from 5% to 14.5%, so the origin gets 2.9 times its normal load until the keys are refilled.

> Source correction: the introduction presents replication as the normal way a distributed cache survives a failure, and locks or consensus as what keeps nodes in step. Memcached does neither. Redis replicates asynchronously, so a failover can lose recent writes. Treat a cache as something that may lose data or be slightly old.

Notes on grids, from [a 2014 Hazelcast introduction](http://www.slideshare.net/tmatyashovsky/from-cache-to-in-memory-data-grid-introduction-to-hazelcast) (the product comparison in it is long out of date):
- A **partitioned** grid keeps each entry on a primary and, with backup count 1, one backup node. A write waits for the backup's acknowledgement, and on failure the backup is promoted. The slides say no data is lost; that holds for one node failing, not for both at once.
- A **grid** differs from a distributed cache by moving computation to the node that owns the data. If you will only `get` and `put`, a remote cache is simpler.
- Do not use a grid as a purely local cache: it still serialises every value. Use Caffeine.
- A near cache suits read-mostly data. It costs memory on each member and weakens consistency.
- Code against a plain map interface so that the product can be replaced.

**A replicated cache also replicates mistakes.** At Wix a restarted node reloaded corrupt entries from its peer, so only a full stop cleaned the cluster (`fundamentals.md`). Provide a cluster-wide clear.

Replicated caches multiply write traffic: 50 nodes x 1,000 updates/s = 50,000 applied updates/s across the fleet. [Skyscanner's trade-offs of a replicated cache](https://medium.com/@SkyscannerEng/the-tradeoffs-of-a-replicated-cache-b6680c722f58) discusses this choice; [Quora's Pycache](https://quoraengineering.quora.com/Pycache-lightning-fast-in-process-caching) is an in-process example.

**Embedded and sharded on Kubernetes.** A Zalando engineer's 2018 proof of concept kept entries in Akka cluster-sharded actors, because per-instance copies had forced larger instances ([source](https://engineering.zalando.com/posts/2018/04/distributed-cache-akka-kubernetes.html)). The reusable part is cluster formation: members need a *stable, ordered* list of seed nodes, or a changing first seed raises the risk of split brain. A StatefulSet gives ordered names (`app-0`, `app-1`) and a headless Service (`clusterIP: None`) gives each a fixed DNS name. The post reports no load figures, and its manifests use API versions since removed from Kubernetes (recalled). Every deploy of the application also reshuffles the cache, so a separate Redis is usually simpler.

"Global" and "distributed" are not opposites: a global cache is one logical cache shared by every app node, and it is usually implemented as a distributed, partitioned one.

## Partitioning keys over nodes

**Modulo** (`hash(k) mod N`): growing from 4 to 5 nodes moves 4/5 = 80% of keys. That is a self-inflicted avalanche.

**Consistent hashing (ring)**: adding a fifth node moves about 1/5 = 20%. With one point per node the load is badly uneven, so use 100-200 virtual nodes each. Ketama is the common Memcached scheme. All clients must agree on hash function, node names and weights.

**Rendezvous (highest random weight)**: pick the node maximising `hash(k, node)`. No ring, even spread, O(N) per lookup, which is fine for tens of nodes.

**Jump hash**: tiny and even, but nodes can only be added or removed at the end.

**Fixed slots**: Redis Cluster maps 16,384 slots to nodes and moves slots explicitly, so placement is controlled rather than computed.

**Bounded loads**: cap each node at `(1 + ε)` x the average and spill to the next one. Helps moderate hot spots, at the price of extra copies.

None of these splits one hot key. See `failure-modes.md`. Ring internals are in sd-data-scaling.

## Two-tier caching (near cache + remote)

```
request -> L1 in process (1-10 s TTL, small) -> L2 Redis (minutes) -> database
```
Hit rates combine: `h = h1 + (1 - h1) * h2`. With h1 = 70%, h2 = 95%: 98.5% overall, and Redis sees 30% of the traffic.

Rules that keep it sane:
1. L1 TTL is much shorter than L2 TTL. L1 lifetime is your cross-instance disagreement window.
2. Invalidate **L2 first, then broadcast** to L1. In the other order, an L1 miss refills from the stale L2 entry.
3. Carry a version so a late L2 read cannot overwrite a newer L1 entry.
4. When filling L1 from L2, cap its TTL at the *remaining* L2 TTL.
5. Bound L1 by **bytes**, not entries, and watch GC. Large heaps of small objects lengthen pauses; off-heap or fewer, larger entries help.
6. L1 stores references, so callers can mutate shared objects. Return immutables.
7. Under autoscaling every new instance begins cold. A deploy that restarts the fleet in five minutes sends L1's whole share to Redis. Check that Redis can take it.

Skip L1 if Redis is at 20% CPU and latency is fine. It adds a coherence problem to solve one you do not have.

## RAM plus flash tiers

SSD costs far less per GB than RAM and serves in roughly 100 us rather than nanoseconds. Behind a network hop that is acceptable, so flash suits large, warm, less latency-critical values.

- Keep the index and hot items in RAM, values on flash. Memcached **extstore** does this (`memcached.md`); [Netflix described moving from RAM to SSD](https://medium.com/netflix-techblog/evolution-of-application-data-caching-from-ram-to-ssd-a33d6fa7a690) with EVCache.
- Flash wears out. Write amplification is the budget: a 2 TB drive rated for 1 drive write per day allows 2 TB/day = about 23 MB/s sustained, *after* amplification. Admit only items likely to be read again.
- Small objects are hard, because the RAM index per object can approach the object's size. See CacheLib (OSDI 2020) and Kangaroo (SOSP 2021).

**Case: caching object storage at ClickHouse Cloud** ([source](https://clickhouse.com/blog/building-a-distributed-cache-for-s3), private preview when written). Compute nodes are stateless and data sits in S3. Their figures for typical nodes:

| Layer | Latency (p99.99) | Throughput |
|---|---|---|
| S3 | 500 ms | 2 GB/s, after parallel reads and prefetch |
| Local SSD | 1 ms | 4 GB/s |
| Same-zone network | 0.1-0.25 ms (not stated as p99.99) | 1.5-12.5 GB/s |
| Memory | 250 ns | 100 GB/s |

Stage one was a local SSD cache per compute node. It worked until nodes were added, resized or replaced: each new node started cold, and no node could use what another had fetched. Because the same-zone network is faster than the SSD behind it, they moved the SSDs into a shared service: dedicated cache nodes per zone, blocks placed by consistent hashing, each block fetched from S3 once, and a RAM cache left on the compute node. Column files are immutable, so there is nothing to invalidate.

| Cold compute node | Full scan (32 GB compressed) | Small scattered reads |
|---|---|---|
| Shared cache also cold | 19.1 s | 0.42 s |
| Shared cache already warm | 10.3 s | 0.21 s |
| Node's own RAM warm | 3.9 s | 0.059 s |

Lessons:
- **Parallelism buys bandwidth, not latency.** Wide scans hid S3's delay with threads and prefetch; small scattered reads waited for the slowest one.
- **Share the cache as soon as compute is elastic.** A per-node cache is right only while nodes are long-lived.
- Keep it zone-local by default. Spanning zones raises the hit rate but adds latency and transfer cost.
- It does not transfer to mutable objects without versioned names.

> Source correction: the post says six nodes gave superlinear scaling and beat a server with SSDs. Its own numbers are 3.8 s on one warm node and 0.7 s on six, or 5.4x, slightly *below* linear; the "8x" compares six nodes with one server. That server used a network-attached EBS volume capped at 1,000 MiB/s, not local NVMe.

## Warming

A new node, region or version starts empty. Options:
- **Ramp traffic** 1% → 10% → 50% → 100%, watching origin load. Simple and safe.
- **Shadow**: copy live reads to the new cluster before the switch. [Netflix built a cache warmer for EVCache](https://medium.com/netflix-techblog/cache-warming-agility-for-a-stateful-service-2d3b1da82642).
- **Peer fill**: on a miss in the cold cluster, read the warm one before the database. Copied data can be stale: a delete that hit only one cluster is lost. Facebook's paper handles this by rejecting adds for a short hold-off after a delete.
- **Replay** the top N keys from yesterday's log at a limited rate.
- **Snapshot**: start the node from an RDB file. Then expire or verify data that changed since.

Time to warm = working set / fill rate. 20 million items at 5,000 spare database reads/s is 4,000 s, about 67 minutes. If that is too long, you need a peer or snapshot path, not a faster loop.

## Multi-region

| Design | Local reads | Cross-region traffic | Staleness | Pick when |
|---|---|---|---|---|
| Independent cache per region, regional DB replica | Yes | None from the cache | Replica lag | Default |
| Replicate **invalidations** | Yes | Small (keys only) | Replication lag, then a local miss | Read-heavy, values cheap to rebuild |
| Replicate **keys**, refill from the local database | Yes | Small (keys only) | Same as the regional database | The other region must stay warm for failover, and its database can carry the refills |
| Replicate **values** | Yes | Full values | Replication lag | Rebuild is costly, or users move between regions |
| One global cache | No, 50-150 ms away | Every read | Low | Almost never |

**The core race.** A write commits in region A; the invalidation reaches region B before B's database replica applies the row; a B reader misses, reads the old row and caches it. Fixes: drive the invalidation from B's own replica log; carry a version and refuse older fills; or set a *remote marker* so B reads the key from the primary region until the replica catches up (Facebook's approach).

**Replicating keys (Uber, 2024).** Copying cache values between regions while the database replicates separately gives two independent streams that can disagree. Uber tails the Redis write stream, ships only the *keys*, and in the other region issues an ordinary read for each. A hit does nothing; a miss loads from that region's own database and fills the cache. Both regions hold the same working set, so the storage tier can be sized with the cache in mind, and one of the largest use cases has survived moving all its traffic to the other region ([source](https://www.uber.com/en-IN/blog/how-uber-serves-over-40-million-reads-per-second-using-an-integrated-cache)). A read can still arrive before the row has replicated, so keep the versioned set and the CDC delete.

**Replicating values:** use a queue per destination with last-write-wins on a version, not a clock. Replicate metadata only and fetch the value at the sender, so bursts of updates to a key collapse into one. Send TTL as an absolute time.

**Failover.** Region B at 40% of traffic suddenly takes 100%. Users from A have different hot keys, so B's hit rate falls just as load rises 2.5x. Either replicate values, or reserve origin capacity and shed load.

**Active-active writes** need conflict handling: Redis Enterprise Active-Active uses CRDTs; open-source Redis Cluster does not span regions sensibly, because gossip timeouts and asynchronous failover assume low latency.

**In-process caches fed by each region's own change stream (Wix)** ([source](https://www.wix.engineering/post/how-we-built-a-cross-region-caching-library)). For data such as app permissions, too large for RAM and never expiring, Wix built a library over DynamoDB global tables. A write goes to the local table and AWS replicates it. In *every* region a sync service turns that region's DynamoDB change events into Kafka messages, and each pod consumes them and updates its own LRU. Because the event comes out of the local replica, a pod is never told about a row its region lacks.

- **Each pod needs its own consumer group**, or only one pod per group sees each update.
- **The first design failed on start-up time.** Every pod rebuilt its whole state by reading a compacted Kafka topic from the start. With hundreds of thousands of events that added minutes to each start, which defeats autoscaling. Load lazily from the database instead, and warm only the hottest keys.
- "Zero latency" there means a local hit. A miss is a DynamoDB read, and the stated goal was about 10 ms at p99 across both levels.

Other case: [Netflix, caching for a global Netflix](https://medium.com/netflix-techblog/caching-for-a-global-netflix-7bcc457012f1) (listed, not opened).

**When nothing is cacheable, move the handshake instead.** Zynga's game calls to one US region were slow worldwide mainly because of connection set-up. In 2017 it put thin proxies in five regions, each holding warm connections to the home region. No data was cached, so there was no staleness to manage, and 1-to-30-day retention rose by 0.3 percentage points in an A/B test ([source](https://www.zynga.com/blogs/engineering/zynga-geo-proxy-reducing-mobile-game-latency)). Try this before a multi-region cache if your traffic is mostly writes or personal data.

**Zones.** Cross-zone traffic costs money and adds roughly 0.5-1 ms. Prefer zone-local replicas for reads, with fallback across zones.

## Data-aware and domain-specific caches

- **Geospatial**: rounding coordinates to a grid or quadtree cell turns unique lookups into shared ones, at a known loss of precision. [Yext location caching with quadtrees](http://engblog.yext.com/post/geolocation-caching).
- **Domain-aware Java caching**: [tCache at Trivago](http://tech.trivago.com/2015/10/15/tcache/).
- **Metadata**: [Vimeo video metadata](https://medium.com/vimeo-engineering-blog/video-metadata-caching-at-vimeo-a54b25f0b304). **Reviews**: Flipkart cut terabytes to about 100 GB by re-encoding (`fundamentals.md`).
- **LLM responses**: exact-match caching is ordinary caching. *Semantic* caching (nearest embedding above a threshold) can return a confidently wrong answer, so evaluate false hits and scope keys by tenant and prompt version.

## Running a shared cache platform

- Isolate tenants with separate clusters or quotas. A noisy neighbour in a shared LRU evicts everyone else's data.
- Ship one client library with timeouts, metrics per key family, compression, size limits, stampede protection and local caching. [Pinterest on caching efficiency](https://medium.com/pinterest-engineering/improving-distributed-caching-performance-and-efficiency-at-pinterest-92484b5fe39b) and [DoorDash](https://doordash.engineering/2023/10/19/how-doordash-standardized-and-improved-microservices-caching/) cover this level.
- Track per cluster: owner, hit rate, cost, eviction age, last failover drill.
- **Put routing in a proxy, not in clients, once many teams share the platform.** Twitter's cache team chose this in about 2014 because about 100 projects used the clusters and a client change could take years to spread; cluster logic inside Redis would have meant restarting stateful servers for each fix. Proxies hold no state, so a failed one is replaced by a retry elsewhere. The feared extra hop was small: under 0.5 ms through to Redis, against nearly 10 ms on the path through their JVM RPC library ([talk summary](http://highscalability.com/blog/2014/9/8/how-twitter-uses-redis-to-scale-105tb-ram-39mm-qps-10000-ins.html)). The price is machines that only forward. Profile your own client path first.
- **Give tenants proof.** Most "the cache is broken" calls there were misconfigured clients, huge multi-gets or one hammered key. Log metadata for every command (never values) on the node without blocking, summarise it there, and ship only the summary: top keys, traffic per second, unique keys. Raw logs at 100,000 commands/s x 100 bytes are 10 MB/s per host, about 10% of a 1 Gbit/s link.
- Upgrade by replacing nodes, not patching them: see "Rolling a fleet" in `redis-operations.md`.

> Source correction: the talk summary gives that log rate for "100 qps". 10 MB/s needs 100,000 per second, the figure it uses just before.

## Failure signs

| Symptom | Cause |
|---|---|
| Hit rate drops by about 1/N after a deploy | Client hash ring differs between versions |
| One node far busier than the rest | Hot key, too few virtual nodes, or hash-tag abuse |
| Users see values flip between old and new | L1 copies out of step |
| Stale only in the secondary region | Invalidation overtook replication |
| Redis overloaded at every deploy | L1 cold starts across the fleet |
