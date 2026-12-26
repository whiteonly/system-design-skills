# Alerting

## Principles

- **Page on symptoms, investigate with causes.** Users feel errors, latency, staleness and wrong data. The causes that deserve a page are hard limits you can predict: disk, certificates, quotas, transaction ID wraparound.
- Each page needs an owner, a runbook link, a severity, and an action that software could not take.
- Keep the path from rule to pager simple enough for everyone on the team to explain. [Google's SRE chapter](https://www.oreilly.com/ideas/monitoring-distributed-systems) (2016) avoids systems that learn thresholds or infer causes. Its one exception is a plain rule for sudden changes in user request rate.
- Black-box checks prove that something is broken now. White-box metrics also show what is about to break, and failures that retries hide. One team's symptom (slow database reads) is the next team's cause, so record each call from both the caller's and the callee's side; otherwise a slow database and a slow network look the same.
- Budget people for it: that chapter reports one or two members of a 10-12 person SRE team working mainly on monitoring.
- Quality terms: **precision** (share of alerts that mattered), **recall** (share of incidents caught), **detection time** and **reset time** (how long it keeps firing after recovery).

## Burn-rate alerts

Choosing the SLO is in `sd-reliability`. Here is how to alert on it.

Burn rate = observed error ratio / allowed error ratio. At a burn rate of 1 the budget lasts exactly the SLO period. Budget spent = burn rate x window / period.

For a 30-day (720 h) window:

| Severity | Long window | Short window | Burn rate | Budget spent | Check |
|---|---|---|---|---|---|
| Page | 1 h | 5 m | 14.4 | 2% | 14.4 x 1/720 = 2% |
| Page | 6 h | 30 m | 6 | 5% | 6 x 6/720 = 5% |
| Ticket | 3 d | 6 h | 1 | 10% | 1 x 72/720 = 10% |

These are the values the [Google SRE Workbook](https://sre.google/workbook/alerting-on-slos/) recommends for 99.9%. For a 28-day window recompute: 2% in 1 h is 0.02 x 672 = 13.44.

Why two windows: the long one proves that the loss is significant; the short one (1/12 of the long) proves it is still happening, so the alert clears soon after recovery.

How fast: in a total outage at 99.9%, the error ratio is 1 and the 1 h average crosses 1.44% after 0.0144 x 60 min = 52 seconds, plus scrape and evaluation delay.

```yaml
groups:
  - name: checkout-slo
    rules:
      - record: slo:checkout_errors:ratio_rate5m
        expr: |
          sum(rate(http_requests_total{service="checkout",code=~"5.."}[5m]))
          / sum(rate(http_requests_total{service="checkout"}[5m]))
      # same for 30m, 1h, 6h, 3d
      - alert: CheckoutBudgetBurnFast
        expr: |
          (slo:checkout_errors:ratio_rate1h > 14.4*0.001 and slo:checkout_errors:ratio_rate5m > 14.4*0.001)
          or
          (slo:checkout_errors:ratio_rate6h > 6*0.001 and slo:checkout_errors:ratio_rate30m > 6*0.001)
        labels: {severity: page, team: payments}
        annotations:
          summary: "Checkout is failing for users: {{ $value | humanizePercentage }} errors"
          runbook: https://runbooks.example.com/checkout-errors
      - alert: CheckoutBudgetBurnSlow
        expr: slo:checkout_errors:ratio_rate3d > 0.001 and slo:checkout_errors:ratio_rate6h > 0.001
        labels: {severity: ticket, team: payments}
      - alert: CheckoutNoTraffic
        expr: |
          sum(rate(http_requests_total{service="checkout"}[5m])) < 1
          or absent(http_requests_total{service="checkout"})
        for: 5m
        labels: {severity: page, team: payments}
```

For latency, count slow requests as errors: 1 minus the ratio of the `le="0.3"` bucket to the count. Do not average window ratios to get longer ones: sum good and total counts separately, then divide. Tools such as Sloth and Pyrra generate these rules.

**Is `for:` needed?** The windows already do most of its job, and the SRE Workbook advises against it because it delays detection. The exception is a service that has just started to receive traffic: every window then holds only the first minutes, so a small cold-cache error burst trips all the rules together. Either require a minimum request count or add a short `for:`.

**Case: [SoundCloud's SLO alerts](https://developers.soundcloud.com/blog/alerting-on-slos)** (undated page, about 2019 from its HAProxy remarks). Four rules per backend:

| Severity | Long / short window | Burn rate | `for:` | Budget spent |
|---|---|---|---|---|
| Page | 1 h / 5 m | 14.4 | 2 m | 2% |
| Page | 6 h / 30 m | 6 | 15 m | 5% |
| Ticket | 1 d / 2 h | 3 | 1 h | 10% |
| Ticket | 3 d / 6 h | 1 | 1 h | 10% |

- *Where they measure*: the 5xx share per backend at the edge proxy. One exporter covers every service, instrumented or not, with real traffic. It misses requests that never reach the proxy and wrong answers sent with status 200.
- *Different targets, one rule set*: each backend's allowed error percentage is itself a recording rule, and the alert compares `on (backend)`. Changing a target does not touch the alert.
- *Routing*: every metric carries a `system` label. A registry of who owns which system generates the Alertmanager routes.
- *Outside probes do not page there*. They are too few to see a low error rate quickly and cover one journey. They score the monthly and quarterly availability goals, and serve as a check on whether the internal alerts caught each event.
- Source correction: the worked example says the 0.6% threshold applies to the last "6d". The table and the arithmetic say 6 hours.

**Limits of the method**
- *Low traffic*: 10 requests an hour is 7,200 a month, so 99.9% allows 7.2 failures. One failure in an hour is a 10% error ratio, a burn rate of 100, and it pages. Use synthetic traffic, group related services, require a minimum request count, lower the target or lengthen the window.
- *Low targets*: the maximum possible burn rate is 1/(1 - SLO). At 99% it is 100, at 90% only 10, so a 14.4 threshold can never fire there. Choose lower thresholds.
- *Partial outages*: a single failing tenant or region may be 0.5% of traffic. Slice the important dimensions.
- *Zero traffic*: the ratio is undefined. Hence the third rule above.
- *Very high targets*: at 99.99% over 30 days the total budget is 4.3 minutes. A human cannot respond inside it; you need automatic mitigation.

## Routing with Alertmanager

```yaml
route:
  receiver: default-ticket
  group_by: [alertname, cluster, service]
  group_wait: 30s        # collect related alerts before the first notice
  group_interval: 5m     # before sending changes to the group
  repeat_interval: 4h
  routes:
    - matchers: ['alertname="Watchdog"']
      receiver: heartbeat
      group_wait: 0s
      group_interval: 1m
      repeat_interval: 1m
    - matchers: ['severity="page"']
      receiver: pager
      routes:
        - matchers: ['team="payments"']
          receiver: pager-payments
inhibit_rules:
  - source_matchers: ['alertname="ClusterDown"']
    target_matchers: ['severity="page"', 'alertname!="ClusterDown"']
    equal: [cluster]
```

- **Grouping** turns 300 pod alerts into one. **Inhibition** hides consequences while a cause is firing. **Silences** are for planned work and must expire. Keep inhibition to a few stable facts, such as "this data centre is drained". Google reports little success with deep dependency rules ("database slow, so mute the website"), because the infrastructure changes faster than the rules ([2016](https://www.oreilly.com/ideas/monitoring-distributed-systems)).
- HA: run three Alertmanagers that gossip, and point *every* Prometheus at *all* of them. Do not load-balance them. In a partition you get duplicates, which is the right way to fail.
- **Heartbeat (dead man's switch)**: an alert that always fires (`vector(1)`) to an outside service that pages when it *stops*. Unlike internal checks, it covers the whole path.
- Route by ownership metadata in a service catalogue, not by hand-kept lists.

## Alert fatigue

People stop reading alerts that rarely matter. Google's SRE guidance is at most about two incidents per 12-hour shift, because each needs follow-up work. Track these weekly:

| Measure | Act when |
|---|---|
| Incidents per shift | More than about 2 |
| Share of pages leading to action | Under 50% |
| Auto-resolved before anyone looked | Over 20% |
| Top alert's share of the total | One rule over 25%: fix it first |
| Night pages per person | Any steady upward trend |

The thresholds other than the first are working suggestions; tune them.

Fixing a noisy alert, in order: delete it; make it a ticket; replace it with a symptom alert; widen the window or add `for` and hysteresis; group or inhibit; automate the response; repair the underlying fault. Raising the threshold until it goes quiet hides the problem.

Review every page weekly with the on-call engineer: was it real, urgent, actionable? New alerts should run in shadow (ticket or channel only) for a week or two and be backtested against history.

**Small-team case: [HackerEarth](http://engineering.hackerearth.com/2017/03/21/monitoring-and-alert-system-using-graphite-and-cabot/) (2017).** Cron scripts and CloudWatch emails stopped being enough, so they joined ready-made parts: collectd, a relay written in Go, InfluxDB, Grafana, and Cabot for checks. The useful part is what Cabot ties together: each service has its checks, its default people, recovery instructions on the check itself, and an on-call rota read from a shared calendar, with phone calls as well as chat. Scale was hundreds of metrics a minute after two months of use, so it says little about large systems, and the tools are dated. One trap still applies: the relay silently dropped any metric whose prefix matched no route.

Not opened: [alerting framework at Airbnb](https://medium.com/airbnb-engineering/alerting-framework-at-airbnb-35ba48df894f).

## Alerts as code

Keep rules in version control with review, unit tests and an owner label. Lint in CI: every page has a runbook, a team and a valid expression. Generate the standard set (RED, saturation, certificate expiry) from service metadata.

```yaml
# promtool test rules tests.yaml
rule_files: [checkout-slo.yaml]
evaluation_interval: 1m
tests:
  - interval: 1m
    input_series:
      - {series: 'http_requests_total{service="checkout",code="500"}', values: '0+5x120'}
      - {series: 'http_requests_total{service="checkout",code="200"}', values: '0+95x120'}
    promql_expr_test:
      - expr: count(ALERTS{alertname="CheckoutBudgetBurnFast", alertstate="firing"})
        eval_time: 90m
        exp_samples: [{labels: '{}', value: 1}]
```

A 5% error rate is a burn rate of 50, so it must fire. Add a second case at 0.05% errors that must stay silent.

## Security, data and business alerts

- **Business metrics**: orders per minute against the same time last week catches a broken button that returns 200. Give each business function an entry with a priority and named stakeholders, so an alarm arrives with its impact attached. Alibaba did this in a configuration database and reports alarm accuracy rising from 20% to 80% with time-series methods ([2018](https://www.usenix.org/conference/srecon18asia/presentation/xinchi); only the talk abstract was available, and it does not define accuracy).
- **Product alerts to customers** (price, news) are a different system: standing queries matched against a stream, with fan-out. Bloomberg built its news alerts on open-source search technology ([2018 talk](https://www.infoq.com/presentations/news-alerting-bloomberg), abstract only). Design: `sd-messaging-events`.

### Ask the person involved

Security alerts are many, and the context sits with the employee: was that `sudo` yours? [Slack](https://slack.engineering/distributed-security-alerting-c89414c992d6) (2016) sends the question to them at once through a chat bot:

1. A rule fires and the bot messages the person who triggered it.
2. They acknowledge, then confirm with a push to a second factor. The push is what makes it safe: someone holding the stolen chat account cannot answer it.
3. "Not me", or no answer within a few minutes, goes to the security team. Some actions go there whatever the answer.

[Dropbox's Securitybot](https://dropbox.tech/security/meet-securitybot-open-sourcing-automated-security-at-scale) (2017) copied the idea and added a snooze, so the same action in the same context does not ask again for a while. It also stores answers beside the alert, for hourly or daily review. Neither gives a measured reduction.

Limits: a snooze is a window for an attacker already in that session, so keep it short and tied to host and command. It fails against a malicious insider and against people who approve every push. Detection design: `sd-security-identity`.

### Data pipelines

Alert on freshness and completeness at the *consumer's* table, not on task failures that a retry repairs.

**Case: [LinkedIn's Kafka to Hadoop ingestion](https://engineering.linkedin.com/blog/2019/an-inside-look-at-linkedins-data-pipeline-monitoring-system-) (2019).** After a migration the jobs re-read days of old data. Every run was green, yet the ingestion position had stopped moving. Analysts asking for their data revealed it 1.5 days later, and catching up took almost two weeks. They then measured three things per dataset:

| Measure | How |
|---|---|
| Lag | For each ingestion hour, which production hours the records came from. Healthy: mostly the newest hour. Several old hours in one column means falling behind |
| Loss | Records available at the source against records written, per task, linked to that task's log |
| Availability | "Is hour H complete?", answered by two methods |

The fast method compares counts from a message audit and can pass an hour about 15 minutes after it ends. But the audit counts at least once, so duplicates make the source look larger than it is, and device-set timestamps put records in the wrong hour. The slow method waits about three hours and passes only if hour H is under 10% of current ingestion, lag is healthy, the last file landed in time and no task lost data. Use the fast one to publish early and the slow one to settle disputes.

Batch symptoms need correlation before they page: "no new work units" is a hang only if files have also stopped being published.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Outage with no page | Missing series, failing rule, silence left on, pager integration broken | `absent`, rule-failure alert, expiring silences, end-to-end test page |
| Alert storm | One shared dependency | Group by dependency, inhibit, one incident |
| Flapping | Threshold near normal, short window | Longer window, `keep_firing_for`, burn rate |
| Fires long after recovery | Long window only | Add the short window |
| Page reaches the wrong team | Stale ownership | Catalogue-driven routing, fallback receiver |
| Duplicate pages | Alertmanager peers not connected | Check `alertmanager_cluster_members` |

## What to monitor

`alertmanager_notifications_failed_total`, delay from condition to phone, acknowledgement time, count and age of silences, and rule evaluation failures.
