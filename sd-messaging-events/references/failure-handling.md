# Retries, dead letters, delays and back pressure

## Classify the failure first

| Class | Examples | Right response |
|---|---|---|
| Transient | Timeout, deadlock, 503 | Retry with backoff and jitter |
| Dependency down | Every call fails | Stop consuming; do not burn retries |
| Rate limited | 429 | Slow the consumer to the allowed rate |
| Permanent (poison) | Cannot parse, violates a rule | Dead-letter at once |
| Not ready yet | Event arrived before its parent | Short delay, limited attempts |
| Bug | Null pointer on one shape | Dead-letter, fix, replay |

Treating all of these as "retry 5 times then dead-letter" causes the classic incident: a database is down for ten minutes and a million healthy messages land in the DLQ. Put a circuit breaker around the dependency and **pause the consumer** when it opens. The queue is your buffer, so let it work.

A poison message is one that fails every time. Source correction: one source defines "poison pill" only as a deliberate marker telling a consumer to stop. That meaning exists for in-process queues, but in brokers it means a message that can never be processed.

## Retry design

- Backoff with full jitter: `sleep = random(0, min(cap, base * 2^attempt))`. With base 1 s and cap 60 s, the upper bounds run 1, 2, 4, 8, 16, 32, 60.
- Limit by attempts and by age. A password reset email sent six hours late is worse than none.
- Retry at one layer. Three attempts in each of three layers makes 27 calls.
- Carry `attempt`, `first_seen_at` and `last_error` in headers.
- Retried messages must be idempotent. See `delivery-ordering-dedup.md`.

**On a queue** the broker counts deliveries. Vary the delay through the visibility timeout (SQS), delayed retry (RabbitMQ 4.3+) or negative-ack delay (Pulsar).

**Do not requeue without a delay.** [Indeed](http://engineering.indeedblog.com/blog/2017/06/delaying-messages/) (2017, over 1.5 million job applications a day) requeued failures in RabbitMQ, which put them back at the head of the queue. Once failing messages outnumbered consumer threads, the threads did nothing but retry them and healthy messages waited: requeues went from none to over 90,000 in about three minutes. Their fix is an escalation: a few immediate requeues for a brief glitch, then a delay queue (TTL plus dead-letter exchange) for causes that need time, such as replica lag, then the DLQ. The position of a requeued message depends on queue type and version, so test yours.

**On Kafka** there is no per-message retry in a consumer group. Options:

| Approach | Order kept | Blocks partition | Use when |
|---|---|---|---|
| Retry in place, pausing the partition while still polling | Yes | Yes | Failures are transient and shared |
| Retry topics by delay (1 m, 10 m, 1 h) | No | No | Records are independent |
| Retry topic plus a "parked keys" set | Per key | Only that key | Order matters per key |
| Share groups | No | No | Work is independent, Kafka 4.2+ |

**Add a cut-off to the retry path.** Moving failures aside assumes they are few. If everything fails, the retry store receives a full copy of the stream. [Meta](https://engineering.fb.com/2023/01/31/production-engineering/meta-asynchronous-computing/) (2023) describes both forms, a priority queue for the outliers or fixed-delay streams of 30 s to 30 min, and for the first insists on deliberately blocking the main stream when errors become massive.

Retry topics: the consumer reads the head, and if it is not yet due, pauses the partition until it is. One fixed delay per topic keeps the topic in due order. Publish to the retry topic *before* committing the original offset. Uber describes this family in [Reliable reprocessing](https://eng.uber.com/reliable-reprocessing/).

```python
def on_record(r):
    if parked.contains(r.key):            # an earlier event for this key is waiting
        publish("orders.parked", r); return
    try:
        handle(r)
    except Transient:
        parked.add(r.key); publish("orders.retry.1m", r, attempt=attempt(r) + 1)
    except Permanent as e:
        parked.add(r.key); publish("orders.dlq", r, error=str(e))
```
The parked set must be durable and shared, and released only when the key's parked events have been replayed in order. If that machinery seems too heavy, use version checks so that order does not matter.

## Dead-letter queues

A DLQ is an inbox for humans, not a bin. For each one define:

- **Owner and alert**: page or ticket when depth is above zero for a critical flow, or on arrival rate for a noisy one.
- **Content**: the original bytes untouched, plus headers for source topic, partition, offset, error class, stack hash, consumer version and time.
- **Retention**: longer than the time needed to notice, fix and deploy. 14 days is typical.
- **Replay tool**: filter by error, dry run, rate limit, and send to the *failing consumer's* queue only. Replaying to the original topic repeats the event for every other subscriber.
- **Privacy**: it holds the same personal data as the source, so apply the same access and deletion rules.

Group messages by error hash first. A DLQ of 50,000 messages usually has two or three causes.

Alert on the DLQ *share* of traffic too. If over about 1% of messages dead-letter in five minutes, stop the consumer: the fault is systemic, not in the messages.

If publishing to the DLQ fails, do not acknowledge the original. When the DLQ itself is down, consumption should stop.

## Delay queues and scheduling

| Mechanism | Range and precision | Notes |
|---|---|---|
| SQS `DelaySeconds` | 0 to 15 min | Per-message on standard queues, per-queue on FIFO |
| RabbitMQ TTL plus dead-letter exchange | Any | Messages expire at the *head* only: one queue per fixed delay, or a 1 h message blocks a 1 min one behind it |
| RabbitMQ delayed-message plugin | Any | Built on Mnesia, which 4.3 removed: check support |
| Kafka fixed-delay topics | A few fixed tiers | Pause until due |
| Redis sorted set, score = due time | Any, about 1 s | Claim atomically; durability is Redis's |
| Database table indexed on `due_at` | Any, poll interval | Simplest durable option |
| Cloud scheduler service | Minutes to years | EventBridge Scheduler, Cloud Tasks |
| Workflow engine timer | Any | Temporal and similar, when the delay is part of a process |

**Redis claim**, atomic so that two pollers cannot take the same job and a crash does not lose it:

```lua
-- KEYS[1]=delayed  KEYS[2]=inflight  ARGV: now, limit, lease_ms
local due = redis.call('ZRANGEBYSCORE', KEYS[1], '-inf', ARGV[1], 'LIMIT', 0, ARGV[2])
for _, id in ipairs(due) do
  redis.call('ZREM', KEYS[1], id)
  redis.call('ZADD', KEYS[2], ARGV[1] + ARGV[3], id)
end
return due
```
A reaper returns expired entries from `inflight`.

**Large scale.** Store far-future jobs in a partitioned database by due-time bucket. Load the next few minutes into memory in a **timing wheel**: a circular array of slots, O(1) insert and expiry, with hierarchical wheels for longer spans. Kafka brokers use one for their own timers. Shard buckets (`minute, shard`) so midnight and the top of the hour do not hit one partition, and add jitter where the business allows it. Decide the policy for jobs missed during an outage: run all, run the latest, or drop.

Case: [Dynein at Airbnb](https://medium.com/airbnb-engineering/dynein-building-a-distributed-delayed-job-queueing-system-93ab10f05f99).

## Back pressure

A queue between a fast producer and a slow consumer has four possible outcomes: grow, block, drop or reject. Choose one deliberately, or the default is "grow until the machine dies".

**Little's law**: `L = arrival rate x time in system`. Turn it round to set the bound: `max queue length = service rate x acceptable wait`. For 500 jobs/s and a 2 s limit, cap the queue at 1,000. A job arriving to a longer queue would miss its deadline, so reject it at once with `503` or `429` and `Retry-After`. For a thread pool the service rate is `threads / time per job`: 20 threads at 40 ms serve 500/s.

**Utilisation.** For random arrivals and one server (M/M/1), `time in system = service time / (1 - utilisation)`. With 10 ms of service time:

| Utilisation | 50% | 80% | 90% | 95% |
|---|---|---|---|---|
| Mean time in system | 20 ms | 50 ms | 100 ms | 200 ms |

Plan interactive consumers for 60 to 70% at peak. Batch consumers can run hotter.

**Where to apply it**
- *In process*: bounded queues with an explicit rejection policy. An unbounded executor queue removes all back pressure.
- *Between services*: concurrency limits, HTTP/2 or gRPC flow control, reactive `request(n)`.
- *Consumer from broker*: prefetch, `max.poll.records`, pause and resume. Pull brokers give this for free.
- *Producer to broker*: `buffer.memory` with `max.block.ms`, publisher confirms with a limited number outstanding, `reject-publish` on overflow.
- *To users*: reject early at the edge, or degrade.

A durable broker hides overload rather than removing it. It must still be reported upstream, so expose queue age to producers and let them shed optional work first.

**Dropping well.** Drop the oldest for live data, the newest for fairness of accepted work, and the lowest priority first in general. Sampling suits telemetry. Count every drop.

**How it goes wrong without a bound.** Martin Thompson's 2012 [post on overload](http://mechanical-sympathy.blogspot.com/2012/05/apply-back-pressure-when-overloaded.html) adds points that queue formulas miss:
- An overgrown in-memory queue slows its own consumers. Once it no longer fits in the CPU cache, dequeues start to miss it, just when speed is needed most. On Linux the end is often the OOM killer, because memory was overcommitted earlier without an error.
- Synchronous designs have queues too: threads waiting for a pool, a lock or the CPU. Find and bound them.
- A bounded input queue blocks the reading thread, TCP buffers fill, and the pressure reaches the caller unaided. At the HTTP edge, turn it into a 503.
- One client that reads responses slowly can hold gateway threads and shrink capacity for everybody. Put write timeouts on clients.
- Alert before the bound is hit (he suggests about 70% full) and sample the time per job, since a rise there lowers the correct bound.
- If the source cannot be slowed, such as a market data feed, decide by use: a feed kept for later analysis may lag, but one that drives decisions should drop to the latest value.

## Scaling consumers

Scale on **backlog divided by drain target**, not CPU, because I/O-bound workers show low CPU while falling behind.

`workers = ceil(arrival_rate x service_time + backlog x service_time / target_drain_seconds)`

At 400 msg/s, 50 ms each, 60,000 waiting and a 300 s target: 400 x 0.05 = 20, plus 60,000 x 0.05 / 300 = 10, giving 30 workers.

- Cap workers at what the database or downstream API tolerates. Autoscaling consumers is a well-known way to take down a database.
- On Kafka, cap at the partition count and scale slowly, since every change rebalances.
- Scale down gently, and drain in-flight work on SIGTERM.
- KEDA provides scalers for most brokers. Set `minReplicas` to at least 1 if cold start exceeds the latency goal.

## What to alert on

1. Age of the oldest unprocessed message against the SLO.
2. Predicted drain time, or "arrival exceeds completion for 10 minutes".
3. DLQ arrivals and share.
4. Retry share of total traffic.
5. Completions falling to zero while the backlog is above zero: consumers are alive but stuck.
6. Rejections and drops.
