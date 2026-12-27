# gRPC, protobuf and RPC frameworks

## What gRPC is

A contract (`.proto`) generates client stubs and server interfaces; messages are binary protobuf; transport is HTTP/2 streams. It suits internal calls: many languages, strict types, deadlines and cancellation that propagate, streaming with flow control.

Call path: application → stub serialises the request → channel picks a connection through its balancer → HTTP/2 stream → server deserialises → handler → response messages → **trailers** carrying the status. A front-end REST call is often translated at a gateway or the first service into gRPC calls behind it. *Source correction:* one source says the client stub is encoded into binary; it is the arguments that are encoded, and the stub does the encoding.

## On the wire

```
:method POST   :path /shop.v1.Orders/GetOrder   content-type: application/grpc   te: trailers
grpc-timeout: 800m
DATA:     [1 byte compressed flag][4 bytes length][protobuf message] ...
TRAILERS: grpc-status: 5   grpc-message: order not found
```

- HTTP status is 200 even for failures; the real result is `grpc-status` in trailers. Proxies, balancer dashboards and WAFs that look only at HTTP codes show 100% success. Collect gRPC status metrics.
- Browser JavaScript cannot control HTTP/2 framing or read trailers, hence **gRPC-Web** (trailers encoded in the body, proxy or server support needed, no client streaming) or **Connect** (speaks gRPC, gRPC-Web and a curl-friendly HTTP protocol).

## Protobuf encoding

Each field is a tag, `(field_number << 3) | wire_type`, then a value. `int32 id = 1` with value 150 encodes as `08 96 01`: tag 0x08, then varint 150.

- Numbers 1-15 need a one-byte tag, 16-2047 two bytes. Keep 1-15 for frequent fields.
- Negative `int32`/`int64` take 10 bytes; use `sint32`/`sint64` for often-negative values, `fixed64` for large random IDs.
- Field names are not on the wire, so binary data is unreadable without the schema.
- Serialisation is not canonical: do not hash or sign re-serialised messages.

**Case: LinkedIn changes the codec and keeps the framework (2023, retold in [this article](https://newsletter.systemdesign.one/p/protocol-buffers-vs-json)).** Services talked JSON through the Rest.li framework, and text size and parsing had become a bottleneck with billions of requests a day.
- *Action*: Protobuf support went into Rest.li itself, every service was redeployed on the new framework version, and the format was then released slowly through client configuration.
- *Result*: p99 latency fell by 60% **for large payloads**, and average throughput rose 6.25% for response payloads. The second number is the better guide to a typical service.
- *Copy this*: teach every server to read the new format before any client sends it, make the switch a config flag so rollback needs no deploy, and leave the call sites alone. Adopting Protobuf does not require adopting gRPC.
- *Does not transfer* to small payloads, or to time spent in a database. The article also cites an Auth0 study in which JavaScript talking to Java gained only about 4% over compressed JSON, while pairs without JavaScript were 6 times faster than JSON. Measure per language pair.

*Source corrections*: the article credits separate metadata for letting Protobuf skip fields. What allows it is on the wire: each tag carries a wire type, so a parser knows how many bytes to jump over without the schema. It also says JSON has no schema validation; JSON Schema and OpenAPI provide it, but nothing forces you to use them.

### Presence

In proto3 a plain scalar set to its default is indistinguishable from unset. Mark a field `optional` when "0" and "not provided" differ (most updates). Editions (2023 onward) replace the proto2/proto3 split and make presence a per-field feature.

### Evolution rules

| Change | Binary safe | Note |
|---|---|---|
| Add a field | yes | new number |
| Remove a field | yes | `reserved 4; reserved "old_name";` |
| Reuse a number | **never** | old data is read as garbage |
| Rename | yes | breaks ProtoJSON and source |
| int32 ↔ int64 ↔ uint32 ↔ bool | wire-compatible | truncates large values |
| int32 ↔ sint32 | **no** | different encoding |
| singular → repeated | mostly for strings, bytes, messages | not for packed numerics |
| Add an enum value | yes | old readers must handle unknown |
| Move an existing field into a oneof | risky | can clear data |

Start enums with `STATUS_UNSPECIFIED = 0`. Give each RPC its own request and response message, never `google.protobuf.Empty` or a shared type, so fields can be added. ProtoJSON is weaker for evolution: it uses names and many parsers reject unknown fields by default.

```protobuf
syntax = "proto3";
package shop.v1;

service Orders {
  rpc GetOrder(GetOrderRequest) returns (GetOrderResponse);
  rpc ListOrders(ListOrdersRequest) returns (ListOrdersResponse);        // page_token
  rpc WatchOrders(WatchOrdersRequest) returns (stream WatchOrdersResponse);
}
message GetOrderRequest { string order_id = 1; }
message UpdateOrderRequest {
  Order order = 1;
  google.protobuf.FieldMask update_mask = 2;
  string request_id = 3;                 // idempotency
}
```

(imports and remaining messages omitted). Put the version in the package (`shop.v1`). Manage protos in one repo or registry with `buf lint` and `buf breaking`.

## Four call types

| Type | Use | Watch out |
|---|---|---|
| Unary | default | |
| Server streaming | feeds, large results | resume token after a break |
| Client streaming | uploads, metrics | the ack comes only at the end |
| Bidirectional | chat, sync, control planes | you own the protocol, ordering and reconnects |

Prefer unary with pagination for finite results: streams pin to one server, defeat per-request balancing, complicate retries and block draining. HTTP/2 flow control pushes back on a fast sender, but only if the application respects it; unbounded buffering before `Send` ends in memory exhaustion.

## Deadlines and cancellation

Always set a deadline. Many clients default to none, so one stuck dependency accumulates calls until memory runs out. The remaining time travels as `grpc-timeout` and should shrink at each hop: with a budget of 800 ms and 150 ms spent, call the next service with less than 650 ms. Go and some others propagate through the context; elsewhere do it by hand. Handlers must check for cancellation, or they keep working for nobody. After `DEADLINE_EXCEEDED` the outcome is unknown.

## Status codes

There are 17 (0-16). The ones that get confused:

| Code | Meaning | Common HTTP mapping | Retry |
|---|---|---|---|
| INVALID_ARGUMENT | bad regardless of state | 400 | no |
| FAILED_PRECONDITION | state must change first | 400 | no |
| ABORTED | concurrency conflict | 409 | the whole transaction |
| ALREADY_EXISTS | create collided | 409 | no |
| UNAUTHENTICATED / PERMISSION_DENIED | who / may | 401 / 403 | no |
| RESOURCE_EXHAUSTED | quota, or message too large | 429 | after a delay |
| UNAVAILABLE | transient, often never processed | 503 | yes |
| DEADLINE_EXCEEDED | outcome unknown | 504 | if idempotent |
| UNKNOWN / INTERNAL | unhandled exception / broken invariant | 500 | no |

Attach typed detail with `google.rpc.Status` (`ErrorInfo`, `BadRequest`, `RetryInfo`) instead of parsing text.

## Retries in the service config

```json
{
  "loadBalancingConfig": [{"round_robin": {}}],
  "methodConfig": [{
    "name": [{"service": "shop.v1.Orders", "method": "GetOrder"}],
    "timeout": "0.8s",
    "retryPolicy": {"maxAttempts": 3, "initialBackoff": "0.05s", "maxBackoff": "0.5s",
                    "backoffMultiplier": 2, "retryableStatusCodes": ["UNAVAILABLE"]}
  }],
  "retryThrottling": {"maxTokens": 10, "tokenRatio": 0.1}
}
```

There is no retry policy by default, only transparent retries for calls that never reached application code. Throttling: each failure costs a token, each success returns `tokenRatio`, and retries stop when tokens fall to half of `maxTokens` or below. Do not also configure retries in the mesh.

## Load balancing: the classic failure

One HTTP/2 connection carries many calls. A connection-level (L4) balancer picks a backend once, so all traffic from that client pins to it, and new replicas stay idle after a scale-out. A Kubernetes ClusterIP Service behaves this way.

| Fix | Trade-off |
|---|---|
| L7 proxy or mesh (Envoy, Linkerd) | extra hop and operations |
| Client-side `round_robin` over a headless Service | DNS refresh lag; every client needs config |
| xDS (proxyless) | needs a control plane |
| Server `MAX_CONNECTION_AGE` (e.g. 5 min) + grace | only softens it; useful with all of the above |

More in sd-traffic-management.

## Operating gRPC

- **Message size**: receive limit is 4 MB by default. Do not raise it for files; stream chunks or use object storage.
- **Concurrent streams**: servers often advertise 100 per connection; beyond that calls queue invisibly in the client. High-throughput clients need several channels.
- **Keepalive**: idle connections die at NATs and balancers. Pinging more often than the server permits (5 minutes by default) gets `GOAWAY` with `too_many_pings`; set client `Time` and server `MinTime` together.
- **Reuse channels**: they are expensive and thread-safe. One per call is a common latency bug.
- **Shutdown**: fail the health check, send GOAWAY (graceful stop), wait for in-flight calls, and force-close streams at a limit.
- **Health**: implement `grpc.health.v1.Health`. **Reflection**: on for internal debugging, off at the public edge.
- **Security**: mTLS in the mesh or channel credentials; per-call tokens in metadata.

| Symptom | Cause |
|---|---|
| One pod hot after scale-out | L4 balancing |
| `UNAVAILABLE` bursts at each deploy | no graceful drain, or no retry policy |
| `UNAVAILABLE` after quiet periods | idle timeout in the path, no keepalive |
| `RESOURCE_EXHAUSTED` on large responses | 4 MB limit |
| Works directly, fails through a proxy | proxy lacks HTTP/2 to the backend or strips trailers |

Monitor per method: rate, status code distribution, latency histogram, message size, active streams, connections per backend, retry attempts.

## Transcoding to HTTP/JSON

`google.api.http` annotations map RPCs to REST paths through grpc-gateway or Envoy's transcoder. Good for one contract serving both, but the resulting API inherits RPC naming unless designed as resources from the start.

## Thrift, Avro and choosing

- [Thrift](https://thrift.apache.org/): IDL, several encodings and RPC in one; strong in companies that adopted it early (created at Facebook in 2006, open-sourced in 2007). Choose it only when the ecosystem already uses it, and name the branch you mean: Apache Thrift and Facebook's fbthrift have diverged.
- [Avro](https://avro.apache.org/docs/current/): no tags in the data; the reader needs the writer's schema. Excellent for files and event logs with a registry, uncommon for RPC.
- [Protobuf](https://developers.google.com/protocol-buffers/): the default for new RPC.
- JSON-RPC: a minimal envelope (`method`, `params`, `id`), found in editor protocols, blockchain nodes and MCP.

**What an RPC framework needs after the first hundred services.** Facebook's [fbthrift post](https://code.facebook.com/posts/1468950976659943/) (2014) is a useful checklist, because version 1 lacked these and over 100 production services felt it:

| Gap found | Fix | Where it lives today |
|---|---|---|
| Each team rebuilt compression, authentication and counters | Put them in the framework | Interceptors, mesh |
| No place for per-request data such as tracing or timeouts | `THeader`: key-value headers in front of the payload, compatible with older transports | gRPC metadata, HTTP/2 headers |
| One slow call held up later ones on the same connection | Process a client's requests in parallel and answer out of order | HTTP/2 streams |
| Reusing one buffer broke once replies went out of order, and pools kept memory for ever | Chained constant-size buffers from the allocator's thread-local cache, as fast as pooling for the average server | Netty and gRPC buffer chains (recalled) |

With headers in place, compression could be decided per message: traffic between data centres was compressed according to size, traffic inside a rack was not, which saves CPU. Some services moving to the new generated C++ code saw latency fall by up to 50% and large drops in memory. That is the best case, from asynchronous C++ servers under heavy load; a service that waits on its database will not see it.

RPC drawbacks to plan for: callers couple to operations and generated code; every use case tends to add a method; generic HTTP caches such as [Squid](http://www.squid-cache.org/) cannot help because calls are POSTs with opaque bodies.

## Level 5

Read the gRPC-over-HTTP/2 protocol document and the numbered gRFCs (A6 retries, A28 onward for xDS) in `grpc/proposal`; the protobuf encoding guide; Birrell and Nelson, "Implementing Remote Procedure Calls" (1984), for call semantics; and work on zero-copy formats (FlatBuffers, Cap'n Proto) where parsing dominates.
