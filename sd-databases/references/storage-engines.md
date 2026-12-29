# Storage engine internals

Contents: The problem · Write-ahead log · Buffer pool and checkpoints · B-tree engines · LSM engines · SSTable anatomy · Compaction · Amplification · B-tree or LSM · Row versions and cleanup · Other designs · Failure modes · Monitoring

## The problem

Memory is fast and volatile; storage is durable, block-based, and much better at sequential than random writes. Every engine answers: how do I make a small change durable cheaply, and how do I find it again? Two families dominate: update pages in place (B-tree) and append then merge (LSM). Both use a log for durability.

## Write-ahead log

Rule: the log record describing a change reaches durable storage before the changed page does, and before commit is acknowledged. Commit then costs one sequential write and flush, while data pages are written lazily.

- **Recovery**: from the last checkpoint, redo logged changes. ARIES-style engines (InnoDB) also undo uncommitted ones; Postgres does not need undo because aborted row versions are simply invisible.
- **LSN**: position in the log. Each page stores the LSN of its last change, so redo is idempotent. Replication, point-in-time recovery and CDC all read this log.
- **Group commit**: many transactions share one flush. At 1 ms per flush a single connection manages about 1,000 commits/s, while 100 concurrent connections can reach tens of thousands.
- **Torn pages**: an 8 KB page may be half written at power loss. Postgres logs a full page image on first change after a checkpoint; InnoDB uses a doublewrite buffer.

What a crash leaves behind, for a transfer that debits one account and credits another (the example of this [2026 ACID lesson](https://algomaster.io/learn/system-design/acid-transactions)):

| Crash happens | After recovery | What the client knows |
|---|---|---|
| Between the two updates | Neither is visible | Connection lost |
| After the commit record is flushed, before the reply | Both are applied | Connection lost |
| After the reply | Both are applied | Success |

> Source corrections: the lesson says that after a crash in mid-transfer the application can safely retry. That is true if the commit did not happen, but the client cannot see whether it did. The first two rows look alike, and in the second a retry moves the money twice. Give the transfer an ID under a unique constraint, in the same transaction, and look it up before retrying (the lifecycle section of `isolation-and-anomalies.md` in sd-consistency-transactions).
> Its transfer also finds accounts by name and does not check the result. If the second `UPDATE` matches no row, the transaction still commits and the money is gone: atomicity covers failures, not updates of zero rows. Address accounts by ID and roll back unless each statement reports exactly one row.

Durability settings and what they cost you in a crash:

| Setting | Loses |
|---|---|
| Postgres `synchronous_commit = on`; InnoDB `innodb_flush_log_at_trx_commit = 1` with `sync_binlog = 1` | Nothing acknowledged (on that node) |
| `synchronous_commit = off` | Up to about 3 × `wal_writer_delay` (600 ms at default); never corrupts. Can be set per transaction |
| InnoDB `= 2` | About 1 s on OS crash or power loss |
| `fsync = off` | Possibly the whole database. Only for throwaway data |
| Cassandra periodic commit log (default, 10 s) | Up to 10 s on that node; relies on other replicas |
| Redis AOF `everysec` | About 1 s |

A disk that lies about flush, or an application that ignores an fsync error, defeats all of this. After a failed fsync, Linux may drop the dirty pages, so retrying is unsafe; Postgres panics and recovers from WAL for this reason.

## Buffer pool and checkpoints

Pages are cached and evicted by an approximation of LRU that resists scans (Postgres clock sweep with small ring buffers for big scans, InnoDB midpoint insertion). A **checkpoint** writes dirty pages so older log can be discarded.

Frequent checkpoints mean short recovery but more page writes and more full-page images. In Postgres, `max_wal_size` at its 1 GB default is too low for busy systems and triggers constant forced checkpoints: raise it to tens of GB, with `checkpoint_timeout` 15 min and `checkpoint_completion_target` 0.9.

Throughput falls off sharply when the working set exceeds memory. If each query touches 10 pages at a 99% hit ratio, it makes 0.1 storage reads; at 95%, 0.5. That is five times the I/O from a change that looks small on a dashboard.

## B-tree engines

Update: find the leaf, change it in the buffer pool, log it, write the page later. Structure and sizing are in [indexing.md](indexing.md#b-tree-mechanics-and-sizing).

Latching uses link pointers (Lehman-Yao) so readers need not lock parents during splits. Write amplification comes from page granularity: a 200 B row change on an 8 KB page that is flushed with only that change is 8,192 ÷ 200 ≈ 41×, plus log, page image or doublewrite. Locality rescues this: 40 changes to one page between checkpoints cost one page write.

InnoDB's change buffer defers secondary index changes for non-cached pages. It helped disks and matters little on SSD (off by default in MySQL 8.4).

## LSM engines

1. Append to the commit log.
2. Insert into the **memtable** (a sorted in-memory structure, often a skip list).
3. When full, freeze it and **flush** to an immutable sorted file, the SSTable. Discard that log segment.
4. **Read**: memtable, then frozen memtables, then SSTables from newest to oldest. Bloom filters skip files that cannot hold the key.
5. **Delete**: write a **tombstone**. Space returns only when compaction meets the tombstone and all older versions.
6. **Compaction** merges files, keeping the newest version of each key.

Used by RocksDB, LevelDB, Cassandra, ScyllaDB, HBase, Bigtable, MyRocks, and under CockroachDB (Pebble) and TiKV. The [original paper](https://www.cs.umb.edu/~poneil/lsmtree.pdf) is by O'Neil et al., 1996.

## SSTable anatomy

- **Data blocks** (4-64 KB), sorted, prefix-compressed, then block-compressed. Larger blocks compress better but cost more per point read.
- **Index block**: first key of each block, a sparse index. Large files use two levels.
- **Filter block**: Bloom filter, around 10 bits per key for 1% false positives.
- **Footer/metadata**: offsets, min/max key and timestamp, tombstone statistics, checksums.

Being immutable, files need no locks to read, can be hard-linked for instant snapshots, and are easy to cache or put in object storage.

## Compaction

| Strategy | Mechanism | Write amp | Read amp | Space amp | Fits |
|---|---|---|---|---|---|
| Size-tiered (STCS) | Merge ~4 files of similar size | Low | High: a key can be in every tier | Temporarily up to ~2× | Write-heavy, few overwrites |
| Leveled (LCS) | Each level is one sorted run, 10× the previous | High | Low: about one file per level | ~1.1× | Read-heavy, updates in place |
| Time-window (TWCS) | Size-tiered within a time bucket; buckets never merge | Low | Low for time queries | Low; whole files expire | TTL'd time series, no out-of-order writes |
| Date-tiered (DTCS) | Windows that grow with age: 1 min, 4 min, 16 min... | Medium | Low for recent data | Low | Nothing new: the predecessor of TWCS, since deprecated |
| FIFO | Drop oldest | Minimal | High | n/a | Caches |
| Unified (UCS, Cassandra 5.0) | One parameter slides between tiered and leveled, with sharded parallelism | Tunable | Tunable | Tunable | New clusters on 5.0+ |

**Leveled, worked.** RocksDB defaults: 64 MB memtable, L1 256 MB, multiplier 10. Capacities are L2 2.56 GB, L3 25.6 GB, L4 256 GB, L5 2.56 TB. A 1 TB dataset reaches L5. Moving a key down one level can rewrite up to 10 bytes for each byte moved, so the worst case is 1 (log) + 1 (flush) + 1 (L0→L1) + 4 × 10 = 43×. Observed values are commonly 10-30×. At 20 MB/s of user writes and 20× that is 400 MB/s of device writes, permanently. Check SSD endurance: 400 MB/s is 34.6 TB a day.

**The same in Cassandra terms** ([ScyllaDB design notes](https://github.com/scylladb/scylla/wiki/SSTable-compaction-and-compaction-strategies), last edited 2019, partly unfinished; check defaults for your version):
- *Size-tiered* groups files whose sizes lie within 0.5-1.5× of the group's average and merges once 4 have gathered, at most 32 at a time. Files under 50 MB share one group.
- *Leveled* uses 160 MB files. Level 1 holds 10 (1.6 GB), level 2 holds 100 (16 GB), level 3 holds 1,000 (160 GB). Files within a level never overlap. Promoting one file rewrites it together with the roughly 12 it overlaps below: 10 by key range plus 2 at the edges.
- Why leveled reads and space look so good: with a multiplier of 10, about 90% of the data sits in the last level (1 ÷ (1 + 0.1 + 0.01 + ...) = 0.9). So around 90% of reads end in one file, and at most about 10% of space is stale versions. The notes quote both figures without explaining them; this is the reason. It assumes the last level is nearly full.
- The bill the notes give is about twice the write I/O of size-tiered. The arithmetic above shows it can be much worse for update-heavy data.

**Choosing by update pattern.** Rows written once: size-tiered, since each row ends up whole in one large file. Rows modified continuously: leveled, because under size-tiered every row stays scattered over the tiers and old versions in the biggest file survive for a long time. Time-ordered with a TTL: time-window. Both other strategies mix old and new data in one file, which destroys the two shortcuts a time series depends on: skipping files by time range, and deleting a whole file once its newest entry expires.

Avoid a manual *major compaction* on size-tiered tables. It leaves one huge file with no peers of similar size, so nothing merges with it for a very long time, and its tombstones stay.

Compaction bandwidth is capped (Cassandra's `compaction_throughput`, 16 MB/s in older defaults). That protects query latency and is also the usual cause of a growing backlog on fast disks: 40 MB/s of flushes at 5× amplification needs 200 MB/s.

Never fill an STCS node beyond about half, since merging the largest tier needs room for a full copy. Leveled needs roughly 10-20% headroom.

**Falling behind.** If ingest exceeds compaction bandwidth, L0 files pile up, reads slow, then the engine throttles writes on purpose (RocksDB slows at 20 L0 files, stops at 36 by default). A stall that comes with no traffic change is compaction debt coming due.

The often-cited [DataStax post on leveled compaction](https://www.datastax.com/blog/leveled-compaction-apache-cassandra) now redirects to an IBM product page (checked December 2026). Use the ScyllaDB notes above or the Cassandra documentation.

## Amplification

Write amplification: bytes written to storage per byte of user data. Read amplification: pages read per query. Space amplification: bytes stored per live byte. The RUM conjecture says you can optimise two of read, update and memory overhead only at the expense of the third. Every tuning option above moves along that surface, so when somebody claims an improvement, ask which of the three paid.

## B-tree or LSM

| | B-tree | LSM |
|---|---|---|
| Point read | One path, predictable | Several files, cut by Bloom filters |
| Range scan | Walk linked leaves | Merge iterators over all runs; Bloom filters do not help (prefix filters may) |
| Write | Random page writes, bounded by cache | Sequential, batched |
| Unique checks | Natural | Needs a read before write |
| Space | Pages 60-90% full, weak compression | Dense, well compressed |
| Tail latency | Checkpoints, vacuum | Compaction, stalls |
| Transactions | Mature locking on pages and ranges | Possible (MyRocks, CockroachDB), with more layers |

"B-tree for reads, LSM for writes" is right to first order. It fails when data fits in RAM (B-tree writes are cheap), when writes are blind upserts (LSM wins by more), and when reads mostly look for absent keys (LSM with filters is excellent). Test with your value sizes: at values over about 1 KB, consider key-value separation.

## Row versions and cleanup

MVCC keeps old versions so readers do not block writers. The versions must be removed, and each design has its own way to fall behind.

**Postgres**: versions live in the table. `VACUUM` reclaims them once no snapshot can see them. Trigger: `50 + 0.2 × rows`. On a 500 M-row table that means about 100 M dead rows first, so set per-table values:

```sql
ALTER TABLE events SET (autovacuum_vacuum_scale_factor = 0.01,
                        autovacuum_vacuum_cost_delay = 1);   -- ~5 M dead rows
```
Cleanup is held back by the *oldest* snapshot: long queries, idle-in-transaction sessions, abandoned replication slots, prepared transactions, standby feedback. Plain vacuum makes space reusable but rarely returns it; `VACUUM FULL` rewrites the table under an exclusive lock, so use `pg_repack` or `pg_squeeze`.

**Wraparound**: transaction IDs are 32-bit, with about 2.1 billion usable before old rows would appear to be in the future. Forced vacuum starts at an age of 200 M by default; if it cannot finish, the database eventually refuses writes. At 5,000 writing transactions/s, 200 M is reached in 40,000 s, about 11 hours. Alert on `age(datfrozenxid)` above 500 M.

**InnoDB**: old versions go to undo logs and purge threads remove them. A long transaction grows the history list, and reads slow as they rebuild old versions. Alert on history list length (above about a million).

**LSM**: old versions disappear in compaction; long snapshots pin them.

Isolation semantics are in sd-consistency-transactions.

## Other designs

- **Bitcask / HaloDB**: hash index of all keys in memory, values in append-only logs. One read per lookup, no range scans, RAM bounded by key count: 1 billion keys × 50 B = 50 GB. Yahoo's [HaloDB](https://yahooeng.tumblr.com/post/178262468576/introducing-halodb-a-fast-embedded-key-value) is an embedded store in this family.
- **Immutable perfect-hash stores**: for read-only batch-built data, a minimal perfect hash needs only 2-3 bits per key. Indeed's [MPH](http://engineering.indeedblog.com/blog/2018/02/indeed-mph/) is an example.
- **Key-value separation** (WiscKey, BlobDB): large values in a log, keys in the LSM. Cuts write amplification, adds a read and garbage collection.
- **Copy-on-write B-trees** (LMDB): no WAL, instant snapshots, one writer.
- **In-memory**: Redis with snapshots plus append log; VoltDB with single-threaded partitions.
- **Columnar**: [olap-columnar.md](olap-columnar.md).
- **Disaggregated** (Aurora, Neon, AlloyDB): compute ships only the log; storage nodes rebuild pages. Removes page writes and checkpoints from compute, and makes every cache miss a network read.
- **Pluggable MySQL engines**: InnoDB default, MyRocks for compression and write volume. MyISAM is not crash-safe.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Table grows though row count is flat | Vacuum blocked or too slow | Find the oldest snapshot; tune per table; repack |
| WAL volume fills the disk | Dead replication slot or failed archiving | Drop the slot; set `max_slot_wal_keep_size` |
| Write latency sawtooth | Checkpoints | Larger `max_wal_size`, spread completion |
| LSM reads degrade after bulk delete | Tombstones scanned before compaction | Compact the range; drop partitions rather than delete rows |
| LSM write stall | Compaction debt | More compaction threads and I/O, less ingest, tiered strategy |
| Crash recovery takes an hour | Checkpoints too far apart | Smaller interval; test recovery time |
| Checksum errors | Storage fault | Stop, fail over, restore; do not "zero damaged pages" on the only copy |

## Monitoring

WAL bytes/s and flush latency, checkpoints requested vs timed, dead tuples and last autovacuum per table, oldest xmin, transaction ID age, history list length, pending compaction bytes, L0 file count, SSTables per read (p99), stall time, measured write amplification (device bytes ÷ user bytes), free space.
