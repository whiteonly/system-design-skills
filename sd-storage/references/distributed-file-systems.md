# Distributed file systems

Contents: shared anatomy, GFS, HDFS, Ceph, others, choosing, HDFS vs object storage, failure modes, monitoring.

## Shared anatomy

Every one answers four questions:

1. **Where is the metadata?** One server's memory (GFS, HDFS), a scalable database (Colossus, Tectonic), dedicated metadata servers (CephFS, Lustre), or computed instead of stored (Ceph's CRUSH for object placement).
2. **How are files cut?** Large chunks (64-256 MB) for streaming, small stripes (4 MB) for general use.
3. **How do writes become durable?** Pipeline, primary fan-out, or erasure-coded stripe.
4. **What semantics are dropped?** Almost all relax something in POSIX: random writes, cross-client coherence, or atomic append.

Clients take metadata from the control plane and bytes straight from data nodes, so metadata servers never carry the data bandwidth.

## GFS

The 2003 design most others react to. One master keeps namespace, file-to-chunk map and chunk locations in RAM. Chunks are 64 MB with 3 copies.

- **Lease and mutation order.** The master grants a 60 s lease to one replica, the primary, which orders writes. Data flows along a chain of chunkservers separately from the control message, using each machine's outbound link fully.
- **Record append** is atomic but at-least-once. Failed attempts leave padding or duplicates, so readers need checksums and record IDs.
- **Locations aren't persisted.** Chunkservers report what they hold, which removes a whole class of sync bugs. HDFS copied this.
- **Version numbers** mark replicas that missed a mutation as stale.

Its limits, a single master's memory, small files and batch-oriented latency, led to Colossus, which keeps metadata in Bigtable and uses Reed-Solomon coding.

## HDFS

### Mechanism

- **NameNode**: namespace in RAM, changes to an edit log, periodic fsimage checkpoints.
- **DataNodes**: blocks as local files with checksum files. Heartbeat every 3 s; full block reports every 6 h by default.
- **Block size** 128 MB default, 3 replicas.
- **Placement**: first on the writer's node, second on another rack, third on that same second rack. Survives a rack loss with a single cross-rack transfer.
- **Write**: client streams 64 KB packets through the DataNode pipeline; acks return in reverse. If a node fails mid-write the pipeline is rebuilt with a new generation stamp, so the stale partial replica is discarded later.
- **Semantics**: single writer (lease), append only, no random writes. Data is readable after `hflush` (in DataNode memory) and durable after `hsync` (on disk).

Dead-node timeout: `2 x recheck interval (5 min) + 10 x heartbeat (3 s) = 10.5 min`.

### Small-files arithmetic

About 150 bytes of NameNode heap per file or block, a rule of thumb.

| 1 PB stored as | Files + blocks | Heap |
|---|---|---|
| 128 MiB files | 7.45 M + 7.45 M | ~2.2 GB |
| 1 MB files | 1 B + 1 B | ~300 GB |

A 300 GB heap means long GC pauses and restarts that take hours. Fix by compacting into larger files, using a table format with compaction, or packing into SequenceFiles or HAR. Don't raise replication or shrink blocks.

### High availability and scale

- **HA**: active and standby NameNodes share edits through a quorum of JournalNodes. ZooKeeper failover controllers elect the active; epoch numbers at the JournalNodes fence the old one. DataNodes report to both.
- **Observer NameNodes** serve reads that tolerate checks of a state ID.
- **Federation** splits the namespace over NameNodes; router-based federation hides the split.

Uber wrote about its path in [Scaling HDFS](https://eng.uber.com/scaling-hdfs/) (page no longer found).

### Load-testing the NameNode

**Adding machines can slow a cluster down.** In March 2015 LinkedIn added 500 nodes to its main HDFS cluster, and operations became up to 100 times slower or timed out ([Dynamometer, 2018](https://engineering.linkedin.com/blog/2018/02/dynamometer--scale-testing-hdfs-on-minimal-hardware-with-maximum)). An upstream fix of about two dozen lines had made block allocation take time proportional to the number of DataNodes, inside the one namespace lock. More nodes also run more jobs, so there were more allocations, each slower: worse than linear. The nodes could not simply be removed, because they already held data. Small test clusters had shown nothing.

Dynamometer reproduces this with under 5% of production hardware. The method fits any metadata server:
1. **Real namespace**: load a copy of the production FsImage.
2. **Fake data nodes**: many per machine, holding block metadata only, since the NameNode never looks at the bytes.
3. **Real workload**: replay the audit log, split by client IP so that each client's requests keep their order. Replay faster than real time to see next year's load.

What it found: a Hadoop 2.3 to 2.6 upgrade needed a much bigger heap; a non-fair namespace lock (readers may overtake) raised throughput without hurting writes for *their* mix; G1 garbage collection would have failed badly untuned. Lock fairness depends on how reads and writes interleave, so test it with your own trace. The method says nothing about DataNode disks or network.

If you cannot build this, at least add nodes in small batches and watch NameNode queue time and block-allocation latency between them.

### Erasure coding

Hadoop 3 ships RS-3-2, RS-6-3 (default), RS-10-4 and XOR-2-1 with 1 MiB cells, set per directory.

```bash
hdfs ec -enablePolicy -policy RS-6-3-1024k
hdfs ec -setPolicy -path /warehouse/cold -policy RS-6-3-1024k
hadoop distcp /warehouse/hot/2024 /warehouse/cold/2024     # existing files need rewriting
```

RS-6-3 needs at least 9 DataNodes, and ideally 9 racks. Append and truncate are rejected on coded files, and `hflush`/`hsync` do nothing there, so never put write-ahead logs (HBase WAL) in an EC directory. Files far smaller than a full stripe can take more room than with 3 copies: a 1 MB file stores one data cell and three parities, 4x.

### Operating

```bash
hdfs dfsadmin -report
hdfs fsck / | tail -30                       # missing, corrupt, under-replicated
hdfs balancer -threshold 10
hdfs dfsadmin -safemode get
```

On restart the NameNode sits in safe mode until 99.9% of blocks are reported. Plan maintenance around it. Check that missing blocks aren't on nodes still booting before forcing it to leave.

## Ceph

One cluster, three interfaces over an object layer called RADOS: **RBD** (block), **RGW** (S3-compatible), **CephFS** (POSIX). Architecture docs: [Ceph](https://docs.ceph.com/en/latest/architecture/).

### Mechanism

- **No lookup table for placement.** `object -> hash -> placement group (PG) -> CRUSH -> ordered list of OSDs`. Any client with the cluster map computes it. CRUSH is pseudo-random, weight-aware, and respects a hierarchy (root, rack, host), so rules such as "one copy per rack" are expressible.
- **Daemons**: MON (Paxos-replicated cluster maps, run 3 or 5), MGR (metrics, balancer), OSD (one per drive), MDS (CephFS metadata only).
- **Write**: client to primary OSD, primary to the other replicas, acknowledge after all in the acting set persist it.
- **`size=3, min_size=2`**: three copies, and IO stops when fewer than two are up. `min_size=1` accepts writes with a single copy; that is how people lose data.
- **Peering**: after any map change the PG's members agree on history before serving. PGs in `peering` block IO.
- **BlueStore** writes raw devices, with metadata in RocksDB. Put the DB/WAL on NVMe for HDD OSDs; one NVMe then becomes a failure domain for all the OSDs that share it.

### Sizing placement groups

```
total PGs = OSDs x 100 / (size or k+m), rounded to a power of two
200 OSDs x 100 / 3 = 6,667 -> 8,192
```

Current docs give `mon_target_pg_per_osd` a default of 100 but recommend 200 for most deployments. Too few means uneven fill; too many means RAM use and peering storms. Leave the autoscaler on, and give large pools a `target_size_ratio` so it doesn't split PGs in the middle of growth.

### Configuration

```bash
ceph osd pool create vms 256
ceph osd pool set vms size 3 && ceph osd pool set vms min_size 2
ceph osd erasure-code-profile set ec83 k=8 m=3 crush-failure-domain=host
ceph osd pool create cold 256 256 erasure ec83
ceph osd pool set cold allow_ec_overwrites true     # needed for RBD or CephFS data on EC
ceph osd set noout                                  # before rebooting a host; unset after
ceph health detail; ceph osd df tree; ceph pg dump_stuck
```

`crush-failure-domain=host` with k+m=11 needs at least 11 hosts, and 12 to self-heal after losing one.

### Full clusters

Default ratios: nearfull 0.85, backfillfull 0.90, full 0.95 (writes stop). The **fullest OSD** triggers it, not the average. Capacity rule: after losing the largest host, the rest must stay below 0.85. For N equal hosts, `safe fill = 0.85 x (N-1)/N`: 5 hosts gives 68%, 20 gives 81%.

Yahoo described running its [Cloud Object Store](https://yahooeng.tumblr.com/post/116391291701/yahoo-cloud-object-store-object-storage-at) on Ceph, splitting it into many clusters, which also limits blast radius.

## Others

| System | Shape | Fits |
|---|---|---|
| Lustre / FSx for Lustre | MDS plus object storage targets, striped files | HPC, training; TB/s |
| IBM Storage Scale (GPFS) | Shared disk, distributed locks | HPC, enterprise |
| JuiceFS, and similar | POSIX metadata in Redis/SQL/TiKV, data in S3 | File API over cheap object storage |
| QFS (Quantcast) | GFS-like with 6+3 coding | See [Quantcast's file system on S3](https://www.quantcast.com/blog/quantcast-file-system-on-amazon-s3/) |
| Tectonic (Meta) | Metadata split in layers over a sharded KV store | Exabyte, multi-tenant |
| GlusterFS | Hash of name, no metadata server | Legacy; check its support status before adopting |
| SeaweedFS, MinIO, Garage | Self-hosted, S3-compatible | Small to mid on-prem; check licence and maintenance status |

## Choosing a distributed store

- Unchanged POSIX apps, shared: managed NFS first; CephFS on-prem.
- Batch analytics in cloud: object storage. On-prem Hadoop estate: HDFS, or Ozone when object count is the limit.
- VM disks on-prem: Ceph RBD, or a SAN if nobody will run Ceph.
- Training: object storage as the source of truth, with Lustre or node NVMe as a cache.
- 3 hosts and 20 TB: none of these. Use a NAS or a replicated database.

## HDFS vs object storage

| | HDFS | S3-class object storage |
|---|---|---|
| Compute and storage | Scale together | Scale apart; clusters can be turned off |
| Locality | Yes, less valuable at 25-100 Gb/s | None |
| Rename | Atomic, O(1) for a directory | Per-object copy; needs a committer or table format |
| Append | Yes | Generally no (Express One Zone has an append) |
| First byte | ms | Tens to 200 ms |
| Cost basis | 3x raw plus idle compute and people | Per GB stored plus requests |
| Object count | Bounded by NameNode RAM | Unbounded |

### The cost argument, worked

Databricks made the case for S3 in [2017](https://databricks.com/blog/2017/05/31/top-5-reasons-for-choosing-s3-over-hdfs.html) (a vendor that sells compute over S3). Its sum is worth redoing with your own prices:

```
HDFS on EC2, $/TB-month = hourly price x (1 - discount) x 720 / raw TB per node x replicas / fill
d2.8xl, May 2017        = 5.52 x 0.29 x 720 / 48 x 3 / 0.7 = $103     S3 Standard then: $23
```

- That is 4.5x on hardware, with a three-year commitment and perfect forecasting. Counting operators, the post doubles it to $206, about 9x; that half is an estimate.
- Per node HDFS read about 3 GB/s with perfect locality against about 600 MB/s from S3 on the same i2.8xl machine, so 5-6x faster. S3 wins per dollar only because you can start more nodes for a shorter time.
- Separate clusters per workload on one copy of the data also end the fights over a shared Hadoop cluster.

**Source correction.** The headline "2x better performance per dollar" divides a storage-cost ratio from one instance type by a throughput ratio from another, and it ignores that HDFS nodes also bring compute you would otherwise rent. Its HDFS availability and durability figures are marked as estimates. Listing and commit problems it describes have since been eased by strong consistency (December 2020) and table formats. With 6+3 coding in place of 3 copies, the HDFS figure halves.

HDFS still makes sense for steady on-prem loads, low-latency HBase, or data that may not leave the building.

Migration trap: Spark jobs that commit by renaming are slow and can be unsafe on S3. Use the S3A committers or Iceberg/Delta/Hudi (`sd-search-geo-bigdata`).

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| HDFS: every job slow, DataNodes idle | NameNode RPC queue, lock or GC pause | Find the caller via audit log; observers; fair call queue |
| HDFS: replication storm | Rack switch blip declared nodes dead | Tune the timeout, throttle, fix network redundancy |
| Ceph: `slow ops` on a few OSDs | Dying disk or skewed PG | `ceph osd perf`; mark the OSD out |
| Ceph: IO hangs on part of the data | PG inactive below `min_size` | Bring OSDs back; do not lower `min_size` without accepting loss |
| Ceph: client latency during rebalance | Recovery competes for IO | mClock profile (`high_client_ops`), add capacity in small weight steps |
| Ceph: flapping OSDs | Cluster-network fault with a healthy public network | Fix the network; `ceph osd set nodown` briefly |
| CephFS: client blocks everyone | Capabilities held by a dead or slow client | Evict the session |

## Monitor

HDFS: missing and under-replicated blocks, NameNode RPC queue time p99, heap and GC pause, blocks per file ratio, last checkpoint age, dead and stale nodes. Ceph: PG states other than `active+clean`, fullest OSD, commit latency per OSD, slow ops, MON quorum, recovery rate, scrub errors.

## Further

Papers: "The Google File System" (SOSP 2003); Weil et al. on Ceph (OSDI 2006) and CRUSH (SC 2006); "Facebook's Tectonic Filesystem" (FAST 2021); "File Systems Unfit as Distributed Storage Backends" (SOSP 2019) on why BlueStore exists. Source: `BlockPlacementPolicyDefault.java` in Hadoop, `src/crush/mapper.c` in Ceph.
