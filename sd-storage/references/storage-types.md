# Block, file and object storage

## The three interfaces

The difference is the contract each offers, not the hardware below.

| | Block | File | Object |
|---|---|---|---|
| Address | Device + block number | Path in a tree | Bucket + key (flat) |
| Operations | Read/write any sector, flush, trim | open, seek, partial write, rename, lock | PUT whole, GET range, DELETE, LIST |
| Mutation | In place, 4 KB up | In place, byte ranges | Replace the whole object |
| Metadata | None | Fixed inode fields, xattrs | Free-form pairs, tags |
| Sharing | Normally one host | Many hosts, with locks | Any number, over HTTP |
| Typical latency | 0.05-1 ms | 0.2-10 ms | 10-200 ms |
| Scale limit | One volume (tens of TiB) | Metadata server | Effectively none |
| Relative cost per GB | High | Highest for managed NFS | Lowest |

Object storage scales because it gave things up. With no in-place update, bytes are immutable, so caching, erasure coding and replication need no coherence protocol. With no real directory tree, the namespace is a sorted key-value map that shards cleanly.

They stack: a file system is built on blocks, and object stores run on local disks, often bypassing the file system.

**Source corrections.** (1) One source says object storage breaks files into pieces called objects. An object is the whole blob plus its metadata; splitting happens underneath and is invisible. (2) One says block storage is never shared. Usually true, but multi-attach volumes (EBS io1/io2) and SAN LUNs can be attached to several hosts, provided a cluster-aware file system or database (GFS2, OCFS2, Oracle RAC) coordinates writes. Mounting ext4 or XFS read-write from two hosts corrupts it. (3) Object storage is no longer mainly for cold data and backups: it is primary storage for lakes, media, and many recent databases that keep their log or segments there.

## Block storage and volumes

A **volume** is a logical block device. It may be a slice of one disk, span many (LVM, RAID), or be a network service pretending to be a disk. The host formats it or gives it raw to a database or hypervisor.

LVM adds a layer: physical volumes form a volume group, logical volumes are carved from it. That allows online growth and snapshots. Thin provisioning lets you promise more than you own; a thin pool that fills makes its file systems fail writes, so alert on pool usage, not file system usage.

```bash
pvcreate /dev/nvme1n1 /dev/nvme2n1
vgcreate data /dev/nvme1n1 /dev/nvme2n1
lvcreate -n pg -L 500G data && mkfs.xfs /dev/data/pg
lvextend -r -L +200G /dev/data/pg     # grow volume and file system online
```

### Cloud disk selection (EBS as the example)

Read from AWS docs on 2026-12-26; recheck before use.

| Type | Max IOPS | Max throughput | Max size | Volume durability | Use |
|---|---|---|---|---|---|
| gp3 | 80,000 | 2,000 MiB/s | 64 TiB | 99.8-99.9% | Default |
| io2 | 256,000 | 4,000 MiB/s | 64 TiB | 99.999% | Consistent sub-ms, big databases |
| st1 (HDD) | 500 (1 MiB IO) | 500 MiB/s | 16 TiB | 99.8-99.9% | Sequential scans, logs |
| sc1 (HDD) | 250 (1 MiB IO) | 250 MiB/s | 16 TiB | 99.8-99.9% | Cheapest block |
| Instance NVMe | Hundreds of thousands to millions | Many GB/s | Per instance | Gone on stop or host loss | Caches, self-replicating databases |

The same page lists adaptive variants (gp3a, io2a) billed on data stored instead of size provisioned, and multi-AZ gp3/io2 volumes, which add an inter-zone round trip to every write. gp3 includes a baseline of 3,000 IOPS and 125 MiB/s (recalled); more is bought separately from size.

Traps:
- **The instance has its own EBS limit.** An 80,000 IOPS volume on an instance capped at 20,000 gives 20,000. Check both.
- **0.1-0.2% annual failure is not small.** With 1,000 volumes expect one or two losses a year. Snapshots or replicas are mandatory.
- **Queue depth sets IOPS.** At 1 ms latency one thread doing synchronous IO gets 1,000 IOPS whatever you paid for. 80,000 IOPS at 1 ms needs 80 outstanding.
- **Ordinary volumes live in one zone.** A pod or VM rescheduled to another zone can't attach it.
- **Volumes restored from snapshots load lazily** from object storage, so first reads are slow. Pre-warm or pay for fast restore.

## File storage

Network file protocols:

| | NFSv3 | NFSv4.x | SMB 3 |
|---|---|---|---|
| State | Stateless, separate lock daemon | Stateful, leases, delegations, one port | Stateful, durable handles |
| Fits | Simple Linux farms | Linux, WAN, Kerberos | Windows, Active Directory |

NFS gives **close-to-open** consistency: a client that opens a file after another closed it sees the data. While both hold it open, caches can differ. Applications that poll a shared file or use it as a queue break here.

Metadata, not bandwidth, is the usual bottleneck. `ls -l` on 100,000 files over NFS may cost 100,000 attribute lookups; at 0.5 ms each, serially, that is 50 seconds. Fix with sharded directories (`ab/cd/abcd...`), larger files, or a move to object storage.

Mount options worth knowing: `hard` (retry forever; the safe default) against `soft` (returns errors, risks silent partial writes), `nconnect=8` for more TCP connections, `noatime`. A hung `hard` mount leaves processes in uninterruptible sleep (`D` state), and load average climbs with idle CPUs.

Managed options: Amazon EFS and FSx, Azure Files, Google Cloud Filestore.

### Object storage with a file face

FUSE clients (Mountpoint for S3, s3fs, gcsfuse) suit sequential reads and new files. They can't offer cheap rename, append or random write. Netflix wrote about its own in [MezzFS](https://medium.com/netflix-techblog/mezzfs-mounting-object-storage-in-netflixs-media-processing-platform-cda01c446ba).

S3 Files (launched April 2026, NFS 4.1/4.2, built on EFS) keeps the bucket authoritative and holds active data on a low-latency layer. Docs describe writes exported to the bucket within minutes and bucket-side changes appearing in seconds to a minute or more. So a file writer and an S3 API reader do **not** see each other immediately; don't build a handshake across the two.

## NAS and SAN

| | NAS | SAN | DAS |
|---|---|---|---|
| Serves | Files (NFS, SMB) | Blocks (Fibre Channel, iSCSI, NVMe-oF) | Blocks, local |
| Who owns the file system | The appliance | The host | The host |
| Network | Ordinary Ethernet | Dedicated fabric or isolated VLAN | None |
| Typical use | Shares, media, home directories | Databases, VM datastores | Scale-out systems, caches |
| Watch | Head bottleneck, metadata | Multipath, zoning, cost | Data stranded on a dead host |

NAS scales up by adding shelves until the controller saturates, then you need a second namespace or a scale-out NAS. SAN needs redundant paths: two HBAs, two switches, multipathd. Test by pulling a cable. If `queue_if_no_path` is set and all paths fail, IO hangs instead of erroring, which is right for brief outages and bad for failover.

iSCSI works over Ethernet but wants jumbo frames set consistently end to end. NVMe over TCP or RDMA cuts protocol overhead to tens of microseconds.

**Source correction.** One source says NAS is faster, cheaper and offers everything a public cloud does. It is fast on a LAN, but it is one box in one building, with no regional redundancy or elasticity, and you own the patching and the backups.

## Object store use cases

| Use | Why it fits | Watch |
|---|---|---|
| Archive | Cold classes near $1/TB-month | Retrieval hours, minimum durations |
| Media and other unstructured blobs | Range reads, CDN origin, no database bloat | Egress cost, authorisation of URLs |
| Cloud-native app state | HTTP API, no capacity planning | Latency, no partial update |
| Data lake | Compute separate from storage, many engines on one copy | Small files, listing cost; see `sd-search-geo-bigdata` |
| IoT and time series | Cheap landing zone, partition by time | Batch before writing: one PUT per reading is ruinous |
| Backup target | Immutable, off-site, versioned | Separate account, restore test |

Batching arithmetic: 100,000 devices sending one reading a second is 8.64 billion PUTs a day. At $0.005 per 1,000 that is $43,200 a day. Buffered through a stream and written as one object per minute over 100 shards, it is 144,000 PUTs, about $0.72.

## Scaling storage as data grows

Plan in stages; each step adds a failure mode, so take it only when a limit is near.

1. **One host, one volume.** Grow in place. Limit: volume size, instance bandwidth.
2. **Move blobs out** to object storage, leaving keys in the database. Usually the biggest win for the least work, because the database, its backups and its replicas all shrink.
3. **CDN or cache in front**, so origin sees only misses.
4. **Partition metadata** by tenant or key hash when the database becomes the limit (`sd-data-scaling`).
5. **Tier and expire** by age. Growth without deletion is a budget problem with a date on it.
6. **Own the storage layer** only when scale or requirements justify a team. Dropbox did so at multi-exabyte size (2016); its design is in `object-store-design.md`.

Capacity formula:

```
raw = logical_bytes x growth x redundancy / target_fill
```

500 TB logical, growing 60% a year, 1.5x coding, 75% fill: `500 x 1.6 x 1.5 / 0.75 = 1,600 TB` raw to last a year. Keep the unfilled quarter: rebuilds need somewhere to write.

## Failure modes

| Symptom | Likely cause | Fix |
|---|---|---|
| "No space left" with free GB | Inodes exhausted by tiny files | `df -i`; pack files, or XFS |
| Disk still full after deleting logs | A process holds the deleted file open | `lsof +L1`; restart or truncate |
| Latency jumps at a fixed time | Burst credits spent, snapshot, or scrub | Check burst balance; reschedule |
| Volume fine, instance slow | Instance-level IO cap | Bigger instance or striping across instances |
| File system went read-only | Kernel saw IO errors | `dmesg`; fail over, don't just remount |
| Corruption after failover | Two hosts mounted one volume | Fence the old host first (persistent reservations, detach) |

## Monitor

Per device: IOPS, throughput, average IO size, await latency p99, queue depth, utilisation against both volume and instance limits. Per file system: bytes **and** inodes free, days to full at the current slope. Per NFS client: retransmits and op latency (`nfsiostat`). Per bucket: bytes and object count by class, 4xx/5xx, first-byte latency, egress.

## Further

[Finding the right data solution](http://highscalability.com/blog/2011/11/1/finding-the-right-data-solution-for-your-application-in-the.html) (2011) summarises a survey that picks a store from four answers: kind of data, scale (a few nodes, tens, hundreds), query type (key, filter, join, offline) and consistency. The four questions still work; the products are history. For blobs its useful point is that *finding by key*, *finding by metadata* and *finding by content* are three needs: the blob store serves only the first, and the others need a metadata catalogue or a search index beside it.

[Object Storage](http://www.datacenterknowledge.com/archives/2013/10/04/object-storage-the-future-of-scale-out) (2013) is a vendor opinion piece. Its lasting argument is about people: data grows much faster than storage staff, so the terabytes one operator can manage decide the design.

**Source correction.** That piece says applications can find objects by querying their metadata. The basic S3-style API looks up by key and lists by prefix only; metadata search needs your own database or an added index.
