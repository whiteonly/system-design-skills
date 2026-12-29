# Nginx, HAProxy and Envoy: architecture and configuration

The configs here were written from documentation and experience and **were not run**. Validate with `nginx -t`, `haproxy -c -f`, `envoy --mode validate` on the target version.

## Choosing a proxy

| | Nginx | HAProxy | Envoy |
|---|---|---|---|
| Strongest at | static files, caching, simple reverse proxy | L4/L7 balancing, precise control, observability per server | dynamic config, HTTP/2 and gRPC, mesh |
| Process model | master + single-threaded workers | one process, many threads | one process, worker threads |
| Dynamic backends | DNS `resolve` in open source since 1.27.3; API is commercial | runtime API, server templates, Data Plane API | xDS, native |
| Active health checks | commercial | yes | yes |
| Response cache | full disk cache | small in-memory cache | filter, check maturity |
| Config style | terse, order-sensitive | terse, explicit | verbose, meant to be generated |
| Pick when | web server plus proxy | a balancer you run by hand | a platform generates config |

Traefik and Caddy suit small setups that want automatic certificates and container discovery. Do not hand-write Envoy for five services; do not template Nginx reloads for pods that change every minute.

## Why Nginx became popular

Thread-per-connection servers spend memory and context switches on idle clients: 10,000 connections x 1 MB stacks is up to 10 GB of address space, plus scheduler load. Nginx uses an event loop per worker with `epoll`, so an idle connection costs only some kilobytes.

- **Master**: reads config, binds ports, starts workers, handles signals. On reload it starts new workers and lets old ones finish, which is why reload drops no requests.
- **Worker**: one per core, non-blocking, handles thousands of connections. One blocking call stalls all of them. Disk reads are the usual culprit: `aio threads` moves them to a pool.
- **Cache loader and manager** processes keep the disk cache index.

Capacity: `worker_processes x worker_connections`, and each proxied request uses two connections. 8 workers x 10,000 = 80,000 connections, so about 40,000 proxied clients at once. `worker_rlimit_nofile` must be above that per worker. This section is recalled: the often cited [NGINX architecture article](https://www.nginx.com/blog/inside-nginx-how-we-designed-for-performance-scale/) now redirects to an F5 product page (December 2026), so look for an archived copy.

A consequence for balancing: without a shared `zone`, every worker keeps its own counts, so `least_conn` and `max_fails` work on 1/N of the picture.

**Shared memory** joins the separate worker processes. The index of the disk cache (`keys_zone`), rate-limit counters (`limit_req_zone`) and upstream state (`zone`) live there, guarded by a lock. Limits therefore hold per machine but not across machines: 4 proxies with a limit of 100/s let 400/s through.

**"One million connections on one server"** is a common headline, also of [this explainer](https://newsletter.systemdesign.one/p/how-does-nginx-work) (2024), which gives no test conditions. It is plausible for *idle* connections and says little about traffic:
- Memory: at an assumed 10-50 KB per TLS connection including kernel buffers, 1 M need 10-50 GB.
- Limits: `worker_connections`, `worker_rlimit_nofile` and the kernel's file limits must all be raised; defaults stop far earlier.
- Proxying adds a second connection per active request and the port limit towards each backend.
- Work: if each client sends one request every 10 s, that is 100,000 requests/s, a different machine from the idle one.

*Source corrections:* the article says that the thread pool is shared between workers and takes over blocking or CPU-heavy tasks in general. Each worker process has its own threads (32 by default), and they are used only where configured, chiefly for file reads and writes with `aio threads`. TLS handshakes and compression run on the worker's event loop, so expensive ones delay every connection on that worker (recalled; check the current docs).

## Nginx

```nginx
worker_processes auto;
worker_rlimit_nofile 65536;
worker_shutdown_timeout 60s;
events { worker_connections 16384; }

http {
  resolver 10.0.0.2 valid=10s;

  log_format up '$remote_addr $request_id "$request" $status up=$upstream_addr '
                'ust=$upstream_status rt=$request_time urt=$upstream_response_time '
                'cache=$upstream_cache_status';
  access_log /var/log/nginx/access.log up;

  upstream app {
    zone app 256k;                       # share state between workers
    random two least_conn;               # P2C; use least_conn for a lone proxy
    server app.internal:8080 resolve max_fails=3 fail_timeout=10s;
    keepalive 64;                        # idle connections per worker
  }

  map $http_upgrade $conn_up { default upgrade; '' ''; }

  server {
    listen 443 ssl;
    http2 on;                            # directive form, 1.25.1+
    server_name example.com;
    ssl_certificate     /etc/tls/fullchain.pem;
    ssl_certificate_key /etc/tls/key.pem;
    client_max_body_size 10m;

    location / {
      proxy_pass http://app;
      proxy_http_version 1.1;            # default 1.0 before 1.29.7
      proxy_set_header Connection $conn_up;   # empty keeps upstream alive
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Host $host;
      proxy_set_header X-Forwarded-For $remote_addr;   # edge: overwrite
      proxy_set_header X-Forwarded-Proto $scheme;
      proxy_set_header X-Request-ID $request_id;
      proxy_connect_timeout 1s;          # default 60s
      proxy_read_timeout 15s;            # between reads, not total
      proxy_next_upstream error timeout http_502 http_503;
      proxy_next_upstream_tries 2;       # default 0 = unlimited
      proxy_next_upstream_timeout 5s;
    }
  }
}
```

Traps:
- **Keepalive**: before 1.29.7, upstream reuse needs all three of `keepalive`, HTTP/1.1 and an empty `Connection` header. From 1.29.7 the first two are defaults, but the documented default header is still `Connection close`, so keep setting it, and check reuse in practice.
- `proxy_pass http://name/` with a trailing URI rewrites the path; without one it passes unchanged.
- A hostname in `proxy_pass` or `server` without `resolve` is looked up once at start; the backend moves, Nginx does not.
- `max_fails=1 fail_timeout=10s` by default: one error removes a server for 10 s. A group with a single server is never marked down.
- `proxy_next_upstream` does not retry POST, PATCH or LOCK once sent, unless `non_idempotent` is set. Leave it off.
- `proxy_set_header` in a `location` drops all inherited ones.
- `ip_hash` uses only the first three octets of IPv4, so a whole /24 lands on one server. Behind a CDN or another balancer it hashes *that* proxy's address, and a few servers take everything. Set `real_ip` first, or hash a user or session ID with `hash ... consistent`.
- Now open source according to current docs: `sticky` and `drain` (1.29.6), `least_time` (1.31.0). `slow_start` and active checks remain commercial.

## HAProxy

```
global
    maxconn 100000
    stats socket /run/haproxy.sock mode 660 level admin expose-fd listeners

defaults
    mode http
    log global
    option httplog
    timeout connect 1s
    timeout client  30s
    timeout server  15s
    timeout http-request 5s          # slowloris guard
    timeout http-keep-alive 10s
    timeout queue 2s                 # wait for a slot, then 503
    timeout tunnel 1h                # WebSockets
    retries 2
    option redispatch                # last retry goes to another server
    retry-on conn-failure empty-response

frontend fe
    bind :443 ssl crt /etc/haproxy/certs alpn h2,http/1.1
    http-request del-header X-Forwarded-For
    option forwardfor
    unique-id-format %[uuid()]
    unique-id-header X-Request-ID
    acl is_static path_beg /static/
    use_backend cache if is_static
    default_backend app

backend app
    balance leastconn
    option httpchk
    http-check send meth GET uri /ready hdr Host app.internal
    http-check expect status 200
    default-server check inter 2s fall 3 rise 5 slowstart 30s maxconn 200 observe layer7 error-limit 20 on-error mark-down
    server a1 10.0.0.11:8080
    server a2 10.0.0.12:8080

backend cache
    balance uri
    hash-type consistent
    hash-balance-factor 125
    default-server check
    server c1 10.0.1.11:8080
    server c2 10.0.1.12:8080
```

- **Per-server `maxconn` plus queue** is HAProxy's signature feature. It holds excess requests in the proxy, so a server runs at its best concurrency, and any free server takes the next one. Set it from a load test: concurrency = throughput at the knee x latency. The author's [2008 guide](http://www.haproxy.org/download/1.2/doc/architecture.txt) works an example: 3,000 waiting connections, 3 servers limited to 4 each, 10 ms per request, so the last one waits 3,000 / 12 x 10 ms = 2.5 s, and no server is pushed past its limit when a peer dies.
- **Two companions to the queue** from the same guide. `option abortonclose` drops queued requests whose client has gone, so servers do not work for nobody. `minconn 4 maxconn 12` lets the per-server limit rise with the crowd, for apps where a few slow requests would otherwise hold every slot.
- `retry-on empty-response` can repeat a request that ran. Drop it, or restrict to idempotent methods with `http-request disable-l7-retry if METH_POST`.
- `balance random` draws two servers by default, i.e. P2C. Prefer it to `leastconn` when many HAProxy nodes share the backends.
- Drain from the runtime API: `echo "set server app/a1 state drain" | socat stdio /run/haproxy.sock`.
- `peers` replicates stick tables, not all runtime state.
- Read the termination code in logs before guessing. First letter: who ended it (C client, S server, s server timeout, c client timeout). Second: the phase (R request, Q queue, C connect, H headers, D data).

> Source correction: the linked HAProxy "architecture guide" covers version 1.2.18 (May 2008). The ideas quoted here hold. Its syntax and limits do not: it has no TLS, no runtime API and handles only the first request of a keepalive connection. Use the configuration manual of your version.

## Envoy

Path of a request: listener -> filter chain -> HTTP connection manager -> route -> cluster -> endpoint.

```yaml
static_resources:
  listeners:
  - name: ingress
    address: { socket_address: { address: 0.0.0.0, port_value: 8443 } }
    per_connection_buffer_limit_bytes: 32768
    filter_chains:
    - filters:
      - name: envoy.filters.network.http_connection_manager
        typed_config:
          "@type": type.googleapis.com/envoy.extensions.filters.network.http_connection_manager.v3.HttpConnectionManager
          stat_prefix: ingress
          use_remote_address: true          # edge: do not trust incoming XFF
          normalize_path: true
          merge_slashes: true
          request_headers_timeout: 5s       # off by default
          stream_idle_timeout: 300s         # default 5 min
          common_http_protocol_options:
            idle_timeout: 300s              # default 1 h
            headers_with_underscores_action: REJECT_REQUEST
          route_config:
            virtual_hosts:
            - name: app
              domains: ["*"]
              routes:
              - match: { prefix: "/" }
                route:
                  cluster: app
                  timeout: 10s              # default 15 s
                  retry_policy:
                    retry_on: connect-failure,refused-stream,unavailable,reset-before-request
                    num_retries: 2
                    per_try_timeout: 3s
                    retry_host_predicate:
                    - name: envoy.retry_host_predicates.previous_hosts
                      typed_config:
                        "@type": type.googleapis.com/envoy.extensions.retry.host.previous_hosts.v3.PreviousHostsPredicate
                    host_selection_retry_max_attempts: 3
          http_filters:
          - name: envoy.filters.http.router
            typed_config:
              "@type": type.googleapis.com/envoy.extensions.filters.http.router.v3.Router
  clusters:
  - name: app
    type: STRICT_DNS
    connect_timeout: 1s                     # default 5 s
    lb_policy: LEAST_REQUEST                # P2C with equal weights
    load_assignment:
      cluster_name: app
      endpoints:
      - lb_endpoints:
        - endpoint: { address: { socket_address: { address: app.internal, port_value: 8080 } } }
    health_checks:
    - timeout: 1s
      interval: 5s
      unhealthy_threshold: 3
      healthy_threshold: 2
      http_health_check: { path: /ready }
    outlier_detection: { consecutive_5xx: 5, base_ejection_time: 30s }
    circuit_breakers:
      thresholds: [{ max_connections: 2000, max_pending_requests: 200, max_requests: 4000 }]
```

Add a TLS `transport_socket` to the filter chain for a real 8443 listener.

- **Route timeout of 15 s** cuts streaming and long polls. Set `timeout: 0s` for them and rely on `stream_idle_timeout`.
- The 1,024 defaults for connections, pending and active requests are easy to hit at scale and show as `UO` flags.
- `STRICT_DNS` uses every returned address; `LOGICAL_DNS` uses one.
- **xDS**: LDS, RDS, CDS, EDS deliver listeners, routes, clusters, endpoints. Order matters: add clusters before routes that use them (ADS gives ordering). When the control plane dies, Envoy continues with its last config, but new Envoys cannot start useful work.
- Each worker thread holds its own pools, so upstream connections scale with `--concurrency`. In containers, set it to the CPU limit; the default is the host's hardware threads.

## Host tuning worth doing

```
net.core.somaxconn = 4096                      # accept queue, also set in the app
net.ipv4.tcp_max_syn_backlog = 8192
net.ipv4.ip_local_port_range = 10240 65535     # 55,296 ports
net.ipv4.tcp_tw_reuse = 1                      # outbound only
net.ipv4.tcp_keepalive_time = 120
fs.file-max = 2097152
```

`tcp_tw_recycle` broke clients behind NAT and was removed in Linux 4.12; delete it from old guides. Use `SO_REUSEPORT` so that each worker has its own accept queue; without it, load across workers is uneven.

## Changing config safely

1. Generate from one source, lint and validate in CI.
2. Route tests: a table of (host, path, headers) and the expected backend.
3. Canary on one node or zone, compare error and latency, then roll out in waves.
4. Limit delete size: refuse a push that removes more than, say, 20% of endpoints.
5. Keep one-command rollback, and make sure it does not depend on the proxy being up.

Regular expressions deserve special care: a backtracking pattern in a WAF or route rule can take all CPU on every node at once. Use linear-time engines (RE2, Rust regex) and test cost.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Memory rises after many reloads | old workers held by long connections | shutdown timeout; dynamic config |
| 502 "upstream sent too big header" | large cookies or tokens | raise `proxy_buffer_size`; shrink headers |
| 400/431 for some users | cookie growth past header limits | trim cookies |
| One CPU at 100%, others idle | one HTTP/2 connection or accept imbalance | more connections, `reuseport` |
| 5xx only on streaming routes | total timeout or buffering | per-route settings |
| Backends receive old endpoints | stuck control plane or DNS cache | alert on config age per node |

## Monitoring

Nginx: `stub_status` plus the log fields above (open source has few metrics, so logs are the source). HAProxy: Prometheus exporter and stats page; watch `qcur` (queue), `econ`, `wretr`, `wredis`. Envoy: `/stats/prometheus`; watch `upstream_rq_pending_overflow`, `upstream_cx_connect_fail`, `membership_healthy / membership_total`, `lb_healthy_panic`, and `update_rejected` for bad xDS pushes.
