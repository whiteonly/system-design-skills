---
name: sd-cloud-devops
description: "Design, review and debug how software is built, shipped and run: Docker, Kubernetes, serverless/Lambda, autoscaling, cron and Airflow, CI/CD, zero-downtime deploys and migrations, Terraform, config, monorepos, AWS/Azure/GCP, VPCs, cloud cost, SRE. Use for questions like 'do we need Kubernetes', 'pods keep crashing', 'our AWS bill is too high', 'deploys cause 502s', 'CI is slow', 'which cloud service fits'. For service boundaries or mesh use sd-architecture-microservices; for metrics and alerts sd-observability; for disaster recovery sd-reliability."
---

# Cloud, containers and delivery

## How to work a problem here

First decide which kind of request it is:

- **"It is broken"**: go to troubleshooting. Ask for the exact error, what changed last, and events or logs. Most incidents follow a deploy, a config change, an expiry or a limit.
- **"What should we use?"**: gather the facts below, then the decision guide.
- **"Make it faster / cheaper / safer"**: get a baseline number first, then the matching reference.

Facts that change the answer. Ask only for those that matter; otherwise state an assumption:

1. **Load shape**: steady, daily curve or spikes? Peak rps, duration per request, CPU or IO wait? It decides serverless vs provisioned and which scaling signal works.
2. **People**: how many engineers, and who is paged for the platform? It decides Kubernetes more often than traffic does.
3. **State**: what is lost if an instance is killed now?
4. **Compatibility**: can the old and new versions run side by side? It decides the deployment strategy.
5. **Constraints**: cloud already in use, regions, compliance, untrusted code, budget.
6. **Blast radius and rollback**: what breaks if this change is wrong, and how is it undone?

Then:

7. Propose the **least platform that meets the need**, and say what would make you move up a level.
8. Show the arithmetic: concurrency, replicas, IP addresses, connections, monthly cost.
9. Trace one deploy, one instance loss, one zone loss and one traffic spike through the design. Most gaps show here.
10. Finish with what to monitor, how to roll back, and what to do first.

Before suggesting a command that deletes, drains, applies or force-unlocks, say what it affects, and give the read-only check to run first (`diff`, `plan`, `describe`).

## Decision guide

### Where to run it
| Situation | Recommend | Changes if |
|---|---|---|
| Event glue, sparse or spiky traffic | Functions | Sustained load, long connections, hard p99 |
| A few stateless services | Container PaaS: Cloud Run, Fargate, Container Apps | Many teams need one shared platform |
| Many services and a platform owner | Managed Kubernetes | No one can own upgrades |
| Special kernel, licensing, legacy | VMs from baked images | It gets containerised |
| Customers' code | MicroVMs or isolates | Never plain containers alone |
| Databases | Managed service | Mature operator plus real expertise |

### How to release it
| Situation | Recommend |
|---|---|
| Default stateless service | Rolling, with readiness and graceful drain |
| Enough traffic to compare versions | Canary with automated analysis |
| Too little traffic, or instant rollback needed | Blue-green at the load balancer |
| User-visible change | Feature flag on top of any of these |
| Replacing a critical component | Shadow traffic, then canary |
| Schema change | Expand and contract, always |

### What to scale on
CPU-bound: CPU. IO-bound: in-flight requests. Fixed worker pool: queue wait. Queue consumer: backlog age. Slow start plus daily curve: prediction as a floor, reactive on top. Never latency alone.

### What to orchestrate with
Runs on time and data: Airflow or Dagster. One instance per order or user: Temporal, Step Functions. A simple periodic task: managed scheduler or CronJob plus a missed-run alert.

### Infrastructure and repos
- Terraform or OpenTofu by default; the cloud's native tool if single-cloud and you want managed state.
- GitOps when on Kubernetes with more than one environment or cluster.
- Monorepo for small and medium organisations that share code; many repos when isolation is a hard need. Bazel only with people to own it.

### Formulas used most
```
concurrency          = requests/s x duration
replicas (HPA)       = ceil(current x metric / target)
safe utilisation    <= 1 / (growth during lag x zones/(zones-1))
queue workers        = (arrival + backlog/drain time) x service time / target utilisation
canary samples/arm   = 16 p(1-p) / difference^2
commitment pays if   utilisation of the commitment > 1 - discount
```

## Reference map

Read only what the question needs.

| File | Read it when |
|---|---|
| [compute-models.md](references/compute-models.md) | VM vs container vs microVM vs serverless; how hypervisors work, vCPU overcommit, NUMA; isolation; cloud native meaning, migration, anti-patterns |
| [docker-containers.md](references/docker-containers.md) | Docker's runtime chain, namespaces, Dockerfiles, image size, build cache, run-time limits, container exit codes |
| [kubernetes-architecture.md](references/kubernetes-architecture.md) | Control plane, workload types, Services and Gateway, DNS, storage, scheduling, multi-tenancy |
| [kubernetes-workloads.md](references/kubernetes-workloads.md) | Writing or reviewing manifests: requests and limits, probes, shutdown, design patterns, operators, stateful and quorum systems |
| [kubernetes-operations.md](references/kubernetes-operations.md) | Something is failing; kubectl; upgrades; choosing ecosystem tools |
| [autoscaling.md](references/autoscaling.md) | Signals, HPA and node scaling, queue-based and predictive scaling, scaling incidents |
| [scheduling-orchestration.md](references/scheduling-orchestration.md) | Cluster schedulers, distributed cron, Airflow, durable workflows |
| [ci-cd.md](references/ci-cd.md) | Pipelines, branching models, artifact naming, runners, slow or flaky CI, merge queues, supply-chain security |
| [deployment-strategies.md](references/deployment-strategies.md) | Rolling, blue-green, canary, shadow, flags, rollback, zero-downtime migrations |
| [iac-config.md](references/iac-config.md) | Terraform internals, state and dependencies, GitOps and Argo CD, push vs pull security, drift, static and dynamic configuration |
| [repos-builds.md](references/repos-builds.md) | Monorepo vs many, large Git repos, Bazel and caching, Brazil, changing code across many repos, dependency graphs |
| [cloud-services.md](references/cloud-services.md) | Translating AWS, Azure and GCP; which service; accounts; lock-in |
| [cloud-networking.md](references/cloud-networking.md) | VPC layout, endpoints, peering, NAT, IP planning, "cannot connect" |
| [serverless-lambda.md](references/serverless-lambda.md) | Lambda internals, cold starts, limits, event sources, function cost |
| [cost.md](references/cost.md) | Cutting a bill, hidden charges, commitments, spot, Kubernetes cost |
| [sre-platform.md](references/sre-platform.md) | DevOps vs SRE vs platform teams, error budgets, DORA, testing ownership, books |
| [sources.md](references/sources.md) | Every external article and paper for this topic, by theme |

Usual pairs: 502s on deploy = kubernetes-workloads + deployment-strategies. Scale-out too slow = autoscaling + docker-containers. High bill = cost + cloud-networking. New platform = compute-models + cloud-services + sre-platform.

## Going deeper

Start at the level the user's question shows, answer, then offer the next.

| Level | Content | Where |
|---|---|---|
| 1 Concept | What and why, trade-offs | First sections of each reference; tables above |
| 2 Mechanism | Reconcile loops, cgroups, HPA algorithm, Terraform graph, Firecracker | "How it works" sections |
| 3 Implementation | Manifests, HCL, SQL, pipelines, sizing | Code blocks and worked numbers |
| 4 Production | Failure tables, limits, monitoring, case studies | "Failure modes" sections and linked posts |
| 5 Frontier | Papers, source code, open problems | "Going deeper" at the end of each file, then `sources.md` |

When a question goes beyond these files:
1. Open primary material: official docs, KEPs, release notes, the paper, or the source. `references/sources.md` has the company write-ups. Those linked with a year and concrete numbers in the reference files were read in December 2026. A post that is only named was not opened, so read it before citing what it says.
2. Recheck anything that ages: versions, defaults, quotas, prices, product names. Some were verified in December 2026 and are marked so; the rest are recalled.
3. Tell the user which statements you checked and which come from memory.
4. Where possible, propose an experiment on the user's own system: a load ramp, killing a node, a timed migration on a copy.

## Common mistakes

- **Kubernetes for three services.** The upgrades and add-ons cost more than the services.
- **Liveness probe that checks the database.** One slow dependency restarts the entire fleet.
- **No drain on shutdown.** Endpoint removal and SIGTERM happen in parallel, so every deploy drops requests.
- **CPU limits on latency-sensitive services** without looking at throttling: low average, awful p99.
- **Autoscaling into the database.** Max replicas x pool size exceeds the connection limit.
- **Scaling consumers on CPU.** When a downstream stalls, blocked workers look idle and get removed; retrying workers look busy and multiply. Use backlog age, and back off on errors.
- **Schema change in the same deploy as the code**, or a destructive step before the old version is gone.
- **Treating blue-green as instant rollback** while the new version has already written data the old one cannot read.
- **Config pushed everywhere at once** with none of the staging that code gets.
- **Terraform state in Git**, or one state file for everything.
- **Believing GitOps makes CI harmless.** With automatic sync, write access to the environment repo is write access to production. Protect the branch and verify image signatures.
- **Removing a Terraform block to "stop managing" something.** The next apply deletes the object; use a `removed` block.
- **Canary too small or too short** to detect the failure it is meant to catch.
- **Cron or Airflow without a missed-run alert.** A dead scheduler reports no failures.
- **Building a merge queue before counting conflicts.** If combined changes rarely break trunk, validate, rebase and push is enough.
- **Overlapping or tiny CIDR ranges**, found at the first merger or the first big cluster.
- **S3 traffic through a NAT gateway** when a gateway endpoint is free.
- **Buying commitments before rightsizing**, which locks in the waste.
- **Quoting old limits.** Lambda's timeout and Kubernetes defaults have changed; check.

## Related skills

- `sd-architecture-microservices`: service boundaries, mesh rationale, sagas
- `sd-observability`: metrics, tracing, SLO alerting
- `sd-reliability`: redundancy, failover, disaster recovery, load shedding
- `sd-traffic-management`: load balancers, gateways, rate limits
- `sd-networking`: TCP, DNS, TLS fundamentals
- `sd-security-identity`: IAM, secrets, network security
- `sd-messaging-events`: queues and streams behind workers
- `sd-storage`, `sd-databases`: what the compute talks to
- `sd-engineering-practice`: code review, team process, documentation
- `system-design`: router when the topic is unclear
