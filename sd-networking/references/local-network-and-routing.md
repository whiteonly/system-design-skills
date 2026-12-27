# Local networks, gateways and routing

What sits around IP: how a packet finds the next machine, how a host gets its address, and how routers agree on paths. Mostly invisible in a public cloud, and needed for offices, data centres, hybrid links, factories and home users. Concept overview: [11 networking concepts (2026)](https://newsletter.systemdesign.one/p/computer-networking-fundamentals-for-software-engineers). The timers, defaults and arithmetic below are recalled or ours, not the article's; check them against your equipment.

Address planning and NAT: [ip-nat.md](ip-nat.md). BGP and anycast: [dns-routing-anycast.md](dns-routing-anycast.md).

## Same subnet or not

Every send starts with one decision. The host applies its own mask to the destination:

- **Same subnet:** find the neighbour's MAC address and send the frame straight to it.
- **Elsewhere:** look in the routing table, take the longest matching prefix (usually the default route), and send the frame to the *gateway's* MAC with the *final* IP address inside.

So a wrong mask gives odd partial failures. A host with /16 on a /24 network looks for remote neighbours locally and never asks the router: near machines work, some far ones do not.

| Symptom | Suspect |
|---|---|
| Local hosts work, everything else fails | Default gateway missing or wrong |
| One remote range fails | A more specific route wins, or the return route is missing |
| Address is `169.254.x.x` | No DHCP answer |
| Works for minutes, stops, then returns | Two hosts with one IP address, each overwriting the other in ARP caches |
| Whole site slow, all switch ports busy | Loop, or flooding of unknown addresses |

```bash
ip route get 203.0.113.9     # which route, gateway and source address
ip neigh                     # IP-to-MAC cache; FAILED = nobody answered
bridge fdb show              # which MAC is behind which port (Linux bridge)
ethtool eth0                 # link speed and duplex
```

## Ethernet, MAC addresses and switches

- **ARP** maps an IPv4 address to a MAC by broadcasting a question; IPv6 uses Neighbour Discovery. Nothing authenticates the answer, so any machine on the segment can claim to be the gateway. Failover tools use the same weakness on purpose (gratuitous ARP).
- **A switch learns** from the *source* address of frames: "this MAC is behind this port". Frames for an unknown destination go out of every other port of the VLAN. Learned entries expire, commonly after 5 minutes.
- **A VLAN** splits one switch into separate broadcast domains. Crossing between them needs a router, which is where you can filter.
- **Keep layer 2 small.** Broadcasts and floods reach every host, a frame has no hop limit, and one loop can take down the segment. Large data centres therefore route between racks and build virtual networks as overlays on top.

**Source correction:** a MAC address does not reliably name the hardware or its maker. Phones and laptops use random addresses per Wi-Fi network, and virtual machines and containers get invented ones. Do not use it as a device ID or for access control.

## Wi-Fi: the shared, slow hop

All devices on a channel share the air and listen before they send. Three consequences for people who build services:

1. **A slow client taxes everyone.** Classic Wi-Fi gives stations roughly equal *turns*, not equal time. A 1,500-byte frame takes 2 ms at 6 Mbit/s and 0.04 ms at 300 Mbit/s. If two such clients alternate, each receives about 5.9 Mbit/s (overhead ignored). Many newer access points share out airtime instead.
2. **Loss is hidden as jitter.** The radio resends lost frames, so TCP sees delay spikes more than loss. Set client timeouts from measured mobile percentiles, not from office Ethernet.
3. **Lower frequency reaches further and is more crowded.** 2.4 GHz passes walls better; 5 and 6 GHz carry more over shorter distance.

A report of "your site is slow" that vanishes on a cable is a radio problem. Where the browser exposes it, collect connection type with real-user metrics so you can tell.

## Getting an address: DHCP and static

Four messages: discover (broadcast), offer, request, acknowledge. The reply also carries mask, gateway, DNS servers and a **lease**. Clients normally try to renew at half the lease time.

- Short leases suit guest networks. With 250 usable addresses and 1,000 visitors a day, 24 h leases run out; 1 h leases work if the arrivals of any one hour plus those still present stay under 250.
- A dead DHCP server hurts gradually, as leases run out. Alarm on the server itself, not on user complaints.
- Broadcasts stop at the router, so other subnets need a relay.
- For a machine that needs a fixed address, prefer a **reservation** in DHCP over typing it into the host. One place holds the truth and duplicates are caught.

In a cloud, the instance also asks by DHCP, but the platform decides the answer. The private address stays with the network interface; an automatically assigned public one commonly changes on stop and start.

## Static routes

A static route says "this prefix, that next hop". It is predictable and never adapts. By default it stays in the table when the far path is dead, as long as the local interface is up, and traffic goes into a hole.

Cloud route tables consist mostly of static entries: the VPC range to `local`, `0.0.0.0/0` to an internet or NAT gateway, on-premises ranges to a VPN or transit gateway, private endpoints for storage.

- **Check both directions.** A common cause of "peering does not work" is a route on one side only.
- **One NAT gateway as default route for all zones** ties every zone to that one.
- **Deleting the target can leave a blackhole entry.** Alert on that state.
- For a VPN with two tunnels use BGP, or a health check that rewrites the route. Two plain static routes do not fail over by themselves.

## Dynamic routing: OSPF and BGP

| | OSPF | BGP |
|---|---|---|
| Where | Inside one organisation | Between organisations; also inside large data centres |
| Knows | Full map of its area; each router runs shortest path (Dijkstra) | Paths heard from neighbours |
| Chooses by | Sum of link costs | Policy, then path length and tie-breakers |
| Failure spreads | Flood the change, everyone recalculates | Withdraw step by step |
| Detecting a silent neighbour by default | Hello 10 s, dead after 40 s on Ethernet | Hold timer often 90-180 s |

- **Recovery time is mostly detection time.** A pulled cable is seen at once, a silent failure waits for the timer. BFD probes many times a second and brings that under a second.
- **OSPF cost trap.** A common default cost is 100 Mbit/s divided by link speed, never below 1, so 100 Mbit/s and 100 Gbit/s links look equal. Raise the reference bandwidth on every router.
- **A flapping link makes every router in the area recalculate.** Split large networks into areas and damp flaps.
- **Equal-cost paths** are usually shared by hashing the 5-tuple. One big flow stays on one path, and one bad path breaks a constant fraction of connections: the "one in N fails" symptom in [debugging.md](debugging.md).

## A gateway that survives failure

The default gateway is a single point of failure, since hosts hold one address for it. On your own network two routers can share a virtual address through VRRP; when the active one falls silent (about 3 s with 1 s adverts) the other claims the address. Public clouds normally do not honour such ARP takeovers, so use the platform's gateway, or move a route or secondary address by API. More in `sd-traffic-management`.

## ICMP and ping, read correctly

| Message | Tells you |
|---|---|
| Echo reply | That address answers ICMP. Nothing about your port or application |
| Destination unreachable | A router or host refused; the code says network, host, port or policy |
| Time exceeded | Hop limit reached zero; this is how traceroute finds routers |
| Fragmentation needed / packet too big | Path MTU; blocking it causes hanging transfers ([layers-and-protocols.md](layers-and-protocols.md)) |

Delivery is never guaranteed, and routers limit the rate at which they answer. A missing reply is weak evidence, and it cannot say whether the request or the answer was lost. Compare with a TCP probe to the real port.

## What to monitor

Interface errors and link flaps, DHCP pool use, count and age of routing neighbours, number of routes received (a sudden drop or jump), blackhole routes in cloud tables, gateway failovers, Wi-Fi retry rate and airtime use.

## Level 5

- RFC 826 (ARP), 2131 (DHCP), 2328 (OSPFv2), 5880 (BFD), 7938 (BGP in large data centres).
- "Performance Anomaly of 802.11b" (INFOCOM 2003) on slow stations dragging down fast ones.
- Practice: build two routers and three subnets with Linux network namespaces, break one route, and find it with `ip route get` and `tcpdump`.
