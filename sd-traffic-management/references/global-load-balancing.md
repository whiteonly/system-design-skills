# Global load balancing: DNS, anycast and region failover

Record types, resolution and TTL mechanics belong to `sd-networking`. This file is about using them to steer traffic.

## The decision in two parts

1. Which **entry point** (edge site or region) does the user reach? DNS, anycast, or a client-side choice.
2. Which **region serves** the request? The entry point can forward it, over a backbone, to a different region than the nearest.

Keeping these apart is the main design insight. Terminate TCP and TLS near the user, then route on live capacity at L7. Failover then takes seconds and needs no DNS change.

**Latency example.** User to region RTT 150 ms, user to edge 20 ms, edge to region 140 ms over warm connections. A cold HTTPS request with TLS 1.3 needs 1 RTT TCP + 1 RTT TLS + 1 RTT request:
- direct: 3 x 150 = 450 ms
- via edge: 3 x 20 + 140 = 200 ms, with nothing cached.

## DNS-based steering (GSLB)

| Policy | Answers with | Use | Weakness |
|---|---|---|---|
| Round robin | all or rotated records | crude spread | no health; clients pick by their own rules (RFC 6724) |
| Weighted | records by weight | canary, migration | resolver caching makes small weights lumpy |
| Failover | primary until unhealthy | active-passive | TTL delay, untested standby |
| Geo | by user's country | legal and content rules | geography is not latency |
| Latency | lowest measured latency region | performance | measured for networks, not this user |
| Multi-value with health | several healthy IPs | client-side retry | not a load balancer |

> Source correction: one source says DNS balancing cannot notice dead servers. That is true of plain multi-record DNS. Managed DNS (Route 53, NS1, Azure Traffic Manager and others) attaches health checks and withdraws answers. What stays true: caches hold old answers until the TTL and sometimes longer. Similarly, weights are a feature of the balancer or managed DNS, not something that ordinary A records can carry.

What makes DNS coarse:

- **The resolver, not the user, is visible.** A public or corporate resolver can stand for a million users in other places. EDNS Client Subnet sends a truncated client prefix (typically /24 for IPv4), and not every resolver sends it.
- **TTL is a lower bound on failover time, not an upper one.** Total time = detection + propagation + remaining TTL + client connection reuse. With 30 s checks x 3, 60 s TTL: up to about 150 s for well-behaved clients, plus a long tail from runtimes and apps that cache for ever and from open keepalive connections that never re-resolve. Dropbox measured this in [2018](https://dropbox.tech/infrastructure/dropbox-traffic-infrastructure-edge-network): with a one-minute TTL, draining 90% of a site's traffic took 15 minutes and 95% up to an hour. Embedded devices may resolve only at power-on.
- **Load arrives in lumps**: one answer to a big resolver may move 5% of traffic.

Measured steering beats static maps: collect timings from real users to each site, aggregate by resolver or client prefix, publish the best answer. LinkedIn's [RUM DNS steering](https://www.usenix.org/conference/srecon17europe/program/presentation/rastogi) (2017; only the abstract was read) adds a health use: members' browsers in other places report that a site is unreachable, and DNS stops handing it out. The abstract says this takes seconds, but clients still hold the old answer until their TTL ends. It ran on three DNS vendors, with tools to keep them consistent. Keep a small share of users (about 1%) going to non-best sites, or you lose the data that tells you when the best changes.

**Case: Dropbox, from geo to latency maps ([2020](https://dropbox.tech/infrastructure/intelligent-dns-based-load-balancing-at-dropbox)).** Over 20 edge sites, more than half a billion users. Geo DNS sent Vladivostok to nearby Tokyo, but those ISPs connect to the world in western Russia, so p75 RTT was 300-400 ms. Sending them to Frankfurt gave about 150 ms. Iceland was better served from Amsterdam than Oslo because of where the cables land. How they built the map:
1. Desktop clients measure latency to every site.
2. Clients also look up random, never cached names. Joining DNS logs with client reports shows which resolver each client subnet uses.
3. For each resolver subnet, publish the site with the best p75 to the DNS vendor.

Early results were 10-15% lower latency at p75 and p95. Against geo or anycast, though, only about 10% of users gained 2 ms and 1% gained 20 ms: the benefit sits in the tail. With few sites, or without a client that can measure, start with geo or vendor latency policies and override the bad networks by hand. Dropbox's earlier post adds data hygiene: probe over HTTPS, since captive portals and hijacking corrupt HTTP and TCP probes, expect duplicate DNS queries, and score every new map before it goes live.

## Anycast
Announce one prefix from many sites with BGP; routers deliver to the "nearest" by routing policy. Withdraw the route and traffic moves in seconds to tens of seconds, with no client cache involved.

- **Nearest means AS path and policy**, not distance. Users can land on another continent because of a peering agreement. Check catchments with real user data and fix with prepends, communities or selective announcements.
- **TCP over anycast** works because routes are mostly stable. When a route shifts mid-flow, the new site has no state and resets it. Keep connections short or resumable; QUIC still needs its connection ID routed to the right site.
- **You cannot shed 10% of load gracefully with BGP alone.** Withdrawing one overloaded site pushes everything to the next, which may then fail: a cascading catchment collapse. Better to keep the announcement and forward excess at L7 over the backbone, or to use several VIP prefixes and withdraw one at a time.
- **DDoS absorption**: attack traffic is spread over all sites, so capacity adds up.
- **Hybrid**: announce each site's own /24 from that site and a covering prefix (say a /19) from every site. DNS steers normally by the specific routes. Withdraw one /24 and its users fall to the next site by anycast at once, without waiting for the TTL. Every site must be configured to serve every VIP. Drain with DNS first and use the withdrawal for outages, because it still resets open connections. Dropbox described this scheme in 2018, and used plain anycast for its apex domain and as a DDoS fallback.
- Internet minimum prefix is /24 (IPv4) and /48 (IPv6), so each independently steerable VIP group costs a prefix.

**DNS on anycast** is standard: UDP, one round trip, stateless. Host route withdrawal must be tied to the DNS process health on the box, not only the machine's. Hulu described [dynamic anycast DNS](https://medium.com/hulu-tech-blog/building-hulus-dynamic-anycast-dns-infrastructure-985a7a11fd30).

## Choosing between them

| Need | Choose |
|---|---|
| Two or three regions, minutes of failover acceptable | latency-based DNS with health checks |
| Failover in seconds, HTTP | global anycast proxy (cloud global LB, CDN) in front of regions |
| Failover in seconds, TCP or UDP, static IPs | anycast accelerator (AWS Global Accelerator class) |
| Data residency | geo DNS or, better, routing on account home region at the edge |
| Precise load shifting | L7 routing at the edge with per-region capacity |
| Mobile or desktop app you control | client gets a ranked endpoint list and races or fails over itself |

DNS and anycast combine well: DNS chooses among several anycast VIPs, anycast handles site loss inside each.

**When only one site has the object.** Just after an upload, a file may exist in London and nowhere else. Do not make the reader wait for replication: have the application write links to a site-specific host name (`lon-1.static.example.net`) until the copies are done, then the general one ([Panyam, 2017](https://blog.vivekpanyam.com/scaling-a-web-service-load-balancing/)). The price is that the application must track where each object lives. A CDN that pulls from the right origin by key avoids exposing this in URLs.

## Routing on capacity

Send users to the nearest region until it reaches its capacity, then spill the excess to the next. The inputs are health, measured capacity (requests/s at the latency target), current load and an operator drain switch. This "waterfall" can be computed centrally every few seconds and pushed to edges; edges must keep the last good plan if the controller dies.

**Capacity to survive a region**: with N active regions, equal load and one loss, each may run at most (N-1)/N. Two regions: 50%. Three: 67%. Four: 75%. Regions are never equal; use the largest region's share.

Example: 90,000 req/s over 3 regions, 30,000 each. Losing one gives 45,000 each. Provision each for 45,000 at the latency target, i.e. 135,000 total, 1.5x peak. Check cold caches too: shifted users miss in the new region's cache, so the origin or database may see several times the increase the web tier does. Shift in steps when you have the choice.

## Failover design

- Traffic failover is the easy half. The data must be writable there (`sd-consistency-transactions`, `sd-reliability`). Never move writes automatically on a health signal that a partition can trigger without fencing the old primary.
- Exercise it: shift a region out every week or two. An untested path is assumed broken.
- Failback is a second event with cold caches and replication lag. Ramp it.
- Static stability: the surviving regions should need no scaling, config push or DNS control-plane call to take the load. Prefer mechanisms on the data plane (health checks that already run) over API calls during an incident.
- Do not let health checks take every region out. Fail open to the last known set.

## Running DNS itself

DNS is a dependency above everything else here.

- Use two independent authoritative providers for critical zones. Both must serve identical records; vendor-only features (latency policies, ALIAS) do not transfer, so generate both from one source and diff them. DNSSEC with two signers needs multi-signer coordination (RFC 8901). Monday's [multi-DNS series](https://medium.com/monday-engineering/how-and-why-we-migrated-our-dns-from-cloudflare-to-a-multi-dns-architecture-part-3-584a470f4062) covers such a migration.
- Monitor internal resolvers: query rate, SERVFAIL, latency, cache hit rate, forwarding limits. AWS VPC resolvers limit each network interface to 1,024 packets/s, and drop the rest silently.
- **Case: Stripe's hourly [SERVFAIL spikes](https://stripe.com/en-sg/blog/secret-life-of-dns)** (undated post). Query volume looked normal, but the resolver's queue of pending requests grew. A packet capture showed 257,430 packets sent to the VPC resolver in 60 s and 61,385 answered, or 1,023/s: the limit. The source was an hourly Hadoop job doing reverse lookups on log addresses, and timeouts with retries on two levels multiplied it about 7 times. The fix was to let the local resolver on each Hadoop host forward reverse zones straight to the VPC resolver, so each host used its own allowance instead of sharing that of a few central servers. Two habits to copy: count packets to the upstream resolver as a metric (an `iptables` counter will do), and give slow zones their own forwarding rule so they do not distort retry timers for the rest.
- Lower TTL a full old-TTL period before a migration, move, verify, then raise it.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Traffic still at old IP days later | app or resolver ignores TTL, long connections | keep old VIP proxying to new; close connections |
| Users in one ISP go far away | BGP policy or resolver location | catchment data, ECS, prepends |
| Site outage follows another site outage | all load moved at once | L7 spill with caps, partial withdrawal |
| Resets every few minutes for some users | route flapping or per-packet ECMP | find the unstable path, use unicast after first contact |
| Failover fired and nothing broke in the primary | checkers in one network | check from several vantage points, require a quorum |

## Monitoring

RTT and error rate by country, ISP and serving site from real users; share of users served by their best site; traffic per site against capacity; DNS answer distribution; route announcements seen from outside; time from injected failure to 95% of traffic moved.
