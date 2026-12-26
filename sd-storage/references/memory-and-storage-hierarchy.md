# Memory and storage hierarchy

## The hierarchy and its numbers

Orders of magnitude for current server hardware. Measure your own before relying on a factor of two.

| Level | Latency | Typical size | Bandwidth | Survives power loss |
|---|---|---|---|---|
| CPU registers | < 1 ns | Hundreds of bytes | - | No |
| L1 cache | ~1 ns | 32-64 KB per core | TB/s | No |
| L2 cache | ~3-5 ns | 1-2 MB per core | TB/s | No |
| L3 cache | ~10-50 ns | 32 MB to hundreds of MB, shared | Hundreds of GB/s | No |
| DRAM, local socket | ~80-120 ns | 64 GB to several TB | 100-600 GB/s per socket | No |
| DRAM, other socket or CXL | ~150-300 ns | Expandable | Lower | No |
| NVMe SSD read | 50-100 us | 1-60+ TB | 3-14 GB/s | Yes |
| SATA SSD read | ~100-200 us | 1-8 TB | ~550 MB/s | Yes |
| Network block volume | 0.3-1+ ms | To 64 TiB | To 4 GB/s | Yes |
| HDD random read | 8-12 ms | 10-30 TB | 200-280 MB/s sequential | Yes |
| Object storage first byte | Tens to 200 ms | Unbounded | Scales with parallelism | Yes |
| Tape or archive class | Minutes to hours | Unbounded | ~400 MB/s per drive once loaded | Yes |

Useful ratios: DRAM to NVMe is about 1,000x, NVMe to HDD about 100x. So hit rate dominates. Average latency with a 100 us miss: at 99% hits, `0.99 x 0.1 + 0.01 x 100 = 1.1 us`; at 90%, `10.1 us`. Losing nine points of hit rate costs 9x.

Whether to cache in RAM is an economic question. The **five-minute rule** (Gray and Putzolu, 1987, revisited every decade) says: keep a page in memory if it is re-read more often than the interval where RAM rent equals the disk access cost.

```
break-even seconds = (pages per MB of RAM / IOPS per disk) x (price per disk / price per MB of RAM)
```

Sizes and prices change; the method doesn't.

Remote secondary storage (object store, another site) is the bottom layer: huge, cheap, and reached over a network that fails independently.

## RAM and ROM types

| Type | How it stores a bit | Role |
|---|---|---|
| SRAM | Six-transistor latch, no refresh | CPU caches: fast, large per bit, expensive |
| DRAM | Capacitor plus transistor, refreshed about every 64 ms | Main memory |
| DDR4 | 1.2 V, up to 3200 MT/s standard | Previous server generation |
| DDR5 | 1.1 V, from 4800 MT/s, two independent 32-bit subchannels per module | Current servers |
| HBM | Stacked DRAM beside the processor | GPUs and accelerators |
| ROM / flash ROM | Non-volatile | Firmware, BIOS/UEFI: initialises hardware, then loads the OS |

DDR5 improved bandwidth far more than latency. A pointer-chasing workload gains little from it; a scan gains a lot. Compare modules by true latency, `CL x 2000 / MT/s`: DDR4-3200 CL22 is 13.75 ns, DDR5-4800 CL40 is 16.7 ns.

Use ECC for servers. DDR5 on-die ECC corrects cells inside the chip and does not protect the bus, so it doesn't replace ECC modules. Rising correctable errors on one DIMM (`edac-util`, `rasdaemon`) predict failure: drain and replace.

NUMA matters above one socket: remote memory costs roughly 1.5-2x. Symptom: one database process slower on larger machines. Fix with one instance per node or interleaved allocation (`numactl --interleave=all`).

Intel Optane persistent memory was discontinued in 2022. Designs built on it need a new plan, usually NVMe with a battery-backed log.

## Device behaviour

### HDD

Average rotational delay at 7,200 rpm is half a turn: `60 / 7200 / 2 = 4.17 ms`. Add 4-8 ms of seek and you get about 80-150 random IOPS, whatever the capacity. Sequential is 200+ MB/s. A 4 KB random read workload at 120 IOPS moves 0.48 MB/s, some 400x slower than streaming the same disk.

Consequence: batch, append, and read large extents. HDFS-style 128 MB blocks and log-structured writes exist for this.

SMR drives overlap tracks and need sequential writes per zone. A drive-managed SMR disk in a RAID rebuild can slow to a few MB/s and get kicked out of the array. Check the model before buying.

### SSD

NAND programs in **pages** (often 16 KB) and erases in **blocks** (megabytes). Nothing is overwritten in place: the flash translation layer writes elsewhere and garbage-collects later. From this follow:

- **Write amplification** (bytes programmed / bytes sent by host). Small random writes on a full drive can reach 3-10x; sequential writes stay near 1x.
- **Latency cliffs.** Fresh drives look superb; after the cache and spare area fill, p99 rises. Benchmark in steady state, after writing the capacity at least twice.
- **Wear.** Endurance is given in DWPD or TBW. 3.84 TB at 1 DWPD for 5 years is `3.84 x 365 x 5 = 7,008 TB`. A steady 500 MB/s is 43.2 TB/day, or 11 DWPD on that drive: it would be worn out in under six months.
- **TRIM** tells the drive which pages are free. Prefer periodic `fstrim` to the `discard` mount option.
- **Overprovision** by leaving 10-20% unpartitioned for write-heavy loads.

| Cell | Bits | Rough P/E cycles | Use |
|---|---|---|---|
| SLC | 1 | ~50,000-100,000 | Caches, special devices |
| TLC | 3 | ~1,000-5,000 | Mainstream servers |
| QLC | 4 | ~300-1,500 | Read-heavy, capacity |

USB sticks and SD cards use weak controllers, minimal wear levelling and no power-loss protection. Never put a database or a busy log on one; it is the usual cause of dead Raspberry Pi deployments.

**Power-loss protection** (capacitors) is the feature separating enterprise drives. With it the drive can acknowledge a flush from its own RAM in about 10-20 us; a consumer drive must program NAND, taking hundreds of microseconds to milliseconds.

## Crash safety and fsync

`write()` copies to the page cache and returns. The kernel flushes later, by default when data is about 30 s old. Until `fsync()` succeeds, a power cut loses it.

Replacing a file safely:

```python
import os
def atomic_write(path, data: bytes):
    d = os.path.dirname(path) or "."
    tmp = path + ".tmp"
    fd = os.open(tmp, os.O_WRONLY | os.O_CREAT | os.O_TRUNC, 0o644)
    try:
        view = memoryview(data)
        while view:
            view = view[os.write(fd, view):]   # write() may be partial
        os.fsync(fd)                            # bytes durable before the name
    finally:
        os.close(fd)
    os.replace(tmp, path)                       # atomic in one file system
    dfd = os.open(d, os.O_RDONLY)
    try: os.fsync(dfd)                          # makes the rename durable (POSIX)
    finally: os.close(dfd)
```

Facts that surprise people:
- **A failed fsync can't be retried.** On Linux the dirty pages may be marked clean after the error, so a second call reports success for lost data. PostgreSQL changed to panic and replay its log. Do likewise: treat it as fatal.
- **Atomic rename is not durable rename**; hence the directory fsync.
- **Torn pages.** An 8 or 16 KB database page over 4 KB device writes can be half-written. Databases defend with full-page images or a doublewrite buffer.
- **Group commit** buys throughput: at 1 ms per flush one commit per flush gives 1,000/s, 50 per flush gives 50,000/s.
- **`O_DIRECT` skips the page cache, not the drive cache.** You still need a flush.

## Diagnosing slow storage

Work down: is it storage at all, then which limit.

```bash
iostat -xz 1            # r_await/w_await ms, aqu-sz, rareq-sz, %util
cat /proc/pressure/io   # share of time tasks stalled on IO
biolatency-bpfcc -D     # latency histogram per disk (bcc tools)
fio --name=rr --filename=/data/t --size=20G --direct=1 --ioengine=io_uring \
    --rw=randread --bs=4k --iodepth=32 --numjobs=4 --time_based --runtime=120 --group_reporting
fio --name=commit --filename=/data/t2 --size=2G --bs=8k --rw=write --fdatasync=1 --runtime=60 --time_based
```

The second fio job predicts database commit latency better than any IOPS headline. Point fio only at a scratch file: aimed at a raw device it destroys data.

- `%util` at 100 means "at least one IO was in flight", not saturation, on NVMe that serves many in parallel. Trust latency against queue depth.
- High latency, low queue: slow device or throttled volume.
- High latency, high queue: too much offered load.
- Low latency, slow app: too little concurrency, or many small synchronous calls.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Periodic multi-second stalls | Large dirty page-cache flush | Lower `vm.dirty_background_bytes`, `vm.dirty_bytes` |
| p99 worsens over weeks | SSD nearly full, GC pressure | Overprovision, trim, move writes |
| One replica slow, no errors | Drive "limping" on internal retries | Alert on latency relative to peers; eject early |
| Whole batch of SSDs fails together | Same model, same age, same wear or firmware bug | Mix batches; track firmware |
| Machine swaps, everything crawls | Working set above RAM | Cap memory, fix leak, add RAM |

## Monitor

SMART/NVMe health: percentage used, media errors, available spare, reallocated and pending sectors. Per-drive latency against its peers. ECC corrected errors per DIMM. PSI for IO and memory. Dirty bytes.

## Further

"What Every Programmer Should Know About Memory" (Drepper), "The Tail at Scale" (Dean and Barroso), "Can Applications Recover from fsync Failures?" (ATC 2020), "All File Systems Are Not Created Equal" (OSDI 2014) on crash consistency, and the NVMe specification for zoned namespaces and flexible data placement.
