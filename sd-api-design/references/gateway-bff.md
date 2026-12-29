# API gateways and BFFs

## What a gateway is

A reverse proxy that understands your APIs: a single entry point that hides internal topology and applies policy common to all calls. Compared with neighbours:

| Component | Knows about | Typical job |
|---|---|---|
| L4 load balancer | connections | spread TCP |
| L7 load balancer / ingress | hosts, paths | route, terminate TLS |
| **API gateway** | routes, consumers, keys, quotas | north-south policy |
| Service mesh | service identity | east-west mTLS, retries, telemetry |
| BFF | one client's screens | compose and shape |

These overlap in products (Envoy can be most of them). Decide which *job* you need before the product.

## The request pipeline

Order matters: reject cheaply first.

1. Terminate TLS, assign a request ID, enforce size and header limits.
2. Match the route by host, path and method.
3. Coarse filters: allow and deny lists, WAF, per-IP limit (before auth, so credential stuffing is limited too).
4. Authenticate: validate a token locally against cached keys, or call an identity provider.
5. Per-consumer quota (after auth, since it needs the identity).
6. Validate the request against the schema.
7. Transform: strip client-supplied identity headers, add verified ones, translate protocol (REST → gRPC).
8. Serve from cache if allowed, else forward with a timeout, a circuit breaker, and retries only for idempotent calls.
9. Transform the response, normalise errors, emit logs, metrics and traces.

Step 7's stripping is essential: if a client can send `X-User-Id` through, it can be anyone.

## What an API gateway should and should not do

| Put in the gateway | Keep out |
|---|---|
| TLS, routing, authentication, coarse scopes | object-level authorisation (needs domain data) |
| quotas, rate limits, size limits | business rules, pricing |
| request IDs, access logs, metrics | orchestration across several services |
| canary and version routing | database access |
| CORS, compression, simple caching | heavy per-team transformations |

Every rule in a shared gateway needs the gateway team to change it. When teams queue for gateway changes, you have rebuilt the enterprise service bus. Let teams own their route config as code in their own repos, validated in CI.

### A gateway that does too much

A [2024 walkthrough](https://blog.algomaster.io/p/what-is-an-api-gateway) follows "Place order" in a food app through eight gateway steps, with sample code. The order of steps is a useful picture. Several of them are mistakes seen in real gateways:

| In the walkthrough | What goes wrong | Instead |
|---|---|---|
| The gateway coordinates order, stock, payment and delivery services | payment succeeds, driver assignment fails, and a stateless proxy is left with half an order and no record | forward to the order service, which runs a saga (`sd-consistency-transactions`) |
| It calls a geocoding API to turn the address into coordinates | domain logic and a third party's outages now sit in front of every route | do it in the order or delivery service |
| It sends each token to an identity provider | one remote call per request, and its outage is yours | check the signature locally with cached keys; call out only for opaque tokens, cached briefly |
| Rate limit by `INCR`, then `EXPIRE` when the count is 1 | if the process dies between the two, the key never expires: once over the limit, that user is blocked for good | one atomic step: a Lua script, or `SET key 0 EX 60 NX` before `INCR` in one `MULTI` |
| The same fixed 60 s window, 10 per minute | 10 at 0:59 and 10 at 1:00 are 20 in a second or two | sliding window or token bucket (`sd-reliability`) |
| It forwards the incoming headers as they are | a client can supply its own `X-User-Id`, and `Host` is wrong for the backend | remove, then set (step 7 above) |
| It reads the content type without checking that it exists | a missing header becomes a crash and a 500 | 415 for a missing or unsupported type |
| It caches the response under the order ID | the next caller who knows the ID gets it with no ownership check | cache only shared data, or put the user in the key |

## API gateway use cases

- **Edge for microservices**: one hostname and auth model over many services.
- **Partner ecosystem**: outside parties get keys, quotas and a developer portal over your capabilities.
- **API marketplace or product**: plans, metering, billing and onboarding.
- **Bridging platforms**: a stable façade over legacy, multi-cloud and new systems; also the hinge of a strangler migration.

Two symptoms that say the edge is missing, from a [beginner's walkthrough](https://newsletter.systemdesign.one/p/how-api-gateway-works): clients hold a separate public URL for each service, so every split or move of a service breaks them; and phones download the payload that was designed for desktops. The first calls for a gateway, the second for a BFF or sparse fields. The article lets the gateway detect the device from request headers. Prefer an explicit signal (a route, client ID or app version header): `User-Agent` is unreliable, and any header that changes the answer must be in the cache key.

*Source correction:* the same article lists authorisation among the non-business logic to move out of the services. That holds for coarse checks (valid token, scope). Whether this user may see this order needs domain data and stays in the service.

Examples: Amazon API Gateway, Apigee, Azure API Management, Kong, Envoy Gateway, Tyk, KrakenD, NGINX. (*Source correction:* "Azure API Gateway" is really Azure API Management.) On Kubernetes, the Gateway API resources (`HTTPRoute`, `GRPCRoute`) are the vendor-neutral configuration.

| Choose | When |
|---|---|
| Managed (cloud) | small team, spiky traffic, serverless backends; watch per-request price and limits |
| Self-hosted (Kong, Envoy) | high steady volume, custom plugins, data residency |
| Full API management | external developers, plans, billing |
| None, just an L7 balancer | one or a few services; use a library for auth |

### Limits to check first

Amazon API Gateway REST (checked December 2026; confirm in current docs): 10 MB payload, 29 s default integration timeout, 300 resources per API by default. Similar ceilings exist everywhere and shape your API: large files need presigned URLs, slow work needs 202.

## Example: Envoy route with safe defaults

```yaml
routes:
- match: {prefix: "/v1/orders", headers: [{name: ":method", string_match: {exact: GET}}]}
  route:
    cluster: orders
    timeout: 2s
    retry_policy: {retry_on: "connect-failure,refused-stream,503", num_retries: 1, per_try_timeout: 0.9s}
- match: {prefix: "/v1/orders"}
  route: {cluster: orders, timeout: 5s}        # writes: no automatic retry
request_headers_to_remove: ["x-user-id", "x-tenant-id"]
```

## Availability, latency and sizing

A gateway is in series with everything, so its availability bounds yours: gateway 99.99% × service 99.9% = 99.89%. Run it in at least two or three zones, stateless, with shared state (rate counters) allowed to fail open. Decide fail-open or fail-closed per filter: rate limiting usually open, authentication always closed.

Latency: a proxy hop with local JWT validation typically costs around a millisecond in the same zone; a remote auth call per request adds its full latency and availability, so cache decisions briefly.

Connections: by Little's law, 10,000 requests/s at 200 ms mean 2,000 in flight; if a backend slows to 2 s, 20,000. Cap concurrency per upstream (bulkhead), or one slow service exhausts the gateway for all.

Blast radius: split gateways by audience (public, partner, internal) and roll config out gradually. A bad global config push is the most common total outage in this layer.

## Composition

Combining calls saves client round trips, but:
- Parallel fan-out inherits the slowest call. If each of 10 calls is slow 1% of the time, 1 − 0.99^10 = 9.6% of composites are slow.
- Requiring five 99.9% services gives 0.999^5 = 99.5%. Mark parts optional and return partial results with an explicit marker.
- Set a deadline for the whole, less for each part.

Put composition in a BFF or GraphQL layer, not in gateway config.

## Backend for Frontend (BFF) pattern

One backend per *user experience*, owned by that client's team. Sam Newman popularised the pattern. It aggregates, trims and formats for one UI, and absorbs change so that core services stay generic.

Use it when clients differ (mobile wants 5 fields, web wants 50), when a general API is collecting `?for=mobile` flags, or when the front-end team waits on back-end teams. Skip it with one client, or when sparse fields would do.

Rules:
- The team that owns the UI owns the BFF.
- No domain logic: if two BFFs need the same rule, it belongs in a service.
- One per experience, not per screen or per platform by reflex; iOS and Android often share one.
- Browser BFFs are also a security pattern: tokens stay on the server and the browser holds only an HttpOnly, SameSite session cookie (then you need CSRF protection). See sd-security-identity.
- GraphQL can be the BFF for several clients at once ([graphql.md](graphql.md)).
- Server-side framework routes (Next.js, Remix) are BFFs in effect; treat them with the same limits, timeouts and monitoring.

## Failure modes and monitoring

| Symptom | Cause | Fix |
|---|---|---|
| All APIs down after a change | global config push | staged rollout, validation, instant rollback |
| 502 bursts at low traffic | backend closes idle connections before the gateway does | backend keep-alive longer than the gateway's idle timeout |
| 504 but the backend logs success | timeout order inverted | client > gateway > service |
| Unrelated APIs slow together | shared pool exhausted by one upstream | per-upstream limits, circuit breakers |
| Load triples during an incident | retries at gateway, mesh and client | retry in one place |
| Auth provider blip = outage | remote check per request | local validation, cached keys |
| Service reachable around the gateway | no network policy | mTLS or private networking; services verify identity too |

Monitor: gateway-added latency (total minus upstream), rejects by reason (auth, quota, schema), upstream errors per route, open connections, config version per instance, certificate expiry.
