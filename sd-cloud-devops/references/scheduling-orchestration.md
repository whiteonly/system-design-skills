# Cluster scheduling, distributed cron and workflow orchestration

Three different problems share the word "scheduling":

| Problem | Question | Examples |
|---|---|---|
| Cluster scheduling | *Where* does this run? | Kubernetes, Borg, Twine, Peloton, YARN, Slurm |
| Time scheduling | *When* does this run? | cron, CronJob, EventBridge Scheduler, Quartz |
| Workflow orchestration | *In what order*, with what recovery? | Airflow, Dagster, Temporal, Step Functions |

## Cluster management

A cluster manager turns machines into one pool: placement, health, rollout, quota.

Scheduler designs:
- **Monolithic** (Borg, Kubernetes default): one scheduler sees everything. Good placement; throughput is bounded.
- **Two-level** (Mesos): a resource manager *offers* resources to per-framework schedulers. Flexible, but each framework sees only its offers, so it cannot reason about preemption or global fit. Netflix's [Fenzo](https://medium.com/netflix-techblog/fenzo-oss-scheduler-for-apache-mesos-frameworks-5c340e77e543) was a scheduling library for this model.
- **Shared state** (Omega): several schedulers work on a copy of cluster state and commit with optimistic concurrency. Conflicts are retried.

Objectives conflict: tight bin-packing (cost) vs spreading (availability), fairness vs utilisation, placement quality vs decision speed. Multi-resource fairness is usually Dominant Resource Fairness: equalise each user's largest share across resource types.

Amazon ECS is a shared-state design you can use as a service. Its [2015 write-up](https://www.allthingsdistributed.com/2015/07/under-the-hood-of-the-amazon-ec2-container-service.html) describes a Paxos-based journal in which a write commits only if nothing changed since the writer last read, so two schedulers claiming the same memory cannot both win and nothing is ever locked. Placement logic is separate from the state store, so a customer can bring their own scheduler: Hailo wrote one that placed by service priority, because fixed partitions per microservice had left machines underused.

### Raising utilisation
Two methods, and server size decides between them:
- **Overcommit**: stack latency-critical and batch work on the same machine, with priorities, and evict batch when services need the room. Uber's [Peloton](https://eng.uber.com/peloton/) targeted such mixes. It needs big machines, priority tiers and isolation (CPU weights, cache and memory bandwidth), or tail latency suffers.
- **Elastic whole machines**: shrink online services at night and lend the emptied servers to batch, with quick recall on a spike. Meta relied mainly on this ([Twine, 2019](https://engineering.fb.com/data-center-engineering/twine/)), because its fleet is power-limited and built from small servers that one large service can fill, leaving little to overcommit.

With Kubernetes on cloud VMs the second method is the cluster autoscaler plus a batch queue; try it before tuning co-location.

### What changes at very large scale
**Do not tie a control plane to a physical cluster.** Until Meta decoupled them, one scheduler per network cluster meant jobs could not move when a cluster was retired, and servers sat idle for months ([2019](https://engineering.fb.com/data-center-engineering/twine/)). The fix has two parts: a separate broker that records which scheduler currently owns each server, and a scheduler sharded *by job* behind a proxy, so users still see one control plane per region while one bad shard affects only part of it. The same post is honest about pace: eight years in, about 20% of servers were in the shared pool.

**Let stateful applications veto disruption.** A scheduler can count healthy tasks but not healthy replicas of a shard. Twine asks a per-service controller before it restarts, moves or updates a container; the controller may delay or reorder, and planned maintenance goes ahead anyway at a deadline. Kubernetes PDBs only count pods, so a database needs an operator to supply the same judgement. The hardest case, ZooKeeper on the platform that depends on it, is in [kubernetes-workloads.md](kubernetes-workloads.md).

**Let the system choose regions.** In Meta's [global reservations (2022)](https://engineering.fb.com/2022/09/06/data-center-engineering/viewing-the-world-as-a-computer-global-capacity-management/) an owner asks for N servers that survive the loss of any one region, and a solver places them. With `r` equal regions each holds `N/(r-1)`, so the spare share is `1/(r-1)`: 300 servers need 450 over 3 regions (50% spare) but 330 over 11 (10%). This suits latency-tolerant services that can move alone. Latency-sensitive ones must move together with their callers, so there the *traffic source* is shifted, in a fixed order: add capacity, add replicas, shift traffic, remove replicas, reclaim. The post calls the work 1% finished.

**Automate hardware repair.** For scale: 100,000 servers at an assumed 3% annual failure rate is 3,000 a year, about 8 a day. Meta's [2020 pipeline](https://engineering.fb.com/2020/12/09/data-center-engineering/how-facebook-keeps-its-large-scale-infrastructure-hardware-up-and-running/) escalates by cost: a periodic checker raises an alert, an auto-remediator tries scripted fixes, a second tool reflashes firmware or reimages, and only then does a technician get a ticket. Copy two details: a rate limit on machines under repair at once, so a faulty detector cannot drain the fleet, and cheap repairs (reboot, firmware) tried before physical ones. A warning too: logging corrected memory errors through the older interrupt stalled every core, for up to hundreds of milliseconds, so health checking can itself cause tail latency.

Mesos-era tools remain in the links as history. New systems should start from Kubernetes plus a batch layer (Kueue, Volcano), or Slurm for HPC.

## Distributed cron

Single-host cron fails quietly: the host dies and nothing runs, and nobody is told. Distributing it raises the central question: **on uncertainty, skip or run twice?**

You cannot have exactly-once *launching*: a scheduler can crash after starting the job and before recording it. Choose per job:

| Job | Prefer | Because |
|---|---|---|
| Send newsletter, charge cards | Skip, then alert | Duplicate is worse; or make it idempotent with a key |
| Garbage collection, cache refresh | Skip | Next run covers it |
| Payroll, ledger close, daily export | Run, idempotently | Missing is worse |

If nobody has decided, default to skipping, as Google does: an owner who is told about a skipped run can start it, but a newsletter sent twice cannot be recalled.

### Reference design
Google's [Distributed Periodic Scheduling](https://landing.google.com/sre/sre-book/chapters/distributed-periodic-scheduling/) chapter (2015-2017) is the text to know:
1. Three replicas per datacenter, in separate power domains, elect a leader through Paxos. Only the leader launches. Failover must finish within a minute, the smallest cron interval, so replicas are hot.
2. Before launching, the leader commits "starting run X" to a quorum and waits; after launching, it commits "finished launching X". The second record means *attempted*, not *succeeded*.
3. A new leader finds runs with a start and no end record and must resolve them. That needs either idempotent launches or **deterministic names** (`job-2026-12-26T0200`) that the cluster manager can look up. The scheduled time must be in the name: a short job may start *and finish* during a slow failover, and without it the new leader cannot tell this run from the previous one.
4. A leader that loses leadership stops talking to the cluster manager at once.
5. State is small and kept inside the service, because cron should not depend on a storage system that many others can overload. Logs live on local disk and may be lost; snapshots are also copied to a distributed filesystem, because losing those means starting from nothing.

Simpler version with a database, good to thousands of jobs:

```sql
CREATE TABLE job_run (
  job_id text, scheduled_at timestamptz, status text, lease_until timestamptz, attempt int DEFAULT 0,
  PRIMARY KEY (job_id, scheduled_at)          -- one row per logical run: dedupe key
);
-- Worker claim. Many workers, no double claim.
UPDATE job_run SET status='running', lease_until=now()+interval '5 minutes', attempt=attempt+1
WHERE (job_id, scheduled_at) IN (
  SELECT job_id, scheduled_at FROM job_run
  WHERE scheduled_at <= now()
    AND (status='pending' OR (status='running' AND lease_until < now()))
  ORDER BY scheduled_at LIMIT 10 FOR UPDATE SKIP LOCKED)
RETURNING *;
```

The worker renews the lease and passes `attempt` as a **fencing token** to downstream writes, because a paused worker can wake after its lease has expired. For millions of timers, partition by time bucket and hash, and load only near-term buckets into memory (timer wheel).

### Surviving the loss of a zone
PagerDuty built its scheduler from Kafka (accept a task), Cassandra (store it) and identical workers, and [part 3 (2017)](https://www.pagerduty.com/eng/distributed-task-scheduling-3/) shows the settings that let each layer lose one of three sites:

| Layer | Setting | With one site down |
|---|---|---|
| Kafka: 6 brokers, 2 per site | 3 replicas, rack-aware; `acks=all`, `min.insync.replicas=2` | Two in-sync replicas remain, writes continue after leaders move |
| Cassandra: 5 nodes, 5 replicas | Quorum (3) writes and reads | 3 nodes remain; any quorum write had reached at least two sites |
| Workers | Partitions reassigned to the survivors | Half-done tasks run again, so tasks are idempotent |

Costs: a second site loss stops writes, and workers must run below two thirds of capacity (three sites, one lost). Writing only immutable rows avoids conflicts under last-write-wins with skewed clocks. "Site" here means zones close together; the post repeats Confluent's advice against stretching one Kafka cluster over distant regions.

### Details that cause incidents
- **Thundering herd at midnight.** Everyone writes `0 0 * * *`. Add stable jitter: `hash(job_name) mod window`. 5,000 jobs at 00:00 spread over an hour is 1.4 per second. Google added `?` to its crontab format, meaning "any value, system chooses by hash"; launches stayed spiky all the same, since many jobs truly need a fixed time. So cap concurrency as well.
- **Time zones and DST.** 02:30 local time may happen twice or never. Schedule in UTC, or define the rule explicitly.
- **Overlap.** A 10-minute job on a 5-minute schedule stacks up. Policy: forbid, replace or allow.
- **Catch-up.** After a 3-day outage, run 72 missed hourly jobs or only the latest? Decide in advance.
- **Silent non-execution.** Alert on absence: a dead-man's switch that fires when no success is seen within period + grace.

### Kubernetes CronJob
```yaml
spec:
  schedule: "17 2 * * *"
  timeZone: "Etc/UTC"
  concurrencyPolicy: Forbid
  startingDeadlineSeconds: 600     # without it, more than 100 missed runs stops scheduling
  successfulJobsHistoryLimit: 3
  jobTemplate:
    spec:
      backoffLimit: 2
      activeDeadlineSeconds: 3600
```
The docs state it creates a job *about* once per time; two or zero are possible.

Managed options: EventBridge Scheduler, Cloud Scheduler, Azure Logic Apps or Functions timers. They deliver at least once.

Case studies (not opened for this file): [Quora](https://quoraengineering.quora.com/Quoras-Distributed-Cron-Architecture), Airbnb's [Chronos](https://medium.com/airbnb-engineering/chronos-a-replacement-for-cron-f05d7d986a9d), [Nextdoor](https://engblog.nextdoor.com/we-don-t-run-cron-jobs-at-nextdoor-6f7f9cc62040).

Two traps from Stripe's use at about 50 job starts per minute ([article](https://stripe.com/blog/operating-kubernetes), late 2017): names over 52 characters failed silently, so check length and uniqueness in CI (current versions reject such names at creation; recalled), and schedules pile up at minute 0, so spread them. Stripe's engineers wrote a short in-house YAML format instead of raw manifests. A generator turned it into Kubernetes objects and, during the migration, into the old scheduler's format too, which let a job move back in minutes.

## Workflow orchestration

| Family | Model | State | Use for | Not for |
|---|---|---|---|---|
| Data orchestrators: Airflow, Dagster, Prefect, [Luigi](https://github.com/spotify/luigi) | DAG of tasks on data intervals | Metadata DB | ETL, ML pipelines, reports | Per-request workflows, sub-second latency |
| Durable execution: Temporal, Cadence, Restate, Lambda durable functions | Ordinary code, replayed from an event history | History per workflow | Orders, payments, onboarding, sagas | Bulk data movement |
| State-machine services: Step Functions, [Conductor](https://netflixtechblog.com/netflix-conductor-a-microservices-orchestrator-2e8d4771bf40) | JSON/DSL graph | Managed | Service glue, human approval, polyglot teams | Complex logic; the DSL becomes a bad language |
| Kubernetes-native: Argo Workflows, Tekton | Each step a pod | CRDs in etcd | CI, batch ML | Many thousands of tiny steps |

Luigi, from Spotify, works like `make`: a task counts as done when its output exists, and its file helpers write atomically so a crash cannot leave half a file that looks complete. That idea is worth copying in any orchestrator. It is still maintained, but choose Airflow or Dagster for new work that needs built-in schedules and run history.

Decision rule: triggered by *time and data*, use a data orchestrator. Triggered by *a user or event, one instance each*, use durable execution.

**Durable execution mechanism**: each step's result is appended to a history. After a crash another worker re-runs the function, and completed steps return recorded results. So orchestration code must be deterministic: no wall clock, random values or direct IO outside steps. Changing code under running workflows breaks replay; use versioning/patch markers. Histories are capped (Temporal about 50,000 events, Step Functions Standard 25,000; check docs), so continue-as-new for long loops. Steps still execute at least once: use idempotency keys.

Orchestration vs choreography and saga design: `sd-architecture-microservices` and `sd-consistency-transactions`.

## Airflow

Version note: Airflow 2 reached end of life in April 2026, and 3.x is current (3.4.1 when checked in December 2026). Airflow 3 moved task execution behind an API server, so workers no longer need direct metadata DB access, and it added DAG versioning. Use *assets* for data-aware scheduling (called datasets in 2.x).

Components: scheduler (creates runs, queues tasks), DAG processor (parses files), API server/UI, executor + workers, triggerer (async waits), metadata DB (the critical piece).

```python
from datetime import datetime, timedelta
from airflow.sdk import dag, task

@dag(
    schedule="@daily", start_date=datetime(2026, 1, 1), catchup=False,
    max_active_runs=1,
    default_args={"retries": 3, "retry_delay": timedelta(minutes=5),
                  "retry_exponential_backoff": True, "execution_timeout": timedelta(hours=1)},
)
def orders_daily():
    @task
    def extract(data_interval_start=None, data_interval_end=None) -> str:
        path = f"s3://raw/orders/dt={data_interval_start:%Y-%m-%d}/"
        export_orders(data_interval_start, data_interval_end, path)   # overwrites the partition
        return path                                                     # pass a pointer, not data
    @task(pool="warehouse")
    def load(path: str): merge_partition("orders", path)
    load(extract())

orders_daily()
```

Rules that prevent most trouble:
1. **Idempotent by partition**: delete-and-write or MERGE for the interval. Never `now()`, always the data interval. Then retries and backfills are safe.
2. **Orchestrate, do not compute.** Push work to Spark, the warehouse or a pod. Workers that load data into pandas run out of memory.
3. **No heavy top-level code.** Files are parsed repeatedly; an API call at import runs every parse.
4. **XCom carries pointers**, not datasets.
5. **Deferrable operators** for long waits. 200 sensors each holding a worker slot for hours is a classic deadlock: everything waits for tasks that cannot start.
6. **Pools** cap pressure on a shared system, whatever the DAG count.
7. **Alert on freshness** of the output table, not only on task failure.
8. **Monitor Airflow from outside with a canary DAG.** A dead scheduler raises no task failures. Lyft once scheduled nothing for an hour before anyone knew; its canary now sends a dummy task to every queue and pages if nothing is scheduled within 10 minutes ([2018](https://eng.lyft.com/running-apache-airflow-at-lyft-6e53bb8fccff)).
9. **Test DAGs in CI**: they import, IDs are unique, start dates are fixed, the pools they name exist, sensors point at real tasks, every DAG has an owner. Keep pool sizes in source control and review changes.

| Executor | Fits | Trade-off |
|---|---|---|
| Local | One machine, small team | No horizontal scale |
| Celery | Many short tasks | Broker and always-on workers; shared dependencies |
| Kubernetes | Isolation, varied dependencies | Pod start of 5-60 s per task |
| Both, per task | Mixed | More to run |

Sizing by Little's law: 12,000 tasks a day averaging 5 minutes is 12,000 x 5 / 1,440 = 42 concurrent on average. If 60% of them fall in a 3-hour window: 7,200 x 5 / 180 = 200 slots. Size for the window or move the work.

| Symptom | Cause | Fix |
|---|---|---|
| Tasks stay *scheduled* | Pool, `parallelism` or per-DAG limits | Look at the limits before adding workers |
| Tasks stay *queued* | No worker capacity, broker trouble | Scale workers, check the executor |
| Rising delay between tasks | Slow metadata DB, too many DAG files | Prune old rows (`airflow db clean`), connection pooler, more schedulers |
| Killed as zombie | Worker OOM or lost heartbeat | More memory; move compute out |
| First run is "a day late" | The run for a day starts after the interval ends | Expected; explain data intervals |
| Backfill crushed production | No cap | `max_active_runs`, a separate pool |
| Finished tasks shown as *running* after a database failover | Asynchronous replication lost the last commits | Synchronous commit to standbys (below) |
| Sensors run, real work waits | Default priority counts downstream tasks, and sensors have the most | Upstream weight rule; deferrable sensors |
| Whole system crawls, database CPU looks fine | A slow synchronous standby | Same hardware as the primary, nothing else on it |

### Three operating records
- **Adyen, on-premises, [January 2024](https://www.adyen.com/knowledge-hub/apache-airflow-at-adyen)**: 600+ DAGs, 10,000+ tasks, 40+ teams; three each of schedulers, Celery workers and web servers, with PostgreSQL under Patroni. After failovers, finished tasks still showed as running, so they made replication synchronous. The scheduler slowed by about 10%, which one more scheduler covers. The new risk: when another program took the CPU of a standby, scheduling fell from over a thousand tasks a minute to a couple. Thousands of cross-DAG sensors also starved the ETL tasks they were waiting for, until priority was changed to count *upstream* tasks.
- **Lyft, [December 2018](https://eng.lyft.com/running-apache-airflow-at-lyft-6e53bb8fccff)**: 500+ DAGs and 25,000+ task instances a day on 19 workers in three queues: memory-heavy low priority (15), strict SLA (3), one critical team (1). Queues by *class of work* are the cheapest isolation. They also log who paused or cleared what in the UI. The tuning advice is for Airflow 1.8: `max_threads` and `dag_concurrency` no longer exist under those names.
- **Alibaba MaaT, [August 2018](https://hackernoon.com/meet-maat-alibabas-dag-based-distributed-task-scheduler-7c9cf0c83438)**: an Airflow fork running about 24,000 tasks a day. The scheduling cycle fell from 30-40 s to about 5 s by splitting blocking steps into asynchronous process pools, plus a scheduler per business. DAG files and logs left local disk, so any node can be replaced. Current Airflow has multiple schedulers, serialised DAGs and remote logs, so configure these; do not fork.

> **Source correction.** Lyft's post calls `parallelism` a per-worker limit. It is the cap on running task instances *per scheduler*; the per-worker limit under Celery is `worker_concurrency`. (Setting names recalled; check the docs for your version.)

**Compute behind Airflow.** Grab's [pipeline](https://engineering.grab.com/experimentation-platform-data-pipeline) (about 400,000 events a second; the post is undated, around the end of 2018) ran independent EMR clusters in each availability zone, each with an Airflow worker pulling from one shared queue. Losing a zone needs no failover, and a new EMR version is tried in one zone first. Near 100 small nodes per cluster, tasks died because the overloaded YARN master missed their status reports; fewer, larger nodes and a bigger master fixed it. Later, Spark history logs filled HDFS on the single core node; expiring them after 72 h fixed that. Look at the coordinator and its disk before adding workers.

Scaling an organisation: one shared Airflow becomes a dependency conflict. Options are KubernetesExecutor images per team, generated DAGs from config, then separate deployments per domain. Etsy's [boundary-layer](https://www.etsy.com/codeascraft/boundary-layer-declarative-airflow-workflows) is on declarative DAGs, and Walmart's [auditing](https://medium.com/walmartlabs/auditing-airflow-batch-jobs-73b45100045) on tracking runs.

More field reports (not opened for this file): [Airbnb](https://medium.com/airbnb-engineering/airflow-a-workflow-management-platform-46318b977fd8) (where it began), [Robinhood](https://medium.com/robinhood-engineering/why-robinhood-uses-airflow-aed13a9a90c8), [Pandora](https://engineering.pandora.com/apache-airflow-at-pandora-1d7a844d68ee), [Drivy](https://drivy.engineering/airflow-architecture/), [Adobe](https://medium.com/adobetech/adobe-experience-platform-orchestration-service-with-apache-airflow-952203723c0b).

## Going deeper
- Papers: Borg, Omega, Mesos (NSDI 2011), Sparrow (SOSP 2013), Twine (OSDI 2020), Dominant Resource Fairness (NSDI 2011).
- Kafka-style delayed queues and hierarchical timing wheels (Varghese and Lauck, 1987) for timer services.
- Temporal and Airflow scheduler source (`scheduler_job_runner.py`) for how locking works in practice.
