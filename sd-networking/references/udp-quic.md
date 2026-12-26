# UDP, game networking and QUIC

## What UDP gives you

An 8-byte header (ports, length, checksum) over IP, and nothing more. Each datagram arrives whole or not at all, possibly twice, in any order. There is no connection, so no setup cost and no built-in notion of a dead peer.

If you build on UDP you own these:

| Concern | Minimum answer |
|---|---|
| Size | Keep payloads at or below 1,200 bytes. Larger ones fragment, one lost fragment loses all, and many firewalls drop fragments |
| Loss, order, duplicates | Sequence number in every datagram |
| Congestion | React to loss and delay. An uncontrolled sender harms its own traffic first (RFC 8085) |
| Spoofed sources | Never send much more than you received until the peer proves its address. DNS, NTP and memcached reflections exist because of this |
| Encryption | DTLS or QUIC |
| NAT state | UDP mappings often expire in 30 s, sometimes less. Send keepalives every 15-25 s |
| Receive buffer | Kernel drops silently when full. Watch `UdpRcvbufErrors` |

## Use cases for UDP

- **Live voice and video calls.** A packet later than the playout buffer is useless, so retransmitting it wastes capacity. See [webrtc.md](webrtc.md).
- **DNS.** One question, one small answer, trivial retry. It falls back to TCP for large answers.
- **Market data multicast.** One send reaches every subscriber simultaneously; gaps are filled from a second feed.
- **IoT and telemetry.** Small readings from low-power devices, where the next reading replaces a lost one (CoAP runs on UDP; note that MQTT runs on TCP).
- **Metrics such as StatsD.** Fire and forget, so monitoring cannot block the application. Loss under load is silent, exactly when you care.
- **Tunnels and new transports:** WireGuard, VXLAN, QUIC.

Note that **on-demand video and most "live streaming" to large audiences use HTTP over TCP or QUIC**, with seconds of buffer. UDP media is for interactive latency.

## TCP vs UDP for online games

**What TCP does to an action game.** When one packet is lost, newer positions that have already arrived wait in the kernel behind it. Noticing the loss takes one to two round trips and the resend another half, so at a 125 ms ping the player freezes for roughly 190 to 310 ms, then receives a clump of stale updates in one frame. `TCP_NODELAY` cures small-write batching and does nothing for this ([Fiedler, 2008](https://gafferongames.com/post/udp_vs_tcp/)).

Fiedler also advises against splitting one game's protocol between TCP and UDP: the TCP flow tends to cause loss in the UDP flow, and you manage two connections and two NAT mappings. Put reliable messages on the same UDP socket. Ordinary HTTP calls to other services beside it are fine. The advice is for fast action games, and his figure of 1-5% typical loss is from 2008, so measure your own players.

Two kinds of data flow, and they want different treatment.

| Data | Example | Treatment |
|---|---|---|
| State, replaced every tick | positions, aim | Unreliable. Send the newest snapshot; never resend an old one |
| Events that must happen once | kill, purchase, chat | Reliable: resend until acknowledged, deduplicate by id |

"Reliable UDP" (ENet, KCP, RakNet, Valve's GameNetworkingSockets) means sequence numbers, acks and selective resend in user space. One source describes a client that holds packet 2 until lost packet 1 is resent. That is correct for ordered events, but it **recreates head-of-line blocking**. For positions, apply packet 2 at once and ignore 1. Put the two classes in separate channels.

Cheap ack scheme (recalled; it comes from later Gaffer on Games articles, not the one linked above): every packet carries its own sequence, the latest sequence received, and a 32-bit field acknowledging the 32 before it.

```c
struct header { uint16_t seq, ack; uint32_t ack_bits; };   // 8 bytes, acks 33 packets
// comparison must survive wraparound at 65535
static inline bool newer(uint16_t a, uint16_t b) { return (int16_t)(a - b) > 0; }
```

Each ack is repeated in up to 33 packets, so losing one is harmless.

Hiding latency is the harder half:

- **Client prediction and reconciliation:** move immediately, then replay unacknowledged inputs on top of the server's authoritative state.
- **Interpolation:** draw other players about 100 ms in the past, between two snapshots.
- **Lag compensation:** the server rewinds targets to what the shooter saw.
- **Delta snapshots:** encode against the last acknowledged snapshot.

Budget: 64 players, 60 ticks/s, 40 bytes per visible player, 20 visible: 800 bytes × 60 = 48 KB/s per client, 384 kbit/s, and 24.6 Mbit/s of server egress before headers. Interest management (sending only what each player can perceive) is the main lever and also limits wallhacks.

Turn-based or slow games should just use TCP or WebSocket. Browser games needing datagrams can use WebRTC data channels or WebTransport.

## QUIC: how it works

QUIC (RFC 9000) is a transport over UDP with TLS 1.3 built in, implemented in user space.

- **Handshake:** transport and crypto together. 1 RTT to first request, 0 RTT when resuming.
- **Streams:** independent ordered byte streams. A lost packet stalls only streams whose bytes it carried. Congestion control is still shared across the connection.
- **Connection ID:** identifies the connection instead of the 5-tuple, so moving from Wi-Fi to mobile continues without a new handshake. Congestion state resets on the new path.
- **Packet numbers never repeat.** Retransmitted data goes in a new packet, which removes TCP's ambiguity about which copy was acknowledged and improves RTT estimates.
- **Almost everything is encrypted,** including acks. Middleboxes cannot meddle, and your own network tools cannot see either.
- **Amplification limit:** before the client address is validated a server may send at most 3× the bytes received. Initial packets are padded to 1,200 bytes. A long certificate chain can exceed 3,600 bytes and cost an extra round trip, so keep chains short.
- **Datagrams** (RFC 9221) carry unreliable data in the same connection, used by WebTransport and MASQUE.

**Source correction:** HTTP/3 uses the IETF's QUIC (2021). Google's earlier gQUIC inspired it but is a different, retired wire protocol. HTTP/3 itself became RFC 9114 in June 2022; 2019 is roughly when browsers and CDNs began shipping drafts.

**0-RTT is replayable.** An attacker can resend captured early data. Accept only safe, idempotent requests there, and answer `425 Too Early` otherwise.

**Why it runs over UDP and encrypts its own headers.** Middleboxes inspect TCP and drop what they do not recognise, so new TCP features stall. TCP Fast Open was published in 2014 and, after years of work by the operating system vendors, was still little used in 2021. SCTP showed how hard it is to deploy a protocol beside TCP and UDP. QUIC hides inside UDP and exposes almost nothing for a middlebox to depend on, so only the two endpoints need an upgrade ([Akamai, 2021](https://www.akamai.com/blog/performance/http3-and-quic-past-present-and-future), by the editor of the HTTP/3 RFC).

Consequences the same article draws out:

- **HTTP/3 does not replace 1.1 and 2.** Networks that block UDP need a TCP version, so keep both.
- **For network operators: allow QUIC or block it cleanly.** Dropping a random share of packets hurts users more than a block, because a blocked client can fall back.
- **Version 1 can only say "I do not speak that version".** HTTP/3 copes because the discovery step (`Alt-Svc` or DNS) already names the version. Another protocol on QUIC must decide how clients learn it.
- **Balancers lose the easy job.** With TCP they could terminate and forward. With QUIC, servers and balancer must agree on a routing hint inside the connection ID that outsiders cannot read.
- **QUIC is a general transport.** SMB file sharing and Syncthing had started using it by 2021, and mappings for DNS and others were in progress.

## When QUIC helps and when it does not

| Situation | Effect |
|---|---|
| High RTT, many new connections | Saves 1 RTT per setup |
| Loss of 1% or more with several parallel streams | Clear win at the tail |
| Phone switching networks | Avoids a reconnect |
| Warm connection, low loss, one large object | About equal, more CPU |
| Service to service in a data centre | Usually no; TCP offloads win |

Report p75 and p95 on slow networks. Medians on fast ones show little and lead people to call it useless.

CPU per byte is higher than kernel TCP because of per-packet system calls and encryption. UDP GSO/GRO, `sendmmsg` and larger batches recover much of it. Measure with your own stack before moving large egress.

## Rolling out HTTP/3

1. Open **UDP 443** in security groups, firewalls and the DDoS layer. This is the step most often missed.
2. Keep HTTP/2 on TCP 443. Some corporate networks block or throttle UDP, and clients race and fall back.
3. Advertise it. Browsers discover HTTP/3 from `Alt-Svc` on an earlier response, or before connecting from a DNS HTTPS record (RFC 9460).
4. Raise UDP buffers. Linux defaults of about 208 KB are too small at high rates; the quic-go project suggests around 7.5 MB.
5. Check that the load balancer routes by connection ID, or migration and server restarts break connections. With `SO_REUSEPORT`, a reload changes which process receives packets, so use eBPF steering or a CDN that has solved it.
6. Start with a short `ma` (max-age) so a rollback is quick, then lengthen.

```nginx
server {
    listen 443 ssl;
    listen 443 quic reuseport;     # nginx 1.25+, reuseport once per address:port
    http2 on;
    http3 on;
    ssl_protocols TLSv1.2 TLSv1.3; # QUIC always uses 1.3
    add_header Alt-Svc 'h3=":443"; ma=300' always;
    quic_retry on;                 # validates addresses, costs 1 RTT; leave off unless attacked
}
```

```bash
sysctl -w net.core.rmem_max=7500000 net.core.wmem_max=7500000
curl --http3-only -sv https://example.com -o /dev/null   # needs curl built with HTTP/3
dig HTTPS example.com +short
```

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| HTTP/3 share stays near zero | UDP 443 closed, or no Alt-Svc | Test with `curl --http3-only` from outside |
| Some users see several seconds of delay | UDP silently dropped, slow fallback | Client races TCP; shorten `ma` |
| Connections die on server reload | Packets reach a process without the state | Connection ID steering, graceful drain |
| Throughput collapses at load, `UdpRcvbufErrors` rising | Receive buffer overflow | Bigger buffers, more sockets, GRO |
| Large packets vanish after setup | Path MTU probing overshot, or a tunnel shrank the path | Cap datagrams at 1,200 bytes; a path that cannot carry even that must fall back to TCP |
| Nothing useful in packet captures | Encryption | Export keys via SSLKEYLOGFILE, or use qlog with qvis |

## What to monitor

HTTP/3 share of requests, fallback rate, handshake failures, time to first byte by protocol and network type, `UdpRcvbufErrors` and `UdpInErrors`, CPU per Gbit/s, and 0-RTT acceptance.

## Level 5

- RFCs 9000 (transport), 9001 (TLS), 9002 (loss recovery), 9114 (HTTP/3), 9369 (QUIC v2).
- "The QUIC Transport Protocol: Design and Internet-Scale Deployment" (SIGCOMM 2017). RFC 8999 lists the few fields that will not change between versions, which is all a middlebox may rely on.
- Source worth reading: quic-go, quiche, msquic.
- Open work: multipath QUIC, kernel and NIC offload, media over QUIC (MoQ). Check the IETF datatracker for current status.
