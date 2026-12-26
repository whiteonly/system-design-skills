---
name: sd-messaging-events
description: "Design, size, tune and debug queues, pub/sub, event streams and stream processing: Kafka, RabbitMQ, SQS/SNS, Pulsar, NATS, Celery, Flink, Spark. Use for background jobs, slow requests to move out of band, duplicate, lost or out-of-order messages, consumer lag, rebalances, retries, dead-letter or delay queues, back pressure, schema changes, event-driven design, event sourcing, CQRS, a database table as a queue, windows and watermarks. For sagas and outbox theory use sd-consistency-transactions; for idempotency keys sd-reliability; for data lakes sd-search-geo-bigdata."
---

# Messaging, events and stream processing

## How to work a problem here

Work in this order. Most bad designs come from starting at step 5.

1. **Ask why it is asynchronous.** Hiding latency, absorbing bursts, surviving a consumer outage and fan-out are different goals. If the caller waits for the answer anyway, use a direct call.
2. **Name each message: command or fact?** Commands have one handler and fit a queue. Facts have many readers and fit a topic or log.
3. **Get the numbers.** Peak and average rate, size, processing time per message, number of independent consumers, longest tolerable outage, and acceptable delay. Then compute:
   - concurrency = rate x processing time
   - drain time = backlog / (capacity - arrival rate)
   - storage = rate x size x retention x replicas
4. **Set the guarantees.** What does a duplicate cost? A loss? Which messages must stay in order relative to each other? Expect at-least-once delivery, idempotent handling and order per entity to be the answer unless something argues otherwise.
5. **Choose the broker** from steps 2 to 4 and from who will operate it.
6. **Design the failures before the happy path.** How the event gets published if the process dies after the database commit; retry policy by error class; dead letters with an owner and replay; what happens when the queue is full.
7. **Fix the contract.** Key, envelope, schema format, compatibility mode, owner.
8. **Define the signals.** Age of the oldest message, drain time, dead-letter share, reconciliation between source and sink.

When debugging, first locate the hop: producer, broker, consumer or side effect. Ask for evidence there (error callback, ISR state, committed offset, database row) before proposing settings.

Give a recommendation with the condition that would change it. State assumed numbers.

## Decision guide

**Which model**

| Need | Choose | Flips when |
|---|---|---|
| Background jobs, uneven duration | Queue with per-message ack | History or several consumers are needed: log |
| Several teams react to one fact | Log, or topic with a queue per subscriber | Loss is acceptable: simple pub/sub |
| Replay, new consumers with history | Log (Kafka) | |
| Multi-step process with timeouts | Workflow engine | One step only: queue |
| Enqueue atomically with a database write | Database queue or outbox | The database is the bottleneck |
| Aggregates over time | Stream processor | Hourly is enough: batch |

**Which broker**

| Situation | Default |
|---|---|
| AWS, work queue | SQS; add SNS or EventBridge for fan-out |
| Shared event backbone, CDC, stream processing | Kafka, managed unless you have a platform team |
| Self-hosted, routing and task distribution | RabbitMQ quorum queues |
| Small system on PostgreSQL, under about 1,000 jobs/s | `SKIP LOCKED` table |
| Edge devices, low-latency request-reply | NATS |
| Very many tenants and topics, geo-replication, strong ops team | Pulsar |

**Which guarantee**

| Effect | Approach |
|---|---|
| Overwrites a value | At-least-once with a version check |
| Adds, charges, sends | At-least-once with a dedup record in the same transaction, or an idempotency key |
| Kafka in, Kafka out | Kafka transactions, `read_committed` downstream |
| Metrics, presence | At-most-once is fine |

**Safe Kafka baseline**: RF 3, `min.insync.replicas=2`, `acks=all`, idempotence on, unclean election off, replicas across three zones, commit after processing, compression on, topic auto-creation off.

**Quick numbers**: partitions >= peak rate / rate per consumer, plus about 50%. Queue bound = service rate x acceptable wait. Interactive consumers at 60 to 70% utilisation at peak.

## Reference map

Load only what the question needs.

| File | Read it when |
|---|---|
| `references/messaging-models.md` | Choosing queue, pub/sub or log; push or pull; claim check, async request-reply, priority; in-memory queue types; ESB |
| `references/broker-selection.md` | Comparing or configuring RabbitMQ, SQS/SNS, EventBridge, Pulsar, NATS, Google Pub/Sub, Redis; limits and traps |
| `references/kafka-internals.md` | How Kafka works: storage, ISR, KRaft, consumer groups, share groups, compaction, transactions |
| `references/kafka-operations.md` | Kafka message loss, sizing, partition count, tuning, lag, runbook, upgrades, Kubernetes, multi-region |
| `references/delivery-ordering-dedup.md` | Duplicates, exactly-once claims, ordering, large-scale deduplication |
| `references/failure-handling.md` | Retries, dead letters, delays and scheduling, back pressure, autoscaling consumers |
| `references/schema-evolution.md` | Avro, Protobuf, registry, compatibility, breaking changes, event envelope |
| `references/event-driven-architecture.md` | Event design, choreography, outbox and CDC wiring, eventual consistency, push to clients |
| `references/event-sourcing-cqrs.md` | Event stores, projections, snapshots, read models, adoption, data erasure |
| `references/task-queues-and-db-queues.md` | Celery-style workers, job design, PostgreSQL queue, workflow engines |
| `references/batch-and-stream-processing.md` | MapReduce, Spark, Flink, windows, watermarks, state, checkpoints |
| `references/sources.md` | Links to the original articles and company cases |

## Going deeper

Move one level at a time, and offer the next when the user wants more.

1. **Concept**: this file and the opening of each reference file.
2. **Mechanism**: `kafka-internals.md`, and the "Mechanism" parts of `broker-selection.md` and `event-sourcing-cqrs.md`.
3. **Implementation and configuration**: code and settings in every reference file; sizing in `kafka-operations.md`.
4. **Production and failure**: the symptom tables, plus `failure-handling.md`.
5. **Papers, source, open problems**: the "Level 5" sections of `kafka-internals.md` and `batch-and-stream-processing.md`, then primary sources.

Past what the files hold, open primary sources: Kafka documentation and KIPs, RabbitMQ and AWS docs, Flink docs, or articles in `references/sources.md`. Tell the user which facts you verified there and which you are recalling. Always verify defaults, quotas and prices for their version. These files describe Kafka 4.2 and RabbitMQ 4.3, checked in December 2026. Kafka 4.3 and 4.4 are out, and older clusters differ (for example `linger.ms` was 0 before Kafka 4.0).

## Common mistakes

- **Writing to the database and then publishing**, with nothing covering a crash between the two.
- **Trusting "exactly once"** on a FIFO queue or Kafka for effects outside the broker, such as emails and charges.
- **Deduplicating by broker message ID**, which misses application-level repeats.
- **Dead-lettering during an outage.** If a dependency is down, pause consumption.
- **Requeueing a failed message with no delay**, until retries occupy every consumer; or a retry path with no cut-off, which receives the whole stream when everything fails.
- **Enqueuing before the commit, or reading a lagging replica in the job**, so the worker acts on old data.
- **A dead-letter queue with no owner, alert or replay tool.**
- **Alerting on queue depth** instead of age and drain time.
- **Autoscaling consumers** past what the database can take.
- **RF 3 with `min.insync.replicas=1`**: `acks=all` may then mean one copy.
- **Adding partitions to a keyed topic** and losing per-key order.
- **Handing Kafka records to a thread pool** and committing at once.
- **Unlimited prefetch or unbounded in-memory queues**, which hide overload until memory runs out.
- **Visibility timeout or poll interval shorter than the slowest message**, causing endless redelivery.
- **Kafka for long-running jobs** in plain consumer groups: one slow record blocks the partition.
- **Reaching for Kafka at 50 messages a second** when a table or managed queue would do.
- **Publishing table CDC as a public contract**, so a column rename breaks other teams.
- **Event sourcing everything** instead of the one domain where history matters.
- **Stream state with no expiry, and watermarks stuck on an idle partition.**

**Source corrections.** Notes marked "Source correction" compare an article with general knowledge, not with a second article, unless they carry a link. Check current documentation before relying on a limit, default or version.

## Related skills

- `sd-consistency-transactions`: sagas, outbox theory, consensus, isolation
- `sd-reliability`: idempotency keys, retries, circuit breakers, disaster recovery
- `sd-search-geo-bigdata`: warehouses, lakes, search pipelines
- `sd-architecture-microservices`: service boundaries, domain-driven design
- `sd-databases` and `sd-data-scaling`: the stores behind consumers, partition keys
- `sd-networking`: WebSocket, server-sent events, webhooks
- `sd-observability`: tracing across brokers, alert design
- `sd-payments-fintech`: ledgers and payment flows
- `sd-case-studies`: complete designs such as chat, feeds and notifications
- `system-design`: the router, when the problem spans several areas
