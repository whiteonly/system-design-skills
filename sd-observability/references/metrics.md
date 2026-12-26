# Metrics

## Metric types

| Type | Behaviour | Query with | Typical mistake |
|---|---|---|---|
| Counter | Only rises; resets to 0 on restart | `rate`, `increase` | Graphing the raw value; using it for something that falls |
| Gauge | Goes up and down | `avg/max/min_over_time`, `deriv`, `predict_linear` | `rate()` on a gauge |
| Histogram | Counts per value bucket, plus sum and count | `histogram_quantile(rate(...))` | Buckets that miss the SLO threshold |
| Summary | Quantiles computed in the client | Read directly | Averaging quantiles across instances |

A gauge sampled every 15 s misses spikes between samples. For bursty values, export a counter (total wait seconds) or a maximum since last collection.

Naming: base units and suffixes, such as `http_request_duration_seconds`, `queue_bytes`, `jobs_failed_total`. Expose raw counts and compute ratios in queries, because ratios cannot be aggregated. Initialise expected label values to 0, otherwise the first error creates the series at 1 and `rate()` sees no increase.

OpenTelemetry maps to these: Counter, UpDownCounter (additive gauge), Histogram, Gauge and their asynchronous forms. **Temporality** matters: cumulative (Prometheus) reports the total since start and survives lost points; delta (StatsD, Datadog) reports each interval, needs no client memory of old series, but a lost point is lost for good.

## Cardinality

One time series is one unique combination of metric name and label values. Memory, index size and query cost follow the number of **active series**, not the request rate.

Worked example: a latency histogram with 11 finite buckets plus `+Inf`, `_sum` and `_count` is 14 series per label set. With 50 pods x 20 routes x 4 methods x 5 status classes = 20,000 label sets, the ceiling is 280,000 series for one metric. In practice not all combinations occur, but a `user_id` label with 100,000 values would multiply it beyond use.

**Churn** is the second axis. New pods mean new series even if the active count is flat. 200 pods x 2,000 series x 10 deploys a day creates 4 million series a day, and the index of a long range query must cover them all.

Safe labels are bounded, and you would group or filter by them: route template, method, status class, region, version. Unsafe: user, session, order, raw path, email, IP address, error message, timestamp.

Where to put a needed high-cardinality dimension:
1. A log field, span attribute or wide event.
2. An exemplar on the histogram.
3. A bounded projection: customer *tier*, or the top 100 tenants by name and the rest as `other`.
4. A real-time analytics store, if a product feature depends on it.
5. A separate info series joined at query time, for facts that are constant per instance: version, kernel, machine type, database shard. Put them on one series per instance and join by instance ID, instead of repeating them on every metric. Dropbox calls this a topology metric and names it as what lets its platform scale ([2019](https://dropbox.tech/infrastructure/monitoring-server-applications-with-vortex)). In Prometheus it is `build_info` or `target_info` with `group_left` (query in `prometheus.md`).

Controls: scrape-time `sample_limit`, dropping labels with relabelling, per-tenant active-series limits, CI checks on new metrics and a weekly report of unused metrics.

Finding the culprit in Prometheus:

```promql
topk(10, count by (__name__) ({__name__=~".+"}))          # heavy query: run it rarely
topk(10, scrape_samples_post_metric_relabeling)           # by target
topk(10, sum by (job) (scrape_series_added))              # churn, roughly
count(count by (path) (http_requests_total))              # distinct values of one label
```

Also open the TSDB status page in the Prometheus UI or call `/api/v1/status/tsdb`.

## Push versus pull

| Aspect | Pull (Prometheus) | Push (StatsD, OTLP, CloudWatch agent) |
|---|---|---|
| Is the target alive? | A failed scrape shows directly (`up == 0`) | Silence is ambiguous; needs a heartbeat |
| Who controls load | Collector sets the rate | Clients can overload the receiver |
| Finding targets | Needs service discovery | Clients need the receiver's address |
| Short-lived jobs | Can be missed between scrapes | Natural fit |
| NAT, firewalls, edge | Needs inbound reachability | Outbound only |
| Debugging | Open `/metrics` in a browser | Need to inspect the receiver |
| Unknown clients | Only discovered targets are read | Needs authentication and quotas |

Recommendation: pull inside a cluster with service discovery; push through a local agent for serverless, batch, mobile and edge. Many mature systems are hybrids: agents scrape locally, then push upstream with remote write or OTLP. "Which scales better" is not the deciding factor, since both run at very large scale.

**How pull works at scale**: discovery (Kubernetes API, Consul, DNS, EC2) supplies targets and metadata, by watch or by polling. Relabel rules choose and rename them. Each collector keeps the targets whose hashed address falls in its shard; consistent hashing limits movement when collectors are added. Scrapes are spread over the interval so that not all fire at once.

**Pushgateway** is only for service-level batch jobs. It remembers the last push for ever, so a job that died a week ago still looks healthy. Always push a `last_success_timestamp_seconds` and alert on its age. It is also a single point of failure and gives no `up` signal per job.

**StatsD** ([Etsy](https://codeascraft.com/2011/02/15/measure-anything-measure-everything/)): clients send `api.hits:1|c|@0.1` over UDP; a daemon aggregates per flush interval. It is fire-and-forget, so telemetry cannot block the app, but packets drop silently when the socket buffer is full. Watch the kernel's UDP receive errors. With client sampling, the daemon scales the count by 1/rate.

## Percentiles and histograms

Percentiles do not average. Instance A serves 9,900 requests at 10 ms and B serves 100 at 1,000 ms. The mean of the two p99s is 505 ms, but overall 99% of requests took 10 ms or less, so the true p99 is 10 ms and p99.5 is 1,000 ms. You need merged distributions.

**How `histogram_quantile` works on classic buckets.** Cumulative counts: `le=0.1`: 900, `le=0.25`: 980, `le=0.5`: 995, `+Inf`: 1000.
- p99 rank = 990, which falls in (0.25, 0.5].
- Linear interpolation: 0.25 + 0.25 x (990 - 980)/(995 - 980) = 0.417 s.
- If those requests all took 0.26 s, the answer is still 0.417 s. The error is bounded only by the bucket width.
- If the rank falls in `+Inf`, the result is the highest finite bound. A flat line at exactly 10 s means "over 10 s".

Bucket choice: put a boundary exactly at each SLO threshold, so the good ratio is exact. Then space the rest exponentially through the expected range.

**Native (exponential) histograms** use boundaries that grow by a constant factor of 2^(2^-schema), and store only the populated buckets in one series. Schema 3 has a factor of 2^(1/8), about 1.09, so the relative error is around 4-5%. Any two with standard schemas can be merged, by reducing to the lower resolution. In Prometheus they are stable since v3.8 and must be enabled with `scrape_native_histograms: true` (off by default in v3); remote write needs `send_native_histograms: true`. `convert_classic_histograms_to_nhcb` stores classic histograms as one series each while keeping their custom boundaries, but those with different boundaries generally cannot be merged.

Trade-off: a good/total ratio at an exact SLO threshold is approximate with exponential buckets. Keep a custom boundary, or count good events directly, if the SLO needs exactness.

Other mergeable sketches: DDSketch (relative error bound, same idea), t-digest (very good at the tails, but merge order affects results), HDR histogram (fixed significant digits).

**Coordinated omission**: a load generator or probe that waits for each reply sends fewer requests exactly when the system stalls, so the percentiles look too good. Measure from the *intended* send time.

**Tail at fan-out**: if one backend has a 1% chance of being slow and a page calls 100 in parallel, the page is slow with probability 1 - 0.99^100 = 63%. This is why p99 and beyond matters on internal services.

## Choosing metrics storage

The workload: constant heavy appends, almost no updates, bursty reads from dashboards and rule evaluation, and most reads on recent data.

| Option | Verdict |
|---|---|
| General relational | Fine for small volumes. At scale, per-row overhead and label indexes dominate. TimescaleDB changes this with time partitioning and columnar compression |
| Wide-column (Cassandra, Bigtable) | Works, with careful row keys (series + time bucket). You build the index, rollups and query language yourself |
| Purpose-built TSDB (Prometheus, VictoriaMetrics, InfluxDB, Mimir) | Default choice |
| Columnar OLAP (ClickHouse, Druid) | Good for high-cardinality analytics and wide events; weaker native support for alert rules |

Why a TSDB is compact: timestamps at a fixed interval have a delta-of-delta of zero (1 bit in the Gorilla scheme), and neighbouring values XOR to mostly zero bits. Prometheus averages 1-2 bytes per sample against 16 raw. An inverted index maps label pairs to series, which is why cardinality is the main limit. Engine internals: `sd-databases`.

Source correction: the claim that SQL cannot express a rolling average readably is dated. `AVG(v) OVER (PARTITION BY series ORDER BY t RANGE INTERVAL '5 minutes' PRECEDING)` works in PostgreSQL 11 and later. The strong arguments against a plain relational store are write amplification, index size and storage per sample.

**Rollups**: keep raw for days, 5-minute for months, 1-hour for years. Store min, max, sum and count (and mergeable histograms), never only the average, or spikes vanish.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Metrics store out of memory after a deploy | New unbounded label | `sample_limit`, drop label by relabelling, roll back |
| p99 is a flat line at a round number | Highest finite bucket reached | Add buckets or go native |
| Counts differ between tools | Delta against cumulative, sampling, extrapolation | Compare over long windows; document the source of truth |
| First error never shows in the rate | Series born at 1 | Initialise to 0 at start |
| Average latency fine, users unhappy | Mean hides the tail or a bad tenant | Percentiles, heatmap, slice |
| Gaps in graphs | Scrape timeout or overloaded target | `scrape_duration_seconds`; reduce exposition size |

## What to monitor

Active series and churn per tenant, samples/s, rejected samples by reason, exposition size and scrape duration per target, query latency.
