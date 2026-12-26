# Linux and operating system fundamentals

For symptoms on a live machine (CPU at 100%, memory pressure, slow disk) read `linux-troubleshooting.md`. This file explains the machinery.

Contents: Map of the kernel · Program to process · Processes and threads · Scheduling and CPU limits · Virtual memory · IPC · Signals and shutdown · I/O models · Packet path · Byte order · Boot · File system · Permissions · Server roles

## Map of the kernel

Five subsystems, and the design question each one answers:

| Subsystem | Contents | System design question |
|---|---|---|
| System interface | syscalls, drivers, buses, interrupts | How often do we cross the user/kernel boundary? |
| Process | scheduler, threads, synchronisation, cgroups | How many runnable threads per core? What is the CPU quota? |
| Memory | virtual memory, page cache, slab, reclaim | Does the working set fit? Who gets killed when it does not? |
| Network | sockets, TCP/IP, qdisc, NIC drivers | Where do packets queue, and where do they drop? |
| Storage | VFS, file systems, block layer, I/O schedulers | When is a write durable? |

A syscall costs roughly 100 ns to 1 µs (more with speculative-execution mitigations). At 1M small operations per second that is a core or more spent only on crossings, which is why batching (`writev`, `sendmmsg`, `io_uring`) and vDSO calls (`clock_gettime`) exist.

## From program file to running process

1. The shell or desktop calls `fork`/`clone` (or `posix_spawn`), then `execve(path, argv, envp)`.
2. The kernel reads the header: ELF, or `#!` for a script. It maps segments (`.text` read-execute, `.data`/`.bss` read-write) rather than copying the whole file. Pages arrive on first touch through page faults.
3. For a dynamic binary the kernel starts the loader `ld.so`, which finds shared libraries (`RPATH`, `LD_LIBRARY_PATH`, `/etc/ld.so.cache`), maps them, and resolves symbols through GOT/PLT.
4. The C runtime runs initialisers, then `main`. Managed runtimes now boot their VM: heap reservation, class loading, JIT threads.
5. On exit the kernel closes descriptors, frees memory and keeps a zombie entry until the parent calls `wait`.

Consequences:
- **Cold start** is page faults + linking + runtime init + application init. The last is usually the largest. Measure before moving to a "faster" language.
- `error while loading shared libraries` is step 3. Diagnose with `ldd` (not on untrusted binaries, it may execute them) or `LD_DEBUG=libs`.
- A glibc binary in an Alpine (musl) image fails with a misleading "not found": the missing file is the loader, not the program.
- Zombies pile up when PID 1 in a container never reaps. Run `tini` or `docker run --init`.

## Processes and threads

Linux schedules *tasks*. A process and a thread are both created by `clone()`; flags decide what is shared.

| | Process | Thread | Coroutine / virtual thread |
|---|---|---|---|
| Address space | Own (copy-on-write after fork) | Shared | Shared |
| Own state | PID, fd table, page tables | Stack, registers, TLS, TID | Small growable stack |
| Creation cost | ~100 µs to ms, grows with page tables | ~10-30 µs | below ~1 µs |
| Stack | n/a | 8 MiB virtual by default in glibc; 1 MiB typical JVM | Go starts at 2 KiB |
| A crash kills | Itself | The entire process | Usually the entire process |
| Switch | Kernel, plus address-space change | Kernel | User space, ~100-200 ns |

A direct kernel context switch is about 1-3 µs. The indirect cost (cold caches and TLB) often exceeds it. Same-process thread switches avoid the page-table change; with PCID the TLB need not be flushed on process switches either, so the gap is smaller than textbooks suggest.

**Choosing**
- Isolation, untrusted code, leaky libraries, or a global interpreter lock: processes (Postgres backends, Chrome site isolation, gunicorn workers).
- Shared mutable state with CPU parallelism: threads.
- Tens of thousands of mostly waiting connections: event loop, goroutines or virtual threads.

**Source correction**: Chrome is often described as one process per tab. It isolates by *site*: cross-site iframes get their own process, and same-site tabs may share one under memory pressure.

**fork traps**: after `fork` in a multithreaded process only the calling thread survives, so a mutex held by another thread stays locked forever. Call only async-signal-safe functions until `exec`. A 60 GB Redis forking to snapshot must copy about 120 MB of page-table entries (60 GiB / 4 KiB x 8 B), which can stall tens to hundreds of milliseconds, and heavy writes during the snapshot can approach double the memory.

## Scheduling and CPU limits

The default policy shares CPU by weight. EEVDF replaced the CFS pick logic starting with kernel 6.6. `nice` and cgroup `cpu.weight` change shares only under contention. Real-time classes (`SCHED_FIFO`) can starve everything, including the shell you would need for the fix.

**cgroup quota throttling** is the most common surprise in containers. `cpu.max = "200000 100000"` allows 200 ms of CPU per 100 ms period (a limit of 2 cores).

> 16 busy threads consume 200 ms of CPU in 12.5 ms of wall time. All are then frozen for the other 87.5 ms. Average CPU looks normal, p99 latency gains ~88 ms steps.

Check `cpu.stat`: `nr_throttled / nr_periods`. Fixes, in order: size runtime thread pools to the quota (`GOMAXPROCS`, `-XX:ActiveProcessorCount`; recent JVMs and Go 1.25+ read cgroup limits themselves), raise the limit, or drop CPU limits and rely on requests/weights where cluster policy permits.

**Load average** counts runnable *and* uninterruptible (`D` state) tasks. A load of 60 on 16 cores with idle CPU means blocked I/O, commonly NFS or a failing disk.

## Virtual memory

### Paging versus segmentation

- **Paging** cuts the address space into fixed pages mapped to physical frames. There is no external fragmentation; the cost is internal fragmentation (on average half a page per region) and the page tables.
- **Segmentation** uses variable-length regions (base + limit) that match logical units. It protects and shares nicely but fragments physical memory.
- x86-64 Linux is purely paged: segment bases are zero except `FS`/`GS`, used for thread-local and per-CPU data. The "segments" in an ELF file or in `segmentation fault` are regions enforced by page permissions.

### Translation on x86-64

A 48-bit virtual address is four 9-bit indexes plus a 12-bit offset (9x4+12 = 48). Five-level tables extend this to 57 bits. A TLB miss walks up to four levels, each possibly a cache miss.

- A single flat table for 48 bits would be 2^36 entries x 8 B = 512 GiB per process; the tree stores only populated branches.
- **TLB reach**: 1,536 entries x 4 KiB = 6 MiB; with 2 MiB pages, 3 GiB. Large heaps and buffer pools therefore gain from huge pages.
- **Page tables cost memory too**: mapping 64 GiB with 4 KiB pages needs 16.8M entries x 8 B = 128 MiB *per process*. 500 database backends each touching all of a 64 GiB shared buffer would need ~62 GiB of page tables. With 2 MiB pages it is 256 KiB each.

Use explicit huge pages (`vm.nr_hugepages`) for database buffers. Transparent huge pages set to `always` can cause latency spikes from compaction and larger copy-on-write; many datastores recommend `madvise` or `never`. Check the vendor's current guidance.

### Overcommit, page cache and the OOM killer

- `malloc` reserves addresses. Memory is committed at first write, so allocation success proves nothing. `vm.overcommit_memory=2` makes it strict.
- **RSS** double-counts shared pages; use **PSS** (`/proc/PID/smaps_rollup`) to sum across processes.
- "Free" memory should be near zero on a healthy server, since the page cache uses it. Watch `MemAvailable`.
- When reclaim fails the OOM killer picks by `oom_score` (mostly RSS) plus `oom_score_adj`. In a cgroup, exceeding `memory.max` kills inside that cgroup: exit code 137 (128 + SIGKILL 9).
- The page cache counts toward the cgroup. `memory.high` throttles and reclaims before the hard limit.
- `write()` returning means the bytes are in the page cache. Durability requires `fsync` on the file, and on the directory after a rename. After a failed `fsync`, do not simply retry: Linux may have marked those pages clean.

## Inter-process communication

| Mechanism | Shape | Fits | Traps |
|---|---|---|---|
| Pipe / FIFO | One-way byte stream, 64 KiB default buffer | Shell pipelines, parent-child | Writes above `PIPE_BUF` (4,096 B) can interleave; reader exit gives `SIGPIPE` |
| Unix domain socket | Two-way, stream or datagram | Sidecars, local databases, Docker | Can pass file descriptors and verify peer credentials |
| Message queue (POSIX/SysV) | Discrete, prioritised messages | Small local work hand-off | Low default limits; a broker is usually better |
| Signal | A number | Lifecycle control | Standard signals coalesce; tiny set of safe functions in handlers |
| Semaphore | Counter with blocking wait | Limiting or ordering across processes | Not released when the holder dies (robust mutexes solve this) |
| Shared memory (`mmap`, `shm_open`) | Common pages | Highest throughput, zero copy | You supply synchronisation; pointers are not portable between mappings |
| `eventfd` / futex | Wakeup primitive | Pairing with shared memory | Rarely used directly |
| Loopback TCP | Network API | When it may move to another host | Slower than a Unix socket, uses ports |

Default choice: Unix socket with a framed protocol. Move to a shared-memory ring buffer only after profiling shows copies dominate.

**Source correction**: a pipe is not inherently stdout-to-stdin. It is a pair of descriptors; the shell chooses to attach them that way.

## Signals and graceful shutdown

`SIGTERM` asks, `SIGKILL` cannot be caught, `SIGHUP` conventionally reloads, `SIGINT` is Ctrl+C, `SIGSEGV` is an invalid memory access.

PID 1 gets no default signal actions. If a container's entrypoint is a shell script, the shell swallows `SIGTERM` and the app is killed at the grace deadline. Use `exec` form:

```dockerfile
ENTRYPOINT ["/app/server"]      # not: ENTRYPOINT /app/server
```

Shutdown order: fail readiness, keep serving for a few seconds while load balancers notice, stop accepting, drain in-flight work, flush telemetry, close pools, exit before the grace period (Kubernetes default 30 s).

## I/O models

| Model | Cost | Used by |
|---|---|---|
| Blocking, one thread per connection | Simple; stack and switch per connection | Classic Java, Apache prefork |
| Readiness (`epoll`) | One thread watches many sockets; you do the read | nginx, Node.js, Redis, Netty |
| Completion (`io_uring`) | Submit and reap through shared rings, few syscalls, also covers files | Newer storage engines and proxies |

`epoll` does not work for regular files (they always report ready), so event-loop runtimes send file I/O to a thread pool. `io_uring` has had a notable run of kernel vulnerabilities; some platforms and container seccomp profiles block it.

## How data travels between two applications

Send: `write()` copies into the socket send buffer → TCP segments it → IP → qdisc (shaping, fairness) → driver places descriptors in the TX ring → NIC reads by DMA.

Receive: NIC writes by DMA to the RX ring → hard interrupt → NAPI polling in softirq context → IP/TCP → socket receive buffer → `read()` copies to user space.

Where it queues or drops, and how to see it:

| Point | Evidence | Fix |
|---|---|---|
| RX ring | `ethtool -S` drops/missed | `ethtool -G` larger ring, more queues |
| softirq backlog | `/proc/net/softnet_stat` columns 2-3 | RSS/RPS across cores, raise `netdev_budget` |
| Accept queue | `nstat -az TcpExtListenOverflows`; `ss -ltn` Recv-Q near Send-Q | Accept faster; raise both `somaxconn` (4096 since kernel 5.4) and the app's backlog |
| Receive buffer | zero-window advertisements, high Recv-Q | Application reads too slowly |
| Send buffer | high Send-Q, retransmits in `ss -ti` | Path or peer is slow |

Copies saved: `sendfile`/`splice` moves page cache to socket (how Kafka serves plaintext consumers; user-space TLS removes this benefit). Kernel bypass (DPDK) and XDP go further.

**Source correction**: `ksoftirqd` does not handle every packet. Softirqs normally run on interrupt exit; `ksoftirqd` takes over only when work persists. Seeing it hot in `top` means receive load exceeds the inline budget, often because one core gets all interrupts.

## Byte order

`0x12345678` in memory: little-endian `78 56 34 12`, big-endian `12 34 56 78`.

- x86-64, and ARM and RISC-V as commonly run, are little-endian. IBM z is big-endian. Network headers are big-endian: use `htons`/`ntohl`.
- **Source correction**: file formats are not generally big-endian. PNG, Java class files and SQLite are; Parquet, ZIP and protobuf fixed-width fields are little-endian. Read the format's spec.
- **Design use**: in a byte-ordered key-value store (RocksDB, FoundationDB, Bigtable style) encode integer key parts big-endian so lexicographic order equals numeric order. Flip the sign bit for signed values; subtract from the maximum for newest-first timestamps.
- Never write a raw struct to disk or wire: byte order, padding and type widths all leak.

## Boot process

1. **Firmware** (UEFI, or legacy BIOS) runs self-tests and initialises devices.
2. It selects a boot entry: disk, network (PXE/HTTP), or removable media. Secure Boot checks signatures.
3. **Boot loader** (GRUB, systemd-boot) loads the kernel and the initramfs, and passes the command line.
4. **Kernel** decompresses, sets up memory, scheduler and drivers, then runs `/init` in the **initramfs**, which loads the modules needed to reach the real root (RAID, LUKS, LVM), mounts it and switches to it.
5. **systemd** starts as PID 1, reads units, and works toward `default.target` (usually an alias of `multi-user.target` or `graphical.target`), starting units in parallel by dependency.
6. Services, then login prompt or display manager.

**Source correction**: the source lists the kernel as if already loaded when GRUB finishes and has systemd probing the hardware. GRUB loads the kernel; the kernel enumerates devices; `systemd-udevd` reacts to its events.

Practical use: `systemd-analyze critical-chain` and `blame` for slow boots; `journalctl -b -1 -p err` for the previous boot. For autoscaling, instance boot plus image pull plus app warm-up is your reaction time: bake images and trim units. Fails before step 5: use the console, a rescue target, or `init=/bin/bash`.

## File system layout

Everything hangs from `/`. The Filesystem Hierarchy Standard names the places:

| Path | Holds | Operational note |
|---|---|---|
| `/etc` | Host configuration | Belongs in config management |
| `/var` | Logs, queues, databases, container layers | Give it its own volume: a full root disk breaks everything |
| `/usr` | Distribution programs and libraries | Read-only on immutable systems; `/bin` is now usually a link into it |
| `/opt`, `/usr/local` | Vendor and local software | |
| `/home`, `/root` | User data | |
| `/tmp`, `/run` | Temporary, runtime state | Often tmpfs, so uses RAM and vanishes at boot |
| `/proc`, `/sys` | Kernel views | Not on disk; tuning lives here |
| `/dev` | Devices | |
| `/boot`, `/mnt`, `/media` | Kernel images, mount points | A full `/boot` blocks kernel updates |

**Source correction**: the 1994 document was named FSSTND; the name FHS came with version 2.0 later in the decade. FHS 3.0 (2015) is the last release.

An **inode** holds metadata and block pointers; a directory maps names to inodes. So:
- Hard links share an inode, cannot cross file systems. Symlinks store a path and can dangle.
- `rename()` within one file system is atomic. Safe replace is: write temp, `fsync`, rename, `fsync` directory.
- **Disk full but `du` disagrees with `df`**: a deleted file is still open. Find it with `lsof +L1`, then restart or signal the process.
- **"No space left" with free bytes**: inodes exhausted. Check `df -i`.
- ext4 is the safe default; XFS for large files and parallel writes; ZFS/Btrfs for checksums and snapshots. Copy-on-write file systems fragment under random database writes.

## Permissions

Mode bits are three triplets, owner/group/other, `r=4 w=2 x=1`: `640` = `rw- r-- ---`.

| Bit | On a file | On a directory |
|---|---|---|
| r | Read content | List names |
| w | Change content | Create, delete, rename entries (needs x as well) |
| x | Execute | Enter and reach entries |

What people get wrong:
- **Deletion is governed by the directory**, not the file. A read-only file in a writable directory can be deleted; the sticky bit (`/tmp`, 1777) restricts it to owners.
- **Only the first matching class applies.** An owner with `---` is denied even if group has `rwx`.
- `umask` removes bits: 666 with umask 022 gives 644, directories 755.
- setuid runs as the file owner; setgid on a directory makes new files inherit its group. Audit: `find / -perm -4000 -type f`.
- Access also needs `x` on every parent. `namei -l /path/to/file` shows the whole chain.
- Above mode bits: POSIX ACLs (a trailing `+` in `ls -l`), capabilities (`setcap cap_net_bind_service=+ep` instead of root for port 80), SELinux/AppArmor (check `ausearch -m avc` when modes look right but access fails).

Containers: UIDs are plain numbers shared with the host unless user namespaces are on. A volume owned by UID 0 is unwritable to an app running as 1000: set `fsGroup` or chown at build, never `chmod 777`.

## Server roles

| Role | Job | Typical software | Main concern |
|---|---|---|---|
| Web server | Serves HTTP content, terminates TLS | nginx, Apache, Caddy | Connections, TLS CPU |
| Mail server | SMTP transfer, IMAP access | Postfix, Dovecot | Reputation: SPF, DKIM, DMARC. Usually buy, not run |
| DNS server | Authoritative or recursive naming | BIND, NSD, Unbound, CoreDNS | TTLs, amplification abuse |
| Proxy | Intermediary for clients (forward) or servers (reverse) | Squid, Envoy, HAProxy | Timeouts, header trust |
| FTP server | File transfer | vsftpd | Plain FTP is unencrypted: use SFTP or object storage uploads |
| Origin server | Source of truth behind a CDN | Any | Shield it: cache-miss storms, block direct access |

A role is software, not a machine; one host can play several. Depth: sd-networking and sd-traffic-management.

## Level 5: where to go next

- `man7.org` pages, especially `clone(2)`, `epoll(7)`, `cgroups(7)`, `capabilities(7)`; kernel `Documentation/`.
- Kerrisk, *The Linux Programming Interface*; Gregg, *Systems Performance*; Arpaci-Dusseau, *Operating Systems: Three Easy Pieces* (free online); Drepper, *What Every Programmer Should Know About Memory*.
- Open areas: `sched_ext` (schedulers in BPF), memory tiering over CXL, `io_uring` security.
