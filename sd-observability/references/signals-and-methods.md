# Signals and methods

## Logs, metrics, traces and profiles compared

| | Metric | Log | Trace | Profile |
|---|---|---|---|---|
| Unit | Number over time with labels | Discrete event | Tree or graph of timed spans for one request | Aggregated stack samples |
| Volume grows with | Label combinations, not traffic | Traffic x verbosity | Traffic x fan-out x sample rate | Hosts x sample frequency |
| Best at | Detection, trends, alerting | Exact detail, audit | Locating latency and errors between services | Locating cost inside a process |
| Weak at | Unbounded dimensions | Aggregation at scale | Rare events under sampling | Single requests |
| Typical retention | Months, downsampled | Days to weeks hot | Days | Days to weeks |

"Three pillars" describes storage formats, not a goal. What matters is moving between them: a burn-rate alert (metric) leads to an exemplar (trace), then to the failing span's logs, then to a profile of that service version.

Source correction: introductory material often shows Prometheus reading from InfluxDB and sending data on to Grafana. Prometheus scrapes targets into its own database, evaluates rules there and sends firing alerts to Alertmanager. Grafana *queries* it; nothing is pushed to Grafana.

## Wide events

A wide event is one structured record per unit of work per service, with every useful field on it: route, status, duration, tenant, build, feature flags, cache hit, database time, retry count, trace ID. It is close to a span with many attributes.

- **Why**: metrics fix the dimensions at write time. Wide events in a columnar store let you group by any field at read time, including high-cardinality ones.
- **Cost**: 5,000 requests/s x 1.5 KB = 7.5 MB/s = 648 GB/day before compression. Columnar compression often gives roughly 10x on such data; measure yours.
- **Pattern**: build the record in request context, add fields as code runs, emit once in a `finally` block or middleware. It must also be emitted on panic and timeout.
- **Sampling**: keep all errors and slow requests, sample the rest, store the sample rate on the event, and multiply by it when counting.
- **Choose it over metrics plus logs** when the questions are exploratory and the traffic is moderate. Keep a few real metrics anyway: alerting should not depend on a heavy query engine or on sampled data.

## Golden signals, RED and USE

| Method | Measures | Apply to |
|---|---|---|
| Golden signals | Latency, traffic, errors, saturation | Any user-facing system |
| RED | Rate, errors, duration | Request-driven services |
| USE | Utilisation, saturation, errors | Every resource: CPU, memory, disk, network, pools, locks |

How they fit: RED at each service boundary tells you *which* service hurts users; USE inside that service tells you *which* resource is the constraint.

Details that matter:
- Separate the latency of successes from failures. Fast 500s make latency look better during an outage; slow timeouts make it look worse.
- Saturation is about waiting: run queue length, pool wait time, disk queue, CPU throttling, event-loop lag. Utilisation alone hides it. A minute at 60% CPU can contain seconds at 100%.
- Queueing rule of thumb for one server with random arrivals (M/M/1): time in system = service time / (1 - utilisation). At 10 ms service time that is 20 ms at 50%, 50 ms at 80% and 100 ms at 90%. This is why latency bends sharply near saturation.
- Little's law: concurrency = arrival rate x latency. At 2,000 requests/s and 50 ms, 100 requests are in flight. If in-flight rises while the rate is flat, latency is rising or requests are stuck.

USE checklist on Linux:

| Resource | Utilisation | Saturation | Errors |
|---|---|---|---|
| CPU | Non-idle time | Run queue, PSI `cpu.pressure`, cgroup throttled periods | Machine-check events |
| Memory | Working set / limit | PSI memory, major faults, swap | OOM kills |
| Disk | Busy time (misleading on parallel NVMe) | Queue depth, await | I/O errors |
| Network | Bytes / link speed | Drops, retransmits, conntrack use | Interface errors |
| Pools | In use / max | Wait count and wait time | Timeouts acquiring |

## What to measure for non-request work

| Workload | Key signals |
|---|---|
| Queue consumer | Age of oldest unprocessed message (better than depth), processing rate, retries, dead-letter count |
| Batch or cron | Timestamp of last success, duration, records processed |
| Data pipeline | Freshness, completeness against source, schema drift, duplicate rate |
| Cache | Hit ratio, eviction rate, backend load it saves |
| Build and CI | Queue time, duration, flake rate (cases below) |
| Data correctness | Continuous checkers comparing replicas or invariants, over data at rest and not only data being read. Dropbox pairs them with an escalation path and automatic repair ([2017 talk](https://www.usenix.org/conference/srecon17asia/program/presentation/mah), abstract only) |
| Fleet state | Host inventory queries. See [osquery at Palantir](https://medium.com/@palantir/osquery-across-the-enterprise-3c3c9d13ec55) |
| LLM or model calls | Tokens, cost, time to first token, refusal and tool-error rates, sampled quality evaluation |

### Observing builds and tests

**Collect from every developer machine, not only CI.** Spotify's [XCMetrics](https://engineering.atspotify.com/2021/01/20/introducing-xcmetrics-our-all-in-one-tool-for-tracking-xcode-build-metrics/) (2021) uploads the build tool's own log after each build, parses it through a queue and stores it in PostgreSQL partitioned by day. In about a year it covered over a million builds and 10 TB. That answers which function is slowest to type-check and which pull request added a warning. Record the context that explains a slow build, such as hardware, tool version and thermal throttling, and anonymise the developer.

**Separate "flaky" from "broken" by experiment.** Dropbox's [Athena](https://dropbox.tech/infrastructure/athena-our-automated-build-health-management-system) (2019; 35,000 builds a day) works in this order:
1. A test that fails more than once within a few hours after merge becomes *noisy*: ignored before merge, still run after merge.
2. Rerun it on a commit where it passed, on several hosts. Mixed results mean flaky: quarantine it. Ten runs was their working number.
3. Bisect to the commit where it began to fail and run it ten times there.
4. Rerun it on the last commit where *everything* passed. If it fails there too, the cause is the environment, such as a date or an expired resource.

Quarantines doubled without manual work. Expensive suites could then run at most once every ten minutes, which cut the test cluster by about 8%. It notifies authors but does not revert. Ten runs prove little about rare flakes: a test that fails 5% of the time passes ten in a row 60% of the time (0.95^10).

## Instrumenting a service: the minimum

1. Middleware for inbound requests: rate, errors, duration by **route template**, method and status class.
2. The same for every outbound dependency, measured on the caller's side. This separates "they are slow" from "we cannot reach them".
3. Pool, queue and runtime metrics (GC pause, threads or goroutines, event-loop lag).
4. Trace context extracted and injected at every boundary, including queues.
5. One structured completion log or wide event per request, with trace ID.
6. A `build_info` metric and deploy events, so changes line up with symptoms.
7. A few business counters: orders placed, payments captured, messages delivered. They catch failures that return HTTP 200.

**Turn a log you chart into a metric.** Picnic, an online grocer writing about a billion log lines a day, found that log text changes, is tagged unevenly and has no contract with the dashboard built on it. Its data warehouse was no substitute, since even a 15-minute refresh is too slow for alerts. It chose business metrics emitted from code through Micrometer, and made instrumentation part of "done" ([2020](https://blog.picnic.nl/monitoring-and-observability-at-picnic-684cefd845c4)). The sign that you need this: a user reports a problem while every dashboard is green.

Test instrumentation like code: assert that a failing request increments the error counter and that the span is marked as an error.

## Correlation

- **Shared resource attributes**: `service.name`, `service.version`, `deployment.environment.name`, region, `k8s.*`. Fix the vocabulary centrally; renaming later breaks every query.
- **Let a service name itself, and add metadata in the pipeline.** At [SoundCloud](https://developers.soundcloud.com/blog/using-kubernetes-pod-metadata-to-improve-zipkin-traces) (undated page) callers named the service they called, so one service appeared under several names in the dependency graph. They changed the trace collector to look up the callee's pod by IP address and build the name from its labels, keeping the caller's version as an annotation. The same lookup added the Git revision to every span, with no change in hundreds of services. Today the Collector's `k8sattributes` processor does this job (recalled). It fails where an IP does not identify one pod: host networking, address translation, or an address reused before the cache expires.
- **Trace ID in logs**: inject from the active span through the logging framework's context (MDC in Java, `contextvars` in Python).
- **Exemplars**: a histogram bucket carries a sample trace ID. Attach only sampled traces, otherwise the link opens nothing. In Prometheus this needs `--enable-feature=exemplar-storage` and OpenMetrics or protobuf exposition; check your version.
- **Clock skew**: order events across hosts by trace parentage, not wall time. Monitor NTP offset.

## Scaling the practice as the organisation grows

| Stage | What works | What breaks next |
|---|---|---|
| One team | Hosted tool or one Prometheus, structured logs | Naming drift, no ownership |
| 5 to 50 services | Shared library, standard dashboard per service, Collector, tracing | Cost growth, cardinality incidents, alert noise |
| Hundreds of services | Platform team, multi-tenant backends, quotas, SLO tooling, telemetry as code | Global queries, dependency noise, chargeback disputes |
| Thousands | Purpose-built stores, stream aggregation, automated triage | Cross-region cost, sampling consistency |

The step to hundreds of services usually fails on ownership, not on tools. Shopify had several hundred secondary applications, most with unclear owners and uneven monitoring. It built a registry linking each service to its owners, code and infrastructure, then used it to measure quality and apply automation in bulk ([2017 talk](https://www.usenix.org/conference/srecon17americas/program/presentation/arthorne), abstract only). Build the registry before the alert routing and the per-team cost reports, because both read from it.

A platform at the largest stage, with numbers: the Dropbox case in `platform-design-cost.md`. Not opened: [Observability at Twitter](https://blog.twitter.com/engineering/en_us/a/2016/observability-at-twitter-technical-overview-part-ii.html), [Telltale at Netflix](https://netflixtechblog.com/telltale-netflix-application-monitoring-simplified-5c08bfa780ba).

## Failure modes

| Symptom | Likely cause | Fix |
|---|---|---|
| Dashboards green, users complaining | Server-side only, or averages | Add edge and RUM signals, percentiles, per-tenant slices |
| Cannot connect an alert to a cause | No shared attributes or exemplars | Enforce resource attributes in the Collector |
| Every service has different metric names | No shared middleware | Ship one library and follow semantic conventions |
| Error rate falls during an outage | Failed requests never counted (crash, dropped at the load balancer) | Count at the load balancer; compare client and server counts |

## What to monitor about coverage itself

Share of services with the standard dashboard, an owner and an SLO; share of log lines with a trace ID; share of traces with a root span; incidents first reported by customers. These show whether the practice is real.
