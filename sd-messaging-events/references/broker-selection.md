# Choosing and configuring a broker

Limits and versions here were checked against vendor docs in December 2026 where marked "(checked)". Treat the rest as recalled, and re-check any limit a design depends on.

## Selection criteria

Rank these for the problem before looking at products:

1. **Replay.** Will a new consumer need history, or a bug require reprocessing? If yes, use a log.
2. **Work shape.** Long, uneven or individually retried tasks favour per-message acknowledgement.
3. **Ordering scope.** None, per entity, or global.
4. **Throughput and fan-out.** Bytes per second in, times the number of independent readers.
5. **Delay, priority, routing.** Native in queue brokers, home-made on Kafka.
6. **Who operates it.** A team with no on-call capacity for stateful systems should buy a managed service.
7. **Ecosystem.** Connectors, stream processors, client quality in your languages.

Speed is rarely decisive: every mainstream option delivers in single to low tens of milliseconds at moderate load. Judge published benchmarks by their durability settings first.

A short way to remember the main split, from a 2026 [broker lesson](https://algomaster.io/learn/system-design/message-brokers): RabbitMQ is a smart broker with simple consumers, Kafka a simple broker with smarter consumers. The practical meaning is who holds the state. In the first, the broker knows the fate of each message, so retry, priority and routing come built in. In the second, the consumer owns its position, so replay is easy, and skipping or retrying one message is your code. The lesson lists replay as absent from RabbitMQ; that is true of its queues, not of its streams (see the table below).

Example of why: a [2017 student survey](https://arxiv.org/pdf/1704.00411.pdf) measured Kafka ahead on throughput and RabbitMQ ahead on latency, on five nodes with hard disks, 1 Gbps links and a million 50-byte messages. RabbitMQ ran without writing messages to disk while Kafka wrote its log, as the authors note, so the latency result compares two durability levels. One finding does transfer: both slowed sharply as clients were added, with Kafka's latency up about a hundredfold for five times the clients. Test at your client count, and keep queues near empty if latency matters.

Source correction: the survey concludes that Kafka suits only data you can afford to lose, says producers get no acknowledgement, and says there is no leader. With `acks=all` and replication Kafka is used for payments, and each partition does have a leader.

**Counting state per subscriber** is a quick test between a queue broker and a log. [Salesforce](https://engineering.salesforce.com/how-apache-kafka-inspired-our-platform-events-architecture-2f351fe4cf63) (page undated by year) designed Platform Events for hundreds of thousands of tenants. In AMQP and JMS a durable subscription is in effect a private queue, so the broker stores delivery state for each subscriber and message. In a log the event is stored once and each subscriber only remembers a position. A log topic with one reader can act as a queue; a queue cannot act as a log. The price: a subscriber offline for longer than the retention misses events, so it needs a way to resync in full.

## Comparison

| | Kafka | RabbitMQ | SQS / SNS | Pulsar | NATS + JetStream | Google Pub/Sub |
|---|---|---|---|---|---|---|
| Model | Log; share groups for queues (4.2+) | Queues with exchanges; also streams | Queue / pub-sub | Log with several subscription types | Subjects; persistent streams | Pub/sub with per-message ack |
| Order | Partition | Queue with one active consumer | FIFO queue per group | Partition or key (`Key_Shared`) | Stream | Per ordering key, opt in |
| Replay | Yes | Streams only | No | Yes | Yes | Seek, within retention |
| Native delay | No | TTL plus dead-letter; retry delay (4.3+) | Up to 15 min | Yes, on shared subscriptions | Redelivery delay; check version for scheduling | No; use Cloud Tasks |
| Scaling unit | Partition | Queue | Automatic | Partition, bookies | Stream | Automatic |
| Operating burden | Medium to high | Medium | None | High (brokers, bookies, metadata store) | Low | None |
| Best at | Event backbone, CDC, stream processing | Task routing, moderate rates | AWS work queues | Many tenants and topics, geo-replication | Edge, low-latency control traffic | GCP event ingestion |

**Default recommendations**
- On AWS with background jobs: SQS, with SNS or EventBridge in front for fan-out.
- Several teams consuming the same business events, or CDC: Kafka, managed unless you have a platform team.
- Self-hosted task distribution with rich routing: RabbitMQ quorum queues.
- Small system already on PostgreSQL with under about a thousand jobs per second: a database queue. See `task-queues-and-db-queues.md`.
- Request-reply and telemetry across many small nodes: NATS.

**What flips it**
- From SQS to Kafka: a second team needs the same data with history.
- From Kafka to a queue: jobs that take minutes, or one tenant's slow messages blocking others.
- From Kafka to Pulsar: hundreds of thousands of topics, or strict multi-tenancy, with the staff to run it.
- Running two brokers is normal: a log for facts and a queue for work.

## RabbitMQ

**Mechanism.** Producers publish to an exchange. Bindings route to queues. Consumers read queues.

| Exchange | Routes by | Example |
|---|---|---|
| direct | Exact routing key | `invoice.created` to the billing queue |
| topic | Pattern: `*` is one word, `#` is zero or more | `orders.eu.#` |
| fanout | Everything bound | Cache invalidation |
| headers | Header matching | Rarely needed |

An unroutable message is silently dropped unless you publish with `mandatory` or set an alternate exchange.

**Durability needs all of these:** a durable replicated queue, persistent messages, publisher confirms, and manual consumer acks. Omitting confirms is the usual cause of "RabbitMQ lost my message".

**Queue types**
- *Quorum queue*: Raft-replicated, 3 members by default. Use for anything that matters. It writes to a shared log and fsyncs, so disk latency drives throughput.
- *Classic queue*: single node, fine for temporary and reply queues. Mirrored classic queues were removed in 4.0.
- *Stream*: append-only log with non-destructive reads. Use for large fan-out or very long backlogs.

**Quorum queue behaviour (checked, docs for 4.3)**
- Redelivery limit is 20 by default since 4.0; then the message is dead-lettered, or dropped if no dead-letter exchange exists. Configure the exchange before upgrading from 3.x.
- From 4.3: 32 priority levels, and delayed retry through `x-delayed-retry-type`, `x-delayed-retry-min` and `x-delayed-retry-max`.
- At-least-once dead-lettering requires `dead-letter-strategy=at-least-once` and `overflow=reject-publish`. The default strategy can lose messages in transit to the dead-letter queue.
- The docs suggest streams instead for backlogs of 5 million or more.
- Khepri (Raft metadata) replaced Mnesia as the only metadata store in 4.3.

```python
ch.queue_declare("orders.work", durable=True, arguments={
    "x-queue-type": "quorum",
    "x-delivery-limit": 6,
    "x-dead-letter-exchange": "orders.dlx",
    "x-dead-letter-strategy": "at-least-once",
    "x-overflow": "reject-publish",
    "x-max-length": 2_000_000,
})
ch.confirm_delivery()        # publisher confirms
ch.basic_qos(prefetch_count=20)
```

**Prefetch.** This is the credit window, and the most important tuning value. To keep one consumer busy: `prefetch >= 1 + round_trip / processing_time`. With a 2 ms round trip and 0.5 ms of work, that is 5; use 10 to 20. For 30-second jobs use 1, or fast workers idle while a slow one holds a batch. Unlimited prefetch moves the backlog into consumer memory and hides it from queue-depth alarms.

**Failure modes**

| Symptom | Cause | Fix |
|---|---|---|
| All publishers hang, consumers fine | Memory or disk alarm blocks publishing connections | Drain or cap queues; alert below the watermark; separate publish and consume connections |
| Queue depth low, latency high | Messages are unacknowledged in a large prefetch | Lower prefetch; alert on unacked count too |
| CPU high with low traffic | A connection or channel opened per message | Pool long-lived connections |
| One node hot | Queue leaders concentrated | Rebalance leaders; split a hot queue, since a queue is roughly bounded by one core |
| Message loops | Consumer requeues immediately on error | Delayed retry with a limit |

Watch: ready and unacked counts, publish versus ack rate, confirm latency, memory and disk watermark, redelivery rate, leader distribution.

## Amazon SQS and SNS

**Mechanism.** Receiving a message hides it for the visibility timeout. Delete it before the timeout, or it is delivered again. There is no negative acknowledgement as such: set the visibility timeout to 0 to return a message early, or to N to delay its retry.

**Limits (checked)**

| Item | Value |
|---|---|
| Message size | 1 MiB for SQS; SNS defaults to 256 KiB with opt-in up to 1 MiB through a topic attribute |
| Retention | 4 days default, 14 days maximum |
| Delay | 15 minutes maximum |
| Visibility timeout | 30 s default, 12 h maximum |
| Batch | 10 messages |
| Long poll | 20 s |
| In flight, standard queue | About 120,000 |
| FIFO throughput | 300 API calls/s per action, 3,000 msg/s batched; high-throughput mode reaches 2,400 to 70,000 calls/s by region |

Source correction: many articles still give 256 KB as the SQS limit. It is now 1 MiB.

**Standard versus FIFO.** Standard gives at-least-once with best-effort order. FIFO orders within a `MessageGroupId` and removes duplicate sends within a 5-minute window. That is not exactly-once processing: if a consumer finishes the work and dies before deleting, the message returns. Choose a high-cardinality group ID such as order ID. One group for everything serialises the queue. On standard queues a `MessageGroupId` enables fair queues, which limit noisy tenants.

**Configuration that works**

```yaml
WorkQueue:
  Type: AWS::SQS::Queue
  Properties:
    ReceiveMessageWaitTimeSeconds: 20
    VisibilityTimeout: 180            # at least 6x a 30 s Lambda timeout
    MessageRetentionPeriod: 345600    # 4 days
    RedrivePolicy:
      deadLetterTargetArn: !GetAtt WorkDLQ.Arn
      maxReceiveCount: 5
WorkDLQ:
  Type: AWS::SQS::Queue
  Properties: { MessageRetentionPeriod: 1209600 }   # 14 days
```

**Traps**
- For standard queues the original enqueue time is kept on the move to a dead-letter queue, so the DLQ needs longer retention than the source.
- With Lambda, return partial batch failures (`ReportBatchItemFailures`). Otherwise one bad record retries the whole batch.
- Cap Lambda with the event source's maximum concurrency. Reserved concurrency alone causes throttled receives that burn `maxReceiveCount` and send healthy messages to the DLQ.
- Long tasks: extend visibility from a heartbeat rather than setting 12 hours, or a crashed worker's message stays hidden for that long.
- SNS to SQS: enable raw message delivery to avoid the envelope, and attach a DLQ to the *subscription* as well as the queue.

Watch `ApproximateAgeOfOldestMessage` first, then visible and in-flight counts, and DLQ depth. A poison message can distort the age metric, so read it alongside the DLQ.

**EventBridge** is a content-based router with many AWS and SaaS sources. It has rich rules, higher latency and price than SNS, and its payload cap was raised to 1 MB in January 2026. Choose it for integration routing, and SNS for high-volume fan-out. **Kinesis Data Streams** is the managed log: shards accept 1 MB/s or 1,000 records/s in and serve 2 MB/s out, with enhanced fan-out giving each consumer its own 2 MB/s.

## Pulsar

**Mechanism.** Stateless brokers serve topics. Apache BookKeeper nodes ("bookies") store them as segments (ledgers) spread across nodes. Replacing a broker moves no data, and adding a bookie takes new segments immediately. Kafka classic storage instead has to copy whole partitions. Sealed segments can be offloaded to object storage.

Write quorum is set by three numbers, for example `E=3, Qw=3, Qa=2`: ensemble size, copies written, and acknowledgements required.

| Subscription | Behaviour |
|---|---|
| Exclusive | One consumer |
| Failover | One active consumer per partition, others standby |
| Shared | Competing consumers with individual ack; no order |
| Key_Shared | Many consumers, ordered per key |

Strengths: tenant and namespace isolation, large topic counts, built-in geo-replication, negative acks, delayed delivery, retry and dead-letter topics. Weaknesses: more moving parts, a smaller ecosystem and talent pool. Its operational trap is backlog: a forgotten subscription holds data forever unless you set backlog quotas and TTL. Yahoo's announcement: [Open-sourcing Pulsar](https://yahooeng.tumblr.com/post/150078336821/open-sourcing-pulsar-pub-sub-messaging-at-scale).

## NATS and JetStream

Core NATS is an in-memory subject router (`orders.*.created`, `orders.>`) with at-most-once delivery and built-in request-reply and queue groups. A client that falls behind is disconnected as a slow consumer, so the server protects itself at the client's expense.

JetStream adds Raft-replicated streams, durable consumers with explicit ack, `MaxDeliver`, `AckWait`, `BackOff`, work-queue retention and deduplication through the `Nats-Msg-Id` header inside a window (2 minutes by default). Use pull consumers. Leaf nodes make it strong at the edge. Many thousands of replicated streams strain Raft: group subjects into fewer streams.

## Google Pub/Sub

Global, serverless, per-message ack with an ack deadline (10 s default, 600 s maximum, extended automatically by client libraries). Optional: ordering keys (about 1 MB/s per key), exactly-once delivery within a region on pull subscriptions, filters, and dead-letter topics with 5 to 100 attempts. Set flow control in the client: default settings can pull far more than a small worker can process before the deadline.

## Redis as a broker

| Feature | Guarantee | Use |
|---|---|---|
| Pub/Sub | None: disconnected subscribers miss messages | Ephemeral notifications |
| List with `BLMOVE` | At-least-once if you maintain a processing list | Simple jobs |
| Streams with consumer groups | At-least-once; pending list, `XAUTOCLAIM` | Moderate queues |

Durability is the limit. Replication is asynchronous and `appendfsync everysec` can lose about a second of writes, so a failover can lose acknowledged messages. Set `maxmemory-policy noeviction`, or a full instance evicts your queue. Trim streams with `MAXLEN` or they grow without bound.

## IBM MQ, ActiveMQ, ZeroMQ

- **IBM MQ** (1993, once MQSeries) remains common in banking for transactional queues, XA and mainframe reach. Integrate through a bridge or connector rather than replacing it first.
- **ActiveMQ** Classic and Artemis implement JMS. Choose Artemis for new JMS work.
- **ZeroMQ** is a socket library without a broker: no persistence and no central queue. It competes with raw TCP.

## How broker designs evolved

Each generation moved a responsibility:

1. **IBM MQ**: reliable point-to-point queues between enterprise systems; the broker owns delivery and transactions.
2. **RabbitMQ** (2007): an open protocol (AMQP) and flexible routing through exchanges; the broker still tracks each message.
3. **Kafka** (open-sourced 2011): the broker is a partitioned log, consumers track position, and throughput and replay improve by an order of magnitude.
4. **Pulsar**: storage is split from serving, so each scales alone, and queue and log semantics share one system.
5. **Object-storage logs**: brokers write batches straight to object storage and avoid cross-zone replication traffic, trading latency for cost. Examples are WarpStream, AutoMQ, and Pinterest's [MemQ](https://medium.com/pinterest-engineering/memq-an-efficient-scalable-cloud-native-pubsub-system-4402695dd4e7). Apache Kafka accepted the diskless topics proposal (KIP-1150) in March 2026; check whether it has shipped before designing on it.

Source correction: one source says RabbitMQ resembles Kafka's concepts. Exchanges, bindings and broker-tracked acks have no Kafka counterpart; the two sit at opposite ends of the queue-versus-log divide.
