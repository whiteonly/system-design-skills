# Time-series databases

## What is special about time series

The workload is lopsided: nearly all writes append at "now", rows are almost never updated, queries read a range of time for a few series or aggregate across many, recent data is hot, and old data is dropped in bulk. A specialised layout exploits all of this for compression (10× or more) and cheap expiry.

Two sub-types get confused:

| | Metrics | Events |
|---|---|---|
| Shape | Fixed series sampled regularly, numeric | Irregular, many attributes |
| Examples | CPU, temperature | Clicks, trades, logs |
| Identity | Name + tags | Each event |
| Fits | Prometheus family, InfluxDB, Gorilla-type | ClickHouse, Druid, wide-column |
| Killer | Cardinality | Volume |

Events become metrics by aggregation: requests summarised into one-minute counts and latencies. The reverse is impossible, so decide which raw events to keep, and for how long, before discarding them.

**Sampling interval.** Sample faster than twice the highest frequency you care about, or a fast oscillation shows up as a slow one that does not exist. A CPU spike of 5 s is invisible at a 60 s interval. No database can recover what was never sampled.

## Data model

A **series** is a measurement plus a unique set of tags; each series holds ordered `(timestamp, value)` pairs per field.

`cpu{host="a1", region="eu", core="3"} → (t1, 0.42), (t2, 0.44), ...`

- **Tags** are indexed and filter or group. **Fields** are values and not indexed.
- An inverted index maps each `tag=value` to series IDs; a query intersects those lists, then reads the chunks.
- To the user this resembles a table, but storage is grouped by series and field, so reading one metric over a week touches contiguous data.

InfluxDB 1.x/2.x call their LSM variant the Time-Structured Merge tree (TSM): a WAL, an in-memory cache, and immutable files with a compressed block per series and field, organised in time shards. InfluxDB 3 replaced it with Parquet files and Apache Arrow/DataFusion, and is queried in SQL or InfluxQL. From the [vendor's page](https://www.influxdata.com/time-series-database/) (2026): Core, the free edition, is single-node and limited to 500 columns per table; high availability and long-range history are reasons it gives for the paid Enterprise edition. It is sold as supporting high cardinality, but the page itself warns that schema and resource limits remain. A write without a stated precision is read as nanoseconds, so timestamps sent in seconds land in 1970.

## Cardinality

Active series = product of tag value counts that actually occur together. 200 metrics × 500 hosts × 20 endpoints × 5 status classes = 10,000,000 series. At a few KB of memory each (3 KB here) for index and open chunk, that is 30 GB.

Never use user ID, request ID, email, raw URL or container ID as a tag on a metric. Containers add **churn**: each deployment creates new series while old ones linger in the index. Put high-cardinality identity in events, logs or traces and keep metrics aggregated. Set per-tenant series limits and drop labels at the collector.

## Compression

From Facebook's [Gorilla paper](http://www.vldb.org/pvldb/vol8/p1816-teller.pdf) (2015), now used in some form nearly everywhere:

- **Timestamps**: store the delta of deltas. Regular sampling gives zeros, one bit each. In their sample 96% of timestamps took that single bit. A second of jitter costs 9 bits, so align collection to a fixed schedule.
- **Values**: XOR with the previous float. An unchanged value costs one bit (51% of theirs). Otherwise store only the changed middle bits, either inside the same bit window as last time (about 27 bits) or with a new window (about 37). Integers held as floats do well, because their changed bits stay in the same place.
- **Block length** trades ratio against decode work: gains level off past two hours, where they stopped.

The paper reports an average of 1.37 bytes per 16-byte point on their data. Your data varies: noisy sensor floats compress far worse than slow gauges. Round to meaningful precision before storing.

Implementation trap: decoding is sequential, so a block cannot be entered in the middle or updated in place. That is why these stores reject or separately buffer late data. (The paper's algorithm uses control bits `10` for "same window" and `11` for "new window"; one later sentence attaches the wrong case letter to `10`.)

**Sizing.** 1 M series every 10 s = 100,000 points/s = 8.64 billion a day. Raw at 16 B: 138 GB a day. At 1.37 B: 11.8 GB. At 13 months (395 days): 4.7 TB before replication. Downsampling to 5-minute aggregates cuts point count 30×; keeping min, max, sum and count multiplies by 4, for a net 7.5×.

Other codecs: delta plus bit-packing for integers, dictionary and run-length for tags, then general compression (zstd) on cold blocks.

## Storage layout

1. WAL plus an in-memory head of recent chunks (Prometheus: about 2 hours; Gorilla kept 26 hours entirely in memory).
2. Immutable blocks by time range, each with its own index.
3. Compaction joins small blocks into larger ones.
4. Retention deletes whole blocks: no row deletes, no tombstones.
5. Old blocks move to object storage (Thanos, Mimir, Cortex, VictoriaMetrics variants, InfluxDB 3).

**Worked design: Gorilla** (2015). The HBase store behind Facebook's monitoring held 2 PB, and its 90th-percentile query took seconds. Measurement showed that at least 85% of queries wanted the last 26 hours, so the team put an in-memory write-through cache in front instead of replacing it.
- *Size check*: 12 M points/s × 93,600 s × 1.37 B = 1.54 TB, consistent with the 1.3 TB on 20 machines they launched with (80 machines 18 months later). At 16 B a point it would be 18 TB; compression is what made memory affordable.
- *Durability given up on purpose*: up to 64 KB, one or two seconds of data, sits unflushed and is lost in a crash. For alerting, being writable and recent matters more than being complete.
- *Two regions, written independently, never reconciled.* Reads go to the nearest; a partial answer is retried in the other and otherwise returned flagged as partial. After a region outage longer than a minute, its copy is not trusted until it has been healthy for 26 hours.
- *Result*: queries at least 70× faster, and usage grew from 450 to over 5,000 queries/s. Fast reads create demand, so plan capacity for it.

Copy the method: find out which time range people really query, and size the fast tier for that. Do not copy the lossy write path for billing or audit data.

**Out-of-order and late data** conflicts with this. Options are a bounded acceptance window, a separate out-of-order head merged later, or rejection. Know which your store does, because phones and IoT gateways deliver hours late.

## Rollups and queries

Keep raw for days, 1-minute for weeks, hourly for years. Rules:

- Store sum and count, not averages; averages cannot be re-aggregated.
- Percentiles cannot be averaged either. Store histograms or mergeable sketches (DDSketch, t-digest, HDR); see [probabilistic-structures.md](probabilistic-structures.md).
- Rate of a counter must handle resets, and is computed *before* summing across hosts.
- Align step to rollup resolution, and cap points per panel (a 1,000-pixel graph needs no more than about 1,000 per series).

## Options

| Store | Model | Good for | Watch |
|---|---|---|---|
| Prometheus (plus Mimir, Thanos, VictoriaMetrics) | Pull, PromQL | Infrastructure metrics | Cardinality; not for billing-grade accuracy |
| InfluxDB | Push, tags/fields | IoT, metrics | Large changes between major versions |
| TimescaleDB | Postgres hypertables | Series joined with business data | Single-primary writes |
| ClickHouse | Columnar | High-volume events, high cardinality | Batch inserts |
| Cassandra / ScyllaDB | Buckets by series and time | Extreme write rate, simple reads | You build aggregation; [wide-column.md](wide-column.md) |
| Druid / Pinot | Pre-aggregated segments | Dashboards for many users | [olap-columnar.md](olap-columnar.md#druid-and-real-time-olap) |
| Plain Postgres | Partitions + BRIN | Up to some billions of rows | Vacuum, manual rollups |

**Relational approach** (Timescale argues for it in [this post](https://blog.timescale.com/blog/time-series-data-why-and-how-to-use-a-relational-database-instead-of-nosql-d0cd6975e87c)): partition by time so the active indexes stay in memory, and old partitions drop instantly.

```sql
CREATE TABLE reading (device_id int, ts timestamptz, temp real, hum real)
  PARTITION BY RANGE (ts);
CREATE TABLE reading_2026_12 PARTITION OF reading
  FOR VALUES FROM ('2026-12-01') TO ('2027-01-01');
CREATE INDEX ON reading (device_id, ts DESC);   -- one device over time
CREATE INDEX ON reading USING brin (ts);        -- wide time scans
-- expiry: DETACH PARTITION ... CONCURRENTLY, then DROP TABLE
```
Row overhead is what hurts here: about 28 B of header and pointer around 20 B of data. Timescale's columnar compression, or grouping readings into arrays, addresses that. Size partitions so the active one and its indexes fit in about a quarter of RAM.

The Timescale post measures why that matters, on Postgres 9.6.2 with 8 cores. Inserts into one big table with a randomly keyed index started above 15,000 rows/s and collapsed after about 50 M rows. Split into time chunks, the same load held 14,400 rows/s regardless of size, and batches of 10,000 rows reached 130,000 rows/s, about 15× plain Postgres at a couple of hundred million rows. Read this vendor benchmark carefully: the losing side was a *single unpartitioned* table. Native partitioning with small active indexes should capture most of the insert gain; Timescale adds automation, compression and continuous aggregates.

**Choosing the chunk interval**

| Policy | Weakness |
|---|---|
| Fixed time (one day) | Outgrows memory as ingest grows; too short means many tables per query |
| Fixed size (1 GB) | One early timestamp from a bad clock stretches the open chunk's range; boundaries do not match retention |
| Interval adjusted from recent volume | Best in theory. Timescale shipped it, then deprecated it (note on the page, 2021) |

So use a fixed interval, compute it from bytes per day, and review it when ingest doubles. Reject timestamps far in the future at the edge.

> Source correction: the post lists MongoDB's WiredTiger among LSM engines. WiredTiger can run as an LSM, but MongoDB uses its B-tree. The claim that LSM stores handle secondary indexes poorly is also too broad: MyRocks and CockroachDB maintain them transactionally.

## A small TSDB, to understand one

```python
class TSDB:
    def __init__(s): s.series, s.index = {}, {}          # id -> points, (tag,val) -> ids
    def write(s, name, tags, ts, v):
        sid = (name, tuple(sorted(tags.items())))
        if sid not in s.series:
            s.series[sid] = []
            for kv in [("__name__", name), *tags.items()]:
                s.index.setdefault(kv, set()).add(sid)
        s.series[sid].append((ts, v))                    # assumes time order
    def query(s, name, tags, t0, t1, step):
        ids = set.intersection(*(s.index.get(kv, set())
                                 for kv in [("__name__", name), *tags.items()]))
        out = {}
        for sid in ids:
            for ts, v in s.series[sid]:                  # real engines binary-search chunks
                if t0 <= ts < t1:
                    out.setdefault(ts - ts % step, []).append(v)
        return {b: sum(x) / len(x) for b, x in sorted(out.items())}
```
It shows the three essentials: series identity, inverted index, append-only points. Real engines add the WAL, compressed chunks, time blocks, compaction and retention.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Memory climbs, then out-of-memory restart loop | Cardinality explosion after a deploy | Find top label by series count; drop it at ingest; limits |
| Slow start after a crash | Long WAL replay | More frequent head compaction, faster disk, sharding |
| Gaps in graphs | Out-of-order rejects or scrape failures | Check reject counters |
| Dashboards slow only over long ranges | Raw data scanned | Recording rules, downsampling |
| p99 looks too low | Averaged percentiles | Histograms |
| Partition missing at midnight | No job created it | Create ahead; alert on missing future partitions |
| Monitoring dies along with production | Shared infrastructure | Separate failure domain |

## Monitoring

Active series and churn, samples ingested and rejected, head memory, WAL size, compaction duration, query latency by range, bytes per sample, retention job success, future partition count.

## Cases

**[Beringei](https://code.facebook.com/posts/952820474848503/beringei-a-high-performance-time-series-storage-engine/)** (Facebook, 2017) is the open-source form of Gorilla, usable as an embedded library or a sharded service. By then it held up to 10 billion series for 24 hours and served 18 M queries a minute; a point became readable about 300 µs after the write, and one machine compressed over 1.5 M points/s. The repository has since been archived (recalled), so study it rather than adopt it.

**[Heroic](https://labs.spotify.com/2015/11/17/monitoring-at-spotify-introducing-heroic/)** (Spotify, 2015): Cassandra for points, Elasticsearch for the tag index, 50 M series on over 200 Cassandra nodes. That is only about 250,000 series per node, the price of building on a general store. Its lasting ideas: treat the index as derived data that can be rebuilt from the pipeline or Cassandra; buffer through Kafka so a slow store delays metrics and does not lose them; keep each zone's cluster independent and federate queries, so a zone failure hides only that zone's data; and run a local agent on every host, so applications need almost no configuration.

**[Roshi](https://developers.soundcloud.com/blog/roshi-a-crdt-system-for-timestamped-events)** (SoundCloud, 2014) stores timestamped *events* and is closer to a feed store than a metrics store. It replaced copying each event into every follower's Cassandra row with one append to the author's list, merged when read. The projected dataset shrank to around 100 GB, small enough for memory (Redis sorted sets), and unfollowing took effect at once. Writes form a last-writer-wins set, so replays and reordering are harmless and reads can repair replicas. The cost is a read that may merge thousands of lists within a request. The feed trade-off itself belongs to sd-case-studies.

Not opened: [Goku at Pinterest](https://medium.com/@Pinterest_Engineering/goku-building-a-scalable-and-high-performant-time-series-database-system-a8ff5758a181), [Atlas at Netflix](https://medium.com/netflix-techblog/introducing-atlas-netflixs-primary-telemetry-platform-bd31f4d8ed9a) (in-memory dimensional), [MetricsDB at Twitter](https://blog.twitter.com/engineering/en_us/topics/infrastructure/2019/metricsdb.html). Event data: [AresDB at Uber](https://eng.uber.com/aresdb/) (GPU analytics), [Netflix scaling time series storage](https://medium.com/netflix-techblog/scaling-time-series-data-storage-part-ii-d67939655586) and its later [time-series abstraction layer](https://netflixtechblog.com/introducing-netflix-timeseries-data-abstraction-layer-31552f6326f8).

Gorilla and Beringei exist because HBase took the writes well and answered dashboards slowly; Roshi exists because storing a copy per follower grew too costly. With today's open-source options you seldom need to build one.
