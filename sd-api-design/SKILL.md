---
name: sd-api-design
description: "Design, review and debug APIs: REST, GraphQL, gRPC, SOAP, webhooks, WebSockets, SSE. Covers endpoints, status codes, errors, pagination, versioning, idempotency keys, batch and async jobs, gateways, BFFs, API security and testing. Use for: which endpoints do I need, should this be GraphQL, customers get charged twice on retry, change this field without breaking clients, push live updates to the browser, sockets drop after 60 seconds, API is slow. OAuth/JWT internals: sd-security-identity. Rate-limit algorithms: sd-reliability. HTTP versions: sd-networking."
---

# API design

An API is a promise to callers you do not control. Judge a design by three things: can a caller use it correctly on the first try, does it stay correct when the network fails, and can it change without breaking anyone.

## How to work a problem here

Settle these in order. Ask the user only for what changes the answer; otherwise state an assumption and go on.

1. **Who calls it, and who deploys them?** Same team, other teams, partners, or the public. This sets how costly a breaking change is, and so how strict the rest must be.
2. **What do callers do?** Write the 3-5 main journeys as sequences of calls. Too many sequential calls, or a call nobody needs, shows here before anything is built.
3. **Which interaction shape?** Answer now, answer later (operation resource), server pushes (SSE, WebSocket, webhook), or no answer needed (event, not an API).
4. **Which style?** Use the decision guide. Do not start here: style follows from 1-3.
5. **Model resources or methods** from the domain, not from tables. Give actions with a history their own resource.
6. **Walk each write through failure.** The client times out after the server commits: what happens on retry? Two clients write at once: who wins? This finds more real bugs than any naming review.
7. **Bound everything**: page size, body size, batch count, query cost, time, connections.
8. **Authorise per object**: how does each operation prove that this caller may touch this object?
9. **Plan change**: compatibility rules, deprecation path, contract checks in CI.
10. **Decide how you will know it works**: metrics per operation and per caller, typed error codes, request IDs.

For a **review**, go in the order of cost to fix later: contract and naming, compatibility, idempotency, authorisation, pagination, errors, then style nits.

For a **debugging** question, go to the failure table at the end of the matching reference file.

A full answer normally contains: assumptions, the endpoint or method list with request and response examples, error cases, idempotency and concurrency behaviour, limits, auth, evolution plan, and the rejected alternative with the reason.

## Decision guide

### Style

| Situation | Choose | Flips when |
|---|---|---|
| Public or partner API | REST/JSON + OpenAPI | consumers all want one shaped graph → GraphQL with cost limits |
| Internal, polyglot, high volume | gRPC | no L7 HTTP/2 balancing, or the browser is the main caller → REST or Connect |
| Many client teams over many services | GraphQL | one client or no platform team → BFF |
| One UI needs data shaped and joined | BFF or a composite endpoint | several UIs need overlapping shapes → GraphQL |
| Tell another company's backend | webhook + list endpoint | they cannot expose a URL → they poll a change feed |
| Existing enterprise system | SOAP behind an adapter | a REST version exists |
| Caller needs no reply | queue or event (sd-messaging-events) | |

### Server to client updates

| Need | Choose |
|---|---|
| Minutes-old data is fine | polling with ETag |
| One-way live updates, progress, token streaming | SSE |
| Frequent messages both ways | WebSocket |
| App not in the foreground | APNs/FCM |

### Defaults that rarely need debate

| Topic | Default | Change it when |
|---|---|---|
| Pagination | opaque cursor over keyset, `limit` capped | small admin table with numbered pages → offset |
| Versioning | `/v1`, additive changes only | many small breaking changes for many customers → date-pinned |
| Errors | RFC 9457 + stable `code` + request ID | GraphQL or gRPC, which have their own |
| Partial update | PATCH with merge-patch | array edits → JSON Patch; gRPC → field mask |
| Concurrency | ETag + `If-Match` → 412 | last write wins is truly fine |
| Creating things | POST + `Idempotency-Key` | client can choose the ID → PUT |
| Work beyond a few seconds | 202 + operation resource | |
| Batch | partial success, result per item | shared invariant in one database → atomic |
| IDs | opaque prefixed strings | |
| Money, time | minor units + currency; RFC 3339 UTC | |
| Authentication | OAuth 2/OIDC for users, scoped keys or mTLS for machines | high-value calls → also sign requests |
| Missing permission on a private object | 404 | caller already knows that it exists → 403 |

### Do you need a gateway

One to a few services: an L7 load balancer plus an auth library is enough. Add a gateway when several services need the same edge policy, or outsiders need keys, quotas and a portal. Keep business logic and object-level authorisation out of it.

## Reference map

| File | Read it when |
|---|---|
| [references/api-styles.md](references/api-styles.md) | picking REST, GraphQL, gRPC, RPC, SOAP; API vs SDK; where APIs sit in a web app |
| [references/rest-design.md](references/rest-design.md) | naming endpoints, methods, status codes, error format, ETags, which header to use, OpenAPI |
| [references/pagination-filtering.md](references/pagination-filtering.md) | any list endpoint; deep pages slow; items skipped or repeated; sync feeds |
| [references/versioning-compatibility.md](references/versioning-compatibility.md) | changing or retiring something callers use; comparing schema formats |
| [references/idempotency-batch-lro.md](references/idempotency-batch-lro.md) | retries, duplicates, bulk endpoints, slow jobs, timeouts |
| [references/grpc-protobuf.md](references/grpc-protobuf.md) | .proto design, field evolution, deadlines, gRPC load balancing and errors; Thrift, Avro |
| [references/graphql.md](references/graphql.md) | schema design, N+1, query cost, caching, federation, adoption |
| [references/gateway-bff.md](references/gateway-bff.md) | gateway pipeline, what does not belong in it, product choice, sizing, composition, BFF |
| [references/api-security.md](references/api-security.md) | auth choice, API keys, request signing, OWASP API risks, CORS |
| [references/api-testing.md](references/api-testing.md) | test strategy, contract tests, fuzzing, load tests |
| [references/performance.md](references/performance.md) | an endpoint or screen is slow; latency budget, payload size, compression, sync or async, scaling |
| [references/webhooks.md](references/webhooks.md) | sending or receiving webhooks, signatures, retries, SSRF |
| [references/realtime-connections.md](references/realtime-connections.md) | long polling, SSE, WebSocket, a million connections, reconnect storms |
| [references/sources.md](references/sources.md) | every collected link, to open and read originals |

Typical sets: a new public API needs rest-design, pagination, idempotency and security. A live-update feature needs realtime-connections. "Our partners keep breaking" needs versioning and testing. "The API is slow" starts with performance.

## Going deeper

| Level | What | Where |
|---|---|---|
| 1 Concept | what it is, when to use it | this file, first sections of each reference |
| 2 Mechanism | wire format, semantics | middle sections: HTTP methods, protobuf encoding, query execution, handshake |
| 3 Implementation | SQL, config, schemas, code | code blocks in each reference |
| 4 Production | sizing, failures, monitoring | closing sections of each reference |
| 5 Frontier | RFCs, papers, source, open problems | "Level 5" sections where present, then primary sources |

When the user keeps asking for more, go one level down on the *same* point instead of widening. Past what the files hold, open primary sources: RFC 9110 (HTTP semantics), 9457 (problem details), 6455 (WebSocket), 10008 (QUERY); the GraphQL and OpenAPI specifications; protobuf.dev and grpc.io; provider docs for limits; or links in `references/sources.md`. Then say which facts you checked and which you are recalling. Always recheck IETF drafts (idempotency key, rate-limit headers), cloud quotas and library defaults, as these change.

## Common mistakes

1. Generating a **new idempotency key per retry**, or not passing one to the payment provider.
2. Treating a **timeout as a failure**. The outcome is unknown.
3. Cursor pagination on a **non-unique sort key**, which silently skips rows.
4. Checking authentication at the gateway and **no ownership** in the service.
5. Returning **200 with an error body**, or 500 for bad input.
6. Calling a new enum value or a tighter validation "non-breaking".
7. Running gRPC through a **connection-level balancer**, then wondering why new pods are idle.
8. A GraphQL graph with request-count limits but **no query-cost limit**; believing that APQ is an allow-list.
9. Doing webhook work **before acknowledging**, and verifying signatures on re-serialised JSON.
10. WebSocket design without **resume, heartbeat, jittered reconnect and bounded queues**. Choosing WebSocket when SSE would do.
    Resuming by reading the log and *then* subscribing also loses whatever arrives between the two.
11. Retries at client, gateway and mesh together: 3 × 3 × 3 = 27 attempts.
12. Gateway timeout **shorter** than the backend's, so work continues after the caller got 504.
13. Exposing table structure as the API, which freezes the schema.
14. Shipping `/v2` without a way to know who still uses `/v1`.
15. A **GET that changes state**, common in operation-style APIs; crawlers, previews and retries will call it.
16. Choosing REST "for caching" and then reading through POST or without cache headers.
17. Adding a cache or more servers before counting calls and queries per request. The slow path returns at the next miss.

## Related skills

- **sd-security-identity**: OAuth, OIDC, JWT, sessions, secrets, mTLS
- **sd-reliability**: rate-limit algorithms, retries, circuit breakers, timeouts
- **sd-networking**: HTTP/1.1, 2 and 3, TLS, TCP, DNS
- **sd-traffic-management**: load balancers, proxies, CDN
- **sd-messaging-events**: queues, outbox, CDC, schema registries
- **sd-consistency-transactions**: sagas, isolation, distributed locks
- **sd-caching**: HTTP and CDN caching in depth
- **sd-architecture-microservices**: service boundaries, service mesh, composition
- **sd-payments-fintech**: payment APIs, ledgers, reconciliation
- **sd-observability**: tracing and SLOs for APIs
- **sd-case-studies**: complete designs such as chat and notifications
