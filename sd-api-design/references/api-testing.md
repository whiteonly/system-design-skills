# API testing

## Types of API testing

| Type | Question it answers | When | Tools |
|---|---|---|---|
| Smoke | is it up, do key paths work | after each deploy | a few scripted calls |
| Functional | does each operation meet its spec, errors included | every commit | pytest, JUnit, supertest |
| Contract | do provider and consumers agree | every commit, both sides | Pact, buf, oasdiff |
| Integration | does it work with a real database, queue and neighbours | every merge | Testcontainers |
| End-to-end | do multi-call journeys work | few, before or after release | Playwright, scripted flows |
| Regression | did behaviour change | every merge | the whole suite, replay diffs |
| Load | does it meet its SLO at expected peak | before launch, scheduled | k6, Gatling, Locust |
| Stress / spike / soak | where does it break, does it recover, does it leak | per quarter or major change | same |
| Security | can it be abused | CI plus periodic pen test | ZAP, role-matrix tests |
| Fuzz | does odd input crash it or break the schema | nightly | Schemathesis, RESTler, go-fuzz |
| UI | does the client render what the API returns | per release | browser tests with mocked API |

## Where to put the effort

Many fast functional tests against the handler with a real database, contract tests at every service boundary, a thin layer of end-to-end tests. Large end-to-end suites are slow and flaky, and they fail without saying whose fault it is.

A functional test of one write operation covers: success; each validation rule; unauthenticated; wrong role; **another tenant's object**; not found; conflict; same idempotency key twice sequentially, twice concurrently, and with a different body; unknown fields; maximum sizes.

## Contract testing

Consumer-driven: the consumer's test records what it uses (request, and the response shape it depends on); the provider replays this against its real code, and a broker answers "may I deploy?".

- Match on types and required fields, not exact values, or every data change breaks the build.
- It verifies shape, not semantics.
- It suits internal services with known consumers. For public APIs, test against the published schema and diff schemas instead.
- Bi-directional variants compare the consumer's expectations with the provider's OpenAPI: cheaper, weaker.

Validate both ways in every test run: responses match the OpenAPI document, and every documented operation and status was exercised at least once.

## Authorisation matrix tests

Generate them: for each operation × role × ownership (own, same tenant, other tenant, anonymous), assert allow or deny from a table. New operations without a row fail the build. This catches the top API vulnerability, which scanners mostly miss.

## Property-based and fuzz testing

```bash
schemathesis run https://staging.example.com/openapi.json --checks all
```

(flags vary by version). It derives inputs from the schema, and checks for 5xx, undocumented statuses and schema violations. Stateful modes chain operations (create → get → delete → get must be 404). Always add your own properties: pagination visits each item exactly once; PUT then GET returns the same; a replayed key returns the same ID.

## Load testing

```js
import http from 'k6/http';
export const options = {
  scenarios: { peak: { executor: 'ramping-arrival-rate', startRate: 50, timeUnit: '1s',
    preAllocatedVUs: 500, stages: [{target: 1000, duration: '5m'}, {target: 1000, duration: '20m'}] } },
  thresholds: { http_req_failed: ['rate<0.001'], http_req_duration: ['p(99)<300'] },
};
export default () => http.get('https://staging.example.com/v1/orders?limit=20');
```

- Use an **open model** (arrival rate). With a fixed number of looping users, a slow server slows the load, hiding the queueing you want to see (coordinated omission).
- Size virtual users by Little's law: 1,000/s × 0.3 s = 300 in flight; allow headroom for slowdowns.
- Realistic key distribution, data volume and cache state. Uniform random IDs make caches look bad; one ID makes them look perfect.
- Ramp beyond the target to find the knee, then check *recovery*: metastable failures stay down after load drops.
- Soak for hours to find leaks, pool exhaustion and log-disk growth.

## Failure injection

Add latency, connection resets, 503s and truncated bodies between service and dependency (Toxiproxy, mesh faults). Verify: deadlines hold, retries stop, partial results appear, and duplicates do not. The highest-value case is *dropping the response after commit*, which proves your idempotency.

## Testing special cases

- **Webhooks**: duplicates, out of order, late, bad signature, 10 s slow receiver.
- **Streaming**: reconnect mid-stream with the last ID, slow consumer, server drain.
- **Third parties**: run against their sandbox on a schedule, stub in CI, and refresh the stubs from recordings.
- **Old clients**: keep the oldest supported SDK's test suite running against the new server.

## In production

Synthetic checks from outside each minute on critical journeys; canary with automatic comparison to the baseline; shadow traffic for reads (never for writes unless side effects are stubbed). Track flaky-test rate, escaped defects per category, and time from commit to verified deploy.
