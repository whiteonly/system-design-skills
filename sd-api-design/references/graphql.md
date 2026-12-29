# GraphQL

## What it is and what it trades

A typed schema describes a graph. Clients send a query naming exactly the fields they want, and the server runs a resolver per field. It was built inside Facebook from 2012 and released in 2015. It is a query language over *your code*, not over your database.

You gain one round trip per screen, precise field usage data, strong types and independent client evolution. You pay with server-side complexity: unpredictable query cost, no free HTTP caching, per-field authorisation and a graph that needs governance.

*Source corrections:* the sources disagree on whether complexity lands on client or server; it lands mostly on the server and platform. One lists "over-fetching by design" as a drawback: the client response is exact, but the server may still over-fetch *behind* resolvers. One describes subscriptions as notices about schema modifications; they deliver **data** events.

More claims to correct, from a [REST vs GraphQL comparison (2025)](https://blog.algomaster.io/p/rest-vs-graphql) that is otherwise a fair overview:
- *GraphQL solves the N+1 problem.* It removes N+1 *round trips from the client*. The same fan-out moves to the server's resolvers, where you must batch it (next sections).
- *It avoids versioning.* Adding fields is safe in REST too. Removing or changing one breaks clients in both. What GraphQL adds is knowing which clients still ask for a field.
- *Choose it for real-time updates.* Subscriptions still run over WebSocket or SSE and bring the same work. Need for live data alone is no reason to adopt a graph.
- *Rate limits, depth limits and cost analysis protect the database.* Only with bounded lists. Its sample schema returns `posts: [Post!]` with no `first` argument, so a shallow query can still read a whole table.

GraphQL replaces neither REST nor your services. It usually sits in front of them.

## Schema design

```graphql
type Query {
  order(id: ID!): Order
  orders(first: Int!, after: String, filter: OrderFilter): OrderConnection!
}
type Order { id: ID!  status: OrderStatus!  customer: Customer  items(first: Int!): OrderItemConnection! }
type Mutation { cancelOrder(input: CancelOrderInput!): CancelOrderPayload! }
type CancelOrderPayload { order: Order  userErrors: [UserError!]! }
```

- Design from the product domain and client needs. An auto-generated copy of tables exposes storage as contract.
- **Nullability**: a non-null field that errors nulls its parent, and bubbles up to the nearest nullable ancestor. So `!` on a field served by another service can blank the page. Non-null for IDs and same-row data; nullable across service boundaries.
- **Mutations**: name by intent (`cancelOrder`), one `input` object, a payload with the changed object and typed user errors. Root mutation fields run serially; there is no transaction across them.
- **Lists**: always paginated, with a required `first` and a maximum. The Relay connection shape (`edges`, `node`, `pageInfo`) is the common form.
- **Evolution**: add freely, mark `@deprecated(reason:)`, remove when recorded operations show zero use. New enum values and union members still break careless clients.

## Execution and the N+1 problem

The executor walks the query level by level. A list of 50 orders, each resolving `customer`, triggers 1 + 50 = 51 lookups; add `customer.company` and it is 101.

**DataLoader** fixes it: `load(id)` calls made in the same tick are collected, and one batch function runs.

```js
const customers = new DataLoader(async ids => {
  const rows = await db.query('SELECT * FROM customers WHERE id = ANY($1)', [ids]);
  const byId = new Map(rows.map(r => [r.id, r]));
  return ids.map(id => byId.get(id) ?? null);   // same order and length as ids
});
```

51 lookups become 2. Rules:
- One loader set **per request**. A shared one leaks data between users and never refreshes.
- Return results in input order, with nulls for missing.
- Authorise inside the loader or below, since it is the real data access.
- It needs batch endpoints downstream; without them you only move the N+1 to another service.
- `items(first: 5)` per parent needs a window function or lateral join, not one IN query.

Alternative: look ahead at the selection set and build one join, as compilers over SQL do (Hasura, PostGraphile). Fast for a database-shaped graph, awkward across services.

## Protecting the server

Nesting multiplies. `friends(first:100)` nested three levels asks for 100 + 10,000 + 1,000,000 = 1,010,100 nodes in a tiny query. Request-count rate limits mean nothing here.

| Control | Stops | Note |
|---|---|---|
| **Trusted documents** (allow-list of registered operations) | everything ad hoc | best option when you own all clients |
| Depth, alias, root-field and token limits | recursion, alias floods | cheap baseline |
| Cost analysis: sum over (list size × child cost) | expensive but shallow queries | required for public graphs; charge rate limits in cost points |
| Timeouts and a node budget at run time | wrong estimates | |
| Batching limits | many login attempts in one request | |
| Introspection off | casual discovery | not a security control |

Automatic persisted queries (APQ, client sends a hash and registers on a miss) save bandwidth but **accept any query**; they are not an allow-list.

Authorisation belongs in the domain layer, checked per object, because the same `Customer` is reachable by many paths. Schema directives are fine for coarse rules.

## Transport, errors and caching

- One endpoint, usually POST. Classic servers return 200 with an `errors` array beside partial `data`, so HTTP monitoring sees nothing. The GraphQL-over-HTTP draft adds `application/graphql-response+json`, under which a request that fails before execution can use 4xx/5xx; partial results remain 2xx.
- Put machine codes in `errors[].extensions.code`. Model expected failures (out of stock) in the schema as payload fields or unions, and keep `errors` for exceptional ones.
- **Edge caching**: persisted query over GET (`?id=hash&variables=…`) with a TTL equal to the minimum of the fields' cache hints; any private field makes the response private.
- **Client cache**: normalised by `__typename:id`, so always select `id`. **Server**: per-request loaders, then entity caches keyed by object, not whole-query caches.
- **CSRF**: reject `text/plain` and form content types, or require a custom header; do not allow mutations over GET.
- **Subscriptions**: usually WebSocket (`graphql-transport-ws`) or SSE. They bring all of [realtime-connections.md](realtime-connections.md); each event may re-run a query per subscriber, so 10,000 subscribers × 5 events/s = 50,000 executions/s. Often a small "changed" signal plus refetch is enough.
- `@defer` and `@stream` were not in the September 2025 specification; check status and client support before use.

## GraphQL adoption patterns

| Pattern | Shape | Fits | Limit |
|---|---|---|---|
| Client-side wrapper | client library maps REST calls to a schema | trying the developer experience | device still makes every call |
| BFF per client | each client team runs its own graph | few, very different clients | duplicated logic |
| Monolith graph | one server, many teams | up to a handful of teams; the right start | merge and deploy contention, unclear ownership |
| Federation | subgraphs composed to a supergraph, router plans | many domain teams | platform cost, query-plan latency |

Move to the next row because of organisational pain, not traffic.

### Federation mechanics

```graphql
# orders subgraph
type Order @key(fields: "id") { id: ID!  total: Money!  customer: Customer! }
type Customer @key(fields: "id") { id: ID!  orders(first: Int!): [Order!]! }
# customers subgraph
type Customer @key(fields: "id") { id: ID!  name: String! }
```

Composition checks that subgraphs merge and yields the supergraph. The router turns a query into a plan: fetch from `orders`, then batch the keys to `customers` through the `_entities` field. Costs and rules:
- Each dependent hop is sequential. A plan three levels deep at 30 ms per hop is at least 90 ms. Inspect plans for hot operations.
- `_entities` resolvers need DataLoader too.
- Every entity field has one owner unless marked shareable; `@requires` and `@provides` create cross-team coupling.
- Lock subgraphs so that only the router can call them; `_entities` bypasses parent-level checks.
- Composition runs in CI with a schema registry and checks against real traffic. A bad supergraph is an outage for every client, so roll it out gradually and keep the last good one.
- Partial failure: with nullable boundaries, a dead subgraph costs a panel, not the page.

## GraphQL at LinkedIn

The source describes a flow with registered queries: a developer writes and tests a query, publishes it to a registry when committing, and ships the client with it. Routing metadata stored with the query lets the traffic tier send the request to the right cluster, and services cache registered queries at run time. They skip a dedicated GraphQL gateway to avoid an extra hop and a single point of failure. The transferable idea: pre-registration turns an open query language into a finite, reviewable set of operations, which makes routing, capacity and authorisation tractable.

## Operating it

Monitor by **operation name + hash**, not by endpoint: rate, latency, error rate including partial errors, cost, resolver count, downstream calls per operation, null bubbling. Require operation names. Sample resolver traces rather than tracing all of them.

| Symptom | Cause | Fix |
|---|---|---|
| Dashboard green, users see blanks | 200 with `errors` | count `errors` by code |
| One client release melts a database | new expensive operation | cost check at registration, kill switch per operation hash |
| CPU high with small payloads | parse/validate on each request, huge selections | cache parsed documents, trusted documents |
| Whole page null | non-null field failed | nullable at boundaries |
| Latency rises after a schema split | extra sequential plan step | move the field, or replicate data |

## Level 5

The specification (September 2025 edition) sections on execution and null propagation; the Composite Schemas working group, which aims at vendor-neutral federation; Hartig and Pérez, "Semantics and Complexity of GraphQL" (2018), on result-size growth; and the Apollo Router and Hot Chocolate/Fusion planners in source.
