# Service discovery, sidecars and service mesh

Contents: discovery problem · ways to do it · client vs server side · registry · registration · health checks · DNS and Kubernetes · staleness and graceful shutdown · sidecar and ambassador · mesh planes · sidecar vs ambient · do you need one · configuration · failure modes · monitoring · product status.

## Service discovery

Instances come and go with autoscaling, deploys and failures, so callers need a live mapping from a name to healthy addresses. Three parts: **registration** (who is there), **health** (who is usable), **resolution** (how callers learn).

Source corrections: a source describes a "Service Discovery Protocol" as a single networking standard. There is no such one standard; the term covers a family (DNS-SD/mDNS, SSDP and vendor protocols), and most backend systems use a registry or DNS. It also lists Apache Thrift as a discovery tool; Thrift is an RPC and serialization framework. etcd and ZooKeeper are coordination stores on which discovery can be built, while Consul and Eureka are discovery products.

### Ways to do it, simplest first

| Way | Good until | Breaks because |
|---|---|---|
| Address in code | Never beyond a prototype | Moving an instance needs a release of every caller |
| Address in config, pushed by a tool | A handful of stable hosts | No health information; each change touches every caller |
| DNS name | Instances change slowly, or the platform manages the records | Caches; no load data; a crude interface for updates |
| Load balancer per service | Tens of services | Extra hop; one more component to run for each service |
| Registry, or the platform's equivalent | Large, fast-changing fleets | A critical dependency that must be replicated and cached |

Source correction: a widely used [explanation (2023)](https://systemdesign.one/what-is-service-discovery/) tells readers to use neither DNS nor load balancers for discovery, and says DNS handles only static instances. That is too strict, and later in the same text server-side discovery through a balancer is called the usual production choice. Kubernetes uses exactly these two: a DNS name that points to a *stable* virtual address, with the changing instances kept behind it. DNS is weak only when its records list the instances themselves.

### Client-side vs server-side

| | Client-side | Server-side |
|---|---|---|
| Path | Caller gets the list, chooses an instance | Caller hits a stable address; a balancer chooses |
| Hops | Direct | One extra (or kernel NAT) |
| Balancing | Can be latency or least-request aware | Limited by the balancer's view |
| Client logic | Needed in each language | None |
| Examples | Eureka with a client library, gRPC with xDS, Finagle | Kubernetes Service, cloud load balancer |
| Best for | High-throughput RPC, one or two languages | Default |

A sidecar or node proxy is the hybrid: client-side quality with no client library.

### Registry consistency

During a partition the registry must choose:

- **CP** (Consul catalogue writes, etcd, ZooKeeper; Raft or ZAB): minority side cannot register or, for strong reads, answer. Correct but may be unavailable.
- **AP** (Eureka): always answers, possibly with dead entries.

For discovery, stale is usually better than nothing, since callers retry another instance. Whatever the registry, **clients must cache the last known list and keep using it when the registry is down**. ZooKeeper-style ephemeral nodes also carry a danger: a session-expiry storm deregisters healthy instances en masse. Protection: refuse to act when too large a fraction disappears at once (Eureka's self-preservation, Envoy's panic threshold, default 50% healthy).

**A third design** drops the central registry: members spread the list by gossip and store it as a conflict-free set (CRDT), so concurrent joins and leaves merge without a leader ([overview](https://systemdesign.one/what-is-service-discovery/)). No quorum can be lost, but every member may briefly hold a different list, and removal needs care because a late message can bring back a dead entry. It suits peer clusters such as cache rings, less so general service lookup.

Consul mixes both: servers keep the catalogue with Raft, while agents learn about failed members through gossip, so membership checks stay cheap in large clusters. ZooKeeper's znodes are not all ephemeral, as the overview suggests; the instance entries are created that way on purpose, so that they vanish with the session.

### Registration

**If you design a registry API** (a common interview task), four points decide whether it works:
- The key is service **and instance**: `PUT /services/pricing/instances/pricing-7f9c`. With only the service in the path, a second instance overwrites the first.
- Registration is a **lease** with a TTL. A heartbeat renews it; missing heartbeats delete it. Clean deregistration is just faster.
- Readers **watch** (long poll or stream from a version number) instead of polling everything, and reload in full if they fall too far behind.
- Answers carry a version and may be cached. Send one clear rule: `no-cache` together with `max-age=300`, as in the overview's example, contradict each other, and five minutes is far too long for addresses.

Load: 10,000 instances with a 30 s heartbeat = 333 renewals/s, all day, for information that almost never changes. Avoid a replicated disk write for each: keep renewals in memory, or, as Consul does, run the checks on a local agent and report mainly changes.

- **Self-registration**: instance registers, renews a lease, deregisters on shutdown. Simple, but a library in each service, and crash cleanup depends on TTL.
- **Third-party**: platform watches instances and updates the registry. Kubernetes does this: kubelet reports readiness, a controller writes EndpointSlices. Preferred.
- **Configuration management** (Ansible, Puppet) can write entries too, but only as often as it runs, so use it for hosts that seldom change.

**Keep the version out of the service name.** A [general guide (2024)](https://blog.algomaster.io/p/service-discovery-in-distributed-systems) suggests names such as `payment-service-v1`. Then each release changes the name every caller uses, and a gradual shift between versions is impossible. Use one stable name, with the version as a tag or label for routing. A version in the name fits only a breaking API that will run beside the old one for a long time.

```json
{ "service": {
    "name": "pricing", "id": "pricing-7f9c", "port": 8080, "tags": ["v42"],
    "check": { "http": "http://127.0.0.1:8080/ready", "interval": "5s", "timeout": "1s",
               "failures_before_critical": 3,
               "deregister_critical_service_after": "10m" } } }
```
Detection time here ≈ 3 × 5 s = 15 s, plus the timeout, plus cache time at callers.

In Consul's model an agent runs on every VM, registers the local services, and runs their checks there ([current tutorial](https://www.consul.io/intro/getting-started/checks.html), Consul 1.20, 2025). Practical points from it:
- **Names**: `pricing.service.dc1.consul`. A tag becomes a prefix (`v2.pricing.service.dc1.consul`), so callers can address one version without client code. DNS itself never returns tags; the catalogue API does.
- **Answers carry TTL 0** in the tutorial's output, which keeps them fresh and sends every lookup to Consul. At high call rates, add a small TTL or resolve in a client or proxy.
- **Weak check**: the tutorial tests a database with a TCP connect to its port. That proves that something listens, not that it answers queries. Use it as a floor and prefer an application check.
- **Do not copy**: it uses the bootstrap ACL token for agents and services and says so. Give each agent and service its own narrow token, or one stolen VM can rewrite the catalogue.

### Health checks

| Probe | Question | On failure | Must not |
|---|---|---|---|
| Liveness | Is the process beyond recovery? | Restart | Check dependencies: a DB blip would restart the whole fleet |
| Readiness | Can this instance take traffic now? | Remove from endpoints | Fail for a *shared* dependency: all replicas vanish together |
| Startup | Has slow boot finished? | Delays the others | - |

Add **passive** checks (outlier detection on real responses). Active checks miss the instance that answers `/ready` and fails real requests.

### Staleness and shutdown

Time until callers stop using a dead instance = detection + propagation + client cache. For Eureka with commonly cited defaults (30 s renewal, 90 s lease, 30 s server response cache, 30 s client fetch), worst case passes 2.5 minutes, longer with the eviction timer. Check your version. Do not try to solve this only by tightening timers: retry on another instance for connection failures, which covers the gap.

Graceful stop in Kubernetes: endpoint removal and SIGTERM happen **concurrently**, so new requests arrive after SIGTERM.

```yaml
spec:
  terminationGracePeriodSeconds: 45
  containers:
  - name: app
    readinessProbe: { httpGet: { path: /ready, port: 8080 }, periodSeconds: 5, failureThreshold: 2 }
    lifecycle:
      preStop: { exec: { command: ["sleep", "10"] } }   # wait for endpoint propagation
```
Budget: 10 s sleep + 30 s drain + 5 s spare = 45 s. On SIGTERM: stop accepting, finish in-flight work, send HTTP/2 GOAWAY, close pools. Symptom if you skip it: a burst of 502s or connection resets on each deploy.

### DNS and Kubernetes discovery

- A Service gives a stable virtual IP; kube-proxy (iptables, IPVS or nftables mode) or an eBPF CNI translates it to a pod per **connection**.
- **gRPC trap**: HTTP/2 holds one long connection, so per-connection balancing sends everything to one pod and new pods stay idle. Fixes: headless Service with client-side round robin, a mesh or L7 proxy, or server `MaxConnectionAge` (for example 5 min with grace) to force reconnects.
- **DNS caching**: JVMs and libraries may cache beyond the TTL; old records persist. Set TTL explicitly and reconnect periodically.
- **`ndots:5`**: an external name with fewer than 5 dots is tried against each search domain first. With 3 search domains, one lookup becomes 4 names × (A + AAAA) = 8 queries. Use a trailing dot or lower `ndots`.
- DNS carries no load or health detail. For that use xDS or a registry API.

Kubernetes operation itself: sd-cloud-devops. Balancing algorithms: sd-traffic-management.

## Sidecar and ambassador patterns

A **sidecar** is a helper container sharing the app's pod, network namespace and lifecycle. Specialisations: **ambassador** (proxies outbound calls), **adapter** (normalises output such as metrics), and **init/agent** (fetches secrets).

Native Kubernetes sidecars are init containers with `restartPolicy: Always`: on by default since v1.29, stable in v1.33. They start before the app, stop after it in reverse order, and do not block Job completion. This fixes the old troubles of an app starting before its proxy and Jobs that never finish.

```yaml
spec:
  initContainers:
  - name: proxy
    image: registry.internal/proxy:1.4
    restartPolicy: Always
    startupProbe: { httpGet: { path: /ready, port: 15021 } }   # app waits for this
  containers:
  - name: app
    image: registry.internal/app:42
```

**What sidecars are used for** ([overview, 2025](https://newsletter.systemdesign.one/p/sidecar-pattern)). A sidecar can also be a second process on the same server; a container is not required, which makes the pattern useful for a legacy monolith.

| Job | Typical | How the app talks to it | Watch for |
|---|---|---|---|
| Traffic proxy | Envoy | Outbound calls go to localhost; inbound TLS ends in the proxy | Added delay on both sides of each call; double retries |
| HTTPS for an app that has none | Envoy, nginx | App listens on `127.0.0.1` only | If the app also listens on the pod address, the proxy can be bypassed |
| Logs and metrics | Fluentd | File on a shared volume, or a local port | Log volume fills; usually better as a node agent (below) |
| Secrets | Vault Agent | File on a memory-backed volume | App must reread after rotation |

On secrets the overview also names environment variables. A sidecar cannot change the environment of a process that already runs, so rotation needs a file (or a local API) and a reload in the app.

**Costs to plan for**: a broken sidecar makes a healthy app look broken, so give it its own probe, metrics and alert. Decide per job whether the app should go on without it: logging yes, mTLS proxy no. Its version is part of your release matrix: an update means restarting all pods that carry it. Avoid the pattern where memory is tight or the two need very frequent small exchanges.

Prefer a library over a sidecar if you have one language and need little; prefer a node agent (DaemonSet) for logs.

**Sidecar or node agent? The 100 rule.** Shopify's test ([2014](https://shopifyengineering.myshopify.com/blogs/engineering/docker-at-shopify-how-we-built-containers-that-power-over-100-000-online-shops)): picture 100 small containers on one host and ask whether you want 100 copies of this helper. Log relays, metrics collectors and system monitors moved to the host. Arithmetic: a 50 MiB helper is 5,000 MiB as 100 sidecars and 50 MiB as one agent. The case for a sidecar is what the shared copy gives up: isolation between tenants, per-workload identity and independent upgrades. That is why proxies with mTLS identities were sidecars for years, while log agents were not.

## Service mesh

A mesh moves service-to-service networking (identity and mTLS, retries, timeouts, traffic splitting, telemetry, authorization) from applications into managed proxies.

- **Data plane**: proxies that handle each request (Envoy, linkerd2-proxy).
- **Control plane**: turns intent and discovery into proxy configuration, issues certificates. It is *not* on the request path: if it stops, existing proxies keep working with their last configuration, but new pods, endpoint updates and certificate renewals fail. So certificate lifetime (24 h is a common default) is your repair deadline.

Request path with sidecars: app → local proxy (route, balance, mTLS, retry) → remote proxy (terminate, authorize) → app. Two added proxy passes per hop, frequently ~1-3 ms at p99 in total, but strongly load and hardware dependent. Measure it.

Envoy's vocabulary: listener → filter chain → route → cluster → endpoint, delivered by LDS, RDS, CDS and EDS (collectively xDS). The names are needed to read `istioctl proxy-config` output.

### Sidecar vs ambient

| | Sidecar | Ambient (Istio; GA in 1.24) |
|---|---|---|
| L4 mTLS | Per-pod Envoy | Per-node ztunnel |
| L7 policy | Per-pod Envoy | Optional shared waypoint proxy |
| Upgrade | Restart every workload | Mostly independent of workloads |
| Isolation | Proxy failure hits one pod | ztunnel failure hits a node |
| Cost | Grows with pods | Grows with nodes plus waypoints |

Istio's documentation reports for release 1.24 at 1,000 rps with 1 KB payloads: sidecar about 0.20 vCPU and 60 MB, waypoint about 0.25 vCPU and 60 MB, ztunnel about 0.06 vCPU and 12 MB.

What hurts is usually the *reservation*: with 100 mCPU and 128 MiB requested per sidecar (Istio's usual defaults, check your profile), 500 pods reserve 50 vCPU and 62.5 GiB. Memory also grows with configuration: by default each proxy learns every service, so use the `Sidecar` resource or discovery selectors to limit scope.

### Do you need one

Yes if two or more apply: several languages; mandated mTLS with workload identity; frequent canary or mirroring at L7; ≥30-50 services; a team that will own it. No if the reason is "we have microservices". Alternatives:

| Need | Lighter option |
|---|---|
| mTLS only | Ambient L4 only, Cilium encryption, or cert-manager with in-app TLS |
| Retries and timeouts | Client library or gRPC service config |
| Metrics and traces | OpenTelemetry auto-instrumentation |
| Canary at the edge | Ingress or Gateway API weights |

A mesh does not give business-level authorization, end-to-end tracing without header propagation in your code, idempotency, or protection for asynchronous traffic.

### Configuration example

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata: { name: pricing }
spec:
  hosts: [pricing]
  http:
  - route:
    - { destination: { host: pricing, subset: v1 }, weight: 95 }
    - { destination: { host: pricing, subset: v2 }, weight: 5 }
    timeout: 800ms
    retries: { attempts: 1, perTryTimeout: 300ms, retryOn: "connect-failure,refused-stream,503" }
---
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata: { name: pricing }
spec:
  host: pricing
  trafficPolicy:
    connectionPool: { http: { http2MaxRequests: 200, http1MaxPendingRequests: 50 } }
    outlierDetection: { consecutive5xxErrors: 5, interval: 10s, baseEjectionTime: 30s, maxEjectionPercent: 30 }
  subsets:
  - { name: v1, labels: { version: v1 } }
  - { name: v2, labels: { version: v2 } }
```

Istio applies retries by default (2 attempts on certain failures at the time of writing) even if you configure none. Combined with app retries they multiply: 3 app tries × 3 mesh tries = 9 requests per call, and 81 through two such layers. Choose one retry layer, and turn mesh retries off for non-idempotent routes.

Rollout order: telemetry only → permissive mTLS → fix plaintext callers → strict per namespace → authorization (audit first, then default deny) → traffic policy. Upgrade using revisioned control planes with a canary namespace.

### Case: Snap's mesh (2018-2020)

By March 2020 Snap ran 300+ production services in 7 regions over AWS and Google Cloud, with about 10 million service-to-service requests per second, on Envoy sidecars and a control plane of its own ([article](https://eng.snap.com/monolith-to-multicloud-microservices-snap-service-mesh)). What transfers:
- **Hide the proxy's configuration.** Teams edit a small model in an internal web app: service, owner, clusters, dependencies, and only a few knobs (connect timeout, health check path, circuit breaker, retry policy). Exposing all of Envoy would have meant supporting every combination.
- **Treat configuration as a deployment.** Regenerated Envoy config goes first to a small subset of proxies, whose health is watched for minutes, and only then to the rest. One bad route rule can otherwise break every service at once.
- **One front door.** Services talk over a private regional network; per region only the API gateway faces the internet. It runs the same Envoy image and control plane, with extra filters for client login, rate limiting and load shedding.
- **Secure by default**: the sidecar enforces TLS and publishes metrics without action by the service team.

When it does not transfer: Snap wrote its own control plane for its scale, two clouds and its client authentication. With one cloud and a few dozen services, a stock mesh or none is the better trade.

Source correction: an [introduction from 2018, updated 2020](https://akomljen.com/kubernetes-service-mesh/) sells a mesh as features without code changes and as minutes of installation. The features are real, except that joining spans into one trace still needs your code to pass headers on. And installing is not the cost: upgrades, certificates, debugging and proxy resources are.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| 503 at pod start | App ran before the proxy | Native sidecar or hold-until-ready |
| 503 with Envoy flag `UF`/`UO`/`NR`/`UH` | Connect failure / overflow (circuit breaker) / no route / no healthy upstream | Read response flags first, then `proxy-config` |
| Sporadic resets on keep-alive connections | Server idle timeout shorter than client's | Server idle > client idle |
| All clients fail hours after a control plane outage | Certificates expired | Alert on control plane health and minimum remaining cert life |
| Healthy instances disappear together | Readiness on shared dependency, or registry session storm | Local-only readiness; panic threshold |
| New replicas get no traffic | Long-lived HTTP/2 | Max connection age, L7 balancing |
| Mass retries amplify an outage | Stacked retry layers | One layer, budgets |

Monitor: resolution errors and latency, endpoint count vs ready pods, config push time and rejected configs, proxy CPU and memory, cert expiry, added latency (client-side minus server-side histogram), response flags.

## Product status

Versions move quickly; verify before recommending. Known points: Open Service Mesh is archived; Linkerd's stable release artifacts have come from Buoyant under its own terms since 2024, while edge releases stay open source; Weaveworks, whose articles appear in the source list, closed in 2024. The listed NGINX Service Mesh documentation page returned 404 in December 2026, so treat that product as unavailable until confirmed. AWS App Mesh was announced for end of support in 2026.

Read: Envoy blog on [data plane vs control plane](https://blog.envoyproxy.io/service-mesh-data-plane-vs-control-plane-2774e720f7fc); Istio's [performance page](https://istio.io/latest/docs/ops/deployment/performance-and-scalability/); [Consul docs](https://www.consul.io/docs/index.html) (the old address leads to an index; start at service definitions and health checks). Source code to study: Envoy's `source/common/upstream`, ztunnel (Rust).
