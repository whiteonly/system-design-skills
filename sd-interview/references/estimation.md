# Estimation

Back-of-the-envelope maths for interviews: constants, formulas, worked examples, and the mistakes that make an estimate useless. An estimate is good if it is within about 3x and changes a decision.

## Constants to know cold

**Time.** A day is 86,400 s (use 10^5 and accept a 16% error). A month is 2.6 million s. A year is 31.5 million s.

| Volume | Per second |
|---|---|
| 1 million a day | 12 |
| 100 million a day | 1,160 |
| 1 billion a day | 11,600 |
| 1 million a month | 0.4 |
| 1 billion a month | 386 (use 400) |

**Powers of two.** 2^10 is about a thousand (KB), 2^20 a million (MB), 2^30 a billion (GB), 2^40 a trillion (TB), 2^50 PB. Also: 2^8 = 256, 2^16 = 65,536, 2^32 = 4.29 billion, 2^63 = 9.2 x 10^18.

**Key spaces.** 62^6 = 56.8 billion; 62^7 = 3.52 trillion; 62^8 = 218 trillion. UUID v4 has 122 random bits.

**Typical sizes.** ID 8 B, UUID 16 B, timestamp 8 B, short text row 200 B-1 KB, JSON API response 2-20 KB, web photo 200 KB-2 MB, 1080p video about 5 Mbps (2.25 GB per hour).

## Latency numbers

The classic table comes from Jeff Dean's talks of 2009-2011. The ratios still teach the right instincts, but disk and network have moved. Use the right column in a design today, and treat it as an order of magnitude.

| Operation | Classic | Current hardware, roughly |
|---|---|---|
| L1 cache hit | 0.5 ns | 1 ns |
| Main memory reference | 100 ns | 80-120 ns |
| Mutex lock and unlock, uncontended | 25 ns (100 ns in some versions) | 15-25 ns |
| Compress 1 KB, fast codec | 3 µs or 10 µs, by version | 1-3 µs |
| Random 4 KB read, SSD | 150 µs | 20-100 µs (local NVMe) |
| Random read, network block storage | n/a | 0.5-2 ms |
| Read 1 MB from memory | 250 µs | 50-100 µs |
| Read 1 MB from SSD | 1 ms | 0.2-0.5 ms (NVMe) |
| Read 1 MB from spinning disk | 20 ms or 30 ms, by version (plus a 10 ms seek) | 5-10 ms (seek still about 5-10 ms) |
| Round trip in one datacentre | 500 µs | 100-500 µs; 0.5-2 ms across zones |
| Round trip California-Netherlands | 150 ms | about 140-150 ms (physics) |

Derived rules: about 2,000 sequential round trips fit in a second inside a datacentre, and 6 or 7 fit between continents. So avoid chatty protocols across regions, and batch.

**Operating system costs**, which [Neil Conway's 2009 post](http://everythingisdata.wordpress.com/2009/10/17/numbers-everyone-should-know/) adds to the table: a system call was about 400 ns on 2005 hardware and about 60 ns at best on 2009 hardware; a context switch about 3 µs bare, and nearer 30 µs once the refilling of CPU caches is counted. So a thread per request costs more through cold caches than through the switch itself.

**Using the table: is compression worth it?** Sending 2 KB at 1 Gbps takes about 20 µs. Halving it saves 10 µs and costs 6 µs of CPU at 3 µs per KB: a small gain. At 10 Gbps the whole send takes 2 µs, so compressing inside a datacentre no longer lowers latency; it pays only where bandwidth is scarce or billed.

> Source correction: two versions of the table circulate. The [LADIS 2009 one](http://everythingisdata.wordpress.com/2009/10/17/numbers-everyone-should-know/) has 20 ms for 1 MB from disk, so disk is 80x slower than memory. The [one from the Stanford talk](http://highscalability.com/blog/2011/1/26/google-pro-tip-use-back-of-the-envelope-calculations-to-choo.html) has 30 ms, so 120x. Texts that quote "80x" beside a 30 ms table have mixed the two. The second article also says that writes cost 40 times as much as reads, with no context: treat that as a property of one system, not a constant to reuse.

## Capacity rules of thumb

Starting points for a sketch; always say "I'd load test this". They depend on row size, hardware and query shape.

| Component | One node, order of magnitude |
|---|---|
| Stateless service doing light I/O | 1k-10k requests/s |
| PostgreSQL or MySQL, indexed point reads from memory | 10k-100k/s |
| PostgreSQL or MySQL, small durable transactions | 1k-20k/s |
| Redis, simple commands on one thread | around 100k/s; several times more with pipelining |
| Kafka broker | 100s of MB/s |
| WebSocket server, mostly idle connections | 100k-1M, limited by memory and kernel tuning |
| Lucene-type search shard | 10-50 GB per shard |
| 10 Gbps network card | 1.25 GB/s |

> Source correction: the older solutions call 400 writes/s "tough" for one SQL primary. That was cautious even then. On current hardware a single primary takes thousands of small transactions per second. Justify sharding with data size, write rate in the thousands, or fault isolation.

## Five formulas

1. **QPS** = daily users x actions per user / 86,400. **Peak** = average x peak factor: 2-3 for global consumer traffic, 5-10 for one country or business hours, 100+ for a ticket drop.
2. **Storage** = items per day x bytes per item x retention x copies x (1 + index overhead). Copies are 3 for replication, about 1.3-1.5 for erasure coding. Index overhead is often 30-100% for row stores.
3. **Bandwidth** = QPS x bytes. Convert to bits for network links: 1 GB/s = 8 Gbps. Compute ingress and egress separately.
4. **Cache memory** = distinct hot items x (item size + overhead). Overhead is about 50-100 B per key in Redis.
5. **Servers** = peak QPS x service time / (workers per server x target utilisation). This is Little's law: concurrency = arrival rate x latency.

**Why utilisation must stay near 60-70%.** For a simple queue (M/M/1), response time = service time / (1 - utilisation). At 50% it is 2x the service time, at 80% 5x, at 90% 10x. Add the N+1 rule: if three zones each run at 60% and one dies, the other two rise to 90%. To survive a zone loss at 70%, run at 47% in normal operation.

**Tail amplification.** If a request fans out to 100 shards and each has a 1% chance of being slow, the chance that at least one is slow is 1 - 0.99^100 = 63%. So the p99 of a shard becomes the median of the page. Reduce the fan-out, hedge requests, or return partial results.

**Availability.** In series, multiply: five dependencies at 99.9% give 99.5%. In parallel with independent failures, multiply the failure rates: two at 99% give 99.99%, but real failures are correlated, so say so.

| Target | Downtime a year | A day |
|---|---|---|
| 99% | 3.65 days | 14.4 min |
| 99.9% | 8.76 h | 86.4 s |
| 99.99% | 52.6 min | 8.64 s |
| 99.999% | 5.26 min | 0.86 s |

## Worked example: a read-heavy key lookup

URL shortener, 100M new links a month, 100 reads per write, 10-year retention.

- Writes: 100M / 2.6M s = 38/s. Peak at 5x: 190/s.
- Reads: 3,860/s. Peak: 19k/s.
- Rows: 100M x 120 months = 12 billion. At 500 B: 6 TB, or 18 TB with three copies.
- Keys: 12B of 3.52 trillion 7-character codes is 0.34% full. A random code collides about 1 time in 290, so insert-and-retry is fine.
- Cache: suppose 10M distinct links receive most of the clicks. 10M x 600 B = 6 GB. One small cache pair.

*Decisions made*: writes fit one node, but 6 TB argues for a partitioned key-value store; the cache is small; no elaborate key service is needed.

> Source correction: a common shortcut caches "20% of daily requests" (20% x 350M x 500 B = 35 GB). Requests are not distinct items. A cache holds distinct keys, so size it from the number of distinct hot keys and the hit-rate curve.

## Worked example: fan-out write

Social feed, 500M posts a day, average 10 deliveries per post, 100M active users.

- Posts: 5,800/s. Deliveries: 58k/s. Peak at 3x: 174k/s, comfortable for a sharded in-memory store.
- Timeline memory: 100M users x 800 entries x 20 B = 1.6 TB per copy, plus overhead. That is around 30 nodes of 64 GB at 85% use, before replicas.
- One account with 50M followers: at 1M inserts/s, one post takes 50 s to deliver and starves everybody else.

*Decision*: push for normal accounts, pull for the few at the top.

## Worked example: long-lived connections

Chat, 50M daily users, half connected at peak.

- 25M connections at 250k per server = 100 servers, plus a third for zone loss = 133.
- Memory: 25M x 20 KB = 500 GB across the fleet, 5 GB per server. Fine.
- Heartbeats every 30 s: 833k/s. They must be handled on the connection server, not written to a database each time.
- If one server dies, 250k clients reconnect. Without jitter that is a spike of 250k TLS handshakes. Spread over 60 s it is 4,200/s.

## Worked example: media

Video service, 200M daily users each watching 1 hour at 5 Mbps.

- Average concurrency: 200M x 1/24 = 8.3M. Peak at 3x: 25M streams.
- Peak egress: 25M x 5 Mbps = 125 Tbps. No origin serves that, so the design is about edge caches inside access networks.
- Daily egress: 200M x 2.25 GB = 450 PB.

> Source correction: a streaming estimate that uses only upload bytes (500 TB/day, 5.8 GB/s) misses the point. In the same example, 1 billion views x 100 MB is 100 PB a day of egress, 200 times larger.

## Worked example: moving objects

Ride hailing, 1M drivers online, a location ping every 4 s, 100 B each.

- 250k writes/s and 25 MB/s. Rides are only 10M a day, or 116/s.
- Current positions: 1M x 100 B = 100 MB. It fits in memory on one machine; partition for throughput and fault isolation, not size.
- History: 250k x 100 B x 86,400 = 2.2 TB a day. Send it to a log and object storage.

> Source correction: counting only rider actions gives 12k/s and hides the dominant load, which is the driver pings.

## Worked example: how long does this take?

Generate an image results page with 30 thumbnails, reading a 256 KB image for each. This is Jeff Dean's own example ([2011 write-up](http://highscalability.com/blog/2011/1/26/google-pro-tip-use-back-of-the-envelope-calculations-to-choo.html)).

- Spinning disk, one at a time: 30 x (10 ms seek + 256 KB / 30 MB/s, about 8.5 ms) = 560 ms.
- All reads issued in parallel: about 18 ms on paper. The article expects 30-60 ms in reality, because disk times vary and the page waits for the slowest of 30.
- Our update, local NVMe, one at a time: 30 x (0.1 ms + about 0.1 ms) = 6 ms.
- Decoding and resizing at an assumed 10 ms of CPU each: 300 ms of CPU, now the largest cost.

*Decision*: on the disks of 2011, parallel reads were the answer. On current hardware the CPU work decides, so precompute thumbnails at upload and serve them from an edge cache. If a number in the sum is unknown (your decode time, your cache write time), prototype that one part instead of the whole design.

## Worked example: does it fit on one machine?

Check this before drawing a cluster.

- A week of sales, 1 billion a month at 40 B: 233M rows, 9.3 GB. One machine can aggregate it in seconds to minutes.
- A 5-billion-edge social graph at 16 B an edge: 80 GB. It fits in the memory of a large server; partition for request rate and availability.
- 10 billion crawled URLs in a Bloom filter with a 1% false-positive rate: 9.6 bits each, 12 GB.
- Tweet IDs on one ordinary server of 2012: 24 GB, less about 5 GB for the system and 2 GB for requests, leaves 17 GB, or 2.1 billion 8-byte IDs in a packed array. A hash set holds far fewer. ([Hodges, 2013](https://www.somethingsimilar.com/2013/01/14/notes-on-distributed-systems-for-young-bloods/); the final division is ours.)

**Reality check: Plenty of Fish, about 2008.** One developer ran a top-30 US site on five servers: two load-balanced web servers (two quad-core CPUs, 8 GB each) and three database servers. Load: 1.2 billion page views a month, 500-600 requests/s, near 64,000 open connections, 200 Mbps of a 1 Gbps line. A CDN carried the images: 171 million a day, 1 TB ([Atwood's summary](https://blog.codinghorror.com/my-scaling-hero/)). Check the sums: 1.2 billion a month is 460/s on average, and 1 TB / 171M is about 6 KB an image, so these were thumbnails. The image bytes were elsewhere, which left a small job for the servers. What hurt was data, not requests: one table passed 3 billion rows, and the owner said that each doubling of the database multiplied the cost of running the site by six.

## Cost sanity check

Senior rounds may ask. Use ratios, since prices change (check current docs): internet egress is usually the largest line for media; object storage is several times cheaper per GB than block storage, which is far cheaper than memory; cross-zone and cross-region traffic is billed. For the video example above, even at an assumed 0.01 USD per GB, 450 PB a day is 4.5M USD a day. That explains why large streamers place their own caches in access networks.

## Mistakes

- Mixing bits and bytes, or thousands and millions. Write the unit on every line.
- False precision. "About 40/s", not "38.58/s".
- Average only. Size for peak, and name the peak factor.
- Forgetting replicas, indexes, and the 30% free space that compaction and failover need.
- Computing numbers and never using them.
- Treating daily users as concurrent users. Concurrency = users x session time / day.
- Treating open sessions as busy connections. In a chat assistant, 69k prompts/s that each stream for 20 s are 1.4M open streams, although 20M people may have a conversation on screen. Size each resource with *its own* holding time (`llm-product-designs.md`).
- Presenting hundreds of requests per second as a lot. Already in 2013, [Hodges](https://www.somethingsimilar.com/2013/01/14/notes-on-distributed-systems-for-young-bloods/) called thousands per second from one machine a low bound for an ordinary CRUD service.
- Never checking. Estimate something that you run, write a micro-benchmark, and explain the gap.

## Sources for depth

[Latency numbers gist](https://gist.github.com/jboner/2841832), [Use back of the envelope calculations](http://highscalability.com/blog/2011/1/26/google-pro-tip-use-back-of-the-envelope-calculations-to-choo.html), [Jeff Dean's LADIS keynote](http://www.cs.cornell.edu/projects/ladis2009/talks/dean-keynote-ladis2009.pdf), and videos on [capacity estimation at Google](https://www.youtube.com/watch?v=modXC5IWTJI) and [estimates at AWS](https://www.youtube.com/watch?v=-3qetLv2Yp0). For queueing and load-testing practice go to `sd-reliability`.
