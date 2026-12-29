# Choosing an API style

## What an API is a commitment to

An API is a contract that outlives its implementation. Once someone outside your deploy unit calls it, every observable behaviour (field order, error text, timing, undocumented defaults) can become a dependency; this is Hyrum's law. Four consequences:

- Adding is cheap and removing is very expensive, so publish less than you could. The maxim "when in doubt, leave it out" is Joshua Bloch's (recalled). His talk [How to Design a Good API & Why it Matters](https://www.infoq.com/presentations/effective-api-design) (posted 2006) is about Java library APIs; only its abstract was read here, so watch it before quoting.
- Design from the caller's use cases. Write client code for three different callers before writing a schema.
- "The backend may change anything behind the contract" ([API primer, 2026](https://algomaster.io/learn/system-design/what-is-an-api)) is the goal, and it holds only for behaviour that callers cannot observe. Moving a list from a database to a search index can change order, freshness and latency while the schema stays identical. Write down what is *not* promised (order, timing, error text), and vary it in test environments so nobody relies on it.
- Audience sets the rigour. **Private** (one team owns both ends) can change in a coordinated deploy. **Partner** needs notice and contracts. **Public** effectively never breaks.

## Remote is not local

RPC makes a network call look like a function call: a stub marshals arguments, a transport carries them, a server skeleton unmarshals and dispatches, and the result returns the same way. What the stub hides is what breaks systems:

| Local call | Remote call |
|---|---|
| succeeds or throws | succeeds, fails, or **unknown** (timeout after the server committed) |
| nanoseconds | roughly 0.2-1 ms in one zone, tens to hundreds of ms across regions |
| pass by reference | copy and serialise; size matters |
| same version | caller and callee deployed at different times |

So every remote method needs a deadline, a retry rule, an idempotency story and a compatibility rule, whatever the style.

Introductions sell RPC as a network call that feels like a library call, with `paymentService.charge(userId, amount)` as the example ([How RPC works](https://newsletter.systemdesign.one/p/how-rpc-works)). That example shows the trap well. If the call times out, the customer may or may not have been charged, and nothing in the signature says so. A safer signature shows the network: `charge(ctx, idempotencyKey, userId, amount) → charged | declined | unknown`. *Source correction:* the article calls RPC a protocol. It is a calling style; gRPC and JSON-RPC are protocols that implement it.

## Style comparison

| | REST/JSON | GraphQL | gRPC | SOAP | Webhook | WebSocket/SSE |
|---|---|---|---|---|---|---|
| Unit | resource | typed graph query | method on a service | operation in an XML envelope | event pushed to a URL | message on a long-lived connection |
| Contract | OpenAPI (optional) | SDL (mandatory) | .proto (mandatory) | WSDL/XSD (mandatory) | event schema, AsyncAPI | your own, AsyncAPI |
| Who shapes the response | server | client | server (field masks help) | server | producer | either |
| HTTP caching | native | only GET + persisted queries | none in practice | none (POST) | n/a | n/a |
| Browser | native | native | gRPC-Web or Connect | painful | n/a | native |
| Streaming | SSE/chunked | subscriptions | 4 modes, flow-controlled | no | n/a | yes |
| Debugging | curl | explorer | grpcurl + reflection | tooling | delivery log | hard |
| Cost lands on | client round trips | server and platform team | infra (L7 LB, browser bridge) | everyone | receiver reliability | connection state |

Source corrections:
- One source rates gRPC versioning "hard" and REST codegen "bad". Protobuf's field numbers make additive evolution easier than in most JSON APIs, and OpenAPI generators are mature.
- The same source calls gRPC newer than GraphQL. Both were open-sourced in 2015.
- Protobuf and Avro are serialisation formats with schemas (Avro also defines an RPC protocol that few use). gRPC is the RPC framework that usually carries protobuf; Thrift is both.
- Introductions often say GraphQL is hard to cache because every query is a POST to one URL ([example](https://newsletter.systemdesign.one/p/api-concepts-every-software-engineer-should-know)). That is the default, not a limit: persisted queries sent by GET are cacheable ([graphql.md](graphql.md)). The same article's advice to set a depth limit and a cost budget from the first day is sound.

## Which style to pick

Go down the list and stop at the first match.

1. **A third party's backend must learn that something happened** → webhook, plus a pull endpoint to reconcile ([webhooks.md](webhooks.md)).
2. **Server must push to a browser or app**: one-way → SSE; two-way and frequent → WebSocket ([realtime-connections.md](realtime-connections.md)).
3. **Public API for unknown developers** → REST/JSON with OpenAPI. Reach and curl-ability beat efficiency.
4. **Service to service inside one organisation** → gRPC if you have several languages, high call volume or streaming, and your mesh or balancer does L7 HTTP/2. With modest traffic and a team that knows HTTP/JSON, REST is fine.
5. **Many client teams composing screens from many services** → GraphQL, only with a team to own the graph. One client and one backend do not justify it; a BFF is cheaper.
6. **Bank, telecom, government or ERP that already speaks it** → SOAP. Wrap it in an adapter.
7. **The caller does not need an answer now** → do not use a synchronous API. See sd-messaging-events.

Mixed is normal: REST at the public edge, gRPC inside, GraphQL or a BFF for own apps, webhooks out. Keep one domain model behind them so the edges stay thin.

### What flips the decision

- GraphQL → REST: public anonymous traffic with high cacheability; nobody to run cost limits; mostly writes.
- REST → GraphQL: mobile screens needing many sequential round trips; endpoint-per-screen sprawl.
- gRPC → REST: the browser is the main caller; partners must debug it; proxies in the path break HTTP/2 trailers.
- REST → gRPC: serialisation is a real share of CPU in profiles; you need deadlines and cancellation that propagate.

### Does the format matter for speed

Claims such as "gRPC is 5x faster" depend on payload and language. Protobuf usually gives smaller numeric-heavy payloads and cheaper parsing, but a mostly-text payload barely shrinks, and gzip narrows the gap. If a call spends 20 ms in the database and 0.3 ms on JSON, switching format saves at most about 1.5% (0.3 / 20.3). Migrate for contracts, deadlines and streaming; measure before migrating for speed.

## REST versus RPC thinking

RPC names behaviour (`CancelOrder`), REST names state (`/orders/42`). Neither covers everything:

| Need | REST-ish | RPC-ish |
|---|---|---|
| Fetch a person | `GET /people/123` | `GetPerson(id)` |
| Change a field | `PATCH /people/123` | `UpdatePerson(person, mask)` |
| Domain transition with rules | `POST /orders/42/cancellation` or `POST /orders/42:cancel` | `CancelOrder(id, reason)` |
| Query across types | `POST /searches` or `QUERY /orders` | `SearchOrders(filter)` |

**What the choice really is.** "RPC or REST" compares unlike things: RPC is a way to invoke code in another process, REST is a set of constraints on an interface, and HTTP is one protocol that follows them. You can meet REST's constraints over an RPC library, and send RPC over HTTP ([Trautmann, 2012](https://web.archive.org/web/20170608193645/http://etherealbits.com/2012/12/debunking-the-myths-of-rpc-rest/)). The practical question is how much of HTTP's shared meaning your calls should use:

| Property | What decides it | Verdict |
|---|---|---|
| Understood without docs | Standard methods: `DELETE /items/456` against `deleteItem`, `removeIt`, `trash` | Resource style wins |
| Consistent across teams | Methods and nouns give a frame; operation names need a strict style guide | Resource style, slightly |
| Natural for processes, or over an operation-shaped legacy system | How verbs map to the domain | Operation style |
| HTTP caching | GET, a stable URL and cache headers, whatever the URL is called | Tie, *if* reads use GET |
| Describable in OpenAPI, documentation, tooling | The contract | Tie |
| Server can change the workflow alone | Links the client follows, instead of procedures fixed at build time | Hypermedia only |

This follows [API Handyman's scoring](https://apihandyman.io/do-you-really-know-why-you-prefer-rest-over-rpc/) (2015), where REST won on one criterion, predictability, and all others were a draw. The two articles seem to disagree on caching. Trautmann says a stock proxy such as Squid can cache plain HTTP but not RPC; API Handyman says RPC over GET caches equally well. Both hold: gRPC, SOAP and JSON-RPC normally send opaque POSTs, which no generic cache can reuse, while `GET /readPerson?personid=1234` with proper headers is as cacheable as `/persons/1234`.

The last row is rarer than REST advocates suggest. Following links works for a person choosing among them; a program must already know what each link *means*. So links save clients from building URLs and copying rules, and do not remove the need to update them for a new feature.

One rule is absolute in either style: **never let GET change anything.** Operation-style APIs that choose GET or POST by parameter count end up with `GET /deleteItem?itemId=456`, which a crawler, link preview, prefetch or automatic retry will call.

*Source corrections:* the 2012 post says representations travel in the body of the HTTP request (it means the response) and that all REST communication must be cacheable; the constraint is that responses *state* whether they are. The 2015 post calls `DELETE` the only way to delete, but bulk, soft or reasoned deletion often deserves its own resource or command.

RPC fits when operations are verbs with invariants. REST fits when intermediaries (caches, gateways, generic clients) should understand calls without reading the body. "HTTP RPC with good nouns and correct status codes" is a respectable place to land, and is what most APIs labelled REST are. Mixing both styles in one API is fine when each part is consistent. More discussion (not opened): [REST vs JSON-RPC](http://stackoverflow.com/questions/15056878/rest-vs-json-rpc).

## SOAP

SOAP is an XML envelope (`Header` + `Body`), a contract in WSDL, types in XSD, and errors as `Fault`. It usually travels as `POST` with everything decided inside the body, so HTTP infrastructure sees nothing useful. Its remaining strength is standardised message-level signing and encryption that survive intermediaries (WS-Security), plus reliable-messaging extensions.

Integrating with a SOAP system:
- Generate the client from the WSDL, and pin the WSDL in your repo.
- SOAP 1.1 uses `text/xml` plus a `SOAPAction` header; 1.2 uses `application/soap+xml` with an `action` parameter. Mismatches appear as HTTP 415 or an opaque 500.
- Parse the fault code before retrying: a client/sender fault is permanent even though it may arrive with HTTP 500.
- Disable DTDs and external entities in the XML parser (XXE), and cap entity expansion.
- Put it behind an anti-corruption adapter that exposes your own domain types.

## API versus SDK

The API is the wire contract. An SDK is a library that speaks it and adds auth, retries with backoff, pagination iterators, typed errors and idempotency keys. Ship SDKs when integration correctness matters: SDK defaults are the only reliable way to make most callers retry properly.

- Generate from the contract; hand-write a thin ergonomic layer on top.
- Send a version in `User-Agent` (`acme-python/3.2.1`) so you can see who is stuck on an old release.
- SDK semver and API version are separate. Document the mapping.
- Mobile SDKs live for years in installed apps: the server must tolerate the oldest one.

Prefer a native library alone, with no public wire API, when you know the target platform and need tight control over performance and error handling.

## Where the API sits in a web application

A production request typically crosses DNS → CDN → load balancer or gateway → app tier → caches, database, search → job queue for slow work, with CI/CD, monitoring and alerting around it. API decisions map to those layers:

| Layer | API decision that enables it |
|---|---|
| CDN | cacheable GETs, `Cache-Control`, `Vary`, no per-user data on shared URLs |
| Load balancer | statelessness, health endpoints |
| Gateway | consistent paths and auth, operation-level limits |
| App tier | idempotent writes so retries are safe |
| Job queue | 202 + operation resource instead of a 60-second request |
| Search | query endpoints separate from resource endpoints |
| Monitoring and alerting | stable route templates, request IDs, typed error codes |
| CI/CD | contract diff as a merge gate |

## Learning order

HTTP semantics → one style in depth (REST) → auth → documentation from a contract → pagination, idempotency, versioning → performance (caching, limits, indexes, load tests) → gateways → a second style → integration patterns (webhooks, polling, events, batch). Frameworks (Spring, FastAPI, Express, Django, Flask) are interchangeable; the semantics are not.

## Level 5

- Fielding's dissertation, chapter 5: what REST constrains and why. Compare with most "REST" APIs.
- Google API Improvement Proposals (google.aip.dev): the most complete public rulebook for resource-oriented APIs over gRPC and HTTP.
- Zalando and Microsoft REST guidelines for organisation-level governance.
- [Building Services at Airbnb, Part 1](https://medium.com/airbnb-engineering/building-services-at-airbnb-part-1-c4c1d8fa811b): an IDL-centred service framework in a large company. Read it before quoting details.
- Open problem: machine callers. LLM agents choose operations from descriptions, so naming, small responses, dry-run modes and actionable errors matter more. MCP is a current convention for exposing tools; check its spec, since it moves fast.
