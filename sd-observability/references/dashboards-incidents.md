# Dashboards and incident response

## Dashboards

A dashboard answers a stated question for a stated reader. Build them in layers:

| Layer | Question | Content |
|---|---|---|
| 1. Overview | Are users all right? | SLO status, error budget, key journeys, business counters |
| 2. Service | Which part is unhealthy? | RED for the service and per dependency, deploy markers |
| 3. Resource | Which constraint? | USE per node, pod, pool, database |
| 4. Explore | Why? | Ad hoc queries, traces, logs. Not a saved dashboard |

Design rules:
- Top left is the verdict. Reading order follows importance.
- Use the same layout for every service, generated from a template. At 3 a.m. familiarity beats beauty.
- Show percentiles (p50, p95, p99) and rate. Use a heatmap for latency: it reveals two populations that a line merges.
- Draw the SLO threshold and last week's line, so "normal" is visible.
- Mark deploys, flag changes and incidents as annotations.
- Start rate axes at zero. Keep units and colours consistent (red only means bad), and do not rely on colour alone.
- Keep to about 10-15 panels. Link down to detail instead of adding more.
- Use `$__rate_interval`, bounded template variables, and recording rules for heavy panels. A 30-panel dashboard refreshed every 5 s by 40 people is 240 queries/s.
- Keep them in git (Grafana provisioning, Grafonnet, Terraform). Delete those with no views in 90 days.

Traps: zooming out widens the step, so averages shrink a spike while `max` keeps it but overstates its length. "No data" can render like zero, so make it visibly different.

Dashboards must open fast in an incident. Dropbox runs a service that finds the queries on service dashboards and keeps their results warm ([Vortex, 2019](https://dropbox.tech/infrastructure/monitoring-server-applications-with-vortex); design in `platform-design-cost.md`). Another view of application health, not opened: [Telltale at Netflix](https://netflixtechblog.com/telltale-netflix-application-monitoring-simplified-5c08bfa780ba).

## Incident lifecycle

Detect, declare, mitigate, resolve, learn.

- **Declare early.** A false declaration costs little. Declare when more than one team is needed, customers notice, or an hour passes without progress.
- **Severity by impact**, for example: SEV1 critical journey down for many users; SEV2 major degradation or one large customer; SEV3 minor or internal. Write the criteria in numbers and agree them beforehand.

| Role | Does | Does not |
|---|---|---|
| Incident commander | Holds the state, decides, delegates | Debug |
| Operations lead | Runs mitigation; only this group changes production | Talk to executives |
| Communications | Updates status page and stakeholders on a fixed rhythm | Speculate about cause |
| Scribe | Keeps the timeline with times and evidence | |

In a small team one person can hold several roles, but the commander and the person typing commands should differ as soon as there are two people. Hand over explicitly: "you are now commander", acknowledged.

Updates say what users see, what we are doing and when the next update comes. Give no cause until confirmed.

## Debugging playbook

**First: mitigate.**
1. Confirm user impact on the symptom metric and note the start time.
2. What changed near that time? Deploys, flags, config, schema, traffic, certificates, provider status.
3. If a change lines up, roll it back or turn the flag off *before* understanding it.
4. Otherwise choose a generic mitigation: shift traffic from the bad zone, scale out, shed load, turn off an expensive feature, restart one instance (after capturing a dump).

**Then narrow.**
5. Slice: region, version, tenant, endpoint, instance. A difference between slices is the strongest clue.
6. Follow the slowest dependency down with traces, comparing with normal ones.
7. In the culprit apply USE. Then logs and profiles for the exact cause.
8. State a hypothesis, predict what else must be true, check it. Change one thing at a time and write it down.

| Pattern | Think of |
|---|---|
| Errors on one version only | Bad deploy |
| One instance bad | Host fault, hot shard, stuck process |
| Latency up, traffic flat, CPU low | Waiting: pool, lock, downstream, DNS |
| Latency up, CPU at limit | Saturation, throttling, new hot path, retry storm |
| Load rises after errors begin | Retry amplification; shed load, cut retries |
| Exactly on the hour or minute | Cron, cache expiry, token refresh, compaction |
| Still down after the trigger is gone | Metastable failure: cold cache, backlog, retries. Cut load hard, then ramp |
| Slow growth over days | Memory or connection leak, table growth, disk |
| Everything everywhere at once | Shared control plane: DNS, config push, identity, certificates |

Retry amplification: three layers that each try 3 times turn one request into 27 at the bottom.

## Runbooks

Per page alert: what it means for users, how to confirm, dashboard and query links, mitigations in order with exact commands and expected output, when and whom to escalate to, last verified date. Test them in game days. A runbook that is only commands with no judgement should become automation.

## Automated remediation

Ladder: suggest, then one-click with approval, then automatic with limits, then a redesign so the fault heals itself.

Guard rails: cap actions per hour and share of the fleet touched, check overall health before and after, stop when several targets need it at once (it is probably systemic), log each action, and give a kill switch. An automatic restart hides leaks, so count restarts and open a ticket.

### Case: eBay's Unicorn

[Unicorn](https://www.ebayinc.com/stories/blogs/tech/unicorn-rheos-remediation-center/) (2018) repairs thousands of stateful machines, mainly Kafka, in eBay's streaming platform. It replaced scattered scripts that conflicted with each other. Every alert, manual request and scheduled check becomes one *event* record with a type, group, priority, time to live, retry count and log.

Rules worth copying:
- **One repair at a time per group**, where the group is the cluster. Different clusters run in parallel. A stateful cluster needs time to resync after each action.
- **Two rate limits**: a maximum of concurrent repairs, and a maximum per event type in a sliding window. Urgent events may exceed the first but never the one-per-group rule.
- **Every workflow has the same shape**: check that the problem still exists, fetch metadata, act, verify, record. A retry goes back to the first step.
- **Choose the safe action by state**: a broker with a failing disk is replaced only if its replicas are in sync. Otherwise the process is just restarted, to limit the damage until replacement is safe.

What production showed: 92% of events were *skipped* because the problem was already gone, 6% finished and 2% failed. Node-down alerts were 67% of events, and 95% of those were skipped. So the re-check is the most valuable step; without it most actions would have been needless reboots. Replacing a node failed 79% of the time, because it depends on the provisioning layer below. Urgent events started within 5 minutes and most took about 10 minutes to resolve.

When it does not transfer: with stateless services, let the orchestrator replace the instance.

### More patterns

- **Collect evidence before restarting.** LinkedIn's pipeline remediation takes thread dumps at intervals from a stuck job and saves logs before it considers a restart. It also excludes one bad dataset so the rest can go on ([2019](https://engineering.linkedin.com/blog/2019/an-inside-look-at-linkedins-data-pipeline-monitoring-system-)).
- **Make destructive operations staged.** Dropping a database through LinkedIn's [Nuage](https://engineering.linkedin.com/blog/2019/solving-manageability-challenges-with-nuage) (2019, managing 15+ infrastructure services) stops writes, pauses change streams, notifies consumers, revokes access, waits through a cooling-off period, and only then deletes. Someone who still needed the data finds out while it exists.
- **Show progress.** Users distrusted Dropbox's build automation until a page showed what it was doing ([Athena, 2019](https://dropbox.tech/infrastructure/athena-our-automated-build-health-management-system)).

## Learning from incidents

- Blameless: assume people acted sensibly on what they could see. Ask what made the action look right.
- Contents: impact in numbers, timeline (start, detected, declared, mitigated, resolved), contributing factors, what went well, where luck helped, actions.
- "Root cause" is usually several conditions. Ask separately why it happened, why it was not caught earlier, why it lasted so long and why it spread.
- Few actions, each with an owner and date, tracked with normal work. Prefer engineering changes over "be more careful" or another alert.
- Hold the review within about a week.

Measures: time to detect, time to mitigate and whether a customer found it first are useful per incident. Mean time to recover over a quarter is mostly noise, because durations are heavily skewed and counts small. Do not set targets on it.

Practice: game days, on-call shadowing before solo shifts, and a compensated rota with enough people (Google's guidance is about 8 for one site, or 6 at each of two sites).

## Failure modes

| Symptom | Fix |
|---|---|
| Twenty people in the call, no decisions | Name a commander; move observers to a read-only channel |
| Two fixes cancel each other | Only the operations group changes production |
| Chat, wiki or VPN is down in the incident | Second channel and offline contacts on separate infrastructure |
| Same incident returns | Actions not finished; review overdue ones with leadership |
| Dashboards unavailable under load | Separate capacity for alert queries, cached overview, status page hosted elsewhere |

## What to monitor

Incidents by severity and by trigger type, share found by customers first, time from impact to mitigation per incident, overdue postmortem actions, runbooks not verified in six months, and dashboard query load.
