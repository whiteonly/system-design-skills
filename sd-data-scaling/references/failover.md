# Failover

> Company details, product limits and defaults here are recalled unless marked as checked. Open the linked post or current docs before relying on a figure.

Replacing a lost or unhealthy leader. The hard part is not promotion, it is being sure the old leader has stopped, and knowing which writes are gone.

## The sequence

1. **Detect**: several observers agree that the leader is unreachable or cannot write.
2. **Decide**: a majority holds one election; pick the follower with the most log, within an allowed lag.
3. **Fence**: make it impossible for the old leader to accept or acknowledge writes.
4. **Promote**: finish replay, start a new timeline or epoch, accept writes.
5. **Redirect**: clients, proxies, other followers, CDC connectors.
6. **Rebuild**: rewind or reseed the old leader as a follower. Until then you have less redundancy.

**Switchover** is the planned version: pause writes, wait for the target to reach the same position, promote, resume. It loses nothing and typically pauses writes for seconds. Use it for patching, and use it often: it exercises steps 4-6.

**Moving the leader to another data centre** is the same operation with more distance. Tumblr ([2023 retelling](https://newsletter.systemdesign.one/p/how-to-migrate-a-mysql-database) of a 2016 post; MySQL with 21 TB, over 60 billion rows, more than 200 servers) did it like this:
1. Followers already run in the target site and serve local reads throughout.
2. Applications talk to a **local ProxySQL**, which keeps warm connections to the remote leader. Without it, services with bursty use reconnected all the time and paid several cross-site round trips each time.
3. Automation switches the leader, then repoints followers and proxies from recorded topology. Applications change nothing.

Users saw a few seconds of read-only service, with writes rejected or buffered. Draining the site first would have meant a real outage. Leader-leader replication would shorten the pause at the price of write conflicts. Two limits: after the move, services still in the old site pay the distance on every write, so move them in the same window; and buffer writes only briefly with a bounded queue.

> Source correction: the retelling credits the CQRS pattern. Sending writes to a leader and reads to followers of the same data is read/write splitting; CQRS means separate *models* for commands and queries.

## RPO and RTO budget

`RTO = detection + election + promotion + redirect + warm-up`

Example with a lease TTL of 30 s: up to 30 s until the lease expires, about 2-5 s for election and promotion, 1-10 s for proxies to notice, or a full TTL if clients depend on DNS. Then a cold buffer cache may double latency for minutes. Under a minute is realistic for tuned automation; promise less only for consensus databases, which elect per range in seconds.

`RPO`: zero only if the promoted node acknowledged every commit. For async, estimate write rate × lag at the moment of failure. Lag tends to be worst exactly when a leader is overloaded and dying, so use the peak, not the average.

Shorter detection means more false failovers. A 5 s limit will trip on garbage-collection-like stalls, storage hiccups and network blips. A false failover costs more than 20 extra seconds of waiting for most systems.

## Split brain and fencing

Two nodes both believe they lead, both accept writes, histories diverge, and merging them by hand takes days.

- **Quorum lease**: the leader must renew a lease in etcd, Consul or ZooKeeper. If it cannot, it demotes *itself* before the lease can be granted to someone else. This needs bounded clock drift and a watchdog for the case where the process is frozen.
- **STONITH**: power off or isolate the old node through the hypervisor or cloud API before promotion.
- **Epoch / fencing token**: each leadership gets a higher number, and storage rejects writes with a lower one. This is the strongest option because it does not depend on the old leader behaving.
- **Synchronous replication as a fence**: an isolated leader needing an ack cannot commit. It stops working if the mode silently degrades to async.

Two nodes alone cannot tell "peer died" from "link died". Always have a third vote, even a tiny witness, in a third zone.

## Patroni example

```yaml
bootstrap:
  dcs:
    ttl: 30                        # lease; leader must renew
    loop_wait: 10
    retry_timeout: 10              # keep ttl >= loop_wait + 2*retry_timeout
    maximum_lag_on_failover: 1048576   # bytes; followers further behind are not eligible
    synchronous_mode: true         # only a synchronous standby may be promoted
    postgresql:
      use_pg_rewind: true
watchdog:
  mode: automatic                  # use 'required' if split brain is worse than downtime
```
HAProxy checks each node's REST endpoint (`/primary`, `/replica`), so routing follows the lease, not a guess. Values shown are Patroni's common defaults except synchronous mode and rewind; check current docs. MySQL equivalents: Orchestrator-style tools, InnoDB Cluster (group replication), or Vitess with VTOrc.

## Clients

- Use a proxy or a multi-host connection string (`target_session_attrs=read-write` in libpq). DNS alone is slow, because runtimes and resolvers cache it.
- Set connect timeout, TCP keepalive and a maximum connection lifetime. A pool full of sockets to a dead host can hang for many minutes on kernel defaults.
- A write whose connection broke during failover has an **unknown** outcome. Retry only with an idempotency key.
- Retry with jitter. Otherwise all clients hit the cold leader in the same second.

## Lost writes and side effects

After async failover the old leader may hold commits the new one never saw. Before reseeding it:
1. Keep a copy of its disk or log.
2. Extract the divergent tail (`mysqlbinlog` from the split GTID, or `pg_waldump` for diagnosis).
3. Decide per table: replay, compensate, or discard, with the business owner.

`pg_rewind` does not rescue these commits. It makes the old leader match the new one by copying changed blocks, which *discards* the divergent tail, so save it first. (Source correction: a [Cloudflare write-up](https://newsletter.systemdesign.one/p/postgresql-scalability) describes it as replaying missing writes. The returning node does receive the new leader's log, but its own unreplicated writes are gone.)

Discarded writes leak outward. The new leader may **reuse auto-increment IDs** that the old one already handed out, while caches, search, emails and payment providers remember the old rows. Mitigations: jump sequences forward by a safe gap at promotion, use IDs not generated by the database (see [unique-ids.md](unique-ids.md)), and re-snapshot CDC targets if positions diverged.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Leader flips back and forth | Overload mistaken for death; new leader gets the same load | Cooldown between failovers (for example 1 hour, then page a human), shed load |
| Promotion waits very long | Follower had a replay backlog | Lag limit for candidates; watch candidate lag |
| Up but read-only | Proxy still targets the old node; app pool stale | Health check on writability; connection lifetime |
| Second outage right after | Promoted node smaller, or was also serving reads | Same size; reserve capacity |
| CDC gap or duplicates | Slot missing on the new leader | Postgres 17+ failover slots; otherwise resnapshot (see change-data-capture.md) |
| Followers reject the new leader | They were ahead of it on the old timeline | `pg_rewind` or reseed |
| Region-wide flap over a short network cut | Automation promoted across regions | Automatic within a region, human decision across regions |

The last row is worth telling as a story. In October 2018 a network interruption of 43 seconds led GitHub's MySQL automation to promote leaders on the other US coast, leaving writes on both sides and about 24 hours of degraded service. GitHub published a post-incident analysis on its blog (look it up for details; it is not in sources.md).

## Drills

- Monthly: planned switchover in production during low traffic.
- Quarterly: kill the leader without warning (`kill -9`, network drop, frozen disk are three *different* tests; the frozen disk is the one that fails).
- Measure real RTO and lost rows, using a client that writes numbered rows continuously and then looks for gaps.
- Restore from backup to a new cluster. It is the only answer to a bad `DELETE`, which failover copies faithfully.

## What to monitor

Number of promotable followers (alert below 1), candidate lag, lease renewals and their latency, time since last failover, timeline or epoch per node (two leaders = page at once), write probe from the client side, time since last drill and last restore.
