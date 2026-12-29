# Layers, encapsulation, MTU and the protocol map

## OSI and TCP/IP models

The OSI model is shared vocabulary. The internet runs the TCP/IP model, which has fewer layers.

| OSI | TCP/IP | Unit | Addressing | Examples | Devices that act here |
|---|---|---|---|---|---|
| 7 Application | Application | message | names, URLs | HTTP, DNS, SMTP, SSH | proxy, L7 load balancer, WAF |
| 6 Presentation | Application | | | encoding, compression | |
| 5 Session | Application | | | RPC sessions, SIP dialogs | |
| 4 Transport | Transport | segment (TCP), datagram (UDP) | port | TCP, UDP, SCTP | L4 load balancer, NAT, stateful firewall |
| 3 Network | Internet | packet | IP address | IP, ICMP, IPsec | router |
| 2 Data link | Link | frame | MAC address | Ethernet, Wi-Fi, ARP (sits between 2 and 3) | switch |
| 1 Physical | Link | bits | | fibre, copper, radio | repeater, optics |

What the layers buy you in design work:

- **A place to put a function.** An L4 balancer cannot route on a path because it never parses HTTP. An L7 proxy can, and pays by terminating the connection.
- **A bisection order when debugging.** Ping works but TCP fails: look at layer 4 rules. TCP connects but TLS fails: look above. HTTPS works but the wrong service answers: look at layer 7 routing (host, path, gateway). An [OSI walk-through (2026)](https://algomaster.io/learn/system-design/osi) goes in the same order, from name lookup to wrong backend. In practice start in the middle, with a TCP connect to the real port: success clears layers 1-4 in one test.
- **The end-to-end argument.** A guarantee such as "the file arrived intact" can only be completed by the endpoints. Lower layers can only make it cheaper. That is why you still checksum objects over TCP ([checksums.md](checksums.md)).

TLS, QUIC and HTTP/2 do not sit neatly in OSI boxes. TLS runs over layer 4 and spans what OSI calls 5 and 6. QUIC merges transport and TLS 1.3 into one layer over UDP. Say where something terminates rather than arguing about its number.

**Source corrections**
- One IP packet normally becomes one frame. The link layer does not chop packets up. Splitting happens in TCP (segmentation to MSS) or, undesirably, in IP fragmentation.
- Hosts on the same subnet still use IP. Only the *router* is skipped, since the sender resolves the peer's MAC directly.

Switching, ARP, DHCP, gateways and routing protocols are in [local-network-and-routing.md](local-network-and-routing.md).

## Encapsulation, step by step

An HTTP request from `10.0.1.5` to a server on the internet:

1. The application writes HTTP bytes; TLS wraps them in records (about 22 bytes of overhead each for TLS 1.3 with AES-GCM).
2. TCP cuts the stream into segments of at most MSS bytes and adds 20+ bytes of header (ports, sequence, ack, window, flags).
3. IP adds 20 bytes (IPv4) or 40 bytes (IPv6) with source, destination and TTL or hop limit.
4. Ethernet adds 14 bytes plus a 4-byte check. The destination MAC is the **default gateway**, not the server.
5. Each router strips the frame, decrements TTL, picks the next hop by longest prefix match and writes a new frame. IP addresses stay the same end to end unless NAT rewrites them. MAC addresses change on every hop.
6. The receiver unwraps in reverse and the kernel finds the socket by the 5-tuple (protocol, source IP and port, destination IP and port).

Overhead matters for small messages. A 50-byte payload in TCP over IPv4 on Ethernet carries 58 bytes of headers and check, plus 20 bytes of preamble and gap on the wire: 50 of 128 bytes is useful, about 39%. For a [10-byte payload](https://newsletter.systemdesign.one/p/networking-fundamentals-software-engineers) the same 58 bytes leave under 15% useful, before preamble and gap. This is why small updates get batched.

## From URL to page, in order

The classic walk-through ([overview, 2022](https://systemdesign.one/what-happens-when-you-type-url-into-your-browser/)), with our estimate of what each step costs on a first visit.

| Step | What happens | Cost | Skipped when |
|---|---|---|---|
| 1. Parse | Browser splits the URL, checks its HSTS list and switches `http` to `https` if listed | none | |
| 2. Cache | A fresh stored response ends the story here | none | first visit |
| 3. Name | Browser cache, OS cache and hosts file, then a resolver ([dns.md](dns.md)) | 1 RTT to the resolver, more on a miss | cached |
| 4. Transport | TCP handshake, or QUIC | 1 RTT | a pooled connection exists |
| 5. TLS | Certificate check, key agreement, ALPN picks the HTTP version | 1 RTT with 1.3, 2 with 1.2, 0 extra with QUIC | pooled |
| 6. Request | Edge, balancer, application, database; then the response | 1 RTT + server time | |
| 7. Transfer | Slow start limits the first round trips ([tcp.md](tcp.md)) | size-dependent | |
| 8. Render | HTML names CSS, scripts, images and fonts, each going through steps 2-7 | often the largest share | see page load in `sd-core-principles` |

A redirect repeats steps 3-6 if it changes host, and at least step 6 if it does not. Chains such as `http://example.com` to `https://example.com` to `https://www.example.com` can cost more than the page itself.

**Source corrections** to that overview:
- HTTPS is not negotiated by a request header on a plain HTTP connection. The client opens port 443 and speaks TLS **first**; normally no HTTP bytes flow before it finishes. Users arrive there by a redirect, HSTS, a DNS HTTPS record, or because the browser tries HTTPS first.
- The client no longer invents a session key and encrypts it with the server's public key. That was RSA key transport, and TLS 1.3 removed it. Both sides derive the key by ephemeral Diffie-Hellman, and the certificate only proves who signed. So a stolen private key does not open traffic recorded earlier.
- One address per server is not a rule. Many sites share an address (`Host`, SNI) and one site uses many.

## MTU, MSS and black holes

MTU is the largest IP packet a link carries. MSS is the largest TCP payload: `MTU - IP header - TCP header`.

| Link | MTU | TCP MSS, IPv4 / IPv6 |
|---|---|---|
| Ethernet | 1500 | 1460 / 1440 |
| PPPoE | 1492 | 1452 / 1432 |
| VXLAN over 1500, IPv4 underlay | 1450 | 1410 / 1390 |
| WireGuard, usual default | 1420 | 1380 / 1360 |
| AWS inside a VPC | 9001 | 8961 / 8941 |

TCP timestamps, on by default in Linux, take another 12 bytes, so 1448 is the usual real payload on Ethernet.

**Path MTU discovery.** The sender sets Don't Fragment. A router with a smaller next link drops the packet and returns ICMP "fragmentation needed" (v4) or "packet too big" (v6). IPv6 routers never fragment, so IPv6 depends on this entirely.

**The black hole.** A firewall drops that ICMP. Symptoms: the TCP handshake completes, small requests work, then large responses or a big TLS ClientHello hang until timeout. It commonly appears after adding a VPN, tunnel or overlay. Post-quantum key shares push the TLS ClientHello past one packet, so more connections now hit weak middleboxes earlier.

Fixes, in order: allow ICMP type 3 code 4 and ICMPv6 type 2; clamp MSS on the tunnel; enable `tcp_mtu_probing=1`.

```bash
# largest packet that passes unfragmented: 1472 payload + 28 headers = 1500
ping -M do -s 1472 example.com
tracepath example.com
iptables -t mangle -A FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu
```

Jumbo frames cut packets per second about six-fold for bulk traffic inside a data centre, but every device on the layer 2 path must agree. Traffic leaving to the internet still has to be 1500 or less.

## Network scopes: PAN, LAN, MAN, WAN

| Type | Span | Typical technology | Design consequence |
|---|---|---|---|
| PAN | a few metres | Bluetooth, USB, NFC | Phone acts as gateway; plan for intermittent sync and low power |
| LAN | room to building | Ethernet, Wi-Fi | Sub-millisecond wired; Wi-Fi adds jitter and loss |
| MAN | campus to city | metro fibre | 1-5 ms, close enough for synchronous replication |
| WAN | country to planet | leased lines, SD-WAN, internet | Latency set by distance; replicate asynchronously, budget round trips |

Cloud equivalents: an availability zone behaves like a LAN, a region like a MAN, inter-region like a WAN. That mapping explains why synchronous quorum writes usually stay within a region.

## Protocol map

What common protocols run on and where they fit. Style choices between RPC, REST and WebSocket belong to `sd-api-design`.

| Protocol | Runs on | Shape | Use | Watch out for |
|---|---|---|---|---|
| HTTP/1.1, HTTP/2 | TCP (TLS) | request and response | web, APIs | [http.md](http.md) |
| HTTP/3 | QUIC over UDP | request and response | mobile and lossy clients | UDP blocked on some networks |
| HTTPS | HTTP inside TLS | same | everything | not a separate protocol; TLS in `sd-security-identity` |
| WebSocket | TCP, starting from an HTTP handshake | full duplex messages | live updates, chat | idle timeouts, reconnect storms ([RFC 6455](https://datatracker.ietf.org/doc/html/rfc6455#section-1.2)) |
| RPC (gRPC, Thrift) | HTTP/2 or framed TCP | call and return | service to service | a remote call can fail after the work was done |
| DNS | UDP and TCP 53, also TLS and HTTPS | query and answer | naming | TCP must be allowed too |
| SMTP | TCP 25 between servers, 587 or 465 to submit | store and forward | email | clouds block outbound 25 by default |
| FTP | TCP 21 control plus separate data connections | file transfer | legacy only | clear text, awkward through NAT; use SFTP or object storage |
| SSH / SFTP | TCP 22 | encrypted channel | admin, files | keep off the public internet |
| NTP | UDP 123 | unicast query, mostly | clock sync | spoofable amplification source |
| DHCP | UDP 67, 68 | broadcast | address assignment | relay needed across subnets |

**Source corrections**
- Protobuf and Avro are serialization formats, not RPC frameworks. gRPC is the RPC framework that usually uses Protobuf. Thrift is both.
- HTTP/3 suits high-latency, lossy or roaming clients. It does not add bandwidth, so bandwidth-bound workloads such as VR streaming gain little from the version alone.
- FTP commonly appears as "port 21", but the data connection uses another port (20 in active mode, a negotiated one in passive mode).

## Common ports

A port is a 16-bit number that lets one IP address host many sockets. Ranges: 0-1023 well known (binding needs privilege on Linux by default), 1024-49151 registered, 49152-65535 dynamic per IANA. Linux picks client ports from 32768-60999 by default instead.

| Port | Service | Note |
|---|---|---|
| 20, 21 TCP | FTP | avoid |
| 22 TCP | SSH, SFTP | reach through a bastion or identity-aware proxy |
| 23 TCP | Telnet | clear text, never expose |
| 25, 465, 587 TCP | SMTP relay, submission over TLS, submission | |
| 53 UDP+TCP | DNS | 853 for DNS over TLS |
| 67, 68 UDP | DHCP server, client | |
| 80 TCP | HTTP | redirect only |
| 110, 995 TCP | POP3, POP3S | |
| 123 UDP | NTP | |
| 139, 445 TCP | NetBIOS session, SMB | never expose to the internet |
| 143, 993 TCP | IMAP, IMAPS | |
| 443 TCP+UDP | HTTPS, HTTP/3 on UDP | open UDP 443 or HTTP/3 silently never happens |
| 1521 TCP | Oracle | |
| 3306, 5432 TCP | MySQL, PostgreSQL | private subnets only |
| 3389 TCP | RDP | frequent brute-force target |
| 6379, 11211, 9092, 27017 TCP | Redis, Memcached, Kafka, MongoDB | often shipped with weak or no auth |
| 2379, 6443 TCP | etcd client, Kubernetes API | |

A port says nothing about what is really listening. Policy should rest on identity, with ports as one layer of narrowing.

## What to monitor

Interface drops and errors (`ip -s link`), packets per second against the instance limit (cloud instances hit packet limits before bandwidth with small packets), IP fragments and reassembly failures (`nstat -az | grep -i frag`), and ICMP "too big" counts at tunnels.

## Level 5

- Saltzer, Reed and Clark, "End-to-End Arguments in System Design".
- RFC 8899 (packetization-layer path MTU discovery for datagrams) and RFC 9000 section 14 for how QUIC avoids depending on ICMP.
- Open problem: protocol ossification. Middleboxes that inspect or drop unfamiliar traffic are why new transports hide inside encrypted UDP.
