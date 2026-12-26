# In-memory storage

Here RAM holds the **primary** copy and disk exists for recovery. For RAM as a cache over another store, see `sd-caching`; for choosing an engine, `sd-databases`.

## Why it is more than a big buffer pool

A disk database with all pages cached still pays for page indirection, latches, buffer management and lock tables. Removing those is where in-memory engines win (Harizopoulos et al., "OLTP Through the Looking Glass", SIGMOD 2008).

| Technique | Idea | Example |
|---|---|---|
| Direct pointers | No page table; indexes point at rows | Most in-memory engines |
| Latch-free indexes | Skip lists, Bw-tree, adaptive radix tree | MemSQL/SingleStore, SQL Server Hekaton |
| MVCC in memory | Readers never block writers | MemSQL, HANA |
| Serial execution per partition | One thread per shard, no locks | VoltDB, Redis command loop |
| Query compilation | Plans become machine code, since CPU is now the limit | MemSQL, Hekaton, HyPer |

What these cost in practice, from the founders' interview on [MemSQL's architecture](http://highscalability.com/blog/2012/8/14/memsql-architecture-the-fast-mvcc-inmem-lockfree-codegen-and.html) (2012, first release):

- **Compiled plans are slow the first time.** A new query *shape* took 0.5-10 s to compile. Literals are stripped, so later queries of that shape reuse the plan, even after a restart. Warm the plan cache after each deploy, and avoid SQL whose shape varies, such as `IN` lists of changing length (check how your engine treats them).
- **Lock-free skip lists go one way.** An index serves ascending or descending order, not both, and long scans are a little slower than in a B-tree.
- **Full memory stops writes, not reads.** Table memory has its own limit below the server's. Alert well before it.
- **Old row versions** are queued for cleanup when they are made, so no table scan is needed to find them.

**Source correction.** The claim that skip lists are the only efficient structure for range queries is wrong; Bw-trees and adaptive radix trees do it in memory too. The quoted speeds (1.25 million inserts/s on 64 cores) are the vendor's, from a release with single-statement transactions, no sharding and two-table joins.

MemSQL was renamed SingleStore in 2020 and added a disk-based columnstore, so the pure in-memory description applies to its rowstore.

## How it survives a restart

Volatile memory, durable log. [What an in-memory database is and how it persists data](https://medium.com/@denisanikin/what-an-in-memory-database-is-and-how-it-persists-data-efficiently-f43868cff4c1) covers this topic. The mechanism:

1. Apply the change in RAM and append it to a log. Appends are sequential, so even modest disks keep up: 100,000 writes/s of 200 bytes is 20 MB/s.
2. Snapshot periodically, so the log can be cut.
3. Restart: load the snapshot, replay the log after it.

Only logical changes are logged, with no undo or dirty pages, so commits are cheaper than in a disk engine. The commit wait is still one flush, or one replica acknowledgement.

| Durability setting | Lost on crash | Cost |
|---|---|---|
| None | Everything | None |
| Snapshot every N minutes | Up to N minutes | Fork and IO spikes |
| Log, flush each second | ~1 s, a little more under IO stall | Small |
| Log, flush each commit | Nothing acknowledged | One flush per group commit |
| Synchronous replica in another zone | Nothing, unless both fail | One round trip, 0.5-2 ms |

**Read the default before trusting "durable".** MemSQL in 2012 acknowledged a commit once it was in a memory buffer and flushed every few milliseconds; only a buffer size of zero made it wait for disk. Ask every in-memory product the same question: is the acknowledgement sent before or after the flush?

20 MB/s is 1.7 TB of log a day, so snapshot often enough to bound both disk and replay time.

### Redis as the working example

```conf
appendonly yes
appendfsync everysec
save 3600 1 300 100
maxmemory 24gb                 # on a 32-40 GB host
maxmemory-policy noeviction    # primary data: refuse writes instead of dropping keys
min-replicas-to-write 1
min-replicas-max-lag 10
```

- RDB snapshots and AOF rewrites `fork()`. Pages copy on write, so a write-heavy instance may briefly need up to twice its memory. Set `vm.overcommit_memory=1` and leave headroom.
- Replication is asynchronous: an acknowledged write can vanish on failover. `WAIT` narrows the window but doesn't make it strongly consistent.
- Turn off transparent huge pages: they magnify copy-on-write and cause latency spikes.
- **Persistence off plus auto-restart is a trap.** A primary restarts empty, and replicas dutifully sync to empty.

Valkey is the BSD-licensed fork from 2024 with the same model. If you need memory speed with real durability, look at stores that commit to a replicated log before acknowledging (Amazon MemoryDB, or a consensus-based KV).

## Sizing memory

```
RAM per node = (key + value + overhead) x keys / shards x (1 + fragmentation) + buffers + fork headroom
```

100 million items with 20-byte keys, 100-byte values and about 70 bytes of overhead: 190 bytes each, 19 GB. Fragmentation 1.2 makes 22.8 GB; 50% fork headroom makes 34 GB. With one replica, about 68 GB across the cluster. Load a sample of a million real items and measure (`MEMORY USAGE`, `INFO memory`) instead of trusting the formula.

Cut it by packing small objects into hashes with compact encodings, shortening field names, compressing values over about 1 KB, and moving cold items to flash.

**Restart time** is a capacity limit too: 34 GB at 200 MB/s of parse speed is about 3 minutes with no service from that node. Prefer more, smaller shards.

**Cost check.** RAM costs very roughly 20-50 times NVMe per GB. If p99 of 1 ms is good enough, an NVMe store with a warm cache is far cheaper.

## Memcached and slab behaviour

Memcached carves memory into 1 MB pages assigned to size classes. An item uses the smallest chunk that fits, so there is waste inside the chunk, and each class evicts by itself. If item sizes shift, a class can evict heavily while others sit half empty (**slab calcification**). Watch evictions per class (`stats slabs`, `stats items`), enable the automover, and tune the growth factor (`-f 1.08`) when sizes cluster. Quora wrote up its work as [Optimizing Memcached Efficiency](https://quoraengineering.quora.com/Optimizing-Memcached-Efficiency).

## Off-heap and shared memory

In JVM, Ruby, Python and similar runtimes, large in-process datasets make garbage collection slow, and each worker process holds its own copy.

- **Off-heap** (direct buffers, Chronicle Map, RocksDB block cache): the collector doesn't see it. You free it yourself, and leaks don't appear in heap dumps.
- **mmap of a read-only file**: all processes share the page cache, restart is instant, and the kernel evicts under pressure. Formats such as LMDB, Sparkey and FlatBuffers read in place. Beware page faults on the request path: a cold page is a hidden disk read.
- **tmpfs** (`/dev/shm`): files in RAM. Counts against container memory, and is a common cause of puzzling OOM kills.

Airbnb's [Hammerspace](https://medium.com/airbnb-engineering/hammerspace-persistent-concurrent-off-heap-storage-3db39bb04472) is a persistent, concurrent, off-heap example.

Good default for reference data: build a versioned immutable file, ship it through object storage, mmap it, swap the pointer.

## When it is the right primary store

Yes: sessions and presence, rate limits, leaderboards, matching engines and order books (rebuildable from a journal), real-time aggregates, feature serving.

No: data larger than you will pay to hold in RAM twice, long retention, ad hoc analytics on cold history, or where nobody agreed to the loss window.

Real-time analytics with an in-memory rowstore over a columnstore is the theme of [Pandora dashboards](https://engineering.pandora.com/using-memsql-at-pandora-79a86cb09b57) (not opened) and of Cisco's [MemSQL on UCS](https://blogs.cisco.com/datacenter/memsql) announcement, a product post without measurements. The pattern: recent events in memory-optimised tables, history in compressed columnar tables on disk, one SQL query over both, fed from Kafka. Two more listed cases, Tapjoy and Disney with Kinesis, are no longer online. Today ClickHouse, Pinot or Druid would also be on that shortlist (`sd-search-geo-bigdata`).

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Process killed at 60% of RAM | Fork copy-on-write, or cgroup limit counting page cache or tmpfs | Headroom; snapshot on a replica |
| Latency spike on a schedule | Snapshot fork, big key deletion, mass expiry | `UNLINK`, jitter TTLs, split big keys |
| Memory grows while data is flat | Fragmentation, client output buffers, replication backlog | `mem_fragmentation_ratio`, active defrag, buffer limits |
| Data empty after a restart | Persistence off, or wrong data directory mounted | Test a restart; block auto-restart as primary |
| Node swaps | No memory limit | `maxmemory`, no swap for the process |
| Hot shard at 100% of one core | Single-threaded shard with a hot key | Split the key, read replicas, local cache |

## Monitor

Used against limit, RSS/used ratio, evictions (should be zero for primary data), last successful snapshot and its duration, log flush delays, replication lag in bytes and seconds, fork time, p99 command latency, slowest commands, largest keys.

## Further

"Hekaton" (SIGMOD 2013), "The End of an Architectural Era" (VLDB 2007, H-Store), "Speedy Transactions in Multicore In-Memory Databases" (Silo, SOSP 2013). Open question: how far CXL-attached memory pools change the RAM-against-NVMe line.
