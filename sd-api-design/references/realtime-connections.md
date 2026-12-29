# Long polling, SSE, WebSockets and scaling persistent connections

## Short polling, long polling, SSE and WebSocket compared

HTTP servers cannot call a browser, so the client must open the path that updates come back on.

| | Short polling | Long polling | SSE | WebSocket |
|---|---|---|---|---|
| Mechanism | ask every N seconds | server holds the request until data or timeout | one response that never ends | HTTP upgraded to a two-way message channel |
| Direction | pull | server → client | server → client | both |
| Delay | up to N | about one trip, plus a gap while re-requesting | one trip | one trip |
| Reconnect | n/a | inherent | **built in**, with last event ID | write it yourself |
| Data | any | any | UTF-8 text | text and binary |
| Infrastructure | plain HTTP | idle timeouts | buffering proxies | needs upgrade support; L7 tools see one request |
| Auth | normal | normal | cookies only with native `EventSource` | cookies or first message in browsers |

*Source corrections:* long polling makes a new *request* each time, but keep-alive usually reuses the connection. WebSocket is not safer by origin: browsers do not apply same-origin or CORS rules to it, so the server must check `Origin`. Use `wss://`, not `ws://`.

## Choosing

1. Updates every 30 s or slower, or few users → **short polling** with ETag/304 and jitter. Often right, and trivially reliable.
2. Server to client only (notifications, progress, feeds, LLM token streams) → **SSE**.
3. Client also sends often or needs low latency (chat, games, collaborative editing, trading) → **WebSocket**.
4. Hostile middleboxes or ancient clients → **long polling** as fallback.
5. Media or lossy low-latency data → WebRTC; WebTransport over HTTP/3 where supported.
6. App in the background → APNs/FCM push. Mobile systems kill sockets.
7. Another company's server → webhooks.

"Real-time" alone does not mean WebSocket. SSE plus ordinary POSTs covers most products, and keeps auth, rate limiting, tracing and status codes for the writes.

*Source correction:* [this introduction](https://newsletter.systemdesign.one/p/how-do-websockets-work) rejects SSE for shared document editing because the client needs a separate request to send data. Over HTTP/2 that request is one more stream on the open connection, so it is no reason by itself. What decides is the rate of client messages: keystrokes or cursor moves many times a second favour WebSocket, a comment every minute does not. The article also says Google Docs uses WebSockets; this was not verified here.

**Ask whether an update may be lost.** It decides the backend more than the transport does. A chat message or a trade must be stored first and be recoverable. A typing indicator, a cursor or an old price is worthless a second later: send it from memory, never store or replay it, and drop it first under pressure. Most products carry both kinds on one connection, so mark each message type ([design lesson, 2026](https://algomaster.io/learn/system-design-interviews/realtime-updates)).

**Socket.IO is not plain WebSocket.** Introductions describe it as WebSocket with long polling as a fallback ([example, 2025](https://blog.algomaster.io/p/long-polling-vs-websockets)). *Source correction (recalled; check your version):* by default it works the other way round, starting with long polling and upgrading. So one session is several HTTP requests, and behind a balancer without sticky sessions they hit different servers and fail with "Session ID unknown". Use stickiness or force the WebSocket transport. It also has its own message format, so a plain WebSocket client cannot talk to a Socket.IO server.

Cost check: 100,000 clients polling every 5 s make 20,000 requests/s. Long polling with a 30 s hold makes about 3,333/s when idle, plus one per delivered event.

## Long polling mechanics

```
GET /events?after=evt_91&wait=25
200 {"events":[…],"next":"evt_95"}     or  204 after 25 s
```

- Always pass a cursor. Without it, events between two requests are lost.
- Keep the hold below the shortest proxy idle timeout (AWS ALB 60 s and nginx `proxy_read_timeout` 60 s by default).
- Needs async I/O; one blocked thread per waiter caps you at hundreds.
- On an event for everyone, all clients return and re-request at once; add a small jitter.

## Server-Sent Events

```http
GET /stream        Accept: text/event-stream
200                Content-Type: text/event-stream
                   Cache-Control: no-cache

retry: 3000
id: 1042
event: order.updated
data: {"id":"ord_42","status":"shipped"}

: heartbeat

```

A blank line ends an event. On a drop the browser reconnects and sends `Last-Event-ID: 1042`; the server replays from a buffer, or sends a `reset` event telling the client to refetch when the ID is too old.

Traps:
- **Buffering**: nginx needs `proxy_buffering off` (or the `X-Accel-Buffering: no` response header); compression middleware must flush each event.
- **Connection cap**: browsers allow about 6 HTTP/1.1 connections per origin, shared by all tabs, so the seventh tab hangs. Serve over HTTP/2 or later, or share one stream through a SharedWorker or BroadcastChannel.
- Native `EventSource` cannot set headers or POST. Use a cookie, a short-lived one-time ticket, or a `fetch`-based parser.
- Answer 204 to tell `EventSource` to stop reconnecting.
- Send a comment line every 15-30 s as heartbeat.

## WebSocket

A [short introduction (2024)](https://blog.algomaster.io/p/websockets) lists the usual uses and a warning worth repeating: some proxies and firewalls block it, so test on customer networks and plan a fallback. *Source correction:* it contrasts WebSocket with HTTP that closes after every response. Since HTTP/1.1 connections stay open by default, so what you save per message is the headers and the wait for a request, not a new TCP connection.

Handshake: `GET` with `Connection: Upgrade`, `Upgrade: websocket`, `Sec-WebSocket-Key`; reply `101` with `Sec-WebSocket-Accept` (a SHA-1 of key plus a fixed GUID, proving the server speaks the protocol; it is not security). RFC 8441 and RFC 9220 carry it over HTTP/2 and HTTP/3. After that come frames: 2-14 bytes of overhead, client-to-server frames masked.

It gives you ordered messages on *one* connection, and nothing else. You must design:

```json
{"t":"sub","id":"c1","ch":"room:7","after":553}
{"t":"msg","ch":"room:7","seq":554,"data":{}}
{"t":"send","id":"c2","ch":"room:7","client_msg_id":"9f…","data":{}}
{"t":"ack","id":"c2","seq":555}
```

- **Sequence per channel** and resume from `after`; **ack** with a client message ID so resends dedupe.
- **Auth**: browsers cannot set headers on the handshake. Use a cookie plus an `Origin` allow-list (this stops cross-site WebSocket hijacking), or a single-use ticket in the URL valid for seconds, or a first `auth` message with a deadline. Re-check authorisation on every subscribe, and close or refresh when the token expires.
- **Heartbeat**: ping every 20-30 s and drop after two misses. TCP alone may take many minutes to notice a vanished peer.
- **Version** through `Sec-WebSocket-Protocol: chat.v2`.
- **Limits**: message size, messages per second and subscriptions per connection.
- **Compression** (`permessage-deflate`) costs memory per connection; avoid context takeover at scale.
- Close codes: 1000 normal, 1001 going away, 1006 abnormal (never sent on the wire), 1009 too big, 1011 server error, 1012 restart, 4000-4999 yours.

## Architecture for many connections

```
clients ─ L4/L7 LB ─ connection gateways (stateful, dumb) ─ pub/sub or registry ─ services (stateless)
```

Separate the tier that *holds sockets* from the tier with business logic, so that feature deploys do not drop connections.

**Routing a message to the right gateway**:

| Approach | How | Limit |
|---|---|---|
| Broadcast to all gateways | each filters locally | N gateways × all messages; fine to about 10 nodes |
| Channel pub/sub | gateway subscribes to channels its clients need | broker subscription count, hot channels |
| Registry | `user → gateway` in Redis with TTL, direct send | stale entries; needs heartbeats |
| Consistent hashing of channel → node | channel state in one place | rebalancing, hot rooms |

Redis Pub/Sub is at-most-once: a subscriber away for a second misses messages. So **store first, then notify**, and let the client recover by sequence number. The live path is an optimisation over the durable log.

**Close the gap when resuming.** If the server reads the missed messages and *then* subscribes, anything published in between is lost, and no error shows it. Subscribe first and buffer, read the log after the client's last number, send that, then send the buffer, dropping numbers already sent. The client drops duplicates too. Numbers must also become visible in order: with a database sequence, a slow transaction can commit 902 after 903 was read ([pagination-filtering.md](pagination-filtering.md), late arrivals). Assign the number per channel under a lock, or in one writer.

**Registry or pub/sub?** With a registry, a message to a 500-member group needs up to 500 lookups; with one pub/sub channel per room it is one publish. With a channel per *user*, pub/sub needs a subscription for each connected user, so 10 million online users mean 10 million subscriptions. Rooms suit pub/sub. Direct messages at very large scale suit a registry.

**Fan-out**: 1 message to a room of 100,000 is 100,000 socket writes. At 20 messages/s this is 2 M writes/s. Encode once and share the buffer, coalesce updates (e.g. every 100 ms), sample for huge audiences, or use a tree of relays.

## Capacity

- **Memory** is usually the first limit. Budget by measurement; with 40 KB per connection (kernel buffers, TLS, application), 1 M connections need 40 GB, so perhaps 10-20 nodes of 50,000-100,000 with room for failover.
- **Node count** follows connections, not requests/s: 10 million online at 50,000 per node is 200 nodes, plus the spare share you need to lose a zone.
- **File descriptors**: raise `nofile` (the soft limit is often 1,024 per process). **Ports**: 64K is not a server-side limit, since connections are distinguished by the 4-tuple. It does bind a proxy → backend pair: about 28,000 with Linux's default ephemeral range (32768-60999) per destination IP and port.
- **Heartbeats**: 1 M connections / 30 s = 33,333 pings/s, plus replies.
- **Idle limits**: every hop has one; the heartbeat must be shorter than the smallest. Managed services add hard ones: Amazon API Gateway WebSocket has a 10-minute idle limit, 2-hour maximum duration, 128 KB messages in 32 KB frames, and 500 new connections/s per account and Region by default (checked December 2026).
- **Autoscale** on connections and egress, not CPU. New nodes get no existing connections, so use least-connections balancing and gradual shedding.

## Reconnect storms and deploys

A node with 50,000 connections dies. If all return within 10 s, the others face 5,000 TLS handshakes/s, plus auth, plus resubscription, plus replay; over 60 s it is 833/s.

- Client: exponential backoff with **full jitter**, first retry randomised over several seconds, reset only after a stable period. Two details decide whether this works. Published samples often draw the first wait from 0-1 s, which still puts all 50,000 clients on the survivors within one second; 0-15 s makes it 3,333/s. And samples that reset the counter as soon as the socket opens loop at full speed when a server accepts and then drops them; reset after about 60 s of stable connection.
- Server: admission limit on new connections (503 before the upgrade), cached auth, TLS session resumption.
- Drain on deploy: stop accepting, then send "reconnect within a random 0-300 s" hints or close in slices (close code 1001 or 1012). 50,000 over 5 minutes = 167/s.
- Replay from an in-memory ring buffer per channel, not from the database.

## Slow consumers

A client on bad mobile coverage stops reading; the server's send buffer grows. With 1 MB queued for each of 5,000 slow clients, 5 GB is gone. Bound each queue, then choose: drop oldest (telemetry), keep only the latest per key (prices, presence), or disconnect and let it resume (chat).

## Presence

Derive it from heartbeats with a TTL. Debounce offline by 30-60 s so that a tunnel does not flap. Broadcasting presence to every contact is quadratic: publish only to those currently viewing.

## Failure modes and monitoring

| Symptom | Cause | Fix |
|---|---|---|
| Drops exactly every 60 s | proxy idle timeout | heartbeat < timeout |
| SSE arrives in bursts | proxy buffering or compression | disable, flush |
| Client "connected" but receives nothing | half-open TCP, lost subscription | app-level ping, resubscribe on reconnect |
| Missed messages after blips | pub/sub without sequence | log + `after` cursor |
| Load uneven after scale-out | sticky old connections | gradual shedding, max connection age |
| Outage lengthens after recovery | reconnect storm | jitter, admission control |
| HTTP dashboards look healthy | one 101 per session | message-level metrics |

Monitor: open connections per node, connect and disconnect rate by close code, handshake latency, **end-to-end delivery latency** (publish to client ack, sampled), queue depth per connection, dropped messages, resume success rate, replay size.

## Level 5

RFC 6455 (WebSocket) and the WHATWG HTML section on server-sent events; the WebTransport drafts; the C10K/C10M literature; Phoenix Channels and Centrifugo source for complete designs including resume. A full chat design is in sd-case-studies.
