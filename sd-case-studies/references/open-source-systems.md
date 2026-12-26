# Open-source building blocks, as first explained

Introductory decks and documents for the systems most designs are assembled from. Most date from 2010 to 2015. They explain *why* each system has its shape very well, and describe *today's features* badly. Use them for the first and check current documentation for the second.

Tags: [V] read in the linked deck or page, December 2026; [R] recalled. Everything under "Since then" is [R] unless marked, release numbers included: confirm before relying on one. Arithmetic is worked here from the tagged figures. Slides were read as extracted text, so diagrams were not seen.

Contents: Age check, Scaling patterns, ZooKeeper, Kafka, HDFS, HBase, Cassandra, MongoDB, Memcached, Redis, Storm, Spark, Choosing between them

## Age check

| System | Source and date | Most outdated point in it |
|---|---|---|
| ZooKeeper | Deck, 2013 | Watches are one-shot only |
| Kafka | Deck, 23 July 2013, version 0.8 | Needs ZooKeeper |
| HDFS | Official docs 3.3.5, March 2023 | "Rebalancing not implemented" |
| HBase | Deck, 9 July 2012 | Hope of replacing relational databases |
| Cassandra | Deck, 13 January 2014 | Benchmarks of versions 0.7 and 1.1 |
| MongoDB | Deck, undated; examples use April 2010 | Master-slave replication, no transactions |
| Memcached | Deck, undated; about 2010 from its references | PHP client comparison |
| Redis | Deck, 2011 | No cluster, no scripting, "virtual memory" |
| Storm | Deck, undated; about late 2012, version 0.8.2 | Its place in the field |
| Spark | Deck, undated; about 2015 from the features it calls new | RDD as the only way to handle data |

## Scaling patterns

Source: [Scalable System Design Patterns, October 2010](http://horicky.blogspot.com/2010/10/scalable-system-design-patterns.html) [V]. A short catalogue without numbers. It leaves out failure handling and, as the author says, the data tier. The last two columns are added here [R].

| Pattern | Idea [V] | Breaks when | Guard |
|---|---|---|---|
| Load balancer | Any stateless worker takes the request | State hides in workers | Move sessions out; health checks |
| Scatter and gather | Ask every worker, merge the answers (search) | One slow worker delays all | Deadline, partial results, hedging |
| Result cache | Look for an earlier answer first | Expiry stampede, stale data | Coalescing, versioned keys |
| Shared space | Workers add partial knowledge to a common board | The board is the bottleneck | Partition it |
| Pipe and filter | Data flows through connected workers | One slow stage | Bounded queues, backpressure |
| MapReduce | Parallel disk I/O for batch jobs | Skewed keys | Combiners, salting |
| Bulk synchronous parallel | Rounds in lock-step (Pregel, graphs) | The slowest worker sets each round | Rebalance, checkpoint |
| Execution orchestrator | A scheduler runs ready tasks from a dependency graph (Dryad) | Scheduler is lost | Durable state, idempotent tasks |

Scatter-gather against MapReduce: the author's own follow-up says the first merges at one point, usually where the request was split, while the second has many reducers and pulls its data from a distributed file system.

Why the slow worker matters: if each of 100 workers is slow 1% of the time, 1 - 0.99^100 = 63% of requests meet at least one slow worker.

## ZooKeeper

Source: [Introduction to Apache ZooKeeper, 2013](http://www.slideshare.net/sauravhaloi/introduction-to-apache-zookeeper) [V]. The paper is in [classic-papers.md](classic-papers.md).

**For**: group membership, configuration, naming, locks and leader election, so that each team does not write its own coordination code.

**Design** [V]: a small tree of nodes held in memory on every server. A client keeps one TCP connection to one server. That server answers reads itself; writes go to the leader and need a majority. Nodes are persistent or *ephemeral* (they vanish with the session), and either kind can be *sequential* (a counter is added to the name). Data is read and written whole, with version numbers.

```text
leader election or lock [V]
1. create an ephemeral + sequential node under /lock
2. list children; lowest number holds the lock
3. otherwise watch ONLY the node just before yours
4. when it disappears, list again; to release, delete your node
```

Step 3 is the lesson. If everybody watches the same node, each release wakes all of them: the herd effect.

**Limits and advice in the deck** [V]

- A watch fires once. Changes between the event and setting the next watch are missed, so re-read the state; do not count events.
- Set session timeouts longer than application garbage-collection pauses, or live owners are declared dead.
- Give the transaction log its own disk, and size the heap so it never swaps.
- Reads may lag, within a time bound. The API has a `sync` operation.

**Handle with care** [R]: the deck suggests that members refresh load and CPU figures in their nodes. Each refresh is a majority write: 1,000 hosts every 5 s is 200 writes/s of data nobody needs to be consistent. Send metrics elsewhere. An ephemeral-node lock can also have two believers after a long pause, so the protected resource must check a fencing number.

**Used at the time** [V]: Twitter service discovery, HBase, Solr, YARN.

**Since then**: persistent recursive watches (3.6) remove the re-arm gap; membership can change at runtime (3.5). Kafka no longer needs it. New platforms more often use etcd or an embedded Raft library.

## Kafka

Source: [Introduction and Overview of Apache Kafka, TriHUG, July 2013](http://www.slideshare.net/mumrah/kafka-talk-tri-hug) [V]. The paper is in [classic-papers.md](classic-papers.md).

**For**: activity streams at LinkedIn. Batch was too slow, and existing queues became poor when unread messages piled up.

**Design** [V]: a topic is a set of partitions, each an append-only file. Writes and reads are sequential. Brokers are deliberately simple: consumers track their own position. One message format is shared by producer, disk and consumer, so the broker validates a checksum and stores bytes, and `sendfile` moves file to socket. Each partition has a leader serving all reads and writes; replicas gave safety, *not* read capacity. In a consumer group, each partition has exactly one reader. Order holds only inside a partition, so choose the key that must stay ordered.

**Numbers** [V]

| Figure | Value | Reading it |
|---|---|---|
| Producer and consumer throughput, version 0.7 | 50 MB/s and 100 MB/s | The 100 MB/s is from one broker; no 0.8 figure yet |
| LinkedIn peak writes | 460,000/s | Average: 28 billion/day / 86,400 = 324,000/s, so peak is 1.4x |
| LinkedIn average reads | 2.3 million/s | 7 reads per write |
| Topics | About 700 | About 1,000 consumers |

Seven reads per write is the argument for a log: a queue that deletes on delivery would need seven copies.

| 2013 limit [V] | Since then [R] |
|---|---|
| Not for large payloads; whole message decoded at once | Still true. Store the object elsewhere and send a reference |
| Rebalancing upsets consumers that aggregate by key | Milder: incremental and broker-led rebalancing. State still has to move |
| Partition count is hard to change | Can be raised, not lowered. Raising it sends keys to other partitions and breaks per-key order across the change |
| Many topics hurt disk I/O | Limits are far higher; it still costs files, memory and failover time |
| ZooKeeper for brokers, and for consumer offsets | Offsets moved to an internal topic; ZooKeeper removed in 4.0 (2025) in favour of built-in Raft |
| Acks of 0, a chosen number, or all | 0, 1 or all, with a minimum of in-sync replicas set separately |
| Reads from the leader only | Reading from a nearby follower is possible |
| No protection from duplicates described | Idempotent producer and transactions (0.11) |

Zero-copy does not apply when the broker must encrypt for TLS [R]. Measure with encryption on.

Its best advice needs no update: list the features you need, then choose the queue, not the reverse.

## HDFS

Source: [HDFS Architecture, official docs, version 3.3.5, March 2023](http://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html) [V]. The guide lists it as the open-source version of GFS, which is in [classic-papers.md](classic-papers.md). It was first built for the Nutch web search project.

**For**: very large files read in streams by batch jobs. Throughput matters, latency does not.

**Design** [V]

- One NameNode holds the namespace and block map in memory. File data never passes through it. DataNodes store blocks as ordinary local files.
- Blocks are typically 128 MB. With three replicas, one is near the writer and two are on *one* other rack. That saves cross-rack writes. The price is data on two racks, not three, so less total read bandwidth.
- Writing is a chain: client to first node, first to second, second to third, all streaming at once.
- Files are write-once, with append and truncate, and one writer at a time.
- Metadata changes go to an edit log, folded into an image at checkpoints.
- A silent DataNode is declared dead only after more than 10 minutes, to avoid copying storms from machines that flap. It can be marked *stale* and avoided sooner. Separate "do not use it" from "rebuild it".
- After a restart the NameNode copies no blocks (safe mode) until enough of them have been reported.

**Limits**: aimed at tens of millions of files and hundreds of nodes in a cluster [V]. Small files are the classic problem: at a rule-of-thumb 150 bytes per object and two objects per file, 100 million small files need 100M x 300 B = 30 GB of heap [R].

> Source correction: the page mixes ages. It says one NameNode, then recommends high availability with several NameNodes and a shared journal [V]. It says rebalancing schemes are not implemented, while a balancer tool has long existed [R]. "Official" does not mean every paragraph is current.

**Since then**: erasure coding (3.0) stores cold data at about 1.5x instead of 3x. The larger change is outside HDFS: cloud object storage with table formats such as Iceberg took over many new data lakes, because compute and storage scale separately, and faster networks weakened the case for moving computation to the data.

## HBase

Source: [Intro to HBase, July 2012](http://www.slideshare.net/alexbaranau/intro-to-hbase) [V].

**For**: random reads and writes over data in Hadoop, at hundreds of terabytes.

**Design** [V]: Bigtable's sorted map of (row key, column family, column, timestamp) to bytes. Tables split into regions by key range; each region is served by one RegionServer. A master assigns regions, ZooKeeper coordinates, HDFS keeps the replicas. One row is atomic, several are not. It favours consistency over availability. Three versions of a cell were kept by default.

**The row key is the design.** The deck's audit log shows it [V]:

| Question | Key |
|---|---|
| A user's last 10 actions | `userId_timestamp` |
| Who logged in yesterday | `action_timestamp_userId` |

Two questions, two layouts. The second has a trap the deck does not mention [R]: all current logins go to the end of one range, so one server takes every write. Add a bucket prefix, `hash(userId) % 16`, and scan 16 ranges on read.

**Stated limits** [V]: no joins, secondary indexes or multi-row transactions out of the box; best with appends and overwrites, not read-modify-write. Writes buffered in the client can be lost.

**Since then**: 1.0 came in 2015, and Phoenix adds SQL and indexes. The hope of replacing relational databases was not met. Several large users moved off, citing the cost of running it. Consider it where Hadoop is already run, and a managed Bigtable otherwise.

## Cassandra

Source: [Cassandra Introduction & Features, January 2014](http://www.slideshare.net/planetcassandra/cassandra-introduction-features-30103666) [V]. Published by a vendor's academy account, so read the praise accordingly.

**For**: heavy writes, several data centres, no single point of failure. Begun at Facebook, open source since 2008: distribution from Dynamo, data model from Bigtable.

**Design** [V]: all nodes are peers that communicate by gossip, and any node takes any request. The hashed partition key picks the nodes, and columns are sorted inside a partition. Writes are sequential appends with no read first; conflicts are settled at read time. Consistency is chosen per read and per write:

```text
nodes_written + nodes_read > replication_factor  →  a read overlaps the latest write
RF 3: write 2 + read 2 = 4 > 3   yes, and one node may be down
RF 3: write 1 + read 1 = 2       no: eventual
```

**Numbers** [V]: a 2011 Netflix test used 48 to 288 instances. The largest had 60 clients at about 20,000 writes/s of 400 bytes each, about 1.2 million/s in total. That shows scaling with evenly spread keys, not with a hot key. An eBay slide from June 2013 lists 10+ clusters, 100+ nodes, 250 TB, over 9 billion writes and 5 billion reads a day, or 162,000 operations/s on average. The extracted text runs several systems together, so assigning those figures to Cassandra is an inference. eBay framed it as a complement to relational databases, not a replacement.

**Where the deck is too kind** [R]

- The overlap rule gives fresh reads, not serialisability. The last timestamp wins, so of two concurrent updates one is lost, and clock skew matters.
- "Column-oriented" here means wide rows, not columnar storage for analytics.
- Not mentioned: tombstones, compaction, repair, and partitions that grow without end. These cause most of the operational pain; see Discord in [messaging-realtime.md](messaging-realtime.md).

**Since then**: lightweight transactions (2.0), a new storage engine (3.0), storage-attached indexes and vector search (5.0, 2024). Model one table per query as before.

## MongoDB

Source: [Introduction to MongoDB](http://www.slideshare.net/mdirolf/introduction-to-mongodb), undated, about 2010 [V].

**For**: web applications wanting more features than a key-value store and easier scaling than a relational one.

**Design** [V]: JSON-like documents stored as BSON, no fixed schema, ad-hoc queries, indexes that reach into nested fields and arrays, atomic update operators, and sharding through a router (`mongos`) with config servers. The gain came from giving up joins and complex transactions. The deck itself says it suits highly transactional work, ad-hoc business intelligence and SQL problems less well.

**Three examples that teach the wrong habit at scale** [R]

| In the deck [V] | Problem | Do instead |
|---|---|---|
| Push every comment into the post document | Grows without bound; a document is limited to 16 MB | Embed a few recent ones, keep the rest in a collection |
| Page with skip and limit | Skipping still walks the entries: page 1,000 of 15 passes 14,985 | Continue from the last seen key |
| Add a field by simply starting to write it | Every reader must handle old and new shapes for ever | Version field, backfill, schema validation |

**Since then**: replica sets with automatic failover, journaling, a new storage engine (WiredTiger), `$lookup` joins, multi-document transactions (4.0, 2018) and majority writes by default (5.0). The licence changed from AGPL to SSPL in 2018. "MongoDB loses data" and "MongoDB has no transactions" mostly describe the early years. Check write concern in old deployments.

## Memcached

Source: [Introduction to memcached](http://www.slideshare.net/oemebamo/introduction-to-memcached), by a developer at the social network Netlog, undated, about 2010 [V]. Facebook's later use is in [classic-papers.md](classic-papers.md).

**For**: taking load off the database. Written in 2003 for LiveJournal.

**Design** [V]: a hash table in memory and little else. Servers do not know each other; the *client* maps key to server. No persistence, replication, authentication or key listing. Eviction is least recently used, only when space is needed. Keys up to 250 characters, values up to 1 MB. Use a client with consistent hashing: with naive hashing, one lost server remaps keys across the whole pool and leaves a cold cache.

**Worth copying: invalidate a family of keys by version** [V, reworded in Python]. A user's blog list is cached per page, and nobody knows which pages exist. So put a version in each key and change the version:

```python
def list_version(uid):
    v = cache.get(f"ver:posts:{uid}")
    if v is None:
        v = f"{time.time_ns()}-{random.getrandbits(32)}"   # never reuse an old value
        cache.set(f"ver:posts:{uid}", v)
    return v

def posts_page(uid, start, limit):
    key = f"posts:{uid}:{list_version(uid)}:{start}:{limit}"
    ...                                      # normal get, else query and set

def add_post(uid, data):
    db.insert(uid, data)                     # commit first
    cache.delete(f"ver:posts:{uid}")         # all pages become unreachable at once
```

Old pages are never deleted; they age out. The cost is one more lookup per read. A plain counter is unsafe: if it is evicted and restarts at 1, old pages come back [R].

**Also useful** [V]: replace a join with a list of IDs plus a multi-get of cached users, then one `IN` query for the misses. The worst case is one extra query, not one per row. Caching does not excuse a slow database, since a cold cache sends everything there. The deck's example: 45 hits and 10 misses is 82%.

> Source correction: the deck says a key can be 1 MB; it means the value. One code slide also calls `set` without the key.

**Since then**: the size limit is adjustable, and authentication and flash-backed storage exist. The simple core has not changed, which is why it is still used for plain caching. Stampede protection must come from the client or a proxy.

## Redis

Source: [Introduction to Redis, 2011](http://www.slideshare.net/dvirsky/introduction-to-redis) [V].

**For**: a memcached-like store with useful value types and optional persistence.

**Design** [V]: one thread runs commands, so transactions are easy and a slow command blocks everybody. Types: strings, lists, sets, sorted sets, hashes. Persistence is a snapshot from a forked process or an append-only log.

- The default snapshot rules were 1 change in 15 minutes, 10 in 5 minutes, or 10,000 in 1 minute. So a crash on a quiet server could lose up to 15 minutes.
- Syncing the log on every write avoids loss. The author put its cost at about 99% of speed, in 2011.
- A laptop did about 185,000 to 190,000 simple operations/s. The slide does not give value size, client count or pipelining, so treat it as an order of magnitude.

**Uses shown** [V]: rate counters, leaderboards, queues with blocking pop, pub/sub, geohash lookup, a shard directory.

**An architecture worth noting** [V]: the author's company let the front end read only Redis, with data denormalised for display, while administration used normalised MySQL. A queue synchronised the two. This is a read model with the usual risk: when both stores accept writes, each field needs one owner, and Redis needs a rebuild path [R].

| 2011 deck [V] | Since then [R] |
|---|---|
| Never use `KEYS` | Still true in production; `SCAN` is the replacement |
| Setting a value again clears its expiry | Still true; `KEEPTTL` avoids it |
| Lock with `SETNX` and a timestamp; a crashed holder is "solved easily" | Use `SET key token NX PX ms` and release by comparing the token. Still not safe for correctness without fencing |
| Cluster coming soon; shard in the client | Cluster shipped in 3.0 (2015) |
| Virtual memory exists; do not depend on it | Removed |
| Scripting coming soon | Lua since 2.6, functions since 7.0 |
| Master-slave sync far from perfect | Partial resync added. Still asynchronous, so failover can lose writes |
| Fragmentation; try another allocator | jemalloc is the usual default; active defragmentation exists |

The licence changed in 2024, which led to the Valkey fork; an AGPL option was added in 2025 [R]. Check which one your provider runs.

## Storm

Source: [Introduction to Storm](http://www.slideshare.net/previa/storm-16094009), undated, about late 2012 [V].

**For**: results in real time when Hadoop could only do batches. Created at BackType/Twitter and open-sourced in September 2011.

**Design** [V]: a *topology* is a directed graph of *spouts*, which emit tuples, and *bolts*, which transform them. Nimbus assigns work, Supervisors manage workers, ZooKeeper holds the metadata. Grouping decides which task gets a tuple: random, by field, all, or one. By-field grouping is what makes per-key counting possible.

**Reliability** [V]: each output is linked to its input, and each tuple is acknowledged or failed. This can be turned off for speed.

> Source correction: "guarantees no data loss" needs a condition and has a cost [R]. The source must be able to replay, and processing is *at least once*, so a bolt that adds 1 can add twice. Make bolts idempotent, or use a system with checkpointed state.

**Since then**: Twitter replaced it with Heron (2015). Storm continues at Apache, but new work usually goes to Flink, Kafka Streams or Spark Structured Streaming, which manage state and event time. Read Storm for the vocabulary; do not choose it for a new system without a reason.

## Spark

Source: [Apache Spark Architecture](http://www.slideshare.net/AGrishchenko/apache-spark-architecture), undated, about 2015 [V]. The author worked at Pivotal and contributed to Spark. The extracted text stops before the promised DataFrame section.

**For**: replacing chains of MapReduce jobs, above all iterative ones such as machine learning.

**The case against MapReduce, in numbers** [V]: a typical Hive query became 3 to 5 jobs; each put data on disk at least 3 times; each time meant a write and a read. 3 x 3 x 2 = 18 and 5 x 3 x 2 = 30 passes over the data. Word count was 61 lines of Java against one line.

**Design** [V]: a dataset (RDD) records its partitions, its parents and how to compute it. Transformations only add to the graph; an *action* runs it. Lost partitions are recomputed. The driver cuts the graph into *stages* at each shuffle and runs one task per partition per stage. Losing the driver loses the application [R].

**Shuffle is the expensive part** (file rules [V], example worked here)

| Method | Files written | Example: 1,000 map x 1,000 reduce tasks |
|---|---|---|
| Hash (default before 1.2) | map x reduce | 1,000,000 |
| Hash, consolidated | Concurrent tasks x reducers, on each executor | 20 executors x 4 x 1,000 = 80,000 |
| Sort | One data file and one index per map task | 2,000 |

**Caching** [V]: memory only by default, least recently used first out. What does not fit is recomputed each time, so a cache that is too small helps little. Use the memory-and-disk level when recomputing is costly.

> Source correction: the guide's label suggests Databricks made Spark. It began at UC Berkeley, and its creators founded Databricks [R].

**Since then**: DataFrames and SQL with a query optimiser are the normal interface, and the RDD is a low-level tool. Hash shuffle was removed in 2.0. One shared memory pool (1.6) replaced the fixed fractions shown in the deck. Adaptive execution, on by default from 3.2, merges small partitions and splits skewed joins at run time. Ignore tuning advice built on the old fraction settings.

## Choosing between them

[R] unless a section above says otherwise.

| Need | Start with | Think again when |
|---|---|---|
| Cache | Redis or Valkey; memcached if values are plain | One node's memory or network is full: cluster |
| Records with relations | Postgres or MySQL | Measured write limits: see Figma in [lean-and-storage.md](lean-and-storage.md) |
| Very high write rate, known queries, several regions | Cassandra or ScyllaDB, or a managed equivalent | Queries change often, or updates conflict |
| Several consumers of one event stream, replay | Kafka or a managed log | You only need a job queue: use a simpler one |
| Batch and SQL over large data | A warehouse, or Spark on object storage | Data fits one machine: use one machine |
| Continuous results with state | Flink or Kafka Streams | Results every few minutes are enough: use batch |
| Locks, leader election | The database you have, or etcd in Kubernetes | Many services need it: a dedicated service |

Three lessons run through the ten systems:

1. **Each won by giving something up.** Kafka dropped per-message tracking, memcached dropped durability, MongoDB dropped joins, HDFS dropped random writes. Ask what was dropped before asking how fast it is.
2. **"Coming soon" can take years.** Redis Cluster took about four [R]. Design with what has shipped.
3. **Many later added what they had dropped**: transactions in MongoDB and Kafka, SQL on HBase and Spark. If you need it on day one, a system that began with it is usually safer.
