# Testing services and contracts

## The goal

Independent deployment requires each service to answer "can I release now?" from its own pipeline. If the answer needs a shared environment with everyone's latest versions, releases are coupled whatever the diagram says.

## What to test at which level

| Level | Scope | Doubles | Speed | Finds |
|---|---|---|---|---|
| Unit | Domain logic | None or fakes | ms | Rule errors |
| Service integration | One service with its real DB and broker, HTTP in and out | Stub remote services | seconds | Queries, mapping, migrations, wiring |
| Contract | One consumer-provider pair, run apart | Generated | seconds | Interface breakage |
| End-to-end | Several real services | None | minutes | Configuration, critical journeys |
| In production | Real traffic | None | continuous | Everything else |

Shape: a service with rich rules suits the pyramid (many unit tests). A service that is mostly I/O suits the "honeycomb" that Spotify advocates in [Testing of Microservices](https://labs.spotify.com/2018/01/11/testing-of-microservices/) (2018): most tests at the service's edge, few on internals.

What the Spotify authors mean, since the names confuse people:
- **Integrated test**: its result depends on whether *another* system is correct. Signs: you start other services locally, you use a shared environment, or your change breaks their build. Aim for none.
- **Integration test**: your service alone, driven through its real interfaces. For a REST service over SQL: start a database, fill it, start the service, call the API. For an event consumer: publish messages to an in-memory topic, then read the result from the API. This is the bulk.
- **Implementation detail test** (their word for unit test): only for a part that is isolated and complex in itself. Their example is a build-log parser: many tests on the parser, and a single one through the service.

They report that internals could be rewritten, even the database type changed, with only the test *setup* touched. They also name the costs: a suite goes from milliseconds to a few seconds, and a failure says "output differs", so finding the cause means reading stack traces. Do not carry the shape over to a service with rich rules (pricing, eligibility): there the number of cases explodes at the edge.

**Why few end-to-end tests**: flakiness compounds. With 200 tests each failing spuriously 0.5% of the time, a clean run has probability 0.995²⁰⁰ = 37%. With 10 tests: 95%. Keep roughly 5-15 critical journeys, quarantine flakes with an owner and an expiry date.

## Service integration test

```java
@Testcontainers @SpringBootTest(webEnvironment = RANDOM_PORT)
class PlaceOrderTest {
  @Container @ServiceConnection
  static PostgreSQLContainer<?> db = new PostgreSQLContainer<>("postgres:17");
  @RegisterExtension static WireMockExtension pricing = WireMockExtension.newInstance().build();

  @DynamicPropertySource static void props(DynamicPropertyRegistry r) {
    r.add("pricing.url", pricing::baseUrl);
  }
  @Test void falls_back_when_pricing_is_slow() {
    pricing.stubFor(get(urlPathMatching("/prices/.*"))
        .willReturn(okJson("{\"cents\":100}").withFixedDelay(2000)));
    // POST /orders -> 201 with priceStatus = "ESTIMATED" in under 500 ms
  }
}
```
Always test the unhappy cases: timeout, 500, 429, malformed body, unknown enum value, duplicate delivery, out-of-order delivery. These are the paths that cause incidents.

## Contract testing

### Schema compatibility (provider side)

Compare the new schema with the released one in CI:

- Protobuf: `buf breaking --against '.git#branch=main'`
- OpenAPI: `oasdiff breaking old.yaml new.yaml`
- Events: schema registry mode. BACKWARD = new reader reads old data (upgrade consumers first). FORWARD = old reader reads new data (producers first). FULL = both. Add `_TRANSITIVE` if old messages are retained and replayed.

| Safe | Breaking |
|---|---|
| Add optional field, endpoint, optional parameter | Remove or rename; make an optional request field required |
| Relax request validation | Tighten request validation |
| - | Add an enum value consumers match exhaustively |
| - | Change meaning, unit, default, ordering, page size, error code |

Schema tools cannot see the last row. Consumers should be tolerant readers: ignore unknown fields, map unknown enum values to a default.

### Consumer-driven contracts (Pact)

Each consumer records what it really uses; the provider replays it.

```ts
const p = new PactV3({ consumer: 'checkout', provider: 'pricing' });
it('gets a price', () => p
  .given('sku A1 costs 1299 EUR cents')
  .uponReceiving('a price request')
  .withRequest({ method: 'GET', path: '/v1/prices/A1' })
  .willRespondWith({ status: 200, body: {
      cents: MatchersV3.integer(1299), currency: MatchersV3.string('EUR') } })
  .executeTest(async (mock) => {
    const price = await new PricingClient(mock.url).get('A1');   // the real client code
    expect(price.cents).toBe(1299);
  }));
```

Pipeline: consumer CI publishes the pact with version and branch → broker webhook triggers provider verification against `given` states → before each deploy:

```bash
pact-broker can-i-deploy --pacticipant checkout --version "$GIT_SHA" --to-environment production
# after deploying
pact-broker record-deployment --pacticipant checkout --version "$GIT_SHA" --environment production
```

This answers "is my version compatible with what is *in production now*", which a shared staging does not. Use pending pacts so a new consumer expectation does not break the provider's build.

| Situation | Choose |
|---|---|
| Internal, few known consumers, REST | Pact |
| gRPC/Protobuf with strict evolution rules | `buf breaking` covers most of it |
| Public API, unknown consumers | Schema diff, versioning, deprecation telemetry |
| Third party you do not control | Recorded stubs plus a scheduled check against their sandbox |
| Events | Registry compatibility, plus message pacts for critical flows |

Contract tests check shape and minimal interaction, not the provider's business correctness. Matching exact values instead of types makes them brittle, the most common complaint.

## Testing workflows

- Replay stored histories against new workflow code to catch non-determinism.
- Inject failure after every step and assert the final state: with 4 steps, that is 4 failure points × (before effect, after effect but before ack) = 8 cases. Generate them in a loop.
- Beyond failures you can list, inject random ones. Merpay's payment service ([2019](https://engineering.mercari.com/en/blog/entry/20210831-2019-06-07-155849/)) has a built-in mechanism that produces network timeouts, database errors and unstable dependencies, and requires such a test for every payment flow before release, next to unit and end-to-end tests. Their reason: failures in your own logic can be listed, failures of networks and neighbours cannot. Log the random seed so a failing run can be repeated, and assert on money and idempotency, not on error messages.
- Property test: for any failure sequence, money captured − refunded equals money owed.

## Environments

| Approach | Good | Bad |
|---|---|---|
| Shared staging | Familiar | Contention, always partly broken, data drift |
| Full environment per PR | Isolated | Unaffordable beyond ~10-15 services |
| Shared baseline + changed service, routed by header | Cheap at scale | Needs header propagation everywhere and isolation of data and queues |
| Local with stubs | Fast | Only as honest as the stubs |

Preferred at scale: local plus contracts for most work, header-routed sandboxes for integration, production for confidence.

## Testing in production

1. **Deploy ≠ release**: flags hold the feature off.
2. **Shadow traffic** for reads; stub writes.
3. **Canary with automated analysis**: compare canary with a *fresh baseline* of the same size, not with the old fleet. Minimum sample: for a 0.1% baseline error rate, 1,000 canary requests yield one expected error, too little to judge. At 1% of 500 rps = 5 rps, 10 minutes gives 3,000 requests and 3 expected errors; go to 5% (25 rps, 15,000 requests, 15 expected) to detect a doubling with fair confidence.
4. **Synthetic transactions** for the top journeys, using marked test accounts excluded from finance and analytics.
5. **Chaos experiments** with a hypothesis, limited blast radius and abort condition. Bloomberg's [PowerfulSeal](https://www.techatbloomberg.com/blog/powerfulseal-testing-tool-kubernetes-clusters/) targets Kubernetes clusters. Depth: sd-reliability.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Green tests, broken integration | Stubs written by hand drifted | Generate stubs from verified contracts |
| Provider build red due to a consumer's draft | No pending/WIP pacts | Enable them, verify main and deployed versions |
| Suite takes 40 min | E2E covering logic | Push checks down a level |
| Old events crash the new consumer | Non-transitive compatibility | Transitive mode, replay test on archived samples |
| Migration locks in production only | Test table is empty | Rehearse on production-sized data, `lock_timeout` |

Monitor: pipeline duration, flake rate per test, escaped defects by the level that should have caught them, share of deploys gated by a shared environment (target 0), usage of deprecated fields.

Go deeper: Pact documentation on `can-i-deploy` and pending pacts; Confluent schema compatibility rules; Freeman and Pryce, *Growing Object-Oriented Software, Guided by Tests*.
