# Kubernetes architecture, networking and scheduling

Version context: checked on kubernetes.io in December 2026, the newest minor is 1.38, with 1.36-1.38 the main supported releases. Each minor gets roughly 14 months of patches. Always ask which version the user runs.

## Architecture

Kubernetes is a **database of desired state with loops that push reality towards it**. Almost every behaviour follows from that. It descends from ideas in Google's Borg and Omega.

| Component | Job | When it is down |
|---|---|---|
| kube-apiserver | Only door to state: authn, authz (RBAC), admission, validation, watch fan-out. Stateless, so run several | No changes and no rescheduling. **Running pods keep serving** |
| etcd | Raft-replicated store of all objects | No quorum means no writes; loss without backup means loss of the cluster definition |
| kube-scheduler | Assigns a node to pods with none | New pods stay Pending |
| kube-controller-manager | Node, ReplicaSet, Job, EndpointSlice, ServiceAccount and other loops | Failures are not repaired |
| cloud-controller-manager | Load balancers, routes, node metadata | New LBs do not appear |
| kubelet (each node) | Runs pods through CRI, probes them, reports status | Node goes NotReady |
| kube-proxy (each node) or eBPF replacement | Programs Service routing into the kernel | Stale routing on that node |
| CoreDNS (add-on) | Service names | Looks like a total outage |

A **pod** is one or more containers sharing a network namespace (one IP, `localhost` between them), volumes and fate. It is the smallest scheduled unit.

> **Source correction.** kube-proxy is commonly described as forwarding requests to containers. In its iptables, nftables and IPVS modes it only writes rules; the kernel forwards packets. That is why existing traffic survives a kube-proxy crash. Per its docs, IPVS mode is deprecated since 1.35, and nftables is the intended successor to iptables (still the default when checked).

> **Source corrections** to an otherwise sound [introduction (July 2026)](https://newsletter.systemdesign.one/p/kubernetes-architecture), free part only. (1) It calls etcd the only StatefulSet in the control plane. It is the only *stateful* component; it usually runs as a static pod or a system service, because a StatefulSet would need the API server that etcd supports. (2) Kubernetes does not *move* pods off a failed node. It creates new ones elsewhere, with a new name, IP and empty local disk. (3) It names the Replication Controller; that is the predecessor of the ReplicaSet and not used by Deployments. (4) Storage volumes are the job of CSI drivers today, no longer of the cloud controller manager. (5) etcd does not hold everything ever received: old revisions are compacted and events expire (one hour by default), so ship events elsewhere if you need them after an incident.

Two practical results of "etcd is the cluster": take snapshots (`etcdctl snapshot save`) *and* practise a restore, including the encryption key for Secrets; and keep manifests in Git, so that a lost cluster can also be rebuilt without the snapshot. Volumes are in neither, so back them up separately. On managed services the provider runs etcd, and Git plus volume backups are your part.

### What happens on `kubectl apply` of a Deployment
1. API server authenticates, authorises, runs mutating then validating admission, writes to etcd.
2. Deployment controller sees it by watch, creates a ReplicaSet; the ReplicaSet controller creates pods with no node.
3. Scheduler filters and scores nodes, writes the binding.
4. That node's kubelet sees its pod, calls CNI for an IP, CSI for volumes, CRI to pull and start.
5. Readiness passes, EndpointSlice is updated, every node reprograms routing.

No component calls another; all of them watch the API server. So everything is **eventually consistent**, level-triggered (acts on current state, not on events) and restart-safe.

### Control plane sizing and limits
- Upstream tested envelope: 5,000 nodes, 150,000 pods, 300,000 containers, 110 pods per node by default. Object churn hurts before node count does.
- etcd: 3 members tolerate 1 failure, 5 tolerate 2. It needs fsync p99 under about 10 ms, so use local SSD. Default space quota is 2 GB, recommended maximum 8 GB; on reaching it the cluster goes read-only (`mvcc: database space exceeded`): compact, defragment, disarm the alarm.
- Do not store application data in ConfigMaps or CRDs. Requests over about 1.5 MB are rejected by etcd.
- Failure detection: node missing heartbeats becomes NotReady after roughly 40-50 s, then default tolerations keep its pods for another 300 s. **A dead node takes 5-6 minutes to be replaced by default.** Lower `tolerationSeconds` on critical stateless pods, and carry spare replicas instead of relying on speed.

Watch: API latency by verb, etcd fsync and commit latency, etcd DB size, admission webhook latency and failures, scheduler pending pods.

## Workload controllers

| Need | Use | Know this |
|---|---|---|
| Stateless replicas | Deployment | Owns ReplicaSets; rollback just scales an older one |
| Stable identity and per-replica disk | StatefulSet | `db-0`, `db-1`; ordered; PVCs outlive pods; needs a headless Service |
| One per node | DaemonSet | Log, CNI, CSI and monitoring agents |
| Run to completion | Job | `completions`, `parallelism`, indexed mode, `backoffLimit`, `podFailurePolicy` |
| On a schedule | CronJob | May run twice or not at all; see [scheduling-orchestration.md](scheduling-orchestration.md) |
| Domain-specific lifecycle | Operator + CRD | You take on a dependency with cluster-wide rights |

StatefulSet gives identity, **not** replication, backup or failover. If a node becomes unreachable, its StatefulSet pod is not recreated until the old one is confirmed gone, because two `db-0` instances could corrupt data. Resolve with node deletion or the `node.kubernetes.io/out-of-service` taint once you are sure the machine is dead.

## Service types

A Service is a stable virtual IP and DNS name over a changing set of ready pods.

| Type | Reachable from | Mechanism | Use |
|---|---|---|---|
| ClusterIP | Inside the cluster | Virtual IP rewritten to a pod IP | Default for east-west |
| Headless (`clusterIP: None`) | Inside | DNS returns pod IPs directly | StatefulSets, client-side balancing |
| NodePort | Any node IP, port 30000-32767 | ClusterIP plus a port on every node | Building block; labs; on-prem behind an LB |
| LoadBalancer | Outside | Cloud LB to NodePort, or straight to pod IPs | L4 exposure. One LB each, so cost adds up |
| ExternalName | Inside | A DNS CNAME only | Aliasing an external database |

> **Source correction.** ExternalName proxies nothing. TLS and HTTP clients still see the alias as the hostname, so certificate and Host-header checks can fail. For an external IP, use a Service with no selector and a manual EndpointSlice.

Details that bite:
- **Balancing is per connection.** HTTP/2 and gRPC hold one connection, so one pod gets everything. Use client-side balancing over a headless Service, an L7 proxy, or a mesh.
- `externalTrafficPolicy: Local` keeps the client IP and avoids a hop, but nodes without a pod must fail LB health checks, and load is uneven if pods are.
- `trafficDistribution: PreferSameZone` cuts cross-zone cost and latency; check that every zone has capacity.
- Endpoints objects are deprecated in favour of EndpointSlice (1.33).

### HTTP entry: Ingress and Gateway API
Gateway API splits roles: platform owns `Gateway`, teams own `HTTPRoute`, with native weights for canaries and header matching. The Ingress API is frozen and the project recommends Gateway for new work. The community **ingress-nginx** controller was announced as retiring in March 2026 (recalled; confirm status in the kubernetes.io blog), so plan a migration if a user is still on it.

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata: { name: checkout }
spec:
  parentRefs: [{ name: public }]
  hostnames: ["shop.example.test"]
  rules:
  - matches: [{ path: { type: PathPrefix, value: /checkout } }]
    backendRefs:
    - { name: checkout-stable, port: 80, weight: 95 }
    - { name: checkout-canary, port: 80, weight: 5 }
```

## Pod networking and DNS

- Rules every CNI must satisfy: each pod has an IP, and pods reach each other without NAT.
- **Overlay** (VXLAN/Geneve): works anywhere, about 50 bytes of overhead per packet, MTU must be lowered. **Native/routed** (AWS VPC CNI, Azure CNI, GKE VPC-native): fast and visible to cloud firewalls, but uses real VPC addresses. See IP arithmetic in [cloud-networking.md](cloud-networking.md).
- **NetworkPolicy** is default-allow until a policy selects the pod, and does nothing if the CNI does not implement it. Start with default-deny per namespace and explicitly allow DNS.
- **ndots:5**: a lookup of `api.example.com` has fewer than five dots, so the resolver first tries each search suffix. With three cluster suffixes that is 3 wasted names, times two for A and AAAA. Use a trailing dot, or `dnsConfig` with `ndots: 2`, for chatty external clients.
- DNS overload shows up as 5-second latency spikes (resolver timeout). NodeLocal DNSCache and more CoreDNS replicas fix most cases.

## Storage

PVC asks, StorageClass defines, CSI driver provisions a PV. Use `volumeBindingMode: WaitForFirstConsumer`, or the disk may be created in a zone where the pod cannot run. ReadWriteOnce means one *node*; ReadWriteOncePod means one pod. Block volumes are zonal: a pod with a disk in zone A cannot move to zone B, which is a common "0 nodes available" cause after a zone failure.

## Scheduling

For each pending pod: **filter** (resources, taints, affinity, volumes, ports), **score** (spread, bin-pack or least-allocated, image locality), **bind**. If nothing fits and priority allows, **preempt**. The decision uses *requests*, never actual use, and is not revisited afterwards. Rebalancing needs the descheduler or node replacement.

| Tool | Meaning | Use |
|---|---|---|
| nodeSelector / nodeAffinity | Pod wants such nodes | GPU, architecture, zone |
| Taint + toleration | Node repels pods without a pass | Dedicated or spot pools. A toleration permits, it does not attract; pair with affinity |
| podAntiAffinity | Keep apart | Hard form is expensive to compute and can block scale-out |
| topologySpreadConstraints | Even spread by zone or host | Preferred default for HA |
| PriorityClass | Who wins and who is evicted | Two or three classes at most; set low priority for batch |
| PodDisruptionBudget | Limit *voluntary* disruption | Drains and upgrades. Not crashes |
| ResourceQuota / LimitRange | Per-namespace caps and defaults | Multi-team clusters |

```yaml
topologySpreadConstraints:
- maxSkew: 1
  topologyKey: topology.kubernetes.io/zone
  whenUnsatisfiable: ScheduleAnyway   # DoNotSchedule for strict HA, at the risk of Pending
  labelSelector: { matchLabels: { app: checkout } }
  matchLabelKeys: ["pod-template-hash"]   # spread each rollout revision on its own
```

Bin-packing arithmetic: a node with 3.9 allocatable vCPU and 15 GiB, pods requesting 500m / 1 GiB. CPU allows 7 pods, using 7 GiB; 8 GiB (53%) is stranded. Fix by matching instance family to the pod CPU:memory ratio, or by letting Karpenter-style provisioning choose shapes.

Gang scheduling: distributed training needs all workers or none; the default scheduler can deadlock two half-placed jobs. Use Kueue, Volcano, or the newer native workload/gang support (check version).

## Multi-tenancy and cluster count

Namespaces give naming, RBAC, quota and policy boundaries, but share kernel, API server, CRDs and DNS. One cluster per environment and region is a good starting point. Split further for blast radius, compliance or untrusted tenants, and only once cluster creation is automated.

Security baseline: Pod Security Admission at `restricted`, no wildcard RBAC, workload identity instead of node credentials, etcd encryption for Secrets (base64 is not encryption), signed images at admission. More in `sd-security-identity`.

## Going deeper
- Papers: Borg (EuroSys 2015), Omega (EuroSys 2013), "Borg, Omega, and Kubernetes" (ACM Queue 2016).
- Code: `pkg/scheduler/framework`, `pkg/proxy`, client-go informers and workqueues.
- KEPs in kubernetes/enhancements hold the design reasons that docs omit.
- Next: [kubernetes-workloads.md](kubernetes-workloads.md) to design a pod, [kubernetes-operations.md](kubernetes-operations.md) to debug one.
