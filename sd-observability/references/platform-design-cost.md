# Designing a monitoring platform, and controlling its cost

## Requirements to pin down

Functional: collect metrics (and logs, traces?), query and graph, define alerts, notify. Ask about tenants, custom metrics, retention, and whether events must be exact (billing is not monitoring).

Non-functional, with sensible targets to propose:

| Property | Target |
|---|---|
| Ingest to queryable | 30 s or less for metrics |
| Condition to notification | About 1-2 min |
| Availability | Alerting path higher than any product it watches; under stress degrade dashboards first, then ingest of low-value data, alerting last |
| Durability | Losing a few seconds of samples is acceptable; losing the alert path is not |
| Isolation | One tenant cannot harm another |

## Capacity worked example

10M active series, 15 s interval, 1.5 bytes per sample, replication 3.

- Ingest: 10M / 15 = 666,667 samples/s.
- Raw: 666,667 x 1.5 B = 1.0 MB/s = 86.4 GB/day; x3 = 259 GB/day on ingesters. 15 days of single-copy raw in object storage: 1.3 TB.
- 5-minute rollup, 5 aggregates (min, max, sum, count, counter): 10M x 288 x 5 x 1.5 B = 21.6 GB/day. 90 days: 1.9 TB.
- 1-hour rollup: 10M x 24 x 5 x 1.5 B = 1.8 GB/day. 13 months (395 days): 711 GB.
- Memory at 8 KB per series x 3 replicas = 240 GB across ingesters, so for example 12 nodes with 20 GB of series each, plus headroom.
- Alert rules: 20,000 rules / 30 s = 667 evaluations/s, around the clock. This can exceed the dashboard load.

The lesson: metrics are small in bytes and heavy in memory and index. Logs and traces are the reverse. That is why they use different stores.

## Architecture

```
targets <- collectors (sharded by consistent hash, HA pairs) <- service discovery
                 | remote write / OTLP
             gateway: auth, tenant limits, validation
                 |
        [Kafka, optional] -> stream aggregation (drop labels, pre-sum)
                 |
        distributor -> ingesters (hash ring, RF 3, WAL) -> object storage blocks
                                    |                          | compactor: merge, dedupe, rollup
        query front end (split, cache) -> queriers ------------+
                 |                     \
        dashboards, API            rule evaluators (sharded) -> alert manager cluster
                                                             -> pager, chat, webhook
        outside heartbeat watcher <--------- always-firing alert
```

Decisions to defend:

1. **Pull or push**: agents pull locally and push centrally. See `metrics.md`.
2. **Kafka in the path?** It gives buffering, replay and several consumers; it adds delay, cost and one more dependency in the alert path. Prometheus-style agents already buffer in a WAL for about two hours. Add it when there are several consumers or a large central platform.
3. **Shard key**: a hash of tenant plus all labels spreads load evenly, but each query touches many ingesters. A hash of tenant plus metric name makes queries local and creates hot shards. Common choice: all labels, with a limited sub-ring of ingesters per tenant (shuffle sharding), which also limits blast radius.
4. **Replication**: write to 3, succeed on 2. Read from 2. Deduplicate HA collector pairs by electing one replica.
5. **Aggregation point**: at the client it is cheapest but loses detail; in the stream it reduces storage but must handle late data; at query time it is flexible and slow. Aggregate away `pod` in the stream for metrics nobody views per pod.
6. **Query protection**: split by day, cache finished ranges, limit series and samples per query, and run alert queries on separate queriers.
7. **Evaluate critical alerts close to the data**, in each region, so a wide-area partition cannot silence them.
8. **Alert state**: rule evaluators keep pending and firing state. Restore it on restart, or `for:` timers start again. Notifications are at-least-once with a deduplication key.
9. **Build or buy**: buy or use open source unless monitoring is your product or your scale breaks them.

Logs and traces share the collector and gateway tiers and then diverge: see `logging.md` and `tracing-opentelemetry.md`.

### Case: Dropbox rebuilds its metrics platform

[Vortex](https://dropbox.tech/infrastructure/monitoring-server-applications-with-vortex) (2019) runs on about 1,000 machines and evaluates 60,000 alerts continuously.

**What broke in the old one** (built in 2013, over 600 million metrics a minute by the end): Kafka carried raw and aggregated data to three stores, memory for alerts, RocksDB for the last day and HBase for the rest. Each store answered queries a little differently, Kafka and HBase needed manual repairs, any team could take ingestion down with a high-cardinality metric, alert shards were assigned by hand, and slow queries made users retry and add load.

**What they built**:

| Decision | Detail | Why |
|---|---|---|
| Pull in two tiers, no Kafka | A collector per node polls local processes only when it is polled itself, every 10 s | The node tier holds no state |
| Buffer 4 minutes, then write to Cassandra | Data arrives grouped by node and is written grouped by metric | Queries read one metric over all nodes in sequence, and there are fewer writes |
| Two independent collector groups | Each node reports to both; each writes only what is missing | A lost machine costs no data |
| Drop at the node when over the limit | High-cardinality names first; processes that report few metrics are protected | A noisy tenant harms itself |
| Live and range caches | New data streams into cached queries; dashboard queries are warmed in advance | Alerts and dashboards ask the same questions again and again. A new query must combine storage, the unflushed buffer and a live subscription |
| Fixed resolution steps | 10 s, 3 min, 30 min, 6 h (kept for ever), about 1,000 points per query | Query time stays level for any range |
| Node facts kept as one special series | Kernel, revision or shard is joined at query time, not added to every metric | See the cardinality section in `metrics.md` |

Reported result: over 99.999% of reported buckets ingested, and hundreds of failed hosts replaced with no manual work. The "up to 10,000x" query speed-up comes from cached results, so do not expect it for new questions.

When it does not transfer: this answers one company's scale and tooling in 2018. Today Mimir, Thanos or VictoriaMetrics cover most of the list. Keep the limits, the warmed queries and the join; skip the custom query language.

Not opened: [Observability at Twitter](https://blog.twitter.com/engineering/en_us/a/2016/observability-at-twitter-technical-overview-part-ii.html), [Google monitoring infrastructure talk](https://www.facebook.com/atscaleevents/videos/959344524420015/). Google's Monarch paper is a strong published design for a global, in-memory system with regional zones.

## Failure behaviour

| Failure | Expected behaviour |
|---|---|
| One ingester dies | Quorum still holds; WAL replay on return; the ring moves its share |
| A zone is lost | Replicas are placed across zones; capacity is planned for N-1 zones |
| Object storage down | Recent data still served from ingesters; they hold blocks longer, so size local disk for hours |
| Region cut off | Regional alerting continues; global views show partial data *and say so* |
| Tenant explosion | Its limit rejects new series with a clear error and it is told; others unaffected |
| Thundering herd after recovery | Agents replay backlogs: rate-limit, jitter, prefer fresh data |
| Notification provider down | Second provider and channel |
| The platform itself down | A small separate Prometheus watches it, and an outside heartbeat watches that |

Avoid circular dependencies: if the monitoring system needs the identity service that it monitors, an identity outage blinds you.

## Multi-tenancy and governance

- Limits per tenant: active series, samples/s, log bytes/s, label count and length, query cost. Alert the owner at 80%.
- Show each team its cost and its top ten metrics or log messages. Visibility often cuts more than policy.
- New signals pass through a schema: owner, purpose, retention class.
- Tenant ID comes from authentication, never from an unauthenticated header.

## Cloud and third-party tool map

| Function | AWS | Google Cloud | Azure | Open source / third party |
|---|---|---|---|---|
| Metrics | CloudWatch, Managed Prometheus | Cloud Monitoring, Managed Prometheus | Azure Monitor Metrics, managed Prometheus | Prometheus, Mimir, VictoriaMetrics, Datadog |
| Logs | CloudWatch Logs | Cloud Logging | Log Analytics | Elasticsearch, OpenSearch, Loki, Splunk |
| Traces | X-Ray | Cloud Trace | Application Insights | Jaeger, Tempo, Honeycomb |
| Analysis | Logs Insights, Athena | Log Analytics, BigQuery | KQL, Data Explorer | Grafana, Kibana, ClickHouse |
| Dashboards | CloudWatch, Managed Grafana | Cloud Monitoring | Workbooks, Managed Grafana | Grafana |
| Alerting | Alarms with SNS | Alerting policies | Azure Monitor alerts | Alertmanager, PagerDuty |
| Audit and compliance | CloudTrail, Config | Cloud Audit Logs | Activity Log, Policy | SIEM tools |
| Automation | EventBridge, Systems Manager | Eventarc, Workflows | Logic Apps, Automation | Rundeck, StackStorm |

Assess any suite across the same stages: collection, storage, analysis, alerting, visualisation, reporting and compliance, automation, integration, and a feedback loop from incidents back to rules. The last few are the easiest to forget.

Choose native tools for a single cloud and small team. Choose Prometheus- or OTel-compatible ones for several clouds or to keep an exit. Managed resources (databases, load balancers, queues) report mainly to the provider's own service, so you still need an exporter or metric stream from there. Provider metrics can lag by minutes; check the delay before using them for pages. Product names change; verify them.

## Cost control

First find the driver: usually a few metrics, log statements or services make up the majority.

| Signal | Priced or limited by | Levers, best first |
|---|---|---|
| Metrics | Active series, samples | Drop unused metrics; remove labels; aggregate `pod`; native histograms; longer interval |
| Logs | GB ingested, then stored | Delete useless lines; turn repeated logs into counters; sample successes; shorten fields; route bulk to object storage; retention tiers |
| Traces | Spans ingested or stored | Tail sampling; drop health checks and trivial internal spans; shorten retention |
| RUM, replay | Sessions | Sample by session, keep errors |
| Network | Cross-zone and internet egress | Zone-local collectors, compression, private endpoints |

Worked example, with an *assumed* price of $0.50 per GB ingested: 2.59 TB/day x 30 = 77.8 TB = $38,900 a month. If 60% are INFO success lines and you keep 5% of them, volume falls by 57% (0.60 x 0.95) to 33.4 TB, or about $16,700. Check the current price list for your vendor.

Custom metric trap: many vendors bill per unique label combination. One gauge with 200 pods x 30 endpoints is 6,000 billable metrics. At an assumed $0.10 each that is $600 a month for one line of code.

Do not cut: error events, audit logs, SLI metrics, deploy markers. Prefer sampling with a recorded weight over deleting a signal entirely. To find unused metrics, list the names used in dashboards and rules (for example with `mimirtool analyze`) and subtract them from what is ingested. Rules of thumb for observability as a share of infrastructure spend circulate widely; judge by incident value instead.

## Case: the Prime Video monitoring service

A frequently cited example in which a *monitoring workload* was itself redesigned for cost. As the source material describes it:

- The tool analyses thousands of live streams for picture and audio defects in real time and sends notifications.
- The first version chained serverless functions. Two items dominated cost: workflow orchestration billed per state transition, several of them every second, and passing intermediate media between steps through object storage.
- The new version runs the media converter and the detectors in one process, so data passes in memory. The reported saving was 90%.

How to read it properly:
- Source correction: this was one team's quality-analysis tool. "Prime Video moved to a monolith" overstates it.
- The transferable rule: do not put a network hop or a billed state change on a high-frequency, large-payload path. Keep chatty stages together and split where rates are low.
- Estimate it first (illustrative numbers): 1,000 streams x 5 transitions/s = 5,000/s, or 13 billion a month. At an assumed $25 per million that is $324,000 a month for orchestration alone.

General serverless and monolith trade-offs: `sd-architecture-microservices`.

## Interview outline

1. Scope: metrics platform, scale, retention, alerting.
2. Estimate samples/s, storage and memory.
3. Draw collect, transport, store, query, alert.
4. Go deep on two: cardinality and sharding, and the alert path. Then rollups, push against pull.
5. Close with failure of the monitoring system itself, isolation and cost.
