# Versioning and compatibility

## The goal is not needing versions

A new version doubles what you run, test and document, and most consumers never move by themselves. Evolve additively, and keep a new major for the change you cannot avoid.

Who deploys the callers decides which path is open (paths from [Kim and Dominte, 2025](https://newsletter.systemdesign.one/p/api-versioning)):

| Path | Who pays | Fits |
|---|---|---|
| Change in place, additive only | nobody, but the old shape limits you | the default for everyone |
| New version beside the old | the provider: every fix and security patch lands in each live version | outside consumers, held by SLAs, contracts or their own release cycles |
| Break and make everyone upgrade | the consumers | one organisation owns both ends and can deploy together; or a security hole leaves no choice |

A `/v1` in the path proves nothing. The authors describe APIs that renamed and removed fields for years and still said v1. This works only while the same company ships the clients, and fails with the first outside consumer. So tie the label to a rule that CI enforces (below) before an internal API becomes public.

## What breaks clients

| Usually safe | Breaking |
|---|---|
| new endpoint or method | removing or renaming anything |
| new **optional** request field whose default keeps old behaviour | new required field, tighter validation |
| new response field | change of type, format, unit or meaning |
| new error `code` within a documented class | different status code for the same condition |
| wider accepted input | changed defaults: page size, sort order, expansion |
| higher limits | lower limits, new auth scope |

Conditionally breaking, so decide and document early: new enum values (typed clients crash), new fields for strict decoders, longer IDs (VARCHAR(20) at the client), reordering of unordered lists, latency near client timeouts, error text.

State the client rules in your docs: ignore unknown fields, handle unknown enum values, treat IDs and cursors as opaque, do not parse messages. Test them by injecting an unexpected field in the sandbox.

Tolerating sloppy input has a cost: whatever you accept becomes contract. Be strict from day one; loosening later is safe, tightening is not.

## Expand, migrate, contract

Renaming `name` to `full_name` without a version:

1. **Expand**: return both. Accept either; if both arrive and disagree, 400.
2. **Migrate**: mark the old one deprecated, measure who still uses it, contact them.
3. **Contract**: remove when usage is zero or the promised date passes.

You cannot see which response fields a plain JSON client reads. Log requested field sets (`fields=`), use GraphQL or field masks where that matters, or run brownouts.

## Where to put a version

| Scheme | Good | Bad | Seen in |
|---|---|---|---|
| Path `/v1/orders` | visible, trivially routed and cached | several URLs per resource; pressure to bump everything | most public APIs |
| Header or media type | clean URLs, per resource | invisible in logs and browsers; needs `Vary` | GitHub's dated header |
| Query `?api-version=` | easy to try | easy to forget; messy cache keys | Azure |
| Date pinned per account | tiny steps, no big bang | needs a transformation layer | Stripe |

Default: `/v1` in the path for majors only, additive changes inside it. Always define what an unversioned request gets; "latest" breaks everyone at each release.

**Date-pinned transformation**: the core speaks only the newest shape. Each breaking change is a small module converting a new response to the previous shape (and old requests forward). A client pinned to an old date passes through every module newer than that date, newest first. Cost grows with the number of modules, and behaviour changes (as opposed to shape changes) fit it badly.

Do not fork `/v2` as a separate codebase over the same tables. Implement old versions as adapters over the new core, so one writer owns the invariants.

## Deprecation that works

```http
Deprecation: @1767225600
Sunset: Wed, 01 Jul 2026 00:00:00 GMT
Link: <https://docs.example.com/migrate-v2>; rel="deprecation"
```

`Deprecation` is RFC 9745 (Unix seconds; this value is 2026-01-01) and `Sunset` is RFC 8594. Few humans read headers, so also:

1. Publish the policy before you need it (e.g. 12 months for public, 3 for partner).
2. Know your callers: every key maps to an owner and contact.
3. Email them their own usage numbers and the exact calls.
4. **Brownouts**: return 410 in short announced windows (5 minutes, later an hour). This finds the forgotten cron job.
5. After sunset return 410 with a link to the migration guide, not 404.

**Case: replacing a public API that nobody can be forced to leave (Stripe, 2018-2020).** Charges were built for cards and did not fit methods where the customer acts or the result comes days later, so Stripe designed PaymentIntents beside them. Each new intent still creates an old Charge object, so merchants could move checkout first and leave reports and support tools alone. Recommending the old or new guide by the reader's country failed, because growing merchants had to start again. One API with a simple mode behind an explicit flag worked, and the flag also shows how many still use it. Design took three months, rollout almost two years ([post, 2020](https://stripe.com/blog/payment-api-design)). Details in `sd-payments-fintech`, `architecture.md`.

## Schema formats compared

| | JSON + OpenAPI | Protobuf | Avro | Thrift | GraphQL |
|---|---|---|---|---|---|
| Field identity | name | number | name, resolved between writer and reader schema | number | name |
| Rename | breaking | wire-safe; breaks JSON form and source | via alias | wire-safe | breaking |
| Unknown field | ignored if the client is lenient | kept in binary | dropped by resolution | skipped | cannot occur; the client asked |
| Remove | breaking | reserve number and name | needs a default | never reuse the ID | `@deprecated`, remove at zero use |
| Reader needs the writer's schema | no | no | **yes** (registry) | no | no |

**Backward** compatible: new code reads old data. **Forward**: old code reads new data. A rolling deploy needs both, because old and new instances run together; so do stored messages and mobile clients.

## Enforcing it in CI

- OpenAPI: `oasdiff breaking main.yaml branch.yaml`
- Protobuf: `buf breaking --against '.git#branch=main'`
- GraphQL: schema check against recorded operations, so unused fields may go
- Events: schema registry compatibility mode (sd-messaging-events)
- Behaviour: replay recorded read requests on old and new builds and diff the responses, ignoring known-volatile fields

Block merges on breaking changes, with an override that names an approver.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| One partner fails after an "additive" release | strict deserialiser or new enum value | document the rule; gate new enum values by version |
| v1 never dies | no owner per key, no brownouts | identify callers, publish a date |
| Fix lands in v2 only | forked code | adapters over one core |
| Odd 400s during a rollout | new client reached an old server | deploy servers first, then clients |

Monitor requests per version, per deprecated field where visible, and per SDK version; distinct callers left on each; days to sunset.
