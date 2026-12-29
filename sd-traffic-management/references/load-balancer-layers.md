# Load balancer layers, forwarding modes and topologies

Contents: What a load balancer is for · Use cases · L4 vs L7 · L4 forwarding modes · Building an L4 tier · Tiered topology · Where to put the balancer · Hardware, software, cloud · Choosing a cloud load balancer · Load balancer vs reverse proxy vs API gateway · Sizing · Worked design: 1 million requests/s · Failure modes · Monitoring

## What a load balancer is for

It gives clients one stable name for a changing set of interchangeable servers. Four jobs follow from that:

1. **Discovery**: which endpoints exist (static list, DNS, registry, control plane).
2. **Health**: which of them can take work now.
3. **Selection**: which one gets this connection or request.
4. **Isolation**: hide restarts, deploys, failures and scaling from callers.

Selection gets the attention, but discovery and health cause most outages. Horizontal scaling only works if the servers behind are interchangeable, so move sessions, uploads and local files into shared stores first. Scaling the web tier also multiplies connections to whatever sits behind it: 40 app servers with a pool of 25 hold 1,000 database connections, before anyone has tuned the database.

Host-based, path-based and content-based routing choose a *pool*. The algorithm chooses a *member* of that pool. Keep those two decisions separate in design and in config.

## Use cases

| Need | Mechanism | Watch for |
|---|---|---|
| Spread load, scale out | selection algorithm | uneven request cost, long-lived connections |
| Survive instance failure | health checks plus retries | detection window, retry storms |
| Survive zone failure | cross-zone spreading, spare capacity per zone | losing 1 of 3 zones raises the others' load by 50% |
| Zero-downtime deploys | draining, slow start | shutdown ordering |
| TLS offload | terminate at the proxy | plaintext or re-encrypt behind it; key custody |
| Device or platform routing | match on header, host or path | cache keys must vary the same way |
| Stickiness | cookie or hash | skew, lost sessions on failure |
| Canary and blue/green | weighted pools | weight applies per request, not per user, unless hashed |
| Fixed responses, redirects | answer at the proxy | hidden logic nobody owns |

**Cross-zone balancing**: on, all targets get equal load even if zones have unequal target counts, at the price of inter-zone latency and (on some clouds) transfer cost. Off, each zone is an independent failure domain, but a zone with 2 targets and one with 8 each get half the traffic, so the 2 run at 4x the load of the 8. Turn it off only with even capacity per zone. Zone-aware balancing (Envoy, service meshes) is the middle path: prefer local, spill when the local zone is short.

## L4 vs L7

| | L4 (connection) | L7 (request) |
|---|---|---|
| Sees | addresses, ports, protocol, maybe TLS SNI | method, host, path, headers, cookies, body |
| Unit of balancing | connection or UDP flow | request or stream |
| TCP connections | one end to end (packet forwarding), or two (L4 proxy) | two independent ones |
| Retries, header edits, caching, auth | no | yes |
| HTTP/2 and gRPC | pins all streams of a connection to one backend | spreads streams across backends |
| Cost per unit | very low, can run in kernel or NIC | parsing, TLS, buffers |
| Blast radius of a bug | small feature set, rarely changes | large config surface, changes daily |

The rule that matters most: **L4 balances connections, not work.** With HTTP/2, gRPC, WebSockets or database protocols, a few connections carry all the traffic, so L4 even counts mean nothing about load. Use L7 or client-side balancing for multiplexed protocols.

Two different things are called L4: a packet forwarder (IPVS, Katran, Maglev, AWS NLB for TCP) never terminates TCP, while a TCP proxy (HAProxy `mode tcp`, Nginx `stream`, Envoy `tcp_proxy`) terminates both sides and copies bytes. The proxy hides client IPs unless you use PROXY protocol, and it absorbs slow clients; the forwarder does neither.

**Is L4 worth it for speed alone?** Usually not. NGINX's old [layer 4 page](https://web.archive.org/web/20240117134735/https://www.nginx.com/resources/glossary/layer-4-load-balancing/) (archived January 2024) argues that on current hardware the saving is negligible for most sites and that content routing is worth more. The author sells an L7 proxy, but the point holds until you reach very high packet rates, floods, or an L7 tier that itself needs balancing. Choose L4 for protocol, client address or end-to-end TLS reasons first. The page describes only the NAT form of L4, where replies return through the balancer; the next section has the others.

Vendors also say **full proxy** for a device that keeps two independent connections, one per side, whatever the layer.

SNI routing sits between them: read the ClientHello, pick a backend by hostname, pass the encrypted bytes on. Encrypted Client Hello removes the real name from view, so do not build a policy on SNI alone.

## L4 forwarding modes

| Mode | What it changes | Return path | Constraints |
|---|---|---|---|
| Full NAT / SNAT | source and destination | via LB | client IP lost; about 64k source ports per (LB IP, backend IP, port) |
| DNAT (half NAT) | destination | must route via LB | LB is the backends' gateway |
| Direct routing (DR) | destination MAC only | direct to client | same L2 segment; VIP on backend loopback with ARP suppressed |
| Tunnel (IPIP, GUE, GRE) | adds outer header | direct to client | works across L3; lower MTU, backend must decapsulate |

**Direct server return (DSR)** covers the last two. Responses are usually much larger than requests, so skipping the LB on the way out can cut its bandwidth by an order of magnitude: at 1 KB in and 50 KB out per request, an LB in the return path carries 51 KB and a DSR LB carries 1 KB. The price is that the LB sees only half the conversation: no response-based health signals, no TLS termination, no response edits.

**MTU trap with tunnels**: IPIP adds 20 bytes (IPv4), so a 1,500-byte inner packet no longer fits. Advertise a lower MSS (1,440 for IPv4 over IPIP), or raise the MTU between LB and backend. Symptom: small responses and handshakes work, large POSTs hang.

## Building an L4 tier

A software L4 tier that survives machine loss combines four ideas:

1. **ECMP**: every LB announces the same VIP over BGP; the router hashes the 5-tuple across them.
2. **Consistent backend choice**: every LB maps a given 5-tuple to the same backend *without sharing state* (Maglev or rendezvous hash). When ECMP reshuffles flows to another LB, the packet still reaches the right server.
3. **Local connection table**: pins existing flows when the backend set changes.
4. **Fast datapath**: XDP/eBPF, DPDK or IPVS rather than the full kernel stack.

Neither 2 nor 3 alone is enough. The hash breaks flows whose slot moves when a backend is added; the table is lost when ECMP moves a flow to another LB. Flows break only when *both* change at once. GitHub's GLB tackles that remaining case by sending each packet to a primary and letting that server forward unknown flows to a secondary, so connection state lives only on the backends ([Introducing GLB](https://githubengineering.com/introducing-glb/)). 
**Case: Facebook, IPVS to [Katran](https://code.facebook.com/posts/1906146702752923/open-sourcing-katran-a-scalable-network-load-balancer/) (2018).** The first software tier (ExaBGP, ECMP, consistent hash, IPVS with IP-in-IP and DSR) replaced hardware and ran for over four years. It used so much CPU that it needed its own machines, so there were few balancers and each was exposed to spikes. Katran moved forwarding to XDP, before the kernel stack and with no busy polling, so it runs *on the backend hosts* and the tier is as wide as the fleet. Details worth copying:
- Recomputing the hash was often cheaper than looking up the flow table, so the table is a bounded LRU with a switch to turn it off under memory pressure.
- Weights in the hash absorb new hardware generations.
- The outer source address varies per flow, so the receiving network card still spreads packets over its cores.

Its limits: DSR only, routed (L3) network, no fragments or IP options, packets up to 3.5 KB. They advise lowering the MSS on backends even if you raise the MTU.

**Case: Dropbox edge ([2018](https://dropbox.tech/infrastructure/dropbox-traffic-infrastructure-edge-network)).** IPVS balancers in front of nginx in 20 sites, with the same ECMP, DSR and hash design. Two traps they name:
- **Probe through the tunnel.** With an encapsulating DSR balancer, a health check that skips the encapsulation passes on a host whose tunnel is not set up, and traffic to it vanishes.
- **ICMP "packet too big" comes from a router**, so hashing its outer header picks the wrong server and path MTU discovery fails. Hash on the inner header, or broadcast such packets to all servers in the site.

They hash the 5-tuple for spread. That scatters one client's connections over servers, so use source and destination address only if the L7 tier keeps a local cache.

UDP has no connection setup or teardown, so flows are inferred by 5-tuple plus timeout. For QUIC, clients change address mid-connection; the LB must route by connection ID, which means the servers encode routing hints in IDs they issue. [500px](https://developers.500px.com/udp-load-balancing-with-keepalived-167382d7ad08) wrote about UDP with keepalived/IPVS. For IPVS with one-shot UDP (DNS, syslog), enable one-packet scheduling, otherwise a chatty client sticks to one backend. Stateful broadcast protocols need custom balancers: see DHCPLB below.

**Case: anycast is not balancing (Facebook [DHCPLB](https://code.facebook.com/posts/1734309626831603/dhcplb-an-open-source-load-balancer/), 2016).** DHCP servers in a data centre shared one anycast address. Routing picks the *closest* and shares load only between equal distances, and the containers were not placed evenly in the network. In one incident racks flooded the nearest server while the others sat idle, and machines failed to get addresses. The fix was a small balancer behind the anycast address that hashes each request over an explicit server list. It also gave them canaries (about 5% of requests to a release candidate, twice a week) and per-client overrides for debugging. The lesson transfers to any service using anycast or ECMP inside a data centre. The plain modulo hash does not: it is fine there because a DHCP exchange needs no cache or long-lived state on the server.

## Tiered topology

```
clients -> DNS/anycast -> router ECMP -> L4 tier (stateless hash) -> L7 proxies -> services
                                                                       |-> sidecar or client LB -> services
```

Why both: L4 gives the L7 tier a stable VIP, absorbs floods cheaply, and lets you drain, upgrade or scale L7 proxies like any other backend. Small systems do not need this. One managed L7 load balancer is the right start until you need static IPs, non-HTTP protocols or your own edge.

Add layers in this order, each for a reason you can state ([Panyam, 2017](https://blog.vivekpanyam.com/scaling-a-web-service-load-balancing/), a clear introduction for newcomers): L7 balancer first; L4 in front when one L7 node is not enough; router ECMP (some call it layer 3 balancing) when one L4 node is not enough, which only sites with their own hardware or huge scale need; DNS over several clusters; then anycast. Each layer moves the single point of failure up one step, so ask at every step what now happens when the *top* box dies. A managed cloud balancer hides the first three steps.

## Where to put the balancer

| Placement | Good | Bad |
|---|---|---|
| Central proxy (ALB, HAProxy pool) | one place for policy, any client language | extra hop, shared fate, sees only its own share of load |
| Client library (gRPC, Finagle, Ribbon) | no hop, best latency signal | one implementation per language; every client needs discovery |
| Sidecar or node proxy (mesh) | uniform policy, any language | CPU and memory per pod, many small balancers |
| DNS only | trivial | no health, caching, no request awareness |

Client-side and sidecar balancing create many independent balancers. That changes the best algorithm (see `algorithms.md`) and forces subsetting (see `consistent-hashing-and-subsetting.md`). [Netflix Eureka](https://medium.com/netflix-techblog/netflix-shares-cloud-load-balancing-and-failover-tool-eureka-c10647ef95e5) is the classic registry for client-side balancing; it favours availability, serving stale registrations rather than none.

In Kubernetes, `ClusterIP` is per-connection L4 in kube-proxy, so one gRPC channel lands on one pod for ever. Fix with a headless service plus client balancing, or an L7 proxy or mesh.

## Hardware, software, cloud

- **Hardware appliances**: high throughput in a box and vendor support; cost, active-standby pairs, scale-up only, firmware cycles, hard to automate.
- **Software** (HAProxy, Nginx, Envoy, IPVS, Katran): scales out on commodity hosts, versioned config; you own capacity, patching and HA.
- **Managed cloud**: elastic, zonal redundancy, integrated certs and logs; you inherit its algorithm list, timeouts, quotas and scaling speed. For a known spike, reserve or pre-warm capacity rather than trusting reactive scaling.

## Choosing a cloud load balancer

| Need | AWS | Google Cloud | Azure |
|---|---|---|---|
| Regional HTTP(S) routing | ALB | regional external/internal Application LB | Application Gateway |
| Global HTTP(S), one anycast IP | CloudFront, or Global Accelerator in front of ALB/NLB | global external Application LB | Front Door |
| TCP/UDP, high throughput, source IP kept | NLB | passthrough Network LB | Azure Load Balancer |
| Inline appliances (firewalls) | Gateway LB | internal passthrough LB as next hop | Gateway Load Balancer |
| DNS steering | Route 53 | Cloud DNS routing policies | Traffic Manager |

Names and features move; check current docs. Facts read from AWS docs in December 2026:

- ALB: round robin (default), least outstanding requests, weighted random. Slow start works only with round robin. Cross-zone is on and can be turned off only per target group. Idle timeout default 60 s; client keep-alive 3,600 s.
- NLB: cross-zone **off** by default. TCP idle timeout 350 s, adjustable 60-6,000 s; TLS listeners fixed at 350 s; UDP flows 120 s, fixed. Data after expiry gets an RST.
- Deregistration delay default 300 s on ALB.
- If too few targets are healthy, ALB sends to all of them (fail open).

AWS's Classic Load Balancer is the previous generation (recalled) but still turns up in older accounts. Its [listener docs](https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/elb-listener-config.html) (read December 2026) set two rules that explain odd setups: front and back must be on the same layer (TCP or SSL to TCP or SSL, HTTP or HTTPS to HTTP or HTTPS), and TCP listeners give neither sticky cookies nor `X-Forwarded-For`, so the client address needs PROXY protocol.

Decision shortcuts: HTTP with path rules, use ALB class. Static IPs, non-HTTP, millions of connections or end-to-end TLS, use NLB class. Both (static IP and L7 rules), put NLB in front of ALB. gRPC needs an L7 balancer that speaks HTTP/2 to the target.

## Load balancer vs reverse proxy vs API gateway

These are roles, and one product often plays all three.

- **Reverse proxy**: stands in for servers. Worth having with a single backend, for TLS, compression, caching, buffering of slow clients and hiding topology.
- **Load balancer**: picks among equivalent backends. At L7 it is a reverse proxy; at L4 as a packet forwarder it is not a proxy at all.
- **API gateway**: a reverse proxy with API policy: authentication, quotas, keys, request transformation, developer-facing versioning.

A [short comparison](https://newsletter.systemdesign.one/p/api-gateway-load-balancer-reverse-proxy) splits them by headline job: spreading load, handling complex service calls, and security plus caching. That is a fair first memory aid, but not a reason to run three boxes. List the jobs you need, and start with one product that does them all. Split a role out only when it needs its own scaling, owner or release rhythm. Each extra box in series adds a hop and multiplies availability: three at 99.95% give 99.85%.

**Route first, then distribute.** An L7 balancer first picks a pool by host, path, header or API version, and then a server in it. Use that to give work of different cost (images, business logic, exports) its own pool. Mixed pools have volatile load and cannot be sized well ([F5, 2018](https://www.f5.com/company/blog/top-five-scalability-patterns)). Route on headers rather than bodies, which would have to be buffered.

Two standard layouts:

- **L7 LB straight to services**: each service does its own auth and limits. Fewer hops and no central bottleneck, more duplicated work. Suits few services with strong shared libraries.
- **LB, then gateway, then services**: policy in one place, services stay thin. The gateway becomes a critical shared dependency and a queue for change requests. Suits many public APIs.

Gateway design belongs to `sd-api-design`.

> Source correction: some of the sources say a load balancer cannot serve as a reverse proxy. Any L7 load balancer already is one. The distinction only holds for L4 packet forwarders. The sources also present the choice as "pick one for stealth, one for traffic"; in practice you choose features, then a product.

## Sizing

Work out four numbers separately; the smallest headroom wins.

- **New connections/s** drives TLS CPU. As an order of magnitude, a modern core does a few thousand ECDSA P-256 or RSA-2048 full handshakes per second (ECDSA is far cheaper for the server). Measure with `openssl speed ecdsap256 rsa2048`.
- **Concurrent connections** drive memory. At 50 KB each (TLS state, kernel buffers, proxy buffers), 1 million idle connections need about 50 GB.
- **Requests/s** drives proxy CPU.
- **Bandwidth**: an L7 proxy receives and sends every byte twice. 10 Gbit/s of responses means 10 in and 10 out.

Example: 60,000 req/s peak, 20 KB responses, one TLS handshake per 20 requests.
- Handshakes: 3,000/s. Egress: 60,000 x 20 KB x 8 = 9.6 Gbit/s.
- If a proxy node benchmarks at 20,000 req/s and you run at 60% (12,000), you need 5 nodes; for one zone of three to be lost, 5 must survive, so 8 nodes at 3/3/2 (losing 3 leaves 5).

## Worked design: 1 million requests/s

A common interview brief, from this [load balancer design lesson](https://algomaster.io/learn/system-design-interviews/design-load-balancer) (2026): 1 million req/s at peak, 2 KB in, 10 KB out, 500 ms per request, 1,000 backends, L4 and L7, TLS ended at the balancer, 99.99%. Its architecture (listener, routing engine, pools, health checker, config store) is sound. Its estimate concludes that bandwidth is the limit and memory is no concern. Redone with the four numbers above:

| Quantity | Lesson | Recomputed for the L7 tier |
|---|---|---|
| Bandwidth | 12 GB/s in total, about 96 Gbit/s | a proxy carries each byte twice: 12 GB/s received **and** 12 GB/s sent, so 96 Gbit/s in each direction |
| Connections | 1M x 0.5 s = 500,000 | that is requests *in flight*. Clients that send one request per 10 s over keep-alive hold 10 million open |
| Memory | 500 bytes each, 250 MB | true for an L4 flow entry. At 50 KB per TLS connection, 10 million need 500 GB across the fleet |
| Handshakes | not counted | at one per 20 requests, 50,000/s. At 3,000 per core that is 17 cores |
| Nodes | "several" | by bandwidth, 25 Gbit/s cards at 60%: 96 / 15 = 6.4, so 7. By requests, using the lesson's own rough 100,000 req/s per L7 node at 60%: 1M / 60,000 = 16.7, so **17** |

So request processing decides, not bandwidth. To lose one of three zones and keep 17, run 9 per zone, 27 in all. The per-node figures are assumptions, so benchmark before buying.

Then check the promises:

- **"Detect failure within seconds."** Checks every 5 s, 3 s timeout, 3 failures: up to 18 s. Each backend serves 1,000 req/s, so one death can hit 18,000 requests. Passive ejection and a retry on connect failure close that gap; faster probes alone do not.
- **Probe load.** 200/s holds for one checker. If all 27 nodes probe for themselves it is 5,400/s, or 5.4/s per backend. That is acceptable, and it avoids a central checker whose own network fault marks everything down.
- **Sticky sessions.** The lesson keeps the session-to-backend map in Redis for active-active nodes. That is up to 1 million lookups/s on the hot path, against its own rule that routing must not cross the network. A signed cookie naming the backend, or a consistent hash that all nodes compute alike, needs no store.

**The control plane is where designs are thin.** Keep *desired* state (address, weight, enabled, draining) apart from *observed* state (health as seen by each node). Then:

- Removing a backend is a process: `202` and state `draining`, then `removed` when in-flight work ends or the deadline passes. An immediate `200` with a count of drained connections cannot be true yet.
- Version each config and update by compare-and-set, so two deploy jobs cannot overwrite each other. Roll out node by node, and report the version each node runs.
- Nodes keep serving from the last good config when the store is down. Refuse a push that empties a pool or removes more than, say, 30% of it without an explicit override.

**Conntrack** on Linux boxes in the path: size `nf_conntrack_max` for (new flows/s x timeout) + concurrent. 5,000 short flows/s with 120 s TIME_WAIT entries hold 600,000 entries.

## Failure modes

| Symptom | Likely cause | Fix |
|---|---|---|
| One backend hot, counts even | HTTP/2 or gRPC over L4 | balance at L7, or max connection age |
| `nf_conntrack: table full` | tracking on the LB path | raise limit, shorten timeouts, `NOTRACK` |
| Connections fail over ~28k to one backend | source port exhaustion on SNAT | reuse connections, more source IPs, wider `ip_local_port_range` |
| Large uploads hang, small ones work | tunnel MTU | clamp MSS |
| Resets after quiet periods | idle timeout in LB or NAT | keepalive shorter than the lowest timeout on the path |
| Resets when an LB node is added | ECMP rehash without consistent backend hash | Maglev-style hash, resilient ECMP |
| Client IP is the LB's | SNAT or proxy | PROXY protocol, XFF, or IP-preserving mode |

Default Linux ephemeral range is 32768-60999, which is 28,232 ports per destination tuple.

## Monitoring

Per tier: new and active connections, handshakes/s, SYN drops, conntrack use, CPU per core (one saturated RX queue hides behind an average), bandwidth against the instance limit. Per backend: requests, in-flight, error rate and latency split by who generated the error (proxy or backend). Alert on **imbalance**: max/mean of requests in flight across backends, not only averages.

Further reading: [Introduction to modern network load balancing and proxying](https://blog.envoyproxy.io/introduction-to-modern-network-load-balancing-and-proxying-a57f6ff80236), [Fastly's SREcon15 talk on redirecting traffic in software](https://www.usenix.org/conference/srecon15/program/presentation/taveira) (only the abstract was read), the Maglev paper (NSDI 2016), and the Ananta paper (SIGCOMM 2013).
