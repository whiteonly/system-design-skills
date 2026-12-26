---
name: sd-observability
description: "Design and debug logging, metrics, tracing, profiling, alerting and dashboards. Use for Prometheus, PromQL, OpenTelemetry, ELK, Loki, Grafana, cardinality, burn-rate alerts, incident response, or designing a monitoring system. Also when someone says we can't tell why it is slow, we get paged too much, users notice outages first, how do we follow a request across services, or our log bill exploded. For choosing SLO targets and error budgets use sd-reliability; for time-series database internals sd-databases; for Elasticsearch as product search sd-search-geo-bigdata."
---

# Observability

Observability is the ability to answer new questions about a running system from the data it already emits. Every design here trades three things: how specific a question you can ask, how fast the answer comes, and what the data costs.

## How to work a problem here

1. **Start from the decision, not the tool.** Who looks at the data, and what will they do? Paging a human, finding a cause, planning capacity, proving compliance and analysing a product need different data, latency and retention.
2. **Name the user journeys and their failure.** For each critical journey, define what good looks like (success, latency, freshness, correctness). This gives the SLIs, and the SLIs give the pages. Everything else supports diagnosis.
3. **Quantify before choosing.** Get or assume: requests/s, services, instances, lines and bytes per request, spans per request, active series, scrape interval, retention. Multiply them out; volume usually decides the architecture. Formulas are in the reference files.
4. **Assign each question to the cheapest signal that can answer it.** Aggregates go to metrics, per-request paths to traces, exact detail to logs, code-level cost to profiles.
5. **Make the signals joinable.** Same `service.name`, environment, version and region everywhere; trace ID in every log line; exemplars from histograms to traces. Without this, more data does not shorten incidents.
6. **Bound it.** Set limits on cardinality, log rate, sampling and retention per tenant. Decide what is dropped first under overload. Telemetry must never take the product down.
7. **Design the alert path end to end.** Symptom, rule, routing, human, runbook, mitigation. Then ask what tells you that this path itself is broken.
8. **Check it against a past or imagined incident.** How would we detect it, narrow it and confirm the fix? A gap here is worth more than another dashboard.

When diagnosing a live problem, reverse the order: stop the user impact first, then narrow by *what changed, which slice, which hop*. See `references/dashboards-incidents.md`.

## Decision guide

### Which signal

| Question | Use | Switch when |
|---|---|---|
| Is it broken, how badly, since when? | Metrics | The slice you need is unbounded (user, order): use traces, logs or wide events |
| Where in the call graph is the time or error? | Traces | Single process: profile or log instead |
| What exactly happened to this request? | Structured logs or one wide event | Regulated audit trail: separate, lossless pipeline |
| Which code burns CPU, memory or lock time? | Continuous profiling | Time is spent waiting: off-CPU profile or trace |
| What did the user actually experience? | Real-user monitoring | Little or no traffic: synthetic probes |
| Is the service reachable from outside? | Black-box probe | Never replace this with internal metrics |

### Which tool shape

| Situation | Recommend | Flips when |
|---|---|---|
| Small team, under about 1M active series | One Prometheus pair, Grafana, Alertmanager | No one to run it: managed service |
| Many clusters, long retention, global queries | Prometheus agents or OTel Collector, remote write to Mimir, Thanos or VictoriaMetrics | Data must stay in region: query federation |
| Logs found by service and time, then grepped | Loki-style label index on object storage | Heavy ad hoc search on many fields: Elasticsearch/OpenSearch, or a columnar store such as ClickHouse |
| New instrumentation | OpenTelemetry API and SDK, OTLP, Collector | A vendor-only feature is essential; then isolate it behind a wrapper |
| Metrics from long-running services | Pull | Short jobs, NAT or edge devices, serverless: push through a Collector |
| Latency metric | Histogram, native if the stack supports it | Client-side summary only if you will never aggregate instances |
| Trace volume under a few hundred traces/s | Keep all, or simple head sampling | Higher volume and you need every error or slow trace: tail sampling |

### What should wake someone

Page only if all are true: users are hurt or soon will be, a human must act now, and the action is known or can be found. If it can wait until morning, make it a ticket. If nobody would act, make it a dashboard panel or delete it.

- Have a request SLO with steady traffic: multi-window, multi-burn-rate alerts (14.4x over 1h and 5m; 6x over 6h and 30m; 1x over 3d and 6h as a ticket, for a 30-day window).
- Low traffic: synthetic probes, longer windows, or grouped services. Ratios on ten requests an hour are noise.
- Batch and pipelines: alert on time since last success and on data freshness.
- Hard limits (disk, certificate, quota, connection pool): alert on predicted time to exhaustion.
- Anomaly detection: use it to rank and to explain. Let it page only after measuring precision on real history.

## Reference map

| File | Read it when |
|---|---|
| `references/signals-and-methods.md` | Choosing signals; golden signals, RED, USE; wide events; correlation; instrumenting a service; scaling a team's practice |
| `references/logging.md` | Structured logs, levels, redaction, ELK, Loki, collectors, buffering, sizing, command-line log parsing, lost or late logs |
| `references/metrics.md` | Metric types, naming, cardinality, push vs pull, histograms and percentiles, StatsD, choosing storage |
| `references/prometheus.md` | PromQL, recording rules, scrape config, sizing, scaling out, Prometheus failures |
| `references/tracing-opentelemetry.md` | OpenTelemetry, Collector pipelines, context propagation, queues in traces, head and tail sampling, broken traces |
| `references/alerting.md` | Burn-rate rules, Alertmanager, alert fatigue, security and data-pipeline alerts |
| `references/anomaly-detection.md` | Seasonal baselines, statistical tests, isolation forest, false-positive arithmetic, finding the guilty slice |
| `references/dashboards-incidents.md` | Dashboard layout, incident roles and flow, debugging playbook, postmortems, auto-remediation |
| `references/rum-synthetics-profiling.md` | Browser and mobile monitoring, Core Web Vitals, probes, crash tracking, continuous profiling |
| `references/platform-design-cost.md` | Designing a monitoring platform or answering that interview question, capacity maths, multi-tenancy, cloud tool map, cost cuts, Dropbox and Prime Video cases |
| `references/sources.md` | Finding a company write-up. Search by name; do not read it whole |

## Going deeper

Work down this ladder when the user wants more. Give the level asked for and offer the next.

1. **Concept**: this file and the opening of each reference file.
2. **Mechanism**: how `rate()` extrapolates (`prometheus.md`), how buckets become a quantile (`metrics.md`), how `traceparent` travels and a tail sampler decides (`tracing-opentelemetry.md`), why two burn windows (`alerting.md`).
3. **Implementation**: config, queries and rules in the reference files. Adapt names and versions to the user's stack.
4. **Production behaviour**: the failure tables, sizing and self-monitoring sections.
5. **Papers, source and open problems**:
   - Papers: Dapper (tracing), Gorilla (time-series compression), Monarch (global metrics), Canopy (trace analysis), Isolation Forest, DDSketch and t-digest (quantile sketches), Google-Wide Profiling.
   - Source: Prometheus `tsdb/` and `promql/`, OpenTelemetry Collector contrib `tailsamplingprocessor`, Loki `pkg/ingester`, Alertmanager `dispatch/`.
   - Specs: W3C Trace Context, OpenTelemetry specification and semantic conventions, Prometheus native histogram spec.
   - Open problems: consistent sampling across teams, cardinality without limits, causal root-cause analysis, tracing through batch and fan-in, observing non-deterministic AI workloads.

Past what these files hold, open the primary source (official docs or a link in `references/sources.md`). Say which facts you checked and which you recall. Defaults, limits, prices and feature maturity change fast in this field, so check them against the user's version. Company cases in the reference files that carry a year or "undated page" were read in December 2026; "abstract only" means the talk itself was not seen. Links marked "not opened" are pointers: open one before stating what it says.

## Common mistakes

- **Averaging percentiles** across instances or time. Merge histograms, then take the quantile.
- **Unbounded labels** (user ID, raw URL, error text). Series multiply; one deploy can take the metrics store down.
- **`rate(sum(x))`** instead of `sum(rate(x))`. Counter resets disappear inside the sum and give false spikes.
- **Paging on causes** such as CPU at 80%. It pages when users are fine and stays quiet when they are not.
- **A burn-rate alert that cannot see zero traffic.** If the load balancer drops everything, the error ratio is undefined. Alert on missing traffic too.
- **Measuring only on the server.** Requests that never arrive, queueing before the handler and client timeouts are invisible.
- **Head sampling at 1% and expecting to find the rare error.** The decision was made before the error happened.
- **Tail sampling behind a plain load balancer.** Spans of one trace scatter over collectors and each decides on a fragment.
- **Blocking on telemetry.** A synchronous log appender or full exporter queue turns a logging outage into a product outage.
- **Trusting a green job.** A pipeline can succeed on every run while no new data moves. Measure lag, loss and completeness of the data itself.
- **Automating a repair without re-checking the fault.** At eBay 92% of remediation events needed no action by the time they were handled.
- **Logging and rethrowing at each layer.** One failure becomes six stack traces. Log once, where it is handled.
- **Putting the monitoring in the same failure domain** as what it monitors, with no outside heartbeat.
- **Secrets and personal data in logs, span attributes and baggage.** Baggage also leaks to third parties in outbound headers.
- **Collecting everything, then cutting retention to pay for it.** Sample or aggregate low-value data and keep the valuable data longer.

## Related skills

- `sd-reliability`: choosing SLIs and SLOs, error budget policy, redundancy, retries.
- `sd-databases`: time-series, columnar and LSM engine internals.
- `sd-search-geo-bigdata`: Elasticsearch relevance and cluster design, stream and batch processing.
- `sd-messaging-events`: Kafka as the telemetry buffer, and the replicated log as a data structure.
- `sd-cloud-devops`: Kubernetes, deployment and rollback.
- `sd-security-identity`: audit and threat detection.
- `sd-architecture-microservices`: service mesh, serverless versus monolith.
- `sd-interview`: how to present the design.
