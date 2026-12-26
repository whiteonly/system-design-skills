# Designing Kubernetes workloads: resources, probes, shutdown, patterns

## A production Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: checkout }
spec:
  replicas: 6                       # remove this field if an HPA owns it
  revisionHistoryLimit: 5
  progressDeadlineSeconds: 300
  strategy:
    rollingUpdate: { maxSurge: 25%, maxUnavailable: 0 }
  selector: { matchLabels: { app: checkout } }
  template:
    metadata: { labels: { app: checkout } }
    spec:
      terminationGracePeriodSeconds: 45
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        seccompProfile: { type: RuntimeDefault }
      containers:
      - name: app
        image: registry.example.test/checkout@sha256:<digest>
        ports: [{ containerPort: 8080 }]
        resources:
          requests: { cpu: 500m, memory: 512Mi }
          limits: { memory: 512Mi }
        startupProbe:  { httpGet: { path: /livez,  port: 8080 }, periodSeconds: 2, failureThreshold: 60 }
        readinessProbe: { httpGet: { path: /readyz, port: 8080 }, periodSeconds: 5, failureThreshold: 2 }
        livenessProbe:  { httpGet: { path: /livez,  port: 8080 }, periodSeconds: 10, failureThreshold: 6, timeoutSeconds: 3 }
        lifecycle: { preStop: { sleep: { seconds: 10 } } }
        securityContext:
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true
          capabilities: { drop: ["ALL"] }
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: { name: checkout }
spec:
  maxUnavailable: 1
  selector: { matchLabels: { app: checkout } }
  unhealthyPodEvictionPolicy: AlwaysAllow
```

A PDB with `minAvailable` equal to the replica count, or on a single-replica app, blocks node drains forever. It is one of the most common reasons an upgrade stalls.

## Requests, limits and QoS

- **Request**: what the scheduler reserves, and the CPU weight under contention.
- **Limit**: what the kernel enforces. CPU over limit is throttled; memory over limit is killed.

| QoS class | Condition | OOM order |
|---|---|---|
| Guaranteed | Every container has requests equal to limits for CPU and memory | Killed last |
| Burstable | Anything in between | By usage relative to request |
| BestEffort | Nothing set | Killed first |

Recommended policy:
- **Memory: request = limit.** Memory cannot be taken back, so overcommitting it converts one pod's leak into random kills on the node.
- **CPU: request at about p90-p95 of use, usually no limit** for latency-sensitive services. Weights share fairly under contention and spare cycles get used. Set CPU limits when you need predictable performance, have untrusted or batch neighbours, need Guaranteed QoS for CPU pinning, or bill by limit.
- Init containers count as a maximum, not a sum; sidecars add to the total.

Sizing: run representative load, take p95 CPU and peak memory over at least a week including a deploy and a cache-cold start, then add margin (15-20% memory). VPA in recommendation mode does this continuously. Google's [Autopilot paper](https://dl.acm.org/doi/pdf/10.1145/3342195.3387524) automates it at scale; its abstract reports slack of 23% for autopiloted jobs against 46% for manually set ones.

Waste arithmetic: 200 pods requesting 1 CPU and using 0.2 reserve 200 cores for 40 cores of work. Cutting requests to 0.35 frees 200 - 70 = 130 cores. This is usually the largest saving in a cluster.

**In-place resize**: CPU and memory can be changed on a running pod through the `resize` subresource (docs list 1.33+ and GA in current releases). Outcomes are `PodResizePending` with reason `Deferred` or `Infeasible`, or `PodResizeInProgress`. A JVM will not grow its heap because the limit did.

## Probes

| Probe | Question | On failure | Must check |
|---|---|---|---|
| startup | Has it finished booting? | Restart | Same as liveness, large budget; suspends the others |
| readiness | Should it get traffic *now*? | Removed from endpoints, not restarted | Local ability to serve: warm caches, pool ready, not draining |
| liveness | Is it stuck beyond recovery? | Restart | Only the process itself |

**Never check a shared dependency in liveness.** If the database slows, every pod fails, all restart at once, and a slow dependency becomes a full outage with cold caches. Readiness on a *shared* dependency has a milder form of the same flaw: all pods leave rotation and clients get connection errors instead of a useful degraded response. Prefer to stay ready and return errors or fallbacks.

If you cannot name a deadlock that a restart fixes, omit liveness. A crashed process restarts anyway.

Timing: worst-case detection is about `periodSeconds x failureThreshold + timeout`. Readiness above: 5 x 2 = 10 s plus up to 1 s. Allow for GC pauses and CPU throttling; probe handlers starve when the service is overloaded, which causes restart cascades. Serve probes from a separate thread pool if possible.

## Graceful shutdown

Deletion starts two things **in parallel**: the kubelet runs preStop then SIGTERM, and the control plane removes the endpoint. Routing changes take seconds to reach every node, ingress and external LB. An app that exits on SIGTERM immediately drops requests on every deploy.

Correct sequence:
1. preStop sleep long enough for propagation (5-15 s; longer for a cloud LB that deregisters targets slowly).
2. On SIGTERM: fail readiness, stop accepting, finish in-flight work, close keep-alive and gRPC streams (send GOAWAY), stop polling queues, commit offsets.
3. Exit before `terminationGracePeriodSeconds`, or get SIGKILL (exit 137).

Budget: grace period >= preStop + longest request + flush. Example: 10 + 25 + 5 = 40, so 45 s. Queue consumers that need minutes should make the message visible again instead of extending grace.

Symptom of getting this wrong: a small burst of 502/503 or connection resets that lines up with every rollout or scale-in.

## Rolling update arithmetic

Percentages: maxSurge rounds up, maxUnavailable rounds down. With 10 replicas and the 25%/25% default: at most 13 pods, at least 8 available. `maxUnavailable: 0` never drops capacity but needs spare nodes. `minReadySeconds` stops a pod that dies after 20 seconds from counting as success. `progressDeadlineSeconds` marks the rollout failed but **does not roll back**; your CD tool must. See [deployment-strategies.md](deployment-strategies.md).

## Config and secrets in pods

- ConfigMap or Secret as **env**: fixed at start. As **volume**: updated in about a minute, unless mounted by `subPath` (never updates).
- To roll pods on change, put a hash in the name (Kustomize generator) or in a pod-template annotation (Helm checksum). Immutable, versioned ConfigMaps also make rollback restore the matching config.
- Prefer External Secrets or the CSI secret store driver over raw Secrets in Git.

## The ten design patterns

**Foundational: be a good citizen of the platform**
1. **Health probe**: expose state the platform can act on. Above.
2. **Predictable demands**: declare resources and dependencies, so placement and eviction are sensible. Above.
3. **Automated placement**: express constraints, let the scheduler choose. See scheduling in [kubernetes-architecture.md](kubernetes-architecture.md).

**Structural: several containers in one pod**
4. **Init container**: runs to completion before the app: fetch assets, set permissions, wait for a dependency. Avoid running database migrations here; every replica would race, and rollback is unclear. Use one Job.
5. **Sidecar**: a helper sharing network and volumes: proxy, log shipper, secret refresher. Use the native form, an init container with `restartPolicy: Always` (stable in 1.33). It starts before the app, stops after it, and does not keep Jobs from completing, which were the three classic sidecar bugs. Variants: *ambassador* (proxies outbound) and *adapter* (normalises output). Cost check: a 50m / 128 MiB sidecar on 1,000 pods reserves 50 cores and 125 GiB.

**Behavioural: lifecycle by workload type**
6. **Batch job**: unit of work to completion. Make it idempotent and set `activeDeadlineSeconds` and `ttlSecondsAfterFinished`.
7. **Stateful service**: stable identity plus storage. Use an operator for anything with failover.
8. **Service discovery**: name to healthy endpoints through DNS and EndpointSlices.

**Higher level: extend the platform**
9. **Controller**: observe, diff, act, repeat.
10. **Operator**: a controller plus CRDs encoding how to run something: provision, back up, fail over, upgrade.

### Writing a controller that behaves
```
reconcile(key):
  obj = cache.get(key)            # may be stale
  if deleted: clean up externals, remove finalizer, return
  actual = observe()
  create/patch only the differences (server-side apply)
  update status with observedGeneration and conditions
  return requeueAfter for things you cannot watch
```
Rules: idempotent; level-based, never "on event X do Y"; owner references for garbage collection; finalizers only for external resources (a dead controller plus a finalizer means a namespace stuck in Terminating); rate-limited queue; do not write status when nothing changed, or you trigger yourself forever.

Write an operator only when lifecycle knowledge goes beyond what a Helm chart plus a Job covers. When adopting one, check: does it do backup *and restore*, what happens to data if the CR is deleted, and what cluster permissions it wants.

## Stateful workloads in the cluster
Run a database in Kubernetes when you have a mature operator (CloudNativePG, Vitess, Strimzi), storage with known failure behaviour, and people who can operate both layers. Otherwise use the managed service. Whichever is chosen: PDB, anti-affinity across zones, tested restore, volume snapshots treated as crash-consistent only.

### What a quorum system needs from its orchestrator
Meta moved hundreds of ZooKeeper ensembles, including those its own orchestrator depends on, from hand-run servers into containers ([2020](https://engineering.fb.com/developer-tools/zookeeper-twine/)). Replacing a failed member fell from typically 12 hours to under 90 seconds, but only after solving problems that any etcd, Consul or Kafka operator must also solve:

- **The orchestrator sees healthy containers, not safe data.** A controller approves each move, stop or resize, allows one at a time, waits until the new member has caught up, and prefers lost availability to lost data. A PDB alone does not: it counts Ready pods. At minimum, make readiness mean "in sync".
- **Never build identity from the pod name alone.** After a network partition the scheduler started a replacement while the old copy still ran, and two members voted under one ID. Include a generation number. (A StatefulSet avoids this by *not* replacing a pod on an unreachable node, so force-deleting such a pod recreates the hazard.)
- **Swap members in one atomic step** that can be retried. Remove-then-add leaves a smaller quorum if it stops half-way.
- **Break circular dependencies on purpose.** If the platform needs this store to start, keep a way to run the containers directly on a node, config baked into the image, fixed addresses, and a package source outside the loop. Test that recovery for *every release* in an environment with nothing else running; untested runbooks go stale.
- **Page cache stalls** appear when the memory limit is tight; see [docker-containers.md](docker-containers.md).

They moved everything instead of keeping the critical few apart, because the hand-made tooling (deploys, placement, config) had become the less reliable part. With only a handful of clusters and no platform team, that reasoning favours a managed service instead.

## What to monitor per workload
Unavailable replicas, restarts, OOMKilled count, CPU throttling ratio, working set / limit, usage / request, readiness flaps, rollout progress, pending time, PDB disruptions allowed = 0. Alert on user-facing SLOs; use these to diagnose (`sd-observability`).

## Going deeper
- Book: *Kubernetes Patterns* (Ibryam, Huss). The official "Pod Lifecycle" page repays a close read.
- Kernel: CFS bandwidth control and EEVDF, cgroup v2 `memory.high`, pressure stall information (PSI).
- Kubebuilder book and controller-runtime source for operators.
