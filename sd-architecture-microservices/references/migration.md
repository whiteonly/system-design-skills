# Migrating a monolith: strangler fig and data decomposition

Contents: before starting · choosing the first piece · strangler fig · branch by abstraction · making moving back cheap · data decomposition · keeping data in sync · backfill · cutover runbook · replacing joins and transactions · parallel run · failure modes · finishing.

## Before starting

- Write the goal as a measurable result ("payments team deploys daily without the release train") and the stop condition. "Move to microservices" has no end.
- Price the alternative: modularise in place. It is a prerequisite anyway, and sometimes sufficient.
- Avoid the big-bang rewrite. It must match a moving target, delivers nothing until the end, and has no partial rollback.
- Install the platform minimum first: tracing across old and new, per-service pipeline, flags with percentage rollout.

## Choosing the first piece

Score candidates 1-5 on value (pain removed) and ease (few inbound joins, few shared writes, stable interface). First extraction: moderate value, high ease, not on the money path. Its purpose is to prove the pipeline. Second: the highest-value one.

Good first pieces: notifications, document rendering, search, media processing, reporting feeds. Poor ones: user/account core, orders, anything touched by most transactions.

## Strangler fig

Place a facade before the old system, route one capability at a time to new code, delete the old path, repeat.

1. **Insert the facade with no behaviour change.** All traffic to the monolith. Measure added latency and run it for a week or two.
2. **Build the new capability** behind it.
3. **Dark launch or shadow**, compare, then shift 1% → 10% → 50% → 100% keyed on a stable ID so a user stays on one side.
4. **Hold** at 100% for a full business cycle (including month end) with rollback alive.
5. **Delete** the old code and tables. Without this you own both.

```nginx
split_clients "$cookie_uid" $invoice_backend {
    5%      invoices_v2;
    *       monolith;
}
upstream invoices_v2 { server invoices.internal:8080; }
upstream monolith    { server monolith.internal:8080; }

server {
    location /invoices/ {
        proxy_set_header X-Request-Id $request_id;
        proxy_read_timeout 5s;
        proxy_pass http://$invoice_backend;
    }
    location / { proxy_pass http://monolith; }
}
```

If the cookie is missing the key is empty and all such clients fall into one bucket; set it first or hash on a header that is always present.

Rollback by route works only while the data on both sides is valid, which is why data is the hard part.

The seam need not be HTTP: intercept at a message queue (route by type), at the UI (page or fragment), at batch files, or through change data capture where the monolith cannot be modified.

## Branch by abstraction

For capabilities buried under the edge: introduce an interface inside the monolith, move callers to it, add a second implementation that calls the new service, switch by flag, delete the old implementation. All on trunk, always releasable.

```java
interface TaxCalculator { Tax quote(TaxRequest r); }

class RoutingTaxCalculator implements TaxCalculator {
  public Tax quote(TaxRequest r) {
    if (!flags.enabled("tax-remote", r.merchantId())) return local.quote(r);
    try { return remote.quote(r); }               // 300 ms deadline, circuit breaker
    catch (RemoteUnavailable e) { metrics.fallback(); return local.quote(r); }
  }
}
```
Falling back is safe here because a quote has no side effects. For commands, fallback can execute twice; use an idempotency key or fail.

## Make moving back cheap

You cannot avoid mistakes in a migration, but you can make each one small. Stripe moved about 500 scheduled jobs from Chronos to Kubernetes this way ([article](https://stripe.com/blog/operating-kubernetes), late 2017 by its contents):

1. **One neutral definition.** Each job was described in a short in-house YAML format, from which the configuration of *both* systems was generated.
2. **Two-way switch.** Moving a job over, or back, was a three-line change that took under ten minutes. A forgotten dependency meant "move it back and fix it", not an incident.
3. **Order by harm.** Jobs that could afford a failed run went first. Each surprise was explained and fixed before the next group moved.
4. **Agree on "reliable" beforehand.** Targets: 99.99% of jobs start within 20 minutes of schedule, 99.99% run to completion, no customer-facing incident. The generous 20 minutes came from asking users, and it made short control plane outages acceptable.

It worked so smoothly because scheduled jobs own no state in the scheduler. With data to move, the return path needs reverse sync, as below.

## Data decomposition

Code extracted with its tables left behind is only half extracted: the schema stays a shared, unversioned API.

Two orders:

| | Code first, data later | Data first, code later |
|---|---|---|
| Benefit | Fast visible progress | Finds the real coupling early, while transactions are still local |
| Danger | The "later" never comes | Slow start |
| Use when | Read-heavy or low-coupling | Transactional core |

### Steps to separate tables

1. **Inventory**: who reads and writes each table, from the query log and DB roles rather than from grep. Include reports, cron, BI exports.
2. **Name one owner per table.** For tables with columns belonging to two capabilities (the `users` table with 90 columns), split vertically on the same primary key.
3. **Route all access through the owner's module API** in the monolith. Revoke others' grants to prove it: permission errors in staging show the stragglers.
4. **Cut foreign keys** that cross the line. Keep the ID; accept dangling references and add a reconciliation job; use soft delete plus a deletion event.
5. **Move to a separate schema**, same instance. Local transactions still work, so this is a cheap rehearsal.
6. **Move to a separate database** with the sync and cutover procedure below.

Temporary bridges: a view preserving the old shape, or a read-only replica database for reporting. Label them with a removal date.

## Keeping old and new in sync

| Technique | Mechanism | Watch for |
|---|---|---|
| CDC (Debezium, logical replication) | Read commit log from the source, apply to target | Schema changes, slot retention filling the disk, transformation bugs. Preferred |
| Outbox | Source app writes events in the same transaction | Needs source code changes |
| Dual write in the app | Write both | Not atomic: a crash between writes diverges silently. Only with reconciliation, and one side declared authoritative |
| Triggers | DB writes a change table | Write overhead, hidden logic |
| Batch copy | Periodic | Only for stale-tolerant data |

One rule at each moment: exactly **one** side is the source of truth, and everyone knows which. Bidirectional sync invites loops and conflicts; avoid it, or tag origin and filter.

## Backfill

Pattern: start CDC and record its position → snapshot copy in key-ordered chunks → apply changes from the recorded position with "newer version wins" → lag to zero.

```sql
INSERT INTO new.invoice (id, customer_id, total_cents, version)
SELECT id, customer_id, round(total * 100)::bigint, version
FROM   old.invoice
WHERE  id > :last_id
ORDER  BY id LIMIT 5000
ON CONFLICT (id) DO UPDATE
  SET customer_id = EXCLUDED.customer_id, total_cents = EXCLUDED.total_cents, version = EXCLUDED.version
  WHERE new.invoice.version < EXCLUDED.version;
```

Time: 500 M rows at a throttled 5,000 rows/s = 100,000 s ≈ 27.8 h. Throttle on source replication lag and p99, not at a fixed rate. If CDC produces 800 changes/s while the applier sustains 3,000/s, the backlog from 28 h (80 M changes) drains at 2,200/s in about 10 h, so check log retention covers 38 h or more.

**Verify**: row counts per key range, then checksums per range, then a sampled field-by-field comparison. Handle nulls, time zones, rounding, collation and trailing spaces. Record the mismatch rate as a metric; zero for several days is the entry ticket to cutover.

## Cutover runbook

| Phase | Reads | Writes | Source of truth | Rollback |
|---|---|---|---|---|
| 0 | Old | Old | Old | - |
| 1 Sync | Old | Old, CDC to new | Old | Stop CDC |
| 2 Shadow read | Old, compare with new | Old | Old | Turn off |
| 3 Read shift | New, by percent | Old | Old | Flag back; readers may see replication lag |
| 4 Write shift | New | New, reverse CDC to old | New | Pause writes, drain reverse sync, flag back |
| 5 Contract | New | New | New | None. Drop old |

Phase 4 in detail: (1) announce, freeze DDL; (2) block writes to the old side by revoking the grant or read-only flag, not by trusting clients; (3) wait for lag = 0 and run a final checksum; (4) advance sequences past the maximum plus a gap; (5) enable reverse sync; (6) flip the write flag; (7) check with synthetic transactions; (8) unblock. The write pause is commonly seconds to a few minutes; queue or return 503 with Retry-After.

Point of no return: when the new side stores something the old schema cannot represent. Delay such features until after phase 5.

Read-your-writes breaks in phase 3 as writes go to old and reads to new. Pin a user's reads to the old side for longer than p99 lag after they write.

## Replacing joins and transactions

| Was | Becomes | Trade |
|---|---|---|
| Join for display | API composition: batch fetch by IDs (`?ids=`), never one call per row | Latency, partial results |
| Join for filter/sort across owners | Read model or search index built from events | Staleness, rebuild tooling |
| Join in reports | Warehouse fed by CDC or events | Freshness |
| FK integrity | Validate at write + reconciliation | Temporary orphans |
| Multi-table transaction | Re-cut the boundary first; otherwise a saga | Intermediate states visible to users |
| Shared reference data (countries) | Versioned library/config, or a copy | Slow changes |

N+1 over the network: a 50-row page with one 2 ms call per row is 100 ms sequential; one batch call is about 3-5 ms.

## Parallel run

For risky logic (pricing, eligibility, ledgers): execute both, return the old result, compare asynchronously, and classify differences into old bug, new bug, or acceptable. Compare *results*, never double-execute side effects: stub the new side's outbound calls. Mirroring at the proxy (Envoy/Istio `mirror`) covers reads; Trivago describes [cross-cluster mirroring with Istio](https://tech.trivago.com/2020/06/10/cross-cluster-traffic-mirroring-with-istio/). Sample if doubled load is a problem.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| New service calls back into the monolith for most requests | Wrong cut, or data left behind | Move the data, or widen the cut |
| Silent divergence found weeks later | Dual writes without reconciliation | CDC, continuous checksums |
| Source DB disk fills | Stalled replication slot | Alert on retained WAL, cap it, know the re-snapshot procedure |
| Rollback impossible | No reverse sync, or new-only data written | Phase 4 discipline |
| Migration 80% done for two years | No one funded deletion | Deletion is part of done; publish a burn-down of remaining tables and routes |
| Facade contains business logic | Convenient place to patch | Routing only |
| Hot fixes applied twice | Long coexistence | Freeze features in the old path |

Monitor: percentage of traffic per side, mismatch rate, sync lag, error and p99 difference between sides, remaining grants on old tables.

## Finishing

Retire old routes, code, tables, flags, sync jobs and dashboards; take a last backup with a retention date. Then review against the original metric and decide whether the next extraction still pays. Stopping with a smaller monolith plus a few services is a normal, good end state.

Go deeper: Newman, *Monolith to Microservices*; Fowler on StranglerFigApplication and BranchByAbstraction; Debezium documentation on incremental snapshots; the data-rich service extraction article indexed in Fowler's [microservices guide](https://martinfowler.com/microservices/), whose central rule is a single writable copy at all times. Cases: Medium and Snap in [choosing-architecture.md](choosing-architecture.md).
