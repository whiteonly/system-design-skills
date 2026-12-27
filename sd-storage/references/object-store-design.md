# Designing an object store

For "design S3" questions, or for really building a blob layer.

## Requirements to pin down

Object size distribution, total bytes and count, read/write ratio, durability target and zones, whether listing and versioning are needed, consistency after overwrite, multi-tenancy. State what is out of scope: usually partial updates and append.

## Architecture

```
client -> LB -> API nodes (stateless) -> IAM / policy
                    |-> metadata service: (bucket, key, version) -> object id, size, checksum, ACL
                    |-> placement service: which volume and nodes take new data
                    '-> data nodes: bytes, by object id
background: repair, scrub, garbage collection, compaction, lifecycle, replication, metering
```

Separate metadata from data because they scale on different axes. Metadata is small, mutable, transactional and bounded by operations. Data is large, immutable and bounded by bandwidth. It also lets you rewrite the data layer without changing names.

## What happens on a PUT

Bucket creation is a small metadata transaction: authenticate, authorise, insert a row with a uniqueness check on the name. An object PUT is longer:

1. **Authenticate** the signature and check policy (`s3:PutObject` on that key). Reject before reading the body: clients that send `Expect: 100-continue` haven't sent it yet.
2. **Stream** the body, computing the checksum on the way. Never buffer the whole object.
3. **Place**: choose an open volume with space whose nodes span failure domains.
4. **Persist data** to enough nodes (all 3 copies, or a write quorum of shards) with flush.
5. **Commit metadata**: one transaction maps the key to the new object id. *This is the instant the object exists.*
6. Respond with ETag and version ID, then emit events and metering.

Order matters. Data then metadata means a crash leaves an orphan, invisible and collectable. Metadata then data means a crash leaves a key pointing at nothing, which the user sees as loss.

Overwrites work the same way: write new bytes under a new id, then swap the pointer. Readers see entirely old or entirely new, with no locks on data. The old id goes to garbage collection.

**Source corrections.** Object metadata is described as mutable. In the internal store it is, but through the S3 API user metadata can't be edited in place: you copy the object over itself with new metadata. Tags and ACLs can be changed alone. Also, S3 bucket names in the shared namespace are unique across all accounts within an AWS partition; since March 2026 there is an optional account-regional namespace where only your account can use names carrying its suffix.

### GET

Look up metadata, check authorisation, then stream from data nodes and verify checksums. A range request maps to byte offsets, so only the covered shards are read. Hedge: if the first replica is slow past p95, ask another.

## Data node layout

One file per object fails for small ones: inode overhead, a directory lookup, an inode read, then the data, several seeks each. Facebook's Haystack paper made the fix famous: append many objects into large volume files and keep a compact in-memory index, so one read costs one seek.

```
volume file:  [hdr|key|flags|size|data|crc][hdr|...]...   append-only, sealed at e.g. 1-32 GB
index:        object id -> (volume, offset, size)         rebuildable by scanning volumes
```

Index memory: 1 billion objects on a node at ~40 bytes is 40 GB, so keep it in an embedded LSM or hash index on NVMe when objects are tiny.

S3's own node layer follows this idea. An [October 2024 overview](https://newsletter.systemdesign.one/p/s3-architecture) (free part only) names ShardStore, a relative of the LSM tree, on mechanical disks, with object metadata in a separate cached key-value store and about 100 million requests a second in total. The twist, from the SOSP 2021 paper listed at the end (recalled), is that object data lives in append-only chunks *outside* the tree, so compacting the index does not rewrite the data.

**Why spread an object over many disks.** A drive does roughly 120 random reads a second whatever its size: 30 per TB at 4 TB, 5 per TB at 24 TB. Placing shards of each object on different drives, and each drive's shards among many customers, averages out hot objects and lets a large read use many arms: 1 GB at 200 MB/s takes 5 s from one drive and 0.5 s from ten. For small objects do the opposite and keep each whole in one shard, as the sizing table below shows.

**Source correction.** The overview says a large disk has the same throughput as a small one. That holds for random reads. Sequential bandwidth does rise with density, only much more slowly than capacity.

Lifecycle of a volume: **open** (replicated 3x, taking appends), **sealed** (immutable), **encoded** (converted to 8+4 and spread, replicas dropped after verification), **compacted** when enough is deleted. Compaction cost at live fraction `u`: copy `u` to free `1-u`. At 50% live you write 1 byte per byte freed; at 80% live, 4. A trigger near 50-70% live balances space against IO.

LinkedIn's immutable store is presented in [Ambry](https://www.usenix.org/conference/srecon17americas/program/presentation/shenoy) (not opened).

## A real design: Dropbox Magic Pocket

From [Inside the Magic Pocket](https://dropbox.tech/infrastructure/inside-the-magic-pocket) (May 2016): multi-exabyte, grown from tens of petabytes in about six months, on hard drives, mostly built by fewer than six people. It is a good interview answer because each choice is plain.

| Level | What it is |
|---|---|
| Block | Up to 4 MB, compressed and encrypted, immutable, named by its SHA-256 |
| Bucket | 1 GB of blocks that arrived around the same time; the unit of moving and coding |
| Volume | One or more buckets on a set of machines, replicated or erasure-coded; open (takes writes) or closed |
| Cell | About 50 PB raw, independent, with one coordinator |
| Zone | One of three US regions; every block is in at least two |

- **Two small indexes, both MySQL.** A sharded one maps hash to cell and bucket. One per cell maps bucket to volume to machines, and fits in memory. Moving a volume changes a few rows in the second and none in the first. They planned their own key-value store and dropped it, as they already ran thousands of MySQL nodes.
- **Write**: skip if the hash exists; pick an open volume; **all** its machines fsync; then insert the index row. If any machine fails, retry on another volume. No quorum, hence no replicas that disagree; good timeouts keep the tail short.
- **Mutability lives above**, in a separate file journal.
- **The coordinator is not on the data path.** With it down, reads continue, and writes too until open buckets fill up. It also caps a cell at around 100 PB, so growth means more cells, which limits blast radius as well.
- **Repair**: a machine offline for 15 minutes has all its volumes closed, then copied from hundreds of others at once. The commit is one table update with a higher **generation number**, so the old machine is ignored if it returns. They needed that: a database front end once froze for an hour, then delivered a stale request after the coordinator had restarted with other plans.
- **Coded volumes keep each block whole on one machine**, so a normal read costs one disk; only a failure needs several.

Limits when copying it: the copy to the second zone is asynchronous (within about a second), so a zone lost in that moment relies on being recovered. Blocks are small and there is no LIST by prefix, which removes the hardest index problem of an S3-like store.

## Metadata service

Schema:

```sql
buckets(bucket_id, name UNIQUE, owner, region, versioning, policy, created_at)
objects(bucket_id, key, version_id, object_id, size, checksum, storage_class,
        is_delete_marker, user_meta, created_at,
        PRIMARY KEY (bucket_id, key, version_id DESC))
placement(object_id, volume_id, offset, length)        -- or held by data nodes
uploads(upload_id, bucket_id, key, state, expires_at)
upload_parts(upload_id, part_no, object_id, size, checksum)
```

**Sharding** is the main decision, because of LIST:

| Partition by | Point reads | LIST by prefix | Risk |
|---|---|---|---|
| Hash of (bucket, key) | Even | Scatter to all shards, then merge | Slow listing |
| Bucket | One shard | Easy | A huge bucket can't fit |
| Range of (bucket, key) | One shard | One or few shards | Hot ranges; needs split and move |

Range partitioning with automatic splitting is what S3's documented per-prefix scaling behaviour implies. Sequential keys (timestamps) push all writes to the last range, which is why date-first names throttle.

Paginate with a continuation token holding the last key returned, never an offset. `delimiter=/` rolls keys up into common prefixes: after emitting `photos/`, seek straight to `photos0` (the next byte after `/`) instead of scanning everything under it.

**Consistency.** Strong read-after-write follows if metadata commits go through one leader or consensus group per range (`sd-consistency-transactions`) and caches are invalidated or validated on read. S3 moved from eventual to strong consistency for all PUT, DELETE and LIST operations in December 2020. A [2025 article](https://newsletter.systemdesign.one/p/s3-strong-consistency) (public part) describes how the metadata cache stays usable: a small in-memory *witness* knows the latest version of each object, a read checks its cached entry against it, and only a stale entry goes to the metadata store. The mechanism and its failure rules are in `sd-consistency-transactions`, `consistency-models.md`.

**Versioning.** Insert a new version row instead of replacing. Delete inserts a delete marker. A GET without a version reads the newest row and returns 404 if it's a marker.

## Multipart in the store

Initiate creates an upload row. Each part is stored as its own internal object, idempotent by part number (the last upload wins). Complete validates the list and commits **one manifest** pointing at the parts: no bytes need moving, so it can be quick, though S3's API warns that completion can take minutes. Abort or expiry sends the parts to garbage collection.

## Garbage collection

The hardest part to get right: deletion bugs are the main way healthy stores lose data.

- Sources: overwritten versions, orphans from failed commits, aborted parts, compaction leftovers, extra replicas after repair.
- **Mark and sweep**: list ids known to metadata, list ids on disk, delete ids missing from metadata *and older than a grace period* longer than any possible in-flight upload.
- Two phases: move to trash, wait days, then reclaim. Dropping the wait turns a bug into an incident with no way back.
- Rate-limit deletions, and stop automatically if a cycle wants to delete far more than usual.
- Before the last copy of anything goes, recheck with the metadata leader, not a replica.

## Sizing worked example

100 PB logical, average object 1 MB, 8+4 coding, 80% fill, 20 TB HDDs.

| Quantity | Calculation | Result |
|---|---|---|
| Objects | 100e15 / 1e6 | 100 billion |
| Metadata | 1e11 x 1 KB x 3 copies | 300 TB on SSD |
| Raw capacity | 100 x 1.5 / 0.8 | 187.5 PB |
| Drives | 187,500 / 20 | 9,375 |
| Failures at 1.5% AFR | 9,375 x 0.015 | 141 a year, ~2.7 a week |
| Random IOPS at 100 per drive | 9,375 x 100 | 937,500 |
| GET/s if each object is striped over 8 shards | 937,500 / 8 | ~117,000 |
| GET/s if each object sits in one shard | 937,500 / 1 | ~937,000 |

The last two rows show why contiguous layout beats striping for megabyte objects. If the target were 300,000 GET/s, striping would need 2.6x the drives while capacity stayed the same.

## Multi-tenancy and operations

Per-tenant request and bandwidth quotas at the API tier; shed load with 503 and `Retry-After`. Spread each tenant over many drives so a hot one uses spare spindles, while keeping placement groups bounded for blast radius. Split the fleet into cells, each with its own metadata and a hard size cap, and roll software out one cell at a time.

Cross-region replication is asynchronous: tail the metadata log, copy, mark status. Publish the lag. Replicate deletes only by explicit choice.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Key exists, GET returns 500 | Metadata committed before data, or GC removed live data | Commit order, GC grace, restore from trash |
| Disk use far above logical bytes | GC or compaction behind; abandoned parts | Alert on physical/logical ratio against the coding overhead |
| Writes fail, plenty of space | No volume meets the placement rule (zone down) | Defined degraded policy: narrower code now, re-spread later |
| LIST timeouts on one bucket | Millions of delete markers or tombstones | Expire markers; compact the range |
| Throttling on one prefix | Sequential keys | Hash prefix; pre-split |
| p99 GET rises with a healthy p50 | Slow drive in the shard set | Hedged reads; eject by relative latency |

## Monitor

Durability: stripes by remaining redundancy, scrub errors, GC deletions per hour. Service: p50/p99 first byte by size class, 5xx and 503 by tenant, metadata latency and shard heat. Capacity: physical/logical ratio, fill of the fullest domain, compaction backlog. Run a canary that writes, reads, lists and deletes, plus an auditor that samples old objects and compares checksums from end to end.

## Further

Haystack (OSDI 2010), f4 (OSDI 2014), Windows Azure Storage (SOSP 2011: stream layer below a partition layer, a clean strong-consistency design), "Using Lightweight Formal Methods to Validate a Key-Value Storage Node in Amazon S3" (SOSP 2021), and Andy Warfield's "Building and operating a pretty big storage system called S3".
