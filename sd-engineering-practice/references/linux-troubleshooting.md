# Linux troubleshooting: CPU, memory, disk, network

Mechanisms behind these symptoms are in `linux-os.md`. Fleet-wide metrics and tracing belong to sd-observability.

## Method

1. **State the symptom in user terms** (p99 rose from 80 ms to 900 ms at 14:05), then ask what changed: deploy, config, traffic, data size, neighbour, certificate, cron.
2. **USE for each resource**: Utilisation, Saturation, Errors, over CPU, memory, disk, network, and software pools (threads, connections, descriptors, locks).
3. **On-CPU or off-CPU?** If the process burns CPU, profile it. If it does not, it is waiting; find on what.
4. **Mitigate before diagnosing** when users hurt: roll back, shed, scale. Capture a profile and a thread dump first if that takes under a minute, because a restart destroys the evidence.
5. Change one thing at a time and write down the time of each.

## First minute on a box

```bash
uptime                      # load trend: 1, 5, 15 min
dmesg -T | tail -30         # OOM kills, disk errors, NIC resets
vmstat 1 5                  # r > cores: CPU queue; b: blocked; si/so: swapping; st: steal
mpstat -P ALL 1 3           # one hot core = single-threaded limit or interrupt imbalance
pidstat 1 3                 # which process; add -t threads, -d disk, -w switches
iostat -xz 1 3              # await, aqu-sz (NVMe can show 100 %util and still have room)
free -m                     # look at "available", not "free"
sar -n DEV,TCP,ETCP 1 3     # throughput, connections, retransmits
ss -s; ss -ltnp             # socket totals, listen queues
```

Containers: also read `cpu.stat`, `memory.events` and `*.pressure` under the pod's cgroup. **PSI** (`/proc/pressure/{cpu,memory,io}`) is the best single saturation signal: `some avg10=25` means at least one task was stalled 25% of the last 10 seconds.

## Command map

| Need | Commands |
|---|---|
| Files | `ls -la`, `cd`, `cp -a`, `mv`, `rm`, `mkdir -p`, `find . -size +1G`, `du -xhd1`, `df -hi`, `rsync -a` |
| View, edit | `less +F`, `tail -F`, `head`, `grep -rn`, `sed`, `awk`, `jq`, `vim` |
| Processes | `ps auxf`, `top -H`, `htop`, `kill`, `pgrep -af`, `nice`, `systemctl`, `strace -f -p`, `lsof -p` |
| System | `uname -a`, `lscpu`, `lsblk`, `free`, `journalctl -u svc --since -1h`, `hostnamectl` |
| Users, access | `id`, `useradd`, `usermod -aG`, `passwd`, `chmod`, `chown`, `getfacl`, `sudo -l` |
| Network | `ip a`, `ip r`, `ss`, `dig`, `curl -v`, `mtr`, `tcpdump -ni any port 443`, `nft list ruleset` |
| Packages | `apt`, `dnf`, `apk`, `pacman`; `dpkg -S FILE` / `rpm -qf FILE` for "who owns this file" |

Old to new: `ifconfig` → `ip`, `netstat` → `ss`, `service` → `systemctl`, `nslookup` → `dig`. Caution: `strace` can slow a syscall-heavy process many times over; prefer `perf trace` or bpftrace in production.

## Causes of 100% CPU

First split the time: `top` shows `us` (your code), `sy` (kernel), `si` (softirq), `wa` (idle while I/O is pending, so *not* CPU use), `st` (stolen by the hypervisor).

| Cause | Signature | Confirm | Fix |
|---|---|---|---|
| Infinite loop | One thread at 100% `us`, no progress | Two stack dumps show the same frame | Fix the exit condition; add iteration limits |
| Busy waiting / spin locks | High CPU, low throughput, worse with more threads | `perf top` shows spin or CAS loops | Block, or back off |
| Regex backtracking | Sudden pegging on particular input | Stack inside the regex engine | Linear-time engine (RE2, Rust `regex`), input cap, match timeout |
| Traffic growth | CPU tracks request rate | CPU per request is unchanged | Scale, cache, shed |
| Costlier requests | CPU rises, request rate flat | CPU per request up after a deploy or data growth | Profile diff; look for O(n²), N+1, big JSON |
| Too many runnable tasks | High `cs` and run queue | `vmstat`, `pidstat -w` | Smaller pools |
| Too little memory | `sy` high with `kswapd`, or GC threads hot | `si/so`, memory PSI, GC log | More memory, smaller heap, fix the leak |
| Background jobs | Periodic, aligned with cron, backup, compaction | `systemctl list-timers`, `pidstat` history | Move, throttle with `cpu.weight` |
| Malware | Unknown process, odd outbound traffic, tools that disagree | Compare `/proc` with `ps`; check cron, systemd units, `ld.so.preload` | Isolate, preserve evidence, rebuild; do not clean in place |
| Interrupt load | `si` high on one core | `/proc/interrupts` | Spread queues |
| Lock contention | CPU *below* 100% yet throughput flat | Off-CPU profile, futex time | Reduce shared state |

100% CPU is not a fault in itself: a batch job should use it all. For request serving, queueing delay climbs steeply past about 70-80%, so judge by latency and run queue.

### Regex worked example

`^(a+)+$` against `"a" x n + "!"` tries on the order of 2^n splits. At n = 30 that is ~1.1 billion attempts; at 50 million steps/s, ~21 s for a 31-byte string. One request can hold a core.

### Find the hot code

```bash
perf record -F 99 -g -p $PID -- sleep 30 && perf report   # needs frame pointers or --call-graph dwarf

# JVM: map the hot native thread to a Java stack
top -H -p $PID                     # note TID, e.g. 4242
printf '%x\n' 4242                 # 1092
jstack $PID | grep -A20 'nid=0x1092'   # newer JDKs may print nid in decimal
```

Language profilers: async-profiler or JFR (JVM), `pprof` (Go), `py-spy` (Python), `--cpu-prof` (Node), `dotnet-trace`. Read a **flame graph** by width: wide plateaus on top are where time goes. Horizontal position is not time.

## Memory

| Symptom | Likely cause | Next step |
|---|---|---|
| Exit 137 | cgroup or host OOM | `memory.events`, `dmesg` |
| RSS climbs, managed heap flat | Native memory, thread stacks, allocator fragmentation | JVM Native Memory Tracking; cap glibc arenas with `MALLOC_ARENA_MAX=2` or try jemalloc |
| Heap climbs after every full GC | Leak: unbounded cache, listeners, thread-locals | Two heap dumps, compare dominators |
| Slow everything, `si/so` non-zero | Swapping | Reduce footprint; latency services usually run without swap |
| Free memory near zero | Normal page cache | Nothing |

## Disk

`await` well above the device's norm with a long queue is saturation. Then find who: `pidstat -d`, `iotop`, `biolatency` (bcc). Usual culprits: `fsync`-heavy logging, compaction, exhausted cloud volume burst credits, missing indexes. Tasks in `D` state cannot be killed until the I/O returns.

## Descriptors and ports

- `Too many open files`: check `ls /proc/$PID/fd | wc -l` against `/proc/$PID/limits`. In systemd set `LimitNOFILE=`; shell `ulimit` does not reach services.
- Ephemeral ports: default range 32768-60999 is 28,232 ports per destination IP:port and source IP. TIME_WAIT lasts 60 s, so opening a new connection per call caps near 28,232 / 60 ≈ 470 new connections/s to one destination. Use connection reuse first.
- Many `CLOSE_WAIT` sockets are always an application bug: the peer closed and your code did not.

## Turning findings into monitoring

Alert on user symptoms. Keep these for diagnosis: run queue per core, throttled-period ratio, PSI for memory and I/O, OOM kill count, GC pause and CPU share, disk await, retransmit rate, listen overflows, descriptor use as a percentage of limit, free inodes. Continuous profiling (Parca, Pyroscope, cloud equivalents) at about 1% overhead turns "what changed?" into a diff.

## Going to level 5

Brendan Gregg's *Systems Performance* and *BPF Performance Tools*, his USE method and flame graph pages; the `bcc` and `bpftrace` tool sources; Dick Sites, *Understanding Software Dynamics*, for tail-latency tracing.
