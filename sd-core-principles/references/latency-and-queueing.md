# Latency, throughput, queueing and the tail

Contents: definitions · Little's law · utilisation · pooling · variability · percentiles · fan-out · reducing the tail · reducing latency overall · overload · monitoring

## Latency vs throughput

- **Service time**: time actually being worked on. **Wait time**: time queued. **Response time** = both, plus network. Users feel response time; servers often log only service time.
- **Throughput**: completions per second. **Offered load**: arrivals per second. They differ exactly when you are in trouble.
- **Bandwidth** is what a link could carry; throughput is what you [actually move](https://newsletter.systemdesign.one/p/11-system-design-concepts-explained). They differ by protocol overhead, window limits, loss and idle time, so a 10 Gbps link proves nothing about one slow transfer.
- **Goodput**: completions that were correct and in time. Optimise this one.

**Is this transfer limited by distance or by bandwidth?** Compare its size with the bandwidth-delay product, `bandwidth × round trip`. The two parts are equal there. At 1 Gbit/s and 50 ms that is 6.25 MB:

| Transfer | Time on the wire at 1 Gbit/s | Round trip | Buy |
|---|---|---|---|
| 1 KB reply | 8 µs | 50 ms | Fewer or shorter round trips |
| 6.25 MB | 50 ms | 50 ms | Either |
| 10 GB backup | 80 s | 50 ms | Bandwidth, parallel streams |

The end rows follow a [lesson on the three terms (2026)](https://algomaster.io/learn/system-design/latency-vs-throughput). Its formula, latency plus size over bandwidth, is a lower bound for a *new* connection. TCP starts with about 10 packets (14.6 KB) and roughly doubles each round trip, so 1 MB takes about 7 round trips, 350 ms here, not 58 ms. Keep connections warm. Window limits: `sd-networking`, `tcp.md`.

**Source corrections.**
- The lesson says p99 shows how slow the worst 1% can get. It shows how *fast* the best of that 1% is; the rest are slower, without limit. Read p99.9 and max as well.
- [AWS's comparison page](https://aws.amazon.com/compare/the-difference-between-throughput-and-latency/) says UDP sends duplicate packets instead of checking for loss. It does not: plain UDP sends each datagram once, and any repair is up to the application. The page also says that more bandwidth gives more throughput. Only if bandwidth was the limit, and not window, loss, disk or CPU.

They are linked but not opposites. Batching raises throughput and adds waiting. Parallelising one request lowers its latency and spends more total CPU. Removing work improves both, so look for that first.

State targets as a pair: "20,000 rps at p99 under 150 ms", not either alone. Sizing means finding the highest throughput that still meets the latency target.

## Little's law

`L = λ·W`: average items in the system = arrival rate × average time in the system. It holds for any stable system over a long enough window, whatever the distributions, provided L, λ and W refer to the same boundary.

| Question | Calculation |
|---|---|
| Requests in flight at 14,000 rps, 80 ms mean | 14,000 × 0.08 = 1,120 |
| Busy DB connections at 500 qps, 8 ms each | 500 × 0.008 = 4 |
| Max rate of a 20-connection pool at 8 ms | 20 / 0.008 = 2,500 qps |
| Same pool when the DB slows to 200 ms | 20 / 0.2 = 100 qps |
| Queue delay with 60,000 messages, drained at 500/s | 120 s |

Row four is the mechanism behind many outages: nothing about traffic changed, a dependency slowed, and concurrency filled up. The usual remedy is a deadline and a concurrency limit, not a bigger pool. `sd-reliability` covers those patterns.

Size a pool for peak rate × a high-percentile hold time, then cap it by what the server can truly run in parallel. For databases, start at about 2x CPU cores of the *database*, shared across all app instances, and load test. Hold time includes everything done while the connection is checked out, so an HTTP call inside a transaction is a capacity bug.

## Utilisation and waiting

For one server with random arrivals and exponential service times (M/M/1), `R = S / (1 - ρ)`:

| Utilisation ρ | 50% | 70% | 80% | 90% | 95% | 99% |
|---|---|---|---|---|---|---|
| Mean response (× service time) | 2 | 3.3 | 5 | 10 | 20 | 100 |
| p99 response (× service time) | 9.2 | 15.4 | 23 | 46 | 92 | 461 |

(p99 = S·ln(100)/(1-ρ), as M/M/1 response times are exponential.)

What to take from it: going from 80% to 90% adds 12.5% more traffic and doubles latency. Utilisation is also an average over time, so a 60% one-minute mean may hide seconds at 100%.

## Pooling: many workers, one queue

Mean wait as a multiple of service time for c workers sharing one queue (Erlang C):

| Workers c | ρ=50% | 70% | 80% | 90% | 95% | Highest ρ keeping wait ≤ 0.5 S |
|---|---|---|---|---|---|---|
| 1 | 1.00 | 2.33 | 4.00 | 9.00 | 19.0 | 33% |
| 4 | 0.09 | 0.36 | 0.75 | 1.97 | 4.46 | 75% |
| 8 | 0.02 | 0.11 | 0.29 | 0.88 | 2.11 | 85% |
| 16 | ~0 | 0.03 | 0.10 | 0.37 | 0.98 | 92% |
| 64 | ~0 | ~0 | ~0 | 0.05 | 0.18 | 97% |

Consequences:
- A single shared queue beats a queue per worker. So prefer fewer, larger instances over many one-core ones, and least-loaded or two-random-choices balancing over round robin.
- "Keep CPU under 70%" is not universal. A 64-core stateless server can run hotter; a single-threaded process (Redis command loop, Node event loop, one DB replication applier) must be judged as c = 1.
- Two reasons still keep real targets at 50-70%: surviving a zone loss, and lag before autoscaling helps.

```python
def erlang_c_wait(c, rho):
    """Mean queue wait divided by mean service time, M/M/c."""
    a, b = c * rho, 1.0
    for k in range(1, c + 1):
        b = a * b / (k + a * b)          # Erlang B recursion
    p_wait = b / (1 - rho * (1 - b))
    return p_wait / (c * (1 - rho))
```

## Variability

Kingman's approximation for one server: `wait ≈ ρ/(1-ρ) × (Ca² + Cs²)/2 × S`, where C is standard deviation divided by mean for arrivals (a) and service (s).

At ρ = 80% with random arrivals (Ca = 1): constant service time gives wait 2S, exponential gives 4S, highly variable (Cs = 3) gives 20S. So mixing 5 ms lookups with 2 s exports in one pool damages lookups even at modest load. Fixes: separate pools or queues by cost class, cap work per request (page sizes, row limits), split long jobs into chunks, and add jitter to cron jobs, cache expiry and retries.

You can separate by *observed* cost without classifying endpoints by hand. Reddit's proxy tracked the median response time of each URL and routed slow and fast URLs to different server pools; Jeremy Edberg, its first paid employee, counted this among the biggest gains ([talk notes, 2013](http://highscalability.com/blog/2013/8/26/reddit-lessons-learned-from-mistakes-made-scaling-to-1-billi.html)). It works when cost is a stable property of the URL. If cost depends on the user or the parameters, add those to the class or cap the work.

Other levers: LIFO or adaptive LIFO under overload (newest request still has a waiting user), shortest-job-first if cost is predictable (watch starvation), and processor sharing to stop one long job blocking others.

## Percentiles without lying

- Report p50, p95, p99, p99.9 and max, with counts. Means hide bimodal behaviour such as cache hit versus miss.
- **Never average percentiles** across hosts or time. Merge histograms, then compute. Prometheus: `histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))`.
- Classic histogram quantiles are interpolated inside a bucket, so put bucket edges at your SLO thresholds, or use native/exponential histograms, HdrHistogram, DDSketch or t-digest.
- At 100 requests per window, p99 is one sample. Lengthen the window or use a lower percentile.
- Per-request p99 understates what users see. A session of 50 requests meets at least one p99-or-worse response with probability 1 - 0.99^50 = 39.5%.

### Coordinated omission

A closed-loop load generator waits for each reply before sending the next, so when the server stalls it stops asking. Example: 100 rps planned for 100 s, 1 ms service, one stall of 1 s. A closed-loop client with one connection logs a single bad sample out of roughly 10,000, so even its p99.9 reads about 1 ms. Measured from *intended* send time, 111 requests exceed 10 ms, p99 is 110 ms and p99.9 is 920 ms. Use open-model tools; see [profiling-and-load-testing.md](profiling-and-load-testing.md).

## Tail latency under fan-out

If a request needs all N parallel calls, P(slow) = 1 - (1-p)^N:

| Fan-out | leaf 1% slow | leaf 0.1% slow |
|---|---|---|
| 5 | 4.9% | 0.5% |
| 10 | 9.6% | 1.0% |
| 50 | 39.5% | 4.9% |
| 100 | 63.4% | 9.5% |

For the parent to hit a p99 target with fan-out 100, each leaf must meet it at p99.99. Independence is assumed; shared causes such as one slow switch make real tails clump, which is kinder to this sum but worse for incidents.

Usual sources of tail: queueing, GC pauses, CPU throttling by cgroup quota, background compaction or vacuum, cold caches and new connections, TCP retransmission timeouts (Linux minimum about 200 ms, so look for bumps there), noisy neighbours, lock convoys.

## Techniques for cutting the tail

| Technique | How | Cost and caveats |
|---|---|---|
| Hedged request | Send a second copy after ~p95 delay, take the first answer, cancel the other | ≤5% extra load at p95. Idempotent operations only. Needs a hedge budget or it amplifies overload |
| Tied request | Queue at two replicas; whichever starts first cancels the twin | Needs server-side cancellation |
| Partial results | Return after a deadline with what arrived | Product must accept incompleteness; expose a flag |
| Lower fan-out | Co-locate by partition key, denormalise, two-level aggregation | Write cost, duplication |
| Micro-partitions | Many more partitions than nodes, moved off slow nodes | Metadata and rebalancing |
| Latency-aware balancing | Least outstanding requests, peak EWMA, outlier ejection | An instance failing fast looks attractive: combine with error rate |
| Schedule background work | Throttle, or run it at the same moment everywhere | Synchronising limits damage to few requests in high fan-out systems |

Dean and Barroso's "The Tail at Scale" (CACM 2013) reports a benchmark reading 1,000 keys across 100 servers where hedging after 10 ms brought p99.9 from 1,800 ms to 74 ms with about 2% more requests.

## Strategies to reduce latency

Work down this order; each step is usually cheaper than the next.

1. **Remove calls.** N+1 queries, sequential lookups that could be one, unused fields. Ten serial 2 ms calls are 20 ms; issued in parallel they cost about the slowest one. Chatty code breaks when the network changes: a Reddit page could make 1,000 memcached calls, tolerable in its own datacentre, unusable after the 2009 move to EC2 raised each call about tenfold to 1 ms (1,000 serial calls = 1 s). Batching many keys per request fixed it ([notes, 2013](http://highscalability.com/blog/2013/8/26/reddit-lessons-learned-from-mistakes-made-scaling-to-1-billi.html)). Before any move, multiply calls per request by the *new* round trip. Size counts as well as number: dozens of 1 MB RPCs behind one user request will be slow ([Jeff Dean's slides](https://static.googleusercontent.com/media/research.google.com/en//people/jeff/stanford-295-talk.pdf)).
2. **Fix the data access.** An index turning a scan into a few page reads is often 100x. Check the plan. Every index taxes writes. (`sd-databases`)
3. **Cache** what is read far more than it changes. Mean = h·hit + (1-h)·miss. At h = 90%, 1 ms and 50 ms: 5.9 ms mean, yet p95 is still a miss. Caching moves the median, not the tail, unless the hit rate passes your percentile. (`sd-caching`)
4. **Move closer.** CDN and edge TLS termination. Fibre covers about 200 km per ms one way, so 6,000 km is at least 60 ms round trip and no code change alters that. TCP + TLS 1.3 + request is 3 round trips; reuse or QUIC removes most of it.
5. **Defer.** Return 202 after durable enqueue, do the work later. The user's wait shrinks; total work does not. (`sd-messaging-events`)
6. **Compress**, when transfer time is a real part. See [compression.md](compression.md).
7. **Balance and add capacity.** This only removes *waiting*. It does nothing for service time on an idle system.

Allocate a budget. Example for 200 ms p95 at the server edge: gateway and auth 15, service logic 25, two parallel reads 40, ranking 60, serialisation 10, reserve 50. Pass the remaining deadline downstream so work nobody awaits is cancelled. Percentiles do not add: summing stage p95s overstates the total when stages are independent. Use traces for the truth.

**Source correction.** The widely repeated "Amazon loses 1% of sales per 100 ms" comes from recollections of a mid-2000s experiment by Greg Linden. Converting it to today's revenue is not evidence. Its usual companion, repeated in [Performance is a Feature](https://blog.codinghorror.com/performance-is-a-feature/), is Google's test where traffic fell 20% when pages went from 10 results in 0.4 s to 30 results in 0.9 s. That test changed the page as well as its speed, so it does not isolate latency. Measure your own elasticity by injecting small delays in an A/B test that changes nothing else.

## Behaviour under overload

Once arrivals exceed capacity, queues grow without limit until something breaks. Recovery is slow: capacity 125 rps, load 100 rps, a 60 s outage leaves 6,000 queued requests, and draining at 25 rps spare takes 240 s, during which clients time out and retry. So bound every queue, reject early, drop requests past their deadline *before* processing them. A useful queue limit is `max acceptable wait × drain rate`. Metastable failure, retries and load shedding are in `sd-reliability`.

## What to monitor

Queue wait separate from service time at every pool; in-flight count per dependency; latency histograms split by outcome and cache hit/miss; saturation at 1-10 s resolution; age of the oldest queued item; hedge rate.

## Level 5

Harchol-Balter, *Performance Modeling and Design of Computer Systems*; Dean and Barroso, "The Tail at Scale"; Mitzenmacher on the power of two choices; Gil Tene, "How NOT to Measure Latency"; Li et al., "Tales of the Tail" (SoCC 2014); Marc Brooker's blog. Collected real cases: [Understand Latency](http://highscalability.com/latency-everywhere-and-it-costs-you-sales-how-crush-it).
