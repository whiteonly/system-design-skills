---
name: sd-reliability
description: "Design for failure: SLOs and error budgets, redundancy, failover, timeouts, retries, circuit breakers, load shedding, rate limiting, idempotency, disaster recovery, multi-region, chaos and Jepsen/TLA+ testing. Use for requests such as: what if this server dies, one slow service took everything down, it will not recover after a spike, customers were charged twice, how many nines, throttle API abuse, survive a region outage. For dashboards and alert rules use sd-observability; load balancers, sd-traffic-management; replication setup, sd-data-scaling."
---

# Reliability

Everything fails, most often partially and slowly. The job is to decide which failures users may notice, for how long, and to spend only that much. Slowness, overload and change cause more outages than dead machines, so check those first.

## How to work a problem here

**Designing or reviewing**

1. **Get the target.** Which user journey, what success rate, how much downtime and data loss is acceptable, what does an hour cost? If the user has no number, propose one and say what it implies (99.9% = 43.2 min per 30 days; 99.99% = 4.32 min, so no human in the recovery path).
2. **Trace one request** through every dependency, including DNS, auth, config, certificates. Mark each hard (the request fails without it) or soft. Multiply the hard ones: that is the ceiling. Move dependencies from hard to soft before making them stronger.
3. **For each dependency ask**: what if it is down, *slow*, or wrong? Slow matters most, since it holds resources.
4. **Bound everything**: time (deadlines), concurrency (limits), queues (length), retries (budget), work per tenant (rate limits). An unbounded thing is the next incident.
5. **Look for loops** in which failure creates more load: retries, cache loss, health checks, automation. These decide whether a blip becomes an hour.
6. **Limit the blast radius**: zones, cells, staged rollout. Ask what share of users one bad deploy reaches.
7. **Plan for the data**: backups in another account, tested restore, RTO/RPO per tier.
8. **Prove it**: name the test or drill for each claim. An untested failover is a guess.

**In a live incident**

Mitigate before explaining. Roll back the latest change, shed or divert load, switch off optional features, then diagnose. If the trigger is gone and it stays down, treat it as metastable and open `references/cascading-and-metastable-failure.md`. Do not raise timeouts, queues or retries under overload. Advise in the order of what can be done in the next minutes; anything that drops traffic or data is the user's decision.

**Present results** as failure, detection, what users see, recovery, residual risk. State assumptions and arithmetic.

## Decision guide

### Which protection for which problem

| Problem | First | Then |
|---|---|---|
| Slow dependency exhausts threads | timeout + concurrency limit | breaker, fallback |
| Brief errors | 1-2 retries, full jitter, budget | hedging for reads |
| Dependency down for minutes | breaker + fallback | queue the work |
| One client too heavy | rate limit by account | concurrency limit, cells |
| Total demand over capacity | shed by priority | degrade, then scale |
| Producer faster than consumer | bounded queue, back pressure | scale consumer, drop oldest |
| Duplicate effects | unique constraint or idempotency key | reconciliation |
| Node loss | N+1 across 3 zones | static stability |
| Primary database loss | replica, quorum decision, fencing | proxy for quick redirect |
| Bad data or deletion | point-in-time backup | delayed replica |
| Region loss | see the DR table | drills |

### Availability target to architecture

| Target | Usually enough | Flips when |
|---|---|---|
| 99.5% | single node, backups, alerts | restore takes longer than the budget |
| 99.9% | 2+ nodes over zones, managed database failover | a hard dependency is under 99.9% |
| 99.95-99.99% | 3 zones at ≤66% use, automatic failover, canary deploys, shedding | deploys cause most downtime: fix delivery before adding hardware |
| 99.999% | multi-region active, cells, few hard dependencies | the users' own network is worse: do not buy it |

### Rate limit algorithm

| Need | Choose |
|---|---|
| Public API, allow bursts, variable cost | token bucket or GCRA |
| Very high volume, about right | sliding window counter |
| Small strict limit (logins) | sliding log |
| Even flow to a fragile partner | leaky bucket queue |
| Monthly plan quota | fixed window on a durable counter |
| Long requests | concurrency limit, in addition |

Exact global limits need an atomic shared store. Above roughly 100k checks/s, or across regions, use local decisions with leased tokens and accept some error.

### Retry or not

Retry if transient AND safe to repeat AND time remains AND budget remains. One layer only. Otherwise fail fast with a clear error. If a timed-out write is not idempotent, fix that before adding any retry.

### Disaster recovery

| RTO / RPO | Strategy |
|---|---|
| a day / hours | backup and restore |
| 1 h / minutes | pilot light |
| 10 min / seconds | warm standby |
| under 1 min / near 0 | active in several regions; RPO 0 requires synchronous writes, so a round trip per commit |

Check by arithmetic: 10 TB at 500 MB/s takes 5.6 h to copy, whatever the plan says. Go multi-region for law, latency or a proven business need; otherwise multi-zone plus tested off-region backups.

### Fail open or closed

Open: rate limiter (to a local limit), flags, recommendations, balancer health when most targets look bad. Closed: authorisation, payment, uniqueness. Decide it in the design.

## Reference map

Load only what the question needs.

| File | Read when |
|---|---|
| `references/availability-and-slos.md` | nines, serial/parallel maths, why redundancy underdelivers, SLI/SLO/SLA, error budget policy, durability |
| `references/redundancy-and-failover.md` | single points of failure, what to survive (node, zone, region, provider), N+1, active-active/passive, failover steps, split brain, cells, shuffle sharding |
| `references/failure-detection.md` | heartbeats, phi accrual, SWIM, gossip choice and sizing, leases and fencing, health probe design, gray failure, default timers |
| `references/timeouts-and-retries.md` | choosing timeouts, deadlines, which errors to retry, backoff, jitter, retry budgets, hedging |
| `references/circuit-breakers-and-bulkheads.md` | breaker code, tuning and scope, concurrency isolation, fallbacks |
| `references/overload-control.md` | load shedding, adaptive concurrency, queue sizing, back pressure, degradation levels |
| `references/rate-limiting.md` | all algorithms, bugs in common sample code, Redis Lua, distributed designs, headers, rollout |
| `references/idempotency.md` | keys, schema, crash cases, consumers, "exactly once" |
| `references/cascading-and-metastable-failure.md` | an outage that spreads or does not end; vulnerability check; recovery steps; simulation |
| `references/disaster-recovery-and-multi-region.md` | RTO/RPO, strategies, backups, runbook, multi-region data patterns |
| `references/chaos-engineering.md` | experiment design, fault catalogue, tools, game days |
| `references/testing-distributed-systems.md` | proxy faults, TLA+, Jepsen, deterministic simulation |
| `references/sources.md` | the original links by company and topic; search it, do not read it whole |

## Going deeper

| Level | Where |
|---|---|
| 1 Concept | this file and the opening section of each reference |
| 2 Mechanism | formulas, state machines and sequences in the references |
| 3 Implementation | code and config there (complete Python blocks run as they are; adapt names), then the official docs for the user's installed version |
| 4 Production | "Failure modes" and "What to monitor" in the references, and the company cases linked beside them |
| 5 Frontier | papers and source code, below |

Level 5 starting points:
- Metastability: Bronson et al., HotOS 2021; Huang et al., OSDI 2022.
- Overload: SEDA, SOSP 2001 (results in `references/overload-control.md`); WeChat DAGOR, SoCC 2018; CoDel; Netflix `concurrency-limits` source.
- Detection: Chandra and Toueg 1996; phi accrual (Hayashibara 2004); SWIM 2002 and Lifeguard; "Gray Failure", HotOS 2017.
- Tail latency: Dean and Barroso, "The Tail at Scale", 2013.
- Durability: Google's storage availability study, 2010 (figures in `references/availability-and-slos.md`).
- Verification: Jepsen analyses; Elle, VLDB 2020; FoundationDB, SIGMOD 2021; Yuan et al., OSDI 2014.
- Open problems: predicting metastability before it happens, choosing fault combinations, keeping specs and code in step.

Past what the files hold, open the primary source (search `references/sources.md` by company or technology, or go to official docs or the paper) rather than extending from memory. Tell the user which facts you verified, where, and which you are recalling. Cases described with a year or "undated" were read; those marked "not opened here" or "talk abstract" were not read in full, so open them before presenting their content. Defaults and limits change by version: check before quoting.

When a claim is about dynamics (will this recover? what limit?), simulate it. The model in the metastable file takes minutes to adapt and settles arguments that intuition gets wrong.

## Common mistakes

- Multiplying nines for replicas that share a deploy, config or zone. With 5% common-cause failures, two 99.9% nodes give about 99.995%, not 99.9999%.
- Quoting durability computed from independent failures. Google measured 3 copies as about 200 times worse than that.
- Two nodes at 70% each, called redundant.
- Retries in client, SDK, mesh and service at once: 3 layers of 3 attempts is 27x load.
- Believing that exponential backoff limits load. Only attempt caps and budgets do.
- Timeouts longer than the caller's, so work continues for no one.
- Unbounded queues "to avoid losing requests"; they lose all of them, later.
- Liveness probes or shared-database readiness checks that take out the whole fleet.
- One breaker for a whole sharded service, or counting 4xx in it.
- Breaker probes that use the full timeout with a short cool-down: 42 dead hosts can then need 263% extra capacity.
- Fallback to something weaker than what failed, usually the database.
- Promotion without fencing; trusting a lock without a token.
- Treating a timeout as "did not happen".
- Idempotency marker in Redis, effect in SQL.
- Autoscaling as overload protection.
- Scaling a tier without checking many-to-many traffic such as health checks and connections.
- Replication as backup; backups never restored; backups deletable by production credentials.
- A second region that quietly calls the first.
- A postmortem that stops at the trigger and ignores what kept the outage going.

## Related skills

- `sd-observability`: metrics, burn-rate alerts, tracing, on-call. `sd-traffic-management`: balancers, DNS steering, gateways.
- `sd-data-scaling`: replication and sharding. `sd-consistency-transactions`: consensus, isolation, distributed locks, sagas.
- `sd-messaging-events`: queues, outbox, dead letters. `sd-caching`: stampedes and warm-up.
- `sd-cloud-devops`: safe deploys, Kubernetes. `sd-security-identity`: DDoS and abuse. `sd-payments-fintech`: ledgers, reconciliation.
- `sd-architecture-microservices`: service boundaries. `sd-core-principles`: estimation and trade-offs. `system-design`: router for wider questions.
