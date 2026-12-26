# DNS routing policies and anycast

Two ways to bring a user to one of several sites. **DNS steering** gives different users different addresses. **Anycast** gives everyone the same address and lets internet routing choose. Balancing within a site belongs to `sd-traffic-management`.

## What DNS steering can and cannot see

The authoritative server decides once per resolver per TTL. It sees the **resolver's** address, not the user's, unless the resolver sends EDNS Client Subnet (part of the client's address, RFC 7871). Google Public DNS sends it; Cloudflare's 1.1.1.1 deliberately does not. A user on a distant corporate resolver may be sent to the wrong continent.

It also sees no load, no request path and no cookies. After answering it has no control until the TTL ends. So use DNS for coarse choices between sites that would each work.

## Routing policies

Names follow Route 53; other providers offer similar ones under other names.

| Policy | Decides by | Use for | Trap |
|---|---|---|---|
| Simple | nothing, returns all values | one endpoint | no health checks |
| Weighted | your ratios | gradual migration, unequal capacity, draining to 0 | Lumpy: one big resolver may represent a million users |
| Latency | provider's measurements from the resolver's network to **its own regions** | multi-region active-active | Not your measured latency. Unreliable for an endpoint outside the provider, even one in the same city as a region. The answer drifts |
| Geolocation | country, continent or US state; the smallest matching area wins | legal residency, language, licensing, predictable placement | Needs a default record, otherwise unmatched users get no answer. Geo-IP errs, so enforce law in the application |
| Geoproximity | distance with an adjustable bias | shift part of a region's load to a neighbour | Distance is not latency |
| IP-based | your list of CIDR blocks | steer known ISPs or offices | You maintain the list |
| Failover | health of the primary | active-passive | See timing below; test the standby |
| Multivalue | up to eight healthy records at random | cheap spread with client retry | Not a load balancer: no load awareness, uneven |
| AZ affinity | zone the query comes from | private zones: avoid cross-zone cost | Route 53 private hosted zones only; recent, check docs |

Two details from the Route 53 docs that decide designs:

- **Covering every continent does not remove the need for a default.** Some addresses map to no location at all, and those users get no answer ([geolocation docs](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-geo.html), read December 2026).
- **Latency routing may move a user from one week to the next.** It follows measurements taken over time, so someone served from Oregon now can be sent to Singapore later with no change on your side ([latency docs](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-latency.html), read December 2026). Do not keep session or user data that only one region can see. If a user must stay put, use geolocation or a home-region lookup.

Policies nest: geolocation to choose a legal area, latency within it, weights inside a region for a canary, failover at each leaf.

Behaviour when everything is unhealthy matters. Route 53 then answers as if all were healthy, on the view that a doubtful address beats none. Learn your provider's rule and design for it.

## How long DNS failover takes

```
outage seen by users ≈ detection + propagation + TTL + client behaviour
detection = check interval × failure threshold
```

| Setup | Detection | TTL | Before stragglers |
|---|---|---|---|
| 30 s checks × 3, TTL 300 | 90 s | 300 s | 390 s, about 6.5 min |
| 30 s checks × 3, TTL 60 | 90 s | 60 s | 150 s |
| 10 s checks × 3, TTL 60 | 30 s | 60 s | 90 s |

On top come seconds for publication and an unbounded tail: runtimes that cache for ever, existing connections, resolvers with a TTL floor. If the target is under a minute for nearly all users, use anycast, a proxy layer or client-side failover.

Health check design:

- Check what users need, from outside, but not deep dependencies shared by both sites. A shared database fault would otherwise fail both.
- Use a threshold, and prefer **manual failback**. Automatic failback on a flapping site causes repeated outages.
- Route 53 counts an endpoint healthy if more than 18% of its checkers can reach it, and its HTTPS checks do not validate the certificate. An expired certificate passes the check, so monitor that separately.
- The standby must take the full load cold. Check capacity, cache warmth and data freshness.
- Prefer failover that does not need the DNS **control plane** at the moment of crisis: change health status (data plane) rather than editing records.

```hcl
resource "aws_route53_health_check" "use1" {
  fqdn = "use1.api.example.com"
  type = "HTTPS"
  resource_path     = "/healthz/edge"
  request_interval  = 10
  failure_threshold = 3
}
resource "aws_route53_record" "api_use1" {
  zone_id = var.zone
  name    = "api.example.com"
  type    = "A"
  ttl     = 60
  records = ["203.0.113.10"]
  set_identifier  = "use1"
  health_check_id = aws_route53_health_check.use1.id
  latency_routing_policy { region = "us-east-1" }
}
# repeat for eu-west-1 with its own set_identifier and health check
```

## Weighted canaries by DNS

Setting 1% does not give 1% of users. It gives 1% of *resolver cache fills*. If one mobile carrier's resolver draws the canary, its users all go there for a TTL. Rollback also takes a TTL. Use DNS weights for moving between providers or sites over days, and a proxy or feature flag for release canaries.

## How anycast works

Several sites announce the same prefix with BGP. Each network on the internet picks its preferred path, mainly by business policy and AS-path length, and delivers there. The set of networks reaching a site is its **catchment**.

- Smallest prefix accepted globally: **/24** in IPv4, **/48** in IPv6. One anycast service address therefore consumes at least a /24.
- BGP picks by policy and hop count, **not latency**. Some users land far away because their ISP peers there. Improving this means peering, path prepending and BGP communities, then measuring.
- Failover is a withdrawn route: typically seconds, sometimes a minute or more while paths converge, and no client cache is involved.
- It spreads DDoS traffic over all sites, since each absorbs its own region's share.

**Does TCP work over anycast?** Yes, and large CDNs do it. Routes are stable for the life of most connections. When a path does change, packets reach a site without the state and the connection resets. Reduce that by terminating at the edge, keeping connections short or resumable, and forwarding strays to the owning site. QUIC connection IDs can encode the owner.

Inside a site, ECMP spreads flows over many load balancers by hashing the 5-tuple, and a layer 4 tier with consistent hashing keeps flows stable as servers come and go (Maglev, Katran, Unimog).

## DNS steering vs anycast

| | DNS steering | Anycast |
|---|---|---|
| Failover | detection + TTL, with a long tail | seconds, all clients |
| Control | explicit rules, weights, geography | indirect, through BGP |
| Data residency | feasible with application checks | poor on its own; decide at the edge |
| Site choice | near the resolver | near by network topology |
| Shifting 10% of load | approximate | hard: announcements are coarse |
| Requirements | a DNS provider | own prefix, ASN, many sites, or a provider that has them |
| Main danger | stale answers | route leaks, flaps, overload cascade |

Default for a global product without its own network: buy anycast through a CDN or cloud global accelerator, terminate TLS at that edge, and let the edge choose the region per request. The region decision then changes instantly and can look at a user's home shard.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Users in one country routed abroad | Resolver location, or a peering change | Compare DNS answers and traceroutes by network; adjust communities |
| Withdrawing one overloaded site overloads the next | **Cascade**: its catchment moves whole | Shed load before withdrawing, keep headroom, prepend gradually |
| Site is up but broken, still attracting traffic | BGP announcement not tied to health | Local health daemon withdraws the route, with a floor so that not every site withdraws at once |
| Sudden global loss of reachability | Route hijack or leak, or own withdrawal | RPKI ROAs with strict max length, external BGP monitoring, out-of-band access |
| Region evacuation leaves 5% behind | Pinned clients | Close connections, proxy from the old region |

## What to monitor

Real-user latency and serving site by client network (ASN); share of users not at their best site; per-site load against capacity **with one neighbour missing**; BGP visibility from outside (RIPE RIS, RouteViews); health check state changes; DNS answers seen from many networks.

Capacity rule: with N equal sites that must survive losing one, run each at no more than `(N-1)/N`. For three sites that is 67%. For anycast be stricter, because the lost catchment goes mostly to one neighbour instead of spreading evenly.

## Level 5

- RFC 4786 (operating anycast services) and RFC 7094 (architecture). RFC 6811 and 9582 for route origin validation.
- Papers: "Maglev" (NSDI 2016), "FastRoute" (NSDI 2015, load-aware anycast), "Analyzing the Performance of an Anycast CDN" (IMC 2015), "Engineering Egress with Edge Fabric" (SIGCOMM 2017).
- Route 53 docs: [latency](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-latency.html) and [geolocation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-geo.html) policies.
- Open problems: predicting catchments before an announcement, and path security beyond origin validation (ASPA).
