# Messaging models and patterns

Read this to choose the shape of the communication before choosing a product.

## Why go asynchronous, and what it costs

A queue between two components buys four separate things. Name the one you need, because each needs different settings.

| Benefit | What it really means | What it needs |
|---|---|---|
| Latency hiding | The caller returns before slow work is done | A durable enqueue and a way to report status |
| Load levelling | Peaks are absorbed; consumers run near the average rate | Backlog capacity, and a deadline by which the backlog must drain |
| Temporal decoupling | The consumer can be down while the producer keeps working | Retention longer than your longest credible outage |
| Fan-out | New consumers appear without changing the producer | Pub/sub or a log, plus a schema contract |

A queue does not add capacity. If average arrival rate exceeds average service rate, it turns an immediate failure into a delayed and larger one.

**"It drains in a few minutes" needs a calculation.** A 2026 [message queue lesson](https://algomaster.io/learn/system-design/message-queues) uses a flash sale: orders jump from 100/s to 5,000/s for ten minutes, and fulfilment handles 1,000/s. The backlog grows by 4,000/s to 2.4 million. The last order of the peak waits 2.4 M / 1,000 = 40 minutes, and the queue is empty after 2.4 M / (1,000 − 100) ≈ 44 minutes. The lesson speaks of fulfilment "a few minutes later". To keep the longest wait at 5 minutes, solve for the rate: 3 M orders arrive in 600 s and must be done by 900 s, so just over 3,300/s.

Costs: the caller no longer learns about failure, reads after writes become stale, duplicates and reordering appear, and debugging needs a correlation ID that crosses the broker.

**One line or many?** A supermarket is a fair picture of a queue ([January 2026 introduction](https://newsletter.systemdesign.one/p/what-is-a-message-queue), free part only): the line absorbs the rush, "next!" is the acknowledgement, and the express lane is a priority queue. The picture also shows a choice that matters more than it seems. A line per cashier is a partitioned log; one line feeding all cashiers is a shared work queue. With random arrivals and service times and 80% utilisation:

| Layout | Average wait before service starts |
|---|---|
| 4 workers, a separate line each | 4.0 × the service time |
| 4 workers, one shared line | 0.75 × the service time |

In the shared line no worker is idle while a message waits. Separate lines buy order per key and cheap brokers, and pay with waiting time, most of all when job sizes vary. So for independent jobs of uneven length prefer a shared queue (SQS, RabbitMQ, Kafka share groups).

Source corrections: the introduction defines latency as the time to process one customer. That is *service time*. What users feel is waiting plus service, and near saturation waiting is most of it, so faster code alone may not help. A FIFO queue with several workers also guarantees only the order of *starting*, not of finishing.

Even a broker vendor's [introduction to queues](https://www.cloudamqp.com/blog/what-is-message-queuing.html) (updated 2026) says to call directly when a user is waiting for a price or a login, and that a database is enough for a handful of jobs a day. Its signs that a queue is due: one slow service drags others down, traffic is bursty, or you keep hand-writing retry logic.

Stay synchronous when the caller needs the answer to continue, the work takes a few milliseconds, or the only motive is "decoupling" between two components owned by one team and deployed together. An intermediate choice is a synchronous commit of the intent (insert the order row) with asynchronous side effects (email, search index).

**The dual-write trap.** "Update the database, then publish" loses the event if the process dies in between, and "publish, then update" announces something that may not happen. Use a transactional outbox or change data capture. The theory is in `sd-consistency-transactions`; the wiring is in `event-driven-architecture.md`.

## The three models: queue, pub/sub, log

| | Work queue | Pub/sub topic | Log (stream) |
|---|---|---|---|
| Unit of delivery | Each message to one consumer | A copy per subscription | Each record to one member of every group |
| Who tracks progress | Broker, per message | Broker, per message per subscription | Consumer group, one offset per partition |
| After consumption | Deleted on ack | Deleted once that subscription acks | Kept until retention expires |
| Replay | No | Rarely (Pub/Sub seek, SNS FIFO archive) | Yes, reset the offset |
| Parallelism limit | Number of consumers | Number of consumers per subscription | Number of partitions |
| Slow message | Only its consumer waits | Same | Blocks everything behind it in the partition |
| Ordering | Lost with competing consumers unless grouped | Usually best effort | Total within a partition |
| Per-message retry, delay, priority | Native | Often native | Build it yourself |
| Typical | SQS, RabbitMQ quorum queue | SNS, Google Pub/Sub, NATS core | Kafka, Kinesis, Pulsar, RabbitMQ streams |

The deciding mechanism is **per-message acknowledgement versus a single offset**. Per-message state makes retries and uneven work easy but costs broker bookkeeping. One offset makes the broker cheap and replay trivial but makes one stuck record everyone's problem.

Rules:
- Commands ("resize this image") belong in a queue. Facts ("order placed") belong in a topic or log.
- Durable pub/sub is a topic feeding one queue per subscriber (SNS to SQS, a RabbitMQ exchange to queues). Non-durable pub/sub (Redis Pub/Sub, NATS core) drops messages for anyone disconnected.
- Separate the *subscription* (durable, logical: who is interested and in what) from the *connection* (temporary: which process receives it now). [Oracle's publish-subscribe guide](https://docs.oracle.com/cd/B10501_01/appdev.920/a96590/adg15pub.htm) (9i, 2002) called these agent and client. If the two are one thing, a restart loses the subscription. The same guide shows a useful split: volatile queues push the content itself, while persistent queues push only a "something arrived" signal and the client then fetches the message.
- Hybrids are now common: Kafka share groups give queue semantics on a log, Pulsar offers both through subscription types, and RabbitMQ has a stream type.

Source correction: one source says streaming platforms can neither guarantee delivery nor know what consumers have read. Kafka stores committed offsets per group and, configured properly, gives at-least-once delivery. What it lacks is per-message acknowledgement in ordinary consumer groups. Another says topics do little or no queuing: that holds for non-durable pub/sub only.

## What a broker does

Broker responsibilities: accept and persist, route, track delivery, apply retention, authenticate and authorise. Extras such as protocol bridging, filtering and transformation vary.

**Push versus pull**

| | Push | Pull |
|---|---|---|
| Latency at low load | Lowest | A poll round trip; long polling removes most of it |
| Overload | Broker needs a credit limit (RabbitMQ prefetch) or it floods the consumer | The consumer takes what it can handle |
| Batching | Broker guesses | Natural: ask for N bytes or wait T ms |
| Serverless or webhooks | Natural | Needs a poller |

Long polling means the server holds an empty request until data arrives or the wait ends. SQS allows up to 20 s; always set it, since short polling costs money and queries only a subset of servers.

**Filtering.** Broker-side filtering (SNS filter policies, RabbitMQ topic bindings, NATS subjects, EventBridge rules) saves consumer work. Kafka has no broker-side filter for ordinary consumers: a consumer wanting 1% of a topic still reads 100%. If many do so, derive narrower topics with a stream processor.

**Fan-out arithmetic.** At 5,000 msg/s of 2 KB with 12 subscribers, ingress is 10 MB/s and egress is 120 MB/s. Egress and per-delivery charges dominate fan-out designs.

## In-memory queue structures

Inside a process, "queue" means a data structure. The choice shapes latency and overload behaviour.

| Type | Mechanism | Use | Trap |
|---|---|---|---|
| Simple FIFO | Linked list or array; enqueue at the tail, dequeue at the head | Thread pool work queue | Unbounded by default in many libraries: a memory leak under load |
| Ring buffer (circular) | Fixed array, head and tail wrap modulo size | Low-latency pipelines (LMAX Disruptor), log buffers, NIC rings | You must choose: block, reject or overwrite when full |
| Priority queue | Binary heap, O(log n) push and pop | Schedulers, timers, triage | Starvation of low priorities; equal priorities are not FIFO without a sequence number |
| Deque | Push and pop at both ends in O(1) | Work stealing (owner takes one end, thieves the other), sliding-window maximum | Mixing ends silently changes FIFO to LIFO |

The Disruptor gains speed from preallocated entries, a power-of-two size so wrap is a bit mask, one writer per sequence to avoid locks, and padding to avoid false sharing. Under overload, serving newest first (LIFO) with a deadline often beats FIFO: FIFO spends its time on requests whose callers have already given up.

Source correction: a ring buffer inserts at the tail and removes from the head. One source describes it the other way round.

## Cloud messaging patterns

**Asynchronous request-reply over HTTP.** Accept, persist the job, return `202` with a status URL.

```http
POST /exports            ->  202 Accepted
Idempotency-Key: 7f3c        Location: /exports/81
                             Retry-After: 5
GET /exports/81          ->  200 {"state":"running","progress":0.4}
GET /exports/81          ->  303 See Other, Location: /files/81.csv
```
Persist the job before returning 202. Expire results. Offer a webhook or server-sent events when polling is wasteful.

**Request-reply over a broker.** The request carries `reply_to` and `correlation_id`; the requester waits on a private reply queue with a timeout. It suits RabbitMQ (direct reply-to) and NATS (inboxes). It is a poor fit for Kafka: every requester instance needs its own reply partition. If the caller blocks for the answer anyway, prefer gRPC.

Failure handling, following the [Asynchronous Request-Response pattern](https://www.enterpriseintegrationpatterns.com/patterns/conversation/RequestResponse.html):
- *No reply.* The requester cannot know whether the request was lost, is slow, or was done and its reply lost. Resend only if the provider is idempotent.
- *A reply to somebody else's question.* If a requester crashes and its reply queue is durable, the restarted process may read the answer to an old request. Match on correlation ID, discard unknown ones, and use reply queues that vanish with the client.
- *Replies out of order.* Normal when several requests are open.
- *State.* The provider needs none, so any instance can answer. The requester can avoid state too if the reply carries everything needed for the next step. Data echoed back this way can be tampered with, so sign it or do not trust it.

**Competing consumers.** Several consumers share one queue. Throughput scales with consumers until a shared dependency saturates. Order is lost, because message 2 can finish before message 1. Restore per-entity order with message groups (SQS FIFO), a single active consumer (RabbitMQ), or key partitioning.

**Claim check.** Put a large payload in object storage and send a reference.
- Write the object before sending the message. Use a unique, immutable key and include size and checksum.
- Make the object's lifetime exceed queue retention plus dead-letter retention, or replays fail.
- Use it when payloads exceed roughly 100 KB regularly, or whenever the broker limit is near. Large messages hurt batching, replication and consumer memory well before the hard limit.
- Consumers need read permission on the store. That is a second security boundary.

**Priority queue.** Prefer separate queues per class with dedicated minimum capacity over a single priority-ordered queue. Strict priority starves the low class. With weighted polling (for example 6:3:1), the low class always gets at least 10% of polls when every class is busy. Kafka has no priorities: use separate topics.

**Publisher-subscriber.** See the models table. Decide for each subscription: durable or not, its own dead-letter queue, its own retry policy. One slow subscriber must not affect another.

**Saga.** A sequence of local transactions joined by messages, with compensations. Coordination, isolation problems and compensation design belong to `sd-consistency-transactions`. From the messaging side, every step needs idempotent handling, a timeout, and a reply path.

## Enterprise Service Bus

An ESB puts routing, protocol conversion, data transformation and process orchestration in a central runtime. It was attractive where dozens of packaged applications spoke incompatible protocols.

It failed organisationally more than technically: business rules ended up in the bus, one specialist team became a bottleneck for every change, and a shared deployment meant one integration could break the rest.

| | ESB | Broker with smart endpoints |
|---|---|---|
| Transformation | In the bus | In the producer, the consumer or an anti-corruption layer |
| Routing logic | Content rules in the bus | Topics, keys, subscriptions |
| Ownership | Central team | Each service team |
| Failure domain | Whole estate | A topic or a consumer |

Keep one when it already works and connects mainframe, SFTP, SOAP and packaged systems. To migrate: put a broker beside it, publish facts from the bus to topics, move one consumer at a time, move the transformation into the consuming service, then retire the flow.

The same mistake returns under new names: an API gateway full of business logic, a shared stream job that everybody edits, or an event router with hundreds of unowned rules.

Source correction: Azure Service Bus is a managed message broker (queues, topics, sessions) and Apache Camel is an embeddable integration library. Neither is an ESB product, though Camel can be used to build one.

## Task queues versus message queues

A message queue moves bytes. A task queue adds a job model on top: named functions, arguments, retries, scheduling, results and worker management. Celery, Sidekiq and BullMQ need a broker underneath; workflow engines go further and persist each step. See `task-queues-and-db-queues.md`.
