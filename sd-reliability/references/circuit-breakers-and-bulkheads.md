# Circuit breakers, bulkheads and fallbacks

## What each one is for

| Pattern | Protects | From |
|---|---|---|
| Timeout | one call | waiting forever |
| Bulkhead | your resources | one dependency taking them all |
| Circuit breaker | your latency, and the dependency's recovery | calls that will almost surely fail |
| Fallback | the user | seeing the failure |

The other resilience patterns have their own files: retry in [timeouts-and-retries.md](timeouts-and-retries.md), shedding and back pressure in [overload-control.md](overload-control.md), rate limits in [rate-limiting.md](rate-limiting.md), "let it crash" in [redundancy-and-failover.md](redundancy-and-failover.md).

Order from outside in: `fallback( retry( breaker( bulkhead( timeout( call )))))`. With the breaker inside the retry, each attempt is counted and an open breaker stops the loop at once; make "breaker open" non-retryable against the same target.

A gentle [introduction with diagrams (2021)](https://medium.com/geekculture/design-patterns-for-microservices-circuit-breaker-pattern-276249ffab33) shows the reason in numbers: 100 server threads, one slow dependency, and soon 98 of them wait for it while calls to healthy services queue.

If you can have only one, take timeout plus concurrency limit. A bulkhead limits damage from the first request; a breaker needs enough failures first.

## Circuit breaker

```
            failure rate over threshold
  CLOSED ------------------------------> OPEN
    ^                                     | cool-down passes
    | probes succeed                      v
    +------------- HALF-OPEN <------------+
                      | a probe fails -> OPEN (longer cool-down)
```

- **Closed**: calls pass, outcomes recorded in a window.
- **Open**: calls fail at once, no traffic sent.
- **Half-open**: a small number of probes pass, the rest still fail fast.

### Implementation

```python
import time
from collections import deque

class Open(Exception): pass

class Breaker:
    def __init__(self, window=10.0, min_calls=20, fail_rate=0.5, cooldown=5.0,
                 max_cooldown=60.0, probes=3, now=time.monotonic):
        self.window, self.min_calls, self.fail_rate = window, min_calls, fail_rate
        self.cooldown, self.max_cooldown, self.probes, self.now = cooldown, max_cooldown, probes, now
        self.state, self.calls = "closed", deque()
        self.gen = self.trips = self.inflight = self.ok = 0
        self.opened = 0.0

    def _to(self, state):
        self.state, self.gen = state, self.gen + 1
        self.inflight = self.ok = 0
        self.calls.clear()

    def _trip(self):
        self.trips += 1
        self.opened = self.now()
        self._to("open")

    def before(self):
        """Call first. Raises Open, or returns a ticket to pass to after()."""
        if self.state == "open":
            wait = min(self.max_cooldown, self.cooldown * 2 ** (self.trips - 1))
            if self.now() - self.opened < wait: raise Open()
            self._to("half")
        if self.state == "half":
            if self.inflight + self.ok >= self.probes: raise Open()
            self.inflight += 1
        return self.gen

    def after(self, ticket, failed):
        if ticket != self.gen: return            # late result from an earlier state
        if self.state == "half":
            self.inflight -= 1
            if failed: return self._trip()
            self.ok += 1
            if self.ok >= self.probes:
                self.trips = 0
                self._to("closed")
        else:
            t = self.now()
            self.calls.append((t, failed))
            while self.calls[0][0] < t - self.window: self.calls.popleft()
            n = len(self.calls)
            if n >= self.min_calls and sum(f for _, f in self.calls) / n >= self.fail_rate:
                self._trip()
```

Add a lock for threads and jitter on the cool-down. **What to probe with:** the code uses real calls. The alternative in the introduction above is a background ping while the breaker stays open. A ping risks no user request, but proves only that the ping works; a service whose database is down may still answer it. Use a ping to decide *when* to go half-open, and real calls to close. A probe whose caller dies must still call `after`, or half-open jams: use try/finally.

### Settings and why

| Setting | Start with | Reason |
|---|---|---|
| Measure | failure *rate* in a time window | a raw count trips on volume alone |
| Minimum calls | 20 or more | 1 failure of 2 is not evidence |
| Threshold | 50%; lower if the fallback is good | under ~20% you cut off a mostly working service |
| Slow calls | count over-threshold latency as failure | slow is worse than down: it holds threads |
| Cool-down | 5-30 s, growing, jittered | short ones probe constantly |
| Probes | 1-10 | enough to believe, too few to hurt |
| Counted errors | timeouts, 5xx, connection errors | *not* 4xx, or one bad client trips it for everybody |

[Fowler's description (2014)](https://martinfowler.com/bliki/CircuitBreaker.html) adds points that libraries often leave to you: different limits per error type (say 3 refused connections but 10 timeouts), a full queue or pool as a trip signal for asynchronous calls, a log line on every state change, and a manual trip and reset for operators.

Library defaults rarely fit. resilience4j's ([docs](https://resilience4j.readme.io/docs/circuitbreaker)) are a 100-call count window, 100 minimum calls, 50% failures, slow = 60 s, 60 s open, 10 half-open calls. At 1 rps the first decision takes 100 s, and a 60 s slow-call limit practically never catches slowness.

```yaml
resilience4j.circuitbreaker.instances.pricing:
  slidingWindowType: TIME_BASED
  slidingWindowSize: 10            # seconds
  minimumNumberOfCalls: 20
  failureRateThreshold: 50
  slowCallDurationThreshold: 300ms
  slowCallRateThreshold: 60
  waitDurationInOpenState: 10s
  permittedNumberOfCallsInHalfOpenState: 5
  ignoreExceptions: [com.example.ClientErrorException]
```

### Scope: the decision that matters most

- **Per host**: one sick instance is ejected, others serve. This is Envoy's *outlier detection* (defaults: 5 consecutive 5xx, checked every 10 s, ejected 30 s times the ejection count, at most 10% of hosts; check your version).
- **Per service**: fits one address, such as a third party.
- **Per shard or tenant**: with 1 of 10 shards down, a service-wide breaker sees 10% errors. It either never trips or cuts off nine healthy shards.
- **Per operation**: a broken search should not block a working lookup.

Envoy's *circuit breaker* is different: concurrency limits (1,024 connections, pending requests and requests, 3 concurrent retries per cluster by default). It is a bulkhead by another name. Both are per Envoy instance, so the fleet limit is that times the number of proxies.

[SoundCloud (undated)](https://developers.soundcloud.com/blog/lessons-in-resilience-at-SoundCloud) learnt both lessons at once. Its first breaker counted consecutive failures with no time limit, for the whole service, and sometimes took manual restarts to clear. The replacement (Finagle failure accrual) uses success rate over a moving time window *per instance*, with client-side balancing and a rule for which responses count as failures.

State is normally local to each process. With 500 processes each needing 20 calls, the fleet sends 10,000 failing calls before all are open, then 500 × 3 probes. Sharing state adds a dependency and lets one bad node open it for all. Prefer local, or per host in the sidecar.

[Heroku (2015)](https://blog.heroku.com/improved-production-stability-with-circuit-breakers) did share it, through Redis, for an API over 20+ services whose calls could hang for 28 s. It trips on a percentage over 60 s, because a raw count trips ten times as often at ten times the traffic. It ran in log-only mode first, and needed a lock so that several processes did not all announce the same change. Source correction: the post's sample sets `reenable_after: 600` beside a comment that says 30 seconds; copy neither.

### The arithmetic of misconfiguration

Breakers still cost time while open, because probes must wait for a timeout. For one worker serially touching H failing hosts, the extra work is about `H × probe_timeout / cooldown` of the capacity it has; divide by the number of threads sharing it:

- 40 hosts, 250 ms, 2 s: `10 / 2` = 500%, so the worker does nothing but probe.
- 40 hosts, 50 ms, 30 s: `2 / 30` = 6.7%.

[Shopify's worked example (2020)](https://shopify.engineering/circuit-breaker-misconfigured) has 42 Redis instances and 2 threads, and the same formula reproduces it:

- 250 ms probes, 2 s cool-down: `42 × 0.25 / 2 / 2` = 263% extra capacity needed.
- 50 ms probes, 30 s cool-down: `42 × 0.05 / 30 / 2` = 3.5%, reported as 4%.

Lessons:
- Give probes a shorter timeout than normal calls. 50 ms was safe there because 99% of Redis replies came faster.
- Lengthen the cool-down.
- Opening costs time as well: `instances × failure threshold × timeout` before all are open. With 40, 3 and 1 s, that is 120 s of one worker.
- Require several successes to close. At a 90% error rate one lucky probe closes the breaker 10% of the time; three in a row, 0.1%.
- Hystrix had neither a separate probe timeout nor a success threshold, so check that your library does.

### When not to use one

- No fallback, a single caller, and the timeout already bounds the damage.
- Calls to a queue that buffers: pausing consumption is simpler.
- Retry budgets and adaptive concurrency already handle partial failure smoothly. A breaker is a step function: at 50% failures it turns the good half into failures too. Client-side throttling ([overload-control.md](overload-control.md)) degrades in proportion.
- A breaker around the only database just changes the error message, though it may help the database recover.

## Bulkheads

Partition resources so that filling one leaves the others. Named for ship compartments. An [early description (2009)](https://skife.org/architecture/fault-tolerance/2009/12/31/bulkheads.html) cuts the system into vertical slices and names the price: 25 slices with 2 log servers each is 50 servers where the load needs a few, and every slice must carry its own headroom for bursts. The few services that span all slices can still sink them all, so they deserve the most careful changes and clients that survive without them.

| Level | Partition by | Cost |
|---|---|---|
| Semaphore | concurrent calls per dependency | nearly free; relies on the call having its own timeout |
| Thread pool | threads per dependency | context switches, queueing; can abandon stuck calls |
| Connection pool | per workload: interactive, batch | idle connections |
| Pool of servers | per route class or customer tier | utilisation |
| Cell | whole stack | highest, strongest |

[Netflix described](https://medium.com/netflix-techblog/fault-tolerance-in-a-high-volume-distributed-system-91ab4faae74a) combining timeouts, separate thread pools, semaphores and breakers. That line of work became Hystrix, in maintenance mode since 2018. Use resilience4j, Polly, Failsafe or the mesh today.

**Sizing with Little's law**: `concurrency = rate × latency`. 200 rps at 100 ms needs 20; add headroom and set 30. If latency goes to 1 s, demand is 200, the limit holds at 30, and the excess is rejected at once instead of holding the server's threads. No single dependency should be able to take more than a quarter to a third of them.

Queue in front of a bulkhead: none or very short. A long queue only adds waiting to what will time out.

In async runtimes threads do not run out; memory, sockets and downstream do. You need semaphores even more, because nothing else stops you at 50,000 pending calls. Virtual threads (Java 21+) have the same trap: removing the thread pool also removes an accidental concurrency limit.

## Fallbacks

In rough order of preference: cached value (marked stale), simpler computation (popular items, not personal ones), default, omit the section, accept and queue, clear error.

- A fallback must not depend on what just failed, nor on something that cannot take the full load. Falling back from cache to database is the classic way to kill the database.
- Exercise it constantly. Code that runs only in emergencies is broken in emergencies. Route a share of traffic through it, or refresh defaults continuously.
- Never hide wrong data where correctness counts: balances, permissions, stock at checkout.
- Count fallbacks as degraded in the SLI, or an outage can go unseen for days.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Breaker flaps | short cool-down, few probes | grow the cool-down |
| Recovers then falls again | full traffic to a cold service | ramp over 30-60 s after closing |
| Never opens in an outage | slow calls not counted; volume under minimum | slow threshold; time window |
| Opens for everyone from one customer | 4xx counted, wrong scope | classify errors; per tenant |
| Tests pass, production does not | configuration never exercised | inject latency in staging, then production |

## Real cases to open

Heroku, SoundCloud, Shopify and Fowler are described above. Not opened here: [Zendesk](https://medium.com/zendesk-engineering/the-joys-of-circuit-breaking-ee6584acd687), [Trivago's Protector for time series databases](http://tech.trivago.com/2016/02/23/protector/), [Traveloka](https://medium.com/traveloka-engineering/circuit-breakers-dont-let-your-dependencies-bring-you-down-5ba1c5cf1eec).

## What to monitor

State per dependency and time in open; transitions per hour; rejected calls against failed ones; bulkhead saturation and rejections; fallback rate; share of hosts ejected. Page on user impact, not on the breaker opening.
