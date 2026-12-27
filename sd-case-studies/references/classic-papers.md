# Classic systems papers

Tags: [V] taken from the paper's text, December 2026; [S] secondary; [R] recalled. "Derived" marks arithmetic done here from the paper's figures. Each paper describes its system in its publication year, not today.

Numbers with their test conditions are in [classic-papers-measurements.md](classic-papers-measurements.md). Open it before quoting a figure.

Contents: Reading order, How they connect, GFS, MapReduce, Bigtable, Chubby, ZooKeeper, Dynamo, Spanner, Dapper, Kafka, Memcache at Facebook, TAO, Haystack, Products and systems, Reading a paper quickly

## Reading order

| Goal | Read |
|---|---|
| Storage foundations | GFS → Bigtable → Spanner |
| Availability and conflict | Dynamo → Cassandra → DynamoDB 2022 |
| Coordination | Chubby → ZooKeeper → Raft |
| Data processing | MapReduce → Spark → Dataflow/Flink |
| Caching at scale | Memcache at Facebook → TAO |
| Many small objects | GFS (why it does not suit them) → Haystack |
| Operating it | Dapper, then "The Tail at Scale" (Dean and Barroso, 2013 [R]) |

Short of time? Read the lessons sections: Chubby section 4, Bigtable section 9, Dynamo section 6, Dapper section 7, GFS section 7.

## How they connect

GFS stores bytes. Bigtable puts a sorted map on GFS and depends on Chubby for its master lock, root pointer, schemas and access lists. MapReduce reads and writes both, and schedules work near the data. Chubby also picks the GFS master [V].

Spanner (2012) keeps Bigtable-like tablets on Colossus, the GFS successor, and adds a Paxos group per tablet to replicate across data centres. The paper gives the motive: users complained that Bigtable lacked cross-row transactions, handled evolving schemas poorly, and replicated between sites only with eventual consistency [V].

At Facebook, TAO (2013) replaced memcache for graph-shaped data because a look-aside cache fits edge lists badly. Both still share client code and the invalidation pipeline [V].

Outside those companies [R]: HDFS copies GFS, HBase copies Bigtable, ZooKeeper plays Chubby's part, and Cassandra joins Bigtable's data model to Dynamo's distribution.

> Source correction: Spanner is sometimes said to have replaced file-level replication with Paxos. The paper has both: Paxos between sites, on top of a distributed file system.

## GFS

[Google File System, SOSP 2003](http://static.googleusercontent.com/media/research.google.com/zh-CN/us/archive/gfs-sosp2003.pdf) [V]. **Problem**: huge files, appended and streamed, on cheap machines that fail all the time. The largest clusters in 2003 had over 1,000 storage nodes and 300 TB of disk.

**Mechanism**

- One master holds all metadata in memory. Clients ask it where data is, cache the answer, then talk to chunkservers directly. Neither side caches file data.
- 64 MB chunks, three copies by default and spread over racks. Under 64 bytes of master metadata per chunk, so 1 PiB of file data is 16.8 million chunks, or about 1 GiB of memory (derived).
- Only the namespace and the file-to-chunk map are logged. **Chunk locations are not stored**: the master asks each chunkserver at start-up. An earlier version tried to persist them, and keeping the two in step was not worth it.
- A 60-second lease names a primary replica, which orders changes to that chunk. Raising a chunk version number with each new lease exposes stale copies.
- **Data and control travel separately.** Bytes are pipelined along a chain of nearest servers; the short write command goes to the primary.
- Record append is atomic *at least once*, at an offset GFS picks. Readers handle padding and duplicates with checksums and record IDs. A record may be at most a quarter of a chunk.
- Deletes are renames to a hidden name. Space is reclaimed after three days by default, which doubles as an undo.
- Each 64 KB block has a 32-bit checksum, checked before data leaves the server and scanned when idle.

**Consistency offered**

| After | Writes at an offset | Record append |
|---|---|---|
| One writer, success | Defined | Defined, with inconsistent gaps between |
| Concurrent writers, success | Same on all replicas, but may mix fragments | Defined, with inconsistent gaps between |
| Failure | Inconsistent | Inconsistent |

**What went wrong**

- A small executable stored as one chunk was started on hundreds of machines at once and swamped its few servers. The fix was more copies and staggered starts.
- Some disks misreported the IDE protocol versions they supported, and data was corrupted *silently*. That is why the checksums exist.
- The master was once slow because it scanned large directories linearly; binary search over the namespace fixed it.
- An older Linux `fsync` cost grew with file size, which hurt large logs. A kernel lock shared by `mmap` and paging caused time-outs under light load.

**Limits the paper states**: small files are supported but not optimised; low latency is not a goal; single-client writes run at about half the network limit; three copies cost raw storage, and erasure coding was being explored. It warns against generalising from its workload, since applications and file system were tuned for each other.

**Later** [R]: the single master limited file count, and Colossus spread metadata out. HDFS inherited the small-files problem.

**Transfer**: keep the coordinator out of the data path. Do not persist what the owner can simply tell you. Checksum end to end. **Does not transfer** to small objects, overwrites, or user-facing latency.

## MapReduce

[OSDI 2004](http://static.googleusercontent.com/media/research.google.com/zh-CN/us/archive/mapreduce-osdi04.pdf) [V]. **Problem**: hundreds of simple computations were each buried under custom code for distribution and failure. The first version was written in February 2003.

**Mechanism**

- User code is two functions. The framework splits input into M pieces (usually 16-64 MB), runs map near the data, partitions output by `hash(key) mod R`, sorts, and reduces.
- **Make tasks much smaller than machines.** A usual shape was M = 200,000 and R = 5,000 on 2,000 workers. Small tasks balance load and spread recovery. The ceiling is the master: O(M + R) decisions and about one byte per map/reduce pair, so roughly 1 GB for that shape (derived).
- Failure handling is re-execution. Finished *map* tasks are redone when a machine dies, because their output sat on its local disk. Finished *reduce* tasks are safe in GFS.
- Output is committed by atomic rename, so running a task twice is harmless if it is deterministic. Without that, different reducers may see results from different runs of the same map.
- **Backup tasks**: near the end, start a second copy of whatever is still running and take the first to finish. This costs a few percent more resources.
- A combiner does partial reduction on the map side, for commutative and associative functions. It matters when keys are skewed, as with common words.
- Records that crash user code repeatedly can be skipped. Counters give a cheap sanity check.

**Results in brief**: sorting about 1 TB on roughly 1,800 machines took 891 s. Without backup tasks it took 1,283 s, 44% longer, with five reduce tasks holding up the end. Killing 200 of 1,746 worker processes added 5%.

**Causes of stragglers they met**: a failing disk dropping from 30 MB/s to 1 MB/s, other jobs on the machine, and a bug that left processor caches disabled and slowed work over 100 times.

**Impact on people**: one indexing phase shrank from about 3,800 lines of C++ to 700, and one change that had taken months took days.

**Limits the paper states**: a master failure aborts the whole job; no atomic commit across several output files of one task; a sort needs to know the key distribution, by a sampling pass if necessary.

**Authors' lessons**: a restricted model is what makes automatic parallelism and recovery possible; network bandwidth is the scarce resource; redundant execution covers both slow machines and lost ones.

**Transfer**: stragglers can hurt more than crashes, so duplicate slow idempotent work. **Superseded** [R]: Spark keeps intermediate data in memory and plans whole graphs; few people write raw MapReduce now. Data locality matters less where storage and compute are separate. The shuffle remains the expensive step. See sd-search-geo-bigdata.

## Bigtable

[OSDI 2006](http://www.read.seas.harvard.edu/~kohler/class/cs239-w08/chang06bigtable.pdf) [V]. **Problem**: one store for very different needs, from batch crawls to live serving. In production from April 2005 after about seven person-years; by August 2006 there were 388 non-test clusters with about 24,500 tablet servers.

**Model**: a sparse, sorted map from (row, column, timestamp) to bytes. Only single-row operations are atomic. Columns belong to families, which should number in the hundreds at most; columns within a family are unlimited.

**Mechanism**

- Rows are split by range into tablets of 100-200 MB by default, roughly 10 to 1,000 per server. Each tablet has one server at a time.
- Tablet locations form a three-level tree starting from a Chubby file. Clients cache them and seldom contact the master.
- Writes go to a commit log, then a sorted memtable, which is flushed to immutable SSTables. Reads merge both. A *minor* compaction flushes, a *merging* one limits file count, and a *major* one rewrites everything and truly removes deleted data.
- One commit log per server, not per tablet, for better batching. The price is paid at recovery: the log is sorted by tablet first, so that 100 new owners do not each read it all.
- Two log-writer threads per server write to separate files, and the server switches when one is slow. That hides GFS latency spikes.
- Bloom filters avoid reading files that cannot hold the key. Locality groups store families that are read together in their own files, optionally in memory.
- A tablet server holds a Chubby lock and stops serving if it loses it. The master deletes the lock file before reassigning tablets, so the old server cannot come back.

**Row key design is the schema.** Reversed host names keep one site's pages together, which helped page contents compress about 10 to 1. Google Analytics used (site name, session time), so one site's sessions are contiguous and in time order. A key that *starts* with a timestamp would send all new writes to one tablet [R].

**Results in brief**: from 1 to 500 servers, in-memory random reads grew almost 300 times but disk random reads only about 100 times, because a 64 KB block crossed the network for each 1,000-byte value. Applications with that pattern usually chose 8 KB blocks.

**Lessons section, worth reading**

1. Failures are more varied than crash and partition: corruption, clock skew, hung machines, one-way partitions, bugs in dependencies, quota overflow.
2. Wait to add features until their use is clear. General transactions were planned, then left out because most applications needed single rows only. Spanner later reported the opposite pressure (see How they connect), so read this as "defer", not "never".
3. Monitor at system level, including clients. Sampled RPC traces found lock contention and stuck metadata reads.
4. Simple designs win. Their first membership protocol was simple but hurt availability; the refined one relied on rarely used Chubby features and was a debugging sink; they replaced it with a simpler one on well-worn features.

**Transfer**: the LSM storage engine in Cassandra, HBase, RocksDB and ScyllaDB [R]. **Does not transfer** when you need joins, secondary indexes or multi-row atomicity, which this version lacked.

## Chubby

[OSDI 2006](http://static.googleusercontent.com/external_content/untrusted_dlcp/research.google.com/en/us/archive/chubby-osdi06.pdf) [V]. A lock service with a small-file API. A cell is usually five replicas, one of them an elected master that serves all reads and writes. The author calls it engineering, not research.

**Why a service and not a consensus library**

- Prototypes become important before anyone restructures them. Electing a master takes two statements and one extra RPC parameter.
- Winners must be advertised somewhere, so locks and small files belong together.
- Developers know locks, or believe they do.
- A client system with a single live instance can still make progress safely.

**Mechanism**

- **Coarse locks**, held for hours or days. The lock rate then does not follow the application's request rate, and a short outage hurts little. Locks are advisory.
- Sessions with keep-alives: 12 s lease extension by default, up to about 60 s under load. A 45 s grace period lets clients survive a master change; meanwhile the library warns the application that its session is in jeopardy.
- **Sequencers**: a lock holder passes a token containing the lock's generation number, and the receiving server rejects stale ones. This is today's fencing token. For servers that cannot check, a **lock-delay** of up to one minute blocks others after a holder vanishes; the paper calls it imperfect.
- **Consistent caching by invalidation**: a write waits until every caching client has acknowledged or its lease has run out. Absence of a file is cached too.

**What it was really used for**: naming. DNS relies on time-outs: 3,000 processes that all talk to each other, with a 60 s TTL, need 150,000 lookups a second. Invalidation removes that load.

**What went wrong**

- Outages: 61 in 700 cell-days, 52 of them under 30 s. Data was lost six times in a few dozen cell-years: four software errors, two operator errors, none from hardware.
- Fail-over code runs rarely and was a rich source of bugs.
- Starting one 3,000-process job could overwhelm the master until name entries were batched, about 100 per lookup.
- No storage quota. One team's module spread until a 1.5 MB file was rewritten on every user action. A 256 KB file limit followed, and moving the data out took about a year.
- Developers wrote endless retry and polling loops. Teaching did not stop it; making repeated opens cheap did.
- Many applications crashed themselves on the "master changed" event. One system ran recovery for tens of minutes on hundreds of machines after each election.
- Keep-alives over TCP lost sessions in congestion, because TCP back-off ignores lease deadlines. They moved to UDP.

**With hindsight**: a separate cancel call, proxies sooner, and storage quotas. Fine-grained locking, planned for, had not been needed.

**Transfer**: a lock without fencing is unsafe. Cut client traffic before tuning the server: 93% of calls were keep-alives. Ask of each new user, "does your load on this service grow with your users or data?" A dependency that is almost always up trains its users to ignore its failure; Google later caused planned Chubby downtime for this reason [R]. **Not suited to** publish/subscribe, bulk data or short locks.

## ZooKeeper

[USENIX ATC 2010](https://www.usenix.org/legacy/event/atc10/tech/full_papers/Hunt.pdf) [V]; listed [slides](http://www.slideshare.net/sauravhaloi/introduction-to-apache-zookeeper).

- Not a lock service but a kernel for building one: a tree of small nodes, ephemeral nodes that vanish with the session, sequential names, and one-time watches.
- Guarantees: writes are linearizable, and each client's requests run in order. **Reads are served locally and can be stale**; call `sync` first when that matters.
- Reads scale with servers; writes get slower with more, since a majority must agree. The paper targets read:write ratios from 2:1 to 100:1, at tens to hundreds of thousands of operations a second.
- Lock without a herd: create a sequential ephemeral node and watch only the one just before yours.

**In practice** [R]: long GC pauses expire sessions and drop locks; put its log on a dedicated disk; never store bulk data. Kafka removed its ZooKeeper dependency in 4.0 (KRaft). etcd is the common choice near Kubernetes. See sd-consistency-transactions.

## Dynamo

[SOSP 2007](http://www.read.seas.harvard.edu/~kohler/class/cs239-w08/decandia07dynamo.pdf) [V]. **Problem**: the shopping cart must accept writes even during failures. A typical target was 99.9% of reads and writes within 300 ms, because averages hide the customers with the longest histories. One page could call over 150 services.

| Technique | Purpose |
|---|---|
| Consistent hashing with virtual nodes | Spread data, add nodes gradually, give stronger machines more |
| Vector clocks | Detect concurrent versions; the *application* merges them |
| Sloppy quorum, hinted handoff | Keep accepting writes when the usual nodes are down |
| Merkle trees | Find differences between replicas cheaply |
| Gossip | Spread membership without a master; joins and removals are explicit admin commands |
| Read repair | Fix stale copies noticed during a read |

**Mechanism details**

- Any node takes a request; if it is not one of the key's top N nodes, it forwards to one that is, which coordinates. The node that answered the previous read fastest is preferred for the write, which improves the chance of reading your own write.
- Common setting (N, R, W) = (3, 2, 2). R + W > N gives overlap only with strict membership. With a sloppy quorum the read and write sets can miss each other, so this is not strong consistency.
- W = 1 accepts a write while any node lives. R = 1 with W = N makes a read-heavy store, used for the product catalogue.
- Vector clocks are cut at a threshold, for example 10 entries, by dropping the oldest. The authors note the risk and had not seen it cause trouble.
- Three usage patterns: business merge (cart), last write wins by timestamp (sessions), and near-read-only data (catalogue).
- The cart merge never loses an "add", but **deleted items can come back**.

**What changed after launch**

| First design | Problem | Replacement |
|---|---|---|
| Random tokens define the ranges | Existing nodes must scan their stores to hand over data; joining took almost a day in peak season; Merkle trees recomputed; archiving awkward | Fixed equal-size partitions, with placement decided separately. Partitions move as files, and membership data shrank by three orders of magnitude |
| First node coordinates all writes for a key | Uneven load broke latency targets | Any of the top N may coordinate |
| Global failure detector | Not needed once joins and leaves were explicit | Each node judges its peers locally |
| Background repair runs freely | Slowed customer requests | Admission control driven by foreground latency |
| Load balancer picks a node | Extra hop | Optional client library that routes directly |

**Results in brief**: in a day of cart traffic 99.94% of requests saw exactly one version. Extra versions came mainly from many concurrent writers, often robots, and not from failures. Buffering writes in memory cut p99.9 latency by a factor of 5 at peak, at the risk of losing writes in a crash; asking one replica for a durable write limits that.

**Limits the paper states**: single-key operations only, objects usually under 1 MB, no isolation, trusted network with no authentication. Every node knows the full routing table, which suits a few hundred nodes, not tens of thousands.

> Source correction: one source list labels this paper "DynamoDB, document-oriented". DynamoDB is a separate managed service. It uses a leader per partition with Multi-Paxos and conditional writes, and it does not hand conflicting versions to the client. Read [the DynamoDB paper, ATC 2022](https://www.usenix.org/conference/atc22/presentation/elhemali), whose abstract cites 89.2 million requests/s at peak on Prime Day 2021 [V].

> Source corrections: a [2024 newsletter retelling](https://newsletter.systemdesign.one/p/amazon-dynamo-architecture) [S] is an easy first read and adds background: a clustered relational database had caused peak-season outages, and about 70% of operations needed only key-value access. On four points follow the paper: (1) one physical node owns *many* ring positions, not one position many servers; (2) R + W > N with a sloppy quorum does not promise the latest value; (3) version A precedes B if *no* counter is higher and at least one is lower, not only if all are lower; (4) nodes judge failure locally, while joins and removals are explicit commands, so gossip silence does not remove a node.

**Transfer**: decide who resolves conflicts, and separate partitioning from placement. Porting was easy at Amazon because its applications already handled inconsistency; most teams cannot write a correct merge, which is why this design is rarer than its fame suggests [R].

## Spanner

[OSDI 2012](http://research.google.com/archive/spanner-osdi2012.pdf) [V]. **Problem**: teams wanted SQL-like queries and transactions across regions. The first customer, the F1 ads system, had needed over two years for its last manual MySQL reshard, of a database of only tens of terabytes.

**Mechanism**

- Each tablet has its own Paxos group with a long-lived leader (10 s leases). Two-phase commit runs between group leaders. Since each participant is replicated, a dead machine need not block commit. Most transactions touch one group and skip two-phase commit.
- **Directories**, sets of rows sharing a key prefix, are the unit of placement and movement. `INTERLEAVE IN` stores child rows beside their parent, so the schema declares locality.
- **TrueTime** returns an interval that contains the true time. Uncertainty ε moved between about 1 and 7 ms, mostly 4 ms, using GPS and atomic clocks because they fail in different ways. Between 30 s polls, local drift is assumed to be 200 µs per second.
- **Commit wait**: pick a timestamp no lower than the latest possible "now", then wait until it has certainly passed before anyone can see the data. The expected wait is at least 2 x the average ε, usually overlapped with Paxos. So if T1 commits before T2 starts, T1's timestamp is lower everywhere.
- Read-only transactions take no locks and can use any replica that is recent enough. They must be declared as such in advance.
- Read-write transactions use locks, not optimistic control, because long transactions with conflicts do badly under the latter. Their own reads do not see their buffered writes.
- Schema changes get a timestamp in the future, so they rarely block other work.

**Results in brief**: commit wait cost about 5 ms and Paxos about 9 ms with sites under 1 ms apart. Two-phase commit was reasonable up to 50 participants and clearly slower at 100. F1 measured averages of 8.7 ms for reads, 72.3 ms for single-site commits and 103.0 ms for multi-site commits, with wide spread, partly from lock conflicts.

**What went wrong or was dropped**: several Paxos groups per tablet, too complex; every write logged twice, an admitted shortcut; losing the leaders' zone without warning nearly stopped reads, with recovery taking about 10 s as leases ran out; two time masters taken down for maintenance raised ε for about an hour.

**Limits the paper states**: weak single-node speed on complex SQL; no automatic secondary indexes yet, so F1 built its own. It took over five years to reach this design, partly from realising late that users needed database features and not just replication.

**Cost**: if locks are held for the whole commit, a row updated in sequence manages about 1 / 72 ms = 14 updates a second at F1's single-site average (derived). Avoid hot counters.

> Source corrections: a [2024 newsletter version](https://newsletter.systemdesign.one/p/cloud-spanner-database) [S], free part only, has a follower ask the leader for the latest timestamp on every read. That resembles strong reads in today's managed Cloud Spanner [R]; in the paper a sufficiently recent replica can answer alone. It treats TrueTime as an accurate clock and, in that part, omits commit wait, which is what makes the order safe. "Snapshot isolation" there means lock-free snapshot reads; read-write transactions are serialisable, which is stronger than the isolation level of that name. The "4.77 billion users" headline is not explained and measures no database load.

**Transfer**: bounded clock uncertainty can be bought with waiting, and an API that admits its uncertainty is safer than one that hides it. Their argument on transactions: let teams fix slow ones as they appear, instead of having everyone code around their absence. CockroachDB gets a similar result without special clocks by using hybrid clocks and retrying reads that fall in the uncertain window; its guarantee is slightly weaker [R]. AWS and others now offer tightly synchronised clocks [R].

## Dapper

[Google technical report, 2010](http://static.googleusercontent.com/media/research.google.com/en//pubs/archive/36356.pdf) [V]. **Problem**: one search could touch thousands of machines and many teams' services, and experienced engineers often guessed wrongly where time went. Written after two years in production.

**Mechanism**

- A trace is a tree of spans linked by 64-bit IDs that travel with each RPC. The common span has two hosts, client and server.
- Instrumenting the shared RPC, threading and callback libraries covered nearly everything. Only 40 C++ and 33 Java programs, out of thousands, needed manual help. The core was under 1,000 lines of C++.
- Spans go to a local log, are pulled by a daemon and end in Bigtable, one row per trace. Collection is separate from the request, because trace data can dwarf small replies and some calls outlive their parent.
- **Two rounds of sampling.** At run time, a uniform 1 in 1,024 at first, with an adaptive target of traces per second being rolled out so that quiet services are sampled more. At collection, a hash of the trace ID keeps or drops the *whole* trace, and one setting controls the storage rate at once.
- Payloads are not recorded, for privacy. Applications opt in through annotations, and 90% of traces had at least one.

**Results in brief**: a root span cost 204 ns and a child 176 ns. Tracing every web search request raised average latency by 16.3% and cut throughput by 1.48%; below 1 in 16 the effect was within measurement error.

**Uses nobody planned**: checking that sensitive services talk only to permitted ones, resource accounting, comparing RPC compression. Others mapped service dependencies and charged network traffic to applications. The authors credit opening the data through a simple API. One team put its latency gain at two orders of magnitude.

**Limits the paper states**

- Batched work is blamed on a single request.
- It shows *where* time went, not always *why*: a request may be slow because of others queued ahead of it.
- Designed for online requests; batch jobs need another unit, such as a shard.
- Collection was under 15 s at the median, but for about a quarter of the time the 98th percentile stretched to hours. For incidents, engineers read the daemons directly.
- An index took only 26% less space than the traces themselves, so only one was kept: service, then host, then time.

**Transfer**: instrument the shared library, not each service. That worked because Google had one RPC system and one threading model; in a mixed estate, expect gaps at the edges. OpenTelemetry, Jaeger and Zipkin descend from it [R]. Sampling before the outcome is known misses rare failures, hence tail sampling [R]. See sd-observability.

## Kafka

[Paper, NetDB 2011](https://notes.stephenholiday.com/Kafka.pdf) [V]; listed [talk slides](http://www.slideshare.net/mumrah/kafka-talk-tri-hug).

- A topic is a set of append-only logs. A message is addressed by offset, and the *consumer* tracks its position, so the broker keeps no per-message state and rewinding is free.
- Speed comes from sequential disk writes, the OS page cache, batching, and `sendfile`. In the test, one producer sent 50,000 messages/s unbatched and 400,000/s in batches of 50. Overhead was 9 bytes a message against 144 for ActiveMQ.
- Read the test's fine print: the producer did not wait for any acknowledgement, and the paper says so. Replication was future work.
- Order holds within a partition only; delivery is at least once.

**Since then** [R]: replication with in-sync replicas, `acks=all`, idempotent producers, transactions, KRaft, tiered storage. Do not size a modern cluster from 2011 numbers. See sd-messaging-events.

## Memcache at Facebook

[NSDI 2013](https://cs.uwaterloo.ca/~brecht/courses/854-Emerging-2014/readings/key-value/fb-memcached-nsdi-2013.pdf) [V]. Over a billion requests a second and trillions of items. Two rules shaped it: change only what users or operators feel, and treat the chance of reading stale data as a dial, not an absolute.

**One cluster: latency and load**

- **Look-aside**: read cache, on a miss read the database and set. On update, write the database and *delete* the key, since deletes are idempotent.
- Servers never talk to each other. All routing and batching sits in a stateless client or its proxy, `mcrouter`.
- One popular page fetched 521 items on average. The client orders fetches by dependency and batches them, 24 keys at a time on average.
- Reads use UDP, and an error counts as a miss (without a refill, to avoid adding load). Sets and deletes use TCP.
- Window-based flow control on the client avoids incast. Too small a window adds round trips; too large a one floods switches.
- **Leases** fix two problems. On a miss the server gives one client a 64-bit token to fill the key. A delete cancels the token, so an old value cannot be set late. A token is issued once per 10 s per key by default and others wait briefly, so the database is not stampeded. Applications that tolerate it can take the recently deleted value instead of waiting.
- **Pools**: keys with fast turnover push out slow ones that are still valuable, so they are separated. A small, very hot set is *replicated* instead of split, because fetching 100 keys costs a server little more than fetching one.
- **Gutter**: a spare pool, about 1% of servers, takes over for a few failed ones with short expiry. Rehashing the keys to survivors instead could overload them, since one key can be 20% of a server's requests.

**One region: several clusters**

- **Invalidation from the commit log**: a daemon on each database (`mcsqueal`) reads committed statements and sends batched deletes to every cluster. Compared with web servers broadcasting, it packs better, and lost or misrouted deletes can be replayed.
- Large, rarely read items live in one regional pool instead of being copied to each cluster.
- **Cold cluster warm-up**: a new cluster fills from a warm one, taking hours instead of days. Deletes there block re-adding for two seconds to limit a stale-fill race.

**Many regions**

- One region has the master databases. A **remote marker** says "this key was just written; read from the master region". Losing a marker can expose stale data, unlike losing a cached value.
- Best-effort eventual consistency. Stricter ideas rarely left the design stage because of cost.

**Results in brief**: for herd-prone keys, leases cut peak database load from 17,000 to 1,300 queries/s. Gutter reduced client-visible failures by 99%.

**Operations**: upgrading a set of servers could take over 12 hours, since refilling had to be paced. Keeping the data in shared memory across a restart addressed that.

**Authors' lessons**: separate cache from storage so each can scale; monitoring and operability matter as much as speed; keep logic in stateless clients; support gradual rollout and rollback; keep it simple.

**Transfer**: single-flight fills, deletes from the change log, and a small failover pool. **Order matters**: the paper groups its mechanisms by the scale that needs them. With one cache cluster and one region, look-aside plus leases is most of the value. See sd-caching.

## TAO

[USENIX ATC 2013](https://cs.uwaterloo.ca/~brecht/courses/854-Emerging-2014/readings/data-store/tao-facebook-distributed-datastore-atc-2013.pdf) [V]. **Problem**: every page view re-checks privacy and pulls hundreds of items from the social graph. With look-aside caching, changing one edge meant reloading the whole list, control logic was spread over clients, and reading your own write across regions was expensive.

**Mechanism**

- Data is typed objects and typed, directed, time-stamped associations. The API is small: get object, get specific edges, range over edges (newest first), time range, count.
- MySQL stays as the store, partly for backups, bulk loads and debugging tools. An edge lives on the shard of its source object, so each edge query needs one server.
- **Two cache levels.** Clients talk to the nearest *follower* tier. Followers send misses and writes to the region's single *leader* tier, which alone normally talks to the database. Each region has one leader tier and at least two follower tiers. One coordinator per item serialises writes and stops herds.
- Writes go to the leader in the shard's *master* region; reads stay local. Follower read misses were 25 times as common as writes, so this is the right way round.
- Followers get an invalidation for objects but a **refill** for edge lists, since dropping one entry could discard a long cached prefix.
- Two-way edges are two writes, often on two shards, and *not* atomic; a background job repairs half-written pairs.
- Hot items: shards are cloned over several followers, and very hot values are cached in the client with a version number.

**Consistency**: eventually consistent. Within one follower tier you read your own writes, if at most one failure is involved. Failing over to another tier can break that. A read can be marked critical and sent to the master region, for example during login.

**Limits the paper states**: a query returns at most a set number of edges (typically 6,000); longer lists are paged and never fully cached. So "does this edge exist?" on a very connected object went to the database whenever the answer was no, until callers were changed to ask from the other end or bound the time. There is no compare-and-set. It accepts less write availability than Dynamo to avoid merging conflicts.

**Results in brief**: 99.8% of requests were reads, at a billion a second; hit rate 96.4%; failed queries 4.9 in a million over 90 days. Most edge queries came back *empty*, so caching "nothing here" and zero counts pays.

> Source correction: "two cache tiers per region" is a common shorthand. There are two *levels*; the follower level has several tiers.

**Transfer**: offer the narrow query you can make fast instead of a general graph language, and move control logic from clients into the cache once the data model is fixed. **Does not transfer** when stale reads are unacceptable or you need traversals, search or analytics.

## Haystack

[OSDI 2010](https://www.usenix.org/legacy/event/osdi10/tech/full_papers/Beaver.pdf) [V]. **Problem**: 260 billion images, over 20 PB, 1 billion new photos (60 TB) a week, and over a million images a second at peak. Photos are written once, read often, never modified and rarely deleted. Each upload is stored in four sizes, so 60 KB is the total per photo (derived).

**Why the old design failed**: one file per photo on NFS appliances often took over 10 disk operations per read, with thousands of files in a directory, and still about 3 with hundreds. Most of that was metadata. A CDN and extra caches helped only popular photos; requests for old ones are spread too thinly to cache. MySQL, the appliances and Hadoop were all judged a poor fit for that long tail.

**Mechanism**

- **Store**: photos ("needles") are appended to files of about 100 GB. An in-memory map gives file offset and size, so a read needs at most one disk operation in nearly all cases. It costs 10 bytes of memory per image, against 536 for one XFS inode structure.
- **Directory**: maps logical volumes to physical copies, balances load, and decides whether a request goes to the CDN or the internal cache. A photo is written to every copy of its volume.
- **Cache**: keeps a photo only if the request came straight from a user and the store machine is still taking writes. A miss from the CDN is unlikely to hit here, and new photos are the ones in demand.
- An index file is written asynchronously, to speed restarts. After a restart the machine scans only the needles added since the last index record, and a stale index entry for a deleted photo is caught when the needle is read.
- Deletes set a flag; compaction reclaims space later. About 25% of photos were deleted within a year.
- A random cookie in the URL stops people guessing photo addresses.
- A checker tests each store machine and marks its volumes read-only when it keeps failing. Rebuilding a machine took hours, limited by its network card.

**Results in brief**: per usable terabyte, 28% cheaper and about 4 times the reads per second of the earlier appliances. The store reached 85% of raw disk throughput.

**When they say to build your own**: they decline to give rules. Their case rested on one measured bottleneck, metadata reads, that their existing systems did not address. Simplicity let them ship in months.

**Transfer**: pack small objects into large ones with an index in RAM. Test whether your cache misses are a *long tail*; if so, more cache will not help and the origin must get cheaper. **Does not transfer** to data that changes often. Successor designs erasure-code warm data (f4, 2014 [R]). See sd-storage.

## Products and systems

Other systems from the source lists. Their links are introductory slides; prefer current official docs.

| System | In one line | Know this |
|---|---|---|
| [HDFS](http://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html) | Open-source GFS | Small files exhaust the NameNode; object storage has replaced it in many new builds |
| [HBase](http://www.slideshare.net/alexbaranau/intro-to-hbase) | Open-source Bigtable | Strongly consistent per row; a region is unavailable during failover |
| [Cassandra](http://www.slideshare.net/planetcassandra/cassandra-introduction-features-30103666) | Bigtable model, Dynamo distribution | Last write wins by timestamp, not vector clocks; design one table per query |
| [MongoDB](http://www.slideshare.net/mdirolf/introduction-to-mongodb) | Document store | Old criticisms often concern old defaults; check the write concern in your version |
| [Redis](http://www.slideshare.net/dvirsky/introduction-to-redis) | In-memory data structures | Commands run on one thread; replication is asynchronous, so failover can lose writes |
| [Memcached](http://www.slideshare.net/oemebamo/introduction-to-memcached) | Plain memory cache | Multi-threaded; servers do not know each other |
| [Spark](http://www.slideshare.net/AGrishchenko/apache-spark-architecture) | In-memory batch and micro-batch | Rebuilds lost partitions from lineage; skew is the usual problem |
| [Storm](http://www.slideshare.net/previa/storm-16094009) | Early stream processor from Twitter | At-least-once core; Twitter replaced it with Heron; new work usually picks Flink |
| Google architecture: [web-scale-classics.md](web-scale-classics.md) | Early overview, about 2006-2008 | How the layers fit together |

> Source correction: the list calls Bigtable and Cassandra "column-oriented". They are wide-column stores: rows are located by key and columns grouped in families. Column-oriented normally means analytics engines such as BigQuery or ClickHouse.

## Reading a paper quickly

1. Abstract and introduction: what was unacceptable before?
2. Design goals *and non-goals*. Non-goals tell you when not to use it.
3. The main figure, then follow one write and one read through it.
4. Failure section: what happens when each box dies?
5. Production experience and lessons. Often the best part, and usually near the end.
6. Evaluation last, asking about baseline, hardware and acknowledgements.
7. Search for what replaced it, and why.
