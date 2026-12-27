# Chaos engineering

## What it is

Controlled experiments that show whether a system withstands turbulent conditions, before those arrive by themselves. Not random breakage: an experiment has a hypothesis, a control, a limit and an end. If you already know it will fail, fix it first and skip the experiment.

Chaos engineering finds unknown interactions in the real system: wrong timeouts, fallbacks nobody ran, alerts that do not fire, runbooks out of date. Fault injection in tests checks known expectations; game days exercise people. Use all three.

## The method

1. **Steady state** as a business or user metric: orders per minute, streams started, SLI. Not CPU.
2. **Hypothesis**: "If one of three cache nodes stops, checkout success stays above 99.9% and p99 below 800 ms, and the cache alert fires within 2 min."
3. **Inject a realistic event**, ranked by likelihood × impact. Past incidents are the best list.
4. **Compare** an experiment group with a control group of equal size at the same time, not with yesterday.
5. **Stop** automatically on breach; roll back in seconds.
6. **Learn**: fix, then keep the experiment as an automated regression.

In the end run in production, since staging lacks its traffic, data and configuration. But earn that: staging, then one production host, then 1% of traffic, then a zone.

Prerequisites: SLIs that people trust, a stop button, someone on call who knows, spare error budget, owner agreement, no concurrent incident or freeze. Without observability you are merely causing outages.

## Experiment sheet

```yaml
name: pricing-latency
hypothesis: 400 ms extra on pricing makes product pages use cached prices; page success >= 99.9%
steady_state: product_page_success_rate, p99, cached_price_ratio
scope: 1% of users by hash, region eu-west, internal users excluded
fault: +400 ms on calls to pricing, 10 minutes
abort: success < 99.5% for 1 min, or any payment alert
control: another 1% of users by hash, no fault
rollback: flag chaos.pricing=off (tested today, < 5 s)
owner: pricing team; observers: checkout on-call
result:
follow_ups:
```

**Sample size.** To notice success falling from 99.9% to 99.5% you need enough events. At 1,000 per group the expected failures are 1 against 5, which noise can imitate. At 20,000 it is 20 against 100, which is clear. For 1% of traffic at 500 rps (5 rps), 20,000 takes 67 minutes, so widen the scope or lengthen the run.

## Fault catalogue

| Layer | Fault | Tends to reveal |
|---|---|---|
| Process | kill, pause (SIGSTOP), OOM | missing graceful shutdown; leases without fencing (pause!) |
| Host | reboot, CPU or memory pressure, full disk | logs filling disk, noisy neighbours |
| Network | latency, loss, partition, one-way partition, DNS failure | infinite timeouts; split brain |
| Dependency | errors, slowness, wrong content, throttling | broken fallback, retry storms |
| Zone or region | block or drain | hidden cross-zone dependencies, capacity |
| Time | clock skew, expired certificate | token validation, TTL logic |
| Data | cache flush, replica lag, poison message | cold start, stale reads, consumer crash loops |
| Load | spike, plus a fault at the same time | metastability |
| People | key person unavailable, wiki down | runbook gaps |

**Start with latency, not kills.** Dead things are detected; slow ones hold threads. Added latency on one dependency is usually the most productive first experiment. After each one, look at whether the system *returned* without help once the fault was gone.

## Tools

| Tool | Level |
|---|---|
| Chaos Mesh, LitmusChaos | Kubernetes, declarative |
| AWS Fault Injection Service, Azure Chaos Studio | cloud resources, with stop conditions |
| Gremlin | commercial, many layers |
| Toxiproxy | TCP proxy for integration tests |
| Istio/Envoy fault filter | HTTP delay and abort by header or percentage |
| `tc netem`, `iptables` | raw Linux |

```yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata: { name: pricing-delay, namespace: chaos }
spec:
  action: delay
  mode: fixed-percent
  value: "10"
  selector: { namespaces: [shop], labelSelectors: { app: pricing } }
  delay: { latency: 400ms, jitter: 50ms }
  duration: 10m
```

```bash
# Affects ALL egress on eth0, including your ssh session. Schedule the removal first.
( sleep 600; tc qdisc del dev eth0 root ) &
tc qdisc add dev eth0 root netem delay 400ms 50ms loss 1%
```

Request-level injection (mark a request at the edge, act on the mark in the service) gives the finest scope: only a test user is hurt. It needs context propagation throughout.

### Case: Netflix Chaos Monkey

[Netflix, as retold in 2024](https://newsletter.systemdesign.one/p/chaos-engineering). After the move from a monolith to microservices, weak components showed up only when they had already hurt users. So they began to break things on purpose, in office hours, in production.
- *Injector*: Chaos Monkey asks the continuous delivery platform which servers exist and terminates some through the same platform. Reusing the deploy system gives you an inventory, permissions and a record without a second agent.
- *The loop ends in automation*: hypothesis, small test, measured impact, then an **automated** repair, and the same test again to prove the repair works. A finding closed with a runbook page is only half closed.
- *Safety*: change one variable at a time, keep a worst-case plan, and hold the rollback behind a feature flag.
- *Other uses*: checking that backups restore, and learning capacity limits from how the system reacts to extra traffic.

It does not transfer to a service with one instance or no automatic replacement: there the result is known in advance.

Source correction: the article gives 99.9% as the availability achieved and also "a few minutes" of downtime a year. These do not agree. 99.9% allows 8.77 h a year; about five minutes a year is 99.999%. Quote neither as Netflix's figure.

### Case: LinkedIn Waterbear

[LinkedIn, 2017](https://engineering.linkedin.com/blog/2017/11/resilience-engineering-at-linkedin-with-project-waterbear), over 500 million members, a home page that depended on more than 550 endpoints.
- *Requests*: a filter in the shared RPC client injects errors, delays or timeouts. Targeting reuses the A/B test system, so a fault can hit one employee's account in production; a browser extension does it for a single page view. If you have feature flags and a common client library, you have most of this already.
- *Hosts*: a second tool causes network, disk, CPU and memory failures on machines, with racks and data centres planned next.
- *Degrading on purpose*: name the core flows, then remove core dependencies one by one. Each removal is paid for in time (call another data centre), complexity (a cache or second source) or features (leave it out).

### Case: Twilio, a drill every four hours

[Twilio's Ratequeue (2017)](https://www.twilio.com/blog/2017/11/chaos-engineering-ratequeue-ha.html) holds outbound messages on sharded Redis pairs. Manual failover took at least 20 minutes. Now the replica checks its primary every 10 s; three failures raise an event, and automation promotes the replica and boots a new one: about 30 s to detect and just over a minute in all. To keep that true, a job in staging kills a primary every 4 hours, after first checking that at least two shards are healthy. They rejected Redis Sentinel because a demoted primary is wiped on rejoining, and its undelivered messages were still needed. A single observer cannot tell a dead primary from a cut link; they accept that, since a primary taken out of the balancer hands its queue to healthy shards. Where double processing hurts, add a quorum and fencing instead. And a drill in staging does not prove production, though their first real failover there also took just over a minute.

## Game days

Half a day, quarterly. Choose a scenario from a real or neighbouring incident; assign a game master (injects, can stop), responders (know only that a game is on), and a scribe. Measure time to detect, identify and mitigate. Ask at the end: what did we see last that we should have seen first? Limit follow-ups to a few with owners.

## Maturity

| Stage | Signs |
|---|---|
| 1 | manual kills in staging |
| 2 | game days; latency faults; abort conditions |
| 3 | production, scoped by user percentage, control group |
| 4 | scheduled automatically, and in the deploy pipeline |
| 5 | regular zone or region evacuation, nobody remarks on it |

Order of experiments for a team starting today: one instance killed; a dependency slowed; a dependency down; cache flushed; database failover; zone lost; load doubled with a dependency slow; region evacuated.

## When it goes wrong

| Problem | Avoid by |
|---|---|
| Experiment caused an outage | smaller scope, automatic abort tested beforehand |
| Injector failed and the fault stayed | time-limited faults with a dead-man's switch on the target |
| Findings never fixed | no new experiments until the old ones close |
| Same easy test forever | pick from the incident log |
| Teams feel attacked | they own the hypothesis and press the button |
| Regulated data touched | exclude tenants by contract; written approval |

## Going deeper

Three SREcon talks, known here only from their abstracts: [Principles of Chaos Engineering](https://www.usenix.org/conference/srecon17americas/program/presentation/rosenthal) (Netflix, 2017: judge by a business metric whether the system works, not how), [Breaking Things on Purpose](https://www.usenix.org/conference/srecon17americas/program/presentation/andrus) (Gremlin, 2017: regular failure exercises), and [Finding the Order in Chaos](https://www.usenix.org/conference/srecon16/program/presentation/lueder) (Google, 2016: thousands of postmortems stored as structured data). The last is worth copying at any size: record trigger, sustaining cause, detection and fix as fields, and the next experiment picks itself.

Open problem: choosing which combinations of faults to try. Lineage-driven fault injection (Alvaro et al., 2015) works backwards from a good outcome to the faults that could have prevented it.

## What to monitor

Share of tier-1 dependencies tested in the last quarter; hypotheses disproved (zero for months means they are too easy); time to abort; open findings by age; incidents whose fault class had never been exercised.
