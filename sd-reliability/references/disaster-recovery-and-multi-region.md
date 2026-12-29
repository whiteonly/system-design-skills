# Disaster recovery and multi-region

## High availability is not disaster recovery

HA handles expected component failures automatically, within a site. DR handles losing the site, the data or the control of it: region outage, deleted database, ransomware, a bad migration, a closed cloud account. Replication does nothing for the last four, because it copies the damage in milliseconds. You need both.

A plan needs three kinds of measure: *prevent* (hardening, config checks), *detect* (know that it happened) and *correct* (restore). Begin with a business impact analysis that ranks processes by cost of loss ([Google Cloud's overview](https://cloud.google.com/learn/what-is-disaster-recovery)).

Source correction: the overview says that the cloud makes a disaster recovery site unnecessary. It makes *owning* one unnecessary. You still need a second place with its own data, quota, credentials and tested procedure, and a region or account in the same cloud does not cover losing that cloud account.

## RTO and RPO

- **RTO**: longest acceptable time from interruption to service restored.
- **RPO**: most data, measured in time, that may be lost.
- **RTA/RPA**: what a drill actually achieved. Only these are facts.
- **MTPD**: when the business itself is in danger. RTO must be well inside.

Set them per business process, by asking what an hour of outage and an hour of lost data cost. Dependencies inherit: if checkout has an RTO of 15 min, so do its database, secrets, DNS and identity provider.

**RTO is a sum:** detect + *decide* + provision + restore data + replay + reconfigure + verify. Deciding is often the longest, when nobody is authorised to declare a disaster. Name that person, a deputy, and the criteria.

**Restore, worked.** 10 TB at an effective 500 MB/s is `10,000,000 / 500` = 20,000 s = 5.6 h, before log replay, index checks and warm-up. If RTO is 4 h, restoring that database is not a strategy: shard it, keep a warm replica, or restore critical tables first.

**RPO, worked.** Backups every 6 h that take 1 h, then are copied away: the worst case is a failure just before a copy completes, so about 7 h lost, not 6. With log shipping every 5 min: about 5 min plus copy time. Asynchronous replication: the lag at that instant, which is worst under the load that tends to precede failure. 20 MB/s of writes at 30 s lag is 600 MB lost.

## Strategies

| Strategy | Second site holds | Typical RTO | Typical RPO | Rough extra cost |
|---|---|---|---|---|
| Backup and restore | copies of data, infrastructure as code | hours to days | hours (minutes with log archiving) | 5-10% |
| Pilot light | live replicated data; compute defined but off | tens of minutes to hours | seconds to minutes | 10-25% |
| Warm standby | scaled-down running copy | minutes | seconds | 25-60% |
| Hot / multi-site active | full capacity serving traffic | seconds to minutes | near zero, zero only if synchronous | 100%+ |

Costs are rough orientation; price your own. In older data centre language a cold site has space, power and basic infrastructure, a warm site has equipment, and a hot site has equipment and current data.

Pilot light and warm standby differ in one test: can it serve a request *now*? Warm can, at reduced scale. Pilot light has to start things first, so it depends on the cloud's control plane and on spare capacity in the target region at the moment everybody else wants it. Reserve capacity, or accept the risk explicitly.

Choose per tier:

| Tier | Example | Strategy |
|---|---|---|
| 0 | identity, DNS, network, secrets | active in both; others need it first |
| 1 | checkout, ledger | warm or active |
| 2 | catalogue, search | pilot light; rebuild index |
| 3 | reports, internal tools | backup and restore |

## Backups that restore

- 3-2-1-1-0: 3 copies, 2 kinds of storage, 1 off site, 1 immutable or offline, 0 errors in restore tests.
- Different *account* and credentials from production, with object lock. An attacker or script with production admin must not be able to delete them.
- Point-in-time recovery: base backup plus continuous log. It is the answer to "someone ran DELETE without WHERE at 14:03".
- Retention longer than the time to notice damage: ransomware and silent corruption may be weeks old.
- Consistency across stores: a database restored to 14:00 and object storage at 14:20 disagree. Define the order (blobs first, then the rows pointing to them) and a reconciliation job.
- Include config, secrets, KMS keys, DNS zones, dashboards, CI. An encrypted backup without its key is noise.
- **Restore automatically every week** into an empty account, run integrity queries, and record the duration. A backup never restored is a hope.

A deliberately delayed replica (say 1 h) gives a fast way out of logical errors.

## Runbook skeleton

```
0  Declare: who may, criteria (e.g. region error rate >50% for 10 min and no ETA)
1  Freeze: stop deploys, scaling-in, batch jobs
2  Data: record replication position; decide on loss; FENCE the old primary; promote
3  Capacity: scale the target to 100%, check quota
4  Dependencies in tier order; smoke test each
5  Traffic: 1% -> 10% -> 100%
6  Verify: user journeys, not host checks
7  Communicate: status page (hosted elsewhere), customers, regulator deadlines
8  Reconcile: writes stranded in the old region
9  Return: rebuild as replica, planned switch
```

Keep it reachable when the wiki, SSO and chat are down.

### Drills

| Level | What | How often |
|---|---|---|
| Tabletop | talk through | quarterly |
| Restore test | automated | weekly |
| Component failover | database, zone | monthly |
| Region evacuation | real traffic | two to four times a year |
| Unannounced | no warning | when the above are boring |

What real programmes report:
- [FreeAgent (2017)](http://engineering.freeagent.com/2017/02/06/ha-infrastructure-without-breaking-the-bank/) had its second site in 2013 but first drilled a production failover in March 2015, then quarterly. Grade yourself by what you have *done*: its audit put real recovery at days, while the plan aimed higher.
- Zendesk Chat ([talk abstract, 2017](https://www.usenix.org/conference/srecon17asia/program/presentation/liu_zehua); the talk was not read) found that real failovers brought application surprises and long maintenance, so it built a way to test inside the DR environment. The question to settle first: may DR databases accept test writes besides replication? If yes, plan how to discard them and rebuild the replica.

Not opened here: [Quora](https://quoraengineering.quora.com/Ensuring-Quoras-Resilience-to-Disaster), [Walmart](https://medium.com/walmartlabs/business-continuity-disaster-recovery-in-the-microservices-world-ef2adca363df).

## Multi-region

### Should you?

Reasons that hold: the law (data residency), latency for distant users, or a business that cannot accept a rare regional outage of some hours. Reasons that do not: "for scale", or "for five nines" while deploys still cause most outages. Multi-zone in one region plus tested cross-region backups is right for most. Multi-region adds roughly double the infrastructure, cross-region transfer fees, and a consistency question in every feature from then on.

Physics: light in fibre covers about 200,000 km/s, so 5,000 km costs at least 50 ms round trip, commonly 70-90 with real routes. Synchronous replication adds that to every commit.

### Data patterns

| Pattern | Writes | Reads | On region loss | Cost |
|---|---|---|---|---|
| Read local, write global | one home region | local, stale | promote; lose the lag | remote writers pay the round trip |
| Read local, write partitioned | home region per user | local for own data | move that share of users | needs a user-to-region directory; cross-partition work is hard |
| Read local, write local | any region | local | nothing to promote | conflicts; last write wins drops data |
| Consensus across 3+ regions | majority | leaseholder or bounded stale | automatic, RPO 0 | a cross-region round trip per write |

Partitioned is the usual best answer for user data: single writer per key, low latency, and a region failure hits only its share. Consensus fits small critical data such as routing, uniqueness and account identity. [Riot on globalizing player accounts](https://technology.riotgames.com/news/globalizing-player-accounts) is a case about that last kind. Replication mechanics: sd-data-scaling and sd-consistency-transactions.

Traps: unique usernames (need one authority), auto-increment ids, sessions stored in one region, cron jobs that run in all, caches not invalidated across regions, and read-your-writes after a user is moved.

### Traffic

DNS steering (TTL 30-60 s, but some resolvers and clients hold longer), anycast (moves in seconds, not by user), or a global proxy. Prefer health signals pushed as *data* (a record in a highly available data plane) to calls to a control-plane API during a disaster: the management API may live in the failed region. DNS limits are worked out in [redundancy-and-failover.md](redundancy-and-failover.md); more in sd-traffic-management. [Netflix's active-active design](https://netflixtechblog.com/active-active-for-multi-regional-resiliency-c47719f6685b) was not opened here.

Questions before moving users, after a [Bing talk abstract (2016)](https://www.usenix.org/conference/srecon16/program/presentation/heady): Are the sites really identical? Does any flow need two calls to reach the same site? What does the user see at the moment of the shift, and can the client hide it or must they reload?

### Capacity

Same formula as zones: with 2 regions each must be able to take 100%; with 3, each runs at up to 66%. Evacuated users arrive with cold caches, so raise the cache fill protections first. Ramp by share.

### Keep regions independent

The most common reason a second region does not help is a hidden call to the first: global identity, a config store, a container registry, a feature flag service, a queue. Find them by blocking inter-region traffic in a test. Deploy one region at a time with bake time, because a simultaneous global push defeats all of it.

### Kafka across regions

Asynchronous mirroring (MirrorMaker 2, vendor replicators) gives a small RPO. Offsets differ between mirrored clusters unless the tool preserves them, so consumers need translated offsets or timestamps and must tolerate repeats: [idempotency](idempotency.md). Active-active aggregates topics from both sides with a region prefix to avoid loops.

Order holds only inside one partition of *one* cluster. That fact decides the design, as [eBay Motors (2020)](https://tech.ebayinc.com/engineering/resiliency-and-disaster-recovery-with-kafka/) found when comparing options with MirrorMaker 2:

| Option | Keeps | Breaks |
|---|---|---|
| Active-active, prefixed topics, consume both | all data, local writes | versions of one key arrive from two regions in any order; with compaction an old value can come back after a delete |
| Write to one global region, read locally | order | remote writes; services in both regions process each event, so paid third-party calls double; last events lost on failure |
| Active-passive | order, simplicity | idle cluster; consumers need code to translate offsets and a restart at failover |
| Active-active plus a stream job that reorders by a version in the event | order, local writes | added latency and cost; memory of deletes expires |

Put a version number in every event from the start, since timestamps from two regions do not order reliably. And ask whether one region over three zones is enough: often it is.

Not opened here: [Uber](https://eng.uber.com/kafka/).

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Standby will not start | config drift | same pipeline deploys both; send it real traffic |
| Failover done, users still down | DNS cache, hard-coded endpoints | proxy layer; test real clients |
| Second region collapses | capacity or cold cache | reserve, ramp |
| Quota error while scaling | limits never raised there | match quotas, check monthly |
| Balances disagree afterwards | stranded writes | fence first; keep the old log; reconcile |
| Nobody dared to fail over | loss unknown, authority unclear | show lag live; pre-approve criteria |

## What to monitor

Replication lag as an estimate of present RPO; age of the last good backup and last *verified* restore; restore duration trend; days since a failover drill; config, version and quota drift between regions; cross-region calls on the critical path (target 0).
