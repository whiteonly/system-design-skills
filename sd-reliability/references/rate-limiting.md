# Rate limiting

## Decide before choosing an algorithm

1. **Why?** Fairness among tenants, protecting a resource, abuse, cost, or a paid plan. Each wants another key and another failure policy.
2. **Key?** API key or account first; user; IP last. Many people share one IP behind carrier NAT, and one attacker owns many. For IPv6, limit by /64 or a shorter prefix, since one customer controls at least a whole /64.
3. **Unit?** Requests, or cost. If one query costs 1,000 times another, count cost: estimate up front, settle afterwards.
4. **Burst?** Say it explicitly: "100/s sustained, 200 burst".
5. **Over the limit?** Reject, delay, degrade, or only log.
6. **Limiter down?** Open (availability) or closed (abuse, money).
7. **How exact?** 5% error is fine for protection. Billing needs a ledger, not a limiter.

**Throttling is not limiting.** Slowing requests down keeps each one open, so an abuser can fill your memory and connections with waiting work. Delay only callers you trust, and cap the number waiting.

A rate limit does not bound concurrency. 10 rps of 30-second requests is 300 in flight. Expensive endpoints need a concurrency limit too.

## Algorithms

| Algorithm | State per key | Burst | Accuracy | Use |
|---|---|---|---|---|
| Fixed window | 1 counter | up to 2x at the boundary | poor | daily quotas |
| Sliding log | 1 timestamp per request | exact | exact | low limits, e.g. 5 logins/min |
| Sliding window counter | 2 counters | smooth | approximate, good | **high-volume default** |
| Token bucket | tokens + time | configurable | exact by its own definition | **API default**, variable cost |
| Leaky bucket (queue) | queue | none: output is even | exact | shaping calls to a fragile downstream |
| GCRA | 1 timestamp | configurable | same as token bucket | compact, Redis |
| Concurrency | set of leases | n/a | needs expiry | slow endpoints |

### Reading sample code critically

The first five algorithms are described in a [2024 article](https://blog.algomaster.io/p/rate-limiting-algorithms-explained-with-code) with short classes in [Java](https://github.com/ashishps1/awesome-system-design-resources/tree/main/implementations/java/rate_limiting) and [Python](https://github.com/ashishps1/awesome-system-design-resources/tree/main/implementations/python/rate_limiting). Fine for learning the idea; do not ship them. From reading the code (December 2026, not run):

| Where | Problem | Effect |
|---|---|---|
| Java `LeakyBucket` | Whole leaked items are computed with a cast to `int`, but the timestamp moves to now on *every* call, so the fraction is thrown away | At 1 leak/s and a call every 100 ms nothing ever leaks. Once full, it refuses everybody for as long as they keep calling |
| Python `LeakyBucket` | Moves the timestamp only when something leaked, yet still drops the remainder | At 1 leak/s and a call every 0.7 s, one item leaves per 1.4 s: 71% of the promised rate |
| Both `LeakyBucket` | Nothing is queued for later; accepted requests proceed at once | It is a meter, so output is *not* smoothed, unlike the article's description |
| Both `SlidingWindowCounter` | The last active window becomes "previous" however long ago it was | After an idle hour, an old full window still counts. In Java the first request is refused. If two or more windows have passed, set previous to 0 |
| Java windows and log | Time is cut to whole seconds | A window can be almost 1 s short; for a 1 s window, two full quotas can pass milliseconds apart |
| Java window counters | A new window starts at the first request after expiry, not on a clock boundary | Two instances disagree on the window; Python aligns to the clock |
| All Python classes | No lock around read, compare, write | Threads can exceed the limit. The Java methods are `synchronized` |
| All | Wall clock, not a monotonic one | A clock set back drains the token bucket, below zero if the step is large; a jump forward fills it |
| All | One object is one key, in one process | You need a map per client. Without eviction it grows with every new address, which an attacker controls |
| Python files | The demo runs at import, with `sleep(60)` in the window versions | Importing the class blocks for about a minute |

The remainder fix: advance the timestamp by `leaked / rate`, not to now. Or keep a fractional level, as in the token bucket below, or use GCRA, which has no such rounding.

### Fixed window
`count[key, floor(now/W)] += 1`. With 100/min a client can send 100 at 0:59 and 100 at 1:00: 200 in about a second. Everyone's window also resets at the same instant, which synchronises clients; offset windows by a hash of the key.

### Sliding log
Keep a timestamp per accepted request, drop those older than W, count. Exact but heavy: 1M keys × 100 entries × ~100 bytes in a Redis sorted set is about 10 GB. Decide whether rejected requests count: if they do, a client that keeps hammering stays blocked.

### Sliding window counter
Weight the previous window by the part still in view:

`estimate = previous × (1 - elapsed/W) + current`

Limit 100/min, 15 s into the minute, previous 84, current 36: `84 × 0.75 + 36 = 99`, so one more is allowed. Check `estimate + 1 <= limit`. Testing `estimate < limit` lets 99.5 through and ends at 100.5. It assumes the previous window's traffic was even. [Cloudflare (2017)](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/) checked this on 400 million requests from 270,000 sources: 0.003% were decided wrongly, and the estimated rate was off by 6% on average. Three sources slightly over the limit (by less than 15%) got through; none under the limit was blocked. It costs one atomic increment and one read, which is why they preferred it to a leaky bucket under attack traffic. Memory for 1M keys: two counters at ~100 bytes each, about 200 MB. More, smaller sub-windows trade memory for accuracy. [Figma's alternative](https://medium.com/figma-design/an-alternative-approach-to-rate-limiting-f8a06cf7c94c) is another write-up to compare.

### Token bucket
A bucket of capacity B refills at rate R. Take the cost or be refused. Refill lazily:

`tokens = min(B, tokens + (now - last) × R)`

Over any period t the client gets at most `B + R·t`. B = 200, R = 100/s: up to 300 in the first second, then 100/s. Costs above 1 are natural.

Choose B and R separately, because they answer different complaints. With B = 5 and R = 1 per hour, five quick calls are followed by an hour's wait for the sixth: fine for password attempts, hostile for an API ([strategies compared, 2025](https://newsletter.systemdesign.one/p/rate-limiting)). B sets how forgiving the start is, R how long the punishment lasts.

Source correction: buckets are sometimes described as refreshed after a fixed period. Refilling all at once gives a fixed window with its boundary problem; the point of a token bucket is continuous refill.

### Leaky bucket
Requests join a bounded FIFO and leave at a constant rate; arrivals to a full queue are refused. Source correction: the *leak* is the steady outflow, not the refusal. It adds waiting time, so it fits background work and outbound calls to a partner that allows 10 rps. The "meter" form without a queue is equivalent to a token bucket. [Uber's Go limiter](https://github.com/uber-go/ratelimit/blob/master/ratelimit.go) has this shape: callers block until the next slot rather than being refused. By default up to 10 unused slots are saved from idle time, so a short burst passes; `WithoutSlack` turns that off. It lives in one process, so N instances give N times the rate.

### GCRA
Store only the theoretical arrival time (TAT). `T = 1/R` is the spacing; a full bucket is worth `T × B` of time.

```python
def gcra(store, key, now, rate, burst, cost=1):
    """Returns (allowed, retry_after_seconds, remaining)."""
    T = 1.0 / rate
    window = T * burst                       # full bucket expressed as time
    tat = max(store.get(key, now), now)
    new_tat = tat + T * cost
    wait = new_tat - window - now
    if wait > 1e-9:
        return False, wait, max(0, int((window - (tat - now)) / T + 1e-6))
    store[key] = new_tat                     # expire after new_tat - now
    return True, 0.0, int((window - (new_tat - now)) / T + 1e-6)
```

An exact `Retry-After` falls out for free. A cost over `burst` can never pass: refuse it as a client error, not a 429.

### Concurrency
Increment on start, decrement on end; crashed holders leak. In Redis, use a sorted set of request ids scored by expiry, and purge expired ones on each acquire.

## Distributed implementation

### The race
Read, compare, write from two servers: both see 99, both write 100, 101 requests pass. The overshoot is as large as the number of parallel requests. A lock around it works and becomes the bottleneck. Do the update atomically where the counter lives.

Fixed window with an atomic increment:
```lua
-- KEYS[1] counter   ARGV: window seconds, limit
local n = redis.call('INCR', KEYS[1])
if n == 1 then redis.call('EXPIRE', KEYS[1], ARGV[1]) end
return n <= tonumber(ARGV[2]) and 1 or 0
```
Sent as two separate commands, a crash in between leaves a key without expiry and the client blocked forever. That is why it is a script.

Token bucket:
```lua
-- KEYS[1] bucket   ARGV: rate per second, capacity, cost
local rate, cap, cost = tonumber(ARGV[1]), tonumber(ARGV[2]), tonumber(ARGV[3])
local t = redis.call('TIME')                       -- one clock for all callers
local now = tonumber(t[1]) + tonumber(t[2]) / 1e6
local h = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
local tokens = tonumber(h[1]) or cap
local ts = tonumber(h[2]) or now
tokens = math.min(cap, tokens + math.max(0, now - ts) * rate)
local ok = tokens >= cost
if ok then tokens = tokens - cost end
redis.call('HSET', KEYS[1], 'tokens', tostring(tokens), 'ts', string.format('%.6f', now))
redis.call('EXPIRE', KEYS[1], math.ceil(cap / rate) + 1)
local wait_ms = ok and 0 or math.ceil((cost - tokens) / rate * 1000)
return { ok and 1 or 0, math.floor(tokens), wait_ms }
```
Notes: numbers returned from Lua to Redis are cut to integers, hence milliseconds. Writing after `TIME` needs effect replication, the default from Redis 5 and the only mode from 7. In Redis Cluster a script's keys must share a slot, so tiered limits need a hash tag: `{acct42}:min`, `{acct42}:day`.

Source correction: "set-then-get" is the right instinct, but what makes it safe is a single atomic increment that returns the new value. A separate SET and GET would race just as badly.

### Architectures

| Design | Added latency | Error | Fits |
|---|---|---|---|
| Local only, limit/N each | none | wrong with uneven balancing; N changes | protecting this server |
| Sticky by key | none | exact while stable | loses state on failover, uneven load |
| Central store per request | 0.5-2 ms | exact | to roughly 100k/s per Redis shard; benchmark yours |
| Local with periodic sync | none | overshoot up to `arrival rate × sync interval` | very high volume |
| Token leases | rare calls | up to outstanding leases | very high volume, near exact |

**Leases**: each node takes a batch and spends it locally. With 20 nodes each holding up to 50 of a 10,000/s limit, stranded tokens are at most 1,000, or 10%. Shrink the batches near the limit.

**Hybrid that works well**: a loose local limit in every proxy as the first wall, an exact global one behind it, and the "blocked until" decision cached locally, so an abuser costs no central calls. Cloudflare (2017, above) works this way: counters stay inside one point of presence, increments are asynchronous, and the request path only checks a "blocked until" flag cached in the server's memory. That works because anycast normally keeps one client on one site. Envoy supports both local and global rate limit filters.

**Decide off the request path.** [Grab's quota service (undated)](https://engineering.grab.com/quotas-service) replaced a design with a Redis call per event, which had become the bottleneck. Services emit usage to Kafka, aggregators write to Redis every 50 ms, and decisions return through Kafka to an in-memory cache in each client. Peak 200,000 events/s on 12 `c5.2xlarge` at about 20% CPU. The price: enforcement lags by up to 200 ms, so overshoot is up to 200 ms of traffic. Good for quotas between internal services, wrong for login limits or money.

**Hot key**: one tenant at 200k/s overloads one shard. Use the local decision cache first, or split the key into k sub-counters with limit/k each.

**Multi-region**: do not synchronise per request (50-150 ms). Give each region a share based on recent traffic and rebalance every few seconds, or accept region-level limits and say so.

**Limiter failure**: 5-10 ms timeout, then fall to the local limit. Fully open removes protection when it is needed; closed makes Redis a hard dependency of every request.

**Without a global store**, one cheap layout is: DNS steers a client to one data centre, a shared cache there holds its counter, and a proxy such as twemproxy spreads keys by consistent hashing so that a resize moves few counters. This is a [2023 article on Stripe's limiter](https://newsletter.systemdesign.one/p/rate-limiter) suggesting a design, not describing Stripe's: its author says so. Its weak points are that a client reaching two sites gets two quotas, and that a counter moved by a resize starts from zero.

**Give the limiter its own off switch.** The same article lists, for Stripe: errors in the limiter let requests through, a "panic" switch disables it, and alerts watch it. A limiter is code in front of every request, so its bugs are outages.

Cases: [Yahoo Cloud Bouncer](https://yahooeng.tumblr.com/post/111288877956/cloud-bouncer-distributed-rate-limiting-at-yahoo), [Allegro](https://allegro.tech/2017/04/hermes-max-rate.html), [Stripe](https://stripe.com/blog/rate-limiters) (token buckets in Redis). The first two were not opened here.

## Telling the client

```
HTTP/1.1 429 Too Many Requests
Retry-After: 12
RateLimit-Policy: "burst";q=100;w=60
RateLimit: "burst";a=0;w=12
```

`Retry-After` is standard. The `RateLimit` fields are an IETF draft. Version 12 (November 2026) uses `a` for available quota and `w` for the window, and earlier drafts used other names, so check the [current text](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/). Many APIs use `X-RateLimit-*` with varying meanings of reset: seconds left or epoch time. Document yours.

Use 429 for "you exceeded your share" and 503 for "we are overloaded". Add 10-20% jitter to `Retry-After`, or all blocked clients return together. For login limits, do not reveal whether the account exists.

## Where to enforce

| Place | Knows | Good for |
|---|---|---|
| CDN/WAF | IP, path | floods |
| Gateway | API key, route | plans, fairness |
| Service | cost, tenant, object | business limits, concurrency |
| Client | own quota | being a good citizen towards third parties |

nginx, per IP at the edge:
```nginx
limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;
limit_req_status 429;
location /api/ { limit_req zone=api burst=20 nodelay; proxy_pass http://app; }
```
`rate=10r/s` is enforced as one per 100 ms. Without `burst`, two requests 50 ms apart lose one. With `burst=20` and no `nodelay`, the extras are queued for up to 2 s. Behind a proxy, set the real client address from a trusted header first; otherwise everybody is one IP, or anybody can forge theirs. The counter is per nginx host.

- **Limits at the origin behind a CDN** can block the CDN itself, since all requests come from its addresses. Exempt it or restore the client address first ([KeyCDN, 2023](https://www.keycdn.com/support/rate-limiting/)).
- **Apache's `mod_ratelimit` is a different thing**: it caps the *bandwidth* of each response in KiB/s, not requests per client.
- Source correction: such guides present per-IP limits as an answer to DDoS and credential stuffing. Both are usually spread over many addresses, each under the limit. Add limits per account and per target, and leave floods to the edge.

For outbound limits to a partner: one shared queue with a leaky bucket at ~80% of the quota, with priority so that interactive calls pass batch ones. Twilio's Ratequeue is this at scale: a queue per sender, released at the rate the carrier allows. Its failover is described in [chaos-engineering.md](chaos-engineering.md).

## Rolling out

1. Shadow mode: count and log what would be refused for a week or more.
2. Look at the top refused keys; talk to them or raise limits. Set limits from p99.9 of legitimate use plus headroom.
3. Enforce at 1%, then more, with a switch per key.
4. Store overrides per tenant as data, not code. Keep emergency tightening possible in seconds.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Office or mobile users blocked | IP key | key by account; higher IP limit |
| N times the quota gets through | per-node limits | global store or leases |
| Client blocked forever | TTL lost | script; alert on keys without TTL |
| Sharp traffic at :00 | window reset | sliding or offset windows |
| All API latency up | Redis limiter slow | short timeout, local fallback |
| Clock jump grants or blocks | app clocks | store's clock; clamp negative elapsed |

## What to monitor

Allowed and limited by key tier and route; share of traffic from the top 10 keys; limiter latency and fallback rate; tenants above 80% of quota; share of clients that respect Retry-After; overshoot against the intended global limit.
