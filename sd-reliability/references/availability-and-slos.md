# Availability maths, SLOs and error budgets

## Terms that get confused

| Term | Question it answers | Typical number |
|---|---|---|
| Availability | What fraction of requests (or time) got a good answer? | 99.95% of requests over 30 days |
| Reliability | How long does it run correctly before failing? | MTTF, or probability of surviving time t |
| Durability | Does committed data still exist? | annual loss probability per object |
| Fault tolerance | Does a component failure become user-visible at all? | failures masked, f of n |
| Resilience | How well does it absorb and recover from the unplanned? | time to recover, degraded capacity |

These are independent. Many 1-second restarts a day give decent availability and poor reliability. A system offline for a week that loses nothing is durable and unavailable. A service that quickly returns wrong answers is "up" and useless, so correctness belongs in the SLI.

High availability accepts a short interruption while something takes over. Fault tolerance masks the failure with no interruption, and needs redundant work already running (quorum replication, voting, hot spares). Pay for the second only where even seconds matter.

CAP's "available" is another thing again: every request reaching a non-failing node must eventually get a non-error response, during any partition, with no latency bound. A CP database can meet 99.999% measured availability; an AP one can miss 99%.

Source correction: one source puts a "reasonable amount of time" into CAP availability. The formal definition has no deadline. In practice an answer after the caller's timeout is a failure, which is a reason to use latency-aware SLOs, not CAP, for this purpose.

## Availability in numbers

`A = uptime / (uptime + downtime) = MTTF / (MTTF + MTTR)`. For request-driven services use `good requests / valid requests`. Uptime of the whole site can look fine while checkout is down, so measure per user operation ([availability lesson, 2026](https://algomaster.io/learn/system-design/availability)).

| Target | Per year | Per 30 days | Per week | What it takes |
|---|---|---|---|---|
| 99% | 3.65 d | 7.2 h | 1.68 h | one box, fixed in office hours |
| 99.5% | 1.83 d | 3.6 h | 50 min | one box with monitoring and on-call |
| 99.9% | 8.77 h | 43.2 min | 10.1 min | redundancy; a human can still be in the loop |
| 99.95% | 4.38 h | 21.6 min | 5.0 min | automatic failover, safe deploys |
| 99.99% | 52.6 min | 4.32 min | 60 s | no human in the recovery path; progressive delivery |
| 99.999% | 5.26 min | 25.9 s | 6.0 s | multi-region active, faults contained to few users |

Source correction: published "nines" tables often mix 30-day and 30.44-day months in different rows (43.2 against 43.8 minutes for three nines). Say which window you mean; an SLO over a rolling 28 or 30 days avoids the problem.

**Which mean time?** MTTF is time from start to failure. MTBF is used in two ways: working time between failures, where `A = MTBF / (MTBF + MTTR)`, or time from one failure to the next, where `A = (MTBF - MTTR) / MTBF`. For 1,000 h of work and 1 h of repair both give 99.9%, but only with the matching definition. A [2026 overview](https://newsletter.systemdesign.one/p/what-is-high-availability) (public part) lists detection time (MTTD) and repair time as separate metrics, which exposes a common slip: if your MTTR clock starts when the alert fires, add MTTD, since users were down for both.

**Fleet arithmetic.** With n similar machines and independent failures, *some* machine fails every `MTBF / n`. 100 servers at 2,000 h each: one every 20 h ([reliability lesson, 2026](https://algomaster.io/learn/system-design/reliability)). Even at 3 years each (26,280 h), 10,000 servers lose one every 2.6 h. So above some size, handling a dead node must be routine and need no human.

**Error rate does not see wrong answers.** An order placed twice is two successful requests. Pair the error rate with correctness checks that run on the data: duplicates per customer and minute, orders without payment, totals that do not add up.

**What the target implies about people.** Paging, waking, logging in and diagnosing rarely takes under 15-30 minutes. At 99.99%, one such incident uses 3.5 to 7 months of budget. Four nines therefore means automated recovery, not better on-call.

**Two levers.** One failure every 90 days (2,160 h):
- MTTR 45 min: `2160 / 2160.75` = 99.965%.
- MTTR 5 min: `2160 / 2160.083` = 99.996%.

Cutting repair time ninefold bought almost a full nine without preventing a single failure. Repair time splits into detect, decide, act, and recover (warm-up, catch-up). Measure each, because the biggest is seldom the one people assume.

A third lever, often the cheapest, is **scope**: a fault that hits 5% of users for 40 minutes costs the budget of a 2-minute full outage. See cells in [redundancy-and-failover.md](redundancy-and-failover.md).

## Availability in sequence and in parallel

**Sequence** (all needed): multiply.

| Hard dependencies | Each at | Best possible |
|---|---|---|
| 5 | 99.99% | 99.95% |
| 10 | 99.9% | 99.0% |
| 30 | 99.99% | 99.70% |

A service cannot beat its hard dependencies. Rule of thumb, argued in [The Calculus of Service Availability](https://queue.acm.org/detail.cfm?id=3096459&__s=dnkxuaws9pogqdnxmx8i): a critical dependency should have about one nine more than the service on top of it. Where it cannot, make it non-critical (cache, default, queue) or accept a lower target. Turning hard dependencies into soft ones is usually worth more than improving any one of them.

**Parallel** (any one suffices): `1 - (1-A)^n`. Two at 99.9% give 99.9999% on paper.

**k of n** (quorums), `sum over i=k..n of C(n,i) A^i (1-A)^(n-i)`:

| Setup | Node 99% | Node 99.9% |
|---|---|---|
| 1 of 2 | 99.99% | 99.9999% |
| 2 of 3 | 99.970% | 99.99970% |
| 3 of 5 | 99.9990% | 99.999999% |
| 2 of 2 (both needed) | 98.01% | 99.80% |

### Why the parallel formula lies

It assumes independent failures and perfect, instant failover. Neither holds.

*Common cause.* Let a fraction β of failures hit every copy together (same deploy, config, certificate, power, bug). Then `U ≈ β·u + ((1-β)·u)²`. With u = 0.001 and β = 5%: `5.0e-5 + 9.0e-7 = 5.09e-5`, or 99.995%, not 99.9999%. The common-cause term is 55 times the other, so a third replica changes almost nothing. Reduce β: stagger deploys, separate zones, stage config rollout.

Two measured examples of shared failure:
- Google's storage study (below) found that about 37% of node failures arrived in a burst of two or more.
- A hospital replaced all its infusion pumps at once; a year later 20% stopped together on a built-in upgrade date (from a [2012 summary of a Richard Cook talk](http://highscalability.com/blog/2012/12/31/designing-for-resiliency-will-be-so-2013.html)). Same purchase date, firmware or certificate is a time bomb: stagger ages as well as places.

*Failover.* Each failure costs detection plus switch time, and some failovers fail. A primary that dies monthly with a 60 s failover spends 12 minutes a year; five nines allows 5.26.

*Overload.* The survivor must carry the whole load. Two nodes at 70% are not redundant: losing one puts 140% on the other.

Source correction: the claim that a second EC2 node takes availability from 90% to 99% is only the arithmetic of the ideal formula, and 90% is not EC2's figure. The [compute SLA](https://aws.amazon.com/compute/sla/) commits to 99.5% for a single instance and 99.99% at region level when spread over two or more zones (read December 2026; check current terms).

**SLA numbers are credits, not probabilities.** A vendor SLA says when it refunds part of the bill. Do not feed it into the formulas as if measured; use your own SLI for that dependency.

## SLI, SLO, SLA

| | What | Audience | On breach |
|---|---|---|---|
| SLI | measured ratio of good to valid events | engineers | nothing by itself |
| SLO | internal target for an SLI over a window | team and product | slow down change, fix reliability |
| SLA | contract with a customer | legal, sales | credits, termination rights |

Set the SLO stricter than the SLA (99.95 against 99.9) so the alarm rings before money is owed.

Source correction: an SLO is not a promise to users nor merely a clause within an SLA. It is an internal target; most services have SLOs and no SLA at all. Missing an SLO does not by itself breach the SLA.

Source correction: the 2026 overview above illustrates the three with a kitchen that promises delivery in 20 minutes, aims for 15 and tracks the *average*. An average cannot show whether a promise about each order was kept: half at 5 minutes and half at 30 averages 17.5 and breaks the promise half the time. Make the SLI the share of orders under 20 minutes.

### Choosing SLIs

Measure as near the user as you can while keeping ownership clear. Load balancer logs catch crashes the server cannot report; client telemetry also catches DNS and network trouble, with noise.

| Service type | Good event |
|---|---|
| Request/response | non-5xx and under a latency threshold |
| Pipeline | record processed within N minutes of arrival, and correct |
| Storage | object read back intact |
| Queue consumer | message completed before its deadline |
| Batch | run finished by its due time |

```yaml
slo: checkout-availability
owner: payments
sli:
  valid: http_requests{route="/checkout"} excluding status 400,401,403,404,422
  good:  valid and status < 500 and duration < 800ms
objective: 99.9
window: 30d rolling
measured_at: edge load balancer
```

Decide these in writing:
- 4xx: mostly the caller's fault, so excluded. But a deploy that turns every request into a 400 then looks perfect. Alert separately on a shift in 4xx.
- 429 and shed 503: count shed traffic as bad for customers within quota; exclude those over quota.
- Low traffic: at 100 requests a day one failure is 1%. Use longer windows, synthetic probes, or count bad minutes.
- Averages hide tenants: also track how many customers are under target. One customer at 0% can vanish in 99.95% overall.
- Per-journey SLOs beat per-service ones. Ten green services can still give a red checkout.

### Choosing the target

1. Start from what users notice and what the product earns, not from current performance.
2. Check the ceiling set by hard dependencies.
3. Price the next nine. A service earning $1M a year gains at most about `$1M × 0.0009 = $900` a year in direct revenue by going from 99.9% to 99.99%.
4. Users on a 99.9% mobile network cannot tell 99.99 from 99.999.
5. Do not run far above target unannounced: others will come to depend on it. Google's Chubby team is known for planned outages for that reason.

## Error budgets

`budget = (1 - SLO) × valid events`. At 99.9% and 50M requests per 30 days: 50,000 failures. A full outage at the average rate (19.3 rps) burns that in 43.2 minutes.

**Burn rate** is spending speed relative to using exactly 100% over the window. At a 1.44% error rate on 99.9%, burn is 14.4, which spends 2% of a 30-day budget in an hour (`14.4 × 1 / 720`). Alert mechanics (multi-window burn alerts, recording rules) belong to sd-observability.

A budget works only with a policy agreed beforehand:

| Remaining | Action |
|---|---|
| over 50% | ship normally, run chaos experiments |
| 10-50% | risky changes need a rollback plan and a smaller canary |
| under 10% | reliability work goes first |
| spent | only fixes and security ship until it recovers; a named executive can override, in writing |

Any single incident over about 20% of the budget earns a postmortem. Attribute the spend (deploys, dependencies, capacity, hardware): change is commonly the top cause, which tells you where to invest.

Limits: budgets do not capture durability (one lost record is not "0.0001%"), security, or rare catastrophes. Treat those as separate hard constraints.

## Durability and the size of the cluster

With randomly placed replicas, more nodes make it more likely that *some* partition loses all its copies. [Kleppmann's analysis](https://martin.kleppmann.com/2017/01/26/data-loss-in-large-clusters.html) gives the bound `P(loss) ≤ k · p^r` for k partitions, failure probability p in the period, r replicas, assuming independent failures. With 256 partitions per node, 10,000 nodes, p = 0.001, r = 3: `2.56M × 1e-9` = 0.26% per period. If the period is a day (the time to re-replicate), 0.25% a day compounds to about 60% a year. The 2017 post makes two further points. The *expected amount* of lost data is the same however replicas are placed, so placement only chooses between frequent small losses and rare large ones. And the author knew of no published production data to test the model, which leaves correlation out.

What to do about it:
- Shorten re-replication: loss depends on failures *within* the repair window, so more, smaller partitions repaired in parallel help.
- Restrict placement (copysets). Suppose 50 of 5,000 nodes die at once. A given random triple is lost with probability `C(50,3)/C(5000,3)` = 9.4e-7. With 10M chunks loss is near certain; with only 1,666 distinct triples it is 0.16%. The trade: rarer incidents that each lose more data, and slower repair.
- Spread copies over racks and zones, since real failures are correlated: numbers below.
- Replication does not protect from deletes, bugs or ransomware. Backups do: [disaster-recovery-and-multi-region.md](disaster-recovery-and-multi-region.md).

### What correlation does to durability: Google's measurements

[Availability in Globally Distributed Storage Systems](http://static.googleusercontent.com/media/research.google.com/en/us/pubs/archive/36737.pdf) (Google, 2010) covers a year in tens of cells of 1,000 to 7,000 nodes. The authors trust their model only to within an order of magnitude, so use the ratios.

| Scheme | Extra storage | Stripe MTTF in days, real correlation | Same, assuming independence |
|---|---|---|---|
| 2 copies | 100% | 1.5e5 | 5.0e5 |
| 3 copies | 200% | 6.8e6 | 1.4e9 |
| 4 copies | 300% | 1.4e8 | 2.8e12 |
| Reed-Solomon 6+3 | 50% | 1.0e7 | 5.0e12 |
| Reed-Solomon 8+4 | 50% | 5.1e7 | 1.8e16 |

- Assuming independence flatters 3 copies about 200 times and RS 8+4 more than 10⁸ times. The better a scheme looks on paper, the more the assumption lies.
- RS 6+3 matches 3 copies at a quarter of the extra storage. The price is reconstruction reads and repair traffic.
- Rack-aware placement typically tripled stripe MTTF. Bursts of over 20 nodes were mostly concentrated in racks, but not always because of power or network: a kernel or binary rollout can look the same.
- With correlation, repairing 90% faster cut unavailability by only 6% for RS 6+3. Ten per cent fewer *node* failures improved availability by 18%; ten per cent fewer *disk* failures, by under 1.5%. Fix reboots, kernels and rollouts before buying better disks.
- Two copies in each of two cells beat four copies in one cell about 77 times, with one-day recovery between cells (1.08e10 against 1.4e8 days). Distance buys more than count.
- Under 10% of node outages lasted over 15 minutes, so the file system waited 15 minutes before re-replicating.

Limits: hardware of that era, one company's operations, and per stripe. Many stripes make losing *something* far more likely.

## What to monitor

SLI per journey and per tenant tier; budget remaining and its forecast; budget spent per cause; measured availability of each hard dependency; MTTD and MTTR by phase; common-cause incidents as a share of all (your β).
