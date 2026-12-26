# Logging

Contents: structured logging, levels, pipeline architecture, ELK, Loki, choosing a backend, sizing, shipping without loss, parsing at ingest, command-line parsing, the other meaning of log, privacy, failure modes, monitoring.

## Structured logging

Emit key-value records (JSON or logfmt), not sentences. The message stays constant; variables go in fields. A constant message can be counted, grouped and alerted on.

```json
{"ts":"2026-03-04T10:15:22.481Z","level":"error","msg":"payment capture failed",
 "service":"checkout","version":"1.42.0","env":"prod","trace_id":"4bf92f3577b34da6a3ce929d0e0e4736",
 "route":"/v1/orders/{id}/pay","psp":"acme","error_type":"Timeout","duration_ms":3002,"attempt":2}
```

Rules:
- UTC timestamps, RFC 3339, with milliseconds or better. Record event time at the source, not only ingest time.
- One type per field name everywhere. `status: 500` in one service and `status: "failed"` in another causes mapping conflicts in Elasticsearch, and the losing documents are rejected.
- Put units in names (`duration_ms`, `size_bytes`).
- Escape newlines in user input. JSON encoders do this; string concatenation allows forged log lines.

## Levels and content

| Level | Meaning | Default in production |
|---|---|---|
| ERROR | An operation failed and nothing recovered it | On |
| WARN | Unexpected but handled; look if frequent | On |
| INFO | State changes and one line per request | On, maybe sampled |
| DEBUG | Developer detail | Off, switchable at runtime per service or per request |

- Log an exception once, at the place that handles it. Add context when wrapping.
- A 4xx caused by the client is not an ERROR for the service.
- Rate-limit repeated messages and report how many were suppressed.
- More logging is not free: it costs readability, CPU, I/O and attention. It can also break the app. Early Stack Overflow deadlocked about once a day because one thread took the logger's lock and then a database lock, while another took them in the opposite order. Adding more logging to find it made it worse; memory dumps found it. They then kept only exception logging ([The Problem with Logging](https://blog.codinghorror.com/the-problem-with-logging/), undated page). Lesson: never write logs while holding another lock, and add log lines for a stated need. "Exceptions only" suited one application with a debugger at hand; it does not suit many services, where you also need one line per request.
- Exception grouping needs a fingerprint: a hash of type plus normalised top in-app frames, without line numbers or variable text.

**Exceptions by pull: [Periskop at SoundCloud](https://developers.soundcloud.com/blog/periskop-exception-monitoring-service)** (undated page). At tens of thousands of requests per second, one hiccup produced so many reports that the monthly quota of a hosted tracker was gone in minutes. So the client library groups exceptions in memory, keeps a count and a few recent examples per group, and a server scrapes them as Prometheus scrapes metrics.
- Gain: memory and traffic follow the number of *distinct* exceptions, not the number thrown. Under load, data gets older instead of costing more.
- Loss: an exception that kills the process is never scraped, and short jobs are missed. Cover those with logs or orchestrator events.
- Its key includes the message, so messages containing IDs would create a new group each time. Keep messages constant.
- If you use a push tracker instead, get the same protection with client-side grouping and a rate limit per fingerprint.

## Pipeline architecture

```
app -> stdout/file -> node agent -> [buffer: Kafka] -> processor -> hot store
                                                          |-> object storage (archive)
                                                          |-> metrics from logs, security tools
```

| Stage | Job | Options |
|---|---|---|
| Agent | Tail, add metadata, batch, compress, back off | Fluent Bit, Vector, Filebeat, Grafana Alloy, OTel Collector |
| Buffer | Absorb spikes and backend outages, allow replay and several consumers | Kafka, Kinesis, or agent disk buffer |
| Processor | Parse, redact, route, sample, enrich | Logstash, Vector, Flink, Collector |
| Store | Query and retention | Elasticsearch/OpenSearch, Loki, ClickHouse, cloud service |

When to add Kafka: more than one consumer, a backend that cannot absorb peaks, or a need to replay after an outage. For a small estate, agent disk buffers are simpler and enough.

Where the agent runs: one per node (DaemonSet) is the default on Kubernetes. A sidecar gives isolation or handles apps that only write files, at the cost of one more container per pod. Sending directly from the app removes a hop but loses the last lines on a crash.

### Logs from services you do not run

An agent cannot tail a SaaS product. Yelp's [LogFeeder](https://engineeringblog.yelp.com/2018/03/introducing-logfeeder.html) (2018) polls the APIs of its sign-on, two-factor and DNS-filter providers and feeds the results to its security search cluster through a queue. Reasons to do this: providers keep logs for a shorter time than an investigation needs, and an intruder's trail crosses several of them. Two design points matter:
- **Normalise the join fields**, keep the rest untouched under a provider key. Every record gets the same event time and the same user name field, whether the source wrote `user@domain` or `domain\user`.
- **Poll by time window and remember the last one.** Overlap windows a little and deduplicate by event ID, since providers publish late (this point is general practice, not from the article).

### Ingest tier under heavy load: eBay

[CAL ingress](https://tech.ebayinc.com/engineering/low-latency-and-high-throughput-cal-ingress/) (2019) took about 2.5 PB a day, 29.9 GB/s on average and 58 GB/s at peak, over about 1 million long-lived TCP connections. Clients never wait: if the socket cannot take a write, they drop the buffer and reconnect. With a 128 KB client buffer filling at 200 KB/s, the server has 0.64 s to come back to each connection, garbage collection pauses included.

- **Reading and processing use separate thread groups**, so slow parsing never stops reads. For one client pool, disconnects fell from 2,500-21,000 to 4-65.
- **Fewer objects**: payloads stay off-heap, and a parser that made a tiny slice object for each check was rewritten. Smaller pauses followed.
- **Small packets are combined to 160 KB before compression**, which cut compression calls to a tenth.
- **The slow store sits behind a fixed-size ring buffer that drops when full.** Memory stays bounded and the loss is a choice.

One instance with 1,000 connections reached 220 MB/s. The rule transfers to any collector: read fast, bound the buffer, count what you drop. The JVM tuning matters only at a scale where a standard agent has already failed.

Not opened: [Singer agent](https://medium.com/@Pinterest_Engineering/open-sourcing-singer-pinterests-performant-and-reliable-logging-agent-610fecf35566) and [data ingestion](https://medium.com/@Pinterest_Engineering/scalable-and-reliable-data-ingestion-at-pinterest-b921c2ee8754) at Pinterest, [Quora](https://quoraengineering.quora.com/Logging-and-Aggregation-at-Quora), [Badoo daemon logs](https://badoo.com/techblog/blog/2016/06/06/collection-and-analysis-of-daemon-logs-at-badoo/), [VPC flow log enrichment at Netflix](https://netflixtechblog.com/hyper-scale-vpc-flow-logs-enrichment-to-provide-network-insight-e5f1db02910d).

## The ELK stack

- **Elasticsearch** stores documents in Lucene segments: an inverted index for text and keyword fields, and columnar doc values for aggregation.
- **Logstash** receives, parses (grok, dissect, json), enriches and routes. It is JVM-based and heavy; many teams use Beats or Elastic Agent with ingest pipelines instead.
- **Kibana** searches and visualises.
- **Beats** are light shippers: Filebeat for files, Winlogbeat for Windows events, Packetbeat for traffic, Metricbeat for metrics.

It became popular because search on any field works with little setup. That is also its cost: every mapped field is indexed at write time, whether or not anyone searches it.

Licensing: Elasticsearch and Kibana left Apache 2.0 in early 2021 (7.11) for SSPL and the Elastic License, which led AWS to fork OpenSearch. Elastic added AGPLv3 as an option in 2024. So "open source ELK" depends on the version; check before you embed or resell it.

Working setup:

```json
PUT _index_template/logs-app
{ "index_patterns": ["logs-app-*"], "data_stream": {}, "priority": 500,
  "template": {
    "settings": { "number_of_shards": 3, "refresh_interval": "30s", "codec": "best_compression",
                  "index.lifecycle.name": "logs-14d", "index.mapping.total_fields.limit": 500 },
    "mappings": { "dynamic": false,
      "properties": { "@timestamp": {"type":"date"}, "service": {"type":"keyword"},
        "level": {"type":"keyword"}, "trace_id": {"type":"keyword"},
        "status": {"type":"short"}, "duration_ms": {"type":"float"}, "msg": {"type":"match_only_text"} } } } }
```

- `dynamic: false` keeps unknown fields in `_source` without indexing them. This prevents mapping explosion. (`strict` rejects the whole document.)
- Roll over by size, not by day: aim for shards of roughly 10-50 GB. Daily indices for many small services create thousands of tiny shards that burden the master.
- Tiers: hot (NVMe) for days, then warm or cold, then frozen on searchable snapshots.
- Newer versions have a `logsdb` index mode that cuts storage considerably; check version and licence.
- Send bulk requests of about 5-15 MB. On HTTP 429 back off and retry only the rejected items.

## Loki

Loki indexes only a small set of labels per stream. Log lines are compressed into chunks on object storage, and a query scans the chunks of matching streams in parallel. Ingest is cheap; broad text search is expensive.

- **Labels** describe origin: `cluster`, `namespace`, `app`, `env`. The default cap is 15 index labels, and fewer is better.
- **Never label** by trace ID, user, order or raw path. Each new value is a new stream, which produces many tiny chunks and a large index.
- Put high-cardinality fields in **structured metadata**, or leave them in the line and parse at query time.

```logql
# narrow by labels, then cheap line filter, then parse
{app="checkout", env="prod"} |= "capture failed" | json | psp="acme"
# metric from logs
sum by (route) (rate({app="checkout"} | json | status >= 500 [5m]))
```

Filter order matters: labels, then `|=`, then parser, then field filters. A parser before the line filter decodes every line. Check label cardinality with `logcli series '{}' --since=1h --analyze-labels`.

Promtail reached end of life on 2 March 2026; use Grafana Alloy, the OTel Collector (Loki 3 accepts OTLP) or another agent.

## Choosing a log backend

| Need | Choose | Because |
|---|---|---|
| Quick search on any field or phrase, security analytics | Elasticsearch/OpenSearch | Inverted index on everything |
| Developers filter by service and time, cost matters | Loki | Tiny index, object storage |
| Aggregations over many fields, wide events, SQL | ClickHouse or similar | Columnar scans and compression |
| Low operations effort | Cloud provider or SaaS | Watch the per-GB ingest price |
| Compliance archive | Object storage with lock, queried by Athena or similar | Cheapest per GB |

A common good answer: a short hot tier for debugging, and everything raw in object storage for a year.

If people mostly *analyse* the data, choose a store where the computation runs next to it. CERN logs accelerator sensor readings, not application text: 1.5 million signals, 71 billion records and about 2 TB a day in two Oracle databases, with 95% filtered out after three months. Pulling out one day of data could take half a day. After 18 months of work the replacement sends data through Kafka to HBase and Parquet files, read with Spark ([2017](https://databricks.com/blog/2017/12/14/the-architecture-of-the-next-cern-accelerator-logging-service.html), a guest post on the Spark vendor's blog). It describes the new design but gives no measured speed-up.

## Sizing a log pipeline

Inputs: 20,000 requests/s, 3 lines each, 500 bytes per line, peak 3x average.

- Average: 20,000 x 3 x 500 B = 30 MB/s = 2.59 TB/day. Peak: 90 MB/s.
- Elasticsearch, assuming indexed size is about equal to raw size: 1 replica makes 5.2 TB/day. Seven days hot is 36 TB; at 75% maximum disk fill, provision 48 TB. With 40 GB shards that is about 65 primary shards a day.
- Loki, assuming 8x compression: 324 GB/day, so 30 days is 9.7 TB of object storage.
- Kafka buffer for a 6-hour outage at peak: 90 MB/s x 21,600 s = 1.94 TB, x3 replicas = 5.8 TB, or about 1.5 TB with 4x compression.

The ratios (index expansion, compression) vary with data: measure on a real day's sample. The cheapest fix is usually upstream: dropping one useless line of the three saves a third of everything.

## Shipping without loss

Be explicit about the guarantee. Diagnostic logs: at most once under pressure is acceptable, but count the drops. Audit logs: at least once, written synchronously or in the same transaction as the action, on a separate path.

- **App side**: asynchronous appender with a bounded queue. On overflow, drop DEBUG and INFO first and increment a counter. Never block request threads.
- **Container rotation**: the kubelet rotates at 10 MiB and keeps 5 files by default (`containerLogMaxSize`, `containerLogMaxFiles`). A pod writing 5 MB/s fills 50 MiB in about 10 s, so an agent stalled longer than that loses data without any error. Raise the limits for noisy pods.
- **Agent**: persist file offsets and use a disk buffer. After a restart it re-reads from the offset, so duplicates are normal; use a deterministic document ID if they matter.
- **Backpressure**: when the backend slows, tail agents pause reading; the file is the buffer until it rotates away.
- **Termination**: a crash or SIGKILL loses the in-process queue. Flush on SIGTERM.
- **Late data**: index by event time, but alert on ingest delay.

## Multi-line and parsing at ingest

- A stack trace is one event over many lines. Join at the agent, before lines from different containers mix, or better, emit JSON with the stack as a field.
- Prefer `json`, then `dissect` (delimiter split), then grok (regex). Anchor grok with `^`, and tag failures (`_grokparsefailure`) so you can count them. An unanchored regex on non-matching lines backtracks and can saturate the pipeline.
- Keep the raw line when parsing fails.
- Template mining (Drain and similar algorithms) turns "user 123 failed" into "user <*> failed" for clustering. Another route starts from the source code that prints the lines: see [static code analysis for log parsing at Palantir](https://medium.com/palantir/using-static-code-analysis-to-improve-log-parsing-18f0d1843965).

## Command-line log parsing

| Tool | Use |
|---|---|
| `grep` | Select lines. `-F` fixed string (fast), `-C 5` context, `-c` count, `-v` exclude |
| `cut` | Pick columns by a single delimiter |
| `sed` | Substitute or print a range |
| `awk` | Fields, conditions, sums; splits on runs of whitespace |
| `sort` | Order; `-n` numeric, `-k` key |
| `uniq` | Collapse **adjacent** duplicates, so sort first; `-c` counts |
| `jq` | JSON logs |
| `zgrep`, `rg` | Compressed files; fast recursive search |

```bash
# top error types in JSON logs
jq -r 'select(.level=="error") | .error_type' app.log | sort | uniq -c | sort -rn | head
# requests per minute from an access log with [04/Mar/2026:10:15:22 +0000] in field 4
awk '{print substr($4,2,17)}' access.log | sort | uniq -c
# p99 (nearest rank) of the last field
awk '{print $NF}' access.log | sort -n | awk '{a[NR]=$1} END{i=int(NR*0.99); if(i<NR*0.99)i++; print a[i]}'
# a time slice from a file whose first field is an ISO timestamp
awk '$1>="2026-03-04T10:10" && $1<"2026-03-04T10:20"' app.log
# tolerate malformed JSON lines
jq -R 'fromjson? | select(.status>=500)' app.log
```

Source correction: a widely copied example pipes `grep` into `cut -d" " -f 2` but prints it with typographic quotes. Shells do not treat curly quotes as quoting, so it fails when pasted. `cut` also counts every single space as a delimiter, so aligned columns shift; use `awk '{print $2}'`.

## The other meaning of log

Several articles filed under logging are about the **replicated append-only log** as a storage primitive, not diagnostic text: [The Log at LinkedIn](https://engineering.linkedin.com/distributed-systems/log-what-every-software-engineer-should-know-about-real-time-datas-unifying) (not found, December 2026), [DistributedLog at Twitter](https://blog.twitter.com/engineering/en_us/topics/infrastructure/2015/building-distributedlog-twitter-s-high-performance-replicated-log-servic.html), [BookKeeper at Yahoo](https://yahooeng.tumblr.com/post/109908973316/bookkeeper-yahoos-distributed-log-storage-is), [LogDevice at Facebook](https://code.facebook.com/posts/357056558062811/logdevice-a-distributed-data-store-for-logs/) and change capture with [DBLog at Netflix](https://medium.com/netflix-techblog/dblog-a-generic-change-data-capture-framework-69351fb9099b).

The core idea: an ordered, durable, offset-addressed sequence lets many readers replay the same history at their own pace. BookKeeper-style systems spread the log over storage nodes in segments with quorum writes, so capacity grows without moving whole partitions. This is what a telemetry buffer uses.

[LogDevice](https://code.facebook.com/posts/357056558062811/logdevice-a-distributed-data-store-for-logs/) (2017) goes further, because the writers have nowhere to park data and must always succeed. One small sequencer per log only hands out numbers; the two or three copies of each record may land on any node of a chosen set. A slow or dead node then does not block writes, and a tenfold spike on one log spreads out. A replacement sequencer starts a new epoch, so it can number records at once without reading what was stored. The price: readers must contact every node in the set, reorder and deduplicate, and record numbers have gaps. That suits tailing, not point reads. It carried Facebook's telemetry stream at over 1 TB/s peak, and repaired lost copies at 5-10 GB/s by using all nodes. The project is no longer active (recalled), so take the design, not the software.

For the design itself, including change capture, use `sd-messaging-events`.

## Retention, access and privacy

- Redact at the source with an allow-list of fields. Scrub again in the pipeline as a safety net for tokens, card numbers and `Authorization` headers.
- Logs hold personal data more often than people think: URLs, emails, IP addresses, error text with payloads. Deletion requests are very hard to meet in immutable chunks, so log a pseudonymous ID.
- Use different retention per class, for example: debug 3 days, application 14-30, security 1 year or as regulation requires.
- Audit logs: append-only, separate credentials, object lock, and no write access for the administrators they record.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Documents rejected with a mapping or parsing exception | Field type conflict | Fixed mapping, per-team data streams, dead-letter index |
| Elasticsearch master unstable, slow cluster state | Too many shards or fields | Rollover by size, `dynamic: false`, fewer indices |
| Indices turn read-only | Flood-stage disk watermark (95% by default) | Free or add space, shorten retention; alert at 80% |
| Loki query timeouts or "too many outstanding requests" | Wide time range without selective labels | Narrow labels, query splitting, more queriers |
| Loki rejects streams over the active stream limit | High-cardinality label | Remove it, use structured metadata |
| Logs stop from one node | Agent stuck, out of memory, or offsets corrupt | Alert on per-node log rate falling to zero |
| Logs arrive an hour late | Buffer backlog | Alert on consumer lag in seconds; scale consumers; shed DEBUG |
| App hangs | Synchronous log to full disk or blocked pipe | Async bounded appender, separate volume |
| Feedback loop | Agent logs its own errors and ships them | Exclude the agent's own output |

## What to monitor in the pipeline

Lines and bytes in and out at each stage, drops by reason, parse failures, end-to-end delay (now minus event time at p99), buffer age, rejected writes, disk fill and top ten producers by bytes. Send a canary log line every minute per cluster and alert if it is not searchable within the target delay.
