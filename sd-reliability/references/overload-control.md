# Overload: load shedding, back pressure and graceful degradation

## Why overload is its own failure

Latency under load is not linear. For a simple single-server queue, `response time = service time / (1 - utilisation)`: a 10 ms service takes 20 ms at 50%, 50 ms at 80%, 100 ms at 90%, 200 ms at 95%. Past 100% the queue grows without limit, requests wait longer than their callers do, and useful output (**goodput**) falls to zero while CPU reads 100%.

The aim is a flat top: at 150% offered load, still serve close to 100% of capacity and reject the rest cheaply and fast.

| Tool | Who acts | Question |
|---|---|---|
| Rate limit | server, per client | is this client within its share? |
| Load shedding | server, global | can I do this work now? |
| Back pressure | consumer to producer | can you slow down? |
| Client throttling | caller, voluntarily | is it worth asking? |
| Degradation | server | can I do cheaper work? |
| Autoscaling | control plane | can I get more capacity in some minutes? |

Autoscaling is not overload protection: it takes minutes and overload takes seconds. You need shedding to survive until it helps.

## Queues

**Every queue must be bounded.** Largest useful length = `throughput × acceptable wait`. At 500 rps with 200 ms acceptable: 100. A queue of 1,000 means 2 s of waiting; if callers give up at 1 s, everything in the back half is wasted work.

Queues absorb *bursts*, not sustained excess. Remember the hidden ones: accept backlog, load balancer surge queue, thread pool queue (Java's `newFixedThreadPool` uses an unbounded one), connection pool waiters, client socket buffers.

When it is long:
- **Check the deadline on dequeue** and drop expired requests. Highest value for least effort.
- **CoDel-style**: if the *minimum* wait over the last 100 ms has stayed above a target (say 5-20 ms), the queue is standing, not bursty. Start dropping and shorten the permitted wait.
- **Adaptive LIFO**: when backed up, serve the newest first; the oldest callers are probably gone. Fairness suffers, so only in overload.

Measure time waited, not length. Time is comparable across services and is what users feel.

## Load shedding

### Admission signal

| Signal | Good | Bad |
|---|---|---|
| CPU | easy | lags; misses I/O-bound limits |
| Concurrency in flight | direct, immediate | the right limit is unknown and changes |
| Queue wait | best general signal | needs instrumentation |
| Latency p99 | user-centred | also rises when a dependency is slow, where shedding helps less |

### Adaptive concurrency

A static limit is wrong after the next deploy. Discover it as TCP discovers its congestion window:

```python
class AIMDLimiter:
    """Grow while healthy and in use; cut on overload."""
    def __init__(self, limit=20, lo=5, hi=1000, target=0.2, cut=0.9):
        self.limit, self.lo, self.hi, self.target, self.cut = float(limit), lo, hi, target, cut
        self.inflight = 0

    def acquire(self):
        if self.inflight >= int(self.limit): return False    # reject with 503 now
        self.inflight += 1
        return True

    def release(self, latency, dropped=False):
        was = self.inflight
        self.inflight -= 1
        if dropped or latency > self.target:
            self.limit = max(self.lo, self.limit * self.cut)
        elif was * 2 >= self.limit:                          # grow only if the limit is being used
            self.limit = min(self.hi, self.limit + 1 / self.limit)
```

This cuts once per slow request, which is harsh; real ones cut at most once per round trip. Gradient variants avoid a fixed target: `new = limit × (rtt_unloaded / rtt_now) + sqrt(limit)`, re-measuring the unloaded value now and then. Netflix's `concurrency-limits` and Envoy's adaptive concurrency filter work along these lines. Exclude long polls and streams.

### What to shed first

Random shedding breaks everything a bit. Use a small number of priority classes, set at the edge from the user journey and passed along unchanged:

| Class | Example | Shed |
|---|---|---|
| Critical+ | payment capture, auth | last |
| Critical | page load | only to save the service |
| Sheddable+ | prefetch, analytics writes, retryable batch | early |
| Sheddable | crawlers, backfill | first |

- Be consistent within a journey. One page of 20 calls, each shed 10% at random, completes `0.9²⁰` = 12% of the time. Decide by user or session hash so that some users get everything and others are told to wait.
- Do not let services raise their own class, or in a month everything is critical. WeChat's DAGOR paper combines business and per-user priority and pushes the admission level back to callers.

[Stripe's description](https://stripe.com/blog/rate-limiters) is a useful template: two limiters per user (request rate, concurrent requests) plus two shedders (reserve a share of the fleet for critical methods; drop by priority when workers saturate, test traffic first). A [2023 summary](https://newsletter.systemdesign.one/p/rate-limiter) puts the reserve at 20% and orders the four from first to last line of defence, with shed traffic let back in after a delay. Implement the reserve as a cap on the *others*: non-critical calls may use at most 80% of workers, and get a 503 beyond that. Then critical calls do not wait for non-critical work to finish.

### Rejecting must be cheap

If serving costs 10 ms and rejecting 1 ms, a server offered 10 times its capacity needs about 90% of its time just to reject. So reject before auth, body parsing and logging, and at the edge where possible. Return 503 with a jittered `Retry-After`. Real floods are a matter for the edge: sd-security-identity and sd-traffic-management.

### Client-side throttling

Each client tracks requests and accepts over about 2 minutes and rejects locally with probability

`max(0, (requests - K × accepts) / (requests + 1))`, commonly with K = 2.

When the backend accepts everything the value is 0. With 1,000 requests and 100 accepts it is `(1000-200)/1001` = 80%, so most traffic never leaves the client. No coordination, self-healing. `requests` includes those rejected locally. This comes from Google's SRE book.

## Back pressure

Make slowness travel upstream to something that can slow down or say no.

| Mechanism | How it signals |
|---|---|
| TCP | receive window closes when the reader stops |
| HTTP/2, gRPC | per-stream flow-control window |
| Reactive Streams | consumer requests n items |
| Bounded blocking queue | `put` blocks |
| Kafka and other pull brokers | consumer polls at its pace; excess becomes lag |
| 429/503 + Retry-After | explicit |

SEDA ([Welsh et al., 2001](http://www.sosp.org/2001/papers/welsh.pdf)) formalised this: stages joined by bounded queues, where a full queue makes the *caller* choose between waiting, dropping and doing something cheaper. The lasting idea is explicit queues with admission control; a thread pool per stage went out of favour because of hand-off costs.

What its web server test shows (1,024 clients, hardware of 2001):

| Server | Throughput | Mean response | Worst response | Fairness (1 = equal) |
|---|---|---|---|---|
| Apache, 150 processes | 173 Mbps | 475 ms | 93.7 s | 0.80 |
| SEDA server | 201 Mbps | 547 ms | 3.9 s | 0.98 |

- Throughput and mean look alike, so an average would have hidden the failure. A fixed worker pool pushed the queue into the *network*: unlucky clients sat in TCP connection backoff, where the server can neither see nor shed them. Accept early, queue where you can measure, and refuse explicitly.
- Shedding on a response time target of 5 s (cut the queue limit sharply when over, raise it slowly when under) gave 90% of requests under 11.8 s, but 98% were refused, in a closed test of heavy pages. A controller bounds latency only roughly, and it does not create capacity.
- **Slow readers need a limit too.** Their message router ran out of memory after some hours because output queued for clients on slow links. The fix was a cap on each connection's outgoing queue, and closing those that exceed it. The same applies to WebSocket and streaming servers.

Points that catch people:
- It works only where the source can wait. A batch job can; a crowd of users cannot. At the edge, back pressure must become shedding.
- One unbounded buffer in the chain breaks it: Node streams ignored after `write()` returns false, `asyncio` writes without `drain()`, a goroutine spawned per item.
- Blocking spreads: a slow consumer can stall a shared producer and with it other consumers. Isolate per consumer, or drop for the slow one.
- A durable log hides overload as lag. Compute drain time: a 2-hour outage at 5,000/s leaves 36M; with capacity 6,000/s the surplus is 1,000/s, so 10 hours to catch up. Plan at least 2x consumer capacity.

## Graceful degradation

Decide in advance what may get worse, in what order, and who flips it.

| Level | Trigger | Change |
|---|---|---|
| 0 | normal | full |
| 1 | queue wait > 20 ms for 1 min | no prefetch, longer cache TTL |
| 2 | > 50 ms | recommendations from hourly snapshot, smaller pages |
| 3 | > 100 ms or manual | search limited, writes queued, read-only profile |
| 4 | manual | static page, checkout only |

- Use feature flags with values cached locally: the flag service will be under the same load.
- Automatic for small steps, human for big ones. Add hysteresis (enter at 50, leave at 20) so it does not oscillate.
- Partial responses: return what is ready at the deadline, and mark what is missing so clients do not cache a gap as truth.
- Test levels regularly in production; the capacity gained by each should be a known number.
- For planned peaks, precompute, freeze changes, pre-scale and rehearse.

### Preparing for a known peak

[Facebook on New Year's Eve live video (2018)](https://code.facebook.com/posts/166966743929963/how-production-engineers-support-global-events-on-facebook/): preparation began in October, planned around peak *concurrent* broadcasts, because live work cannot be deferred. Over 10 million people went live, 47% more videos than the year before.

| Load test | How | Finds | Misses |
|---|---|---|---|
| Concentrate real traffic on a few hosts | shift balancer weights | limit per host | shared dependencies |
| Synthetic load on a dependency | generator | that component's limit | realistic mix |
| Multiply shadow copies of real traffic | replay to separate streams | whole path; their preferred one | needs isolation from real output |

- **Scaling out can create the overload.** Enlarging one tier turned every-second health checks, from each routing host to each stream server, into hundreds of Mb/s and slowed the routing hosts. They checked less often and removed the many-to-many pattern. Many-to-many traffic grows with the product of both sides: compute it at the planned size.
- **Buy headroom by changing the work.** Storing video in 20 s segments rather than 10 s halved the write operations.

Client side too: the page should render without third-party scripts, loaded async with timeouts. [Grigorik (2016)](https://www.igvita.com/2016/05/20/building-fast-and-resilient-web-applications/) gives the rule: every request has a deadline and a planned reaction to missing it, and being offline is a normal state, not an error.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| 100% CPU, zero success | stale queue | deadline check, bounded queue |
| Shedding starts, load rises | clients retry rejections | Retry-After, retry budget, a distinct "overloaded, do not retry" code |
| Oscillation | control loop faster than its signal | smooth, hysteresis |
| Autoscaler scales *in* during overload | shed requests cost little CPU | scale on offered load, not served CPU |
| Out of memory instead of rejecting | in-flight bytes unbounded | limit on bytes too |
| Health checks shed, node removed | same queue as traffic | exempt probes |

## What to monitor

Offered, admitted, shed (by class) and good requests as four separate series; queue wait p50 and p99; current adaptive limit; concurrency; time at each degradation level; result of the last load test to 2x capacity: did goodput stay flat?
