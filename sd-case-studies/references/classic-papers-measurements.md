# Classic papers: measured results and test conditions

Figures from ten papers, read December 2026. Everything is [V] unless marked "derived" (arithmetic done here). Mechanisms, lessons and paper links are in [classic-papers.md](classic-papers.md).

Contents: How to use these numbers, GFS 2003, MapReduce 2004, Bigtable 2006, Chubby 2006, Dynamo 2007, Haystack 2010, Dapper 2010, Spanner 2012, Memcache 2013, TAO 2013, Quirks in the printed numbers

## How to use these numbers

- **Never size a new system from them.** Hardware here runs from 2003 to 2013. Use the *ratios* (with and without backup tasks, hit against miss) and the *shape* of the curves.
- Say which kind of number it is: micro-benchmark, benchmark on a shared cluster, or production measurement.
- Check what the test left out. Several run from memory, within one site, or without replication across regions.

| Question | Look at |
|---|---|
| What do stragglers cost? | MapReduce sort |
| Does it scale linearly? | Bigtable per-server table |
| What does strong consistency across sites cost? | Spanner, both tables |
| What does tracing cost? | Dapper sampling table |
| How fast can lost replicas be rebuilt? | GFS recovery |
| How much does a cache miss cost? | TAO latency table |
| How large and skewed are cached values? | Memcache pools |
| How reliable is a small consensus service? | Chubby outages |

## GFS 2003

**Micro-benchmark**: 1 master, 2 master replicas, 16 chunkservers, 16 clients; dual 1.4 GHz Pentium III, 2 GB of memory, two 5,400 rpm disks, 100 Mbps network, with 1 Gbps between the two switches.

| Operation | 1 client | 16 clients, total | Share of the network limit at 16 |
|---|---|---|---|
| Read, random 4 MB regions | 10 MB/s | 94 MB/s | 75% |
| Write, separate files | 6.3 MB/s | 35 MB/s | About half |
| Record append, one shared file | 6.0 MB/s | 4.8 MB/s | Bounded by the servers holding the last chunk |

**Two production clusters**, about a week after a restart

| | A: research | B: production |
|---|---|---|
| Chunkservers | 342 | 227 |
| Used / available disk, all copies | 55 / 72 TB | 155 / 180 TB |
| Files, plus deleted ones awaiting cleanup | 735k + 22k | 737k + 232k |
| Chunks | 992k | 1,550k |
| Metadata at the master | 48 MB | 60 MB |
| Read rate since restart | 589 MB/s | 49 MB/s |
| Write rate since restart | 25 MB/s | 13 MB/s |
| Master operations since restart | 202/s | 347/s |

**Recovery on cluster B**

- One server killed, about 15,000 chunks and 600 GB: all restored in 23.2 minutes at 440 MB/s. Cloning was capped at 91 at once and 6.25 MB/s each.
- Two servers killed, about 660 GB each: 266 chunks were left with one copy, and all had two again within 2 minutes because they went first.
- A server reads its own metadata in seconds. The master is hampered for 30 to 60 s until chunkservers have reported.

**Workload**: overwrites were under 0.0001% of bytes changed on one cluster and 0.05% on another, mostly from client retries.

## MapReduce 2004

**Setup**: about 1,800 machines, each with two 2 GHz Xeons, 4 GB of memory (1-1.5 GB used by other jobs), two 160 GB disks and gigabit Ethernet. Run on a weekend afternoon when the cluster was mostly idle.

| Run, about 1 TB as 10^10 records of 100 bytes | Time | Note |
|---|---|---|
| Search for a rare pattern, M = 15,000, R = 1 | About 150 s | About a minute of that is start-up; peak scan over 30 GB/s on 1,764 workers |
| Sort, M = 15,000, R = 4,000 | 891 s | Output written with two copies |
| Sort, no backup tasks | 1,283 s (+44%) | All but 5 reduce tasks were done at 960 s |
| Sort, 200 of 1,746 worker processes killed | 933 s (+5%) | Processes were killed, not machines, and restarted at once |

The partition function knew the key distribution beforehand; a general sort would need a sampling pass.

**Production, a subset of jobs in August 2004**: 29,423 jobs, 634 s average completion, 157 workers and 1.2 worker deaths per job on average; 3,288 TB read, 758 TB intermediate, 193 TB written.

## Bigtable 2006

**Setup**: N tablet servers with 1 GB of memory each, N clients, GFS on 1,786 shared machines, 1,000-byte incompressible values, about 1 GB per server (100 MB for the in-memory test).

**Operations per second *per server***

| Test | 1 server | 50 | 250 | 500 | Total growth, 1 to 500 (derived) |
|---|---|---|---|---|---|
| Random read | 1,212 | 593 | 479 | 241 | 99x |
| Random read, in memory | 10,811 | 8,511 | 8,000 | 6,250 | 289x |
| Random write | 8,850 | 3,745 | 3,425 | 2,000 | 113x |
| Sequential read | 4,425 | 2,463 | 2,625 | 2,469 | 279x |
| Sequential write | 8,547 | 3,623 | 2,451 | 1,905 | 111x |
| Scan | 15,385 | 10,526 | 9,524 | 7,843 | 255x |

- Random and sequential writes cost the same, because both append to one log.
- 1,200 random reads a second pulled about 75 MB/s from GFS for about 1.2 MB/s of useful data (last figure derived).
- The first drop, from 1 to 50 servers, came from uneven load and other jobs on the machines.

**Production**: 14 busy clusters with 8,069 tablet servers handled over 1.2 million requests/s. Moving a tablet made it unavailable for typically under a second.

**Dependence on Chubby**, 14 clusters over 11 Chubby cells: some data was unavailable for 0.0047% of server hours on average, and 0.0326% for the worst cluster.

**Compression**: 10 to 1 for one version of web pages, against 3 or 4 to 1 for typical gzip on HTML. The Analytics click table (about 200 TB) shrank to 14% of its size.

## Chubby 2006

**Snapshot of one typical cell**, calls counted over ten minutes

| Item | Value |
|---|---|
| Clients | 22,000 direct, 32,000 proxied |
| Files stored | 22,000, of which 90% under 1 KB |
| Cached entries / distinct files cached | 230,000 / 24,000, so about 10 clients per file |
| Exclusive / shared locks held | 1,000 / 0 |
| Call rate | 1,000-2,000/s |
| Keep-alives | 93% of calls |
| Content writes / lock acquisitions | 680 / 31 per million calls |

**Outages**, 700 cell-days, excluding data-centre shutdowns: 61 in total and 52 under 30 s. The nine longer ones: network maintenance 4, suspected network faults 2, software 2, overload 1.

**Latency**: reads under 1 ms locally and 250 ms between opposite sides of the globe. Writes add 5-10 ms, or up to tens of seconds if a client that just failed had the file cached. Master elections usually took seconds, with cases up to 30 s. Overload typically began above 90,000 sessions.

## Dynamo 2007

**Setup for the paper's figures**: live system, (N, R, W) = (3, 2, 2), a couple of hundred identical nodes over several data centres. The authors withheld absolute request rates and data-centre latencies for business reasons.

| Measure | Result |
|---|---|
| p99.9 latency, 30 days around December 2006 | About 200 ms, some ten times the average |
| p99.9 with a write buffer of 1,000 objects | 5 times lower at peak |
| Nodes more than 15% off average load | About 10% of nodes at high load, up to 20% at low load |
| Cart requests that saw one version, 24 hours | 99.94% |
| Successful responses without time-out, two years | 99.9995%, with no data loss event |

**Who coordinates the request**, 24 hours

| | p99.9 read | p99.9 write | Average read | Average write |
|---|---|---|---|---|
| Server side, through a load balancer | 68.9 ms | 68.5 ms | 3.9 ms | 4.02 ms |
| Client library | 30.4 ms | 30.4 ms | 1.55 ms | 1.9 ms |

Low load balances *worse* because few popular keys are active. Clients refresh membership every 10 s, so a view can be that stale.

## Haystack 2010

**Setup**: one store machine with two quad-core Xeons, 48 GB of memory, 12 x 1 TB SATA disks in RAID-6 (about 9 TB usable), and a controller whose NVRAM cache is reserved for writes. 64 KB images unless noted; nearly every read reached disk.

| Workload | Reads/s | Average read | Images written/s |
|---|---|---|---|
| Raw random 64 KB disk reads (baseline) | 902 | 33.2 ms | |
| Reads only | 771 | 38.9 ms | |
| Reads only, 70% of them 8 KB | 878 | 34.2 ms | |
| Writes, one at a time | | | 6,099 |
| Writes in batches of 4 / 16 | | | 7,900 / 10,844 |
| 98% reads, 2% batches of 16 | 718 | 41.6 ms | 232 |
| 96% reads, 4% batches of 16 | 693 | 42.8 ms | 440 |

**Production, per day**: 120 million photos uploaded, 1.44 billion images written (4 sizes x 3 locations), 80-100 billion viewed, 10 billion read from Haystack. So only about a tenth of views reached Haystack. The "small" size was 84.4% of views.

- The internal cache hit about 80%, counting only images it is allowed to hold.
- Production batch writes took 1-2 ms and averaged 9.27 images. CPUs were 92-96% idle.
- The 28% cost saving and 4x read rate over appliances are stated without a table behind them.

## Dapper 2010

**Effect on a web search cluster**. Measurement error was 2.5% for latency and 0.15% for throughput.

| Requests traced | Average latency | Average throughput |
|---|---|---|
| All | +16.3% | -1.48% |
| 1 in 2 | +9.40% | -0.73% |
| 1 in 4 | +6.38% | -0.30% |
| 1 in 8 | +4.12% | -0.23% |
| 1 in 16 | +2.12% | -0.08% |
| 1 in 1,024 | -0.20% | -0.06% |

| Cost item, 2.2 GHz x86 | Value |
|---|---|
| Root / child span | 204 / 176 ns |
| Annotation, trace sampled / not sampled | 40 / 9 ns |
| Collection daemon, heavy load test | Under 0.3% of one core |
| Stored size per span | 426 bytes |
| Share of production network traffic | Under 0.01% |
| Sampled trace data | Over 1 TB a day, wanted for at least two weeks |

**Use**: about 200 engineers on a typical weekday, 750-1,000 in a week.

## Spanner 2012

**Micro-benchmark**: 4 KB operations served from memory, one 4-core server per zone, sites under 1 ms apart, 50 Paxos groups. "1D" is one replica with commit wait switched off.

| Replicas | Write latency | Read-only transaction | Snapshot read | Writes/s | Read-only/s | Snapshot reads/s |
|---|---|---|---|---|---|---|
| 1D | 9.4 ms | | | 4.0k | | |
| 1 | 14.4 ms | 1.4 ms | 1.3 ms | 4.1k | 10.9k | 13.5k |
| 3 | 13.9 ms | 1.3 ms | 1.2 ms | 2.2k | 13.8k | 38.5k |
| 5 | 14.4 ms | 1.4 ms | 1.3 ms | 2.8k | 25.3k | 50.0k |

Part of the throughput gain is an artefact: more replicas also meant more servers.

**Two-phase commit**, 3 zones of 25 servers

| Participants | 1 | 5 | 10 | 50 | 100 | 200 |
|---|---|---|---|---|---|---|
| Mean, ms | 17.0 | 31.5 | 30.0 | 42.7 | 71.4 | 150.5 |
| p99, ms | 75.0 | 104.5 | 95.6 | 93.7 | 131.2 | 320.3 |

**F1 in production**, 24 hours, measured from east-coast servers near the preferred leaders. Five replicas: two on the US west coast, three on the east.

| Operation | Mean | Standard deviation | Count |
|---|---|---|---|
| All reads | 8.7 ms | 376.4 ms | 21.5 billion |
| Single-site commit | 72.3 ms | 112.8 ms | 31.2 million |
| Multi-site commit | 103.0 ms | 52.2 ms | 32.1 million |

The read spread comes partly from only one of two leader sites having SSDs, and from a few very large reads.

**Losing a zone**, 5 zones, 50,000 reads/s, all leaders in one zone: a zone without leaders, no effect; the leader zone with warning, a 3-4% dip; the leader zone without warning, close to zero, recovered after about 10 s.

**Clocks**: a machine was 6 times more likely to have a bad CPU than a bad clock.

## Memcache 2013

| Measure | Result | Condition |
|---|---|---|
| Items fetched for one popular page | 521 average, 1,740 at p95 | Distinct items |
| Request latency at the web server | 333 µs median, 475 µs p75, 1.135 ms p95 | 7 days, production |
| Reads over UDP against TCP through the proxy | About 20% lower latency | Production |
| Reads dropped at peak | 0.25% | About 80% late or lost, the rest out of order |
| Peak database rate, herd-prone keys | 17,000 → 1,300 queries/s with leases | Cache misses over one week |
| Gutter | 99% fewer client-visible failures; 10-25% of failures turned into hits each day | Production; if a server dies outright, its hit rate passes 35% within 4 minutes |
| Deletes that found something to remove | 4% | All deletes issued |
| Deletes per packet | 18x better at the median | After batching through the proxy |
| Bandwidth between clusters | 40% less than within one | Average available |
| Peak reads per server after finer locking | 600k → 1.8M items/s | Lab: 24 threads, 32-byte values, 10 keys a request, under 1 ms average |

**Delete reliability**, 1 in a million sampled for 30 days

| Path | Within 1 s | Later |
|---|---|---|
| Within the master region | 99.99% | 99.999% after an hour |
| Between replica regions | 99.9% | 99.99% within 10 minutes |

**Four pools, per server**

| Pool | Miss rate | Reads/s | Median item | Mean item |
|---|---|---|---|---|
| Default (wildcard) | 1.76% | 262k | 169 bytes | 1.11 KB |
| One application | 7.85% | 96.5k | 269 bytes | 881 bytes |
| Replicated hot keys | 0.053% | 710k | 68 bytes | 66 bytes |
| Regional, rarely read | 6.35% | 9.1k | 5.31 KB | 31.8 KB |

## TAO 2013

**Workload**: random sample of 6.5 million requests over 40 days.

| Read type | Share of reads | Returned something |
|---|---|---|
| Range over edges | 40.9% | 31.0% |
| Get object | 28.9% | 100% |
| Get specific edges | 15.7% | 19.6% |
| Count edges | 11.7% | 55% non-zero |
| Time range over edges | 2.8% | 1.9% |

**Read latency seen by the client**, PHP client and network included, in ms

| Operation | Hit: median / average / p99 | Miss: median / average / p99 |
|---|---|---|
| Count | 1.1 / 2.5 / 28.9 | 5.0 / 26.2 / 186.8 |
| Get edges | 1.0 / 2.4 / 25.9 | 5.8 / 14.5 / 143.1 |
| Range | 1.1 / 2.3 / 24.8 | 5.4 / 11.2 / 93.6 |
| Time range | 1.3 / 3.2 / 32.8 | 5.8 / 11.9 / 47.2 |
| Get object | 1.0 / 2.4 / 27.0 | 8.2 / 75.3 / 186.4 |

**Other results**

- Overall read hit rate 96.4%.
- Average write: 12.1 ms in the master region, 74.4 ms from a region 58.1 ms away.
- Replica lag: under 1 s for 85% of the time, under 3 s for 99%, under 10 s for 99.8%.
- Failed queries: 4.9 in a million over 90 days, measured at web servers. The authors warn that one failure can hide others that were never sent.
- Failover paths carried 0.15% of follower misses and 0.045% of writes.
- Average payload: 97.8 bytes for edges that had data (39.5% had none), 673 bytes for objects.
- 1% of non-zero counts were above about 500,000, so extreme connectivity is routine.

## Quirks in the printed numbers

Quote around these, or mention them.

- **Dynamo, versions seen**: the printed shares for one to four versions add up to about 99.94%, not 100%. Use only the first one.
- **Dynamo, client-side coordination**: the text says averages improved by 3-4 ms, but the table shows a little over 2 ms.
- **Memcache, pool table**: the text describes the highest averages in a month; the caption says averages over 7 days.
- **Bigtable**: per-server rates fall with scale, so "scales to thousands of servers" does not mean linearly.
- **GFS**: master metadata per file averaged about 100 bytes in production. The "under 64 bytes" figures are per chunk and, separately, per file name entry.
