# Connection management and churn

## Why connections matter

A proxy holds two sets of connections: downstream (clients to it) and upstream (it to backends). Every new upstream connection costs a TCP round trip, usually a TLS handshake, slow-start of the congestion window, and a file descriptor and port on both ends. **Churn** is opening and closing them faster than needed.

Steady state by Little's law: `connections = new connections/s x lifetime`, and in-use connections = `requests/s x latency` for HTTP/1.1. At 8,000 req/s and 25 ms, only 200 upstream connections are busy at once.

Without reuse, 8,000 req/s means 8,000 new connections/s. The side that closes first keeps the socket in TIME_WAIT for 60 s on Linux, so 480,000 sockets, against 28,232 default ephemeral ports per destination (IP, port). With 20 backends you have about 565,000 tuples and are at 85% of the limit; with 10 backends you fail. Reuse is the fix, not tuning TIME_WAIT.

## Where churn comes from

| Cause | Sign | Fix |
|---|---|---|
| Upstream keepalive off | opens/s ≈ requests/s | enable it (older Nginx needs three directives, see `proxy-config.md`) |
| Pools per worker, thread or event loop | pools x backends idle connections, low reuse | subsetting, fewer larger workers, shared pools |
| Pool too small for bursts | opens spike with each burst, then closes | larger idle cap, longer idle timeout |
| Round robin over many backends | each connection used rarely, then idles out | subsetting |
| Short max-requests per connection | steady closes | raise it; Nginx default is 1,000 (100 before 1.19.10) |
| Errors close HTTP/1.1 connections | churn rises during incidents | HTTP/2 upstream (reset a stream, not the connection), retry budgets |
| Autoscaling and deploys | sawtooth | staggered rollout, max age with jitter |

**The multiplication problem**: idle connections = proxies x event loops x backends x pool size. 100 proxies with 16 loops against 400 backends, one connection each, is 640,000 connections in total and 1,600 arriving at each backend, most idle. At 8,000 req/s and 25 ms, 200 would do. Netflix's [Curbing connection churn in Zuul](https://netflixtechblog.com/curbing-connection-churn-in-zuul-2feb273a3598#5e4d) covers this for an event-loop proxy, using subsetting per event loop and HTTP/2 to backends.

## Fixes in order

1. Turn on keepalive end to end and check the reuse ratio: `upstream requests / upstream connections opened`. Aim for hundreds.
2. Subset: each proxy or loop talks to a stable 10-50 backends (see `consistent-hashing-and-subsetting.md`).
3. Multiplex with HTTP/2 upstream where backends support it. Keep more than one connection per backend: a single one brings TCP head-of-line blocking and one kernel flow, and the server's `SETTINGS_MAX_CONCURRENT_STREAMS` (commonly 100-250) caps concurrency.
4. TLS session resumption for the connections you must still open.
5. Add a floor of warm connections before taking traffic.

## Idle timeouts must nest

The side that *sends* the next request must be the side that closes first. If a backend closes an idle connection just as the proxy reuses it, the proxy sees a reset and returns 502.

`client idle timeout < LB idle timeout < backend keepalive timeout`

For ALB with its 60 s default idle timeout, set the backend to 65-75 s. Node.js defaults to 5 s `keepAliveTimeout`, a common cause of sporadic 502s behind ALB (check your version). The proxy can safely retry when a *reused* connection resets before any response byte and the request is idempotent.

For long-idle TCP (databases, MQTT, WebSockets), the shortest NAT, firewall or LB timer on the path wins. Send keepalives below it: with NLB's 350 s default, 60-120 s is safe. Linux's default `tcp_keepalive_time` is 7,200 s, so OS keepalive does nothing useful until you change it.

## Long-lived and multiplexed connections

L4 balancing assigns at connect time only. After a deploy or scale-up, old connections stay put and new hosts sit idle.

- Set a maximum age with jitter: gRPC server `MAX_CONNECTION_AGE` 5-30 min plus `MAX_CONNECTION_AGE_GRACE`; Envoy `max_connection_duration`. gRPC adds ±10% jitter itself.
- Reconnect rate = `connections / age`. 300,000 WebSockets with a 30 min age reconnect at 167/s, which is harmless. The same 300,000 dropped at once by a proxy restart need backoff with full jitter: spread over 60 s it is 5,000/s.
- Size for the reconnect storm, not the steady state: handshakes, auth and subscription replay all arrive together.

## Connection pooling limits as protection

```yaml
# Envoy cluster circuit breaker: caps are per cluster, per Envoy, per priority
circuit_breakers:
  thresholds:
  - max_connections: 2000          # defaults are 1024 for these three
    max_pending_requests: 200      # a queue; keep it short
    max_requests: 4000             # HTTP/2 concurrency
    retry_budget:
      budget_percent: { value: 20 }
      min_retry_concurrency: 5
```

A short pending queue turns overload into fast 503s and keeps latency bounded. A long one adds `queue / service rate` seconds: 5,000 queued at 1,000 req/s is 5 s, past most client timeouts, so the backend works on requests nobody waits for. Broader overload control and rate limits belong to `sd-reliability`. Uber's [QALM](https://eng.uber.com/qalm/) and Netflix's [Zuul 2](https://medium.com/netflix-techblog/open-sourcing-zuul-2-82ea476cb2b3) are examples of load management at the proxy or service layer.

**Queue in the proxy, newest first (Dropbox Bandaid, [2018](https://dropbox.tech/infrastructure/meet-bandaid-the-dropbox-service-proxy)).** If a backend is slow, requests wait in the kernel accept queue. The client times out and closes, but the server only notices when it writes the response, so it does the work for nobody, and retries refill the queue. Bandaid accepts at once and queues in user space:
- LIFO order. Under normal load the queue is empty and order is irrelevant; under overload the oldest request is the one most likely to be abandoned.
- Requests older than a limit are failed without reaching a backend. They prefer this age limit to a length limit, because a long queue may be only a burst.
- A fixed worker pool sized to healthy hosts caps concurrency upstream. Oversizing it removes the protection.
- Several queues per upstream, each with priority, rate and concurrency limits, let critical and non-critical routes share hosts. Pure priority starves the low queue, so make fairness adjustable.

LIFO is unfair to the unlucky and wrong where order matters.

## Slow clients

A buffering L7 proxy frees the backend quickly: it takes a 200 KB response at LAN speed and feeds it to a phone over seconds. Turn buffering off only for streaming (SSE, chunked LLM output, long downloads). Limit header and body read times at the edge to stop slowloris: `client_header_timeout` in Nginx, `timeout http-request` in HAProxy, `request_headers_timeout` in Envoy (off by default).

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| `Cannot assign requested address` | ephemeral ports used up | reuse; more source IPs (HAProxy: list the server several times, each with its own `source`) |
| Backend's own balancer or NAT spreads badly | it hashes on source address and sees only one or two proxies | the same: several source IPs |
| Sporadic 502 at low traffic | backend idle timeout shorter than LB's | nest timeouts |
| Backends at FD limit, low req/s | pool multiplication | subsetting |
| Latency jumps when proxies scale out | every new proxy opens cold pools | prewarm; fewer, larger proxies |
| New pods idle after scale-up | long-lived connections | max age with jitter |
| Handshake CPU spike after an edge restart | reconnect storm | jittered backoff, connection-rate limit, resumption |

## Monitoring

Upstream connects/s and closes/s (with who closed), reuse ratio, pool hit rate, pending queue length and time, active versus idle connections per backend, TIME_WAIT count, TLS full versus resumed handshakes, resets on first write.
