# OLTP vs OLAP and column stores

Covers the storage and modelling side. Warehouse pipelines, lakes, ETL and stream processing belong to sd-search-geo-bigdata.

## OLTP and OLAP

| | OLTP | OLAP |
|---|---|---|
| Question | "Show order 9001", "take payment" | "Revenue by region per week" |
| Rows per query | Few | Millions to billions |
| Columns per query | Most | A few of many |
| Writes | Small, concurrent, transactional | Batches or streams, append |
| Concurrency | Thousands | Tens, or thousands for user-facing dashboards |
| Layout | Row | Column |
| Schema | 3NF | Star, or wide denormalized |
| Goal | p99 latency | Scan throughput, cost per query |

Separate them because one report can evict the OLTP cache, hold a snapshot open, and saturate I/O. Steps, in order of effort: off-peak summary table; read replica; CDC into a column store; full warehouse. **HTAP** systems (TiDB with TiFlash, SingleStore, AlloyDB) keep a row copy and a column copy in one product; they simplify freshness, not capacity planning.

## Why columns are fast

1 billion rows × 100 columns × 8 B = 800 GB. A query on 3 columns:

| Layout | Bytes read | At 2 GB/s |
|---|---|---|
| Row | 800 GB | 400 s |
| Column | 24 GB | 12 s |
| Column, 5× compressed | 4.8 GB | 2.4 s |

Then come further gains:
- **Encodings** on similar values: dictionary, run-length, delta, bit-packing. Sorted low-cardinality columns shrink enormously.
- **Skipping**: min/max per block (zone maps), partition pruning, Bloom filters. Works only if data is *sorted or clustered* by the filter column.
- **Vectorised execution**: operators handle batches of about 1,000-10,000 values with SIMD, sometimes directly on encoded data.
- **Late materialization**: filter on narrow columns, then fetch others only for surviving rows. On a sample of Facebook's batch queries, reading columns lazily cut data fetched by 78% but CPU by only 14% ([Presto paper](https://research.fb.com/wp-content/uploads/2019/03/Presto-SQL-on-Everything.pdf?), 2019): I/O and CPU savings are separate, so measure both.

The bill: reading a whole row touches 100 places, and single-row inserts or updates are very expensive. Engines take micro-batches and merge in the background, using delete bitmaps or merge-on-read for changes.

## Star and snowflake schemas

A **fact** table records events at a declared **grain** ("one row per order line"), with foreign keys and numeric measures. **Dimension** tables describe who, what, where, when.

```sql
SELECT d.year, d.month, s.region, sum(f.net_amount)
FROM fact_order_line f
JOIN dim_date d  ON d.date_key  = f.date_key
JOIN dim_store s ON s.store_key = f.store_key
WHERE d.year = 2026 GROUP BY 1, 2, 3;
```

- **Star**: dimensions denormalized, one join each. Default. Dimensions are small, so their redundancy costs little.
- **Snowflake**: dimensions normalized (product → category → department). Less redundancy, more joins. Worth it for very large dimensions, or ones shared and updated often.
- **One wide table**: joins done beforehand. Often fastest on ClickHouse, BigQuery or Druid; attribute changes mean rewriting.

Decide the grain first; mixed grain causes double counting. Classify measures: additive (sales), semi-additive (balances: not across time), non-additive (ratios: store numerator and denominator). For attribute history use slowly changing dimensions: type 1 overwrites, type 2 adds a row with validity dates and a new surrogate key, so old facts keep the old attribute.

## Physical design in MPP warehouses

A join is cheap when matching rows sit on the same node, and otherwise needs a shuffle. In **Redshift** terms:

- **Distribution**: `KEY` on the main fact join column (co-locates, risks skew), `ALL` for small dimensions, `EVEN` when nothing fits, or `AUTO`.
- **Sort key**: the usual filter, normally time first. Zone maps then skip 1 MB blocks.
- **Loading**: `COPY` from many compressed files, roughly a multiple of the slice count. Never row inserts.
- **Housekeeping**: `VACUUM` to re-sort and `ANALYZE`, now largely automatic.
- **Workload management**: separate queues, so dashboards survive data science.

Check skew: if one of 16 slices holds 25% of rows rather than 6.25%, the query takes about 4× as long.

**What a warehouse really runs.** AWS's scan of the Redshift fleet ([2018](https://www.allthingsdistributed.com/2018/11/amazon-redshift-performance-optimization.html)) contradicts the picture of a few giant scans. Customers ran nearly as many insert, update and delete statements as SELECTs. Most queries finished within 100 ms, while total time was spread about evenly over the duration buckets, so tuning only the slowest reports leaves most of the time untouched. 87% of customers had no significant queueing; the rest had bursts of about 10 minutes. That is the case for burst capacity (Concurrency Scaling: a transient cluster, with an hour of credit earned per 24 hours of main-cluster use at launch) over a permanently larger cluster. The same post claims large wins over unnamed competitors. Treat that as vendor marketing, and take its sound advice: use a published benchmark with scripts you can rerun.

Other tuning write-ups, not opened: [Hudl, low-hanging fruit](https://www.hudl.com/bits/the-low-hanging-fruit-of-redshift-performance) and [GIPHY, scaling without scaling costs](https://engineering.giphy.com/scaling-redshift-without-scaling-costs/). The [Drivy tips](https://drivy.engineering/redshift_tips_ticks_part_1/) link now leads to a careers page. All predate RA3 nodes (compute separated from storage) and much automation, so check each tip against current documentation.

**Snowflake, BigQuery and Databricks** separate storage from compute from the start: choose clustering or partition columns, and control cost by bytes scanned or compute time. Require a partition filter on big tables.

**ClickHouse**: `ORDER BY` in the MergeTree is the main decision: low-cardinality filter columns first, time later. Insert in batches of thousands of rows or use async inserts; too many small parts gives the "too many parts" error. `ReplacingMergeTree` deduplicates only at merge time, so queries must still handle duplicates.

```sql
CREATE TABLE events (tenant UInt32, type LowCardinality(String), ts DateTime, user UInt64, v Float64)
ENGINE = MergeTree PARTITION BY toYYYYMM(ts) ORDER BY (tenant, type, ts);
```

**DuckDB** gives the same techniques in-process. It is often enough up to hundreds of GB on one machine.

## Druid and real-time OLAP

Druid, Pinot and ClickHouse serve sub-second aggregates over fresh event streams to many users.

Druid's design:
- **Segments**: immutable column files partitioned by time, targeting about 5 million rows each. String dimensions are dictionary-encoded with bitmap indexes.
- **Roll-up at ingestion**: events with equal dimensions in the same time bucket become one row. If 1 billion events have 20 million distinct (minute, dimensions) combinations, storage falls 50×. You lose the individual events.
- **Roles**: ingestion tasks read Kafka and serve fresh data; Historicals serve segments loaded from deep storage (S3/HDFS); Brokers scatter and merge; Coordinator and Overlord manage; metadata in SQL plus ZooKeeper.
- **Weak at**: large joins, row updates, exact distinct counts (use sketches).

Choose it when the queries are known group-bys on time plus dimensions, freshness is in seconds, and concurrency is high. ClickHouse is simpler to run and more flexible; Pinot is strong for user-facing analytics with upserts.

**[eBay monitoring](https://tech.ebayinc.com/engineering/monitoring-at-ebay-with-druid/)** (2019) fits that description closely. Over 5,000 applications emit 8 M events/s on average and 10 M at peak, each with 11 fixed dimensions and two metrics (count and summed latency). Home-made cube jobs had been taking minutes and failing at high cardinality.
- *Why roll-up works here*: there are 1.4-2 M distinct dimension combinations. 8 M/s is 480 M events a minute, stored as at most 2 M one-minute rows, a reduction of at least 240×. With a user ID as a twelfth dimension it would vanish.
- *Granularity*: 1 minute, 15 minutes, 1 hour and 1 day are kept, and the query layer picks one from the time range asked for.
- *Two independent clusters*, one per data centre, with 2 replicas each. A layer in front compares their event counts every minute; if they differ by 0.5% or more, it sends queries to the more complete one. This cheap check catches silent ingestion loss, which health checks miss.
- *Size*: per data centre 80 historicals, 15 brokers and a few hundred ingestion nodes. Ingestion, not storage, dominated. End-to-end delay stayed under 10 s.
- *Dated*: they loaded through Tranquility; current Druid reads Kafka directly.

Other cases, not opened: [Airbnb](https://medium.com/airbnb-engineering/druid-airbnb-data-platform-601c312f2a4c), [Walmart](https://medium.com/walmartlabs/event-stream-analytics-at-walmart-with-druid-dcf1a37ceda7), [Netflix quality of experience](https://netflixtechblog.com/how-netflix-uses-druid-for-real-time-insights-to-ensure-a-high-quality-experience-19e1e8568d06). Docs: [Druid](https://druid.apache.org/).

## Presto and Trino: SQL over storage you already have

Presto ([paper: "SQL on Everything"](https://research.fb.com/wp-content/uploads/2019/03/Presto-SQL-on-Everything.pdf?)) is a query engine with no storage of its own. In 2019 the original authors' fork left Facebook's project and is now called **Trino**; Amazon Athena is built on this line.

Mechanism: a coordinator parses and plans, splits work into stages, and workers process **splits** (chunks of files or table ranges) in memory, streaming pages between stages. Connectors expose Hive/Iceberg tables, MySQL, Cassandra, Kafka and more, and accept pushed-down filters.

Design choices in the paper (version 0.211, 2018) that explain how it behaves:
- **Shuffles stay in memory and stream over HTTP.** Results appear before all input is read, which makes it fast for interactive work. Hive and Spark write shuffle data to disk, so they can restart a stage; here a lost worker fails every query running on it, and the client must retry.
- **Splits are handed out lazily**, to the worker with the shortest queue. A `LIMIT` query often ends before the file listing does. The side effect is an unreliable progress bar.
- **CPU is shared by time slices** of at most one second, and queries that have used little CPU so far go first. Cheap queries therefore stay quick on a busy cluster.
- **Slow clients cost memory.** A BI tool on a slow link can pin gigabytes of buffers unless the engine throttles its query.
- **One engine, separate clusters.** Facebook ran sub-5-second advertiser reports on tens of nodes over sharded MySQL, and hours-long ETL on up to 1,000 nodes over the warehouse. Data layout made the difference: tables partitioned alike on the join key skip the shuffle.

**Memory limits, worked** (the paper's example). 500 nodes × 100 GB = 50 TB. At 5 TB per query, 10 queries fit if data is even, at 10 GB per node each. Allow one node to receive twice the average and the per-node limit becomes 20 GB, so only 5 are guaranteed. Skew halves safe concurrency. Real clusters overcommit and define what happens on exhaustion: spill, or kill the largest query.

What decides performance:
- **Files**: Parquet or ORC, 128 MB-1 GB, sorted by common filters. Thousands of tiny files are the most frequent cause of slowness. Compact them.
- **Partitions**: prune on date; avoid high-cardinality partition columns. Compare the partition column directly: a function around it can stretch *planning* itself, as the engine works out which partitions qualify.
- **Joins**: broadcast the small table, partition the large; needs table statistics. Without them, list the largest table first and the smallest last, because the right side is built in memory. Keep non-equality conditions out of `ON` where the join type allows.
- **Sorting**: a global `ORDER BY` on a large result funnels through one node. Add a `LIMIT` or leave it out.
- **Memory**: a query exceeding its limit fails. Spill and fault-tolerant execution (Trino) help long jobs; otherwise use Spark.
- **Caching**: object storage latency dominates small scans. Uber wrote about [an Alluxio local cache](https://www.uber.com/en-MY/blog/speed-up-presto-with-alluxio-local-cache/).

Operations: the coordinator is a single point, so run several clusters behind a gateway split by workload (interactive, scheduled); limit by resource groups; drain workers before scaling in; log every query for cost attribution.

Federated joins into an OLTP database are convenient for exploration and risky as a scheduled job: the connector may read whole tables from production. Point it at a replica.

**[Lyft](https://eng.lyft.com/presto-infrastructure-at-lyft-b10adb9db01)** (2019): 60 PB in S3, about 10 PB scanned a day, 1,500 weekly users, several clusters of 100+ workers. Its guard rails are a sensible template:

| Control | Lyft's value |
|---|---|
| Concurrent / queued queries per cluster | 25 / 200 |
| Running / queued per user | 4 / 20 |
| Maximum run time (with queueing) / execution time | 30 min / 10 min |
| Maximum scan per query | 1 TB |

A gateway spreads queries, remembers which cluster owns each query ID so that follow-up requests reach it, and sends queries carrying a "higher limit" comment to a special cluster. Because no query may exceed 30 minutes, draining a cluster for 30 minutes makes any restart invisible. The same trick lets them switch off half the clusters outside business hours, which saved 30% overall. New versions first replay a day of old production queries. Recycling every cluster daily was a workaround for memory-collection pauses (up to about 400 s on Java 8, a few seconds on Java 11); check whether you need it.

**[Grab](https://engineering.grab.com/scaling-like-a-boss-with-presto)** (undated page): one Redshift cluster could not absorb Monday peaks, so data moved to S3 in hourly partitions, with several Presto clusters over one shared Hive metastore. Queries over a few days of data matched Redshift; full scans that could use Redshift's sort and distribution keys were slower. The gain was isolation: one cluster per kind of workload over the same data. Two missteps: they first stored Avro, which Presto could not read at the time, and first offered Spark, while most analysts wanted SQL.

**[Slack](https://slack.engineering/data-wrangling-at-slack-f2e0ff633b69)** (2016): Hive, Spark and Presto sharing one set of Parquet files did not agree on what the files meant. Hive matched columns by *name*, Presto by *position* by default, so a table declared in another order returned values in the wrong columns with no error. Null map keys and all-null blocks crashed some readers. Rules that follow: add columns only at the end, keep structures flat, write only features every reader supports, and test each engine upgrade by reading files written by all the others. Table formats such as Iceberg track columns by ID and remove the position problem.

Others, not opened: [Pinterest](https://medium.com/@Pinterest_Engineering/presto-at-pinterest-a8bda7515e52), [Uber with Parquet](https://eng.uber.com/presto/), [Netflix on AWS](https://medium.com/netflix-techblog/using-presto-in-our-big-data-platform-on-aws-938035909fd4), [auto scaling at Eventbrite](https://www.eventbrite.com/engineering/big-data-workloads-presto-auto-scaling/).

## Picking one

| Situation | Choose |
|---|---|
| Under ~100 GB, few analysts | Postgres replica or DuckDB |
| Data in object storage, occasional SQL | Trino / Athena |
| Company-wide BI, managed | BigQuery, Snowflake, Redshift |
| Sub-second, high concurrency, streaming | ClickHouse, Druid, Pinot |
| Fresh analytics inside the transactional app | HTAP, or CDC into ClickHouse |

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Totals too high | Join fan-out or mixed grain, replayed load | Check grain; idempotent loads by partition overwrite |
| One worker runs long after the rest | Skewed key (often NULL or "unknown") | Filter or salt the key |
| Filter does not reduce bytes scanned | Not sorted by that column, or a function on it | Re-sort; projection or second table |
| Insert errors, merge backlog | Tiny batches | Buffer and batch |
| Cost spike | Unpartitioned scan, dashboard auto-refresh | Required filters, quotas, result cache |
| Values appear in the wrong columns | Readers map Parquet by position, table order differs | Map by name or use a table format; append columns only |
| Numbers disagree with OLTP | CDC lag, missed deletes, time zone | Reconcile counts per day |

## Monitoring

Bytes scanned per query, queue time vs run time, spill, skew ratio, small-file or part count, ingestion lag, freshness per table, cache hit rate, cost per team.
