# Message contracts and schema evolution

An API has one live version of its clients to worry about. A log holds years of old messages, and a new consumer must read all of them. Schema rules matter more here than in request-response systems.

## Compatibility types

| Mode | Guarantee | Upgrade first | Allowed changes (Avro) |
|---|---|---|---|
| Backward | New schema reads old data | Consumers | Delete a field; add a field with a default |
| Forward | Old schema reads new data | Producers | Add a field; delete a field that had a default |
| Full | Both | Either | Add or delete only fields with defaults |
| None | Nothing | Everyone at once | Anything |

Each has a **transitive** form that checks against every earlier version instead of only the last one. Non-transitive checks have a hole: v2 removes a defaulted field, v3 adds it again with another type. v3 passes against v2 but cannot read v1 data still in the log.

Recommendation:
- Topics that are replayed, compacted or retained for long: `FULL_TRANSITIVE` or `BACKWARD_TRANSITIVE`.
- Public events with consumers you do not control: include forward compatibility, because you cannot make them upgrade first.
- Never `NONE` in production.

## Formats

| | Avro | Protobuf | JSON Schema |
|---|---|---|---|
| Field identity | Name, resolved from writer and reader schemas | Number | Name |
| Size | Smallest: no tags | Small | Largest, though compression narrows it |
| Needs writer's schema to read | Yes | No, but unknown fields are opaque | No |
| Strength | Data lake and Kafka tools | gRPC and generated code across languages | Debuggable, universal |
| Main trap | Missing defaults; union with null order | Reusing a field number | "Optional" everywhere, weak evolution rules |

**Protobuf rules**: never reuse or change a number; `reserved` the number and name of deleted fields; use explicit `optional` when "absent" differs from zero; start enums with an `UNSPECIFIED = 0`; never use `required` semantics.

**Avro rules**: every new field gets a default; the default of a union must match its first branch (`["null","string"]` with `null`); rename only through aliases; adding an enum symbol breaks old readers unless the enum has a default.

**Enums** are the most frequent cause of consumer crashes in any format. Tell consumers to treat unknown values as "other" and not to throw.

## Schema registry

The producer registers a schema and sends only its ID with each message. In the Confluent wire format, the first byte is 0, then a 4-byte big-endian schema ID, then the payload (Protobuf adds message indexes). Consumers fetch the schema by ID and cache it for good, since IDs are immutable.

- **Register in CI, not at runtime.** Set `auto.register.schemas=false` in production and check compatibility in the pull request.
- **Availability**: running clients survive a registry outage through their cache, but new instances and new schemas do not. Run it replicated, and back up its topic.
- **Disaster recovery**: IDs must match in the second region, or old messages cannot be read. Replicate the registry together with the topics.
- **Subject naming**: the default `TopicNameStrategy` allows one type per topic. For several event types on one topic, which you need for ordering between them, use `TopicRecordNameStrategy` or a union.
- **Poison bytes**: deserialisation errors happen before your handler runs. Configure an error-handling deserialiser that forwards raw bytes to the dead-letter topic, or the consumer loops forever.

**Without a registry product: Deliveroo** ([2019](https://deliveroo.engineering/2019/02/05/improving-stream-data-quality-with-protobuf-schema-validation.html)). Unannounced JSON changes kept breaking consumers. They chose Protobuf over Avro because they needed generated classes for Go and Ruby as well as the JVM.
- *In the pull request*, tests compare each message with its previous version: no changed field number or type, removed fields must reserve both number and name, no renames (they also derive JSON from the schemas).
- *At publish time*, one Producer API is the only client allowed to write. The topic name is an option inside the schema, so the API can check publisher, topic and schema together and answer 400 on a mismatch.
- *Limits*: checks against the previous version only have the non-transitive hole described above, and a single publishing API becomes a critical dependency.

**A registry that also knows the users: Yelp's Schematizer** ([2016](https://engineeringblog.yelp.com/2016/07/billions-of-messages-a-day-yelps-real-time-data-pipeline.html)). It assigns topics to schemas: a compatible schema stays on the topic, an incompatible one gets a new topic. Documentation and an owner are required to register, and producers and consumers register too, so before a breaking change you can list exactly whom to ask.

## Envelope

Separate metadata from business data. CloudEvents is a reasonable standard for the names.

```json
{
  "specversion": "1.0",
  "id": "01J9Z3M8Q4",
  "source": "/orders",
  "type": "com.example.order.placed.v1",
  "subject": "order/8812",
  "time": "2026-12-01T10:15:00Z",
  "dataschema": "https://schemas.example.com/order-placed/3",
  "traceparent": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01",
  "aggregateversion": 7,
  "data": { "customerId": "c-19", "totalMinor": 4599, "currency": "EUR" }
}
```

Include: unique ID (dedup), type and version, entity ID (key), entity version (order), event time distinct from publish time, correlation and causation IDs, trace context. Money is an integer in minor units with a currency. Times are UTC with an offset.

## Making a breaking change

Some changes cannot be compatible: a new meaning, a split entity, another key. Steps:

1. Create `orders.v2`. Do not change the meaning of a field in place: the registry cannot detect it, and nobody will notice until the numbers are wrong.
2. Publish both versions from one outbox, or run a small translator from v1 to v2.
3. Record which groups still read v1, and migrate them one at a time. At cut-over a consumer needs a matching start point: use a shared event ID and idempotent handling, not offsets.
4. If v2 needs history, backfill it from v1 through the translator before consumers start.
5. Set a removal date. Stop v1 when its last group's traffic is zero.

A single field can often use expand and contract: add the new field, fill both, move readers, stop filling the old one, then remove it.

## Old events in event-sourced systems

Events are never rewritten, so readers must adapt:

- **Upcasters**: pure functions `v1 -> v2 -> v3` applied on read. The domain code sees only the latest shape. Keep them, with test fixtures from each version, as long as old events exist.
- **Weak schema**: tolerate missing and additional fields.
- **Copy and transform**: write a new stream and switch. Use it when upcaster chains become slow or for structural mistakes.

## Data contracts

A schema describes shape. A contract adds meaning, owner, freshness, volume, allowed values, privacy class and deprecation policy. Keep it beside the producer's code and check it in CI. The value is mainly social: the producing team sees that others depend on the event.

Do not expose raw CDC of your tables as a public contract. Every column rename would then break other teams. Publish deliberate events, or transform the CDC stream into a stable public topic.

## Monitoring

- Deserialisation failure rate per group: page if above zero for a critical flow.
- Messages by schema version: tells you when an old version is really gone.
- Null or unknown-enum rate per field: catches semantic breaks that a registry accepts.
