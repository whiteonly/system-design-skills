---
name: sd-networking
description: "Design, size and debug the network layer: IP and CIDR plans, NAT and egress, DHCP and routing, TCP and UDP tuning, QUIC, HTTP/1.1 to HTTP/3, headers, URLs, DNS records and failover, anycast, connection pools, timeouts, WebRTC. Use for 'why is it slow from Asia', random connection resets, 502s after idle, port exhaustion, packet loss, DNS changes not taking effect, moving a domain, or choosing UDP or HTTP/3. For load balancers and CDNs use sd-traffic-management, for REST, gRPC or WebSocket choice sd-api-design, for TLS sd-security-identity."
---

# Networking for system design

Most network problems in system design come down to four quantities: **round trips, bandwidth-delay product, state held in the middle (NAT, firewalls, proxies), and cached names**. Find which one dominates before proposing a protocol or a setting.

## How to work a problem here

1. **Draw the path.** Client, resolver, NAT, internet, edge, load balancer, service, database. Mark where each connection terminates. Every termination point has its own timeouts, limits, congestion state and protocol version, and most "network" bugs sit on a boundary between two of them.
2. **Get the numbers.** RTT per hop, loss rate, payload size, requests per second, new connections per second, concurrent connections. If the user has none, use the estimates below and say so.
3. **Count round trips.** Setup + slow start + sequential dependent requests. For small responses over distance this beats every other factor, bandwidth included.
4. **Check the transport ceiling.** Throughput per connection is at most `window / RTT`, and loss lowers it further ([tcp.md](references/tcp.md)).
5. **Count connections against ports, file descriptors and conntrack.** The budget is per (source IP, destination IP, destination port), not per host.
6. **Ask what happens on failure.** Silent drop, reset, or slow? How long until each layer notices? Which side closes idle connections first? What does the client do with a stale DNS answer?
7. **Change the cheapest thing first.** Usual order: reuse connections, move the endpoint closer, cut dependent requests, fix buffers and timeouts, then change protocol.

Working estimates:

| Path | RTT |
|---|---|
| Same availability zone | under 1 ms |
| Between zones in a region | 1-2 ms |
| US east to west coast | 60-70 ms |
| US east to western Europe | 75-90 ms |
| US east to Singapore | 210-250 ms |

Light in fibre covers about 200 km per ms, so 1,000 km of path costs at least 10 ms of RTT. No tuning beats this. Only proximity or fewer trips does.

Time to the first response byte at 80 ms RTT, ignoring DNS and server time:

| Stack | Round trips | Time |
|---|---|---|
| Reused connection | 1 | 80 ms |
| QUIC with 0-RTT (replayable) | 1 | 80 ms |
| QUIC, new connection | 2 | 160 ms |
| TCP + TLS 1.3 | 3 | 240 ms |
| TCP + TLS 1.2, full handshake | 4 | 320 ms |

## Decision guide

### Transport

| Need | Choose | Flips when |
|---|---|---|
| Ordered bytes, service to service in a data centre | TCP | Incast or tail latency dominates: see DCTCP in [tcp.md](references/tcp.md) |
| Web or mobile clients on lossy, changing networks | HTTP/3 with HTTP/2 fallback | Clients are few, wired, or behind UDP-blocking firewalls: HTTP/2 is enough |
| Fresh state matters more than complete state (games, telemetry) | UDP with sequence numbers, no resend of stale state | You find yourself rebuilding ordering, retransmission and congestion control: use QUIC |
| Browser audio or video, or peer to peer | WebRTC | One-way broadcast where 2+ s delay is fine: segmented HTTP through a CDN |
| One request, one small reply, retry is safe | UDP (DNS style) | Replies exceed about 1,200 bytes, or source addresses can be spoofed |
| Bulk transfer over a long path | TCP with BBR or tuned buffers, or parallel streams | Path is clean and short: defaults do it |

### HTTP version

| Hop | Default | Why |
|---|---|---|
| Browser to edge | Offer 3, 2 and 1.1 | Client picks; HTTP/3 helps most at high RTT or loss |
| Edge to origin | HTTP/1.1 keep-alive pool or HTTP/2 | Warm connections hide the difference; 1.1 is easier to balance and debug |
| gRPC inside | HTTP/2 | Required. Balance per request, not per connection |
| Large single downloads | Any; HTTP/2 over TCP can trail several HTTP/1.1 connections under loss | One congestion window and one loss domain |

### Steering users to a location

| Requirement | Use |
|---|---|
| Failover in seconds, control of BGP or a provider's edge | Anycast |
| Region choice by latency, legal location or weight | DNS policy ([dns-routing-anycast.md](references/dns-routing-anycast.md)) |
| Both | Anycast edge, then region choice made at the edge per request |
| Precise percentage canary | Not DNS. Use a proxy: resolver caching makes DNS weights lumpy |

### DNS TTL

| Record | TTL | Reason |
|---|---|---|
| Endpoint that must fail over | 30-60 s | Below 30 s many clients stop honouring it and query load rises |
| Stable A, AAAA, CNAME | 300-3,600 s | |
| MX, TXT, NS | 3,600-86,400 s | Rare change; longer survives a provider outage |
| Anything you are about to change | Lower it to 60 s at least one *old* TTL beforehand | Caches keep the old value for the old TTL |

### Address and egress plan

- Give each environment and region a non-overlapping block, sized for four times the forecast. Renumbering later costs far more than unused private space.
- More than about 50,000 concurrent outbound connections to one destination: add NAT IPs, pool connections, or use a private endpoint ([ip-nat.md](references/ip-nat.md)).
- Heavy traffic to cloud storage: use a gateway or private endpoint, since NAT data processing is billed per GB on most clouds.

## Reference map

| File | Read it when |
|---|---|
| [layers-and-protocols.md](references/layers-and-protocols.md) | Explaining OSI or TCP/IP, encapsulation, what happens when a URL is opened, MTU, LAN/WAN types, common ports, which protocol does what |
| [local-network-and-routing.md](references/local-network-and-routing.md) | Subnet or gateway decisions, ARP, switches, VLANs, Wi-Fi, DHCP, static and cloud routes, OSPF vs BGP, reading ping |
| [ip-nat.md](references/ip-nat.md) | CIDR planning, IPv4 or IPv6, unicast to anycast, NAT, port exhaustion, egress design |
| [tcp.md](references/tcp.md) | Handshake, windows, slow start, CUBIC and BBR, throughput formulas, Linux settings, TIME_WAIT, resets |
| [udp-quic.md](references/udp-quic.md) | Choosing or building on UDP, game netcode, QUIC internals, rolling out HTTP/3 |
| [http.md](references/http.md) | Methods, PUT vs PATCH, HTTP/1.1 vs 2 vs 3, head-of-line blocking, flow control, WebSocket on the wire, headers, URLs, protocol attacks |
| [dns.md](references/dns.md) | Resolution, record types, TTL, caching, zones, Kubernetes DNS, migrations, outages |
| [dns-routing-anycast.md](references/dns-routing-anycast.md) | Weighted, latency, geo and failover policies, failover timing, anycast and BGP |
| [connection-management.md](references/connection-management.md) | Pools, keep-alive, timeouts, idle-close races, draining, many idle connections, WebSocket close codes and reconnects |
| [checksums.md](references/checksums.md) | Damaged data in transit, which layer checks what, choosing a CRC or hash, digests in HTTP, "bad checksum" in tcpdump |
| [webrtc.md](references/webrtc.md) | Calls, ICE, STUN, TURN, SFU sizing, media quality |
| [debugging.md](references/debugging.md) | Any live symptom: slow, reset, timeout, 502, intermittent loss, one user who cannot open a site |
| [sources.md](references/sources.md) | Links listed by the source repos. Search by term, do not read whole |

For a live problem start with debugging.md, then open the file for the layer it points to.

## Going deeper

| Level | Where |
|---|---|
| 1 Concept | Opening of each reference file |
| 2 Mechanism | "How it works" style sections, with packet flow and formulas |
| 3 Implementation and configuration | sysctl, nginx, zone file and client config blocks |
| 4 Production behaviour and failure | Failure tables and "What to monitor" in each file; debugging.md across all |
| 5 Papers, source, open problems | "Level 5" at the end of each file |

Past level 4, open primary sources: the RFC on `rfc-editor.org`, kernel `Documentation/networking/ip-sysctl.rst`, the cloud provider's quota page, or the server's directive reference. Read the page rather than relying on memory for defaults, quotas and prices, since these move between versions. Tell the user which facts you verified just now and which you are recalling.

If they have a real system, measurements go deeper than reading: ask for `ss -ti`, `nstat`, `dig +trace`, `curl -w` or a packet capture and interpret the output.

## Common mistakes

- **Buying bandwidth for a latency problem.** A 100 KB page on a new connection is limited by round trips, at 100 Mbit/s or 10 Gbit/s alike.
- **Server idle timeout shorter than the client's or proxy's.** Produces rare 502s and resets that look random. The side that *sends* requests must give up on an idle connection first.
- **Assuming TCP delivered it.** A successful `write()` means the local kernel has the bytes. Only an application-level reply proves processing, so retries need idempotency.
- **Assuming one `read()` is one message.** TCP is a byte stream. Frame messages and cap the length ([tcp.md](references/tcp.md)).
- **Trusting link and TCP checks end to end.** Neither sees corruption inside a proxy or device.
- **Reading a ping as a health check.** It says nothing about the port or the application, and silence may be a filter.
- **Adding a route on one side only.** Packets arrive and the replies have nowhere to go.
- **Dropping all ICMP.** Breaks path MTU discovery: small requests work and large ones hang.
- **Treating NAT as a firewall**, or private addresses as authentication.
- **Expecting DNS to switch everyone at TTL.** Clients pin addresses, runtimes cache, and open connections never re-resolve.
- **Long-lived HTTP/2 connections behind a layer 4 balancer.** New servers get no traffic, one server gets hot.
- **Claiming HTTP/2 removes head-of-line blocking.** It removes it in HTTP and leaves it in TCP.
- **Planning on HTTP/2 server push.** Browsers dropped it. Use `103 Early Hints` or preload.
- **Geolocation DNS without a default record.** Some addresses map to no place, and those users get no answer.
- **Accepting WebSocket upgrades without checking `Origin`.** Another site's page may then act as the logged-in user.
- **CNAME at the zone apex.** Not allowed. Use the provider's ALIAS or flattening, or an HTTPS record.
- **Overlapping VPC ranges.** Found on the day two networks need to peer.
- **Raising `somaxconn` or buffers with no evidence.** Read the counters first; bigger queues often add latency.

## Related skills

- `sd-traffic-management`: load balancers, reverse proxies, CDN, rate limiting
- `sd-api-design`: REST, gRPC, GraphQL, WebSocket vs SSE vs polling
- `sd-security-identity`: TLS, certificates, mTLS, DDoS and network policy
- `sd-reliability`: retries, circuit breakers, multi-region failover
- `sd-caching`: HTTP cache semantics
- `sd-observability`: tracing and latency metrics
- `sd-cloud-devops`: VPC build-out, Kubernetes networking, service mesh
- `system-design`: router, when the problem spans several areas
