# OS, storage, database and network tuning

Tune after profiling, one change at a time, with a before and after. Modern kernel defaults are good; the wins below exist for specific symptoms. Copying a sysctl list from a blog is a common way to create new problems.

## CPU

### Container CPU limits and throttling

A Kubernetes CPU *limit* becomes a cgroup quota: limit × 100 ms of CPU time in each 100 ms period. With a limit of 2 CPUs and 8 busy threads, the 200 ms budget is spent in 25 ms, then the container is frozen for 75 ms. Average CPU looks modest while p99 gains a 75 ms step.

- Detect: `nr_throttled / nr_periods` in `cpu.stat`, or `container_cpu_cfs_throttled_periods_total`. Above ~1-5% on a latency-sensitive service needs action.
- Fix: match the runtime's parallelism to the limit; raise the limit; or set requests properly and drop CPU limits for trusted workloads (requests still give a fair share under contention). Keep memory limits. For strict isolation use whole-CPU requests with the static CPU manager.
- Runtime awareness: the JVM reads cgroup limits. Go sets `GOMAXPROCS` from the cgroup limit since 1.25; set it by hand (or automaxprocs) before that. Thread pools sized from host cores in other languages need explicit values.
- Worked example, one thread: a request needing 200 ms of CPU under a 0.4 CPU limit runs 40 ms per period and finishes after 440 ms, on an otherwise idle machine. It was throttled in 4 of 5 runnable periods, so the ratio reads 80%.
- Reading the counters: `nr_periods` counts only periods in which the group had something to run, so a mostly idle service can show a high ratio from few events. `throttled_time` sums over threads and is not comparable between services with different thread counts. Prefer the ratio.
- Another route to isolation: [Netflix predictive CPU isolation](https://medium.com/netflix-techblog/predictive-cpu-isolation-of-containers-at-netflix-91f014d856c7).

**When throttling is high but usage is low, suspect the kernel.** [Indeed (2019)](https://engineering.indeedblog.com/blog/2019/12/unthrottled-fixing-cpu-limits-in-the-cloud/) saw tail latency rise after moving to Linux 4.18 while CPU graphs looked normal. Before 4.18, clock skew between cores could expire quota early; one service allocated 4.1 CPUs and using under 0.5 was throttled heavily. The 4.18 patch for that (commit `512ac999d275`, backported to many distribution kernels) caused a second problem: groups with many small, briefly running worker threads were throttled well before spending their quota. They proved it with a small C program mixing busy and mostly sleeping threads, then bisected the kernel. After their fix, one application's worst-case latency fell from over 2 s to 30 ms. The article read here is part 1; the final patch is in part 2 (from memory, merged for 5.4 and backported). On a current kernel, look at thread count and burstiness first.

### Other CPU effects

| Symptom | Cause | Action |
|---|---|---|
| High `system` time | Too many small syscalls, packet rate, page faults | Batch I/O, larger buffers, io_uring, check THP compaction |
| One core pinned in softirq | NIC interrupts on one queue | More RX queues, RSS/RPS, irqbalance |
| High `st` (steal) | Oversold host or burst credits spent | Move or change instance type |
| Two-socket box slower than expected | Remote memory | One process per NUMA node: `numactl --cpunodebind=N --membind=N`, each on its own port. Check `numastat` for misses. If nodes are uneven, interleave instead |
| Pinned workers show multi-millisecond `runqlat` tails | Affinity on a host that runs other work | Unpin, or dedicate the host |
| Throughput drops as threads rise | Context switches, false sharing | Thread count ≈ cores for CPU work; pad hot counters |

vCPU is usually one hyperthread, so 50% utilisation can already be near two-thirds of real capacity. Trust the load test knee, not the CPU percentage.

## Memory

- **Page cache** is not waste. For databases and brokers, free RAM is read performance. Watch `available` and major faults.
- **RSS grows but the heap does not**: allocator fragmentation or per-thread arenas. glibc malloc allows up to 8 × cores arenas on 64-bit. Options: `MALLOC_ARENA_MAX=2`, or jemalloc/tcmalloc/mimalloc via `LD_PRELOAD`, or recycle workers. [Zapier (undated; tested jemalloc 3.5.1 and 5.0.1)](https://zapier.com/engineering/celery-python-jemalloc/) ran 92 Celery processes per host and saw 8-12 GB in swap within hours, with no slowdown: cold, fragmented pages. Preloading jemalloc on canary hosts cut average peak RAM from 38.8 GB to 26.6 GB (3.5.1) and 22.7 GB (5.0.1), about 31% and 41%, with no code change. They call fragmentation a working theory, not a proven cause. It will not help if the live heap is what grows.
- **Forked workers** share pages copy-on-write until written. Reference counting and GC headers dirty them (see [garbage-collection.md](garbage-collection.md)).
- **Transparent huge pages**: help large sequential heaps, and can cause latency spikes through compaction and memory bloat for sparse writers. Redis and several databases advise disabling or `madvise`.
- **Swap**: a latency-sensitive service that swaps is effectively down. Prefer a memory limit and a clean restart. Use pressure (PSI) alerts rather than free memory.
- **OOM kills** (exit 137): the cgroup limit counts heap, native memory, thread stacks and some page cache. Leave 20-30% above the managed heap.
- **Data layout**: arrays of structs of primitives beat pointer graphs since each cache miss costs ~100 ns. Scanning 10 million scattered objects costs up to 1 s in misses alone; the same data contiguous is tens of milliseconds.

**Client memory: replace idle full clients with a thin one.** In [Slack's desktop app (2017)](https://slack.engineering/reducing-slacks-memory-footprint-4480fec7e8eb) every signed-in team ran the whole web app, at about 130 MB (p10) to 960 MB (p99) each; 36% of active users had more than one team and 5% had five or more. Dropping the DOM or packaging part of the existing code saved too little or complicated the main client. They wrote a separate client of about 1,200 lines that shows only badges and notifications, and swap the full one back in when the team is opened. The price is server work: unread state, mention counts and notification rules had to move there. Fits apps with many open but rarely viewed workspaces; one active view gains nothing. The article gives the after-figures only as a chart.

## Storage

| Decision | Guidance |
|---|---|
| Local NVMe vs network volume | Local: ~10x lower latency, lost with the instance. Use when replication lives in the software |
| IOPS vs throughput limits | Volumes cap both, and so does the instance. 16 KB × 3,000 IOPS = 48 MB/s |
| fsync | Durability point. Group commit shares one flush among many transactions |
| Read-ahead | Raise for scans, lower for random reads |
| Free space | SSDs, file systems and LSM trees slow down past ~80-85% full |
| Mount options | `noatime`; scheduler `none` or `mq-deadline` for NVMe |

Failure signs: latency sawtooth = burst credits running out; periodic spikes = checkpoint or compaction, so spread or rate-limit it; regression after a kernel upgrade = benchmark old and new with `fio` using your I/O pattern.

**Kernel upgrade case.** [LinkedIn (2020)](https://engineering.linkedin.com/blog/2020/fixing-linux-filesystem-performance-regressions) was near the end of reimaging tens of thousands of private-cloud servers from kernel 3.10 when p99 of running services jumped whenever another application was deployed on the same host. No resource was exhausted, and stack dumps and `perf` showed nothing.
- They narrowed it by building a test that was fast on the old image and slow on the new (parallel downloads, then `fio`), by noticing that only hosts with rotating root disks suffered, by swapping ext4 for XFS (problem gone), and by bisecting the kernel.
- Cause: ext4 on kernels after 4.5 and before 5.6 handles concurrent sequential I/O on rotating disks badly. NVMe and other file systems were unaffected. Remedy: 5.6 or later, or another file system.
- Two build settings muddied the search: the vendor had switched off the multi-queue SCSI layer, and the multi-queue schedulers were modules, so they were missing when the disk registered and it silently got `noop`. Check `/sys/block/<dev>/queue/scheduler` on real hosts.
- Transferable: put I/O stress tests with a noisy neighbour in the image qualification, and roll out by hardware type. The ext4 bug itself is history for current kernels.

```bash
# database-like: 16 KB mixed random, direct I/O, queue depth 16, report tail
fio --name=db --filename=/data/fio.tmp --size=20G --rw=randrw --rwmixread=70 \
    --bs=16k --iodepth=16 --ioengine=libaio --direct=1 --runtime=120 --time_based \
    --percentile_list=50:99:99.9
```

Volumes generally grow online but do not shrink; downsizing means copying to a new one ([Mixpanel's live downsizing](https://engineering.mixpanel.com/2018/07/31/live-downsizing-google-cloud-pds-for-fun-and-profit/)). Large clusters: balance I/O across drives and nodes ([Uber HDFS](https://eng.uber.com/improving-hdfs-i-o-utilization-for-efficiency/)).

## Database access

Order of attack: rank by total time, read plans, fix indexes, shorten transactions, batch, size the pool, then server parameters.

- Pool: `connections = peak qps × hold time`, capped near 2x DB cores to start. Thousands of direct Postgres connections cost memory and snapshot work, so put a transaction-mode pooler in front.
- Batch writes: 1,000 single-row commits at 1 ms each take 1 s; one multi-row commit takes a few ms.
- Keyset pagination instead of large `OFFSET`, which reads and discards skipped rows.
- Expiry at scale: lazily expired keys hold memory until sampled or touched ([Twitter on Redis key expiration](https://blog.twitter.com/engineering/en_us/topics/infrastructure/2019/improving-key-expiration-in-redis.html)).
- Cross-shard work: batching and co-location dominate ([Dropbox at 10 million rps](https://dropbox.tech/infrastructure/cross-shard-transactions-at-10-million-requests-per-second)).

### Coordination through one row lock

A cluster that coordinates with `SELECT ... FOR UPDATE` on a single row is serial at that row. Extra instances add contenders, not capacity, and slow recovery work can starve useful work.

[eBay's Quartz scheduler (2016)](https://www.ebayinc.com/stories/blogs/tech/performance-tuning-on-quartz-scheduler/) shows the pattern. Under load, triggers piled up while executor threads sat idle. Each instance has a scheduler thread that took one trigger per lock hold and a misfire handler that spent about 1 s repairing 20 rows under the same lock. Once misfires began they fed themselves, and *stopping* instances let the system recover. For 500 jobs on two instances:

| Change | Time |
|---|---|
| Original | ~270 min |
| Take a batch of triggers per lock hold, batch size = executor threads, 1 s window | 36 min |
| Also save serialized job data before taking the lock | 27 min |

General order: batch the work done per acquisition, move everything that does not need the lock outside it, then acquire less often (they propose running all stages of a job in one thread). Beyond that, partition the lock or use `FOR UPDATE SKIP LOCKED` so workers claim different rows. Quartz property names, from memory: `org.quartz.scheduler.batchTriggerAcquisitionMaxCount` and `batchTriggerAcquisitionFireAheadTimeWindow`, with `org.quartz.jobStore.acquireTriggersWithinLock=true` once the batch exceeds 1.

Engines in depth: `sd-databases`.

## Network

### Costs per request
A new HTTPS connection is one round trip for TCP plus one for TLS 1.3 (two for 1.2) before the request. At 80 ms, 160 ms is wasted. Keep-alive, pooling and regional TLS termination remove it.

TCP starts with about 10 segments (~14.6 KB) and doubles each round trip: 100 KB needs 3 round trips, 500 KB needs 6, 1 MB needs 7 (no loss, no window limits). So a small first response matters more than bandwidth on distant links.

### Settings with a clear reason

| Setting | When |
|---|---|
| `net.core.somaxconn` and the app's `listen()` backlog | Accept queue overflows (`nstat -az TcpExtListenOverflows`). The effective value is the smaller |
| `tcp_rmem` / `tcp_wmem` maximum | High bandwidth × delay: 1 Gbps × 80 ms = 10 MB in flight |
| `tcp_congestion_control=bbr` with `fq` | Long or lossy paths. Test fairness and retransmits |
| `ip_local_port_range`, connection reuse | Port exhaustion to one destination: ~28,000 default ports, 60 s TIME_WAIT gives ~470 new connections/s |
| `fq` qdisc with CUBIC | Pacing alone. Dropbox (2017, below) reports up to 15-20% less packet loss |
| `tcp_slow_start_after_idle=0` | Idle keep-alive connections with bursts. "Idle" means one retransmission timeout, which is very short |
| `tcp_mtu_probing=1` | Clients behind paths that drop ICMP, so large packets vanish |
| `tcp_notsent_lowat` | HTTP/2 priorities ignored because low-priority bytes already sit in the socket buffer. May cost throughput |
| `TCP_NODELAY` | Small request-response messages. Nagle plus delayed ACK adds ~40 ms |
| File descriptor limit | Many sockets: "too many open files" |

Do not enable `tcp_tw_recycle`: it broke clients behind NAT and was removed in Linux 4.12. Leave `tcp_timestamps` on; without it, connections accepted through SYN cookies lose window scaling and SACK.

NIC choices also trade latency for throughput: interrupt coalescing and more queues save CPU but add delay; larger rings absorb bursts but press on the cache. Raise them only when `ethtool -S` shows drops. Prefer GRO to LRO. RPS helps when queues are fewer than cores or tunnels defeat the card's hashing.

### Web server
Worker per core, `reuseport`, sendfile or kernel TLS for static bytes, upstream keep-alive, session resumption, modern ciphers with hardware support. The points below come from [Dropbox's edge team (2017)](https://dropbox.tech/infrastructure/optimizing-web-servers-for-high-throughput-and-low-latency), whose nginx proxies carried tens of Gbps along with tens of thousands of latency-sensitive transactions per second. Their first rule is to test each change separately and copy nothing blindly.

| Finding in the profile or trace | Change |
|---|---|
| RSA symbols high | ECDSA P-256 certificate. Their run: 16,885 signs/s against 1,507 for RSA-2048 and 153 for RSA-4096. Odd curves are slower: P-224 gave 6,831 |
| AES high on phones without AES hardware | Offer ChaCha20-Poly1305 and let clients choose |
| `deflate` high | Precompress static files; a faster zlib fork ([compression.md](compression.md)) |
| Regex high | `pcre_jit on` |
| Event loop time has two humps (µs and tens of ms) | Workers block on disk: `aio threads; aio_write on;`, `open_file_cache` |
| `ext4slower` lists access.log | `access_log ... buffer=` or log through syslog |
| First byte late on small responses | A 16 KB TLS record exceeds the initial TCP window, so it needs an extra round trip before it can be decrypted. `ssl_buffer_size 4k` for latency; keep 16k for bulk |

- **Proxy buffering**: on, it frees backend threads early and shields them from slow clients, at the cost of latency and possibly disk I/O. Turn it off per route for streaming, and then the backend must survive slow readers.
- **Session resumption**: tickets need no server memory but the key must be rotated and shared across hosts (accept previous, current and next). A leaked ticket key exposes recorded sessions. A server cache keeps about 256 bytes per session and is hard to share.
- **BBR** at their edge sped up downloads at every percentile, whereas backend work helped mainly users on the fastest links. Median users were limited by TCP behaviour, not by bandwidth.

Source corrections: the guide advises against TLS 1.3, which was a draft then. It has been a standard since 2018 and saves a round trip, so enable it; keep 0-RTT for replay-safe requests only. The guide also treats OCSP stapling as standard. Some authorities have since dropped OCSP (Let's Encrypt in 2025, from memory), so configure stapling only if your certificate names a responder.

```nginx
worker_processes auto;
events { worker_connections 16384; }
http {
  upstream app { server 10.0.0.11:8080; server 10.0.0.12:8080; keepalive 64; }
  server {
    listen 443 ssl reuseport;  http2 on;   # certificates omitted
    location / {
      proxy_pass http://app;
      proxy_http_version 1.1;  proxy_set_header Connection "";   # required for keepalive
      proxy_connect_timeout 1s;  proxy_read_timeout 5s;
    }
  }
}
```

### Prefetching
Fetch in the background before the user asks, when idle and on suitable networks. Track the *used fraction*: wasted prefetch costs data, battery and backend load. Drop it first under overload. Case: [Instagram background prefetching](https://engineering.instagram.com/improving-performance-with-background-data-prefetching-b191acb39898).

## Symptom index

| Symptom | Look at first |
|---|---|
| Latency bump near 40 ms | Nagle with delayed ACK |
| Bump near 200 ms | TCP retransmission timeout |
| Bump near 1 s or 3 s | Lost SYN (accept queue, firewall); DNS at 5 s |
| Steps of up to 100 ms in containers | CPU quota |
| Slow only after idle | Connection closed by a middlebox, slow start, cold code |
| Every N minutes | Cron, GC, checkpoint, compaction, credential refresh |
| p99 jumps when a neighbour deploys, nothing saturated | File system or block layer contention; compare kernels and disk types |
| Fewer instances work better than more | One shared lock or row; see coordination above |

## Monitor

Throttled periods, PSI, run queue per core, steal, major faults, RSS against limit, disk await and queue, volume limits used, retransmit rate, listen overflows, pool waiters, connection age, TLS handshakes/s against requests/s.

Two blind spots noted in [Stackify's metrics overview (2023)](https://stackify.com/application-performance-metrics/): a fleet that autoscales on CPU never shows high CPU, so alert on instance count and cost too; and exceptions that are thrown and swallowed cost time without appearing in the error rate, so count them separately.

## Level 5

Kernel documentation for cgroup v2 and the EEVDF scheduler (which replaced CFS's picking logic from 6.6); Axboe, "Efficient IO with io_uring"; Drepper, "What Every Programmer Should Know About Memory"; Cardwell et al., "BBR"; Leis et al. on NVMe-optimised storage engines.
