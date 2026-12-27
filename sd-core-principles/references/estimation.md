# Capacity estimation and numbers to know

Contents: when to estimate · units · latency numbers · throughput anchors · method · worked example · cache sizing example · quick estimates · cost · turning estimates into decisions

## Why estimate

An estimate decides between architectures. Precision of 2-3x is enough, because the choices differ by 10x or more: one box or a cluster, RAM or disk, push or pull. If changing an input by 3x does not change the design, stop calculating it.

## Units and shortcuts

| Power of two | Exact | Close to | Name |
|---|---|---|---|
| 2^10 | 1,024 | thousand | KiB |
| 2^16 | 65,536 | | 64 Ki, port count |
| 2^20 | 1,048,576 | million | MiB |
| 2^30 | 1,073,741,824 | billion | GiB |
| 2^32 | 4,294,967,296 | 4.3 billion | IPv4 and 32-bit ID space |
| 2^40 | ~1.1 × 10^12 | trillion | TiB |
| 2^63 - 1 | ~9.2 × 10^18 | | signed 64-bit maximum |

- A day is 86,400 s, use 10^5 (16% error). So **1 million/day ≈ 12/s**, 1 billion/day ≈ 12,000/s.
- A month is ~2.6 million s. A year is ~31.5 million s.
- Network is in bits, storage in bytes: 1 Gbps = 125 MB/s, 10 Gbps = 1.25 GB/s, 25 Gbps ≈ 3.1 GB/s.
- 1 KB × 1 million = 1 GB. 1 KB × 1 billion = 1 TB.
- The gap between decimal and binary prefixes is 2.4% at K and about 10% at T.
- Typical sizes: UUID 16 bytes raw and 36 as text, 64-bit ID 8, timestamp 8, short text row 100-500 bytes once overhead is counted, web photo 50-300 KB, phone original 2-5 MB, 1080p video around 5 Mbps ≈ 2.3 GB/hour.

## Latency numbers

Orders of magnitude for current server hardware. Measure your own before relying on any of them.

| Operation | Classic list (labelled ~2012) | Now, roughly |
|---|---|---|
| L1 hit | 0.5 ns | 1 ns |
| L2 hit | 7 ns | 3-5 ns |
| L3 hit | - | 10-40 ns |
| Branch mispredict | 5 ns | 3-5 ns |
| Uncontended lock | 25 ns | 10-25 ns |
| Main memory | 100 ns | 80-120 ns (remote NUMA node more) |
| System call | - | 0.1-0.5 us |
| Thread context switch | - | 1-5 us including cache effects |
| 1 MB sequential from memory | 250 us | 50-100 us |
| 4 KB random, local NVMe | 150 us (SATA-era) | 50-100 us |
| 4 KB random, network block volume | - | 0.5-1 ms, less on premium tiers |
| 1 MB sequential, NVMe | 1 ms | 150-500 us |
| HDD seek | 10 ms | 5-10 ms |
| 1 MB sequential, HDD | 20 ms (30 in Dean's older slides) | 4-7 ms after the seek |
| 1 KB on the wire | 10 us at 1 Gbps | ~1 us at 10 Gbps |
| Round trip, same zone | 500 us | 50-250 us |
| Round trip, across zones in a region | - | 0.5-2 ms |
| fsync to local NVMe / cloud volume | - | 20 us-1 ms / 1-3 ms |
| In-memory cache GET seen by client | - | 0.2-1 ms |
| Indexed SQL read, cached pages | - | 0.3-2 ms |
| Object store GET, first byte | - | 10-100 ms |
| US coast to coast | - | 60-80 ms |
| US to Europe | 150 ms (California to Netherlands) | 70-150 ms |

Ratios are what matter: memory is ~1,000x faster than a same-zone call, and SSD random reads are comparable to a network hop, which is why another machine's memory can beat your own disk. To feel the gaps, multiply by a billion, as [this version](https://gist.github.com/hellerbarde/2843375) does: a memory read becomes 100 seconds, a datacentre round trip nearly 6 days, California to the Netherlands and back 4.8 years.

**Model inference** is the new slow dependency. The [community list](https://gist.github.com/jboner/2841832) added these rough 2026 figures; they vary widely by model and provider, so measure:

| Operation | Rough time |
|---|---|
| Small local model on a consumer GPU: first token / each next | 75 ms / 15 ms |
| Same without a GPU: each token | 100 ms |
| Large hosted model: first token, short prompt, no cache | 1 s |
| Large hosted model: ~100 output tokens in total | 3 s |
| Large hosted model: reading ~100,000 uncached input tokens | 10 s |
| Large hosted model: one call with reasoning | 30 s |

One 3 s answer equals about 6,000 datacentre round trips, so database tuning is invisible beside it. Stream the output, cache prompts, and size for concurrency: 50 rps × 3 s = 150 calls in flight.

**Source corrections.**
- One source says a Redis read takes about 100 ns because it is in RAM. That is the memory access alone. Seen from a client, network and kernel work dominate and it is a few hundred microseconds. Hence 50 serial GETs cost 10+ ms while one MGET or pipeline costs about one round trip.
- The classic list's bandwidths (4 GB/s memory, 1 GB/s SSD, 30 MB/s disk, 1 Gbps network) are one hardware generation or more behind. Today: tens of GB/s memory per socket and far more in aggregate, 3-14 GB/s NVMe, 150-280 MB/s HDD, 10-100+ Gbps NICs. Random access latencies changed much less, so sequential access is relatively even more attractive.
- The list marks its 4 KB random SSD read "~1GB/sec SSD". That is the sequential rate. One 4 KB read at a time at 150 us moves only 27 MB/s; reaching 1 GB/s that way needs about 37 reads in flight. Always ask at what queue depth a disk figure was measured.
- The entries for sending data over 1 Gbps are time to put the bytes on the wire, not travel time. Add the round trip separately.

More: [Norvig's table](http://norvig.com/21-days.html#answers), [Dean's LADIS 2009 talk](https://www.cs.cornell.edu/projects/ladis2009/talks/dean-keynote-ladis2009.pdf).

## Throughput anchors

Starting assumptions only; workload shape moves them 10x either way.

| Component | Rough capacity per node |
|---|---|
| App server, simple JSON with 1-2 DB calls | 200-1,000 rps per core (Go, Java, .NET); 30-200 (Python, Ruby) |
| Reverse proxy or L7 balancer | 10,000-50,000 rps per core with keep-alive; new TLS handshakes much less |
| Postgres/MySQL, indexed point reads from cache | 10,000s to 100,000+/s on a large box |
| Postgres/MySQL, small write transactions | 1,000s to low 10,000s/s; group commit matters |
| Redis, one thread | ~100,000 ops/s, up to ~1 million with pipelining |
| Kafka broker | 100s of MB/s, bounded by NIC, disk, replication factor |
| Idle WebSocket connections | 100,000s; bounded by memory (~10-50 KB each) and reconnect storms |

**Business transactions are heavier than benchmark writes.** For transactions that each write a dozen or more rows and cannot be sharded by an obvious key, one architect of game and exchange systems gives these [2017 rules of thumb](http://ithare.com/scaling-stateful-objects/), accurate to about 10x either way by his own account: 10/s is trivial, 100/s takes ordinary tuning, 1,000/s is hard, 10,000/s is extreme. He also reports a single writing connection handling over 50 million real transactions a day, which averages 580/s. Count *business* transactions, not rows, before trusting the table above.

**Sanity check from a real site:** Reddit in 2012 ran 240 servers and 2 TB of Postgres data for 2 billion page views a month ([notes, 2013](http://highscalability.com/blog/2013/8/26/reddit-lessons-learned-from-mistakes-made-scaling-to-1-billi.html)). That averages 770 page views/s, about 3 per server. One page view is many requests and much background work, so do not divide page views by a benchmark's rps.

Best method: derive from CPU. `cores = peak rps × CPU seconds per request ÷ target utilisation`.

## Method

1. Write the drivers: DAU, actions per user per day, read:write ratio, object sizes, retention, regions.
2. Average rate = DAU × actions / 86,400. Peak = 2-5x average for consumer products; 10x+ for scheduled events, sales and sport. Evidence: [Brewer (2001)](https://people.eecs.berkeley.edu/~brewer/papers/GiantScale-IEEE.pdf) saw 1.6 to 6 across very large sites, and a film-ticket site that added 10x capacity for one premiere was still overloaded. For such events plan a degraded mode, not only more servers. A quick alternative is the [10% rule](https://systemdesign.one/back-of-the-envelope/): put a tenth of the day into the busiest hour. One million a day gives 100,000 / 3,600 = 28/s, or 2.4x the average. It describes an hour, so short bursts inside it are higher.
3. Storage = writes/day × size × retention × replication × overhead (indexes 1.3-2x, free space for compaction 1.3-2x, backups).
4. Bandwidth = rate × response size. Do ingress, egress and replication separately.
5. Memory = hot set. Count items actually read in the window, or assume 20% of items serve 80% of reads, then test.
6. Servers = from CPU, memory, bandwidth and connections. Take the **largest**.
7. Add headroom for losing a zone and for growth until the next purchase or migration.
8. Name the binding constraint out loud. That is the result.

## Worked example: photo-sharing feed

Inputs: 10 million DAU, 40 feed loads and 2 posts per user per day, 20% of posts carry a 2 MB photo, a feed load shows 10 images of 50 KB, post row 500 bytes.

| Quantity | Calculation | Result |
|---|---|---|
| Feed reads, average | 10M × 40 / 86,400 | 4,630 rps |
| Peak at 3x | | ~13,900 rps |
| Writes | 10M × 2 / 86,400 | 231/s, peak ~700 |
| Post rows | 20M × 500 B | 10 GB/day, 3.65 TB/year raw |
| Photos | 20M × 20% × 2 MB | 8 TB/day, 2.9 PB/year raw |
| Image egress | 10M × 40 × 500 KB / 86,400 | 200 TB/day, 18.5 Gbps average, ~56 Gbps peak |
| In flight, 80 ms mean | 13,900 × 0.08 | ~1,110 requests |
| CPU at 5 ms per request | 13,900 × 0.005 | 70 cores busy |
| Provisioned at 60% | 70 / 0.6 | 116 cores |
| Survive one of three zones | 116 / 2 = 58 per zone, 8-core nodes | 8 per zone, 24 nodes (192 cores) |

Conclusions: metadata writes fit one primary for years; images dominate storage and egress, so object storage plus a CDN is not optional; the app tier is small. At 95% CDN hit rate, the origin sends ~2.8 Gbps at peak. The design effort belongs in feed reads and media, not in sharding posts on day one.

## Second example: where a cache estimate goes wrong

A URL shortener, with the inputs of [this guide (2023)](https://systemdesign.one/back-of-the-envelope/): 1,000 writes/s, 100 reads per write, 2.5 KB per record, kept 5 years, 3 copies, one day of cache with the 80/20 rule. The guide shows its results as pictures, so the sums are ours.

| Quantity | Calculation | Result |
|---|---|---|
| New records | 1,000 × 86,400 | 86.4 million/day, 216 GB/day |
| Storage | 216 GB × 1,825 days × 3 | 394 TB raw, 1.18 PB with copies |
| Ingress | 1,000 × 2.5 KB | 2.5 MB/s = 20 Mbps |
| Egress, whole record | 100,000 × 2.5 KB | 250 MB/s = 2 Gbps |
| Cache by the rule | 100,000 × 86,400 × 20% × 2.5 KB | 4.3 TB |

The last row is the trap. It takes 20% of *requests*, though one popular link accounts for many of them. The cache holds *distinct* links: if reads concentrate on 50 million links a day, it needs 125 GB, some 35 times less. Count unique keys in a log sample. Also ask what is really served: a redirect needs the target address, perhaps 200 bytes, not the 2.5 KB record.

**Source corrections** to the guide:
- `QPS = cores / seconds per request` is the rate at 100% CPU, where queues are endless. Multiply by a target utilisation of 0.5-0.7, and use CPU seconds, not elapsed time.
- It advises designing for average traffic first and not provisioning for the peak. Shedding load or serving stale data suits rare extremes; the ordinary daily peak must fit, with one zone gone.
- It lists a boolean as 4 bytes. Most databases and languages store 1 byte or less, plus alignment.

## Quick estimates to practise

The first two come from [Jeff Dean's Stanford slides](https://static.googleusercontent.com/media/research.google.com/en//people/jeff/stanford-295-talk.pdf) (undated, about 2007 judging by its hardware). Their point is to compare designs *before* building either.

- **Results page with 30 thumbnails, hard disks**: one after another, 30 × 10 ms seek + 30 × 256 KB at 30 MB/s = 560 ms. All in parallel over many disks: 10 ms + 8.5 ms ≈ 18 ms. He then corrects himself to 30-60 ms, because the page waits for the slowest of 30 reads. Do the same: a parallel estimate without a tail allowance is too kind.
- **Sort 1 GB of 4-byte integers on one core**: 2^28 numbers, 28 passes ≈ 2^33 comparisons, half mispredicted at 5 ns = 21 s, plus 28 GB streamed at 4 GB/s = 7 s. About 30 s, and the branch misses dominate, not memory. Today's answer changes with the algorithm: a radix sort has no such branches.
- **100 thumbnails from 256 KB originals**: local NVMe reads ≈ 100 × ~0.15 ms = 15 ms serial, so I/O is negligible. Decode and resize at ~10 ms CPU each is 1 s on one core, 125 ms on eight. On HDD: 100 × ~10 ms = 1 s serial. The bottleneck moved from disk to CPU between generations.
- **1 billion keys in memory**, 16-byte key, 50-byte value: 66 GB raw. With ~60 bytes per-entry overhead in a general-purpose store, ~126 GB. So several nodes.
- **Bloom filter**, 1 billion items, 1% false positives: 9.6 bits each, 1.2 GB.
- **Copy 10 TB** over 10 Gbps at 70% efficiency: 10^13 / 875 MB/s = 11,400 s, about 3.2 hours. This is your node rebuild time.
- **Transoceanic TCP stream**: 64 KB window at 80 ms = 6.6 Mbps regardless of link speed. Filling 1 Gbps needs 10 MB in flight.
- **Uptime**: 99.9% is 43 minutes per 30 days; 99.99% is 4.3 minutes. Five serial dependencies at 99.9% give 99.5%.

## Cost

Estimate money with the same care; it often picks the design. Fetch current prices from the provider. Structure:

- Compute: provisioned core-hours, not used. Discount for commitments.
- Storage: per GB-month × copies; object storage is usually several times cheaper than block. Requests are billed too, so many tiny objects can cost more in PUTs than in storage.
- Network: internet egress and cross-zone traffic are the usual surprises. 200 TB/day at an *illustrative* $0.05/GB is $10,000/day.
- People: one engineer-month against the monthly saving. Optimise once payback is under a few months.

Compute **cost per unit** (per 1,000 requests, per active user) and plot it. Energy can be a second unit: [Cloud Jewels at Etsy](https://codeascraft.com/2020/04/23/cloud-jewels-estimating-kwh-in-the-cloud/).

## From estimate to production plan

| Result | Suggests |
|---|---|
| Data under ~1-2 TB, writes under a few thousand/s | One relational primary with replicas |
| Hot set fits in RAM of one node | Database buffer or a single cache pair is enough |
| Read:write above ~100:1 | Caching and replicas before sharding |
| Payload MB-sized | Object store with direct upload via signed URLs |
| Peak:average above ~5 | Queue to flatten, or fast autoscaling plus prewarming |
| Rebuild time above recovery objective | Smaller shards |

Then keep it honest: load test one node to its knee, record rps per node at the latency target, and compare forecast to actual each quarter. A straight-line forecast misses weekly and yearly rhythm. Compare with the same week last year or use a seasonal model, and add what marketing and product have planned, which no history contains. Common errors: averages used as peaks, replication and indexes forgotten, bits mixed with bytes, daily actives confused with registered users, retries and bots ignored.

Interview pacing of all this belongs to `sd-interview`.
