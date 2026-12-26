# Connection management

A connection is a cache of expensive work: handshakes, authentication, a grown congestion window. Like any cache it needs a size, an eviction rule and a plan for stale entries.

## Why pool

A new TLS 1.3 connection costs 2 RTT before the first request goes out, plus CPU for the handshake, plus slow start. Within a zone that is about a millisecond and some CPU; across regions at 80 ms it is 160 ms on every call. Databases add more: PostgreSQL starts a process per connection.

Pooling also limits concurrency, which protects the server. A pool is a semaphore whose permits happen to be warm sockets.

## Sizing a pool

Little's law: `connections in use = request rate × time each holds a connection`.

- 2,000 requests/s to a dependency at 15 ms mean: 2,000 × 0.015 = **30** in use on average across the fleet.
- Size for the slow case. At a p99 of 60 ms sustained, 120.
- Over 10 instances that is 12 each. Set 15-20.

Then check the far side: `instances × pool size`, at **maximum autoscale and during a rolling deploy**, must fit under the server's limit. 100 pods × 20 = 2,000 connections will sink a PostgreSQL configured for 500. Put a multiplexer such as PgBouncer in between (`sd-databases`).

A bigger pool rarely fixes a slow dependency. It moves the queue from your process, where it is visible and can time out, into the database, where it adds contention.

| Setting | Purpose | Starting point |
|---|---|---|
| Max size | bound concurrency | from the arithmetic above |
| Min idle | absorb bursts without handshakes | 10-50% of max |
| Acquire timeout | fail fast when saturated | 50-500 ms, never infinite |
| Idle timeout | drop before the other side or a middlebox does | below every idle limit on the path |
| Max lifetime | pick up DNS changes, rebalance, recycle memory | 5-30 min with ±20% jitter |
| Validation | detect dead sockets | on borrow if idle for more than a second or so |

Without lifetime jitter, a fleet that started together reconnects together.

HTTP/2 changes the shape: one connection carries many streams, so think in streams per connection and keep 2-4 connections for loss isolation and to stay below the stream cap.

Watch language defaults. Go's `http.DefaultTransport` keeps only **2 idle connections per host**, so 50 concurrent calls to one host open and discard connections constantly:

```go
t := http.DefaultTransport.(*http.Transport).Clone()
t.MaxIdleConns = 200
t.MaxIdleConnsPerHost = 50
t.MaxConnsPerHost = 100              // 0 means unlimited
t.IdleConnTimeout = 50 * time.Second // server closes at 65 s
t.DialContext = (&net.Dialer{Timeout: 2 * time.Second, KeepAlive: 30 * time.Second}).DialContext
t.TLSHandshakeTimeout = 3 * time.Second
t.ResponseHeaderTimeout = 5 * time.Second
client := &http.Client{Transport: t, Timeout: 10 * time.Second}
// Read the body to EOF and close it, or the connection cannot be reused.
```

## The idle-close race

The most common cause of "random" resets and 502s:

1. The server decides an idle connection is too old and sends FIN.
2. At the same moment the client, which has not yet seen it, sends a request on that connection.
3. The server's kernel answers with RST. The client cannot tell whether the request ran.

**Rule: the side that sends requests must have the shorter idle timeout.** Timeouts grow as you move from client towards server:

```
client pool 50 s  <  load balancer idle 60 s  <  application keep-alive 65-75 s
```

Known trap: AWS ALB idles at 60 s by default, while Node's HTTP server has long defaulted to a 5 s keep-alive. Every quiet period then risks a 502.

```js
server.keepAliveTimeout = 65_000;
server.headersTimeout   = 66_000;   // above keepAliveTimeout, for older Node versions
```

Defaults change between versions, so check the docs of the version you run. Newer Node versions add a buffer that lets the agent close slightly before the server's advertised limit.

Because the race can only be made rare, clients should also retry **once, on a fresh connection**, when a *reused* connection fails before any response byte and the request is idempotent.

## Idle connections and middleboxes

NAT gateways, balancers and firewalls forget silent flows. AWS documents 350 s for its NAT gateways, and network load balancers use the same default; other platforms use anything from 4 minutes to an hour, and mobile carriers sometimes under a minute. Some send a reset when the next packet arrives; others drop it, and the caller hangs until its own timeout.

Options:

- **TCP keepalive** below the smallest limit: `TCP_KEEPIDLE=60`, `TCP_KEEPINTVL=10`, `TCP_KEEPCNT=3` finds a dead peer in about 90 s. It proves the kernel is alive, not the application, and stops at the first proxy.
- **Application pings** prove more. A WebSocket ping passes through a proxy that merely tunnels the connection, and the peer must answer it. An HTTP/2 PING covers one hop only. Servers may punish eager clients: gRPC answers too many pings with `GOAWAY` and `too_many_pings`, so align `keepalive_time` with the server's enforcement policy.
- **Do nothing and reconnect.** Fine for infrequent calls.

On mobile each ping wakes the radio. Send push notifications through the platform's channel rather than holding your own idle connection.

## Timeouts and deadlines

| Timeout | Protects against | Guide |
|---|---|---|
| Connect | dead host, dropped SYN | Same region 0.5-1 s; across regions just over 3 s, which allows for lost SYNs retried after 1 s |
| TLS handshake | overloaded peer | 2-3 s |
| Time to first byte | slow handler | p99.9 of the dependency plus margin |
| Between bytes | stalled stream | 10-30 s |
| Total | everything | the caller's remaining budget |

- A **read timeout is not a total timeout** in many libraries. A server that drips one byte per second never triggers it.
- Pass the remaining deadline downstream (gRPC does this). Otherwise services keep working for callers who left.
- Inner timeouts must be shorter than outer ones, including retries: 3 attempts × 2 s + backoff has to fit the caller's limit.
- After a timeout the outcome is **unknown**, not failed. Retry only what is idempotent. Retry policy and budgets are in `sd-reliability`.

## Graceful shutdown and draining

1. Fail the readiness check and keep serving. Balancers need time to notice: `interval × threshold`.
2. Wait that long. In Kubernetes a `preStop` sleep of 5-15 s covers endpoint propagation.
3. Stop accepting. Send `Connection: close` (HTTP/1.1) or `GOAWAY` (HTTP/2, HTTP/3).
4. Finish requests in flight, with a limit below the platform's kill timer (30 s default in Kubernetes).
5. Close.

Skipping step 2 gives a burst of connection errors on each deploy.

## Many long-lived connections

For chat, notifications or device fleets:

- **Memory:** 1 million connections × 20 KB (kernel, TLS, application buffers) = 20 GB. Your per-connection buffers are the largest part, so allocate them only when active.
- **Descriptors:** raise `LimitNOFILE` and `fs.nr_open`. Balancers and proxies need two per client.
- **Ports are not the limit on the server.** It uses one local port, and each client is a distinct 5-tuple. The proxy-to-backend leg is where 28,000-64,000 per address pair applies.
- **Reconnect storms:** a node with 200,000 clients dies and all return at once. At 5,000 handshakes/s of spare capacity that is 40 s of overload. Spread clients with full-jitter backoff, limit accept rate, and resume sessions rather than reload state.
- **WebSocket reconnects:** [RFC 6455](https://datatracker.ietf.org/doc/html/rfc6455) asks clients to wait a random time before even the *first* retry, suggesting 0-5 s, then to back off exponentially. For 200,000 clients that is still 40,000 per second, so widen the first interval to fit your handshake capacity: 200,000 / 5,000 = 40 s or more.
- **WebSocket close codes tell you who gave up.** 1000 normal, 1001 going away (deploy, or the user left the page), 1008 policy, 1009 message too big, 1011 server error. 1005 and 1006 are never sent: your own library reports 1006 when the connection vanished without a close frame, which points to a proxy, timeout or crash. 4000-4999 are yours; use one for "reconnect elsewhere" and one for "do not retry".
- **Close cleanly:** send Close, wait for the peer's Close, then let the **server** close TCP first. A bare socket close with unread data can become a reset that destroys data the other side had not read yet.
- **Deploys** disconnect everyone. Drain over minutes, asking clients in small groups to move.
- **Skew:** connections stick, so new nodes stay empty. Balance by least connections and use a maximum age.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| 502 or ECONNRESET after quiet periods | Idle-close race | Order timeouts, retry once |
| First call after lunch hangs for a minute | Middlebox dropped state silently | Keepalive under its limit, `TCP_USER_TIMEOUT` |
| Pool wait time rises while the dependency looks healthy | Leak, or a transaction held during a remote call | Trace borrow time, set leak detection |
| Handshake CPU high, TIME_WAIT high | No reuse: body unread, new client per request, low idle limit | Share the client, drain bodies |
| Traffic still goes to the old address after DNS change | Pool never re-resolves | Max lifetime |
| Thundering reconnect | Synchronised lifetimes or restart | Jitter |

## What to monitor

Pool in use, idle, waiting, and acquire time p99; new connections/s against requests/s (reuse ratio); connection age distribution; resets by peer; connections per backend; handshake CPU.

## Level 5

- "The Tail at Scale" (Dean and Barroso) on hedging, and the memcached paper linked in [tcp.md](tcp.md) on connection coalescing through a proxy.
- Source: HikariCP's design notes on pool sizing, Envoy's connection pool, Go's `net/http/transport.go`.
- Open problem: choosing concurrency limits automatically (see Netflix's concurrency-limits library and Envoy's adaptive concurrency filter).
