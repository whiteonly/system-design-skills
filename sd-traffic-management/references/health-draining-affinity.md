# Health checks, draining, slow start and sticky sessions

## Three kinds of health signal

| Signal | Sees | Misses | Speed |
|---|---|---|---|
| Active probe | process down, port closed, bad config | faults real requests hit but the probe does not | interval x threshold |
| Passive (outlier detection) | real errors and latency | idle backends; needs traffic volume | seconds at high rate |
| Self-reported load or status | saturation, deliberate drain | a wedged process that still reports fine | per response or per report |

Use active probes for membership and passive detection for misbehaviour. Alone, active checks miss gray failure: a server that answers `/healthz` and fails 30% of requests.

## Detection arithmetic

Worst case time to eject is about `interval x unhealthy_threshold + timeout`. With a 10 s interval, threshold 3 and 5 s timeout, up to 35 s. With 10 backends at 5,000 req/s, one dead backend receives 500 req/s, so up to 17,500 requests hit it. Retries on connect failure are what hide that window, not faster probes.

Probe load: `checkers x backends / interval`. 200 Envoy sidecars probing 100 backends every 5 s is 4,000 probes/s across the fleet, 40/s on each backend. For a mesh, let the control plane or passive detection carry health instead.

False positives: with independent 1% probe loss, threshold 3 gives a false eject on 1 in 1,000,000 windows. Loss is correlated in practice (a GC pause, a full NIC), so correlated ejection of many backends is the real risk.

## What the probe should check

- **Liveness**: should this process be restarted? Never include dependencies.
- **Readiness**: should this instance get traffic? Include only things local to the instance: warmed caches, loaded config, open listeners, a full worker queue.
- **Deep checks** of shared dependencies are dangerous at the balancer. If every instance checks the same database and it blips, all instances go unhealthy at once and a partial slowdown becomes a total outage. Report dependency state on a separate endpoint for alerting. Tutorials still recommend a `/health` that verifies the database; use that for a dashboard, not for the balancer.

Three probe mistakes, all described in HAProxy's [2008 architecture guide](http://www.haproxy.org/download/1.2/doc/architecture.txt) and still made:

- **A stand-in answers the probe.** A tiny separate service on the health port stays up while the app is dead. Forward the health port to the real app.
- **A middlebox answers the probe.** Some firewalls complete the TCP handshake for a dead server behind them, so a connect check always passes. Check with a TLS hello or a real request.
- **The process exists, so it is healthy.** `killall -0 haproxy` proves only that. Make the check fetch something.

Run the probe through the same thread pool and port as real traffic, or a saturated server will look healthy. Then make it cheap, and give it priority or a small reserved slot, otherwise overload itself causes ejection, which raises load on the rest and cascades.

## Panic and fail-open

If most backends look unhealthy, suspect the checker or a shared cause. Sending all traffic to the few "healthy" survivors will kill them.

- Envoy: below 50% healthy (default `healthy_panic_threshold`), it ignores health and spreads over all hosts. `fail_traffic_on_panic` rejects instead.
- AWS ALB: if healthy targets fall below the configured minimum, it routes to all registered targets.
- HAProxy: `option allbackups` and backup servers; `nbsrv` ACLs let you serve a fallback when few servers remain.

Set the threshold from capacity: if you need 60% of the fleet to carry peak, panic at 50% is about right. For a sharded or strongly stateful service, fail closed, because the wrong host cannot answer anyway.

## Outlier detection

Envoy, with defaults from the current docs (December 2026) in comments:

```yaml
outlier_detection:
  consecutive_5xx: 5                       # default 5
  consecutive_gateway_failure: 5
  enforcing_consecutive_gateway_failure: 100   # default 0, i.e. off
  interval: 10s                            # default
  base_ejection_time: 30s                  # default; grows with each ejection
  max_ejection_time: 300s                  # default
  max_ejection_percent: 30                 # default 10
  success_rate_minimum_hosts: 5            # default
  success_rate_request_volume: 100         # default, per interval
```

- `max_ejection_percent` 10 with 5 hosts: one host may still be ejected or none, depending on version; check `always_eject_one_host`.
- Do not count 5xx that the client caused, or a bad client can eject your fleet. Count connect errors, resets and timeouts first.
- **Fast-fail magnet**: a broken host that returns errors in 1 ms has the fewest requests in flight, so least-request sends it *more* traffic. Outlier detection is a required partner to load-aware algorithms.

AWS ALB offers anomaly mitigation on the weighted-random algorithm, comparing each target's error rate with its peers; it needs at least three healthy targets.

## Connection draining

Goal: no request sees an error because an instance left. The hard part is that "stop sending" and "stop serving" happen on different machines.

"Healthy" and "accepting new clients" are therefore two separate answers. The old HAProxy trick was two ports onto the same app: closing the first stopped new sessions, and the second kept users with a cookie on the server until they left. Today that is a `drain` state or a deregistration delay. Check that yours keeps *sticky* sessions on the draining server, not only open connections.

Draining is for a *planned* exit. A backend that has died or hangs will not finish its work, so waiting 30 s for it only makes clients wait. On a hard failure close its connections at once, so that callers can retry (HAProxy: `on-marked-down shutdown-sessions`). Drain when a server reports itself unready but still answers.

Correct order:
1. Instance starts failing readiness, or the deployer deregisters it. **It keeps serving.**
2. Wait for every balancer to notice: probe interval x threshold, or control plane propagation.
3. Ask clients to leave: `Connection: close` on HTTP/1.1 responses, `GOAWAY` on HTTP/2, close frames on WebSockets with a randomised delay.
4. Finish in-flight work up to a deadline.
5. Close listeners, then exit.

Kubernetes makes step 2 explicit, because endpoint removal and `SIGTERM` happen at the same time:

```yaml
terminationGracePeriodSeconds: 60     # must exceed preStop + longest request
containers:
- name: api
  lifecycle:
    preStop:
      exec: { command: ["sleep", "15"] }   # outlast endpoint propagation
  readinessProbe:
    httpGet: { path: /ready, port: 8080 }
    periodSeconds: 5
    failureThreshold: 2
```

Budget: 15 s preStop + 30 s longest request = 45 s, under the 60 s grace. If the external LB takes longer to deregister than the pod lives, you get 502s; align `deregistration_delay` (300 s by default on ALB, too long for most stateless APIs) with your longest request.

Long-lived connections never drain by themselves. Cap their age (`max_connection_duration`, gRPC `MAX_CONNECTION_AGE`) with jitter, and move clients in waves.

**Proxy restarts** need the same care. Options: Nginx `reload` (old workers finish their connections, and linger with old config if WebSockets stay open: set `worker_shutdown_timeout`), HAProxy master-worker with listener FD passing, Envoy hot restart. [Yelp](https://engineeringblog.yelp.com/2017/05/taking-zero-downtime-load-balancing-even-further.html) wrote about dropping no connections across HAProxy reloads.

SoundCloud drains without a configuration deploy (which took hours): a small agent on every node answers HAProxy's `agent-check`. When the node is cordoned in Kubernetes, the agent changes the server state and traffic moves away. A second per-service port reports a weight taken from an annotation, so traffic shifts between deployments or clusters in seconds ([source](https://developers.soundcloud.com/blog/how-soundcloud-uses-haproxy-with-kubernetes-for-user-facing-traffic)).

## Slow start

A cold instance has empty caches, an unwarmed JIT and no pooled connections. Ramp its weight from a small share to full over the warm-up time.

- Nginx `slow_start` is commercial-only and does not work with `hash`, `ip_hash` or `random`. HAProxy has `slowstart 30s` on `server` lines. Envoy has `slow_start_config` for round robin and least request. ALB supports it only with round robin.
- Under least-request, a new host has zero in flight and gets a burst. Slow start matters most there.
- If many instances start together, slow start does nothing: all are equally cold. Warm them before readiness, or add capacity in batches.

## Sticky sessions

Stickiness (session affinity) sends a client back to the same backend.

| Method | How | Weakness |
|---|---|---|
| LB-issued cookie | cookie names the backend | HTTP only, client must accept cookies |
| App cookie learned by LB | LB maps session ID to backend | shared table across LBs, or lost on failover |
| Source IP hash | hash of client IP | corporate NAT and mobile carriers put thousands behind one IP; mobile clients change IP |
| Header or key hash | consistent hash of user or tenant ID | hot keys |
| Sticky round robin | first pick by rotation, then pinned | same skew as cookies over time |

```
# HAProxy: insert a cookie, but keep it private to the proxy
backend app
    balance leastconn
    cookie SRV insert indirect nocache httponly secure
    option redispatch            # pick another server if the pinned one is dead
    server a1 10.0.0.11:8080 check cookie a1
    server a2 10.0.0.12:8080 check cookie a2
```

What it costs:

- **Skew**: new servers get only new sessions. Double the fleet during a spike and the old half stays hot until sessions expire.
- **Loss**: a dead backend loses its sessions. Stickiness is an optimisation, never durability.
- **Slow drains**: deploys wait for the longest session.
- **Cached cookies**: with a shared cache in front of the balancer, a stored response that carries the inserted cookie sends everyone to one server. HAProxy's `nocache` keyword marks such responses private.

**Sticky across two sites without shared sessions.** Put a site name in a second cookie. Each entry proxy sends a returning user to the site in the cookie, over the private link if its own site was not the one named, and sends users without a cookie to the local site. When one site loses its internet link, running sessions survive through the other site while new users stay local, so only old sessions load the link between them. The cost is long detours. It fits internal apps that cannot externalise their state.

Prefer, in order: stateless servers with a signed token; a shared session store (Redis or a database); stickiness as a *cache-locality hint* where a miss is slow but correct; hard stickiness only when state truly lives in the process (WebSocket rooms, game servers, uploads in progress), and then route explicitly by key through a directory rather than by accident of a cookie. A discussion of the basic trade: [sticky and non-sticky sessions](https://stackoverflow.com/questions/10494431/sticky-and-non-sticky-sessions).

ALB notes: stickiness needs cross-zone on; duration 1 s to 7 days; not available with weighted random.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Whole fleet unhealthy at once | probe checks a shared dependency | local readiness only; panic threshold |
| Flapping in and out | threshold 1, tight timeout, overload | hysteresis: fast out (2-3), slow in (more successes); shed load |
| 502/504 spike on each deploy | process exits before LB notices | preStop delay, drain order |
| One host high error rate, still in pool | probe path differs from real path | outlier detection |
| New hosts time out when added | cold start burst | warm before ready, slow start |
| Healthy per LB A, dead per LB B | partial network fault | compare health across checkers; probe from where traffic flows |

## Monitoring

Healthy count over total, ejections per minute, time in panic mode, health transitions per host (flap rate), requests to backends in draining state, 5xx within 60 s of a deploy, session skew (max/mean sessions per backend), and probe latency as an early saturation signal.
