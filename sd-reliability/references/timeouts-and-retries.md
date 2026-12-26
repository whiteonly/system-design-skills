# Timeouts, deadlines, retries and hedging

## Timeouts

A call without a timeout lets the slowest dependency decide how many free threads you have. At 100 rps to a dependency that hangs, a 200-thread server is exhausted in 2 seconds, and then endpoints that never touch that dependency fail too.

### Which timeouts exist

| Timeout | Covers | Typical in a data centre |
|---|---|---|
| Pool acquire | waiting for a free connection | 50-100 ms; often forgotten, often infinite |
| DNS | name lookup | 1-2 s, cache results |
| Connect | TCP and TLS handshake | 200 ms to 1 s in region; 3 s across the internet |
| Read (idle) | gap between bytes | not enough alone: one byte every 9 s passes a 10 s read timeout forever |
| Total (deadline) | the whole operation with retries | the one that must exist |
| Server side | statement, transaction, handler | slightly above the client's |

A lost SYN is resent after 1 s, then 2 s more. A connect timeout under 1 s never benefits from the kernel's resend (fine, if you try another host yourself), while 3.5 s covers sends at 0, 1 and 3 s. Leaving it to Linux means roughly 127 s with six SYN retries at classic doubling.

**Library defaults to distrust** (check versions): Go's `http.Client` and Python `requests` have no total timeout; the `timeout=` of `requests` is connect plus idle read, not total; PostgreSQL `statement_timeout` is 0 (off); JDBC socket timeouts are commonly 0; Envoy's route timeout is 15 s.

### Choosing the value

1. Take the dependency's latency histogram under *normal peak*, not the average.
2. Pick the false-timeout rate you accept. At p99.9, one healthy call in a thousand is cut. If p99.9 = 120 ms, set 150-200 ms.
3. Check against the caller's remaining time. If the user waits 1 s, no single call gets 5 s.
4. Check capacity: `concurrency = rate × timeout` when everything hangs. 100 rps × 0.2 s = 20 threads held, survivable; × 30 s = 3,000, not.
5. If p50 is 5 ms and p99.9 is 3 s, no value is good. Split the slow operation out, or fix the tail.

Revisit it: timeouts set at launch rot as data grows. DoorDash wrote up [enforcing timeouts as a methodology](https://doordash.engineering/2018/12/21/enforce-timeout-a-doordash-reliability-methodology/).

### Deadline propagation

Independent timeouts per hop cause wasted work: the user left after 1 s, but layer 4 still runs. Send the *remaining time* and subtract at each hop.

```
edge: budget 1000 ms -> A
A: spent 100, keeps 50 in reserve -> B with 850 ms
B: spent 300, keeps 50 -> DB with statement_timeout = 500 ms
```

- Pass a duration, not a wall-clock instant, unless clocks are trusted. gRPC sends `grpc-timeout` as a duration and carries it on through contexts; plain HTTP clients do not.
- Before starting work, and after leaving any queue, check: if the remaining time is less than the expected service time, fail now.
- Propagate cancellation so databases stop too. A cancelled HTTP request does not stop a running SQL statement by default.
- Timeouts should shrink going inwards. An outer 1 s with an inner 2 s means the inner one never fires and its cleanup never runs.

A timeout means **unknown**, not failed. The write may have happened. This is why retries need [idempotency](idempotency.md).

### When a connection timeout is not the server

If SYNs are dropped only for clients behind NAT, look at kernel settings. In [eBay's case (2018)](https://www.ebayinc.com/stories/blogs/tech/a-vip-connection-timeout-issue-caused-by-snat-and-tcp-tw-recycle/) a logging service behind a balancer with source NAT had occasional connect timeouts: the SYN was sent several times and ignored. The team first suspected a full SYN queue. The counter in `netstat -s` for passive connections rejected because of the time stamp gave the answer: with `tcp_tw_recycle` on, packets from different clients behind one address look old if their timestamps are lower than the last one seen within 60 s. Turning the setting off fixed it. The lesson that outlives the setting: read the kernel's drop counters before tuning timeouts. Source correction: the article says the option went in Linux 4.1; it was removed in 4.12.

Other candidates: full accept queue, SNAT port exhaustion, full conntrack table, or pooled connections closed by an idle load balancer (keep the client idle timeout under the balancer's).

## Retries

Retry only if all hold: the failure is likely transient, repeating is safe, and there is time and budget left.

### Which web request errors to retry

| Result | Retry? | Note |
|---|---|---|
| Connection refused, DNS failure | yes, other host | never reached the server |
| Reset or timeout after sending | only if idempotent | outcome unknown |
| 408, 425 | yes | 425: resend after the handshake completes |
| 409 | depends | version conflict: re-read first; "in progress": wait |
| 429 | yes, after `Retry-After` | it is a quota, so spread out |
| 400, 401, 403, 404, 422 | no | 401: refresh the token once |
| 500 | maybe, once | often a deterministic bug |
| 502, 503, 504 | yes with backoff | honour `Retry-After` |
| 501, 505 | no | permanent |

gRPC: retry `UNAVAILABLE`; `RESOURCE_EXHAUSTED` only with server pushback; `DEADLINE_EXCEEDED` rarely (your time is gone); never `INVALID_ARGUMENT` or `FAILED_PRECONDITION`.

Source correction: "never retry 4xx, retry 5xx carefully" is a fair first approximation, but 408, 425 and 429 are retryable and 501/505 are not. Better still, let the server say so explicitly in the error body.

Users pressing refresh are a retry layer you cannot configure. Show progress, disable the button, and return a clear "we are working on it" with a status link.

### Backoff strategies

| Strategy | Delay before retry n (from 0) | Use |
|---|---|---|
| Immediate | 0 | once, for a stale pooled connection |
| Fixed | b | polling only |
| Linear | b(n+1) | few clients |
| Linear + jitter | random around linear | same, larger fleet |
| Exponential | min(cap, b·2ⁿ) | synchronised waves: avoid |
| Exponential, full jitter | random(0, min(cap, b·2ⁿ)) | **default** |
| Exponential, equal jitter | half fixed, half random | when some minimum wait is needed |
| Decorrelated jitter | min(cap, random(b, 3·previous)) | long retry loops |

Jitter is not cosmetic. If 10,000 clients fail together and wait exactly 1 s, they arrive together again. Full jitter over 1 s makes that about 10 per millisecond. Apply jitter to every periodic thing: cache TTLs, cron, token refresh, reconnects.

**Backoff does not cap load.** It delays a client's retries. With new requests arriving all the time (an open system), retries of earlier requests soon overlap with new ones and the long-run load is still `rate × attempts`. Only a cap on attempts plus a *budget* limits the total. Source correction: one source credits exponential backoff alone with a large cut in load; that holds only for a fixed set of clients that wait for each other's results.

### Amplification and budgets

If each layer makes up to 3 attempts, a failure under three layers gets `3³ = 27` calls per user request. Expected attempts with failure rate p and n attempts: `(1 - pⁿ)/(1 - p)`; for n = 3 that is 1.11 at 10%, 1.75 at 50%, 3 at 100%. Traffic is multiplied precisely when the target is weakest.

- **Retry in one layer only**, normally the one nearest the failure that has a different host to try. Others pass the error up marked "already retried".
- **Budget**: retries may be at most, say, 10% of requests. The worst case over three layers is then `1.1³ = 1.33`, not 27.

```python
import random, time

class RetryBudget:
    """Token bucket: each first attempt earns `ratio`, each retry spends 1."""
    def __init__(self, ratio=0.1, cap=100.0):
        self.ratio, self.cap, self.tokens = ratio, cap, cap
    def on_request(self):
        self.tokens = min(self.cap, self.tokens + self.ratio)
    def try_spend(self):
        if self.tokens < 1: return False
        self.tokens -= 1
        return True

class Retryable(Exception):
    def __init__(self, retry_after=0.0): self.retry_after = retry_after

def call(fn, budget, deadline, attempts=3, base=0.05, cap=2.0,
         now=time.monotonic, sleep=time.sleep):
    budget.on_request()
    for n in range(attempts):
        try:
            return fn(timeout=max(0.0, deadline - now()))
        except Retryable as e:
            wait = max(e.retry_after, random.uniform(0, min(cap, base * 2 ** n)))
            if n + 1 == attempts or now() + wait >= deadline or not budget.try_spend():
                raise
            sleep(wait)
```

Keep one budget per dependency and add a lock in real use. Existing implementations:
- Envoy: a configured `retry_budget` defaults to 20% of active requests with at least 3 concurrent allowed; without one, `max_retries` (3 concurrent per cluster) applies.
- gRPC service config: `retryThrottling` with `maxTokens` and `tokenRatio`; retries stop when tokens fall to half.
- AWS SDKs, standard mode: 3 attempts, full jitter, 500-token quota. The [current docs](https://docs.aws.amazon.com/sdkref/latest/guide/feature-retry-behavior.html) (read December 2026) describe 2026 values of 50 ms base for transient errors and 1 s for throttling, costing 14 or 5 tokens per retry, behind the `AWS_NEW_RETRIES_2026=true` opt-in. Check which behaviour your version has.

```yaml
# Envoy route
timeout: 0.6s
retry_policy:
  retry_on: connect-failure,refused-stream,reset-before-request,retriable-status-codes
  retriable_status_codes: [503]
  num_retries: 1
  per_try_timeout: 0.25s
  retry_host_predicate:        # do not pick the same host again
  - name: envoy.retry_host_predicates.previous_hosts
    typed_config:
      "@type": type.googleapis.com/envoy.extensions.retry.host.previous_hosts.v3.PreviousHostsPredicate
```

A mesh that retries by default, plus an SDK that does, plus application code is the usual way to three hidden layers. Inventory them.

### Retries in queues

Give each message a delivery count, delay with backoff (delay queues, not a sleeping consumer that blocks its partition), and a dead-letter queue after N. Alert on arrivals there and have a replay tool. Distinguish poison (always fails, goes there quickly) from outage (everything fails: pause consumption, do not dead-letter a million good messages). See sd-messaging-events.

## Hedged requests

For tail latency on idempotent reads: if there is no answer after about p95, send a second request to another replica, take the first reply, cancel the other. Extra load is about 5%. Worth it where fan-out multiplies the tail: with 100 parallel calls each slow 1% of the time, `1 - 0.99¹⁰⁰` = 63% of requests hit at least one slow call.

Put it under the same budget and switch it off under overload, or it becomes a load doubler: when all replicas slow down, every request passes the p95 mark.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Load on a dependency triples as it fails | attempts multiply | budget; one retry layer |
| Outage persists after the fault is fixed | retry storm | [metastable failure](cascading-and-metastable-failure.md) |
| Duplicate orders | retry after timeout | idempotency key |
| Server busy, no successes | working on expired requests | deadline check after queue |
| Spikes at exact intervals | no jitter | full jitter |
| p99 equals the timeout | masked slowness | alert when timeouts exceed the planned false rate |

## What to monitor

Attempts per logical request by layer (should be 1.0x); retry success rate (under ~20%, retries are nearly pure load); budget exhaustion; timeouts per dependency and which kind; work completed after its deadline; hedge rate and win rate.
