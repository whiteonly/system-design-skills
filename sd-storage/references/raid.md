# RAID

RAID combines drives in one host for speed, redundancy or both. It keeps a server running through a drive failure. It does not protect against deletion, corruption written by software, controller death, fire or theft, so it is an availability feature and never a backup.

## RAID levels

`n` drives, each of capacity `C`.

| Level | Layout | Min | Usable | Survives | Small random write cost |
|---|---|---|---|---|---|
| 0 | Stripe | 2 | nC | Nothing; one failure loses all | 1 IO |
| 1 | Mirror | 2 | C | n-1 failures | 2 IOs (two-way) |
| 5 | Stripe + 1 parity | 3 | (n-1)C | 1 | 4 IOs |
| 6 | Stripe + 2 parity | 4 | (n-2)C | 2 | 6 IOs |
| 10 | Stripe over mirrors | 4 | nC/2 | 1 per mirror pair | 2 IOs |

RAID 0 multiplies risk. With 4 drives at 1.5% AFR the chance of loss in a year is `1 - 0.985^4 = 5.9%`.

RAID 10 isn't "two-drive failure" and isn't "one-drive failure" either: in an 8-drive array the second random failure is fatal only if it hits the dead drive's partner, 1 chance in 7 (14%).

**Source correction.** One source's table rates RAID 5 and RAID 6 write performance as high. That holds only for full-stripe sequential writes. Small random writes are their weak point, as shown next. It also limits RAID 1 to a single-drive failure, true for two-way mirrors only.

## The parity write penalty

Changing one block in RAID 5 needs the old data and old parity to compute new parity: `P' = P xor D xor D'`. That is 2 reads and 2 writes. RAID 6 also updates Q: 3 reads and 3 writes.

```
host IOPS = raw IOPS / (read% + write% x penalty)
```

Eight HDDs at 150 IOPS give 1,200 raw. For a 70/30 mix:

| Level | Penalty | Host IOPS |
|---|---|---|
| RAID 10 | 2 | 1200 / 1.3 = 923 |
| RAID 5 | 4 | 1200 / 1.9 = 632 |
| RAID 6 | 6 | 1200 / 2.5 = 480 |

A full-stripe write skips the reads. That is why log-structured systems, large sequential writes and battery-backed controller caches make parity RAID acceptable. Align: set the file system stripe unit and width to the array (`mkfs.xfs -d su=256k,sw=6` for an 8-drive RAID 6 with 256 KB chunks); mdadm devices are normally detected automatically.

RAID 6's second parity is Reed-Solomon arithmetic in GF(2^8), the same idea as erasure coding across machines (`durability-and-erasure-coding.md`).

## Rebuild risk

Rebuild time at best is capacity / write speed. A 20 TB drive at 200 MB/s takes 27.8 hours; under production load at 50 MB/s, 111 hours. During that time the array is degraded and every surviving drive is read end to end.

**Unrecoverable read errors.** Consumer drives are specified at up to one per 10^14 bits, enterprise at 10^15. Rebuilding 8 x 4 TB RAID 5 reads 28 TB:

```
P(at least one URE) = 1 - exp(-28e12 x 8 x rate)
10^-14 -> 89%      10^-15 -> 20%
```

These specs are worst-case bounds, and drives in the field usually do much better, so treat the figures as the reason to avoid single parity on large drives, not as a forecast. The mechanism is real: in RAID 5 a URE while degraded has no redundancy left to repair it. RAID 6 repairs it.

Rules:
- HDDs above about 2 TB: RAID 6, RAID-Z2, or mirrors.
- Keep a hot spare, or better, distributed spare capacity (declustered RAID, ZFS dRAID), which rebuilds many-to-many and so far faster.
- Keep groups at 8-12 drives.
- Scrub monthly, so latent errors are found while redundancy is intact.

## The write hole

A crash between writing data and writing parity leaves a stripe inconsistent. Nothing notices until a drive fails and reconstruction yields garbage for a block nobody was writing.

Defences: battery- or flash-backed controller cache; mdadm write journal (`--write-journal`) or partial parity log (`--consistency-policy=ppl`, RAID 5 only); or copy-on-write with variable stripes, as ZFS RAID-Z does. Btrfs RAID 5/6 has long been documented as not ready for production; check its current status page.

## Hardware, software and ZFS

| | Hardware controller | Linux md / LVM | ZFS |
|---|---|---|---|
| Write cache | Battery-backed | None built in | SLOG device for sync writes |
| Detects silent corruption | Usually not | No: it finds a mismatch but not which copy is wrong | Yes, checksums, and self-heals |
| Portability | Same controller family | Any Linux | Any ZFS host |
| Fits | Legacy, Windows | NVMe, cloud | Bulk storage, NAS |

Hardware controllers often bottleneck NVMe, so software RAID is the norm there. Do not stack ZFS on a RAID controller: it needs direct access to disks to repair.

```bash
# RAID 10 over four NVMe drives
mdadm --create /dev/md0 --level=10 --raid-devices=4 /dev/nvme1n1 /dev/nvme2n1 /dev/nvme3n1 /dev/nvme4n1
mdadm --detail --scan >> /etc/mdadm/mdadm.conf
echo check > /sys/block/md0/md/sync_action          # start a scrub
cat /sys/block/md0/md/mismatch_cnt

# ZFS double parity
zpool create -o ashift=12 tank raidz2 /dev/disk/by-id/ata-A /dev/disk/by-id/ata-B \
  /dev/disk/by-id/ata-C /dev/disk/by-id/ata-D /dev/disk/by-id/ata-E /dev/disk/by-id/ata-F
zfs set compression=lz4 tank
zpool scrub tank
```

A RAID-Z vdev delivers roughly one drive's random IOPS. For IOPS add vdevs or use mirrors, not wider RAID-Z.

## Choosing

| Workload | Pick |
|---|---|
| OLTP database on one server | RAID 10 on NVMe, plus a replica elsewhere |
| Boot drives | RAID 1 |
| Backup, media, archive | RAID 6 / RAID-Z2 |
| Scratch, cache, shuffle | RAID 0 |
| HDFS, Ceph, Cassandra, Kafka with replication | None (JBOD): the system already replicates, and RAID pays twice |
| Cloud network volumes | RAID 0 only, to add up throughput. The provider already replicates; mirroring adds cost for little |

Striping cloud volumes makes snapshots harder: all members must be captured at the same instant. Use multi-volume snapshots or freeze the file system first.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Healthy drive kicked from array | Desktop drive retries for minutes, controller times out | Drives with bounded error recovery (`smartctl -l scterc`) |
| Second failure during rebuild | Same batch and age, rebuild stress | Mixed batches, double parity, spares |
| Writes suddenly 10x slower | Controller battery failed, cache fell back to write-through | Monitor battery; replace |
| Array ran degraded for months | Nobody was alerted | `mdadm --monitor --mail`, and test the alert |
| Rebuild starves the application | Rebuild limits too high | `dev.raid.speed_limit_max`; accept a longer window |

## Monitor

Array state, time spent degraded, spare count, rebuild progress, scrub age and mismatches, controller battery, SMART pending sectors, per-drive latency.

## Further

Patterson, Gibson and Katz (1988) for the original paper; H. Peter Anvin's "The mathematics of RAID-6"; the Linux `md(4)` manual; the OpenZFS dRAID documentation.
