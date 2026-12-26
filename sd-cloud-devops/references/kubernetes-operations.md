# Operating Kubernetes: commands, troubleshooting, upgrades, ecosystem

## kubectl commands that matter

```bash
# Context and scope (check before every write)
kubectl config current-context
kubectl config set-context --current --namespace=shop
kubectl auth can-i delete pods -n shop

# Inspect
kubectl get pods -o wide --sort-by=.status.startTime
kubectl describe pod P                         # events are at the bottom
kubectl get events --sort-by=.lastTimestamp -n shop
kubectl logs P -c app --previous               # logs of the crashed instance
kubectl logs -l app=checkout --all-containers --prefix --since=10m
kubectl top pod --containers
kubectl get pod P -o jsonpath='{.status.containerStatuses[*].lastState.terminated}'
kubectl explain deployment.spec.strategy --recursive

# Change safely
kubectl diff -f k8s/                           # preview against the live cluster
kubectl apply --server-side -f k8s/
kubectl rollout status deploy/checkout --timeout=5m
kubectl rollout undo deploy/checkout --to-revision=7
kubectl scale deploy/checkout --replicas=10    # an HPA will override this

# Debug
kubectl debug -it P --image=nicolaka/netshoot --target=app
kubectl debug node/N -it --image=busybox       # host filesystem under /host
kubectl port-forward svc/checkout 8080:80
kubectl run tmp --rm -it --image=busybox --restart=Never -- nslookup checkout.shop

# Services and routing
kubectl get endpointslices -l kubernetes.io/service-name=checkout
kubectl get gateway,httproute -A

# Nodes
kubectl cordon N && kubectl drain N --ignore-daemonsets --delete-emptydir-data
kubectl uncordon N

# Setup
kubeadm init --pod-network-cidr=10.244.0.0/16  # self-managed; kind or k3d for local
```

`delete`, `drain` and `--force --grace-period=0` are destructive. Force-deleting a StatefulSet pod can put two writers on one identity.

## Troubleshooting

Work down the object chain and stop at the first broken link: Deployment, ReplicaSet, Pod scheduled, image pulled, containers running, ready, EndpointSlice populated, Service port matches, route or LB, client.

| Symptom | Read first | Usual causes and fixes |
|---|---|---|
| **Pending** | `describe` events: "0/12 nodes are available: ..." | Requests exceed free capacity; taint without toleration; volume in another zone; quota (then the *ReplicaSet* has the event, and no pod exists) |
| **ContainerCreating** stuck | Events | CNI out of IPs, volume still attached elsewhere, missing Secret |
| **ImagePullBackOff** | Events | Wrong tag, registry auth, rate limit, no egress route, wrong architecture |
| **CrashLoopBackOff** | `logs --previous`, exit code | App error (1), OOM (137), missing binary (127), failing liveness. Back-off doubles from 10 s to 5 min by default |
| **OOMKilled** | last state, working-set graph | Limit too low, leak, runtime heap above limit. If the node is under pressure, another pod may be the cause |
| **Evicted** | `status.message` | Node memory or disk pressure; ephemeral storage and logs |
| **Running, not Ready** | probe events | Wrong port or path, slow start, dependency in the probe |
| **Service has no endpoints** | selector vs pod labels | Label typo, pods not ready |
| **Works by pod IP, not by Service** | port vs targetPort | Port mismatch, NetworkPolicy, kube-proxy on that node |
| **Works by IP, not by name** | `nslookup` from a pod | CoreDNS down, policy blocks UDP/TCP 53 |
| **5 s latency spikes** | DNS timing | Lost DNS packets, conntrack; add NodeLocal DNSCache |
| **502 during deploys** | timing vs rollout | No drain; see graceful shutdown in [kubernetes-workloads.md](kubernetes-workloads.md) |
| **Terminating forever** | finalizers | Controller gone, volume detach failure, dead node |
| **Namespace stuck Terminating** | `kubectl api-resources` errors | A broken aggregated API or finalizer. Fix the cause before editing finalizers out |
| **All writes fail** | API server errors | Admission webhook down with `failurePolicy: Fail`, or etcd space quota |
| **Node NotReady** | kubelet logs, `describe node` | Disk or PID pressure, container runtime hang, network, expired cert |
| **p99 bad, CPU average low** | throttling metrics | CPU limit; see quota arithmetic in [docker-containers.md](docker-containers.md) |
| **Random connection drops at scale** | `dmesg`: `nf_conntrack: table full` | Raise the table, reuse connections |

### Outages the control plane inflicts on itself
- **Webhook deadlock**: a policy webhook with `Fail` runs in the cluster, its pods die, and they cannot be recreated because the webhook is down. Exclude its own and `kube-system` namespaces, run 2+ replicas with a PDB, set a short timeout.
- **DaemonSet rollout to every node at once**: a bad CNI or agent version takes out the fleet. Roll by node pool.
- **Noisy controller or list-heavy client**: `LIST` of all pods without a resource version hits etcd. Use informers; protect with API Priority and Fairness.
- **Certificate expiry** in kubeadm clusters: one year by default. Renew on upgrade and alert on expiry.

## Upgrades

Version skew: kubelets may be up to three minors older than the API server and never newer. Upgrade the control plane one minor at a time.

Runbook:
1. Read the deprecations; scan live objects and Git for removed APIs (`pluto`, `kubent`, or the `apiserver_requested_deprecated_apis` metric).
2. Check add-ons for the target: CNI, CSI, ingress/gateway, autoscaler, operators.
3. Back up etcd (self-managed) and confirm that a restore works.
4. Non-production, then lowest-risk region. Control plane, then add-ons, then nodes.
5. Nodes: surge new, drain old, honour PDBs. Or build a second node pool and shift.
6. Hold a day between waves and watch SLOs.

Drain estimate: 200 nodes, 10 at a time, 8 minutes per batch = 20 batches x 8 = 160 min. One blocking PDB stops all of it, so check `ALLOWED DISRUPTIONS: 0` first.

Alternative: **blue-green clusters** with traffic shifted at the global LB. More work, but it gives a genuine rollback, and control plane upgrades otherwise cannot be reversed easily.

### Case: gaining confidence in a self-run cluster (Stripe)

Stripe replaced its cron system with Kubernetes: about 500 jobs on 20 machines, five months of work for three engineers, none of whom had run it in production ([article](https://stripe.com/blog/operating-kubernetes), late 2017 by its contents). It built the cluster by hand as AWS had no managed offering at the time; the article itself recommends a hosted one. The method still applies:

- **Write the objective first.** 99.99% of jobs start within 20 minutes and 99.99% finish. That made a ten-minute API outage acceptable and a silently dropped run unacceptable.
- **Load test the limit you will hit.** 1,000 trivial jobs per minute on three nodes failed: each node started at most one pod per second. 200 per minute worked and 50 were needed.
- **Give etcd the most care**: three replicas, alerts, a rehearsed node loss, a restore from backup, a full rebuild. One slow disk caused repeated leader elections until etcd nodes had spare I/O. When a node later died on a Friday, it was replaced with no effect.
- **Explain every surprise.** The rule turned up real bugs, including job names over 52 characters that silently never ran, pods stuck in Pending, and a scheduler crash every three hours.
- **Break it on purpose in working hours**: kill one API server, kill all, kill an etcd member, cut workers off from the API. Findings were mostly missing alerts and restarts that needed a person.
- **Fear mass eviction.** If all nodes look unreachable because of a network or configuration fault, the control plane may move or terminate everything. It happened to them in testing. Newer versions slow eviction when most of a zone is unhealthy (recalled; check for your version), but test a partition after changing these settings.
- **Cut scope.** Pod-to-pod networking was not needed, so it was firewalled off.
- **Alert on Pending over 5 minutes.** Expect a spike at minute 0, when most schedules fire.

## Vocabulary map

The number of "elements" in posters varies; group them like this and learn a group at a time.

| Group | Members |
|---|---|
| Control plane | API server, etcd, scheduler, controller manager, cloud controller |
| Node | kubelet, runtime (CRI), kube-proxy, CNI, CSI |
| Workloads | Pod, ReplicaSet, Deployment, StatefulSet, DaemonSet, Job, CronJob |
| Networking | Service, EndpointSlice, Ingress, Gateway, HTTPRoute, NetworkPolicy, CoreDNS |
| Config and storage | ConfigMap, Secret, PV, PVC, StorageClass, VolumeSnapshot |
| Policy and identity | ServiceAccount, Role(Binding), ClusterRole(Binding), Pod Security, ResourceQuota, LimitRange, PDB, PriorityClass |
| Scaling | HPA, VPA, node autoscaler |
| Extension | CRD, operator, admission webhook, ValidatingAdmissionPolicy (CEL), aggregated API |

## Tool ecosystem

Pick at most one per row, and only when the need is real. Each add-on is one more thing to upgrade three times a year.

| Need | Common choices | Default suggestion |
|---|---|---|
| Local clusters | kind, k3d, minikube | kind in CI |
| Cluster lifecycle | Managed (EKS, AKS, GKE), Cluster API, kubeadm, k3s, Talos | Managed |
| Runtime | containerd, CRI-O; gVisor or Kata for isolation | containerd |
| CNI | Cloud CNI, Cilium, Calico | Cloud's own, or Cilium for eBPF policy and visibility |
| Packaging | Helm, Kustomize | Helm for third-party software, Kustomize or plain YAML for your own |
| GitOps | Argo CD, Flux | Either; see [iac-config.md](iac-config.md) |
| Progressive delivery | Argo Rollouts, Flagger | When canary analysis is needed |
| Entry | Gateway API implementations: Envoy Gateway, Istio, Cilium, cloud ones | Gateway API |
| Certificates, DNS | cert-manager, external-dns | Both |
| Secrets | External Secrets Operator, CSI secret store, Sealed Secrets | External Secrets |
| Policy | Kyverno, OPA Gatekeeper, built-in CEL policies | CEL first |
| Runtime security, scanning | Falco, Tetragon, Trivy | Trivy in CI |
| Metrics, logs, traces | Prometheus, Loki, OpenTelemetry, Grafana | See `sd-observability` |
| Autoscaling | HPA, KEDA, Karpenter, Cluster Autoscaler, VPA | See [autoscaling.md](autoscaling.md) |
| Batch | Kueue, Volcano, Argo Workflows | Kueue for quota |
| Backup | Velero | Yes, plus database-native backups |
| Cost | OpenCost, Kubecost | OpenCost |
| Mesh | Istio (ambient), Linkerd | Rationale lives in `sd-architecture-microservices` |

Adoption test for any tool: who upgrades it, what breaks if it is down, can we remove it, and is it graduated in CNCF or run by a single vendor?

## Going deeper
- Kubernetes Failure Stories (k8s.af) for real incidents.
- `kubectl get --raw /metrics`, `-v=8` on any command to see the actual API calls.
- "Kubernetes the Hard Way" to build one by hand; the official scalability SLO documents for large clusters.
