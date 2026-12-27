# Durability, replication and erasure coding

Contents: what nines mean, replication, erasure coding, comparing the schemes, the maths, correlated failure, repair, LRC, silent corruption, choosing, failure modes, monitoring.

## What durability nines mean

**Durability**: probability that an object still exists after a year. **Availability**: probability you can read it now. S3 Standard is designed for 11 nines of the first and 99.99% of the second.

Expected annual loss = objects x (1 - durability). With 10 billion objects at 11 nines that is 0.1 objects a year. The number is a model output for independent hardware failure, not a measured rate and not a contract. Real losses come mostly from software bugs, operator error and correlated events, which the model leaves out.

## Replication

Write full copies to `r` nodes in different failure domains. Overhead for r=3: 3.0x raw, meaning 200% extra. Survives any 2 losses. Any copy serves a read, repair copies one replica, and small writes are cheap.

Write styles: **chain** (GFS/HDFS pipeline) uses each node's outbound link once, with latency adding up along the chain. **Fan-out** from a primary (Ceph) gives lower latency, but the primary sends r-1 copies. **Quorum** (Dynamo style) hides a slow replica at the cost of read repair; see `sd-consistency-transactions`.

## Erasure coding

Split data into `k` shards, compute `m` parity shards, store `n = k + m` on different domains. With a maximum-distance-separable code such as Reed-Solomon, **any** k shards rebuild the data, so it survives any m losses. Overhead is `n/k`.

Smallest case: 2+1 with XOR. `d1 = 1010`, `d2 = 0110`, `p = d1 xor d2 = 1100`. Lose d1: `d2 xor p = 1010`. RAID 5 is this.

For m > 1, parities are different linear combinations of the shards. Think of `[d1..dk]` times a matrix whose every k rows are invertible; decoding inverts the k rows that survived. Real codes do this in the finite field GF(2^8), where each value stays one byte and division is exact.

**Source correction.** One source illustrates 4+2 with ordinary integer equations. Fine as intuition, but integer sums overflow the shard size, so no system does that.

CPU is rarely the limit: SIMD libraries (Intel ISA-L, klauspost/reedsolomon in Go) encode at multiple GB/s per core.

```python
# pip install zfec  : any k of m shares rebuild the data (here m means TOTAL shares)
import zfec
k, total = 4, 6
blocks = [bytes([i]) * 1024 for i in range(k)]
shares = zfec.Encoder(k, total).encode(blocks)          # first k are the data itself
have = [0, 1, 4, 5]                                     # shares 2 and 3 lost
got = zfec.Decoder(k, total).decode([shares[i] for i in have], have)
assert list(got) == blocks
```

### Layout: striped or contiguous

- **Striped** (HDFS EC, 1 MiB cells): each file is spread over k nodes. Good parallel throughput, but every read touches k nodes, so latency follows the slowest.
- **Contiguous**: pack objects into large extents, then code across extents (f4, Azure, Magic Pocket style). A healthy small read touches one node. Preferred for blob stores.

### Costs people forget

- **Repair amplification.** Rebuilding 1 TB under RS 10+4 reads 10 TB over the network. Replication reads 1 TB.
- **Degraded reads** need k shards and a decode, so an outage raises load exactly when capacity fell.
- **Small objects.** A 4 KB object over 10+4 becomes 14 tiny IOs. Replicate or pack.
- **Partial updates** need read-modify-write of parity. Hence: replicate hot data, code it once sealed.
- **Tail latency.** Request k+1 or k+2 shards and use the first k to answer.

## Replication vs erasure coding

Chance of losing a given stripe in a year, assuming independent failures at 0.81% AFR. Method: chance p that a drive fails in one repair window, binomial tail for more than m failures, times the windows per year.

| Scheme | Raw overhead | Losses survived | Repair 156 h | Repair 24 h | Repair 1 h |
|---|---|---|---|---|---|
| 2 copies | 2.0x | 1 | 1.2e-6 | 1.8e-7 | 7.5e-9 |
| 3 copies | 3.0x | 2 | 1.7e-10 | 4.0e-12 | 6.9e-15 |
| 4+2 | 1.5x | 2 | 3.4e-9 | 8.0e-11 | 1.4e-13 |
| 6+3 | 1.5x | 3 | 3.1e-12 | 1.1e-14 | 8e-19 |
| 8+4 | 1.5x | 4 | 2.8e-15 | 1.5e-18 | 5e-24 |
| 10+4 | 1.4x | 4 | 7.0e-15 | 3.9e-18 | 1e-23 |
| 17+3 | 1.18x | 3 | 1.2e-10 | 4.3e-13 | 3e-17 |

Read three lessons from it, and ignore any value beyond about 1e-12, where correlated failures dominate:

1. **4+2 is about 20x worse than 3 copies** at equal repair time. Both survive two losses but it has six drives to lose instead of three: C(6,3) = 20 ways against 1. It wins on cost.
2. **Wider with the same overhead is safer**: 8+4 beats 4+2 at the same 1.5x, paying with more nodes touched and more repair traffic.
3. **Repair speed is worth nines.** From 156 h to 24 h gains 42x for 3 copies: loss scales with (repair time)^m.

**Source correction.** One source sets a 4+2 example beside "11 nines against 6 for three copies", crediting Backblaze. The [Backblaze calculation](https://www.backblaze.com/blog/cloud-storage-durability/) is for 17+3 across 20 drives with a 6.5-day rebuild, and halves the 0.81% AFR to 0.41% on the assumption that some failed drives are recoverable. The method above with those inputs gives 7.7e-12 for 17+3, matching its 11 nines, and 2.2e-11 for 3 copies, so the gap is small when both get the same assumptions. Never compare nines from different models.

## Durability arithmetic

```
p    = 1 - exp(-AFR x T_repair_h / 8766)
loss = (8766 / T_repair_h) x sum_{i=m+1..n} C(n,i) p^i (1-p)^(n-i)
```

Or the Markov form, one repair at a time at rate mu, failure rate lambda:

```
annual loss ~ n(n-1)...(n-m) x lambda^(m+1) / mu^m
```

It comes out higher (1.0e-9 for 3 copies at 156 h) because it counts repair starting from the first failure. A factor of ten between reasonable models is normal; use them to compare designs, not to promise.

Per-stripe loss is not system loss. For S independent stripes the chance of losing *something* is about `S x loss`. A million stripes at 1e-9 gives 0.1% a year.

Drives in a fleet: 10,000 at 1.5% AFR means 150 failures a year, about three a week. Replacement must be routine and automatic.

## Correlated failure

Independence is the assumption that breaks. Racks lose power, a rollout hits every node, a firmware bug kills a batch at the same hour count. Google's study "Availability in Globally Distributed Storage Systems" (OSDI 2010) is the standard reference for how bursts dominate.

**Placement.** Put shards in distinct racks and, where offered, zones. To survive losing one of three zones with n shards spread evenly, you need `m >= n/3`, so overhead is at least 1.5x. 6+3 across three zones tolerates the zone loss and then has zero margin; 5+4 (1.8x) tolerates a zone plus one drive.

**Copysets.** Random placement means nearly any simultaneous triple holds some chunk's three copies. Take 5,000 nodes, 10 million chunks, 3 copies, and 1% of nodes (50) failing to return after a power cut:

```
P(one chunk loses all 3) = C(50,3) / C(5000,3) = 19,600 / 2.08e10 = 9.4e-7
expected chunks lost = 9.4      P(any loss) > 99.9%
```

Restricting placement to about 1,667 fixed triples drops the chance of any loss to about 0.16%, but a loss, when it comes, is much larger. Real systems choose a middle scatter width, since fewer partners also slows repair (Cidon et al., "Copysets", ATC 2013).

**Software is a failure domain.** Roll out zone by zone, wait, keep the previous version readable, and keep a copy run by different code or in a different account for data you can't lose.

**Review changes for durability.** AWS requires a written durability review before a change ships, with a threat model that lists what could lose data (2024 summary above). A light version for any storage team is one page: what new state exists, at which line a write counts as durable, what happens if the process dies on either side of it, which bug could delete good data, and how that would be noticed and undone.

## Repair and scrubbing

Parallel rebuild is what makes large nodes safe. Restoring a 100 TB node to one replacement at 200 MB/s takes 5.8 days. Spread over 200 nodes at 50 MB/s each it takes 2.8 hours.

- **Delay for transient failures.** Most node losses are reboots. Waiting 10-15 minutes before re-replicating avoids storms (Ceph waits 600 s, HDFS about 10.5 minutes by default; Dropbox [used 15 minutes](https://dropbox.tech/infrastructure/inside-the-magic-pocket) in 2016).
- **Close before copying.** Stop writes to every volume the dead node held, then copy; commit the new location with a higher generation number so a returning node can't serve or accept old state.
- **Prioritise by remaining redundancy**: stripes one failure from loss go first, unthrottled.
- **Throttle the rest** by bandwidth and by share of disk time.
- **Reserve space.** At 90% full, losing a rack leaves nowhere to rebuild.
- **Spread the reserve over all drives; keep no idle spares.** S3 leaves free space on every device ([March 2024 summary](https://newsletter.systemdesign.one/p/amazon-s3-durability) of AWS talks), so a lost drive is rebuilt by many writers at once. One spare is limited by its own speed: 20 TB at 200 MB/s takes 27.8 hours, while 1,000 drives giving 10 MB/s each finish in 33 minutes. Idle spares also fail unnoticed.
- **Size repair to the measured failure rate.** The same summary describes a separate service that detects failures and scales the repair fleet with them, since heat or a power event can push the rate far above the yearly average. The figure to alert on is repair rate minus failure rate: once it is negative, redundancy is shrinking.
- **Pause automatic repair when too much fails at once.** A network partition looks like mass node death; re-replicating it melts the cluster.

## Local reconstruction codes

LRC adds local parities to make the common single failure cheap. Azure's published LRC(12,2,2): 12 data shards in two groups of 6, one local parity each, two global parities. Overhead 16/12 = 1.33x. Repairing one shard reads 6 instead of 12. It survives any 3 failures and most, not all, sets of 4, since it isn't MDS.

Other routes to cheap repair: regenerating codes (Clay, available as a Ceph plugin) read a fraction of each helper shard; f4 used RS(10,4) in a site with XOR across sites.

## Silent corruption

Disks, controllers, RAM and NICs sometimes return wrong bytes with no error. Drive-level ECC doesn't catch misdirected or lost writes.

- Compute a checksum at the client and keep it with the **metadata**, not beside the data, so a lost write is detected too.
- Verify on read, and after every encode, before deleting the replicas it replaces.
- **Undo the write before acknowledging it.** S3 calls this bracketing (same 2024 summary): after splitting, encoding and transforming an object, run every step in reverse from the stored shards and compare with what the client sent, and only then return success. It catches bugs in your own encoder, which per-shard checksums cannot, because they would faithfully protect wrong bytes. The cost is a decode per write.
- **Send the checksum in an HTTP trailer.** A header needs the hash before the first byte leaves, so the client reads the data twice. A trailer follows the body and allows one pass over a stream.
- Budget for it: the summary puts S3 at about 4 billion checksum computations a second.
- Scrub everything on a cycle. Reading 20 TB at 5 MB/s background takes 46 days; set the rate from the cycle you want.
- CRC32C or CRC64 for transport and rot. SHA-256 or BLAKE3 when content identity or tampering matters.

**Source corrections to the S3 summary.** It says TCP cannot detect flipped bits. TCP does carry a checksum, but only 16 bits, recomputed at every proxy, so corruption inside a machine passes; end-to-end checksums are needed for that reason. It says different objects never share a checksum: with 32 bits they can, so CRC detects accidents and does not identify content. And a delete marker does not delete a version. It is a new version that hides the older ones, while deleting a *named* version is permanent unless Object Lock prevents it.

## Choosing

| Ask | Lean |
|---|---|
| Fewer than about 6 nodes | 3 copies; no room to spread wide codes |
| Objects mostly under 1 MB, not packed | 3 copies |
| Hot now, cold in days | Replicate, then convert to EC on seal |
| Multi-PB, cold, large | 10+4, 12+4, or LRC |
| Single-digit-ms reads | Copies, or contiguous EC with hedged reads |
| Three zones, one full copy too costly | m >= n/3 spread over zones |

Break-even: at 10 PB logical, 3 copies need 30 PB raw and 8+4 needs 15 PB. The 15 PB difference is about 750 drives of 20 TB, before chassis and power.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Latency spikes when one node dies | Degraded reads fan out k times | Hedge, prioritise repair, keep headroom |
| Loss despite "2 more failures allowed" | Shards shared a rack or PSU | Audit placement continuously, not only at write |
| Repair never catches up | Failure rate x data per node exceeds repair bandwidth | Smaller nodes, more bandwidth, LRC |
| Corrupt data rebuilt into good stripes | Decoding used an unchecked shard | Verify every shard before decode |

## Monitor

Stripes by remaining redundancy (the key durability graph), oldest under-replicated item, repair backlog in bytes and hours, scrub age and errors found, drive AFR by model, fill level against the largest failure domain, placement violations. Also inject faults: delete a shard on purpose and time its return.

## Further

[Erasure Coding guide](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/erasure-coding.md) for a picture-level intro. Papers: Huang et al., "Erasure Coding in Windows Azure Storage" (ATC 2012); Muralidhar et al., "f4" (OSDI 2014); Rashmi et al. on Facebook repair traffic (HotStorage 2013); Plank's Reed-Solomon tutorial, together with its published correction. Open problem: wide stripes (k over 50) with affordable repair.
