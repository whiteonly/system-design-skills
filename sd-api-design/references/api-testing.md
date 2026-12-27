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
| Acceptance | is this what was agreed with the business | before a feature ships | examples written with the product owner |
| Transport | HTTPS only, sound TLS versions and ciphers, valid chain | every deploy | testssl.sh, sslyze |
| Compliance | is each legal duty met: retention, audit log, consent, erasure | per release | one named test per requirement |
| Chaos | does the service degrade as designed when parts die | regularly, small scope first | fault injection, instance kills |

Names multiply: one newsletter series counts 53 techniques ([part 1](https://newsletter.systemdesign.one/p/api-testing-types), [part 2](https://newsletter.systemdesign.one/p/types-of-api-testing)). Many are the same few tests aimed at another risk, so do not plan by name. Ask which failure would hurt, then pick the cheapest layer that shows it:

| Gate | Run | On failure |
|---|---|---|
| Commit | unit, functional, contract | block the merge |
| Merge | integration on critical workflows, regression, schema diff | block the release |
| Deploy | smoke (health, login, one read), TLS scan | stop, run nothing else, roll back |
| Night | fuzz, long integration and load scenarios | ticket with an owner |
| Quarter or launch | stress, chaos, penetration test | fix before launch |

Smoke tests show that the API *answers*, not that the answer is right. That is why they come first in a pipeline and are never enough alone.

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

The deny rows carry the value. A green test that Ann can read her own order says nothing about Bob reading it, a point also made in [this concepts article](https://newsletter.systemdesign.one/p/api-concepts-every-software-engineer-should-know).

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

Good first experiments are small: kill one instance, or add 200 ms to one dependency, in staging, with a stated expectation and a stop button. Widen the scope only when the results stop surprising you. Method and safety rules: sd-reliability.

**What security tools do and do not cover.** Scanners find injection patterns, weak TLS and known CVEs. Point them at *every* input: path segments, headers and sort fields as well as the body. Flaws in the business flow, such as a discount applied twice or two harmless bugs that combine, usually need a person. That is what a penetration test buys, and it is a snapshot: it ages with your next release.

**Compliance as tests.** Turn each duty into an assertion, e.g. "30 days after an erasure request, no store returns this user". *Source correction:* part 2 puts the possible GDPR cost at up to 4% of worldwide yearly revenue. For the most serious breaches the cap is 4% or 20 million euros, *whichever is higher* (recalled), so low revenue does not make the risk small.

## Testing special cases

- **Webhooks**: duplicates, out of order, late, bad signature, 10 s slow receiver.
- **Streaming**: reconnect mid-stream with the last ID, slow consumer, server drain.
- **Third parties**: run against their sandbox on a schedule, stub in CI, and refresh the stubs from recordings.
- **Old clients**: keep the oldest supported SDK's test suite running against the new server.

## In production

Synthetic checks from outside each minute on critical journeys; canary with automatic comparison to the baseline; shadow traffic for reads (never for writes unless side effects are stubbed). Track flaky-test rate, escaped defects per category, and time from commit to verified deploy.
