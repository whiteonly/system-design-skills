# REST and HTTP semantics

Contents: constraints · resource modelling · methods · status codes · errors · conditional requests · representation details · caching · OpenAPI · production behaviour

## REST constraints and what each buys

| Constraint | In practice | Lost if broken |
|---|---|---|
| Client-server | UI and data evolve apart | independent release |
| Stateless | each request carries all its context | any-instance routing, easy scaling |
| Cacheable | responses say whether and how long | CDN and browser reuse |
| Uniform interface | URIs identify, methods act, representations transfer, links guide | generic tooling |
| Layered | client cannot tell a proxy from the origin | gateways, CDNs |
| Code on demand (optional) | server may ship code | little |

Stateless means no *session* state between requests, not "no state": the order is still in the database.

**HATEOAS** means responses carry links or actions saying what the client can do next, so it does not build URLs or hard-code the workflow. Few APIs go all the way. The parts worth having: `next` links, a `status_url` on long operations, and allowed transitions (`"actions": ["cancel","refund"]`) so clients stop duplicating business rules. *Source correction:* one source explains HATEOAS as being fully usable in a browser; that is not the definition.

## Resource modelling

Start from the domain model, not from tables. A resource is anything with identity that a caller wants to refer to later, including things that look like verbs.

1. List the nouns callers say. Merge synonyms. Drop internal ones.
2. For each verb, ask whether it creates something worth referring to. "Cancel order" → a `cancellation` with a reason and time. "Transfer money" → a `transfer`. Reified actions get an ID, status, audit trail and idempotency target for free.
3. Decide ownership. Nest only when the child cannot exist or be authorised without the parent, and stop at one level: `/orders/42/items` yes; `/users/1/orders/42/items/7/notes` no.
4. If a pure command remains, use a suffix: `POST /documents/9:archive` or `/documents/9/archive`. Pick one form.

Conventions: plural nouns, lowercase-hyphen paths, one JSON casing everywhere, opaque string IDs even when they are integers inside (JavaScript loses precision above 2^53 − 1), prefixed IDs (`ord_8f3…`) so support can recognise them. Sequential IDs leak volume and invite enumeration.

A shopping cart, worked:

```
POST   /carts                         201 + Location
POST   /carts/{id}/items              {"sku":"A1","quantity":2}
PATCH  /carts/{id}/items/{itemId}     {"quantity":3}      absolute, not "+1"
DELETE /carts/{id}/items/{itemId}     204
POST   /orders                        {"cart_id":"..."}   Idempotency-Key required
GET    /orders?status=open&limit=20
```

Absolute quantity makes a retry harmless. Checkout creates an order rather than returning 200 with nothing to look up.

## HTTP methods

Definitions are in RFC 9110; PATCH is RFC 5789.

| Method | Safe | Idempotent | Response cacheable | Use |
|---|---|---|---|---|
| GET | yes | yes | yes | read; a request body has no defined meaning |
| HEAD | yes | yes | yes | headers only: size, existence, ETag |
| QUERY | yes | yes | yes, body is part of the key | read with a body |
| POST | no | no | only with explicit freshness; rare | create under a server-chosen URI, commands |
| PUT | no | yes | no | full replace, or create at a client-chosen URI |
| PATCH | no | not guaranteed | rare | partial change |
| DELETE | no | yes | no | remove |
| OPTIONS | yes | yes | no | capabilities; CORS preflight |
| TRACE | yes | yes | no | loop-back diagnostics; disable it |
| CONNECT | no | no | no | tunnel through a proxy; not for API design |

**Safe**: the client does not ask for a state change. **Idempotent**: the intended effect of N identical requests equals that of one. It says nothing about identical responses: a second DELETE may answer 404 and is still idempotent.

PUT trap: a client built on schema 1 that reads and PUTs back drops fields added later. Hence prefer PATCH for public updates.

PATCH formats differ, so name the media type:
- **JSON Merge Patch** (RFC 7396, `application/merge-patch+json`): send changed keys; `null` deletes. Idempotent in practice. Cannot store a null, and replaces arrays whole.
- **JSON Patch** (RFC 6902, `application/json-patch+json`): a list of operations including `test`. Precise, but appending to an array is not idempotent.
- **Field mask** (`update_mask=title,address.city`): explicit about which fields are meant; common in gRPC.

### The QUERY method

RFC 10008 (June 2026) standardises QUERY: safe and idempotent like GET, with content like POST. It solves filters too long for a URL without giving up automatic retries. Verify support in your framework, CDN, WAF and CORS path first; older intermediaries reject unknown methods. Until then use `POST /orders/search` and document it as safe to retry.

## HTTP status codes

Classes: 1xx interim, 2xx success, 3xx redirect or not modified, 4xx the caller must change something, 5xx the server failed. Generic clients act on the class, so the class must be right even when the exact code is debatable. Use a small set:

| Code | When | Retry? |
|---|---|---|
| 200 / 201 + `Location` / 204 | ok / created / no body | |
| 202 | accepted, not done; return an operation URL | poll |
| 206 / 207 | range / WebDAV multi-status, sometimes used for batch | |
| 301, 308 / 302, 307 | permanent / temporary; 307 and 308 keep the method | follow |
| 303 | result is elsewhere, GET it | follow |
| 304 | conditional GET matched | use cache |
| 400 | malformed | no |
| 401 | not authenticated (send `WWW-Authenticate`) | with new credentials |
| 403 | authenticated, not allowed | no |
| 404 | absent, or hidden from this caller | no |
| 405 + `Allow` | method unsupported | no |
| 406 / 415 | cannot produce / cannot read the media type | no |
| 409 | conflicts with current state, or same idempotency key in flight | after re-read or wait |
| 410 | gone for good; retired version | no |
| 412 / 428 | precondition failed / required | after re-read |
| 413 / 414 / 431 | body / URI / headers too large | no |
| 422 | well-formed but semantically invalid | no |
| 429 + `Retry-After` | caller over quota | after the wait |
| 500 | bug | only if idempotent |
| 502 / 504 | upstream bad / timed out; outcome **unknown** | only if idempotent |
| 503 + `Retry-After` | overloaded or in maintenance | with backoff |

Common errors: 200 with `{"error":…}` (monitors, caches and SDKs read it as success); 500 for validation failures (pages the on-call, triggers retries); 403 revealing that a private object exists; 429 when the *server* is overloaded (that is 503).

### Novelty and non-standard codes

Recognise them, and do not issue unregistered ones:
- **451** is real (RFC 7725): blocked for legal reasons.
- **418** began as an April Fools' joke (RFC 2324) and is reserved so nobody can assign it.
- **420** was Twitter's rate-limit code; the standard is 429.
- **218** and **530** are inventions of particular servers and hosting or CDN providers. Likewise nginx logs **499** when the client closed the connection, and Cloudflare uses 520-526 for origin problems. Such a code usually means a proxy, not your app, produced it.

## Error format

Use RFC 9457 Problem Details (it replaced RFC 7807):

```http
HTTP/1.1 422 Unprocessable Content
Content-Type: application/problem+json

{
  "type": "https://api.example.com/errors/insufficient-stock",
  "title": "Insufficient stock",
  "status": 422,
  "detail": "SKU A1 has 1 unit left, 3 requested.",
  "code": "insufficient_stock",
  "request_id": "req_7Qx",
  "errors": [{"pointer": "/items/0/quantity", "code": "too_large", "max": 1}]
}
```

`code`, `request_id` and `errors` are extension members. Clients branch on a stable `code` or `type`, never on `detail`. Return all validation errors at once. Say whether a retry helps. Put a request ID on every response, successes included. Never include stack traces, SQL or internal host names. The set of codes is part of the contract; tell clients to handle unknown ones by HTTP class.

## Conditional requests and optimistic concurrency

```
GET /docs/9                         -> 200, ETag: "v17"
PUT /docs/9  If-Match: "v17"        -> 200, ETag: "v18"
PUT /docs/9  If-Match: "v17"        -> 412  (someone else won)
PUT /docs/9                         -> 428  (you require the header)
PUT /docs/9  If-None-Match: *       -> create only if absent, else 412
GET /docs/9  If-None-Match: "v18"   -> 304
```

Make it atomic: `UPDATE docs SET body=$1, version=version+1 WHERE id=$2 AND version=$3`; zero rows → 412. A check followed by a separate update is a race. A version column is a cheaper ETag than a body hash and stable across serialisers. `If-Match` needs strong ETags, and some proxies weaken them (`W/`) or drop them when they compress; test through the real edge.

## Representation details that cause outages

- **Dates**: RFC 3339 with offset, UTC by preference. Calendar dates (`2026-03-01`) stay dates. Future local events also need a zone name, since rules change.
- **Money**: integer minor units plus ISO 4217 currency, or a decimal string. Never a float. Not every currency has two decimals.
- **Null, absent, empty** are three states; document each.
- **Enums**: tell clients new values will appear and need a default branch.
- **Negotiation**: `Accept` for format, `Accept-Language` for language, and a matching `Vary`, or caches serve the wrong variant.
- **Large files**: hand out presigned upload and download URLs instead of streaming through the API (sd-storage).
- **Sparse fields** `?fields=id,name` and `?expand=customer` cover much of what teams want GraphQL for. Allow-list expansions, because each is a hidden query.

### Headers worth designing for

HTTP already has a field for most things teams invent `X-` headers for. A map by job:

| Job | Request | Response | Note |
|---|---|---|---|
| Format and language | `Accept`, `Accept-Language`, `Accept-Encoding` | `Content-Type`, `Content-Language`, `Content-Encoding`, `Vary` | List in `Vary` each request header that changed the answer |
| Which URI is this? | | `Location` (created, redirect, 202), `Content-Location` | `Content-Location` names the resource that the *body* represents, e.g. after a POST search |
| Avoid lost updates, save bandwidth | `If-Match`, `If-None-Match`, `If-Modified-Since` | `ETag`, `Last-Modified` | Date validators have one-second resolution, so prefer ETags |
| Resume a download | `Range`, `If-Range` | `Accept-Ranges`, `Content-Range` (206, 416) | `If-Range` sends the whole file if it changed, so halves of two versions never mix |
| Preferences | `Prefer: return=minimal`, `respond-async` | `Preference-Applied` | Optional for the server, unlike `Expect` |
| What can I do here? | | `Allow` (with 405), `Accept-Patch`, `Accept-Post` | `Accept-Patch` tells clients which patch format you take |
| When to come back | | `Retry-After`, `Age`, `Cache-Control` | `stale-if-error` keeps reads alive during an outage |
| Navigation and lifecycle | | `Link`, `Deprecation`, `Sunset` | Paging links in headers leave the body a plain array |
| Which hop? | `Forwarded`, `Via` | `Via` | Trust `Forwarded` only from your own proxies |
| Readable by browser scripts | `Origin` | `Access-Control-Expose-Headers` | Without it cross-origin code cannot read `ETag`, `Location` or your request ID; often forgotten |

Index of nearly all fields: [know-your-http-well](https://github.com/for-GET/know-your-http-well/blob/master/headers.md). **Source correction**: that list cites RFC 7230-7235, replaced in 2022 by RFC 9110-9112, and shows entries that should not go into a new design (statuses recalled; check the IANA field registry): `Pragma`, `Warning`, `Accept-Charset` and `HTTP2-Settings` are deprecated or obsolete, `Content-MD5` and `Digest` gave way to `Content-Digest` and `Repr-Digest` (RFC 9530), `DNT` was abandoned, `X-Frame-Options` is superseded by CSP `frame-ancestors`, and `Sunset` is no longer a draft (RFC 8594).

## Caching on the wire

`private, no-cache` + ETag suits per-user data (stored, revalidated each time). `public, max-age=60, stale-while-revalidate=30` suits shared reference data. `no-store` suits secrets. Shared caches do not store responses to requests carrying `Authorization` unless explicitly allowed, but cookie-authenticated responses have no such protection. The classic incident is a CDN serving one user's page to another: default to `no-store` and opt endpoints in. Depth: sd-caching.

## OpenAPI and documentation

OpenAPI is the description format: endpoints and operations, parameters and bodies, authentication, contact and licence, in YAML or JSON. "Swagger", its old name, now means the tools around it: Editor, UI for interactive docs, Codegen for server stubs and clients in 40+ languages ([Swagger docs](https://swagger.io/docs/specification/about/), which cover version 3.0). Treat generated server stubs as a start, not something to regenerate over edited code. 3.1 aligned schemas with JSON Schema; 3.2 (2025) added QUERY and better streaming description. Check which version your generators support before upgrading.

```yaml
paths:
  /orders/{orderId}:
    get:
      operationId: getOrder        # becomes the SDK method: treat as frozen
      parameters:
        - {name: orderId, in: path, required: true, schema: {type: string, pattern: '^ord_'}}
      responses:
        '200': {description: Order, content: {application/json: {schema: {$ref: '#/components/schemas/Order'}}}}
        '404': {$ref: '#/components/responses/Problem'}
```

Contract-first (spec reviewed, then code) suits several consumers; code-first suits a small team if CI fails when the generated spec changes unreviewed. Either way lint it (Spectral), diff for breaking changes (oasdiff), generate mocks and SDKs, and validate test traffic against it. Good docs have a five-minute quick start, copyable examples, every error code, limits and a changelog.

## Production behaviour

| Symptom | Likely cause | Fix |
|---|---|---|
| Duplicate orders | client or proxy retried POST after a timeout | idempotency keys |
| Lost edits | read-modify-write without a version | ETag + `If-Match` |
| 414 or truncated filters | long query strings | QUERY or POST search |
| Slow screen, fast endpoints | chatty sequence of calls | expansion, composite endpoint, BFF |
| Metrics cardinality explosion | raw URLs as labels | label by route template |
| p99 spikes on lists | unbounded `limit` or expand | hard caps |

Watch per route template and per caller: rate, 4xx and 5xx separately, p50/p95/p99, response size, and counts of each error `code`. A jump in 4xx after a deploy usually means you broke clients.

Protocol versions: sd-networking.
