# Big data platforms: architecture, pipelines and governance

File formats, table formats, Spark and Trino are in [lakehouse and engines](lakehouse-and-query-engines.md). Sub-second dashboards are in [real-time analytics](real-time-analytics.md).

## Contents
- Key data terms
- Choosing a platform shape
- Running an existing Hadoop estate
- Pipelines
- Cloud service mapping
- Data modelling
- Merging data with pandas
- Orchestration
- Data quality and contracts
- Metrics as governed code
- Metadata, discovery and lineage
- Access and privacy
- Data mesh
- Cost
- Company cases

## Key data terms

| Term | What it is | Common confusion |
|---|---|---|
| OLTP / OLAP | Many small transactions by row / few large scans by column | Running reports on the OLTP primary |
| Data warehouse | Curated, modelled, SQL-first store of integrated data | Not just "a big database" |
| Data mart | Subset for one department or subject | Should derive from the warehouse, not from sources, or numbers diverge |
| Data lake | Files of any format in object storage, schema applied on read | Without a catalogue it becomes a swamp |
| Lakehouse | Lake files plus a table format giving ACID, schema and time travel | Not a product; an architecture |
| Delta Lake | One open table format; Iceberg and Hudi are the others | Not a kind of lake |
| Data pipeline | Automated movement and transformation, batch or streaming | ETL is one pattern of it |
| ETL / ELT | Transform before load / load raw, then transform in the warehouse | ELT won because storage is cheap and raw data allows replay |
| Data mesh | Organisational model of domain-owned data products | Not a technology |
| Medallion | Bronze (raw), silver (cleaned), gold (business) layers | Names vary |
| Metrics layer | One governed definition of each metric | Fixes "why do two dashboards disagree?" |

## Choosing a platform shape

| Situation | Recommendation | Flips when |
|---|---|---|
| Under ~100 GB, small team | Postgres replica, or DuckDB over Parquet | Many concurrent analysts |
| 100 GB to tens of TB, SQL users | Managed cloud warehouse with dbt | Heavy ML on files, or cost control needs open storage |
| Hundreds of TB+, several engines, ML and SQL | Lakehouse on Iceberg or Delta | Team cannot run compaction and catalogues: buy managed |
| Dashboards in the product, sub-second | Add Pinot, Druid or ClickHouse | Low concurrency: the warehouse may do |
| Many domains, central team is the bottleneck | Mesh practices on a shared platform | Fewer than ~5 data-producing teams |

Do not start with Hadoop today. HDFS and YARN matter for existing estates; see the next section.

The SEI's post on [reference architectures for big data](https://insights.sei.cmu.edu/sei_blog/2017/05/reference-architectures-for-big-data-systems.html) is the list's vendor-neutral overview.

## Running an existing Hadoop estate

In both layers a **single master** is the limit, not the thousands of workers. LinkedIn's largest cluster in 2021 had about 10,000 nodes and 500 PB.

**HDFS** ([LinkedIn, 2021](https://engineering.linkedin.com/blog/2021/the-exabyte-club--linkedin-s-journey-of-scaling-the-hadoop-distr)). The NameNode keeps every file, directory and block in RAM. LinkedIn gave it a 380 GB heap for 1.1 billion objects, about 345 bytes each with working room. The often quoted 150 bytes per object is a floor, not a sizing figure.

- **Small files**: compare blocks with files. LinkedIn's ratio was 1.1, so about 90% of files were smaller than one 512 MB block. One directory of service logs held half of all files but 0.07% of the bytes. It moved to a satellite cluster with an equally large NameNode and 100 times fewer data nodes.
- **How to move 100 M small files**: do not copy them. The copy job hung and made the NameNode unresponsive. A file system driver wrote new logs to the new cluster and read from both, until one-week retention emptied the old one. This works for any data with short retention.
- **Lock mode**: 95% of metadata operations are reads. Letting readers pass a waiting writer (non-fair lock) cut NameNode latency about tenfold.
- **Scale reads with observers**: standby NameNodes that also serve reads tripled metadata throughput, to 150,000 operations/s on average. Clients never see the past: each carries the ID of the last state it saw, and an observer waits until it has caught up. A new client first fetches the current state from the active node. The same token idea gives read-your-writes on any replicated store.

> **Source correction.** The post calls fair locking the Java default. Java's read-write lock is non-fair by default; the fair setting was the HDFS default (recalled).

**YARN** ([LinkedIn, 2021](https://engineering.linkedin.com/blog/2021/scaling-linkedin-s-hadoop-yarn-cluster-beyond-10-000-nodes)). One scheduler thread serves the whole cluster. After merging clusters of 4,000 and 2,000 nodes as two partitions, jobs waited for hours beside idle machines. Container allocation fell from 750/s in total to 600/s at best and 50/s at worst.

- *Starvation*: serving the least-used queue first fails when that queue runs very short jobs, since it always looks least used. Choosing queues at random relieved it.
- *Root cause*: on each node heartbeat the scheduler also tried jobs of the other partition, which could never match. Filtering them first gave up to 9 times more throughput.
- *Forecast by replay*: they replayed production logs on a simulated cluster (DynoYARN, open source), at about 150 simulated nodes per real host.

| Nodes | Apps per day | p95 start delay |
|---|---|---|
| 7,152 | 237,472 | 4.6 min |
| 11,443 | 377,962 | 10.3 min |
| 12,158 | 401,440 | 19.7 min |
| 13,588 | 441,090 | 43.0 min |

Past the knee, 6% more nodes doubled the delay. So alert on pending apps, allocation rate and heartbeat rate long before the limit. The way out was several clusters of about 5,000 nodes with a stateless router (Robin) that sends each whole job to the one with most free resources. This avoids the complexity of letting one job span clusters.

**Replacing a cluster** ([LINE, 2017](https://www.slideshare.net/wyukawa/strata2017-sg)): 40 servers and 150+ scheduled flows moved blue-green to new machines. The first copy of 500 TB took about 3 days; HDFS snapshots then allowed copying only the differences while jobs kept writing. Batches ran on one side only. Expect many job failures the day after, so switch early in the week with several people on call. LINE switched on a Tuesday.

## Data pipelines

Five phases, each with its own failure question:

| Phase | Does | Ask |
|---|---|---|
| Collect | Events, database changes, SaaS APIs, files, devices | Can the source replay? Who owns the schema? |
| Ingest | Buffer into a log or landing zone | What happens on duplicates and bursts? |
| Store | Raw immutable copy, then tables | Can I rebuild everything from raw? |
| Compute | Clean, join, aggregate, partition, compress | Is a re-run safe? |
| Consume | BI, product features, ML, reverse ETL | Who notices if it is late or wrong? |

### Batch, streaming, or both

- **Batch** by default: cheaper, simpler, easy to correct. Every 15 minutes covers most "real-time" requests.
- **Streaming** when someone or something acts within seconds to a minute.
- **Lambda** (batch and stream paths) duplicates logic. **Kappa** (stream only, replay for backfill) needs long log retention. A practical middle: one lakehouse table written by the stream and corrected by batch.
- Engines, windows, watermarks and exactly-once belong to sd-messaging-events.

### Rules for pipelines that can be trusted

1. **Idempotent by partition**: a run for `2026-12-25` replaces exactly that partition. Never blind `INSERT` on retry.
2. **Parameterise by data interval, not `now()`**, so backfills equal normal runs.
3. **Separate event time from processing time.** Reprocess the last N days for late data, or merge by key.
4. **Keep raw data immutable** for a defined time. It is your undo.
5. **Write, audit, publish**: write to a staging branch or snapshot, test, then expose atomically.
6. **Incremental with a periodic full refresh** to remove drift.
7. **Load raw, then transform.** Uber's main lesson by 2016 was to copy from each online source once into the lake and derive everything there, not to query the sources again for each new need ([slides](https://cdn.oreillystatic.com/en/assets/1/event/160/Big%20data%20processing%20with%20Hadoop%20and%20Spark%2C%20the%20Uber%20way%20Presentation.pdf)).
8. **Port a pipeline by diffing outputs.** Run old and new side by side, join records by key, and compare each field: missing on one side, equal, or different by how much. Spotify built such a tool (BigDiffy) for its move to Scio, where one batch job read 325 billion rows, 240 TB, on 800 workers ([2017](https://labs.spotify.com/2017/10/23/big-data-processing-at-spotify-the-road-to-scio-part-2/)).

```sql
-- incremental upsert tolerant of duplicates and late rows
MERGE INTO silver.orders t
USING (SELECT * FROM (
         SELECT *, row_number() OVER (PARTITION BY order_id
                    ORDER BY source_lsn DESC) rn
         FROM bronze.orders_cdc WHERE ingest_date >= :d - INTERVAL 3 DAY) x
       WHERE rn = 1) s
ON t.order_id = s.order_id
WHEN MATCHED AND s.source_lsn > t.source_lsn AND s.op = 'd' THEN DELETE
WHEN MATCHED AND s.source_lsn > t.source_lsn THEN UPDATE SET *
WHEN NOT MATCHED AND s.op <> 'd' THEN INSERT *
```

(`UPDATE SET *` is Spark, Delta and Iceberg syntax. Hard deletes drop the version, so replaying old events can resurrect rows; keep an `is_deleted` flag if replays exceed the window.)

**Backfill maths**: 2 years of daily partitions at 20 minutes each is 730 × 20 / 60 = 243 hours serial. With 20 in parallel, about 12 hours. Check source, quota and downstream load first.

## Cloud service mapping

| Stage | AWS | Azure | Google Cloud |
|---|---|---|---|
| Stream ingest | Kinesis, MSK | Event Hubs | Pub/Sub |
| Batch and CDC ingest | Glue, DMS, AppFlow | Data Factory | Datastream, Data Fusion |
| Lake storage | S3 | ADLS Gen2, OneLake | Cloud Storage |
| Processing | EMR, Glue, Managed Flink | Databricks, Fabric, HDInsight | Dataproc, Dataflow |
| Warehouse | Redshift | Fabric Warehouse, Synapse | BigQuery |
| Query on files | Athena | Fabric or Synapse serverless SQL | BigQuery external and BigLake |
| Catalogue | Glue Data Catalog, Lake Formation | Purview, Unity Catalog | Dataplex |
| BI | QuickSight | Power BI | Looker family |

Cross-cloud options: Snowflake, Databricks, Confluent. Product names change often, so check current docs.

> **Source correction.** One cheatsheet puts Cosmos DB in the Azure warehouse slot. Cosmos DB is an operational NoSQL store. The warehouse role is Synapse or Fabric. It also names Data Lake Store; Gen1 is retired and ADLS Gen2 is the current storage.

## Data modelling

- **Star schema**: narrow, tall facts (one row per event at a declared **grain**) and wide dimensions. State the grain in one sentence before listing columns; mixed grain is the top cause of double counting.
- **Fan-out bug**: joining orders to order lines, then summing `order.shipping_fee`, multiplies it. Aggregate before joining.
- **Slowly changing dimensions**: type 1 overwrites; type 2 keeps versions with `valid_from`/`valid_to`, for "what was the customer's region at the time?".
- **One big table** (denormalised) suits columnar engines and simple BI, and is costlier to correct.
- **Additivity**: revenue sums; distinct users do not sum over days. Store sketches (HyperLogLog) to roll them up.
- **Data Vault** for many changing sources and audit needs; heavy for small teams.

## Merging data with pandas

For data that fits in memory, up to a few GB. Beyond that use Polars, DuckDB or Spark.

| Function | Does | Pitfall |
|---|---|---|
| `pd.concat([a, b])` | Stack rows, or columns with `axis=1` | Missing columns become NaN and turn ints into floats; use `ignore_index=True` |
| `a.merge(b, on=..., how=...)` | SQL-like key join, `inner` by default | Duplicate keys multiply rows; NaN keys match each other |
| `a.join(b)` | Join on index, `left` by default | Overlapping columns need suffixes |
| `a.combine(b, func)` | Column-wise function on two frames | `combine_first` fills gaps from the second |
| `pd.merge_asof` | Nearest earlier key, for time series | Both sides must be sorted |

```python
df = orders.merge(users, on="user_id", how="left",
                  validate="many_to_one", indicator=True)
assert (df["_merge"] == "both").mean() > 0.99     # catch lost keys
```

Collect chunks in a list and `concat` once. Adding in a loop copies everything each time and is quadratic.

> **Source corrections.** `DataFrame.append` was removed in pandas 2.0 (2023); use `concat`. `DataFrame.join` is a left join by default, not an outer join.

## Orchestration

| Tool | Style |
|---|---|
| Airflow | Tasks in Python DAGs; largest ecosystem |
| Dagster | Data assets first, typed, testable |
| Prefect, Flyte, Argo | Dynamic Python; ML on Kubernetes; containers |
| dbt | SQL transformation graph; not a general scheduler |

- The orchestrator starts work elsewhere; do not process data in its workers.
- Trigger on data availability (sensors, asset events), not on hoped-for clock times.
- Retries need idempotence; set timeouts and pools, or one backfill starves daily jobs.
- Set SLAs on *the table being ready*, not on the task finishing.

**Orchestrator as a library or as a service?** Spotify (2022) ran 20,000 daily batch pipelines from 1,000+ repositories owned by 300+ teams, mostly on two libraries packed into each team's Docker image ([post](https://engineering.atspotify.com/2022/03/why-we-switched-our-data-orchestration-service/)). Three problems followed: every fix waited for each team to upgrade, all features had to be built twice, and the platform could not see the tasks inside a container. Without that view it could not offer downstream backfills or failure notices, and containers used cluster time polling for missing inputs. They chose Flyte: workflows declared through a thin SDK, logic in a managed backend. Critical pipelines were running on it, but the migration was not finished when they wrote. With a few repositories and one team, a library is fine.

Not opened: Airbnb wrote about [overhead in a mature pipeline](https://medium.com/airbnb-engineering/scaling-a-mature-data-pipeline-managing-overhead-f34835cbc866): with many short tasks, scheduling and start-up can exceed the work.

## Data quality and contracts

Six checks cover most incidents: **freshness, volume, schema, nulls, uniqueness, referential integrity**. Then distribution drift on key metrics.

- Block (stop publishing) on key uniqueness and schema. Warn on drift. If everything blocks, people disable checks; if everything warns, no one reads them.
- Thresholds should follow seasonality: compare with the same weekday.
- Reconcile totals with the source system each day for money.
- **Data contract**: schema, meaning, owner, freshness and change policy, enforced in the *producer's* CI with a schema registry. Checks downstream only find damage after it lands. Uber's example (2016): producers sent `created_at` first as text like "Dec 1,2015" and later as a Unix timestamp. The column was a string, so loading worked and every consumer's date parsing broke. Their fix was a central, versioned schema per dataset with compatibility checks, mandatory once data has more than one consumer ([slides](https://cdn.oreillystatic.com/en/assets/1/event/160/Big%20data%20processing%20with%20Hadoop%20and%20Spark%2C%20the%20Uber%20way%20Presentation.pdf)).
- Treat bad data as an incident: severity, notice on affected tables, postmortem.

```yaml
table: gold.daily_revenue
owner: payments-data
freshness: { max_delay: 6h, severity: page }
checks:
  - unique: [day, currency]          # block
  - not_null: [amount]               # block
  - row_count: { vs: same_weekday_avg_4w, tolerance: 0.3 }   # warn
  - reconcile: { source: ledger.daily_totals, tolerance: 0.0001 }  # block
```

## Metrics as governed code

**Choosing a metric.** LinkedIn's analytics team (2018) asks four things of a product's one main metric: tied to the goal, comparable over time, an accurate sign of real success, and movable by the team ([slides](https://cdn.oreillystatic.com/en/assets/1/event/269/Big%20data%20analytics%20and%20machine%20learning%20techniques%20to%20drive%20and%20grow%20business%20Presentation%201.pdf)). Prefer purchases to page views, cohorts to raw daily users, and year-on-year change where seasons matter. To find an early signal, label users who stayed for a year, fit a simple model on early behaviour, then reduce it to a rule people remember. LinkedIn's version: a filled profile, 30+ connections, and reachable. Such a rule is a correlation, so test that pushing it really improves retention.

**Computing it once.** LinkedIn's Unified Metrics Platform (2015) keeps each metric as a reviewed file in a repository: inputs, script, dimensions, entity keys, formula, tier, owner, and which direction is good ([slides](https://cdn.oreillystatic.com/en/assets/1/event/137/Building%20a%20self-serve%20real-time%20reporting%20platform%20at%20LinkedIn%20Presentation%201.pdf)). The platform aggregates, verifies and feeds the same numbers to dashboards, ad hoc queries and experiments. It held 2,000+ metrics by about 200 authors, with two people on pipeline upkeep. They found that a single source of truth needs organisational backing as much as technology, and that unused metrics must be retired because each costs compute.

## Metadata, discovery and lineage

- **Technical metadata** (schema, partitions, statistics), **operational** (runs, freshness, cost), **business** (owner, description, tier), **usage** (who queries what).
- Search ranking by usage is the feature people value: the most queried `orders` table is probably the right one.
- **Lineage** sources: query logs parsed to column level, orchestration, OpenLineage events. Uses: impact analysis before a change, root cause after an incident, tracing personal data, finding unused tables to delete.
- Coverage fails where code is opaque (Python UDFs, spreadsheets, exports). Show unknowns as unknown.
- Architecture: push or pull collectors → a graph store plus a search index → UI and API.

Study: Lyft's [Amundsen](https://eng.lyft.com/amundsen-lyfts-data-discovery-metadata-engine-62d27254fbb9), Uber's [Databook](https://eng.uber.com/databook/), Netflix's [Metacat](https://medium.com/netflix-techblog/metacat-making-big-data-discoverable-and-meaningful-at-netflix-56fb36a53520) and [lineage](https://medium.com/netflix-techblog/building-and-scaling-data-lineage-at-netflix-to-improve-data-infrastructure-reliability-and-1a52526a7977). Open source also includes DataHub and OpenMetadata.

## Access and privacy

- Grant by role and *tag* (`pii`, `finance`), not table by table. Enforce in one place (catalogue or engine); direct bucket access bypasses row and column rules.
- Column masking, row filters, short-lived scoped credentials, audit logs. Pinterest covers [access controls at scale](https://medium.com/pinterest-engineering/securely-scaling-big-data-access-controls-at-pinterest-bbc3406a1695).
- **Erasure requests on immutable files**: key data by a pseudonymous ID with the mapping in one table, delete there; or encrypt per user and destroy the key; or run batched row deletes. Then expire old snapshots, or time travel still returns the row.
- Aggregates can identify people. Use minimum group sizes, or differential privacy with a tracked budget.

**Case: noisy counts in LinkedIn's ad reports, 2019** ([post](https://engineering.linkedin.com/blog/2019/04/privacy-preserving-analytics-and-reporting-at-linkedin)). Counts of clicks by job title or company could reveal what one member did. The service reads the true count from Pinot and adds Laplace noise. The practical details matter most:

- **Same query, same noise.** Fresh noise can be averaged away by asking again. Derive it from a hash of a secret and the query parameters. Dashboards also stay stable on reload.
- **Split time into fixed blocks** (day, month, quarter), add noise per block, then sum. Free choice of ranges would let someone average many splits. Few large blocks also mean less total noise than summing daily noisy counts, their first version, which became unreliable for a quarter.
- **Parent and child totals**: with only a few children, sum their noisy counts, or a campaign with one ad shows two different numbers.
- **Round, and never show a negative.** This adds a small bias but avoids confusion. Hide small counts, where noise is larger than the signal.
- **Limits**: it protects single events, not a person's whole history. It also relies on a small set of allowed query shapes, so it does not fit free SQL.

## Data mesh

Four principles: domain ownership, data as a product, a self-serve platform, federated governance by code.

- **Works** when central engineers do not know the domains and are the bottleneck, and domains have engineers.
- **Fails** when it means "each team does what it likes": incompatible keys, duplicated metrics, no staffing. Shared customer and product IDs must be set globally.
- Start with one or two domains, a template (repository, checks, catalogue entry, SLA) and a definition of done for a data product.

## Cost

- Biggest levers: partition pruning, avoiding `SELECT *`, killing unused tables and dashboards (lineage plus usage), auto-suspend, right-size refresh ("hourly" that is read weekly).
- Scan pricing example: at $6.25 per TB (check current prices), a 2 TB scan refreshed every 10 minutes is 144 × 2 × 6.25 = $1,800 a day. A 5 GB rollup makes that about $4.50.
- Attribute cost by team through tags and query labels. Set per-query byte limits.

## Company cases by theme

- **Fleet health as an analytics problem**: Facebook's [HALO](https://code.fb.com/data-center-engineering/hardware-analytics-and-lifecycle-optimization-halo-at-facebook/) (2017) joins daily logs from every server with sensor, asset and repair data. Dashboards could not be watched at that scale, so anomaly detection compares failure rates across sites, hardware models and services to separate normal wear from a systemic fault. Findings changed designs: disks at the rear of the chassis failed more, so airflow was changed.
- Only the summary pages of these talks were readable: [LinkedIn's data infrastructure](https://www.infoq.com/presentations/big-data-infrastructure-linkedin) (Gobblin, Pinot, WhereHows) and [PayPal's fraud pipelines](https://www.infoq.com/presentations/paypal-ml-fraud-prevention-2018).

The posts below were not opened.

- Platform evolution: [Uber](https://eng.uber.com/uber-big-data-platform/), [Airbnb](https://medium.com/airbnb-engineering/data-infrastructure-at-airbnb-8adfb34f169c), [DoorDash](https://doordash.engineering/2020/09/25/how-doordash-is-scaling-its-data-platform/), [Coupang](https://medium.com/coupang-tech/evolving-the-coupang-data-platform-308e305a9c45), [Flipkart](https://blog.flipkart.tech/overview-of-flipkart-data-platform-20c6d3e9a196), [GO-JEK](https://blog.gojekengineering.com/data-infrastructure-at-go-jek-cd4dc8cbd929).
- Ingestion and CDC: [Pinterest](https://medium.com/@Pinterest_Engineering/scalable-and-reliable-data-ingestion-at-pinterest-b921c2ee8754), Airbnb's [SpinalTap](https://medium.com/airbnb-engineering/capturing-data-evolution-in-a-service-oriented-architecture-72f7c643ee6f), Netflix's [Delta](https://medium.com/netflix-techblog/delta-a-data-synchronization-and-enrichment-platform-e82c36a79aee) (a sync platform, unrelated to Delta Lake), Uber's [Jupiter](https://www.uber.com/en-SG/blog/jupiter-batch-ingestion-platform/).
- Pipelines on Spark: [Grammarly](https://tech.grammarly.com/blog/building-a-versatile-analytics-pipeline-on-top-of-apache-spark), [Teads](https://medium.com/teads-engineering/give-meaning-to-100-billion-analytics-events-a-day-d6ba09aa8f44), [Walmart's Lambda design](https://medium.com/walmartlabs/how-we-build-a-robust-analytics-platform-using-spark-kafka-and-cassandra-lambda-architecture-70c2d1bc8981).

`sources.md` lists the rest.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Dashboard doubled | Retry appended, or join fan-out | Partition overwrite; uniqueness check |
| Yesterday's number keeps changing | Late events | Publish a "final after N days" flag |
| Two reports disagree | Two definitions | Metrics layer; deprecate one |
| Silent nulls after a release | Producer renamed a field | Contract in producer CI |
| Morning pile-up | All jobs at 00:00 | Data-driven triggers, priorities |
| Backfill broke today's data | Shared table, non-idempotent job | Branch, then publish |

**Monitor**: table freshness against SLA, failed and late runs, cost per table and team, unused tables, time to detect and to repair data incidents.
