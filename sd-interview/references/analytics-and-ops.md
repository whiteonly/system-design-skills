# Analytics and operations platforms

Designs: web analytics (Google Analytics), anomaly detection and paging (PagerDuty), experiment platform, cloud provider (AWS).

## Design a web analytics service like Google Analytics

**Scope.** A script on customers' pages sends events; customers see visitors, page views, sources and funnels; a live view and historical reports. Quality: the script must never slow the customer's page; collection 99.99%; reports a few minutes old; live view under 10 s.

**Estimates.** 10M sites, 100 billion events a day: 1.16M/s, peak 3M/s. At 500 B: 50 TB a day raw, about 7 TB compressed as columns (7x assumed). Reports: 1M customers x 10 queries a day = 116/s. So: enormous write rate, few reads, each scanning a lot.

**Data model.**

```
raw events (object storage, columnar): site_id, ts, client_id, session_id, url, referrer, country, device, props
rollup_hourly(site_id, hour, dimension, value, views, sessions, users_hll)
sites(site_id, owner, timezone, retention, sampling)
```

**API.** `POST /collect` (batched, answers 204 at once), `POST /v1/reports {site_id, metrics[], dimensions[], filters, range}`, `GET /v1/realtime?site_id=`.

**High-level design.**

```
browser -> edge collectors (validate, stamp, buffer) -> log partitioned by site_id + salt
   -> stream job: enrich, bots, sessions -> rollups (OLAP store) + live counters
   -> raw files -> batch recompute
report API -> planner -> rollup if it covers the query, else raw scan (sampled)
```

**Deep dives.**

- *Collection.* Acknowledge after the local log write, not after processing. The client uses `sendBeacon` so that events survive page close, and adds an event ID for dedupe.
- *Unique visitors.* Uniques do not add up across hours or pages. Store a HyperLogLog sketch per rollup row and merge: 12 KB at 14-bit precision gives about 0.8% error (1.04 / sqrt(16,384)). Offer exact counts from raw data for small ranges.
- *Sessions.* A session ends after 30 min idle. In a stream processor this is a session window by client; late events can join two sessions, so emit corrections or finalise after a delay.
- *Rollups.* You cannot precompute all combinations: 10 dimensions have 2^10 = 1,024 groupings. Precompute the common ones and scan columns for the rest.
- *Skew.* One giant site can exceed a partition: salt its key over N partitions and combine in a second step.
- *Many tenants.* Sort data by site, so a query reads only its own blocks; quota per tenant.

**Bottlenecks and failures.** Consumer lag (collectors keep accepting; reports show "data until 10:42"), expensive queries (limits, sampling with stated confidence), a bug in enrichment (replay raw data, replace whole hours idempotently). **Follow-ups.** Consent and deletion by client ID, funnels (ordered step matching per client), attribution, ad-blocker loss, export. Depth in `sd-search-geo-bigdata`.

## Design an anomaly detection and paging system like PagerDuty

**Scope.** Ingest metrics and alerts, detect abnormal behaviour, group into incidents, page the right person, escalate until somebody acknowledges. Quality: page within 60 s of the problem; the system must work *when the customer's infrastructure, and part of ours, does not*.

**Estimates.** 10M time series each 10 s: 1M points/s; at 1.5 B compressed each: 130 GB a day. Alerts: 20,000 customers x 100 a day = 2M, only 23/s, but an outage of a big cloud region can bring 1,000x in a minute. Notifications: size for 10,000/s.

**Data model.** `series(metric, labels) -> points`; `rules(id, query, detector, for_duration, severity)`; `alerts(dedupe_key, rule_id, status, first_seen, last_seen, count)`; `incidents(id, service_id, state, assignee)`; `schedules`, `escalation_policies(steps[{targets, delay}])`; `notifications(incident_id, step, channel, state)`.

**API.** `POST /v1/events {routing_key, dedupe_key, action: trigger | acknowledge | resolve}`, `POST /v1/incidents/{id}/ack`.

**High-level design.**

```
agents -> ingest -> time-series store -> detectors -> events \
third-party tools --------------------------------> events -> dedupe -> group -> incident -> escalation engine -> phone, SMS, push
```

**Deep dives.**

- *Detectors.* In order of preference: a fixed limit on a symptom users feel; burn rate of the error budget; then statistics. For seasonal series compare with the same hour in past weeks, using median and median absolute deviation: robust z = 0.6745 x (x - median) / MAD, alert above about 3.5. Mean and standard deviation are dragged by the outliers you want to find.
- *False alarm arithmetic.* 10M series checked each minute with a false-positive rate of 10^-6 still gives 10 false alarms a minute. So require persistence ("for 5 min"), alert on aggregates, and never page on raw anomalies of single series.
- *Missing data* is a signal. Use a dead-man's switch: a heartbeat rule that fires when the source goes quiet.
- *Grouping.* By dedupe key, then service, time and topology. A database failure should be one incident, not 400.
- *Escalation engine.* Durable timers: a row `(due_at, incident, step)` claimed by workers with a lease. Conditional update `WHERE state='TRIGGERED'` makes sure an acknowledged incident does not page the next person.
- *Independence.* Run in several regions, preferably clouds; two or more telephone and SMS providers with failover; do not depend on the customers' network or on your own monitored platform. Test real delivery with synthetic incidents all the time.

**Bottlenecks and failures.** Alert storm (limits per service, summarised pages), provider delay (switch when no receipt arrives in 30 s), schedule errors around daylight saving. Watch: event-to-page latency, unacknowledged incidents, pages per person per week. **Follow-ups.** Suggested root cause, maintenance windows, status pages, incident reviews. More in `sd-observability`.

## Design an experiment platform

**Scope.** Define A/B tests, assign users consistently, log exposure, compute results that can be trusted; hundreds of tests at the same time. Quality: assignment under 1 ms and with no network call; the same user always sees the same variant; results daily.

**Estimates.** 100M daily users in 50 active tests each: 5 billion exposures a day if logged once per user, test and day: 58k/s. At 100 B: 500 GB a day. Configuration: 1,000 tests x 2 KB = 2 MB, so each server and client can hold it all.

**Data model.**

```
experiments(id, layer, salt, unit, start, end, targeting, variants[{name, weight, params}], metrics[], state)
exposures(experiment_id, unit_id, variant, ts, context)
metric_definitions(id, sql, type, direction, guardrail);   results(experiment_id, metric_id, date, effect, ci, p)
```

**API.** Library call `getParam("checkout.button", user)`; management `POST /v1/experiments`; `GET /v1/experiments/{id}/results`. Code reads *parameters*, not test names, so a winner needs no code change.

**High-level design.** Four parts: a UI and store for definitions; delivery of configuration to servers and clients, with assignment in the library; instrumentation of exposures and outcomes; an analysis pipeline.

```python
import hashlib

def bucket(salt: str, unit_id: str, buckets: int = 10_000) -> int:
    digest = hashlib.sha256(f"{salt}:{unit_id}".encode()).digest()
    return int.from_bytes(digest[:8], "big") % buckets

def assign(exp, unit_id):
    b, upper = bucket(exp["salt"], unit_id), 0
    for name, weight in exp["variants"]:          # weights in basis points, sum <= 10,000
        upper += weight
        if b < upper:
            return name
    return None                                   # not in the test
```

**Deep dives.**

- *Independence.* A salt per test makes assignments independent, so tests overlap safely. Tests that would conflict (same button) share a *layer* with one salt and take disjoint bucket ranges.
- *Ramping.* Go 1% to 50% by widening ranges, never by re-hashing, or users switch variant. Analyse periods with one fixed split; mixing splits can reverse the result (Simpson's paradox).
- *Exposure logging.* Log when the user *meets* the difference, not when assigned; including users who never saw it hides the effect.
- *Sample size.* For 80% power at 5% significance: about 16 x variance / delta^2 per group. A 5% conversion with a 5% relative lift: variance 0.0475, delta 0.0025, so 16 x 0.0475 / 0.00000625 = 121,600 users per group.
- *Trust checks.* Sample-ratio mismatch: a chi-squared test that a 50/50 split is really 50/50; if p < 0.001 discard the result and find the bug. Run A/A tests: about 5% should be "significant".
- *Peeking.* Checking daily and stopping at p < 0.05 inflates false positives several times over. Fix the horizon, or use sequential tests.
- *Variance reduction.* CUPED subtracts the part predicted by pre-experiment behaviour, and often saves a large share of the sample.
- *Interference.* In marketplaces and social networks users affect each other; randomise by city, cluster or time slot.

**Bottlenecks and failures.** Configuration service down (use the last copy, then defaults), exposure loss, metric joins (partition both sides by user). Automatic stop when a guardrail such as crash rate worsens. **Follow-ups.** Bandits, long-term holdouts, heterogeneous effects. Book: *Trustworthy Online Controlled Experiments*.

## Design a cloud provider like Amazon Web Services

Far too large, so narrow it at once: "I'll design the compute service, with the identity, metering and region structure that every service shares." Object storage is in `infrastructure.md`.

**Scope.** Customers create virtual machines by API; isolation between tenants; quotas and billing; regions and zones. Quality: running machines are unaffected by a control-plane outage; API 99.95%; launch in under a minute.

**Estimates.** One region: 3 zones x 100,000 hosts x 20 machines = 6M machines. Host heartbeats each 10 s: 30k/s. API: 5,000 calls/s, mostly describe calls. Metering: 6M machines x 1 record a minute = 100k/s, 8.6 billion a day.

**Data model.** `instances(id, account_id, type, image, desired_state, actual_state, host_id, version)`, `hosts(id, zone, rack, capacity, allocated, health)`, `usage(account, resource, start, end, quantity, record_id)`, `policies(principal, action, resource, effect)`.

**API.** `RunInstances(client_token, type, count, subnet)`, `DescribeInstances(filter, page_token)`, `TerminateInstances(ids)`. Asynchronous: returns `pending`; `client_token` is the idempotency key.

**High-level design.**

```
API front (sign-in, policy, quota, throttle) -> instance service: write the desired state
   -> scheduler picks a host -> host agent pulls desired state, starts a micro-VM, reports actual state
   -> network controller programs the virtual network;  volume service attaches disks
metering -> log -> rating -> invoice
```

**Deep dives.**

- *Control and data plane.* Machines, networks and disks keep working with the control plane off. Recovery must not need control-plane actions (*static stability*): keep spare capacity already running in the other zones.
- *Reconcile.* Agents compare desired with actual state and correct the difference, so a lost message only delays.
- *Placement.* Filter hosts that fit, score (pack tightly, spread one customer over racks), then reserve by compare-and-set on the host's version. Optimistic schedulers run in parallel and retry conflicts. Avoid stranded capacity: a host with free CPU and no memory.
- *Isolation.* Hardware virtualisation, a virtual network per customer by encapsulation, dedicated I/O cards, limits on CPU, disk and network against noisy neighbours.
- *Cells.* Split a region's service into independent copies, each serving a subset of accounts. A bad deployment or poison request then hits one cell. Deploy cell by cell, zone by zone, region by region. Sizing, routing and tenant moves: `sd-architecture-microservices`, `cells.md`.
- *Identity.* Every call is signed; policies are evaluated locally from cached copies; explicit deny wins.
- *Billing.* Usage records carry an ID, are delivered at least once, and are deduplicated before rating. Late records go to the next invoice.

**Bottlenecks and failures.** Zone loss sends every customer's launch request to the others at once (reserved capacity, throttling, priority), describe-call storms (cached read models, token buckets per account), a corrupt configuration push. **Follow-ups.** Spot capacity (reclaim with a short notice), live migration, functions (pool of warm micro-VMs), a new region. More in `sd-cloud-devops`.
