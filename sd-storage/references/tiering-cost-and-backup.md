# Tiering, cost and backups

Prices below are recalled us-east-1 list prices, used only to show the method. Get current ones from the provider's pricing page before quoting a figure.

## Temperature and tiers

Access falls with age for most data, so storage should get cheaper with age. A move pays only if the saving over the remaining life beats move, retrieval and minimum-duration charges.

| S3 class | ~$/GB-month | Zones | Min days | Min billed size | Read |
|---|---|---|---|---|---|
| Standard | 0.023 | 3+ | - | - | ms |
| Intelligent-Tiering | 0.023 down to 0.004 | 3+ | - | - (under 128 KB never tiers) | ms; optional archive tiers need a restore |
| Standard-IA | 0.0125 | 3+ | 30 | 128 KB | ms + ~$0.01/GB |
| One Zone-IA | 0.01 | 1 | 30 | 128 KB | ms + ~$0.01/GB |
| Glacier Instant | 0.004 | 3+ | 90 | 128 KB | ms + ~$0.03/GB |
| Glacier Flexible | 0.0036 | 3+ | 90 | +40 KB overhead | Minutes to 12 h, after restore |
| Deep Archive | 0.00099 | 3+ | 180 | +40 KB overhead | About 12-48 h, after restore |
| Express One Zone | Several times Standard | 1 | - | - | Single-digit ms |

1 PB for a month: Standard $23,000, IA $12,500, Glacier Instant $4,000, Deep Archive $990.

### Break-even rules

- **Standard to IA** saves $0.0105/GB-month and costs $0.01/GB read: worth it if each byte is read less than about once a month.
- **IA to Glacier Instant** saves a further $0.0085 and adds $0.02 per GB read: below about 0.4 full reads a month.
- **Small objects.** A 16 KB object in IA is billed as 128 KB: 8 x 0.0125 = $0.10 per real GB, over 4x Standard.
- **Transition fees.** One billion 100 KB objects (100 TB) to Deep Archive at about $0.05 per 1,000 costs $50,000. Storage saved is about $2,200 a month, less about $220 for the 40 KB per-object overhead, so payback takes about 25 months. Packed into 1 GB archives first, the fee is about $5.

S3 lifecycle has by default skipped objects under 128 KB for all classes since September 2024; a size filter overrides that. Rules made earlier keep the older behaviour until edited.

**Unknown pattern**: Intelligent-Tiering drops objects to cheaper tiers after 30 and 90 idle days with no retrieval fee, for about $0.0025 per 1,000 objects monitored a month. A bad deal for hundreds of millions of objects just above 128 KB; excellent for large ones.

### Lifecycle configuration

```json
{"Rules": [
  {"ID": "tier-large", "Status": "Enabled",
   "Filter": {"And": {"Prefix": "media/", "ObjectSizeGreaterThan": 131072}},
   "Transitions": [{"Days": 30, "StorageClass": "STANDARD_IA"}, {"Days": 90, "StorageClass": "GLACIER_IR"}],
   "NoncurrentVersionTransitions": [{"NoncurrentDays": 30, "StorageClass": "STANDARD_IA"}]},
  {"ID": "expire-old-versions", "Status": "Enabled", "Filter": {"Prefix": ""},
   "NoncurrentVersionExpiration": {"NoncurrentDays": 90, "NewerNoncurrentVersions": 3}},
  {"ID": "cleanup", "Status": "Enabled", "Filter": {"Prefix": ""},
   "AbortIncompleteMultipartUpload": {"DaysAfterInitiation": 7},
   "Expiration": {"ExpiredObjectDeleteMarker": true}}
]}
```

Rules run asynchronously, about daily; use them for housekeeping and never as a precise deletion deadline. A rule with the wrong prefix deletes at scale with no prompt, so test on a copy, keep versioning on, and review by listing what would match.

Details from AWS's [Object Expiration](https://aws.amazon.com/blogs/aws/amazon-s3-object-expiration/) announcement (undated; updated March 2020):
- **A new rule also covers objects already in the bucket.** Adding "expire after 30 days" to an old bucket queues years of data for deletion at the next daily run. An empty prefix matches everything.
- Age counts from creation, rounded to midnight. Billing stops at the expiry date even if removal comes later.
- `GET` and `HEAD` return `x-amz-expiration` with the date and rule ID: the quickest way to check which rule hits an object.
- With server access logging on, removals appear as `S3.EXPIRE.OBJECT`. They are not user requests, so look there when objects "vanish".
- A bucket may have 1,000 rules (100 at launch).

**Source correction.** The post says expiry cannot be used with versioning. That limit is long gone: on a versioned bucket, `Expiration` adds a delete marker and `NoncurrentVersionExpiration` removes the bytes, so you need both.

### Tiering you run yourself

Hot on NVMe, warm on HDD with erasure coding, cold in object storage. Decide on access time, not only age; keep a small sample or a decaying counter instead of writing atime on each read. Leave a stub so reads work transparently, and **rate-limit recalls**: one full scan by a virus checker or backup can pull a petabyte back. Delete the source only after verifying the copy.

## Reading a storage bill

Look in this order; the first big line is usually the answer.

1. **Egress.** 100 TB out to the internet at about $0.09/GB is $9,000 a month, against $2,300 to store it. Put a CDN in front, compress, keep compute in the region.
2. **NAT.** S3 traffic through a NAT gateway pays per GB for nothing. A gateway VPC endpoint is free.
3. **Requests.** One billion PUTs at $0.005 per 1,000 is $5,000; a billion GETs, $400. Batch small writes.
4. **Invisible bytes.** Noncurrent versions, delete markers, incomplete multipart uploads. Compare billed bytes with listed bytes.
5. **Cross-AZ and cross-region** copies, including replication.
6. **Early deletion** from IA or Glacier: compaction jobs that rewrite files after a few days pay for 30 or 90.
7. **KMS** calls without bucket keys.
8. **Block storage**: unattached volumes, provisioned IOPS nobody uses, old snapshots.

```
monthly = GB x class price + PUT/1000 x p + GET/1000 x g + egress GB x e + retrieval GB x r
```

Tag by team and dataset, then report cost per unit of product (per user, per video). Total cost rising with a flat unit cost is growth, not waste.

Leaving the cloud: count drives, power, space, spares, network and at least a few engineers, against the egress and storage removed. It tends to pay at multi-petabyte size with steady load and high egress.

## Backups

Replication, RAID and versioning keep service running. A backup is an **independent** copy from an earlier time that the failure being guarded against can't reach.

**3-2-1-1-0**: three copies, two kinds of storage, one off-site, one offline or immutable, zero errors on verified restore.

Set two numbers per dataset: **RPO** (how much recent data may be lost: backup interval) and **RTO** (how long to be back: restore speed). The wider recovery plan belongs to `sd-reliability`.

### Types

| | Stores | Restore needs | Cost |
|---|---|---|---|
| Full | Everything | One set | Most space and time |
| Differential | Changes since last full | Full + 1 | Grows daily |
| Incremental | Changes since last backup | Full + every one since | Smallest; long chain is fragile |
| Incremental forever + synthetic full | New chunks; fulls assembled on the server | One logical set | Best in general; what dedup tools do |

10 TB with 3% daily change: weekly full plus six incrementals is `10 + 6 x 0.3 = 11.8 TB` a week. Daily fulls would be 70 TB.

Retention, grandfather-father-son: 7 daily, 4 weekly, 12 monthly, and yearly if the law asks. Deletion duties (GDPR) also cover backups: either let them expire within a stated time, or encrypt per user and destroy the key.

### Consistency

- **Crash-consistent** (disk snapshot): as after a power cut. Fine for a database with a write-ahead log, if all volumes are captured at the same instant.
- **Application-consistent**: flushed or frozen first (`pg_backup_start`, `fsfreeze`, VSS).
- Backing up a database directory with a plain file copy gives a set of files from different moments: not restorable.
- Services with several stores: a restore to one time leaves the queue, search index and object store at others. Decide which one is the truth and rebuild the rest.

**Point-in-time recovery**: base backup plus continuous log archive. Restore the base, replay to a chosen time, stopping just before the bad `DELETE`.

```ini
# postgresql.conf with pgBackRest
wal_level = replica
archive_mode = on
archive_command = 'pgbackrest --stanza=main archive-push %p'
archive_timeout = 60          # caps loss for quiet databases at about a minute
```

If `archive_command` keeps failing, WAL piles up until the disk fills and the database stops. Alert on archive age.

### Restore time

`time = fetch + write + replay + verify`. 10 TB at 500 MB/s is 20,000 s, or 5.6 h, before replay. If the RTO is an hour, a restore can't meet it: you need a warm replica, plus backups for the cases a replica can't cover. Delayed replicas (applying changes 1-6 h late) give a quick way back from bad deletes.

Cloud snapshots are incremental and quick to create, but new volumes load blocks on first read. Time a real restore under load, not the API call.

### Ransomware and insiders

Attackers delete backups first. So:

- Backups in a **separate account**, written by a role that can add but not delete.
- **Object Lock in compliance mode**: nobody, root included, can delete before the date. Test with a short period: a mistake there is billed until it expires.
- Keep encryption keys apart from the backup and prove you can restore with only what survives. A backup encrypted by a key in the lost account is gone.
- Retention longer than typical time to detect; weeks at least.
- Alert on a sudden change in backup size or compressibility: mass encryption shows up as a jump in changed data.

### Restore testing

Automate it weekly: restore the latest set to a scratch environment, run integrity checks (`pg_amcheck`, row counts, newest record time), record duration, tear down. Once a quarter, a person follows the written runbook on a clean account. A backup that has never been restored is a hope.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Backup "succeeds", restore fails | Empty dump, wrong path, missing roles or extensions | Test restores; alert on size falling |
| Backups got slower until they overlap | Data grew, still doing fulls | Incremental forever; back up from a replica |
| Backup taken from a broken replica | Replication stopped weeks ago | Check replica lag first |
| Bill spike after a tiering change | Transition fees, 128 KB minimum, early delete | Model by size histogram first |
| Job stalls reading "existing" files | Objects are in an archive class | Restore ahead in bulk; mark cold partitions in the catalog |
| Snapshot chain impossible to prune | Tool ignores dependency | Use tools that manage chains |

## Monitor

Age of last good backup and of last **tested restore**, per dataset; archive lag; backup size trend; coverage (new databases with no backup); bytes by class and age; retrieval fees; incomplete multipart bytes; unit cost.
