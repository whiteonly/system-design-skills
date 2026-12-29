# Wide-column stores: Cassandra, ScyllaDB, HBase, Bigtable

Contents: The model · Not a column store · When to use · Cassandra architecture · Cassandra data modelling · Partition sizing · Clustering and secondary indexes · Consistency levels · Tombstones · Lightweight transactions, batches, counters · Compaction and repair · Operating a fleet · Drivers · Moving to Cassandra · HBase and Bigtable · HBase in production · Failure modes · Monitoring · Cases

## The model

A sparse, sorted, multi-level map: `row key → column family → column → timestamp → value`. Rows can have different columns, absent cells cost nothing, and each cell carries a timestamp that decides which version wins.

CQL presents this as tables. The primary key has two parts with different jobs:

```sql
PRIMARY KEY ((tenant_id, day), event_time, event_id)
--            └ partition key ┘ └ clustering columns ┘
```
The partition key is hashed to choose nodes. Clustering columns sort rows inside the partition. A query should name the full partition key and may range over clustering columns from the left. Without the inner parentheses, the *first* column alone is the partition key: `PRIMARY KEY (a, b, c)` partitions by `a`.

**INSERT is an upsert.** Two rows with the same full primary key become one, with no error. A [BMC tutorial](https://www.bmc.com/blogs/cassandra-clustering-columns-partition-composite-key/) shows it by accident: four books inserted under `(isbn, author, publisher)` leave three rows, because one author has two titles with the same publisher. Changing which columns form the partition key does not help; the whole key must identify the row. End it with a unique ID.

> Source correction: the primer says Bigtable, HBase and Cassandra all keep keys in lexicographic order. Bigtable and HBase do. Cassandra's default partitioner hashes partition keys, so ranges *across* partitions are not efficient; only clustering columns within one are ordered. Super column families are a dead Cassandra feature.

## Not a column store

Wide-column stores group all cells of a partition together, which serves point reads and slices. Columnar stores (Redshift, ClickHouse, Parquet) keep each column separately, which serves scans. The awesome-scalability list files Cassandra, HBase and Redshift under one "columnar" heading; treat them as different categories. Redshift is in [olap-columnar.md](olap-columnar.md). Tutorials repeat the confusion: the BMC page above and [Edureka's HBase guide](https://www.edureka.co/blog/hbase-architecture/) (2022) both explain these stores with the column-by-column layout of an analytics database. The [DataStax architecture page](http://docs.datastax.com/en/cassandra/3.0/cassandra/architecture/archIntro.html) has the accurate term, *partitioned row store*.

> Source correction: "increased write time" is sometimes listed as a drawback. These are LSM engines and writes are their strongest operation; the weak points are ad hoc queries, deletes and read-before-write.

## When to use

Good fit: heavy sustained writes, data that grows without bound, queries known in advance, multi-region active-active, tolerance for eventual consistency. Messages, events, activity feeds, device history, write-heavy time series.

Poor fit: joins, ad hoc filters, uniqueness and balances, queues (tombstones), small data. Three nodes with replication factor 3 to hold 200 GB is mostly cost. Also avoid it early in a product's life, while queries still change weekly ([Sadalage, 2014](https://www.thoughtworks.com/insights/blog/nosql-databases-overview)): each new query pattern means a new table and a backfill.

## Cassandra architecture

- **Ring**: every node owns token ranges, split into virtual nodes (16 per node by default since 4.0). Adding a node moves only the ranges it takes over.
- **No leader**: any node coordinates a request and sends it to all replicas, waiting for as many as the consistency level needs. Membership spreads by gossip.
- **Write path**: commit log append, memtable, acknowledge; flush to SSTable later. No read, no lock.
- **Read path**: Bloom filter, partition index, data file for each candidate SSTable, merged by timestamp. The coordinator asks one replica for data and others for digests, and repairs a mismatch.
- **Replication**: `NetworkTopologyStrategy` with a factor per datacenter. Never `SimpleStrategy` in production.
- **Topology**: the snitch tells nodes their datacenter and rack. Use `GossipingPropertyFileSnitch` (or your cloud's); the default `SimpleSnitch` knows neither. A "datacenter" is a replication and workload group: give analytics or search its own logical one so its scans do not slow serving, but never stretch one over two physical sites.
- **Hinted handoff**: missed writes are kept for a down node for 3 hours by default. Longer outages need repair.

Conflicts are resolved per cell by last timestamp, so clock skew silently discards writes. Run NTP and alarm on drift. See the [Cassandra paper](http://www.cs.cornell.edu/projects/ladis2009/papers/lakshman-ladis2009.pdf) and the [architecture overview](http://docs.datastax.com/en/cassandra/3.0/cassandra/architecture/archIntro.html) (3.0, archived; it loosely says the token comes from the primary key, but it comes from the partition key only).

ScyllaDB keeps the data model and protocol on a shard-per-core C++ engine, usually with fewer, larger nodes.

## Cassandra data modelling

**One table per query.** Start from the queries, and duplicate data freely, because writes are cheap.

1. Write each query as "given X, return Y ordered by Z".
2. X is the partition key. Z becomes clustering columns, with direction. Add a unique ID as the last clustering column.
3. Compute partition size over its lifetime. If unbounded, add a **bucket** to the partition key.
4. Check spread: is any X vastly busier than others?
5. Write the same event to each table from one code path, or from a log consumer.

```sql
CREATE TABLE messages_by_channel (
  channel_id bigint, bucket int, message_id bigint,     -- time-ordered ID
  author_id bigint, body text,
  PRIMARY KEY ((channel_id, bucket), message_id)
) WITH CLUSTERING ORDER BY (message_id DESC);
```
Reading the latest 50 starts at the current bucket and walks back until 50 are found. Quiet channels then read many empty buckets, so keep a small table of non-empty buckets or bound the walk. Discord's [message storage post](https://blog.discordapp.com/how-discord-stores-billions-of-messages-7fa6ec7ee4c7) is the usual reference for this structure. The link now leads to the blog's front page, so what follows is recalled, not checked: 10-day buckets, tombstone trouble in channels whose messages were mostly deleted, and a later move to ScyllaDB.

**The clustering key must make the row unique.** Textbook chat tables often use `PRIMARY KEY ((conversation_id), sent_at)`. Cassandra timestamps have millisecond precision and `INSERT` is an upsert, so two messages in the same millisecond become one, with no error. In a room with 50 messages/s, spread at random, that is about 50 × 49 / 2 / 1,000 ≈ 1.2 colliding pairs every second. Cluster by a unique time-ordered ID as above, or add the ID after the timestamp.

**Redesign the queries, not only the schema.** Yelp ([2016](https://engineeringblog.yelp.com/2016/08/how-we-scaled-our-ad-analytics-with-cassandra.html), over 100,000 advertisers) moved ad statistics from MySQL with `campaign_id` as partition key and `day` as clustering column, which mirrored the existing function "stats for one campaign". Single-campaign reports were fine. The monthly report for *all* campaigns called that function thousands of times, each slightly slower than in MySQL, and the total became a problem. It needed a second table partitioned by day. Minimise partitions read per request; if a report loops over keys, it wants its own table. (At high volume a bare `day` key is a hot partition, so add a hash bucket.)

## Partition sizing

Guideline: under 100 MB and about 100,000 rows, with a practical preference for 10 MB. Newer versions tolerate more, but repair, compaction and heap pressure still scale with the largest partition. The format's hard limit is 2 billion cells.

Worked: a sensor sends 1 reading/s at 100 B stored.
- One day: 86,400 rows, 8.64 MB. A day bucket is comfortable.
- Seven days: 604,800 rows, 60.5 MB. Within the byte limit, over the row guideline.
- One year unbucketed: 31.5 M rows, 3.15 GB. Will fail in production.

A range query for 30 days with day buckets means 30 partition reads. Issue them concurrently and individually; do not use `IN` with 30 keys, which burdens one coordinator.

Bucket by time for steady writers, by `hash(id) % N` for one overwhelming entity, or by both.

## Clustering and secondary indexes

Clustering columns behave like a composite index: equality from the left, then one range. `ALLOW FILTERING` in application code means the table is wrong.

- **Legacy secondary index (2i)**: local to each node, so a query without the partition key contacts the cluster. Acceptable only within one partition.
- **SAI** (Cassandra 5.0, also in DataStax products): a much better local index with numeric ranges and vectors. Still scatter-gather without a partition key.
- **Materialized views**: experimental in Cassandra because base and view can diverge. Maintain a second table instead. ScyllaDB supports them as a main feature.

## Consistency levels

With replication factor N, reads overlap writes when `R + W > N`. For N = 3, `QUORUM`/`QUORUM` is 2 + 2 > 3 and survives one replica down.

| Level | Use |
|---|---|
| `LOCAL_QUORUM` read and write | Default: read-your-writes within a datacenter |
| `ONE` / `LOCAL_ONE` | Telemetry where staleness is fine |
| `EACH_QUORUM` | Rare; any datacenter outage stops writes |
| `ALL` | Avoid: one node down fails the request |

Quorum is not linearizable: a failed write may still surface later, and concurrent writes resolve by timestamp. See sd-consistency-transactions.

## Tombstones

A delete, an expired TTL, or an inserted `null` writes a marker. It must outlive `gc_grace_seconds` (10 days by default) so that every replica learns of it. If a replica misses the delete, repair does not run within that window, and the tombstone is purged elsewhere, the deleted data **comes back**.

Reads must scan tombstones: warning at 1,000 per query, abort at 100,000 (defaults). Queue-like tables, where the head is constantly deleted, reach this quickly.

Avoid them by:
- expiring whole time buckets with TTL and TWCS (but see the retention warning below);
- deleting a partition instead of rows;
- leaving unset values unset in prepared statements rather than binding null;
- not updating collections by overwriting them (each overwrite writes a range tombstone).

**TTL is written into each cell and cannot be changed later** except by writing the data again. Yelp loaded a year of history with a one-year TTL, the requirement became two years, and the whole backfill had to be repeated. Use TTL for caches and for retention that a law or a cost limit fixes. For business data with uncertain retention, partition by time and drop old partitions with a job.

## Lightweight transactions, batches, counters

- **LWT** (`IF NOT EXISTS`, `IF col = x`) runs Paxos: several round trips and contention per partition. Use it for account creation, not for every write, and never mix LWT and plain writes to the same cells.
- **Logged batch**: eventual atomicity across partitions through a batch log. Good for keeping two query tables in step, and it is slower, not faster. Unlogged batches help only within a single partition. Yelp halved a nightly load with batches, but compared with an ORM that sent one blocking insert at a time; the article itself names asynchronous writes as the better answer. Send many single-partition writes concurrently, with a limit on requests in flight.
- **Counters**: increments are not idempotent, so a timeout leaves you unsure. Use for approximate counts, or store events and aggregate.

**Counts at scale: a fast counter that a batch job corrects.** SoundCloud's [play counts](https://developers.soundcloud.com/blog/keeping-counts-in-sync) (undated post) combine both:
- Events arrive through Kafka at least once. The real-time layer applies each as a Cassandra counter update, in hourly, daily and monthly buckets per track.
- Batch jobs recount only the changed buckets and load the results as SSTables. The query layer joins batch and real-time numbers, so errors in today's counters disappear when the batch lands.
- All-time totals are public and read far more often, and would need every bucket. Memcached serves about the top 90% of them. Those cached counters are incremented too and drift, so they expire daily with a *randomised* TTL to avoid all being recomputed together.
- They tested replacing it. Columnar databases needed less storage but answered in seconds rather than milliseconds; Fenwick trees were slower and amounted to writing a database.

Copy this when users see the number and expect totals to match their parts. If a small error is acceptable, plain counters are enough.

## Compaction and repair

Choose by workload: STCS for write-heavy tables (the long-standing default), LCS for read-heavy with updates, TWCS for time-bucketed TTL data, UCS on 5.0+. Mechanics are in [storage-engines.md](storage-engines.md#compaction). With TWCS, aim for 20-30 windows over the retention and do not write old data into closed windows.

**Appending to an old partition counts as updating it.** Yelp wrote one new row per campaign per day and assumed "no updates", so it kept STCS. Each day's row landed in a different SSTable, and reading one campaign touched many of them. LCS fixed the reads at the price of more write I/O. Ask how many SSTables one partition will be spread over, not whether a row ever changes.

Run repair on every range within `gc_grace_seconds`, using a scheduler such as Reaper. Repair compares Merkle trees between replicas and streams differences; incremental repair is dependable from 4.0. Keep nodes to around 1-4 TB of data (more on ScyllaDB or 5.0) so that replacing one takes hours, not days: 2 TB at 200 MB/s is 10,000 s, about 2.8 hours.

## Operating a fleet

**Run maintenance by topology, not host by host.** Spotify had about 3,000 Cassandra nodes in 2017 and open-sourced [cstar](https://labs.spotify.com/2018/09/04/introducing-cstar-the-spotify-cassandra-orchestration-tool-now-open-source/) in 2018, because general SSH tools do not know which nodes share data. It runs a script on as many nodes as possible without touching two replicas of one range in the same datacenter: with N datacenters of M nodes and replication factor X, that is M/X × N at once. For three datacenters of 30 nodes at RF 3, 30 nodes at a time.
- This leaves 2 of 3 replicas per datacenter, enough for `LOCAL_QUORUM`. With RF 2 it is not, so do one node at a time.
- Re-check cluster health before *each* node, not only at the start, and expect SSH sessions to break: the job must be resumable.
- Run on one node, pause, inspect, then continue.

**Version upgrades.** Free disk by clearing old snapshots, take a new one for rollback, pause configuration management, then per node: stop, upgrade, start, and `nodetool upgradesstables` (hours on full nodes). Repair and other background tasks do not work across mixed versions, so do not leave a cluster half upgraded overnight.

**Instagram, 2016** ([slides](https://www.slideshare.net/DataStax/cassandra-at-instagram-2016), terse; versions 2.0-2.2): over 1,000 nodes, hundreds of TB, millions of operations/s.

| Use | Load | Read avg / p99 |
|---|---|---|
| Feed, pushed to each follower's list at post time | 1 M+ writes/s | 20 / 100 ms |
| Metadata blobs, about 50 KB per read | 100 K+ ops/s | 7 / 50 ms |
| Counters | 50 K+ ops/s | 3 / 50 ms |

| Problem | Change | Result on their slides |
|---|---|---|
| Old client not token-aware; hot data nodes also coordinated | Proxy nodes with `join_ring: false` that hold no data and only coordinate | Latency halved |
| Reads crossing regions at peak | `dynamic_snitch_badness_threshold: 50`, so the nearer replica is abandoned only when much worse | p99 10× lower |
| +30% CPU and timeouts while adding nodes | Faster lookup of pending ranges (CASSANDRA-9258) | Resizing without impact |
| GC pauses | 64 GB heap, 16 GB young generation | p99 halved |

Still unsolved then: compaction using over 40% of CPU and falling behind (one table had 966 SSTables in level 0), tombstones, inconsistent gossip views, repair of counters, and 15 days to add 30 nodes. The lesson that lasts is the final one: capacity must be ordered weeks ahead. The heap numbers belong to old JVMs, and token-aware drivers remove the need for the proxy tier.

## Drivers

- One session per application, long-lived. Prepare statements once.
- Token-aware over datacenter-aware balancing removes a hop; confirm the local datacenter is set explicitly.
- Speculative execution reduces tail latency for idempotent reads.
- Mark statements idempotent deliberately; retry only those.
- Page through results; never fetch a partition unbounded.

- Check that an ORM can write asynchronously before adopting it. Yelp chose one that could not and had to work around it.

Glassdoor wrote about [driver configuration](https://medium.com/glassdoor-engineering/cassandra-driver-configuration-for-improved-performance-and-load-balancing-1b0106ce12bb) (not opened).

## Moving to Cassandra

Zomato moved its activity feed [from Redis to Cassandra](https://www.zomato.com/blog/how-we-moved-our-food-feed-from-redis-to-cassandra) (undated post) because a single Redis could not give them high availability, and their own clustering wrapper was not trusted. About 60 million keys went to two datacenters of three nodes, with no downtime:
1. Redesign so a feed is **one read**. In Redis they had read hundreds of keys per feed; they measured 10-15 times more connection latency in Cassandra.
2. Write to both stores, with two app versions: one reading from the old store, one from the new.
3. Roll out by server, watch, and be ready to go back. They did go back within hours: three nodes together stopped at 1,500 writes/s.
4. The cause was network-attached storage sharing bandwidth with other traffic. After moving to local disks the cutover worked, and the final copy took 14 hours.

So benchmark on the exact instance and disk type before the cutover. Current cloud instances reserve separate bandwidth for network disks, but it is still capped per instance.

Budget the write growth as well. One normalized row can become tens of rows across query tables, as Yelp found when its nightly job overran.

> Source correction: the Zomato post says reads do not scale with nodes and that a compacting node is useless. Reads do scale, if keys are spread and each request touches few partitions; a node that compacts without spare I/O was undersized.

## HBase and Bigtable

| | Cassandra | HBase / Bigtable |
|---|---|---|
| Partitioning | Hash | Ordered ranges (regions / tablets), split automatically |
| Row ownership | Replicas are equal | One server at a time: strong per-row consistency |
| Failure | Stays writable | Range is unavailable until reassigned (seconds to a minute) |
| Storage | Local disks | HDFS / Colossus, separate from serving |
| Scans across keys | No | Yes |
| Coordination | Gossip | ZooKeeper / Chubby plus a master |

Structure: a region holds one store per column family, each with a MemStore (flush at 128 MB default) and HFiles. A write goes to the server's log, then the MemStore, and is then acknowledged. A read merges the block cache, MemStore and HFiles, skipping files by Bloom filter and time range. Regions split at around 10 GB by default. The metadata table maps ranges to servers; clients find it through ZooKeeper once, cache it, and look again only after a miss. When a server dies its session expires, the master reassigns its regions, and the log is replayed to rebuild the lost MemStores. That replay is the unavailable time. Keep to one to three column families, because flushes are per region, so a small family flushes along with a big one.

**Row key design is everything**, because it decides both order and load:
- A monotonic prefix (timestamp, sequence) sends all writes to the last region. Put the entity first: `device#reverse_ts`.
- Newest first: `Long.MAX - timestamp`.
- Many writers on one prefix: salt with `hash % N`, and scan N ranges in parallel.
- Reverse domains (`com.example.www`) group a site's pages, as in the [Bigtable paper](https://static.googleusercontent.com/media/research.google.com/en//archive/bigtable-osdi06.pdf).
- Keys repeat in every cell, so keep key, family and qualifier short and use block encoding.
- Pre-split new tables. A new table has one region and therefore one busy server.

> Source correction: [Edureka's guide](https://www.edureka.co/blog/hbase-architecture/) (2022) is a fair introduction to the read and write paths, but gives a default region size of 256 MB and about 1,000 regions per server. The 256 MB default is from early versions (10 GB since 0.94, recalled; check your version), and MemStore memory limits you long before 1,000 active regions: a 30 GB heap with 40% for MemStores is 12 GB, or 96 regions with one family at 128 MB each. More regions means tiny flushes and constant compaction.

### HBase in production

Concerns: GC pauses that expire the ZooKeeper session, major compactions at peak (schedule them), data locality lost after restarts, and HDFS NameNode health.

**One slow region server can stop the whole application.** With a blocking client, every handler thread eventually waits on the stuck server. Xiaomi's [2017 talk](https://www.slideshare.net/HBaseCon/hbase-practice-at-xiaomi) shows three servers with one stuck: 66% of requests could succeed, yet availability falls to 0%. Use the asynchronous client (HBase 2.0+), or at least per-server concurrency limits and short timeouts. The same applies to any partitioned store.

**G1 tuning, from the same slides** (JDK 8, 30 GB heap plus 30 GB off-heap, HDD, 60 clients). Time in GC fell from 4.2-6.7% to 1.6-4.7%:

| Setting | Before → after | Reason |
|---|---|---|
| `InitiatingHeapOccupancyPercent` | 30 → 65 | Must exceed MemStore % + on-heap block cache % + about 10. Below that, live data alone triggers cycles: 70 in 15 minutes, against 6 after the change |
| `G1OldCSetRegionThresholdPercent` | 5 → 2 | Fewer old regions per mixed pause, so fewer pauses beyond the 90 ms target |
| `SurvivorRatio` | 8 → 4 | Survivor space was too small, so young objects were promoted at once |
| `G1NewSizePercent` | 1 → 4 (heavier load only) | Avoids several mixed pauses in a row, which one request would hit repeatedly |

In production they ran one 50 GB heap plus 50 GB off-heap per 128 GB machine where several 12 GB + 12 GB servers ran before: fewer full collections and fewer servers. There they kept the region threshold at 5 and spread the work over 64 mixed collections instead of 32. The values are for that JVM and load. The occupancy rule and the order of tuning transfer; newer collectors change the rest.

Cross-row SQL and secondary indexes come from Phoenix. Many former HBase users have moved to managed or simpler stores; choose it today mainly inside an existing Hadoop estate.

HBase cases: [Salesforce](https://engineering.salesforce.com/investing-in-big-data-apache-hbase-b9d98661a66b), [Facebook Messages](https://www.facebook.com/notes/facebook-engineering/the-underlying-technology-of-messages/454991608919/), [Imgur notifications, from MySQL](https://blog.imgur.com/2015/09/15/tech-tuesday-imgur-notifications-from-mysql-to-hbase/), [backup efficiency at Pinterest](https://medium.com/@Pinterest_Engineering/improving-hbase-backup-efficiency-at-pinterest-86159da4b954). By title only, except Xiaomi above.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Read timeouts on some keys only | Oversized partition or tombstones | `nodetool tablehistograms`, tracing; rebucket |
| Deleted rows reappear | Repair missed the grace window | Regular repair; never return a node absent longer than that |
| One node hot | Skewed partition key or non-token-aware client | Better key, driver policy |
| Pending compactions keep rising | Disk or throughput limit too low | Raise compaction throughput, add nodes |
| Long GC pauses | Large partitions, big batches, heap | Fix the model first |
| Updates vanish | Clock skew | NTP; server timestamps |
| Rows silently missing after a load | Primary key not unique; upserts merged them | Add a unique clustering column; compare counts |
| Whole service stuck when one server is slow | Blocking client threads all waiting on it | Async client, per-node limits, short timeouts |
| Write rate far below benchmarks | Network disk cap, or one blocking insert at a time | Check disk throughput; write concurrently |
| Cluster slow while adding nodes | Streaming plus compaction | Add before 50-60% disk; one at a time or as documented |
| Region server overloaded (HBase) | Sequential keys | Salt or re-key, pre-split |

## Monitoring

Per table: read/write p99, SSTables per read, partition size maximum, tombstones per read, Bloom false-positive ratio. Per node: pending compactions, dropped messages, hints, GC pause, disk usage and latency, thread pool backlog. Cluster: repair age against grace period, schema agreement, clock offset. HBase adds region count per server, MemStore size, block cache hit rate, and locality.

## Cases

Read and used above: Yelp, Zomato, SoundCloud, Spotify, Instagram, Xiaomi. By title only: [Dream11 leaderboards with Spark](https://medium.com/dream11-tech-blog/leaderboard-dream11-4efc6f93c23e), [Netflix benchmark on AWS](https://medium.com/netflix-techblog/benchmarking-cassandra-scalability-on-aws-over-a-million-writes-per-second-39f45f066c9e), [Walmart cluster pitfalls](https://medium.com/walmartlabs/avoid-pitfalls-in-scaling-your-cassandra-cluster-lessons-and-remedies-a71ca01f8c04), [images at Walmart](https://medium.com/walmartlabs/building-object-store-storing-images-in-cassandra-walmart-scale-a6b9c02af593). Storing images means chunking values, since large cells strain the heap; object storage is the usual answer.
