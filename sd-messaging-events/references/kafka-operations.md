# Kafka: durability, sizing, tuning and operations

Defaults are Kafka 4.2. Read `kafka-internals.md` first if ISR, high watermark or epochs are unfamiliar.

## Can Kafka lose messages

Yes, at each stage, and usually through client code.

| Stage | How a record is lost | Prevention |
|---|---|---|
| Before send | `send()` only puts the record in an in-memory accumulator; the process exits | `flush()` and `close()` on shutdown; persist first (outbox) if it must survive a crash |
| Send fails | Error future ignored after `delivery.timeout.ms` (2 min) | Callback that alerts and stores or fails the request |
| Buffer full | `send()` blocks up to `max.block.ms` (60 s), then throws | Handle it; size `buffer.memory`; shed load upstream |
| Leader crash | `acks=1`, or `acks=all` with min ISR 1 | `acks=all`, RF 3, min ISR 2 |
| Bad election | Unclean election enabled | Keep it false |
| Correlated crash | All replicas lose unflushed page cache together | Replicas in separate zones and power domains |
| Consumer | Offset committed before processing | Commit after the side effect is durable |
| Consumer, async work | Records handed to a thread pool, then committed | Commit only the highest contiguous completed offset |
| Retention | Lag exceeds retention; records are deleted unread | Alert on lag as a share of retention |
| New group | `auto.offset.reset=latest` skips the backlog | `earliest` or `none` |
| Size | Record over the limit is rejected | Align `max.request.size`, `max.message.bytes`; claim check |

On offset commits: auto-commit runs inside `poll()` and commits what earlier polls returned. That is safe only if every returned record is fully processed before the next `poll()`. For manual control, use `commitAsync` in the loop and `commitSync` on shutdown and when partitions are revoked.

```java
try {
  while (running) {
    var recs = consumer.poll(Duration.ofMillis(500));
    for (var r : recs) handle(r);        // idempotent, durable before returning
    consumer.commitAsync();
  }
} catch (WakeupException shutdown) {   // thrown by poll(), so every earlier batch is finished
  consumer.commitSync();
} finally {
  consumer.close();
}
```
This needs `enable.auto.commit=false`. Do not move `commitSync()` into `finally`: if `handle` throws, the position is already past the failed record, and the commit would skip it. To save partial progress, commit explicit offsets.

Source correction: a source implies that a broker crash before flush loses the message. With RF 3, `acks=all` and min ISR 2, one crash loses nothing acknowledged. Loss needs every in-sync copy to fail together. It also suggests a sync commit in exception handling. Do that only for offsets you completed.

**Proving it.** Count at both ends per time window and compare. Uber's [Chaperone](https://eng.uber.com/chaperone/) is an audit system of this kind. Add a unique ID and origin timestamp to every record so audits can detect loss, duplication and delay. [LinkedIn's Kafka Audit](https://engineering.linkedin.com/kafka/running-kafka-scale) (2015) has the producer library, an auditor per cluster and some critical consumers each publish counts per topic and time interval to an audit topic, then compares the tiers. Building it into the shared client library gave coverage without work by each team. Counts alone miss one loss that is balanced by one duplicate; IDs catch that.

## Sizing a cluster

Collect: peak records per second, average size, compression ratio, retention, replication factor, consumer groups, growth, and recovery time target.

**Worked example.** 200,000 records/s at 1 KB, 4:1 compression, RF 3, 7 days, 4 consumer groups.

| Quantity | Calculation | Result |
|---|---|---|
| Raw ingress | 200,000 x 1 KB | 200 MB/s |
| Compressed ingress | 200 / 4 | 50 MB/s |
| Replication traffic | 50 x (3 - 1) | 100 MB/s |
| Cluster network in and disk writes | 50 + 100 | 150 MB/s |
| Cluster network out | 50 x 4 groups + 100 | 300 MB/s |
| Stored, one copy | 50 MB/s x 604,800 s | 30.24 TB |
| Stored, RF 3 | x 3 | 90.72 TB |
| Provisioned at 70% full | / 0.7 | 129.6 TB |

With 12 TB per broker, that is 10.8, so 11 brokers, or 12 for even zones. Network per broker is only 25 MB/s out: the cluster is **storage-bound**.

With tiered storage and 12 hours local: 50 MB/s x 43,200 s x 3 = 6.48 TB, or 9.26 TB at 70% full, plus 30.24 TB in object storage. Six brokers then carry (300 + 50 upload) / 6 = 58 MB/s out each, and 70 MB/s with one down. Decide by whichever of storage, network or partition count binds.

Always check the degraded case: one broker lost *plus* its re-replication *plus* a consumer catching up from disk.

**Hidden cost: cross-zone traffic.** For 50 MB/s in three zones, producers cross zones 2/3 of the time (33.3 MB/s) and replication always does (100 MB/s). That is 133.3 MB/s, or about 345.6 TB in 30 days. At an illustrative $0.02 per GB both ways, it is about $6,900 a month, often more than the disks. Consumers can avoid it with `replica.selector.class` rack-aware fetching and `client.rack`. Avoiding the replication part is the motive for logs on object storage.

**Reference points** (their hardware and traffic, not targets)
- [LinkedIn](https://engineering.linkedin.com/kafka/running-kafka-scale), 2015: over 1,100 brokers in more than 60 clusters, 800 billion messages a day, 175 TB in and 650 TB out. That is about 220 bytes a message and 3.7 reads per write, and shows that fan-out, not ingress, can size the network. Peak was 13 million messages/s. Clusters are split by class of data (queuing, metrics, logs, tracking), so one class cannot disturb another.
- [Dropbox](https://dropbox.tech/infrastructure/finding-kafkas-throughput-limit-in-dropbox-infrastructure), 2019: a safe limit of 60 MB/s of produce traffic per broker, with incompressible data and up to five consumer groups. More groups made the network the limit.

**Finding your own limit**, after Dropbox: define overload first, then search for it. They called a broker overloaded when its I/O threads were idle under 20% of the time, or in-sync replica sets kept changing for more than half of the test. Then they adjusted the number of producers by binary search until just below that point. Message rate and message size mattered most. Plan with the result *after* losing brokers: with 20% of them down, 60 MB/s leaves 60 x 0.8 = 48 MB/s (source correction: the post rounds this up to 50).

## How many partitions

`partitions >= max(target / producer rate per partition, target / consumer rate per member)`

The consumer side usually decides. At 0.5 ms per record, one consumer handles 2,000/s, so 200,000/s needs 100 partitions. Add about 50% for growth and catch-up, and choose a number divisible by broker count: 144 suits 6 or 12 brokers.

Too few caps parallelism. Too many costs file handles, memory, metadata, smaller batches (worse compression) and longer failovers. Reasonable planning figures are up to about 4,000 replicas per broker; KRaft raised cluster limits but not the per-broker cost.

Partitions can be added but not removed, and adding changes the key-to-partition mapping, which breaks per-key ordering across the change. For keyed topics, over-provision at the start or migrate to a new topic: create v2, write to it, drain v1, switch consumers.

**Hot partitions.** One large key overloads one partition. Options: a composite key (`tenant:order`) if order is needed only per order, salting (`tenant#0..7`) with a merge downstream, or a dedicated topic for the largest tenants. More partitions do not help a single hot key.

## Tuning

Decide the goal first. Settings trade against each other.

| Goal | Producer | Consumer |
|---|---|---|
| Throughput | `linger.ms=20-100`, `batch.size=131072+`, `compression.type=zstd` or `lz4` | `fetch.min.bytes=100000+`, larger `max.partition.fetch.bytes` |
| Latency | `linger.ms=0-5`, `lz4` or none | `fetch.min.bytes=1` |
| Durability | `acks=all`, idempotence on | Commit after processing |

`linger.ms` defaults to 5 since 4.0 (it was 0). `compression.type` defaults to none: turning it on is the cheapest improvement available. Larger batches compress better.

A sound baseline:

```properties
# producer
acks=all
enable.idempotence=true
compression.type=zstd
linger.ms=20
batch.size=131072
delivery.timeout.ms=120000
# topic
min.insync.replicas=2
replication.factor=3
# broker
unclean.leader.election.enable=false
auto.create.topics.enable=false
default.replication.factor=3
broker.rack=az-1
replica.selector.class=org.apache.kafka.common.replica.RackAwareReplicaSelector
```

Replication factor is chosen at topic creation. Auto-created topics inherit weak defaults, which is why auto-creation should be off.

Broker: heap about 6 GB, the rest to page cache; XFS on separate data volumes; high file descriptor and `vm.max_map_count` limits; `vm.swappiness=1`. Raise `num.replica.fetchers` if followers lag with idle network. Load test on your own hardware with `kafka-producer-perf-test.sh`, running long enough to exhaust the page cache and any cloud burst credits.

## Consumer lag and catch-up

Lag in records says little. Convert it to time: how old is the record now being processed? Alert on time lag against the SLO, and on lag age against retention.

`drain time = backlog / (consume capacity - arrival rate)`

A one-hour outage at 200,000/s leaves 720 million records. With 300,000/s capacity, draining takes 720M / 100,000 = 7,200 s, or 2 hours. With 220,000/s it takes 10 hours. This is why catch-up headroom is a design input.

To speed up a lagging group, in order: find the slow call, batch downstream writes, add members up to the partition count, process in parallel within a member by key, move to share groups if order is not needed, then add partitions.

## Monitoring

| Signal | Meaning |
|---|---|
| `OfflinePartitionsCount` > 0 | Page: data unavailable |
| `UnderMinIsrPartitionCount` > 0 | Page: `acks=all` writes failing |
| `ActiveControllerCount` sum not 1 | Page |
| `UnderReplicatedPartitions` sustained | A broker is slow, down or saturated |
| ISR shrink rate | Flapping: GC, disk or network trouble |
| Request handler idle below about 30% | Broker saturated |
| Produce and fetch p99, split into queue, local, remote, response time | Local high: disk. Remote high on produce: slow followers |
| Disk used, and days until full | A full log directory takes the broker down |
| Lag in seconds, rebalance rate | Consumer health |
| Producer `record-error-rate`, `buffer-available-bytes` | Client-side loss risk |

## Failure runbook

| Symptom | Likely cause | Action |
|---|---|---|
| `NotEnoughReplicasException` | ISR below minimum | Restore brokers. Lowering min ISR trades safety for availability: a deliberate, recorded decision |
| Group rebalances constantly | Processing exceeds `max.poll.interval.ms`, or pods restart | Smaller `max.poll.records`, static membership, new consumer protocol |
| One partition's lag grows | Hot key, poison record, or open transaction | Inspect the record at the committed offset; compare high watermark with last stable offset |
| Lag grows everywhere at once | Slow downstream or a consumer release | Check dependency latency; roll back |
| Disk filling | Retention, a reassignment, or a stuck cleaner | Lower `retention.ms` on the largest topic. Never delete segment files by hand |
| Everything slow during recovery | Unthrottled reassignment | Set replication throttles, and remove them afterwards |
| Latency spike when a job backfills | Cold reads evict page cache | Quotas on that client; tiered storage; read from followers |

## Upgrades, reassignment and Kubernetes

- Rolling restart: one broker at a time, controlled shutdown, and wait for under-replicated partitions to reach zero before the next.
- Finalise the feature level (`kafka-features.sh`) days after the binary upgrade, because it limits downgrades. Moving to 4.x needs KRaft first and clients at 2.1 or newer.
- New brokers get no existing partitions. Reassign with throttles, or use Cruise Control for continuous balancing.
- On Kubernetes use an operator such as Strimzi, with persistent volumes, anti-affinity across zones, a disruption budget of one, and per-broker external addresses, since clients must reach each leader directly. Make the readiness probe pass only when the broker is back in sync, so that it paces the rollout.
- Other cases: [Criteo's upgrades](https://medium.com/criteo-labs/upgrading-kafka-on-a-large-infra-3ee99f56e970), [Pinterest at scale](https://medium.com/pinterest-engineering/how-pinterest-runs-kafka-at-scale-ff9c6f735be), [PayPal's growth](https://medium.com/paypal-tech/scaling-kafka-to-support-paypals-data-growth-a0b4da420fab).

**Moving a live cluster to new machines: two ways**

| | Grow, then shrink one cluster | New clusters beside the old |
|---|---|---|
| Example | [Yelp](https://engineeringblog.yelp.com/2022/03/kafka-on-paasta-part-two.html), EC2 to Kubernetes, 2022 | [Shopify](https://shopifyengineering.myshopify.com/blogs/engineering/running-apache-kafka-on-kubernetes-at-shopify), data centre to cloud, 2018 |
| Steps | Put a stable entry point in front; add N new brokers; let Cruise Control empty the old ones one at a time; retire them | Build cloud clusters; mirror every regional cluster to both old and new aggregate clusters; move clients; switch off the old |
| Offsets | Unchanged | Differ, so consumers must cope with a new start point |
| Cost | Broker count doubles for a while | Two full systems plus mirroring |
| Way back | The same steps reversed | Point clients at the old side, while it is still fed |
| Fits | Same network, same version | Another region or provider |

The "way back" and "fits" rows are engineering judgement, not from the articles.

Lessons from Yelp: run only one balancer, so switch off the old rebalancing tool and automatic self-healing during the move. Cruise Control reads its metrics from Kafka topics, so offline partitions can disable the tool you need to repair them: check its health first and over-provision. They rehearsed on a clone fed by mirrored traffic, then on development and staging.

Source correction: the Shopify post says that restarting a broker can move terabytes. That holds when its disk is lost. With a persistent volume, a restarted broker fetches only what it missed.

## Multi-tenancy and security

- Quotas per principal: produce bytes, fetch bytes and request time percentage. Without them one backfill is an outage for all.
- TLS for transport, SASL (SCRAM or OAuth) or mTLS for identity, ACLs per topic prefix and group. Deny by default.
- Kafka does not encrypt at rest. Use volume encryption, and field-level encryption for personal data.
- Naming convention with owner, for example `<domain>.<entity>.<version>`, created through code review rather than by hand.

## Multiple data centres

| Design | RPO | RTO | Notes |
|---|---|---|---|
| Stretched cluster over 3 nearby zones or sites | 0 | Seconds | Needs low latency between sites (tens of ms at most) and three locations |
| Active-passive, MirrorMaker 2 or vendor linking | Seconds: replication lag | Minutes | Offsets differ between clusters; MM2 translates them approximately, so expect duplicates |
| Active-active, topics prefixed by origin | Seconds | Near zero for local data | Consumers read local and mirrored topics; conflicts belong to the application |
| Aggregate cluster | Seconds | n/a | Regional clusters feed one for analytics |

**Running many mirrors.** MirrorMaker 1 needed one cluster per source and destination pair. LinkedIn replaced hundreds of them with about a dozen [Brooklin](https://engineering.linkedin.com/blog/2019/brooklin-open-source) clusters (2019). Three of its ideas apply to any mirroring tool:
- *Isolate failures by partition.* Pause the failing partition and resume it automatically after a delay, instead of stopping the pipeline.
- *Checkpoint per partition*, not per pipeline. Producer flush calls block, and could stall their whole pipeline for minutes.
- *Offer an API* to pause one topic or partition and to read lag per partition.

A two-site stretched cluster cannot survive the loss of either side automatically, because a majority needs a third location. Rehearse the failover *and* the failback. Failback is where data is usually lost.
