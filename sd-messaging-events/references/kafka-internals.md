# Kafka internals

Version basis: Apache Kafka 4.x (4.0 in March 2025 removed ZooKeeper; 4.2 in February 2026; 4.3 in May 2026; a Confluent page lists 4.4.0 for 29 October 2026, whose changes are not covered here). Defaults are for 4.2 unless noted. Managed services change some of them.

## Kafka in one page

- A **record** has a key, value, headers and timestamp.
- A **topic** is a named set of **partitions**. A partition is an append-only file sequence, and each record gets the next **offset**.
- Each partition has one **leader** broker and several followers. Producers write to the leader.
- The producer picks a partition: a hash of the key (murmur2) modulo the partition count, or a sticky batch-by-batch choice when there is no key.
- A **consumer group** splits partitions among members. Each partition goes to exactly one member, so partitions cap parallelism. Different groups read independently.
- Retention, not consumption, deletes data.

**Common uses**: log and metric transport, activity streams for recommendations and analytics, change data capture, monitoring pipelines, and system migration (feed old and new systems from the same topic, compare, then cut over). Example cases: [Kafka at Yelp](https://engineeringblog.yelp.com/2016/07/billions-of-messages-a-day-yelps-real-time-data-pipeline.html), [Hulu metrics](https://medium.com/hulu-tech-blog/how-hulu-uses-influxdb-and-kafka-to-scale-to-over-1-million-metrics-a-second-1721476aaff5).

## Storage engine and why Kafka is fast

A partition directory holds segments (1 GB each by default). For each segment:

- `.log`: record batches, in the same binary format as on the network
- `.index`: sparse offset to file position, one entry per 4 KB of log by default
- `.timeindex`: timestamp to offset
- `.snapshot`, `.txnindex`: producer state and aborted transactions

To read offset X: binary search the segment names, binary search the memory-mapped index, then scan at most a few KB.

Reasons for the throughput, roughly by importance:

1. **Batching end to end.** The producer builds a compressed batch; the broker stores it and the consumer receives it unopened. This reduces requests, syscalls and bytes together.
2. **Sequential I/O.** Appends and scans avoid seeks. On NVMe the gain is smaller than on disks, but large sequential writes still help.
3. **Page cache.** The broker writes to the OS cache and the kernel flushes later. Consumers near the tail read from memory. Brokers therefore need modest heap (about 6 GB) and lots of free RAM.
4. **Zero copy.** `sendfile` moves data from the page cache to the socket without passing through the JVM.
5. **Little per-message state.** One integer per partition per group.

**Why there is no back pressure from consumers.** This is deliberate: the disk is the buffer, so a slow group harms nobody else until its lag passes retention. [Kleppmann and Kreps](https://martin.kleppmann.com/papers/kafka-debull15.pdf) (2015) compare topics with Unix pipes and point out the difference: a topic can have many readers, and its contents stay after they are read. The paper predates transactions, so its remarks on exactly-once are history.

Limits of the last two points: TLS in the JVM requires copying to user space, so `sendfile` is lost and CPU rises. If the topic's `compression.type` differs from the producer's codec, the broker recompresses every batch. Leave it as `producer`. One lagging consumer reading old data from disk evicts hot pages and slows everyone.

Source correction: a source traces the zero-copy path as if it always applies. It does not with broker-side TLS.

## Replication, ISR and the high watermark

Followers fetch from the leader like consumers do. Three positions matter:

- **Log end offset (LEO)**: next offset to be written on a replica.
- **High watermark (HW)**: the offset up to which every in-sync replica has the data. Consumers cannot read past it.
- **In-sync replicas (ISR)**: replicas that have caught up to the leader's end within `replica.lag.time.max.ms` (30 s).

`acks` is when the producer hears success:

| acks | Success means | Loss case |
|---|---|---|
| 0 | Sent | Any failure |
| 1 | Leader appended | Leader dies before followers fetch |
| all (default) | Every *current* ISR member has it | ISR had shrunk to one, unless `min.insync.replicas` stops it |

`min.insync.replicas` turns "all current members" into a real guarantee: below it, writes with `acks=all` fail with `NotEnoughReplicas`.

With replication factor 3:

| min ISR | Brokers you can lose and still write | Copies of every acked record |
|---|---|---|
| 1 (default) | 2 | At least 1 |
| **2** | **1** | **At least 2** |
| 3 | 0 | 3 |

Use RF 3 with min ISR 2 across three zones. RF 2 with min ISR 2 blocks writes at the first broker restart.

**Leader failure.** The controller picks a new leader from the ISR and raises the **leader epoch**. Returning followers use epochs to find where their log diverged and truncate there. Consumers and producers with an old epoch are fenced.

**Unclean election.** If no ISR member is alive, either wait (unavailable) or elect a lagging replica (loses data). `unclean.leader.election.enable=false` is the default and right for business data.

**Eligible leader replicas (KIP-966).** With min ISR 2, suppose the ISR shrinks from 3 to 1. While ISR is below the minimum the high watermark does not advance, so a replica that dropped out when ISR was at the minimum still has all committed data. ELR records such replicas so the controller can elect one safely. It is available from 4.0 and on by default for new clusters from 4.1. With ELR on, set `min.insync.replicas` at cluster or topic level, since broker-level changes are rejected.

**fsync.** Kafka does not fsync before acknowledging. Safety comes from copies on separate machines. A simultaneous power loss of all replicas can lose acknowledged records, so spread replicas across zones with `broker.rack`. Forcing `flush.messages=1` costs far more than it returns in most designs.

## KRaft: the metadata quorum

Cluster metadata is itself a log, `__cluster_metadata`, replicated by Raft among 3 or 5 controllers. Brokers follow it and apply changes incrementally. Failover is fast because standby controllers already hold the state in memory. Under ZooKeeper, a new controller had to load everything first, which took long with many partitions.

- ZooKeeper mode does not exist in 4.0+. An old cluster must first migrate to KRaft on a 3.x bridge release (3.9 is the last 3.x line), then upgrade.
- Run dedicated controllers in production (`process.roles=controller`). Combined mode is for development.
- Three controllers survive one failure, five survive two.
- Losing the controller quorum does not stop existing leaders from serving, but blocks elections, topic changes and ISR updates, so it soon becomes an outage.
- Consensus runs only here. The active controller picks partition leaders and writes the decision to the metadata log; partitions themselves replicate by ISR. Redpanda instead runs one Raft group per partition ([Kafka overview by a committer](https://newsletter.systemdesign.one/p/how-kafka-works), September 2025). ISR needs only f+1 copies to survive f losses where Raft needs 2f+1, but must wait for its slowest in-sync member; Raft waits for the fastest majority.
- A broker proves it is alive by heartbeats to the active controller. When they stop, it is fenced and its leaderships move. This sets the length of the write pause after a crash.
- Watch `ActiveControllerCount` (sum must be 1), metadata lag on brokers and `LastAppliedRecordLagMs`.

ZooKeeper-era example: [Yelp](https://engineeringblog.yelp.com/2019/01/migrating-kafkas-zookeeper-with-no-downtime.html) (2019) moved Kafka off a shared ZooKeeper without downtime. New nodes joined the old ensemble and copied its data, Kafka was pointed at them, then firewall rules cut the ensemble in two. The mechanics are obsolete, the lessons are not: give the coordination layer its own machines; mark the step that cannot be undone (here, the cut); rehearse on disposable clusters with numbered messages, so that loss shows; and ask whether a short planned stop would do. Their simpler route, copying ahead and then only the changes, had cut downtime from 25 minutes to under 2.

## Consumer groups and rebalancing

A **group coordinator** broker manages membership and stores commits in the compacted topic `__consumer_offsets` (50 partitions by default).

A group's name is hashed to one of those partitions, and the broker leading it is that group's coordinator. So coordination load spreads over the cluster, but a group that commits very often burdens one broker, and losing that broker pauses commits for *its* groups only. The protocol is generic: Kafka Connect workers and Streams instances use it to share out tasks, so rebalance problems appear there too.

| Setting | Default | Controls |
|---|---|---|
| `session.timeout.ms` | 45 s | How long without heartbeats before a member is dead (classic protocol) |
| `heartbeat.interval.ms` | 3 s | Heartbeat frequency (classic) |
| `max.poll.interval.ms` | 5 min | How long processing may take between polls |
| `max.poll.records` | 500 | Records returned per poll |
| `auto.offset.reset` | latest | Where to start with no valid committed offset |

Heartbeats run on a background thread, so a stuck handler is detected only by `max.poll.interval.ms`. The rule: `max.poll.records x worst-case time per record < max.poll.interval.ms`. With 500 records at 1 s worst case that is 500 s, over the 300 s limit: the member is evicted, its records go to another member, which also gets evicted. This **rebalance storm** is the commonest consumer incident.

**Protocols**
- *Eager* (classic): everyone gives up all partitions, then receives new ones. Full pause.
- *Cooperative sticky* (classic): only moved partitions pause.
- *Consumer protocol* (KIP-848, generally available in 4.0): the coordinator computes assignments and each member reconciles independently through heartbeats. No global barrier. Clients opt in with `group.protocol=consumer`; session and heartbeat timing move to the broker.

Reduce churn with static membership (`group.instance.id`), so a restart within the session timeout causes no reassignment.

`auto.offset.reset=latest` silently skips data written before a new group's first commit. It also applies when a group was idle longer than `offsets.retention.minutes` (7 days). Choose `earliest` with idempotent processing, or `none` to fail loudly.

### Share groups

Share groups (KIP-932, production-ready in 4.2) add queue semantics. Several consumers read the same partition; records are locked individually (30 s default) and then acknowledged, released, rejected or renewed. A record is given up after a delivery limit (5 by default). Parallelism can exceed partitions, and ordering is not guaranteed.

Use them for independent, slow or uneven work on data already in Kafka. Keep consumer groups for ordering and exactly-once pipelines. Check your client library's support and what happens to records past the limit: dead-letter support is a separate proposal.

## Log compaction

`cleanup.policy=compact` keeps at least the latest record per key, so a topic becomes a replayable table. Uses: configuration, caches, CDC snapshots, stream state changelogs.

- The active segment is never compacted, so consumers still see several versions of a key.
- A null value is a tombstone. It deletes the key and is itself removed after `delete.retention.ms` (24 h). A consumer rebuilding for longer than that can miss a delete and keep a ghost row.
- Order and offsets are preserved; offsets just have gaps.
- `compact,delete` combines both, for example latest state within 30 days.
- Compaction only helps when keys repeat. With unique keys the topic grows forever.
- If the cleaner thread dies, disk fills slowly. Alert on `max-dirty-percent` and cleaner liveness.

## Idempotent producer and transactions

**Idempotent producer** (on by default). The broker gives each producer an ID and epoch; each batch carries a sequence number per partition. The broker remembers the last five batches per producer and drops repeats. Order also survives retries with `max.in.flight.requests.per.connection` up to 5.

It only covers client retries inside one producer session. An application that calls `send` twice, or restarts and resends, creates duplicates.

**Transactions** make writes to several partitions, plus consumer offsets, atomic:

```java
producer.initTransactions();                   // fences older instances of this transactional.id
while (running) {
  var records = consumer.poll(Duration.ofMillis(200));
  if (records.isEmpty()) continue;
  producer.beginTransaction();
  try {
    for (var r : records) producer.send(transform(r));
    producer.sendOffsetsToTransaction(nextOffsets(records), consumer.groupMetadata());
    producer.commitTransaction();
  } catch (ProducerFencedException e) {
    throw e;                                   // another instance took over: exit
  } catch (KafkaException e) {
    producer.abortTransaction();
    rewindToLastCommitted(consumer);           // otherwise the batch is skipped
  }
}
```

Mechanism: the transaction coordinator logs state in `__transaction_state`, then writes commit or abort markers to every partition involved. Consumers with `isolation.level=read_committed` read only up to the **last stable offset**, before the first open transaction.

Consequences:
- The guarantee covers Kafka to Kafka only. A database write or an HTTP call inside the loop is not covered.
- The default isolation is `read_uncommitted`, so downstream consumers must opt in.
- A hung transaction blocks `read_committed` readers until `transaction.timeout.ms` (60 s). Symptom: lag grows on one partition while the high watermark advances.
- Cost is per transaction, not per record: a marker per partition plus coordinator records. Commit every 100 ms or so instead of per message. [Confluent](https://www.confluent.io/blog/exactly-once-semantics-are-possible-heres-how-apache-kafka-does-it/) (2017) measured, for 1 KB records and 100 ms transactions, 3% less producer throughput than `acks=all` with one request in flight, and 20% less than `acks=1` with five. Kafka Streams committing every 100 ms lost 15% with 1 KB records and 30% with 100-byte ones; at 30 s and 1 KB or more it lost nothing. Longer intervals delay `read_committed` readers by as much.
- If processing is not deterministic (it calls a clock or reads two inputs in varying order), a rerun may produce a different result. Exactly once then means one of the possible results, once.
- Kafka 4.0 strengthened the protocol (KIP-890) by raising the producer epoch on each transaction, which closes a class of hanging transactions.

Source corrections to that post (updated 2025, but the core is from 2017). It says the protocol tolerates n-1 broker failures; with min ISR 2 and RF 3, writes stop after the second failure. In Streams the setting is now `exactly_once_v2`, and idempotence with `acks=all` is the producer default (both recalled).

## Tiered storage

With `remote.storage.enable=true` on a topic, closed segments are copied to object storage and local disk keeps only `local.retention.ms`. Benefits: cheap long retention, and faster rebalancing, since only local data moves. Caveats: old reads are slower, compacted topics are not supported (check your version), and you need a remote storage plugin, as Kafka ships the interface.

**When it pays.** The [2025 overview](https://newsletter.systemdesign.one/p/how-kafka-works) works through 1 GiB/s of writes, 7 days and three copies: 1,772 TiB, or 17.7 TiB on each of 100 brokers, before free space. With 12 hours local, brokers hold 127 TiB in total and about 591 TiB sits once in object storage. It estimates more than a tenfold saving on stored data. The gain in operations is often larger: replacing a broker copies hours of data, not a week.

**What comes after it.** Two directions the overview names as in progress:
- *Diskless topics* write straight to object storage with no partition leader. That removes cross-zone replication traffic, for which it cites savings above 90%, and costs latency, since a write waits for an object store. They fit logs and telemetry, not request paths.
- *Iceberg topics* keep the stream in an open table format, so analytics reads the same files without a copy job.

Several products already offer such designs behind the Kafka protocol (WarpStream, AutoMQ, Aiven Inkless and others). Protocol compatibility does not mean equal latency, transactions or compaction, so test those three.

## Kafka Connect and Streams

**Connect** runs source and sink connectors as distributed tasks with stored offsets. Use it for standard integrations instead of custom consumers. Set `errors.tolerance=all` only together with a dead-letter topic, or bad records vanish.
Its motive is arithmetic: N systems that all exchange data need up to N × (N − 1) one-way pipelines, against 2N connectors through a central log.

**Streams** is a library with RocksDB state backed by changelog topics. Standby replicas shorten recovery. Compare engines in `batch-and-stream-processing.md`.

**Source corrections to the 2025 overview.** Several details are recalled here; check them for your version.
- It gives 6 seconds without heartbeats before a broker is fenced. The KRaft default, `broker.session.timeout.ms`, is 9 seconds.
- It calls replication factor 3 the default. It is the common *choice*; the broker default for new topics is 1, so set it.
- It says reads come from leader and followers. Consumers use the leader unless you set `replica.selector.class` on brokers and `client.rack` on clients.
- It lists queue semantics as work in progress. Share groups have since shipped (above).
- It says a restarted producer gets its ID back with a higher epoch. That needs a configured `transactional.id`; a plain idempotent producer receives a new ID and cannot recognise its earlier sends.

## Level 5: where to go next

- Kafka Improvement Proposals: KIP-98 (transactions), KIP-101 (leader epochs), KIP-500 (KRaft), KIP-848, KIP-890, KIP-932, KIP-966, KIP-1150 (diskless).
- Source: `ReplicaManager`, `UnifiedLog`, `Partition`, `KafkaRaftClient`.
- Kafka's TLA+ specifications, and Jepsen's analyses of Kafka-compatible systems.
- Open questions: cheap cross-region consistency, removing partitions as the unit of both order and scale, and logs on object storage with low latency.
