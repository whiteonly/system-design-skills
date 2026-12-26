# Prometheus and PromQL

Version note: items marked (checked) were read in the Prometheus 3.x documentation in December 2026. The rest is long-standing behaviour from general knowledge; confirm defaults on the user's version.

## Architecture

```
service discovery -> scrape -> relabel -> head block (memory + WAL) -> 2h blocks -> compaction
                                              |-> rule evaluation -> Alertmanager -> pager
                                              |-> remote write -> long-term store
Grafana / API -> PromQL engine -> head + blocks
```

- The head holds recent data in memory; the write-ahead log (128 MB segments, checked) replays it after a crash.
- The head is cut into immutable two-hour blocks, each with its own index. Blocks merge up to 10% of retention or 31 days, whichever is smaller (checked).
- Default retention is 15 days if neither time nor size is set (checked).
- One server is a single node with no replication. HA means two identical servers scraping the same targets, with deduplication at query time or in the remote store.

## PromQL semantics that cause wrong answers

- **Instant vector**: the latest sample within the lookback (5 minutes by default), unless a staleness marker says the series ended. **Range vector** `[5m]`: all samples in that window.
- **`rate()`** needs at least two samples, handles counter resets, and *extrapolates* towards the window edges. So `increase(x[1h])` can return 3.02 for three events. Do not use it for billing.
- **Use a window of at least 4x the scrape interval**: 1 minute at 15 s. This survives a missed scrape. In Grafana use `$__rate_interval`.
- Prometheus 3 made range selectors left-open: a sample exactly at the left edge is excluded. Very short windows that used to return data may now be empty.
- **Rate, then sum**: `sum by (job) (rate(http_requests_total[5m]))`. Never the reverse.
- **`irate`** uses the last two samples: good for zoomed-in graphs, bad for alerts.
- **Empty is not zero.** If there are no errors, the error series may not exist and the ratio returns nothing. Use `or`, or initialise counters.
- **Binary operations match on all labels.** Use `on()`/`ignoring()`, and `group_left` for many-to-one joins.
- `for: 5m` resets if a single evaluation returns nothing. `keep_firing_for` limits flapping.
- `topk` over a range graph picks winners per step, so more than k series appear.

## Query cookbook

```promql
# error ratio by service; the clamp avoids 0/0
sum by (service) (rate(http_requests_total{code=~"5.."}[5m]))
  / clamp_min(sum by (service) (rate(http_requests_total[5m])), 1e-9)

# p99, classic histogram: keep le
histogram_quantile(0.99, sum by (le, route) (rate(http_request_duration_seconds_bucket[5m])))
# p99, native histogram: no le, no _bucket
histogram_quantile(0.99, sum by (route) (rate(http_request_duration_seconds[5m])))
# share of requests under 300 ms (0.3 must be a bucket boundary)
sum(rate(http_request_duration_seconds_bucket{le="0.3"}[5m]))
  / sum(rate(http_request_duration_seconds_count[5m]))

# CPU throttling share of a container
rate(container_cpu_cfs_throttled_periods_total[5m]) / rate(container_cpu_cfs_periods_total[5m])
# disk full within 4 hours at the present trend, and already below 20% free
predict_linear(node_filesystem_avail_bytes[6h], 4*3600) < 0
  and node_filesystem_avail_bytes / node_filesystem_size_bytes < 0.2
# batch job has not succeeded for 26 hours
time() - job_last_success_timestamp_seconds > 26*3600
# target or whole job gone
up == 0
absent(up{job="checkout"})
# traffic under half of the same time last week
sum(rate(http_requests_total[10m])) < 0.5 * sum(rate(http_requests_total[10m] offset 1w))
# add the version label to a rate
sum by (instance) (rate(http_requests_total{code=~"5.."}[5m]))
  * on (instance) group_left(version) build_info
```

`absent()` returns labels only from equality matchers and cannot tell you which of ten instances vanished. For that, compare with an inventory metric or use `count by (job) (up) < expected`.

## Scrape and relabel configuration

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s
  external_labels: {cluster: eu1, replica: a}
scrape_configs:
  - job_name: pods
    sample_limit: 20000          # the scrape fails past this: protects the server
    label_value_length_limit: 200
    scrape_native_histograms: true
    kubernetes_sd_configs: [{role: pod}]
    relabel_configs:             # before the scrape: choose targets
      - {source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape], regex: "true", action: keep}
      - {source_labels: [__meta_kubernetes_namespace], target_label: namespace}
      - {source_labels: [__address__], modulus: 4, target_label: __tmp_shard, action: hashmod}
      - {source_labels: [__tmp_shard], regex: "0", action: keep}
    metric_relabel_configs:      # after the scrape: drop series
      - {source_labels: [__name__], regex: "go_gc_.*|.*_debug_.*", action: drop}
      - {regex: "pod_template_hash", action: labeldrop}
```

`labeldrop` can merge two series into one identity, which makes duplicate samples. Drop a label only if the rest is still unique; otherwise aggregate.

## Recording rules

Precompute expensive or repeated expressions. Name them `level:metric:operation`.

```yaml
groups:
  - name: checkout
    interval: 30s
    rules:
      - record: service_code:http_requests:rate5m
        expr: sum by (service, code) (rate(http_requests_total[5m]))
      - record: service_le:http_request_duration_seconds_bucket:rate5m
        expr: sum by (service, le) (rate(http_request_duration_seconds_bucket[5m]))
```

Record the summed **buckets**, not the final quantile, so that you can still aggregate. Rules inside a group normally run in order; groups run in parallel. If `prometheus_rule_group_last_duration_seconds` exceeds the interval, evaluations are skipped and alerts go quiet. Unit-test rules with `promtool test rules`.

## OTLP into Prometheus

Checked: start with `--web.enable-otlp-receiver`; the endpoint is `/api/v1/otlp/v1/metrics`. No resource attributes become labels unless listed in `otlp.promote_resource_attributes`; the rest stay on `target_info`, which you join. Set `storage.tsdb.out_of_order_time_window` (for example 30m), because several Collectors deliver out of order. Delta temporality needs the experimental `otlp-deltatocumulative` feature flag, so prefer cumulative export. The receiver is off by default because it is an open write path: put authentication in front.

## Sizing

- Samples/s = active series / scrape interval. 1M series at 15 s = 66,667 samples/s.
- Disk = retention seconds x samples/s x bytes per sample. 15 days: 1,296,000 x 66,667 x 2 B = 173 GB, at the pessimistic end of the usual 1-2 bytes. Leave 20% or more for compaction and WAL.
- Memory is mostly head series. As a rough start, budget 4-8 KB per active series including query headroom, so 4-8 GB for 1M series, then measure `process_resident_memory_bytes / prometheus_tsdb_head_series`. Churn and label size move this a lot.
- Use local SSD. NFS and other file systems without full POSIX behaviour are unsupported.

## Scaling out

In order of effort:
1. Remove unused series and lengthen intervals for slow-moving metrics.
2. Split by function: one server per team or cluster.
3. Shard with `hashmod` when one job is too large.
4. Add a global, long-term layer:

| System | Model | Good when |
|---|---|---|
| Thanos sidecar | Uploads blocks to object storage, fans queries out to servers | Existing Prometheus servers, want cheap long retention |
| Mimir (from Cortex) | Remote write into horizontally sharded, replicated ingesters; blocks on object storage | Central multi-tenant platform with limits |
| VictoriaMetrics | Own storage engine, single binary or cluster | Simplicity and efficiency; PromQL-like language with some differences |
| M3 | Distributed TSDB and aggregator from Uber | Mainly existing users; check project activity |
| Managed services | Provider runs it | Small team; watch the per-sample price |

Federation (`/federate`) suits pulling a few aggregates to a global view. It is not a way to copy everything.

**Remote write**: reads the WAL, batches per shard and retries. If the remote is down longer than the WAL is kept (about two hours), data is lost there. Watch pending and failed samples (`prometheus_remote_storage_samples_pending`, `prometheus_remote_storage_samples_failed_total`), and the highest timestamp read minus the highest sent. Agent mode (`--agent`) keeps only the WAL and forwards. It cannot run queries or alerts, so rules move to the central store and alerting then depends on the network. Keep critical alerts evaluated locally if that matters.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Out-of-memory restart loop | Series explosion; WAL replay needs the same memory | Block the source with relabelling, add memory for one replay, or as a last resort remove the WAL and lose the unpersisted hours |
| Long restart | Large WAL replay | Fewer series, HA pair, memory snapshot on shutdown (feature flag) |
| "out of order" or "duplicate sample" warnings | Two sources write the same series, or clock issues | Unique `external_labels` per replica, fix relabelling |
| A dashboard kills the server | Wide regex over long range | `--query.max-samples`, `--query.timeout`, recording rules, query front end |
| Alert never fires | Expression returns empty, label mismatch, group too slow | Rule tests, `absent()`, monitor rule failures |
| HA pair shows zigzag lines | Dashboard alternates replicas | Deduplicate in Thanos or Mimir, or use sticky balancing |

## Monitor the monitor

`up`, `prometheus_tsdb_head_series`, `prometheus_target_scrapes_exceeded_sample_limit_total`, `prometheus_rule_evaluation_failures_total`, `prometheus_notifications_dropped_total`, `prometheus_tsdb_compactions_failed_total`, `prometheus_config_last_reload_successful`, disk fill, and an always-firing heartbeat alert to an outside service (see `alerting.md`).
