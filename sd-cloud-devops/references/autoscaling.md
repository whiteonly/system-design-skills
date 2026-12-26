# Autoscaling

## The control loop

Every autoscaler is a feedback loop: measure, compute, act, wait. Its quality depends on two things: whether the metric is **proportional to load and falls when capacity is added**, and how long the **lag** is between load arriving and capacity serving it.

```
lag = metric delay + evaluation period + node provisioning + image pull + app start + warm-up + LB registration
      15-60 s        15-60 s             30-120 s            5-60 s       5-60 s      0-300 s    5-30 s
```

Reactive scaling cannot help with a spike shorter than the lag. Below that you need headroom, queueing, load shedding or prediction.

### Headroom formula
If load can grow by factor `g` within one lag, and you must survive losing one of `z` zones:

`target utilisation <= 1 / (g x z/(z-1))`

Example: growth of 30% during a 3 minute lag, 3 zones: 1 / (1.3 x 1.5) = 0.51, so target about 50%. If the traffic is flat and zonal loss is covered elsewhere, 1 / 1.3 = 77%. The lag is what you pay for: halving start-up time raises the safe target and cuts the bill.

## Which signal to scale on

| Workload | Signal | Avoid |
|---|---|---|
| CPU-bound HTTP | CPU utilisation, or requests per second per instance | |
| IO-bound HTTP (waits on others) | **Concurrency per instance** (in-flight requests) | CPU: stays low while threads run out |
| Fixed worker pool (Puma, Gunicorn, PHP-FPM) | Queue wait time or busy workers | CPU |
| Queue consumers | Backlog per worker, or **age of oldest message** | Raw queue length |
| Kafka consumers | Lag in seconds; capped by partition count | More replicas than partitions: they idle |
| Stateful store | CPU plus disk, slowly | Fast oscillation; rebalancing costs load |
| GPU inference | Queue depth, batch size, KV-cache use | GPU utilisation: near 100% at low throughput |

Do not scale on **latency** alone: a slow dependency raises latency, adding instances does not lower it, and the extra instances hit the dependency harder. Do not scale on **memory** for runtimes that never return it.

Square's [Autoscaling Based on Request Queuing](https://medium.com/square-corner-blog/autoscaling-based-on-request-queuing-c4c0f57f860f) is on the queue-wait signal; Pinterest's [Auto scaling Pinterest](https://medium.com/@Pinterest_Engineering/auto-scaling-pinterest-df1d2beb4d64) covers a large web fleet.

## Reactive policies

- **Target tracking**: keep metric M at T. The default choice.
- **Step scaling**: bigger breach, bigger step. Useful for known steep ramps.
- **Simple scaling with cooldown**: legacy; it is blind during cooldown.
- **Scheduled**: known peaks (market open, sale start). Raise the *minimum*, and let the reactive policy stay on.

Asymmetry rule: **scale out fast, scale in slowly.** Being short costs an outage; being over costs minutes of compute.

### Kubernetes HPA
`desired = ceil(current x metric / target)`; with several metrics, the largest wins.

Example: 10 pods at 90% of request, target 60%: ceil(10 x 90/60) = 15. Utilisation is relative to the *request*, so wrong requests give wrong scaling.

Behaviour (docs checked December 2026): 15 s sync, 10% tolerance by default, not-ready pods treated conservatively. Default scale-up has no stabilisation and may add 100% or 4 pods per 15 s, whichever is larger. Scale-down uses the highest recommendation of the last 300 s, and then may remove everything above it at once. Scale to zero works for object and external metrics; docs state its gate is on by default in current releases, but check older clusters.

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: checkout }
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: checkout }
  minReplicas: 6
  maxReplicas: 60
  metrics:
  - type: ContainerResource            # ignores sidecar CPU
    containerResource:
      name: cpu
      container: app
      target: { type: Utilization, averageUtilization: 60 }
  - type: Pods
    pods:
      metric: { name: http_inflight_requests }
      target: { type: AverageValue, averageValue: "20" }
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 600
      policies: [{ type: Percent, value: 10, periodSeconds: 60 }]
```

- Remove `replicas` from the Deployment manifest, or each deploy resets the count.
- Do not run VPA in auto mode and HPA on the same CPU or memory metric; they fight. VPA for memory with HPA on requests per second is fine.
- `maxReplicas` is a safety cap against runaway cost and against overwhelming the database. Compute it: a database allowing 500 connections with a pool of 10 per pod caps you at 50 pods, minus admin reserve and rollout surge.
- KEDA adds event sources (SQS, Kafka, cron, Prometheus) and 0-to-1 activation, then drives an HPA.

### Node scaling
| | Cluster Autoscaler | Karpenter (or provider auto-provisioning) |
|---|---|---|
| Unit | Predefined node groups | Any instance type meeting pod constraints |
| Trigger | Unschedulable pods, by simulation | Same, launches directly |
| Consolidation | Removes underused nodes | Also replaces with cheaper shapes |

Nodes are the slow part. Keep warm capacity with **pause pods**: low-priority placeholders that real pods evict instantly, while replacement nodes boot in the background. To hold one spare 4-vCPU node, run placeholders requesting about 3.5 CPU in total at negative priority.

Scale-in blockers: PDBs with no slack, pods without a controller, local storage, `safe-to-evict: "false"`.

## Queue-based scaling

Little's law gives the workers needed to keep up; add the drain term for the backlog.

`workers = (arrival_rate + backlog / drain_time) x service_time / target_utilisation`

Example: 200 msg/s arriving, 0.25 s each, backlog 60,000, drain within 600 s, 80% target. (200 + 100) x 0.25 / 0.8 = 93.75, so 94. In steady state: 200 x 0.25 / 0.8 = 62.5, so 63.

On AWS the documented metric is *backlog per instance* = visible messages / running instances, compared with acceptable backlog = max latency / service time. For a 60 s latency target and 0.25 s per message, that is 240 messages per single-threaded worker.

Pitfalls:
- **CPU misleads in both directions when a downstream fails.** If consumers *block*, CPU drops, the scaler removes workers and the backlog grows. If they *retry*, CPU rises without progress, the scaler adds workers, and those retry too, until the fleet is at its maximum. The fix for the second case is exponential backoff in the consumer, driven by recent failures: sleeping workers use no CPU, so the scaler stays still until the dependency recovers.
- **Averages hide broken workers.** One dead machine at 0% beside one at 100% averages 50%, below target, so nothing is added. The smaller the group, the worse. Replace unhealthy machines by a health check, and take instances that report no work out of the average.
- **Killing busy workers on scale-in.** Use graceful drain, visibility timeout longer than processing time, scale-in protection while busy, idempotent handlers.
- **Poison messages** look like load. Dead-letter them.
- Backlog age is the right alert, whatever you scale on.

**Case: Spotify event delivery ([2017](https://labs.spotify.com/2017/11/20/autoscaling-pub-sub-consumers/)).** Over 300 event types, from under one event an hour to 300,000 a second, each with its own topic and its own consumer group scaled on CPU. CPU tracked load well in normal running; the retry spiral and the zombie-machine average above are both from this system. Two more lessons: background daemons used about 2 of each machine's 4 CPUs, and adding one shifted the CPU baseline enough to upset the scaler, so cap daemon CPU or measure the application alone. And default health repair recreated machines under the *same name*, which the configuration system then refused to register.

**Case: Yelp order workflows ([2019](https://engineeringblog.yelp.com/2019/06/autoscaling-aws-step-functions-activities.html)).** Workers for Step Functions activities are scaled on *time waiting for a worker* (`ActivityScheduleTime`), because the step timeout covers waiting plus execution: a long wait leaves less time to run, causes retries, and can time out the whole order. One alarm scales up repeatedly until the wait is normal; another scales down slowly, with a cool-off and long evaluation. About 11 activities handled about 2 million tasks a week, at roughly 34% less compute than static peak sizing. For rollout they started with min and max close together and widened the gap. Set the scale-down threshold above zero, since some wait remains even when idle. They also reject late or duplicate alarm messages, because alarms arrive through a queue.

## Predictive scaling

Forecast load from history (daily and weekly shape), convert it into capacity, and provision one lag ahead. It fits when load is cyclical, ramps are steep and start-up is slow. Netflix's [Scryer](https://medium.com/netflix-techblog/scryer-netflixs-predictive-auto-scaling-engine-a3f8fc922270) is the well-known early system.

- Use it as a **floor**, with reactive scaling on top: `capacity = max(predicted, reactive)`. A wrong forecast then costs money, not availability.
- Forecast *demand* (requests), not CPU. CPU depends on the fleet and the code version.
- Guard against learning from outages: a day at zero traffic must not become next week's plan.
- Run in forecast-only mode for two weeks and measure under-prediction, which is the harmful side.
- Events break seasonality. Take a calendar input for launches and holidays.

AWS offers it natively for Auto Scaling groups. A cron-based KEDA trigger captures most of the value for a plain daily pattern.

## Vertical and stateful scaling

- **VPA** or in-place resize suits singletons and memory-shaped workloads. Restarts, where needed, limit it.
- **Databases**: adding a node means moving data, which adds load when you are already loaded. Scale early (50-60% CPU), step slowly, cool down for tens of minutes. With storage-compute separation (Bigtable, Aurora, Snowflake) nodes own no data, so scaling is much cheaper, though not free: Spotify measured about 20 minutes for a Bigtable cluster to settle after a resize. Its [autoscaler (2018)](https://labs.spotify.com/2018/12/18/bigtable-autoscaler-saving-money-and-time-using-managed-storage/) is a good rule set for any such store, in priority order: stay inside min and max; keep enough nodes for the *data* (then 2.5 TB per SSD node, at most 70% full); hold average CPU near 70%; above 90% add a fixed emergency step; resize rarely, and least of all downwards. In its example a cluster that would sit at 80 nodes averaged about 50. It could not catch batch jobs that start at full load, so jobs announce themselves first and ask for extra nodes. Check the provider's built-in autoscaling and current per-node limits before building this.
- **Caches**: scale-in removes hit rate, and the misses land on the database. Do it slowly, off-peak.
- **CI runners**: queue-wait driven, ephemeral. See [ci-cd.md](ci-cd.md).

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Flapping | Metric noise, symmetric policy, target too near current | Stabilisation window, wider tolerance, slower scale-in |
| Scales out, errors rise | Database connections, downstream rate limit, IP exhaustion | Cap max; pooler; scale the real bottleneck |
| Stuck at max | Retries burning CPU against a failed dependency, wrong max | Alert at 80% of max; shed load |
| Stuck below need | Quota, no instance capacity in zone, Pending pods | Diversify types and zones; pre-request quotas |
| Scaled in during an outage | Traffic could not arrive, so load looked low | Hold on missing metrics; slow scale-in; sane minimum |
| New instances die and are relaunched | Health check shorter than boot | Startup probe or grace period |
| Thundering cold caches | Many new instances at once | Warm-up before ready; LB slow start |
| Bill spike | Bot traffic or a retry loop scaled for | Budget alert, max, rate limits |

Outage recovery rule: when traffic returns after an incident it returns all at once, to a fleet that has shrunk. Pin the minimum to pre-incident size before reopening.

**Load-test the scaler, not only the service**: ramp at 2x the steepest observed slope and record the lowest headroom and the errors.

**Simulate policy changes before shipping them.** A scaler shows its bugs only in production, so replay history through the new policy and count the minutes in which demand would exceed capacity. Yelp's [Clusterman (2019)](https://engineeringblog.yelp.com/2019/02/autoscaling-mesos-clusters-with-clusterman.html) keeps per-minute, unaveraged metrics for up to two years for this. It caught several bugs before release and gave about 10% savings on the test cluster (100,000 tests, run about 400 times a day). Ordinary monitoring that averages old data hides the peaks this needs.

The second idea there is **a signal per workload, owned by the team that runs it**: the default follows CPU, memory and disk, the test cluster follows the number of developers waiting for tests, the Spark cluster follows jobs in flight and what they asked for. The core scaler only adds up the requests. KEDA scalers give the same split on Kubernetes.

### Instance refresh
Fleets also need replacing for new images. Palantir's [Bouncer](https://medium.com/palantir/bouncer-simple-aws-auto-scaling-rollovers-c5af601d65d4) addressed Auto Scaling group rollovers; ASG instance refresh now does the common case. Surge first, wait for health, then terminate.

## What to monitor
Desired vs actual vs max; time from trigger to first request served; Pending pod age; scaling events per hour; utilisation at peak and trough; fraction of time at max; cost per 1,000 requests.

## Going deeper
- [Autopilot at Google](https://dl.acm.org/doi/pdf/10.1145/3342195.3387524) (EuroSys 2020) for vertical scaling from usage history.
- [Autoscaling Jenkins at Trivago](http://tech.trivago.com/2017/02/17/your-definite-guide-for-autoscaling-jenkins/) for build fleets.
- HPA source: `pkg/controller/podautoscaler/replica_calculator.go` settles arguments about missing metrics.
- Theory: control theory for computing systems (Hellerstein), queueing (M/M/c) for why utilisation above ~80% hurts. See `sd-core-principles`.
- [AWS auto scaling lessons](https://medium.com/@BotmetricHQ/top-11-hard-won-lessons-learned-about-aws-auto-scaling-5bfe56da755f).
