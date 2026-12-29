---
name: sd-traffic-management
description: "Design, configure and debug how requests reach servers: L4/L7 load balancing and algorithms, health checks, sticky sessions, draining, Nginx/HAProxy/Envoy, forward and reverse proxies, active-active/passive pairs, global routing (GeoDNS, anycast) and CDNs. Use for asks like one server is hot, 502s during deploys, survive losing a region, site is slow overseas, users see old files, origin overloaded, which load balancer. For DNS record mechanics use sd-networking; Redis or app caches, sd-caching; API gateways, sd-api-design; rate limiting, sd-reliability."
---

# Traffic management

Everything between a client and the server that does the work: which site, which proxy, which backend, over which connection, and whether a cache can answer first.

## How to work a problem here

First decide which kind of request you have.

**Design** ("how should we balance / serve globally"):

1. **Describe the traffic.** Peak requests/s, response size, protocol (HTTP/1.1, HTTP/2 or gRPC, WebSocket, raw TCP/UDP), connection lifetime, spread of request cost, where users are. Protocol and cost spread decide more than volume does. If numbers are missing, assume, say so, and continue.
2. **Ask what a wrong backend costs.** Nothing (stateless), a cache miss (affinity helps), or an error (state lives there). This settles stickiness and hashing.
3. **State the failure targets.** Lose a host, a zone, a region: how many seconds, how many errors? Then size for N-1: with N active units, each stays below (N-1)/N.
4. **Start with the fewest layers.** One managed L7 balancer plus a CDN for public content serves most systems. Add an L4 tier, a mesh or a global layer only for a requirement you can name.
5. **Choose discovery, health and drain before the algorithm.** They cause more incidents than selection does.
6. **Do the arithmetic**: connections, handshakes, bandwidth, origin load at the expected miss rate, detection window x traffic.
7. **Walk the failures**: backend dies, backend slow, backend fails fast, balancer dies, bad config pushed, cache emptied, region lost.
8. **Say what to monitor** and what would change the design.

**Debugging** ("why 502 / uneven / slow / stale"):

1. Find which hop produced the error or the delay. Compare proxy status and time with upstream status and time.
2. Compare one backend with its peers, and one zone or country with others. Skew points to balancing; uniform trouble points to a shared dependency or config.
3. Line it up with deploys, scaling, config pushes and purges.
4. Change one thing. Name the metric that will prove it.

## Decision guide

### Layer

| Situation | Recommend | Flips when |
|---|---|---|
| HTTP app, one region | managed L7 LB | static IPs, or TLS must reach the app: L4 |
| gRPC or HTTP/2 between services | L7 proxy, mesh or client-side balancing | never plain L4: one connection pins to one backend |
| Raw TCP/UDP, millions of connections | L4 passthrough | you need to route on content |
| WebSockets | L7 or L4, least connections, max age with jitter | rooms: route by key |
| Own edge at large scale | anycast, L4 tier, L7 tier | small team: buy it |

### Algorithm

| Situation | Recommend |
|---|---|
| Few proxies, uniform cheap requests | round robin |
| Few proxies, variable cost | least outstanding requests |
| Many independent balancers | power of two choices, plus subsetting |
| Mixed machine sizes | weights, or server-reported load |
| Backends hold caches or shards | consistent hash with bounded load |

Pair every load-aware algorithm with outlier detection. A backend that fails in 1 ms looks idle and attracts traffic.

### Sessions

Stateless token, then shared session store, then sticky cookie as a cache hint, then hard affinity by key. Move right only when forced.

### Global entry

| Need | Recommend |
|---|---|
| Failover in minutes is fine | latency DNS with health checks |
| Failover in seconds, HTTP | global anycast proxy or CDN in front of regions |
| Failover in seconds, TCP/UDP or fixed IPs | anycast accelerator |
| Exact shares per region | L7 routing at the edge with capacity limits |

### High availability of the proxy tier

Managed balancer in cloud. Self-run: VRRP pair up to one node's capacity, ECMP with N+1 above that. Consensus (3 or 5 nodes) only if a node must own something.

### CDN

| Question | Answer |
|---|---|
| Pull or push? | pull; push or prewarm for large files with a known release time |
| How to update assets? | hash in the file name, one-year TTL |
| How to update HTML and APIs? | short shared TTL + stale-while-revalidate + purge by tag |
| When a shield? | many edge sites, costly origin, or multi-CDN |
| CDN for uncacheable APIs? | yes if users are far away: shorter handshakes, warm long leg |
| Second CDN? | only if one vendor's outage costs more than running two all the time |

## Reference map

Read only what the question needs.

| File | Read it for |
|---|---|
| `references/load-balancer-layers.md` | L4 vs L7, NAT/DSR/tunnel modes, ECMP and Maglev tiers, placement, cloud product choice, LB vs proxy vs gateway, sizing, "design a load balancer" worked at 1M req/s |
| `references/algorithms.md` | every selection algorithm, bugs in common sample code and a thread-safe version, simulation results, weights, locality, many-balancer effects |
| `references/consistent-hashing-and-subsetting.md` | ring, rendezvous, Maglev, bounded load, deterministic subsetting, code |
| `references/health-draining-affinity.md` | probes, outlier detection, panic mode, zero-downtime deploys, slow start, sticky sessions |
| `references/connections-and-churn.md` | keepalive, pools, port exhaustion, idle timeout order, reconnect storms |
| `references/proxies.md` | forward and reverse proxies, TLS placement, X-Forwarded-For, smuggling, retries, 502/503/504 meaning |
| `references/proxy-config.md` | Nginx, HAProxy and Envoy: choice, internals, annotated config, traps, safe rollout |
| `references/global-load-balancing.md` | GeoDNS, anycast, region failover and capacity, multi-provider DNS |
| `references/ha-and-clustering.md` | active-active and active-passive, keepalived, ECMP, quorum, availability maths |
| `references/cdn-architecture.md` | edge request path, push/pull, tiers and shielding, hit-ratio maths, edge compute, multi-CDN, cost |
| `references/cdn-caching-and-invalidation.md` | headers, cache keys, purge methods and races, miss storms, debugging |
| `references/sources.md` | all source links, including company write-ups |

Common combinations: 502s on deploy = health + connections. Uneven load = algorithms + layers. "Go global" = global + CDN architecture.

## Going deeper

| Level | Where |
|---|---|
| 1 Concept | this file, first section of each reference |
| 2 Mechanism | middle sections: forwarding modes, hash construction, cache semantics |
| 3 Implementation | `proxy-config.md`, and the code and YAML in the other files |
| 4 Production | "Failure modes" and "Monitoring" at the end of each reference |
| 5 Research and source | papers named in the files (Maglev, Ananta, bounded loads, Prequal, subsetting), company posts in `sources.md`, Envoy, HAProxy and Katran source |

When the user wants more than the files hold:

1. Pick one narrow question and go down one level at a time.
2. Open the primary source: vendor docs for the exact version, the RFC, the paper or the code. Defaults, limits and prices change, so check them before they enter a design.
3. Say which statements you verified just now, which come from these files, and which you recall. Passages marked "**Case**" come from reading the linked article. Treat other links as pointers by subject unless the text says what the article found, and do not claim more than that without opening them.
4. For quantitative doubts, simulate or load-test. A 50-line queue simulation settles most algorithm arguments.
5. Good next questions to offer: behaviour at 10x, a region loss drill, the same design without the managed service, cost per million requests.

## Common mistakes

- Balancing gRPC with an L4 balancer or a Kubernetes ClusterIP, then adding pods that receive nothing.
- Using server weights to even out jobs of unequal cost. Weights describe machines; long jobs belong in a queue.
- Health checks that test the shared database, so one blip removes the whole fleet.
- Exiting on SIGTERM at once. The balancer still sends traffic for seconds.
- Backend keepalive timeout shorter than the balancer's idle timeout, which gives rare, "random" 502s.
- Calling two nodes at 70% each redundant.
- Counting requests in flight as open connections, or L7 bandwidth once. Idle keep-alive connections cost memory, and a proxy carries every byte twice.
- Copying a tutorial's balancer class: no locks, no health, counters that overflow or never change.
- Reading the leftmost X-Forwarded-For entry as the client.
- Retrying at every layer: 3 x 3 x 3 = 27 calls.
- Trusting a 60 s DNS TTL to mean 60 s failover. Dropbox (2018) needed 15 minutes to move 90% of traffic with that TTL.
- Treating anycast or ECMP as load balancing. They choose by distance, so one site or server can take everything.
- Purge-all on every deploy instead of hashed file names.
- Caching a response with `Set-Cookie` or personal data. Make `private, no-store` the default for authenticated routes.
- Watching hit ratio rather than miss rate. 99% to 98% doubles origin load.
- Putting a CDN in front and leaving the origin open to the internet.
- Pushing proxy config to every node at once.

## Related skills

- `sd-networking`: DNS, TCP, TLS, HTTP versions. `sd-caching`: application and database caches.
- `sd-api-design`: API gateways, versioning. `sd-reliability`: rate limiting, circuit breakers, overload, disaster recovery.
- `sd-data-scaling`: consistent hashing for data. `sd-consistency-transactions`: multi-region writes.
- `sd-architecture-microservices`: service discovery and mesh. `sd-cloud-devops`: Kubernetes, rollouts.
- `sd-security-identity`: WAF, mTLS, SSRF. `sd-observability`: metrics, tracing.
- `system-design`: router, for problems that span several areas.
