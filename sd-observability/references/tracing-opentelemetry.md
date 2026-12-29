# Tracing and OpenTelemetry

## Tracing model

- A **trace** is all work for one logical request. A **span** is one timed operation: trace ID (16 bytes), span ID (8 bytes), parent ID, name, kind, start and end, attributes, events, status.
- **Kinds**: SERVER, CLIENT, INTERNAL, PRODUCER, CONSUMER. Client minus server duration is network, queueing and proxy time.
- **Links** connect spans that are related but not parent and child: a batch consumer links to every message's producer.
- Span names are low-cardinality (`GET /orders/{id}`); specifics go in attributes.
- **Critical path**: the chain of spans that determines total latency. Shortening a span off this path changes nothing.

**Start the trace where the user is.** If the ID is created at the first backend service, DNS, connection setup, rendering and the user's own network are invisible, and front-end and backend teams argue about blame. [Dynatrace's overview (2026)](https://www.dynatrace.com/news/blog/what-is-distributed-tracing/) names this gap. Instrument the browser or app to create the root span and send `traceparent`, for your own domains only: a cross-origin call then needs the header allowed by CORS. Treat that incoming context as untrusted (below).

**Source corrections** to the overview: it says that a child span starts when its parent completes. A child normally runs *inside* its parent, which waits for it; that nesting is what makes self-time and the critical path computable. It also lists code tracing, data tracing and program traces as types of distributed tracing. They are other activities (reading code by hand, data lineage, debugger output). And head sampling does not give incomplete traces if every service follows the root's decision; it gives *missing* ones.

Lineage: Google's Dapper paper set the model; [Zipkin at Twitter](https://blog.twitter.com/engineering/en_us/a/2012/distributed-systems-tracing-with-zipkin.html) and Jaeger, created at Uber, spread it; Canopy at Facebook is known for aggregate analysis of traces (read its paper: the [2018 talk page](https://www.infoq.com/presentations/canopy-scalable-tracing-analytics-facebook) has only an abstract). OpenTelemetry merged OpenTracing and OpenCensus.

**When to adopt it.** A co-founder of OpenTracing, who also sold a tracing product, advises against it for a monolith and in favour of it *before* a move to services, because retrofitting comes when you can already no longer explain the system ([2017 interview](https://www.oreilly.com/ideas/understanding-the-value-of-distributed-tracing)). His sharper point: instrumentation is the cost, not the benefit. Before you start, write down how an engineer will find the right trace during an incident, and who will use traces outside incidents. OpenTracing, which he recommends, has since been replaced by OpenTelemetry.

What tracing is worth: single traces explain one request; **aggregates** explain the system (which service adds most to p99, what changed between versions, dependency maps). Plan for both.

Not opened: [trace analysis](https://medium.com/@Pinterest_Engineering/analyzing-distributed-trace-data-6aae58919949) and [Pintrace](https://medium.com/@Pinterest_Engineering/distributed-tracing-at-pinterest-with-new-open-source-tools-a4f8a5562f6b) at Pinterest, [HelloFresh](https://engineering.hellofresh.com/scaling-hellofresh-distributed-tracing-7b182928247d), [Showmax](https://tech.showmax.com/2016/10/tracing-distributed-systems-at-showmax/).

### Finding the guilty service from aggregates

LinkedIn's [inCapacity](https://engineering.linkedin.com/distributed-service-call-graph/real-time-distributed-tracing-website-performance-and-efficiency) (2015) groups traces by page and call path every 15 minutes and stores count and mean latency per call. The method works with any trace store:

1. **Self-latency** = a span's duration minus the time it waited for children. Overlapping parallel children count once.
2. Rank call paths by total time, count x mean latency, not by latency alone.
3. To explain a regression, compare two periods. At each level ask which grew more: self-latency or the wait for children. If it is the wait, go down into the child that grew most. Stop where self-latency dominates.

Their illustration (numbers are placeholders): service B is 24.4 ms slower but only 5.6 ms of that is its own. C below it is 11.2 ms slower, 0.3 ms its own. D is 11.4 ms slower, nearly all its own, and its database sessions were exhausted.

The same data gives the pages hurt by retiring an API, and capacity per page: 20% more views of one page means 20% more of its calls to each service below. Two cautions: means hide the tail, so repeat this on the slowest 1% of traces; and time used as a cost share overcharges services that mostly wait.

## Context propagation

W3C Trace Context is the default format:

```
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             version - trace ID (32 hex) - parent span ID (16 hex) - flags (01 = sampled)
tracestate:  vendor=opaque,ot=th:fd70a4
baggage:     tenant.tier=gold
```

Two halves: **in-process** (a context object in thread-local or async-local storage) and **between processes** (inject on send, extract on receive). When a trace breaks, check the in-process half first; it is the easier one to overlook.

| Boundary | What to do |
|---|---|
| Thread pool or executor | Wrap tasks to capture the context, or use the agent's instrumentation |
| Async callbacks | Use the platform's async context; pass the span explicitly if it ends elsewhere |
| Kafka, SQS, RabbitMQ | Inject into message headers. One message: consumer span as child or link. Batch: links |
| Delay queue or outbox table | Store `traceparent` as a column; use a link, since parent-child would show a span lasting hours |
| Cron or batch job | New root trace per run, with links to inputs |
| Proxy, gateway, CDN | Check that it forwards the headers |
| Mixed Zipkin B3 and W3C | Configure both during migration: `OTEL_PROPAGATORS=tracecontext,baggage,b3` |

Trust boundary: on public endpoints, do not honour a client's sampled flag blindly, or outsiders can force 100% sampling. Start a new trace and link the incoming one. **Baggage** goes out on every downstream call, including third parties. Strip it at egress and put no secrets in it.

## OpenTelemetry architecture

```
app: API (no-op without SDK) -> SDK (sampler, processors, exporter)
   -> OTLP (gRPC 4317, HTTP 4318) -> Collector agent -> Collector gateway -> backends
```

- **API and SDK are separate**: libraries depend only on the API; the application selects the SDK.
- **Auto-instrumentation** (Java agent, Python and Node hooks, eBPF) covers frameworks and clients. Add manual spans for business steps.
- **Semantic conventions** standardise attribute names. They change version by version; pin the version and plan migrations.
- **Status per signal** (checked December 2026, opentelemetry.io/status): traces are stable in most languages; metrics are stable in C++, .NET, Go, Java, JavaScript, PHP, Python and Rust; logs are stable in C++, .NET, Go, Java, PHP and Rust, but in development elsewhere, including Python and JavaScript; profiles are early. Recheck for the user's language.

**Why a Collector**: it moves batching, retry, redaction, sampling and vendor credentials out of applications, and lets you change backend without a redeploy. Run an agent per node for host metadata and quick offload, and a gateway for sampling, policy and egress. Small systems can skip the gateway.

```yaml
receivers:
  otlp: {protocols: {grpc: {endpoint: "0.0.0.0:4317"}, http: {endpoint: "0.0.0.0:4318"}}}
extensions:
  file_storage: {directory: /var/lib/otelcol}
processors:
  memory_limiter: {check_interval: 1s, limit_percentage: 80, spike_limit_percentage: 20}
  k8sattributes: {}
  attributes/redact:
    actions: [{key: http.request.header.authorization, action: delete}]
  batch: {send_batch_size: 8192, timeout: 1s}
exporters:
  otlp/backend:
    endpoint: tempo:4317
    tls: {insecure: true}      # inside a trusted network only
    sending_queue: {enabled: true, queue_size: 5000, storage: file_storage}
    retry_on_failure: {enabled: true, max_elapsed_time: 300s}
service:
  extensions: [file_storage]
  pipelines:
    traces: {receivers: [otlp], processors: [memory_limiter, k8sattributes, attributes/redact, batch], exporters: [otlp/backend]}
```

`memory_limiter` goes first so it can refuse data before the rest allocates memory. The `batch` processor holds data in memory only, so what it holds is lost on a crash even with a persistent queue; newer versions can batch in the exporter instead. Components are versioned separately and some get renamed; run `otelcol validate --config=...` with the deployed version.

## Sampling

| Kind | Decision | Pros | Cons |
|---|---|---|---|
| Head, probabilistic | At the root, by trace ID | Cheap, consistent, statistically clean | Misses rare errors |
| Head, rate-limited | Up to N traces/s | Bounded cost | Bias against busy periods unless the rate is recorded |
| Tail | After the trace is complete | Keeps errors and slow traces | Stateful, memory-heavy, must gather all spans |
| Adaptive | Rate per route adjusts to a target | Small routes stay visible | More moving parts |

**Consistency**: with `ParentBased(TraceIdRatioBased(0.05))` the root decides and children follow. The current OpenTelemetry specification defines consistent probability sampling with a 56-bit threshold: keep if randomness R >= T, where T = (1 - p) x 2^56, carried as `ot=th:` in `tracestate`. At 1%, `th:fd70a4`. A kept span represents 1/p spans, so counts can be scaled up. Until every SDK implements it, use ratio samplers only at the root, wrapped in ParentBased (checked).

**Do not compute SLIs from sampled traces** if you can avoid it, and never from tail-sampled ones without weights, because they over-represent errors. Derive request metrics in the SDK, or in a Collector span-metrics connector placed *before* sampling.

### Tail sampling in practice

All spans of a trace must reach the same collector, so use two tiers:

```yaml
# tier 1: route by trace ID
exporters:
  loadbalancing:
    routing_key: traceID
    protocol: {otlp: {tls: {insecure: true}}}
    resolver: {dns: {hostname: otel-sampler-headless.observability}}
```

```yaml
# tier 2: decide
processors:
  tail_sampling:
    decision_wait: 30s
    num_traces: 900000
    policies:
      - {name: errors, type: status_code, status_code: {status_codes: [ERROR]}}
      - {name: slow, type: latency, latency: {threshold_ms: 1000}}
      - {name: baseline, type: probabilistic, probabilistic: {sampling_percentage: 1}}
```

Sizing: 20,000 traces/s x 25 spans x 800 B = 400 MB/s, or 34.6 TB/day unsampled. A 30 s wait holds 600,000 traces and 12 GB raw; budget 2-3x for in-memory overhead, spread over the tier. The tier's total `num_traces` must exceed traces/s x wait, or old traces are evicted undecided. At a flat 1%, storage is 346 GB/day.

Failure notes: scaling tier 2 reshuffles the hash, so traces in flight split for one wait period. Spans that arrive after the decision need a decision cache. If errors spike, the "keep all errors" policy multiplies output exactly when the backend is stressed, so add a rate-limiting policy as a cap.

## Trace storage

- **Index everything** (Jaeger on Elasticsearch or Cassandra): flexible search, high cost.
- **Object storage with columnar blocks** (Grafana Tempo with Parquet): cheap, finds by ID or by scanning columns.
- **Columnar database** (ClickHouse based): good for aggregate analysis.

Jaeger v2 is built on the OpenTelemetry Collector and replaces v1; new installs should use v2 with OTLP.

## Reading a trace

1. Follow the critical path from the root. A large gap with no child span means uninstrumented work, queueing, GC or lock wait.
2. Many short identical spans in sequence: N+1 queries. Batch them.
3. Sequential calls with no dependency: run them in parallel.
4. Client span much longer than its server span: connection setup, pool wait, network or proxy retries.
5. Equal spans repeated at growing intervals: retries. Check whether every layer retries.
6. Child outside the parent's time range: clock skew, or legitimate async work.
7. Compare with a normal trace of the same route before concluding.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Traces end at one service | Missing propagation, unsupported client, header stripped | Test propagation in CI by asserting the outgoing `traceparent` |
| Many single-span root traces | Context lost across threads, or health checks | Wrap executors; drop probes at the sampler |
| "Missing parent" fragments | Independent sampling by service, or tail tier without trace routing | ParentBased; load balance by trace ID |
| Spans lost at shutdown or in serverless | Batch processor not flushed | Call `ForceFlush`/`Shutdown`; use the provider's extension |
| Exporter queue full, drops | Slow backend | Persistent queue, scale gateway, sample more |
| Added latency or CPU | Too many spans, or the simple (synchronous) processor | Batch processor; no spans in tight loops |
| Huge spans | Payloads in attributes | `OTEL_ATTRIBUTE_VALUE_LENGTH_LIMIT`, redaction |

## What to monitor

In the Collector: `otelcol_receiver_refused_*`, `otelcol_exporter_send_failed_*`, `otelcol_exporter_queue_size` against capacity, memory, and traces evicted before a decision. In the data: share of traces with a root span, spans per trace, and span volume by service.
