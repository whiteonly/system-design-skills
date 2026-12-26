---
name: sd-storage
description: "Design and debug where bytes live: file vs block vs object storage, disks and RAID, NAS/SAN, HDFS/Ceph/GFS, S3 design and cost, large and resumable uploads, presigned URLs, durability nines, erasure coding, dedup, file sync, cold tiers, backups, in-memory stores. Use for questions like where do I put user uploads, build a Dropbox or S3, why is my S3 bill so high, why is this disk slow, can we lose data. For database engines use sd-databases, for data lakes sd-search-geo-bigdata, for failover and disaster recovery sd-reliability."
---

# Storage design

## How to work a problem here

Get these answers first. Guess from context where you can, state the guess, and ask only about what would change the design.

1. **Access unit and mutation.** Whole blobs written once? Random 8 KB updates in place? Many processes sharing a directory tree? This alone usually picks object, block or file.
2. **Size distribution, not average size.** A billion 10 KB items and ten thousand 1 GB items hold the same 10 TB and need opposite designs. Small items are limited by operations, metadata and per-request cost; large ones by bandwidth.
3. **Rates.** Reads/s, writes/s, bytes/s, peak against average, sequential against random. Convert to device terms: `outstanding IOs = IOPS x latency`.
4. **What does losing it mean?** Split it: durability (bytes gone), availability (can't reach them now), and recoverability from human error or attack. Replication gives the first two and does nothing for the third.
5. **Latency budget at p99**, and whether a cache or CDN in front absorbs it.
6. **Consistency.** Who reads after a write, and can two writers touch the same item?
7. **Lifetime and temperature.** Growth per month, when it goes cold, when it must be deleted, legal holds.
8. **Who operates it.** Self-running a distributed store means a team replacing drives every week. Below roughly petabyte scale, or without strong egress or sovereignty reasons, managed usually wins.

Then: pick the type, size capacity **and** operations **and** bandwidth (whichever is largest decides the hardware), choose redundancy against a named failure domain, draw the write path and mark the exact point where a write counts as durable, walk through failures, then price it including requests and egress.

Finish with the restore path. A design that has not said how data comes back is not finished.

## Decision guide

### Which kind of storage

| Need | Choose | Flips when |
|---|---|---|
| Database files, VM or boot disk, low-latency random writes | Block (EBS, SAN, local NVMe) | Database replicates itself and can lose a node: local NVMe is faster and cheaper |
| Many hosts sharing a POSIX tree, legacy apps, home directories | File (NFS/SMB, EFS, FSx, CephFS) | App can be changed to use an SDK: object storage scales further for much less |
| User uploads, media, logs, backups, lake files, model artifacts | Object (S3, GCS, Azure Blob) | Under about 10 ms needed: put a cache/CDN in front, or a single-zone express class |
| HPC or training, thousands of clients on one dataset | Parallel FS (Lustre) or object plus local NVMe cache | Reads are mostly sequential shards: object storage alone may saturate the NICs |
| Sub-millisecond, working set fits in RAM | In-memory store with a declared loss window | Data outgrows RAM: NVMe-based store |
| On-premises, one platform for block, file and object | Ceph | Fewer than about 5 nodes or no storage operators: NAS appliance |

Metadata (owner, name, status, permissions) goes in a database; bytes go in object storage; the database row holds the key. Blobs under about 100 KB that must change atomically with a row can stay in the database.

### Which redundancy

| Situation | Choose |
|---|---|
| Hot, small, or latency-sensitive writes | 3 replicas (3.0x raw) |
| Large, cool, mostly immutable | Erasure code such as 6+3 (1.5x), 8+4 (1.5x), 10+4 (1.4x) |
| Must survive losing one of three zones | Code with `m >= n/3`; 6+3 just survives it with nothing spare |
| One server, OLTP | RAID 10 or RAID 1, plus replication above it |
| One server, bulk capacity | RAID 6 / RAID-Z2; avoid RAID 5 with large HDDs |

Repair time matters as much as the scheme. At equal repair time, 4+2 is *less* durable than 3 replicas: it is cheaper, not safer. The numbers are in `references/durability-and-erasure-coding.md`.

### Uploads

| File size | Path |
|---|---|
| Small, needs inspection, low volume | Through your API |
| Up to ~100 MB | One presigned PUT, or a POST policy when size must be capped |
| Over ~100 MB, or flaky mobile clients | Multipart with presigned parts, resume by listing parts |

Always treat the upload as untrusted until the server has checked it: `pending -> uploaded -> scanned -> ready`.

### Cold data

Known access pattern: lifecycle rules. Unknown pattern with objects over 128 KB: intelligent tiering. Billions of tiny objects: pack them first, because per-object transition fees and minimum billable sizes can exceed the saving.

## Reference map

| File | Read it when |
|---|---|
| `references/storage-types.md` | Choosing block, file or object; NAS vs SAN; volumes; cloud disk selection; object store use cases; planning growth |
| `references/memory-and-storage-hierarchy.md` | Latency numbers, RAM and ROM types, SSD and HDD behaviour, fsync and crash safety, diagnosing slow disks |
| `references/raid.md` | RAID levels, write penalty, rebuild risk, write hole, software RAID and ZFS |
| `references/durability-and-erasure-coding.md` | Nines, AFR maths, replication vs erasure coding, LRC, correlated failure, scrubbing |
| `references/distributed-file-systems.md` | GFS, HDFS, Ceph, Lustre; operating them; HDFS vs S3 |
| `references/object-store-design.md` | "Design S3", blob store internals, metadata, packing, garbage collection |
| `references/s3-in-practice.md` | Using S3: multipart, presigned URLs, consistency, conditional writes, prefixes, integrity, security |
| `references/file-sync-and-dedup.md` | "Design Dropbox/Google Drive", chunking, content-defined chunking, dedup, conflicts |
| `references/tiering-cost-and-backup.md` | Storage classes, lifecycle, S3 bill analysis, backups, PITR, ransomware, restore maths |
| `references/in-memory-storage.md` | Data whose main copy is in RAM, persistence, memory sizing, off-heap |
| `references/sources.md` | Finding a company write-up or original article by name |

Load the one or two that match. "Design Dropbox" needs file-sync-and-dedup first, then object-store-design only if the user wants the blob layer built too.

## Going deeper

| Level | Where it lives |
|---|---|
| 1 Concept | Tables above; first section of each reference |
| 2 Mechanism | Middle of each reference: write paths, parity maths, chunking |
| 3 Implementation and configuration | Code, CLI and config blocks in raid, s3-in-practice, distributed-file-systems, file-sync-and-dedup |
| 4 Production behaviour | "Failure modes" and "Monitor" sections in each reference |
| 5 Papers, source, open problems | "Further" lists at the end of references, then `sources.md` |

When asked for more, move down one level on the part the user cares about instead of widening. Useful level 5 entry points: the GFS (SOSP 2003), Haystack (OSDI 2010), f4 (OSDI 2014), Azure Storage (SOSP 2011), Azure LRC (ATC 2012), CRUSH (SC 2006), Tectonic (FAST 2021) and ShardStore formal methods (SOSP 2021) papers, and the Ceph and HDFS source.

Beyond what these files hold, open the primary source: official docs first, then the paper or a link from `sources.md`. Limits, prices and defaults move often; several here were read from AWS, Ceph and Hadoop docs on 2026-12-26, so recheck before anyone commits money. Tell the user which facts you verified just now and which you are recalling. Never describe a linked article you have not opened.

## Common mistakes

- **Calling replication a backup.** Deletes, bad deploys and ransomware replicate perfectly. Backups need separate credentials and an immutability period.
- **Quoting eleven nines as if it covered everything.** It describes hardware loss inside the provider's model, not your deletion bug, a compromised account or a closed one.
- **Sizing by capacity only.** Bigger HDDs keep about the same IOPS, so IOPS per TB falls every generation. Capacity-sized clusters run out of IO first.
- **Reading the multipart ETag as an MD5 of the file.** It is a hash of part hashes plus a part count, and it isn't MD5 at all under KMS encryption.
- **No rule to abort incomplete multipart uploads.** Parts are billed and don't show in a normal listing.
- **Treating S3 `/` as a directory.** Rename is copy plus delete per object, and it isn't atomic across them.
- **Write temp, rename, but no fsync** of the file and its directory. Fine until the first power cut.
- **Trusting client-reported upload completion.** Verify size and checksum server-side, and drive state from storage events plus a reconciler.
- **Turning on versioning without expiring noncurrent versions.** Storage grows forever while the visible bucket looks stable.
- **Forgetting egress, NAT and request charges.** These, rather than GB-months, are often the bill.
- **Counting a failure domain that isn't one.** Three replicas on one rack, power feed or software rollout are one copy for the failures that actually happen.
- **Never timing a restore.** 10 TB at 500 MB/s is 5.6 hours before any replay or verification.

**Source corrections.** Notes marked "Source correction" compare an article with general knowledge, not with a second article, unless they carry a link. Check current documentation before relying on a limit, default or version.

## Related skills

- `sd-databases`: engines, B-tree vs LSM, choosing SQL or NoSQL
- `sd-data-scaling`: sharding and replicating the metadata store
- `sd-consistency-transactions`: quorums, consensus, fencing
- `sd-caching`: CDN and cache layers in front of storage
- `sd-search-geo-bigdata`: data lakes, table formats, warehouses
- `sd-reliability`: disaster recovery, RTO/RPO strategy, multi-region failover
- `sd-security-identity`: encryption, key management, IAM
- `sd-cloud-devops`: Kubernetes volumes, Terraform, cloud operations
- `sd-case-studies`: whole-product designs such as YouTube or Drive
