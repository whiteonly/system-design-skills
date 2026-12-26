# Cloud cost control

`bill = usage x rate`. Engineers control usage; finance and the platform team control rate. Fix usage first, since committing to waste locks it in.

Prices are US examples to show proportions. Those marked * were checked in December 2026; verify the rest.

## Method

1. **See it.** Turn on the detailed billing export (Cost and Usage Report or equivalent), and split by account, service, usage type and tag. Target over 90% allocated.
2. **Rank.** Usually compute, database, storage, data transfer and observability make up nearly everything. Ignore the long tail.
3. **Find a unit**: cost per order, per tenant, per 1,000 requests. A bill that grew 40% while orders grew 60% is good news.
4. **Act** in the order below.
5. **Hold it**: budgets, anomaly alerts, an owner per line, cost in design reviews.

## Reduction techniques, in order of payback

| Step | What | Typical effort | Watch out |
|---|---|---|---|
| 1. Delete idle | Unattached disks, old snapshots, idle load balancers, forgotten environments, unused IPs | Hours | Check the owner and take a snapshot first |
| 2. Schedule off | Non-production nights and weekends: 50 of 168 hours used is **70% off** | Days | Stateful restarts; on-call access |
| 3. Rightsize | Match p95 use; lower Kubernetes requests; newer generations; Arm | Days | Memory is not in default EC2 metrics |
| 4. Autoscale | Follow the daily curve | Weeks | [autoscaling.md](autoscaling.md) |
| 5. Storage tiers and expiry | Lifecycle rules, log retention, compression | Days | Retrieval fees, minimum durations, small objects |
| 6. Cut data transfer | Endpoints, zone affinity, CDN, compression | Weeks | |
| 7. Commit | Savings Plans, Reserved Instances, CUDs | Hours | Only for the baseline left after 1-6 |
| 8. Spot | Interruptible capacity | Weeks | Up to about 90% off, with 2 minutes' notice on AWS and 30 s on GCP and Azure |
| 9. Re-architect | Different database, serverless to containers or back, caching | Months | Needs a unit-cost case |

### Commitments
Break-even utilisation is `1 - discount`. A 30% discount pays off if you use the commitment more than 70% of the time. Commit to about the *minimum* hourly use over the past month, buy in quarterly slices so expiry dates are staggered, and prefer flexible types (compute savings plans) while architecture is moving.

Example: baseline 100 units per hour, peak 180. Commit to 90 at 30% off, burst on demand and spot. Commit to 150 and the troughs waste 50 units.

### Spot safely
Stateless or checkpointed work, 10+ instance types over all zones, a capacity-optimised allocation strategy, drain on notice, on-demand base for the minimum. Expected loss per interruption is half the checkpoint interval: with 20-minute checkpoints, 10 minutes of work.

## Hidden costs

| Trap | Mechanism | Fix |
|---|---|---|
| **Free tier surprises** | Only some services, sizes and time limits. AWS changed new accounts to a credit-based plan in 2025 (recalled) | Budget alarm at $1 on day one |
| **Public IPv4** | $0.005/h for *every* public address, used or idle*: $3.65 a month each | Private subnets, shared LB, IPv6 |
| **Load balancers** | Hourly even with no traffic, plus capacity units | One ALB with host rules, not one per service |
| **Unattached volumes** | Billed by provisioned GB, whether attached or not; stopped instances still pay for disks | Delete-on-termination, weekly sweep |
| **Orphaned snapshots** | Outlive their volume | Lifecycle manager |
| **Object request charges** | Millions of small GET/PUT/LIST cost more than storage | Batch into larger objects, cache |
| **Incomplete multipart uploads** | Invisible parts billed as storage | Lifecycle rule: abort after 7 days |
| **Old object versions** | Versioning keeps everything | Expire noncurrent versions |
| **Egress to internet** | About $0.09/GB at first tier, 100 GB a month free*; ingress is free | CDN, compression |
| **Cross-AZ** | About $0.01/GB in each direction | Zone-aware routing |
| **NAT processing** | $0.045/GB* on top of transfer | Gateway endpoints |
| **Log ingestion** | About $0.50/GB for CloudWatch | Sample, drop debug, tier |
| **High-cardinality metrics** | Priced per series | Limit labels; `sd-observability` |
| **KMS and API calls** | Per request | Bucket keys, caching |
| **Extended support** | Old database and Kubernetes versions billed at a premium | Upgrade on time |

> **Source correction.** Five Elastic IPs per region is a default *quota*, not a free allowance. Since February 2024 AWS charges for all public IPv4 addresses, including those in use.

### Worked: small objects
100 million objects of 10 KB written per month. Storage: 1,000 GB x $0.023 = $23. PUTs: 100 million / 1,000 x $0.005 = **$500**. Packing 100 per object: 1 million PUTs = $5.

### Worked: cross-AZ chatter
Services spread evenly over 3 zones with random routing send 2/3 of calls to another zone. 100 TB a month east-west: 66,667 GB x $0.02 (both directions) = $1,333. With zone-preferred routing most of it disappears. Kafka is the same story: replication across 3 AZs sends each byte to 2 other zones, and consumers add 2/3 of a crossing each unless they fetch from the closest replica.

### Worked: log cost
500 pods x 50 lines/s x 300 bytes = 7.5 MB/s = 648 GB a day = 19,440 GB a month. At $0.50/GB: **$9,720 a month**. Dropping health-check and debug lines (often half) saves more than most rightsizing projects.

## Kubernetes cost
Pay for nodes, waste through the gap: `node capacity > requested > used`.
- **requested > used**: over-sized requests. Usually the largest gap; VPA recommendations.
- **capacity > requested**: bin-packing. Consolidation, matching shapes, fewer blocking PDBs.
- Allocate shared cost by max(request, usage) with OpenCost, and show system overhead as its own line.

Example: 60% requested of capacity and 35% used of requested gives 21% real utilisation. Raising these to 85% and 60% gives 51%, so the same work needs 21/51 = 41% of the nodes.

## Architecture choices with a cost shape
| Pattern | Cost follows | Best when |
|---|---|---|
| Serverless per request | Requests x duration | Spiky, low duty |
| Provisioned | Peak | Steady |
| Serverless databases | Usage, at a higher unit price | Variable; dev environments |
| Multi-region active-active | About 2x plus replication | Availability demands it |
| Managed vs self-run | Premium vs salaries | Self-run needs real scale. At $150,000 per engineer per year, half a person is $6,250 a month: compare with the premium |

Cloud exit makes sense for large, steady, bandwidth-heavy workloads with operations skill at hand; include staff, spares, refresh and lead times in the sum.

## Organisation (FinOps)
Showback before chargeback. Engineers see their service's cost weekly beside its SLO. Enforce tags at creation by policy (`owner`, `service`, `env`), because retrofitting fails. Review the top 10 movers weekly. Set anomaly alerts by *rate of change*, since a leak found after a day costs 1/30 of one found on the invoice.

Guardrails against runaway spend: max sizes on all autoscalers, concurrency caps, quotas in sandboxes, expiry tags. Budgets alert; they do not stop spending by default.

Do not cut: backups, the N+1 capacity that survives a zone loss, audit logs. Label them as insurance, so they are not mistaken for waste.

## Going deeper
- FinOps Foundation framework; FOCUS billing schema; AWS Cost and Usage Report with Athena for real analysis.
- Measured savings from following the load curve, both in [autoscaling.md](autoscaling.md): Yelp's order workers used about 34% less compute than static peak sizing (2019); one Spotify Bigtable cluster averaged about 50 nodes instead of 80 (2018).
- Papers: "The Datacenter as a Computer" (Barroso et al.) for TCO; "FinOps" book (Storment, Fuller).
