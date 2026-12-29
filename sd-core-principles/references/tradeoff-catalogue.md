# Trade-off catalogue and concept checklist

A lookup table: find the pair, answer the deciding question with a number, then open the named skill. How to reason about a trade-off, with worked cases, is in [tradeoffs-and-principles.md](tradeoffs-and-principles.md).

The choice of pairs follows the list [50 System Design Tradeoffs (2026)](https://newsletter.systemdesign.one/p/system-design-tradeoffs). That list ends most entries with "use A when A matters". The deciding questions and traps here are ours, since that is the part you need. A shorter [list of 15 (2024)](https://blog.algomaster.io/p/system-design-top-15-trade-offs) gives an everyday example for each pair, useful for teaching; two of its cache examples are corrected below.

## Speed and capacity

| Pair | Deciding question | Trap | Skill |
|---|---|---|---|
| Batch vs send at once | How long may one item wait? Set a maximum size *and* a maximum delay | "Batching always adds latency" is false near saturation: it cuts work per item, so queues shrink | this skill |
| Median vs tail | How many calls does one user action need? | Hedging without a budget doubles load during an outage | this skill |
| Compress vs save CPU | Is transfer time longer than compress plus decompress? | Compressing images and video again | this skill |
| High utilisation vs headroom | How fast can load rise within your scale-out lag, and may a zone fail at that moment? | One percentage for all: 1 worker and 64 workers differ | this skill |
| Scale up vs out | Does it fit one machine, and is a standby enough? | Forgetting that availability already needs two | this skill |
| Stateful vs stateless compute | Is an operation shorter than a network round trip? | A stateless tier that depends on one shared store | this skill |
| Full traces vs sampling | Which requests must never be missing? | Sampling at the start drops the errors; decide after the trace ends | `sd-observability` |

## Caches and data stores

| Pair | Deciding question | Trap | Skill |
|---|---|---|---|
| Long vs short TTL | How wrong may a reader be, for how long? | Raising the TTL when an explicit delete on write would do | `sd-caching` |
| In-process vs shared cache | Must all instances agree? | Values flip between refreshes as requests hit different instances | `sd-caching` |
| Index vs cheap writes | How many reads use it per write? | Never dropping unused indexes | `sd-databases` |
| Normalised vs copied data | What repairs the copy when it drifts? | No repair job | `sd-databases` |
| Relational vs NoSQL | Can you list every query today? | Choosing NoSQL for scale you do not have | `sd-databases` |
| B-tree vs LSM | Is the limit random writes or predictable reads? | Compaction needs spare disk and I/O at the worst moment | `sd-databases` |
| Leveled vs tiered ("universal") compaction | Which hurts most: rewriting, reading or space? | Tiered needs much free space during a big merge | `sd-databases` |
| Range vs hash partitioning | Do you scan neighbouring keys? | Range on a timestamp sends all writes to one partition | `sd-data-scaling` |
| Replicate vs shard | Are you short of reads or of writes and space? | Replicas add no write capacity | `sd-data-scaling` |
| Events vs current state | Who will ask "how did it get here"? | Old event formats must stay readable for ever | `sd-messaging-events` |
| One model vs CQRS | Do reads and writes need different *shapes*, not only different volume? | A replica or a view would have been enough | `sd-messaging-events` |
| Write-through vs write-back cache | May an acknowledged write be lost with the cache? | Choosing write-through to speed up writes | `sd-caching` |

**Source corrections** to the list of 15:
- It recommends write-through caching for write-heavy work. Every write then pays for both cache and database, so it helps *reads after writes*. For heavy writes, write around the cache, or write back and accept a loss window.
- It says write-through prevents overbooking of tickets. A cache mode cannot. Two buyers can both read "1 left" before either writes. You need an atomic condition where the truth lives: `UPDATE ... SET left = left - 1 WHERE id = ? AND left > 0`, or a unique (event, seat) row.

## Consistency and replication

| Pair | Deciding question | Trap | Skill |
|---|---|---|---|
| Refuse vs answer stale in a partition | Which costs more, no answer or a wrong one? Decide per operation | Labelling a whole system CP or AP | `sd-consistency-transactions` |
| Sync vs async replication | How many seconds of acknowledged writes may vanish? | Sync to one replica: if it stops, writes stop | `sd-data-scaling` |
| Sync vs async across regions | Can writes carry 60-150 ms? | Several statements per transaction multiply it | `sd-data-scaling` |
| Read from replica vs primary | Must users see their own write? | Lag is small until the day it is not | `sd-data-scaling` |
| Large read vs large write quorum | Which is more frequent, and must it survive a lost node? | See the correction below | `sd-consistency-transactions` |
| Serializable vs weaker isolation | Which invariant spans several rows? | Serializable without retry code for aborted transactions | `sd-consistency-transactions` |
| Optimistic vs pessimistic | What share of attempts conflict? | Optimistic on a hot row: everyone retries | `sd-consistency-transactions` |
| Last write wins vs merge | Is losing one of two concurrent edits acceptable? | "Last" is decided by clocks that disagree | `sd-consistency-transactions` |
| 2PC vs saga | May others see a half-finished state? | A saga gives up isolation, not only atomicity | `sd-consistency-transactions` |

## Services and messages

| Pair | Deciding question | Trap | Skill |
|---|---|---|---|
| Monolith vs microservices | Do teams block each other's releases? | Splitting code but releasing together | `sd-architecture-microservices` |
| Coarse vs fine services | How many calls cross the line per user action? | One service per table | `sd-architecture-microservices` |
| Shared vs own database | Who may change a table without asking? | Sharing "only for reports": the schema is now a public API | `sd-architecture-microservices` |
| Choreography vs orchestration | Can anyone draw the whole flow and see where one order is stuck? | A cycle of events nobody planned | `sd-architecture-microservices` |
| Call vs message | Does the caller need the result to continue? | A queue followed by polling for the answer | `sd-messaging-events` |
| Queue vs log | Will someone new want last week's messages? | Using a log for slow, uneven jobs: one blocks its partition | `sd-messaging-events` |
| At-least-once vs exactly-once | What happens if this runs twice? | Exactly-once ends where the broker ends; the email still goes out twice | `sd-messaging-events` |
| Total vs per-key order | Which items must really be ordered against each other? | One hot key caps throughput | `sd-messaging-events` |
| Push vs pull delivery | Who knows the consumer's capacity? | Push without a limit on unacknowledged messages | `sd-messaging-events` |
| Fewer vs more broker acknowledgements | May a confirmed message be lost when one broker dies? | Counting copies in memory in one zone | `sd-messaging-events` |
| Batch vs stream | What decision changes if the result is an hour older? | Streaming into a report read daily | `sd-messaging-events` |
| REST vs GraphQL | How many clients want different shapes of the same data? | Unbounded query cost | `sd-api-design` |
| Unary vs streaming RPC | Is it many messages over time, or one large answer? | Streams pin load to one server | `sd-api-design` |
| Sync vs async API | Is p99 safely under the shortest timeout on the path? | No way to cancel or to find the job again | `sd-api-design` |

## Failure and recovery

| Pair | Deciding question | Trap | Skill |
|---|---|---|---|
| Retry vs protect the callee | What is the total number of attempts across all layers? | Three layers of 3 attempts = 27 calls | `sd-reliability` |
| Short vs long timeout | What is the callee's p99.9, and how long does the caller wait? | An inner timeout longer than the outer one | `sd-reliability` |
| Idempotency vs simplicity | Can any client, proxy or queue repeat this? | "Duplicates are impossible" is rarely true over a network | `sd-reliability` |
| Eager vs patient breaker | How many calls make a failure *rate* meaningful? | Opening on 2 failures of 3 calls at night | `sd-reliability` |
| Shed vs degrade | Is there a cheaper answer worth giving? | See the correction below | `sd-reliability` |
| Deep queue vs backpressure | How old may an item be and still be useful? | A backlog of work whose users have left | `sd-reliability` |
| Active-active vs passive | Can one region carry all traffic, and has it been tried? | Two regions at 70% each: neither survives the other's loss | `sd-reliability` |
| Single vs multi-region | Is the threat a region outage or a bad deploy? | A second region copies a bad deploy or deletion at once | `sd-reliability` |
| Low RTO/RPO vs cost | What does an hour down, or a minute of lost data, cost? | A target nobody has measured in a drill | `sd-reliability` |

**Source corrections** to the list:

- *Quorums.* A larger read quorum alone does not buy stronger reads. Overlap does: with N copies, `R + W > N` makes every read set meet every write set. The size split only moves latency and fault tolerance. With N = 3, W = 3 and R = 1 give quick reads, but one dead replica stops all writes. Even overlap does not by itself make reads linearizable.
- *Load shedding vs graceful degradation.* The text describes the second as accepting more requests. Degrading means giving a cheaper answer (cached, partial, no recommendations). The two work together: degrade first, shed when that is not enough.

## Concept checklist: where each topic lives

For self-study or to check that a design review forgot nothing. The items come mostly from the contents of a three-part list of 114 concepts (2026): [part 1](https://newsletter.systemdesign.one/p/system-design-concepts), [part 2](https://newsletter.systemdesign.one/p/system-design-core-concepts), [part 3](https://newsletter.systemdesign.one/p/system-design-fundamentals). Only the opening entries are public there; the depth is in these skills. A free one-page tour for beginners is [30 concepts (2025)](https://blog.algomaster.io/p/30-system-design-concepts). Skip its labels of MySQL as CP and Cassandra as AP: the answer depends on the configuration and the operation, and a single MySQL server is not a distributed system at all.

| Skill | Concepts |
|---|---|
| this skill | Scalability, latency, throughput, bandwidth, client-server and stateless design, data compression |
| `sd-reliability` | Availability, reliability, fault tolerance, single point of failure, heartbeats, circuit breaker, bulkhead, retries |
| `sd-networking` | DNS, anycast, TCP and UDP, OSI, HTTP, WebSocket framing, WebRTC, connection pooling |
| `sd-traffic-management` | Load balancing and algorithms, forward and reverse proxy, CDN, DNS balancing, rate limiting |
| `sd-caching` | Distributed cache, eviction, invalidation, stampede, warming |
| `sd-databases` | SQL and NoSQL, indexes, query tuning, denormalisation, materialised views, B-tree, LSM, time series, Bloom filter, HyperLogLog, Merkle tree |
| `sd-data-scaling` | Replication, read replicas, sharding, consistent hashing, change data capture, leader failover, split brain |
| `sd-consistency-transactions` | CAP, PACELC, consistency models, ACID and BASE, quorum, Paxos, Raft, clocks, 2PC, 3PC, saga, outbox |
| `sd-storage` | Block, file and object storage, distributed file systems, checksums, erasure coding |
| `sd-messaging-events` | Queues, pub/sub, delivery semantics, event-driven design, event sourcing, CQRS, batch and stream |
| `sd-api-design` | REST, gateway, backend for frontend, webhooks, long polling, server-sent events |
| `sd-architecture-microservices` | Monolith, microservices, serverless, service discovery, mesh, sidecar, strangler fig |
| `sd-security-identity` | TLS, sessions, JWT, OAuth, OpenID Connect, single sign-on, roles, secrets |
| `sd-observability` | Logs, metrics, traces, correlation IDs |
| `sd-search-geo-bigdata` | Full-text search, vector search, ETL, MapReduce |

Two entries in the free parts need care. WebRTC media flows directly between peers only in small calls; group calls normally pass through a forwarding server (SFU). And TTL is listed among cache eviction policies, yet it is *expiry*: it limits staleness, not memory. A full cache still needs LRU, LFU or similar.
