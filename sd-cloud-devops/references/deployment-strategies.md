# Deployment strategies and database-safe releases

## Comparison

| Strategy | Mechanism | Extra capacity | Rollback | Bad change reaches | Use when |
|---|---|---|---|---|---|
| **Big bang / recreate** | Stop old, start new | 0 | Redeploy, minutes | Everyone, plus downtime | Dev; singletons that must not overlap; maintenance windows |
| **Multi-service at once** | Several services in one release | 0 | Very hard | Everyone | Avoid; a sign of coupling |
| **Rolling** | Replace in batches | 0-25% | Roll again, minutes | Grows with the roll | Default for stateless services |
| **Blue-green** | Two full fleets, switch traffic | ~100% for a while | Switch back, seconds | Everyone at the switch | Need instant rollback, or cannot run mixed versions |
| **Canary** | Small share first, compare, expand | 1-10% | Shift weight, seconds | A few percent | High traffic, real metrics |
| **Shadow / mirror** | Copy requests, discard responses | up to 100% | None needed | Nobody (if side effects are isolated) | Rewrites, performance validation |
| **Feature toggle** | Code ships dark, flag turns it on | 0 | Flip, seconds | Whoever is targeted | Separating release from deploy |
| **A/B test** | Split users to measure a *product* effect | small | End experiment | The arm | Product decisions, not safety |

**Choose per component, not per company.** One product may use blue-green for payments, canary or flags for the web interface and plain rolling for internal services ([overview, 2025](https://newsletter.systemdesign.one/p/deployment-patterns)). The question for each is: what does a bad ten minutes cost here, and can we measure it?

They combine. A mature setup is: rolling or canary for the *binary*, flags for the *feature*, A/B on top of flags for the *decision*.

> **Source corrections.** (1) Canary does not mean you have no staging environment; it adds a production check after pre-production ones. (2) Blue and green are only labels, and the idle one is a second production-grade fleet rather than "staging": it uses production config and usually the same database. (3) A/B testing is an experiment method, not a deployment strategy: it needs sticky assignment and statistical power, while a canary needs quick detection of harm. (4) The overview above starts its example canary at 10% and then goes to 50% and 100%. With a million users, the first step already exposes 100,000. Start at 1% or less if traffic allows, and let measurements, not a fixed ladder, open the next step. (5) It also allows switching blue and green through DNS; see below why not.

## Rolling
Old and new run together for the whole roll, so the versions must be compatible: APIs, sessions, cache entries, messages, schema. A roll is not a canary: if ten batches follow each other every minute, a bad version that passes its readiness check is everywhere in ten minutes. Pause after the first batch, or stop automatically on error rate, if you want the small exposure that rolling is often credited with. Batch size is limited by capacity: with 60% utilisation, taking out 25% raises the rest to 60 / 0.75 = 80%. Kubernetes arithmetic is in [kubernetes-workloads.md](kubernetes-workloads.md).

## Blue-green
- Warm the idle fleet (JIT, caches, pools) before switching, or shift 10%, 50%, 100% through weights.
- Switch at the load balancer, **not DNS**. Clients and resolvers ignore TTLs, so a tail of traffic goes to the old side for hours.
- Drain long-lived connections explicitly.
- The database is shared, so rollback is only instant if the schema and *data written by the new version* still work with the old one.
- Queue consumers: green starts consuming on boot, before the "switch". Gate consumers separately.
- Cost: a 1-hour overlap per day on a 100-instance fleet adds 100 instance-hours to 2,400, about 4%. "Twice the cost" is true only if you keep both permanently.

## Canary
```yaml
# Argo Rollouts
strategy:
  canary:
    canaryService: checkout-canary
    stableService: checkout-stable
    trafficRouting: { plugins: { argoproj-labs/gatewayAPI: { httpRoute: checkout, namespace: shop } } }
    steps:
    - setWeight: 1
    - pause: { duration: 10m }
    - analysis: { templates: [{ templateName: error-and-latency }] }
    - setWeight: 10
    - pause: { duration: 10m }
    - analysis: { templates: [{ templateName: error-and-latency }] }
    - setWeight: 50
    - pause: { duration: 10m }
```

**How long must a stage last?** Long enough to see a difference. Samples per arm for 80% power at 5% significance: `n = 16 p(1-p) / d^2`. To detect errors going from 0.1% to 0.2%: p is about 0.0015, d = 0.001, n = 16 x 0.0015 / 0.000001 = 24,000 requests. At 1,000 rps, a 1% canary gets 10 rps and needs 40 minutes; 5% needs 8 minutes. A low-traffic service (5 rps) cannot canary by statistics at all: use synthetic load, longer bakes and gross-failure checks.

Analysis rules:
- Compare canary with a **same-size, same-age baseline** of the old version.
- Metrics: error ratio, p50/p99 latency, saturation, plus one business metric (orders per minute). A bug that returns 200 with an empty cart passes all technical checks.
- Treat missing data as failure. A canary that crashed emits no errors.
- Pick by *request* for stateless risk and by *user or tenant* (hash) when the UI, cache or data shape changes, so nobody flips between versions.
- Slow problems (leaks, certificate or cron paths, weekly batch) escape a one-hour canary. Keep a longer bake at 50% or in one region.

**Order of exposure**: employees, one small region or cell, larger regions in waves, all. Never every region on one day for risky changes; correlated failure defeats regional redundancy (`sd-reliability`). Facebook's web tier in [2017](https://code.fb.com/web/rapid-release-at-massive-scale/) is a compact example: employees, 2% of production, 100%, over a few hours, every few hours. It works that fast because alerts can block each step and features are flagged; without both, go slower.

**When a change spans many services** (library bump, base image), use services as the canary population: update low-criticality services first, and release to the next cohort only when enough of the previous one has deployed or run successfully. Spotify does this automatically; see [repos-builds.md](repos-builds.md).

## Shadow traffic
Mirror at the proxy or replay from logs. Discard responses, compare asynchronously (diffing normalised output). Hazards: **side effects** (double charges, emails, writes): stub or point to a shadow store; doubled load on shared dependencies; personal data copied to less-protected systems. Best tool for replacing a service: run until the diff rate is explained.

## Feature flags
| Type | Life | Example |
|---|---|---|
| Release | Days to weeks | New checkout |
| Experiment | Weeks | Button copy |
| Ops / kill switch | Permanent | Disable recommendations |
| Permission | Permanent | Plan entitlements |

- Evaluate locally from a cached rule set with streaming updates; default safely if the flag service is unreachable.
- Hash `user_id + flag_key`, or the same unlucky users get every experiment.
- Every release flag has an owner and expiry date. 20 independent flags make 2^20, about a million, combinations; you test two states and hope. Delete them.
- Reusing an old flag name is dangerous: Knight Capital lost over $400 million in 2012 after a repurposed flag activated dead code on one server that missed the deployment.
- Flag changes are production changes: review, audit, roll out gradually. Config safety is in [iac-config.md](iac-config.md).

## Database-safe releases

Core rule: **schema and code cannot change atomically, so every step must work with the version before and the version after.** This is expand and contract (parallel change).

### Renaming `email` to `contact_email`
| Step | Schema | Code | Safe to roll back? |
|---|---|---|---|
| 1 Expand | Add nullable `contact_email` | Old | Yes |
| 2 Dual write | | Write both, read old | Yes |
| 3 Backfill | Copy in batches | | Yes |
| 4 Verify | Count mismatches until zero | | Yes |
| 5 Switch read | | Read new, still write both | Yes |
| 6 Stop writing old | | New only | **Last easy rollback was step 5** |
| 7 Contract | Drop `email` a release or more later | | No |

Backfill sizing: 200 million rows in batches of 5,000 is 40,000 batches. At 100 ms work plus 100 ms pause: 8,000 s, about 2.2 hours. Key-range batches, commit each, watch replica lag and pause above a threshold. The live dual write must win over the backfill: `UPDATE ... WHERE contact_email IS NULL`.

### Lock hazards (PostgreSQL)
```sql
SET lock_timeout = '3s';          -- fail and retry instead of queueing everyone behind you
CREATE INDEX CONCURRENTLY idx_orders_user ON orders (user_id);   -- not inside a transaction
ALTER TABLE orders ADD CONSTRAINT fk_user FOREIGN KEY (user_id) REFERENCES users NOT VALID;
ALTER TABLE orders VALIDATE CONSTRAINT fk_user;                   -- weaker lock
-- NOT NULL without a long exclusive scan (PG 12+): add CHECK (c IS NOT NULL) NOT VALID,
-- validate it, SET NOT NULL, drop the check
```
The usual outage: an `ALTER TABLE` needs only a millisecond of exclusive lock, but waits behind a long analytics query; every later query queues behind the ALTER. `lock_timeout` with retries prevents it.

Adding a column with a constant default is instant from PG 11; a volatile default or most type changes rewrite the table. MySQL 8 has `ALGORITHM=INSTANT` for some changes; name the algorithm so an unsupported one errors instead of copying the table. For the rest use gh-ost or pt-online-schema-change.

### Running migrations
- One migration Job before the rollout, not on application start: with N replicas starting, they race and a slow migration gets killed by probes.
- Keep migration deploys separate from code deploys.
- Prefer **roll forward** to down-migrations. A down-migration that drops a column loses data written since.
- Lint in CI (squawk, strong_migrations) and time it on a production-size copy.

### Same rule elsewhere
- **Events and queues**: add optional fields only; upgrade consumers first; old messages stay in the log for its whole retention. Schema registries: `sd-messaging-events`.
- **Caches**: put a version in the key when the format changes, or old pods fail on new entries. The new version starts cold, so ramp.
- **APIs**: additive changes; mobile clients never all upgrade (`sd-api-design`).
- **Sessions and tokens**: new code must read the old format, and during the roll old code must read the new one.

## Rollback

Decide triggers in advance: "error ratio above 2x baseline for 3 minutes rolls back automatically". Roll back first, diagnose later. Rollback fails when: a migration contracted too soon, new data is unreadable by old code, artifacts were garbage-collected, config changed separately, or nobody has tried it. Test N to N-1 in CI. A forward fix is right only when rollback is impossible or more harmful.

Expected harm of a bad release is roughly `traffic share x time to detect and revert x failure rate`. At 1,000 rps with 50% failures: 100% exposure for 20 minutes is 600,000 failed requests; a 1% canary for 10 minutes is 3,000. That factor of 200 is the business case for canaries.

## Which strategy
1. Can old and new run at once? No: fix that first, or use recreate in a window.
2. Enough traffic and metrics to judge a canary? Yes: canary. No: rolling with smoke tests, or blue-green.
3. User-visible behaviour? Put it behind a flag.
4. Rewrite of a critical path? Shadow first, then canary.
5. Schema change? Expand and contract always, whatever the above.

## Going deeper
- Netflix/Google Kayenta: canary judge source; Google SRE Workbook, "Canarying Releases".
- "Online, Asynchronous Schema Change in F1" (Google, VLDB 2013) shows why at most two adjacent schema states may coexist.
- *Refactoring Databases* (Ambler, Sadalage).