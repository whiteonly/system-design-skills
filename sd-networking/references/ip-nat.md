# IP addressing, delivery modes, NAT and egress

## IP addressing basics

An IP address names an **interface**, not a device or a person. It does two jobs at once, identity and location, and that overlap causes most of the trouble in this file: change networks and your identity changes, which breaks every TCP connection.

| Kind | Meaning | Design note |
|---|---|---|
| Public | Globally routable | Needed only where the internet must start a connection to you |
| Private | RFC 1918: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | Reused everywhere, so ranges collide on mergers and VPNs |
| Shared (CGNAT) | `100.64.0.0/10` | Used by carriers, also borrowed for Kubernetes pod ranges |
| Loopback | `127.0.0.0/8`, `::1` | A service bound here answers only its own machine, and in a container only its own container |
| Link-local | `169.254.0.0/16`, `fe80::/10` | A laptop whose only IPv4 address is one of these usually got no DHCP answer. Cloud metadata lives at `169.254.169.254`; block it from server-side fetchers |
| Unspecified | `0.0.0.0`, `::` | As a bind address: every interface, public ones included. `0.0.0.0/0` in a route or rule: any IPv4 address |
| Static | Fixed by configuration | Partner allowlists, DNS servers |
| Dynamic | Leased by DHCP | Default everywhere else; refer to hosts by name |

"Works on my machine, refused from outside" is often the loopback row: the process listens on `127.0.0.1`. Check with `ss -ltnp`. Binding to `0.0.0.0` fixes it and also exposes the port on every network the host touches, so add the firewall rule at the same time, or bind to the one private address ([IP address lesson, 2026](https://algomaster.io/learn/system-design/ip-address)).

**Source correction:** a public address is not by nature shared by a whole household. That sharing is the effect of NAT. A server can hold its own public address.

## CIDR and VPC planning

`/n` fixes the first n bits. An IPv4 block holds `2^(32-n)` addresses.

| Block | Addresses | Usable in an AWS subnet (5 reserved) |
|---|---|---|
| /28 | 16 | 11 |
| /24 | 256 | 251 |
| /20 | 4,096 | 4,091 |
| /16 | 65,536 | not a usual subnet size |

Routers choose the **longest matching prefix**, so `10.1.2.0/24` beats `10.0.0.0/8`. This is how you send one subnet through a VPN and the rest elsewhere, and how a leaked, more specific BGP route hijacks traffic.

A plan that survives growth, carved from `10.0.0.0/8`:

```
10.R.0.0/16            one /16 per region per environment (R assigned centrally)
  10.R.0.0/18          zone a    (16,384 addresses)
  10.R.64.0/18         zone b
  10.R.128.0/18        zone c
  10.R.192.0/18        spare: new zone, endpoints, surprises
inside each /18:       /24 public (balancers, NAT), /20 private apps, /24 data
```

Sizing check: Kubernetes with one address per pod. 200 nodes × 30 pods = 6,000 pod IPs, and a rolling surge of 25% makes 7,500. A /20 (4,091 usable) is too small and a /19 (8,187) barely fits, so take a /18 or put pods in a separate secondary range.

**What makes a subnet public is its route table, not its name.** On AWS, a default route to an internet gateway makes it public; a default route to a NAT gateway makes it private with outbound access; no default route makes it isolated. A server is directly reachable from the internet only if route, public address **and** security rule all allow it, so check those three in order. Data tiers normally need no default route at all.

Overlapping ranges cannot be peered. Ways out, cheapest first: private endpoints (PrivateLink style) for the few services needed, NAT between the networks, then renumbering or IPv6.

## IPv4 vs IPv6

| | IPv4 | IPv6 |
|---|---|---|
| Size | 32 bits, 4,294,967,296 addresses | 128 bits, about 3.4 × 10^38 |
| Header | 20-60 bytes, has checksum | fixed 40 bytes, no checksum, extension headers |
| Fragmentation | routers may fragment | sender only |
| Neighbour lookup | ARP broadcast | Neighbour Discovery over ICMPv6 multicast |
| Host setup | DHCP | SLAAC or DHCPv6 |
| Normal subnet | any | /64 |
| Written | `192.0.2.10` | `2001:db8::10` (drop leading zeros, one `::`) |

Currently allocated global unicast IPv6 space is `2000::/3`, so real public addresses start with 2 or 3. **Source correction:** the illustrative `50B3:...` address in one source falls outside that range. Use `2001:db8::/32` for documentation.

**Coexistence**

- **Dual stack:** both families on each host. Clients race them with Happy Eyeballs (RFC 8305): start IPv6, and after about 250 ms start IPv4 in parallel. A broken IPv6 path therefore appears as a quarter second of added connect time instead of an outage, so monitor each family separately.
- **NAT64 with DNS64:** IPv6-only clients reach IPv4 servers. DNS64 invents an AAAA record. Apps with hard-coded IPv4 literals fail, which is why iOS review tests on such networks.
- **464XLAT:** mobile carriers' answer to those literals.
- **Tunnels:** legacy; they shrink the MTU.

Why adopt it: carriers put IPv4 users behind crowded shared NAT, some clouds charge for public IPv4 addresses, and IPv6 ends overlap problems. What bites: security rules written only for IPv4, logs and database columns sized for 15 characters (IPv6 needs 45 as text, 16 as bytes), and rate limiting per address. Limit IPv6 clients per **/64**, since one household can use 2^64 addresses.

## Unicast, broadcast, multicast, anycast

| Mode | Delivered to | Works across the internet | Real use |
|---|---|---|---|
| Unicast | one interface | yes | nearly everything |
| Broadcast | all on the local segment | no, routers stop it | ARP, DHCP discovery |
| Multicast | group members | in practice no | market data and IPTV inside managed networks, mDNS |
| Anycast | **one** of many sites sharing an address, chosen by routing | yes | DNS roots and resolvers, CDN edges |

**Source corrections:** anycast delivers to a single instance; the other sites never see the packet. NTP is mostly unicast, though a broadcast mode exists. IPv6 has no broadcast at all and uses multicast.

Public clouds generally drop broadcast and multicast, so clustering tools that find peers that way need a seed list or a registry. Exchanges use UDP multicast for market data because one packet leaves the sender however many subscribers exist and all receive it at about the same time; loss is repaired through a second identical feed or a recovery channel. Anycast design is in [dns-routing-anycast.md](dns-routing-anycast.md).

## How NAT works

Home and cloud NAT is really NAPT: it rewrites address **and port**.

1. `10.0.1.5:51000` sends to `203.0.113.9:443`.
2. The gateway picks a free public port and records `10.0.1.5:51000 <-> 198.51.100.7:40211 -> 203.0.113.9:443`.
3. It rewrites the source and fixes checksums.
4. The reply to `198.51.100.7:40211` matches the entry and is rewritten back.
5. The entry is dropped after FIN or RST, or when an idle timer ends.

Consequences:

- **Inbound connections have no entry**, so they are dropped. Peer-to-peer needs hole punching or a relay ([webrtc.md](webrtc.md)).
- **State dies silently.** After the idle timer the next packet vanishes or gets a reset. Both ends still think the connection is open.
- **Many users share one address.** Blocking or rate limiting by IPv4 address hits whole offices and mobile carriers.
- **The server sees the gateway.** Pass the client address in `X-Forwarded-For` or PROXY protocol, and trust it only from your own proxies.

NAT hides topology and blocks unsolicited inbound packets as a side effect. That is not a security policy: it does nothing about outbound malware, and IPv6 has no NAT to lean on. Use explicit stateful rules.

## Port exhaustion and egress sizing

A source IP has 65,535 ports, and the limit applies **per destination (IP, port, protocol)**.

| Place | Budget per source IP and destination |
|---|---|
| Linux host defaults | 28,232 (32768-60999) |
| AWS NAT gateway | 55,000 per IPv4 address, up to 8 addresses (docs read December 2026) |
| Other clouds | allocated per VM and configurable; check current docs |

A closed connection also costs. With Linux holding TIME_WAIT for 60 s, one host can sustain about 28,232 / 60 = **470 new connections per second** to a single destination. One NAT address at 55,000 with the same hold time manages about 916 per second.

Worked example. 40 pods each make 100 calls/s to one payment API, a new connection each time, held 60 s by the NAT: 4,000 × 60 = 240,000 entries, or five NAT addresses (240,000 / 55,000 = 4.4). With keep-alive at 200 ms per call, concurrency is 4,000 × 0.2 = 800 connections. Pooling is a 300-fold saving and removes the handshakes too.

Symptoms: connects time out to one popular destination while others are fine; `EADDRNOTAVAIL` on the host; `ErrorPortAllocation` above zero on an AWS NAT gateway.

Fixes, in order: reuse connections, private endpoint for cloud services, more NAT addresses, more destination addresses. On a proxy host, widen `ip_local_port_range` and set `IP_BIND_ADDRESS_NO_PORT`.

Other egress design points:

- One NAT gateway per zone. A shared one is a cross-zone cost and a zonal single point of failure.
- NAT idle timeouts differ (AWS 350 s, others minutes). Keep connections warm below the smallest on the path ([connection-management.md](connection-management.md)).
- Partners who allowlist you need stable egress addresses. Reserve them first and document them, since changing them takes weeks of other people's time.
- Linux conntrack is NAT state on your own nodes. When `nf_conntrack_count` reaches `nf_conntrack_max`, new connections drop with "table full, dropping packet" in the kernel log.

## What to monitor

NAT active connections, port allocation errors and dropped packets; conntrack count against max; free addresses per subnet; connect success and latency split by IPv4 and IPv6; NAT gigabytes processed by destination (often reveals storage traffic that should use an endpoint).

## Level 5

- RFC 4787 and 5382 define required NAT behaviour. RFC 6296 covers IPv6 prefix translation.
- VL2 and Andromeda papers show how clouds build virtual networks on overlays.
- eBPF datapaths (Cilium source) replace iptables NAT and are a good study of per-packet cost.
