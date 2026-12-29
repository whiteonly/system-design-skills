# Batch and stream processing

This file covers the computation. Warehouses, lakes, table formats and platform design belong to `sd-search-geo-bigdata`.

## Batch or stream

Ask what decision changes if the answer comes sooner, and how much later data can alter it.

| Freshness needed | Approach |
|---|---|
| Daily or hourly | Batch: simplest, cheapest, easy to rerun |
| 1 to 15 minutes | Micro-batch or incremental batch |
| Seconds or less | Streaming: fraud, alerts, live pricing |

A streaming job is a production service: state, on-call, upgrades. Do not build one for a dashboard that is read each morning.

> Source corrections, to a 2024 [batch and stream comparison](https://blog.algomaster.io/p/batch-processing-vs-stream-processing): it suggests batch when volume is large or the logic complex. Neither decides. Streams carry very large volumes, and complex logic runs in both. What decides is how fresh the answer must be and whether the input ever ends, which it also lists. Its warning that a failed batch may have to run again in full applies to jobs written as one unit. Write each date or key range as its own partition, replace it atomically, and only the failed part runs again.

**Lambda architecture** runs a batch and a speed layer and merges them; two code bases drift apart. **Kappa** keeps one streaming code path and replays the log to recompute. A common modern compromise: a stream writes to a lakehouse table, and incremental batch jobs correct and enrich it.

## MapReduce and its successors

[MapReduce](https://static.googleusercontent.com/media/research.google.com/en//archive/mapreduce-osdi04.pdf) has three phases:

1. **Map**: each task reads one input split near its data and emits key-value pairs, partitioned by `hash(key) % R` and sorted locally. A combiner may pre-aggregate if the operation is associative and commutative.
2. **Shuffle**: every reducer fetches its partition from every mapper. M x R transfers: the expensive part.
3. **Reduce**: merge sorted inputs and process one key at a time.

Fault tolerance is re-execution: tasks are deterministic, and output is renamed atomically. Backup copies of slow tasks handle stragglers.

Scale example: 10 TB in 128 MB splits is 78,125 map tasks. With 1,000 slots and 20 s per task, that is 79 waves, about 26 minutes before the shuffle.

**Spark** keeps the model but runs a DAG of stages, holds intermediate data in memory where possible, and recomputes lost partitions from lineage. Stages split at shuffles, so optimisation means removing or shrinking them.

| Problem | Symptom | Fix |
|---|---|---|
| Skewed key | 199 of 200 tasks done, one runs for an hour | Adaptive skew join; salt the key; treat the largest keys separately; filter nulls |
| Too many or few shuffle partitions | Tiny tasks, or spill to disk | Aim for 100 to 200 MB each; adaptive coalescing. The default is 200 |
| Large join | Heavy shuffle | Broadcast the small side; bucket both sides |
| Small files | Slow listing, driver memory | Compact to 128 MB to 1 GB |
| `collect()` | Driver runs out of memory | Write out instead |

**Batch jobs must be idempotent**: write to a partition for the *logical* date and overwrite it, never append and never use the current time. Then a rerun or backfill is safe. Late data needs either a rolling re-computation of the last N days or incremental tracking of changed partitions; Netflix's [Psyberg](https://netflixtechblog.com/1-streamlining-membership-data-engineering-at-netflix-with-psyberg-f68830617dd1) series deals with this area.

## Time and watermarks

- **Event time**: when it happened. Correct for business questions.
- **Processing time**: when the operator sees it. Simple, but replay gives other results.
- **Ingestion time**: when the broker received it. A compromise if producers' clocks are bad.

A **watermark** with value T asserts that no more events with time up to T are expected. It lets an operator close a window. It is a heuristic: too tight drops data, too loose delays results.

Bounded out-of-orderness: `watermark = max event time seen - allowed delay`. Choose the delay from the measured distribution of (arrival time - event time). If p99 is 8 s and p99.9 is 40 s, 10 s gives timely results with under 1% late, and allowed lateness can correct the rest.

An operator's watermark is the **minimum** over its inputs. Therefore:

- An idle partition holds back the whole job. Symptom: records flow in, and no windows ever fire. Set an idleness timeout.
- One partition far behind makes fast ones buffer. Use watermark alignment.
- One record with a timestamp in the future advances the watermark and makes everything after it late. Reject implausible timestamps on input.
- Assign watermarks in the source, per partition, not after a repartition.

## Windows

| Window | Definition | Example | State |
|---|---|---|---|
| Tumbling | Fixed, no overlap | Orders per minute | 1 aggregate per key |
| Hopping (sliding) | Fixed size, smaller step | Last 10 min, every minute | Each event in size/step windows: 10 |
| Session | Closes after a gap | User visits | Merges when sessions meet |
| Global with trigger | Custom | Every 100 events | You must clear it |

A true sliding window evaluates on each event, for example "5 failures in 10 minutes".

**Late events**: drop (count them), update the result within an allowed lateness, or send to a side output. Updating means downstream receives corrections, so the sink must upsert by `(key, window)`.

**Early results**: triggers may emit every few seconds before the window closes. State whether each output replaces the previous one or adds to it. Confusing the two doubles totals.

Epoch-aligned daily windows are UTC days. For local days set the offset or time zone, and mind daylight saving time.

```java
events
  .assignTimestampsAndWatermarks(WatermarkStrategy
      .<Event>forBoundedOutOfOrderness(Duration.ofSeconds(10))
      .withTimestampAssigner((e, ts) -> e.occurredAtMillis())
      .withIdleness(Duration.ofSeconds(30)))
  .keyBy(Event::merchantId)
  .window(TumblingEventTimeWindows.of(Duration.ofMinutes(1)))
  .allowedLateness(Duration.ofMinutes(5))
  .sideOutputLateData(LATE)
  .aggregate(new SumAmount(), new AttachWindow());
```

## State and joins

State is what makes streaming hard. Estimate it first.

Example: joining clicks to impressions within 10 minutes, 50,000 impressions/s of 200 bytes: 50,000 x 600 x 200 B = 6 GB, before overhead.

| Join | Behaviour | Care |
|---|---|---|
| Stream-stream, windowed | Buffers both sides | Bound the time, or state grows for ever |
| Stream-table | Looks up the latest value per key | Replays see today's value, not the one valid then |
| Temporal | Uses the version valid at event time | Needs versioned history |
| Lookup to an external store | Async request | Rate, cache staleness, non-repeatable results |

**Joining a stream with a table.** Looking up a remote database for each event is slow and can overload it. Instead, publish the table's changes to a compacted topic and let each task keep its share locally (RocksDB with a changelog for recovery). This needs *co-partitioning*: both inputs must have the same key, partition count and partitioner, or matching records land on different tasks and the join silently finds nothing.

**Why write intermediate results to topics?** [Kleppmann and Kreps](https://martin.kleppmann.com/papers/kafka-debull15.pdf) (2015) list the gains: other teams can read them, you can inspect each step, and a failed stage resumes without rerunning those before it. The price is extra replication traffic and latency per hop, so keep steps owned by one team inside one job.

**Example: latency of a one-way flow.** Request metrics show an asynchronous flow as fast, because the first call returns at once. LinkedIn's [Samza Aeon](https://engineering.linkedin.com/blog/2018/04/samza-aeon--latency-insights-for-asynchronous-one-way-flows) (2018) measures it with a join: emit a start and an end event with a shared ID (such as `pushId`), repartition by that ID, keep unmatched events in memory, and emit the time difference on a match. Applied to each stage of push delivery, it showed which one was slow. Entries expire after a few minutes, and that hides the worst cases: a flow that never ends produces no number. Emit an "unfinished" count on expiry and alert on it, and remember that start and end times come from different clocks.

Every keyed state needs an expiry (TTL). "Unbounded state on a high-cardinality key" is the commonest reason a job dies after three weeks.

State lives in the heap (fast, limited by memory) or in RocksDB (larger than memory, with serialisation cost). Flink 2.0 added disaggregated state (the ForSt backend), which keeps state in object storage so that rescaling does not move it. Check its maturity in your release.

## Exactly-once in stream engines

**Flink checkpoints.** Barriers flow through the graph with the data. When an operator has received a barrier from all inputs, it snapshots its state. A completed checkpoint is a consistent cut: source offsets plus all state. On failure, everything rewinds to it. Records are processed again, but state reflects each one once.

**Output** is exactly-once only if the sink cooperates:
- *Idempotent sink*: upsert by a deterministic key. Preferred: no additional latency.
- *Transactional sink*: writes in a transaction that commits when the checkpoint completes. Consumers see results only after the checkpoint, so a 60 s interval means up to about 60 s of delay. For Kafka, the transaction timeout must exceed the checkpoint interval plus the longest expected recovery, or data is lost after a long outage. Keep it below the broker's `transaction.max.timeout.ms` (15 min by default).

**Spark Structured Streaming** logs each micro-batch's offsets before running and records the commit after. Combine it with an idempotent or transactional table sink, using the batch ID to skip repeats.

**Kafka Streams** uses Kafka transactions across input offsets, state changelogs and output (`processing.guarantee=exactly_once_v2`).

Tuning checkpoints: interval of 1 to 5 minutes for large state; incremental for RocksDB; unaligned checkpoints when back pressure slows barriers. If duration approaches the interval, the job spends its time checkpointing. Take a **savepoint** before upgrades and give every stateful operator a stable `uid`, or its state cannot be restored.

## Choosing an engine

| Engine | Shape | Choose when | Avoid when |
|---|---|---|---|
| Flink | Cluster, true streaming | Large state, event time, low latency, many sources | Nobody can operate it, and no managed offer |
| Kafka Streams | Library in your service | Kafka in and out, JVM, one team | Non-Kafka sources |
| ksqlDB | SQL over Kafka Streams | Simple filters and aggregates; teams off the JVM (REST) | State machines, custom joins, ad hoc or BI queries; check vendor direction and licence |
| Spark Structured Streaming | Micro-batch | Already on Spark, seconds are acceptable | Sub-second needs (check the newer real-time mode) |
| Beam / Dataflow | Portable model | On Google Cloud | You need the newest engine features |
| Streaming databases (Materialize, RisingWave) | SQL views kept up to date | Serving incremental joins | Custom code |
| Plain consumer | Your code | Stateless transform or simple upsert | Windows or joins: you will rebuild an engine badly |

**How ksqlDB runs a query** ([docs](https://docs.ksqldb.io/en/latest/operate-and-deploy/how-it-works/), 2024): a statement is parsed, planned, and compiled into a Kafka Streams application that writes to a topic until it is terminated. In *interactive* mode every statement is stored in a command topic that all servers read, so anyone with REST access can change production. In *headless* mode the servers run a fixed SQL file and have no REST interface: use it when queries should pass code review. A `GROUP BY` on something other than the key repartitions the data through another topic. Source correction: the page says ksqlDB has no queryable state. As recalled, pull queries on materialised tables have existed for years; check your version.

**Event dispatch is not stream processing.** If each event just triggers a function, a dispatcher is enough. [Cape at Dropbox](https://dropbox.tech/infrastructure/introducing-cape) (2017) runs user-written handlers for several billion events a day at sub-second latency: Kafka holds the events, a dispatcher keeps order per subject and dependencies between handlers, and handlers get their work through Redis. Handler run times range from milliseconds to minutes and are isolated by owner.

Other cases: [Netflix Keystone](https://netflixtechblog.com/keystone-real-time-stream-processing-platform-a3ee651812a), [Bullet at Yahoo](https://yahooeng.tumblr.com/post/161855616651/open-sourcing-bullet-yahoos-forward-looking), and a historical [Yahoo benchmark](https://yahooeng.tumblr.com/post/135321837876/benchmarking-streaming-computation-engines-at), whose versions are long outdated.

## Running streaming jobs

**Sizing.** Provision for peak plus catch-up, not the average. A job at 80% capacity in normal running has a surplus of 20 points: one hour of downtime takes 0.8 / 0.2 = 4 hours to recover.

**Skew.** One hot key overloads one subtask. Aggregate in two steps: by `(key, random 0..15)`, then by key. This works for sums and counts, not for exact distinct counts or ordered logic.

**Reprocessing.** Start a second job version with a new group ID and output table, from the old offset. Compare results, switch readers, stop the old one. Event time makes the replay correct; processing time or live lookups make it differ.

**Failure modes**

| Symptom | Cause | Fix |
|---|---|---|
| No output, input healthy | Watermark stuck on an idle partition | Idleness timeout; graph the watermark per source |
| Checkpoints time out | Back pressure, skew or a slow sink | Find the first busy operator downstream of the back-pressured ones; unaligned checkpoints |
| State grows steadily | No TTL, or a join without bounds | Add expiry |
| Restart loop | Poison record | Side output for parse errors |
| Totals wrong after a replay | Non-idempotent sink or processing time | Upserts and event time |
| Throughput drops when state exceeds memory | RocksDB reads from disk | More managed memory, local NVMe, smaller state |

**Monitor**: event-time lag (now - watermark), consumer lag in seconds, checkpoint duration, size and failures, busy and back-pressured time per operator, late records dropped, state size, restarts, and reconciliation of totals against a batch count.

## Level 5: papers

MapReduce (Dean and Ghemawat, 2004), Resilient Distributed Datasets (Zaharia, 2012), MillWheel (Akidau, 2013), The Dataflow Model (Akidau, 2015), Lightweight Asynchronous Snapshots (Carbone, 2015), Naiad and differential dataflow (Murray and McSherry, 2013), and Disaggregated State Management in Flink 2.0 (VLDB 2025). Open problems: elastic rescaling with very large state, consistent output across several sinks, and general incremental view maintenance.
