# "What happens when..." and low-level explanations

These questions test breadth and honesty about depth. Give the whole path in 60-90 seconds, then ask which layer to open.

## What happens when you type a URL

Example: `https://www.example.com/products/phone?color=black#specs`.

**The parts.** Scheme `https`, host `www.example.com`, implied port 443, path `/products/phone`, query `color=black`, fragment `specs` (never sent to the server).

> Source corrections: one source splits the address into scheme, domain, path and "resource". The standard (RFC 3986) has no separate resource part: the whole path plus query identifies the resource. Both source walk-throughs also leave out TLS, which almost every page load uses today.

**The path, step by step.**

1. **Browser input.** Decide search or address. Check the HSTS list: if the host is on it, `http` becomes `https` with no request. A service worker or a fresh entry in the HTTP cache may answer and end the story here.
2. **DNS.** Browser cache, operating system cache, then the configured resolver (perhaps over HTTPS). On a miss the resolver asks a root server, the `.com` servers, then the domain's authoritative servers, and caches by TTL. The answer is A, AAAA, and maybe an HTTPS record that announces HTTP/3. With a CDN, a CNAME or anycast address leads to a nearby edge. The client's resolver recurses for it; the browser itself does not walk the tree.
3. **Connection.** Reuse an open one if possible. Otherwise race IPv6 and IPv4 (Happy Eyeballs). TCP handshake: SYN, SYN-ACK, ACK, one round trip before data. On the local link, ARP or neighbour discovery finds the router's hardware address; home routers translate addresses (NAT); BGP decides the path between networks.
4. **TLS 1.3.** One more round trip: key exchange, certificate, ALPN to choose HTTP/2 or 1.1. The browser checks the chain, name, dates and transparency proofs. With HTTP/3 over QUIC, transport and encryption share one round trip.
5. **Request.** `GET /products/phone?color=black` with host, cookies, accepted encodings, cache validators.
6. **Server side.** Edge cache, then firewall and rate limits, load balancer, gateway, application, caches and databases. Here you can place the whole of system design.
7. **Response.** Status, headers (`Cache-Control`, `Content-Security-Policy`, `Set-Cookie`), compressed HTML, ideally streamed.
8. **Rendering.** HTML to DOM, CSS to CSSOM, both to a render tree, layout, paint, compositing. A preload scanner fetches resources early. A plain `<script>` stops the parser; `defer` runs after parsing in order; `async` runs when ready. CSS blocks rendering, and blocks scripts that follow it.
9. **Afterwards.** Images, fonts, API calls, hydration; the connection stays open for reuse.

**Time budget for a first visit** at 50 ms round trip:

| Step | HTTP/2 over TCP | HTTP/3 |
|---|---|---|
| DNS (resolver has it) | 20 ms | 20 ms |
| Transport and TLS | 100 ms (2 round trips) | 50 ms |
| Request and first byte, 100 ms server time | 150 ms | 150 ms |
| **First byte** | **270 ms** | **220 ms** |

TCP slow start then matters: with an initial window of 10 segments of 1,460 B, the first round trip carries 14.6 KB. Critical HTML that fits in it renders one round trip sooner. An edge at 10 ms cuts the connection part to a fifth. Session resumption with 0-RTT data saves another trip, but such data can be replayed, so use it for safe requests only.

**Where it fails, and what the user sees.** NXDOMAIN or a DNS timeout; connection refused (nothing listens) versus timeout (packets dropped); certificate errors (expired, wrong name, wrong clock); 502 (bad answer from the backend), 503 (overload or no healthy backend), 504 (backend too slow); a blank page from a failed script.

**How to look.** `curl -w '%{time_namelookup} %{time_connect} %{time_appconnect} %{time_starttransfer} %{time_total}\n' -o /dev/null -s URL` prints the stages; browser tools show the waterfall; `dig +trace` shows the DNS walk; `traceroute` or `mtr` the network path. Depth in `sd-networking`.

## Other "what happens when" questions

Same method: name the actors, follow one request, add numbers and one failure.

**You press Play on a streaming service.** The app calls the playback service: account, device, region and licence are checked. It returns a manifest and a ranked list of edge servers. The player gets a DRM licence, fetches the first segments at a modest bitrate, starts at 1-2 s of buffer, then moves up. Position and quality events flow back. The API runs in the cloud while the bytes come from edge servers near you ([Netflix version](http://highscalability.com/blog/2017/12/11/netflix-what-happens-when-you-press-play.html); design in `video.md`).

**You send money to a friend in the same bank.** The app signs a request with an idempotency key. The bank authenticates, checks limits and fraud, and writes two ledger entries in one transaction: debit you, credit them. Both get a notification. No outside network is involved, so it is instant. To another bank, a payment scheme carries a message and settlement follows its own schedule ([Monzo's explanation](https://monzo.com/blog/2018/04/05/how-monzo-to-monzo-payments-work/); see `commerce-and-money.md`).

**Your packets travel to a big site.** Your provider hands them over either through *transit* (paying a carrier that reaches everybody) or *peering* (a direct exchange between two networks, often at an exchange point). BGP announces who can reach which prefixes, and picks routes by policy and path length, not by speed. Large sites peer widely for cost, latency and control ([GitHub's transit and peering](https://githubengineering.com/transit-and-peering-how-your-requests-reach-github/)).

**You stream music.** Tracks are small (3.5 min at 160 kbps = 4.2 MB), so the player prefetches the next one, and gapless playback hides the switch. Stutter then comes mostly from throughput on lossy links. Loss-based congestion control (CUBIC) backs off on every loss, while BBR estimates bandwidth and delay instead ([Spotify and BBR](https://labs.spotify.com/2018/08/31/smoother-streaming-with-bbr/)).

**A process calls `write()`.** Data goes to the page cache and the call returns; the kernel flushes later. A power cut loses it unless `fsync` completed. Databases therefore fsync their log at commit and group many commits in one flush.

## Explaining low-level systems

Definition, mechanism, consequence for design, how to observe it.

**I/O wait.** A CPU never waits for a disk: the kernel suspends the task and runs another. So on Linux `iowait` is counted per CPU as time in which that CPU was *idle* while at least one disk request was outstanding from a task last scheduled on it. It is a kind of idle time, not load. An [experiment on 4 CPUs](http://veithen.github.io/2013/11/18/iowait-linux.html) (2013, updated 2015) shows both traps:

- One task reading a disk flat out gave 82% iowait on one CPU and almost none on the others, about 22% overall. A single blocked task can never show more than 100% / number of CPUs: 25% here, 1.6% on 64 cores. A low figure therefore does not clear the disk.
- Pinning a busy loop to the same CPU took iowait to 0, although the disk was exactly as slow. A falling figure may only mean that the CPU found other work.

So use it as a hint, then check device latency and queue with `iostat -x`, blocked tasks (column `b` in `vmstat`), and pressure in `/proc/pressure/io`.

**Reading operating system monitors.** For each resource ask utilisation, saturation, errors. CPU: `mpstat`, run queue in `vmstat`. Memory: `si/so` swapping and page faults, not "free". Disk: `await` and queue. Network: drops and retransmits (`ss -ti`, `nstat`). Load average on Linux also counts tasks in uninterruptible sleep, so a high load with an idle CPU points at storage. You need two kinds of tool: live ones (`top`) to see what is wrong now, and recorded ones (`sar`) to compare with last Tuesday; without a recorded baseline, no value looks abnormal. Measuring costs something too: a [2006 survey of monitoring tools](https://www.cse.wustl.edu/~jain/cse567-06/ftp/os_monitors/index.html) quotes the `sar` manual's advice to sample no faster than every 5 s, so that the tool does not disturb what it measures. Its tool descriptions (Windows NT to 2003, early Unix) are history.

**Consensus in practice.** Paxos chooses one value when a majority accepts it. Real systems need a log of values, so a stable leader skips the first phase, and each entry costs one round trip to a majority. The hard parts are around the algorithm: disk corruption, membership changes, snapshots, leases for local reads, and testing, which is the theme of Google's [Paxos Made Live](https://research.google.com/archive/paxos_made_live.html). Five nodes survive two failures; more nodes make writes slower, not faster.

**Distributed locks.** A lock with a timeout can expire while its holder is paused (garbage collection, a stalled VM). The holder wakes and writes, although another has the lock. The write can also be late rather than the process: GitHub once saw packets delayed for about 90 s (2012). A check just before writing does not help, because the pause can fall between check and write. A lease alone therefore cannot protect data. Attach a *fencing token*: the lock service gives increasing numbers, and the storage rejects a write with a number lower than one it has seen. If the lock only saves duplicate work, one Redis node is enough, and Redlock on five is wasted effort; if correctness depends on it, use consensus plus fencing, since Redlock relies on clocks and issues no token ([Kleppmann's analysis](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)).

**Transaction isolation.**

| Level | Still possible under the SQL standard | In practice |
|---|---|---|
| Read uncommitted | Dirty reads | PostgreSQL treats it as read committed |
| Read committed | Non-repeatable reads, phantoms, lost updates | Default in PostgreSQL and Oracle |
| Repeatable read | Phantoms | Snapshot isolation in PostgreSQL: no phantoms, but write skew. InnoDB's default, with next-key locks for locking reads |
| Serializable | None | Locks (InnoDB) or conflict detection with aborts (PostgreSQL): the application must retry |

*Write skew*: two doctors each see "2 on call" and both sign off. No row is written twice, so snapshot isolation allows it. Fix with serializable, `SELECT ... FOR UPDATE` on the rows read, or a constraint. Depth in `sd-consistency-transactions` and `sd-databases`.
