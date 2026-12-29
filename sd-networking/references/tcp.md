# TCP: mechanism, throughput, tuning, failure

## TCP in one paragraph

TCP turns an unreliable packet network into an ordered byte stream between two sockets, while sharing the path fairly with others. It provides ordering, retransmission, flow control (do not overrun the receiver) and congestion control (do not overrun the network). It does **not** provide message boundaries, delivery to the application, bounded latency or strong integrity.

**Source corrections**
- TCP cannot guarantee that packets reach the destination. It guarantees that whatever the receiver's application reads is in order without gaps, or that the connection eventually fails.
- Its 16-bit checksum misses some corruption, so bulk storage systems add their own (CRC32C, SHA-256). TLS also catches it. [checksums.md](checksums.md) shows what slips through.
- "UDP is faster" is loose. On a clean, warm path both move at line rate. UDP avoids handshakes and never waits for a lost packet.

## TCP vs UDP

| | TCP | UDP |
|---|---|---|
| Setup | 1 RTT | none |
| Unit | byte stream | datagram, boundaries kept |
| Loss | retransmitted; later data waits | your problem |
| Order | guaranteed | none |
| Congestion control | built in | none: you must add it |
| One to many | no | broadcast, multicast |
| Header | 20-60 bytes | 8 bytes |
| Kernel cost | heavily optimised, NIC offload | more CPU per byte without GSO/GRO |
| Typical use | HTTP/1.1 and 2, databases, SSH, mail | DNS, media, games, QUIC |

Pick TCP unless you can name what you gain. If the gain is "independent streams, fast setup, roaming", that is QUIC ([udp-quic.md](udp-quic.md)).

A better question than "which is faster" is what the application should do with data that arrives late, never, twice or out of order ([TCP vs UDP lesson, 2026](https://algomaster.io/learn/system-design/tcp-vs-udp)). Answer it per message type:

| If a message is... | and you would... | then |
|---|---|---|
| late | still use it | TCP |
| late | throw it away | UDP or QUIC datagrams, with a timestamp so that you *can* |
| lost | need exactly that one | TCP or QUIC streams |
| lost | wait for the next one | UDP |
| out of order, across unrelated items | process each at once | separate QUIC streams, or several TCP connections |
| repeated | do harm | an operation ID in your protocol. **No transport solves this**: a reconnect after a lost reply repeats the request |

## Messages on a byte stream

TCP keeps bytes in order and forgets where your writes ended. Three `write()` calls may arrive as one `read()`, or as five. Code that assumes one read is one message often passes on localhost and fails under load or across a real network.

Use a length prefix (binary protocols), a delimiter (text lines, which then need escaping), or an existing framing such as HTTP/2 or WebSocket.

```python
def recv_exact(sock, n):
    buf = bytearray()
    while len(buf) < n:
        part = sock.recv(n - len(buf))
        if not part:
            raise ConnectionError("closed in the middle of a message")
        buf += part
    return bytes(buf)

def recv_msg(sock, limit=1_000_000):
    size = int.from_bytes(recv_exact(sock, 4), "big")
    if size > limit:                       # never allocate what a stranger asks for
        raise ValueError("message too large")
    return recv_exact(sock, size)
```

The two checks matter most: end of stream inside a message is an error, not a short message, and the length comes from the peer, so cap it. Add a read deadline, or a peer that sends three bytes and stops holds the handler for ever. A real server also needs to treat a close *between* messages as a normal end.

## Handshake and teardown

```
client                               server (LISTEN)
SYN  seq=x, MSS, wscale, SACK  --->  SYN queue entry
     <---  SYN-ACK seq=y, ack=x+1
ACK  ack=y+1, may carry data   --->  moves to accept queue, app calls accept()
```

- **Why three messages:** both sides must prove they received the other's initial sequence number. This also rejects stale duplicates of old SYNs.
- **Two queues.** The SYN queue holds half-open connections (`tcp_max_syn_backlog`). The accept queue holds finished ones waiting for the application, sized `min(listen backlog, somaxconn)`; `somaxconn` is 4096 since Linux 5.4 and was 128 before. If the accept queue fills, Linux drops the final ACK by default and clients see slow connects in 1 s steps. That means the **application** is too slow to accept.
- **SYN flood:** SYN cookies encode state in the sequence number so nothing is stored until the ACK returns.
- **TCP Fast Open** puts data in the SYN on repeat visits. Middlebox problems kept it rare on the public internet, and the data can be replayed.

Teardown takes a FIN and ACK each way. The side that closes **first** enters TIME_WAIT for 60 s on Linux, so late packets cannot corrupt a new connection with the same 5-tuple. Two states to recognise:

| State piling up | Meaning | Fix |
|---|---|---|
| TIME_WAIT | This side closes many short connections | Reuse connections. It uses little memory and matters only when ports run out |
| CLOSE_WAIT | The peer closed and **your application never called close()** | Fix the leak in your code; no sysctl helps |

`tcp_tw_reuse` is 2 by default in current kernels (loopback only). Setting 1 lets outbound connections reuse such ports safely when timestamps are on. `tcp_tw_recycle` broke NATed clients and was removed in Linux 4.12; delete it from old tuning guides.

## Flow control and window scaling

The receiver advertises how many bytes it can still buffer. A sender can have at most `min(cwnd, rwnd)` unacknowledged bytes in flight, so:

```
throughput <= window / RTT
bandwidth-delay product (BDP) = bandwidth × RTT   = window needed to fill the path
```

- Without window scaling the window is capped at 65,535 bytes. At 80 ms: 65,535 / 0.08 = 819 KB/s, about **6.6 Mbit/s** on any link.
- Filling 1 Gbit/s at 80 ms needs 125 MB/s × 0.08 s = **10 MB** in flight.

Linux autotunes up to the third value of `tcp_rmem` and `tcp_wmem`. Setting `SO_RCVBUF` or `SO_SNDBUF` in code **turns autotuning off**, a common reason for one application being slow across regions while iperf is fine.

If the application stops reading, the window drops to zero and the sender stalls. This is TCP backpressure, and it means that a slow consumer looks like a slow network. `ss -ti` shows `rwnd_limited` time at the sender.

## Slow start, loss and congestion control

**Slow start.** A new connection does not know the path capacity. It starts at 10 segments (14,600 bytes with MSS 1460) and doubles each RTT until loss or a threshold.

| RTTs of data | Cumulative bytes | At 80 ms |
|---|---|---|
| 1 | 14.6 KB | 80 ms |
| 2 | 43.8 KB | 160 ms |
| 3 | 102.2 KB | 240 ms |
| 4 | 219 KB | 320 ms |
| 5 | 452.6 KB | 400 ms |
| 6 | 919.8 KB | 480 ms |
| 7 | 1.85 MB | 560 ms |

So 1 MB on a new connection takes about 7 round trips of transfer at 80 ms, whatever the bandwidth. Hence: keep critical responses under about 14 KB, keep connections warm, and terminate close to the user so that slow start runs on a short RTT.

`tcp_slow_start_after_idle=1` (default) shrinks the window again after an idle spell, because the ACK clock has stopped and a full window would leave as one burst. Setting 0 helps bursty traffic on persistent internal connections.

**Why it exists: packet conservation.** In equilibrium a sender puts a new packet in only when an old one has left, and returning ACKs are the clock that says so. A new or idle connection has no ACKs, hence no clock, and slow start is the way to get one going. In October 1986 throughput between two sites 400 yards apart fell from 32 kbit/s to 40 bit/s because senders broke this rule. [Jacobson and Karels (1988)](https://ee.lbl.gov/papers/congavoid.pdf) measured the cure with four transfers sharing a 230.4 kbit/s link:

| | Before | With slow start and congestion avoidance |
|---|---|---|
| Packets sent that were retransmissions | 4,000 of 11,000 | 89 of 8,281 (1%) |
| Link capacity doing useful work | about 75% | nearly all, after a start-up phase |

Design rules from the paper that still hold for any client, queue consumer or RPC layer you write:

- **Increase by a constant, decrease by a factor.** Overload is easy to enter and slow to leave, so multiplicative *increase* overshoots and oscillates.
- **Timeouts need the variation, not only the mean.** RTT spread grows steeply with load. A timer set at 2 × mean copes only up to about 30% load, then resends packets that are merely late and makes the overload worse. Their formula is still the basis of the TCP timer: `RTO = srtt + 4 × rttvar`, with gains of 1/8 for the mean and 1/4 for the deviation.
- **Back off exponentially** when the same item must be resent again.
- **Bursts cause loss.** Senders whose receivers acknowledged only every 5-7 packets sent bursts of that size and lost 1.8% of packets, against 0.5% for the others. This is the case for pacing.
- **Endpoints cannot enforce fairness.** Only the shared queue sees all the flows, which is why routers need active queue management.

What has aged: the paper starts at one packet (now 10) and treats nearly all loss as congestion. On radio links that assumption fails, and it is the opening for BBR.

**Loss detection.** Three duplicate ACKs, or newer time-based RACK, trigger fast retransmit within roughly an RTT. If the last packets of a burst are lost there are no later ACKs to reveal it, so tail loss probes help and otherwise the retransmission timer fires (200 ms floor on Linux). In a data centre with 0.5 ms RTT, one such timeout is a 400-fold latency spike: look for clusters at 200 ms in latency histograms.

**Algorithms**

| Algorithm | Signal | Character | Use |
|---|---|---|---|
| Reno (AIMD) | loss | +1 segment per RTT, halve on loss | theory baseline |
| CUBIC (RFC 9438) | loss | growth by time since last loss, cuts to 70%; Linux default | general |
| BBR | measured bandwidth and min RTT | holds queue short, tolerates random loss | long, lossy or bufferbloated paths, video egress |
| DCTCP | ECN marks, proportional | tiny queues | inside a data centre you fully control, switches configured |

Loss sets a ceiling for loss-based algorithms. The Mathis approximation for Reno:

```
rate ≈ (MSS / RTT) × 1.22 / sqrt(p)
```

At MSS 1460 and RTT 80 ms: p = 0.01% gives 17.8 Mbit/s and p = 1% gives 1.78 Mbit/s. Two readings follow. Rate falls with the square root of loss and linearly with RTT, so a nearby edge helps more than a cleaner link. And CUBIC does better than this at high BDP but has the same character.

BBR is not a free win. Version 1 can be unfair to CUBIC flows and cause heavy retransmission in shallow buffers; later versions address part of this. It needs pacing (built into the TCP stack since Linux 4.13, or use the `fq` qdisc). A/B test it by region and watch retransmits as well as throughput.

**Bufferbloat.** Oversized queues in modems and routers delay everything when full: ping goes from 20 ms to 500 ms during an upload. Fixes are smart queueing (`fq_codel`, CAKE) or a sender that avoids filling queues.

**Incast.** A coordinator asks 200 shards at once, the replies hit one switch port together, packets drop, and some flows wait 200 ms for a timer. Mitigations: limit fan-out concurrency, add jitter, make replies smaller, lower the minimum RTO on internal routes, use DCTCP. Meta's ["Scaling Memcache at Facebook"](https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/nishtala) describes a client-side sliding window on outstanding requests for this reason. It also sends gets over UDP, treating losses as cache misses, and sets and deletes over TCP.

## Head-of-line blocking and small writes

Bytes behind a lost segment sit in the kernel until it arrives, even when they belong to another request. Multiplexing over one TCP connection therefore couples unrelated work ([http.md](http.md)).

**Nagle and delayed ACK.** Nagle holds a small segment while earlier data is unacknowledged. The receiver may delay its ACK by up to about 40 ms hoping to piggyback. A write-write-read pattern hits both and stalls about 40 ms per request. Set `TCP_NODELAY` for request and response protocols (most modern HTTP and RPC libraries already do) **and** write each message with one call or `writev`.

`TCP_NOTSENT_LOWAT` (for example 128 KB) limits unsent data in the kernel so that a server can still reorder priorities at the last moment. Useful for HTTP/2 servers.

## Dead peers and timers

| Situation | What the socket sees | How long by default on Linux |
|---|---|---|
| Peer process dies | FIN or RST at once | an RTT |
| Peer host or path vanishes, data outstanding | retransmission until `tcp_retries2` (15) | about 15 min (924.6 s) |
| Peer vanishes, connection idle | nothing, forever | never, unless keepalive is on |
| Idle with SO_KEEPALIVE | probes after 2 h, 9 × 75 s apart | 7,200 + 675 = 7,875 s |
| Connecting to a black hole | SYN retries | about 131 s on current kernels, 127 s older |

Never rely on these defaults. Use application deadlines, plus `TCP_USER_TIMEOUT` (for example 10-30 s) to bound unacknowledged data, plus keepalive set to 30-60 s where idle connections matter.

A **RST** means someone refused deliberately: no listener, a firewall rejecting, the application closing with unread data, SO_LINGER 0, or a middlebox that lost its state. **Silence** means a drop: a security group, a black hole or a dead host. The difference alone halves the search space.

## Linux settings that matter

Values are starting points for a busy internet-facing proxy with memory to spare. Change one at a time and check the counter in the right-hand comment.

```bash
# /etc/sysctl.d/90-net.conf
net.core.somaxconn = 8192                  # if ListenOverflows rises; app backlog must match
net.ipv4.tcp_max_syn_backlog = 16384       # if half-open drops rise
net.ipv4.ip_local_port_range = 10240 65535 # proxies with many outbound connections; reserve
                                           # listener ports with ip_local_reserved_ports
net.ipv4.tcp_tw_reuse = 1                  # outbound port pressure only
net.core.rmem_max = 16777216               # cap for SO_RCVBUF users
net.core.wmem_max = 16777216
net.ipv4.tcp_rmem = 4096 131072 16777216   # high-BDP paths; current kernels may already allow 32 MB
net.ipv4.tcp_wmem = 4096 16384 16777216
net.ipv4.tcp_slow_start_after_idle = 0     # bursty persistent connections
net.ipv4.tcp_mtu_probing = 1               # recovers from PMTU black holes
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr      # after an A/B test
```

Memory check: 100,000 connections × 16 MB maximum cannot all fill. Autotuning only grows active ones, but `tcp_mem` caps the total, and reaching it causes pruning and drops. Idle kernel cost is a few KB per connection; the application's own buffers and TLS state usually dominate.

Spread accept load over cores with `SO_REUSEPORT`. Draining a listener that uses it can reset connections still queued on it.

## What to monitor

| Counter (`nstat -az`) | Says |
|---|---|
| `TcpRetransSegs` / `TcpOutSegs` | Under 0.1% inside a data centre is healthy; investigate jumps |
| `TcpExtListenOverflows`, `TcpExtListenDrops` | Accept queue full: application slow |
| `TcpExtTCPTimeouts` | RTO events: tail latency |
| `TcpExtTCPAbortOnMemory`, `TcpExtPruneCalled` | Memory pressure |
| `TcpEstabResets`, `TcpOutRsts` | Resets, compare to deploys and idle timeouts |

`ss -ti dst 203.0.113.9` prints per-connection `rtt`, `cwnd`, `retrans`, `delivery_rate`, and time spent `busy`, `rwnd_limited` and `sndbuf_limited`. It answers "network, receiver or sender?" directly.

## Level 5

- Jacobson and Karels, ["Congestion Avoidance and Control"](https://ee.lbl.gov/papers/congavoid.pdf) (1988). Short and readable; the appendices derive the timer arithmetic and the choice of one half for the decrease.
- RFC 9293 (TCP), 9438 (CUBIC), 8985 (RACK-TLP). "BBR: Congestion-Based Congestion Control" (ACM Queue). "Data Center TCP" (SIGCOMM 2010).
- Kernel source: `net/ipv4/tcp_input.c`, `tcp_output.c`, `tcp_cong.c`. packetdrill for scripted protocol tests.
- Open questions: fairness between BBR and CUBIC, L4S and ultra-low queueing on the public internet, and whether data centres should leave TCP (Homa).
