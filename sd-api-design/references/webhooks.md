# Webhooks

## Polling versus webhooks

A webhook is an HTTP call from the provider to a URL the consumer registered, made when something happens.

| | Polling | Webhook |
|---|---|---|
| Latency | half the interval on average | seconds or less |
| Wasted work | most polls find nothing | none |
| Consumer needs | outbound access only | a public, always-on endpoint |
| Missed data | impossible with a good cursor | possible: outages, dropped retries |
| Who controls the pace | consumer | provider |

10,000 consumers polling every 60 s make 167 requests/s forever, even when only 100 events happen an hour.

The usual path to webhooks, told as a [shop story](https://newsletter.systemdesign.one/p/how-do-webhooks-work): the shop asked its payment provider for news every hour, which was fine until a flash sale, when confirmation mails went out far too late. An hourly poll means 30 minutes of delay on average and 60 at worst, before any backlog. WebSockets came next, but someone must then run, scale and monitor connections for a few events. One registered URL did the job, at the price of three duties: verify the signature (the URL is public), expect retries, and send the mail only once per event. The story ends with webhooks alone; keep a slow poll as reconciliation, for the reason below.

Use webhooks for timeliness **and** offer a list-events or change-feed endpoint for truth. Consumers should reconcile periodically, because any webhook system eventually drops something. Choose polling alone when the consumer sits behind a firewall or is a batch job, or latency of minutes is fine. Between two big systems under one owner, a queue or event bus beats both.

## Event design

```json
{
  "id": "evt_01J…",
  "type": "order.paid",
  "api_version": "2026-03-01",
  "created_at": "2026-03-01T10:00:00Z",
  "data": {"object": {"id": "ord_42", "status": "paid", "version": 7}}
}
```

- **Thin** (IDs only; receiver fetches): always current, small, no leaks to a wrong URL; adds a call and a load spike on your API. **Fat** (full snapshot): convenient, but goes stale and exposes data. Middle ground: snapshot plus object `version`.
- Name events in the past tense, `resource.action`. Let consumers subscribe per type.
- Pin the payload version per endpoint, not per account, so one consumer can migrate gradually.
- CloudEvents defines a common envelope; AsyncAPI or OpenAPI 3.1's `webhooks` section documents events.

## Provider architecture

```
business tx + outbox row → relay → fan-out (event × matching endpoints)
   → per-endpoint queues → delivery workers → egress proxy → receiver
                        ↘ retry schedule → dead letter → disable + notify
```

1. **Outbox**: write the event in the same transaction as the change, or a crash loses it.
2. **Isolate endpoints**: a single shared FIFO means one dead receiver blocks all. Use virtual queues or per-endpoint concurrency caps.
3. **Deliver** with tight timeouts (connect 3 s, total 10 s). Any 2xx is success; do not follow redirects.
4. **Retry** with exponential backoff and jitter, e.g. 1 min, 5 min, 30 min, 2 h, 6 h, 12 h, 24 h: seven retries over about 45 hours. Treat 410 as unsubscribe and honour `Retry-After`. Plain doubling is a poor schedule: stopping after 1, 2, 4 and 8 minutes gives up in 15 minutes, shorter than many outages. Continued to 12 retries it covers 68 hours, but the last gap is 34 hours, so a receiver that recovers early waits a day for its events. Cap the gap at a few hours.
5. **Circuit-break** an endpoint after sustained failure, disable it after days, and tell the owner.
6. **Self-service**: delivery log, payload and response view, manual and bulk replay, test event. This removes most support tickets.

**Sizing**: 10 M deliveries/day is 116/s on average; at 5× peak 580/s. At 300 ms each, 174 are in flight. If 2% of endpoints time out at 10 s, they alone hold 580 × 0.02 × 10 = 116 slots: a small share of bad receivers takes about 40% of capacity, which is why isolation matters.

**Guarantee**: at-least-once, no ordering. State it. Strict ordering per object means one failed delivery blocks later ones; a version number in the payload is usually better.

### SSRF

Consumers supply URLs that your servers call. Require HTTPS, resolve DNS and block private, loopback, link-local and metadata addresses (IPv4 and IPv6), connect to the resolved address you checked (DNS rebinding), refuse redirects, and send from an isolated egress network with no internal routes. Publish the egress IPs. Never show full response bodies from arbitrary hosts to users.

## Signing

```
webhook-id: evt_01J…
webhook-timestamp: 1767225600
webhook-signature: v1,BASE64(HMAC_SHA256(secret, id + "." + timestamp + "." + raw_body))
```

This is the shape of the Standard Webhooks convention. One secret per endpoint. During rotation send signatures with both old and new secrets, space-separated. **Follow one provider's scheme exactly.** A [webhook lesson (2026)](https://algomaster.io/learn/system-design/webhooks), good on delivery and queues, shows a single snippet that signs `timestamp.body` as Stripe does and strips the `sha256=` prefix that GitHub uses. *Source correction:* mixed like this it verifies neither. GitHub's `X-Hub-Signature-256` covers the raw body alone and carries no signed time (recalled; check its docs), so a time window cannot stop replays there. Deduplicate on the delivery ID instead. Also check units: Stripe's timestamp is in seconds, while many clocks return milliseconds, and then every event looks stale.

Asymmetric signatures (Ed25519) avoid shared secrets when there are many receivers. The body signature proves origin; IP allow-listing alone does not.

## Receiver checklist

```python
@app.post("/hooks/acme")
async def hook(req):
    raw = await req.body()                       # raw bytes, before JSON parsing
    if not valid_signature(req.headers, raw):    # constant time, |now - ts| <= 300 s
        return Response(status_code=400)
    evt = json.loads(raw)
    await db.execute("""INSERT INTO inbox(event_id, payload) VALUES ($1, $2)
                        ON CONFLICT (event_id) DO NOTHING""", evt["id"], raw.decode())
    return Response(status_code=202)             # a worker processes the inbox
```

- Persist, then acknowledge fast, then process. Doing the work inline causes timeouts, hence retries, hence duplicates.
- If persisting fails, return 5xx so the provider retries.
- Dedupe on event ID, **and** make the effect idempotent. With several providers, make the key `(provider, event_id)`, since IDs are unique only per sender. Insert and let the constraint decide: "look up, then insert" lets two parallel deliveries both pass. Keep the rows longer than the provider can retry or replay.
- **Received is not processed.** Store a status and time on the inbox row, let workers claim rows from that table, and alert on old unprocessed ones. A duplicate gets 2xx even if the first copy is still waiting, so nobody but you will notice a stuck row. If you write to the table and *then* to a separate queue, a crash between them loses the event.
- Handle reordering: ignore an event whose object version is not newer, or treat it as a hint and fetch current state.
- Accept and ignore unknown types with 2xx.
- Reconcile on a schedule against the provider's list endpoint.
- Exempt the route from CSRF middleware, never from signature checks.

## Failure modes and monitoring

| Symptom | Cause | Fix |
|---|---|---|
| Signature fails only for some events | framework re-serialised the body, or non-ASCII | sign raw bytes |
| Order goes from shipped back to paid | out-of-order retry applied | version check |
| Receiver hit by a flood after its outage | all retries released together | ramp up per endpoint |
| Events for changes that never happened | sent before commit | outbox |
| Events missing with no error | endpoint auto-disabled, or no outbox | alert the owner; reconcile |

Provider metrics: age of the oldest undelivered event, first-attempt success, attempts per delivery, per-endpoint failure, disabled endpoints. Receiver metrics: signature failures, duplicate rate, inbox lag, objects corrected by reconciliation (should be near zero).

Provider behaviour differs in timeout, retry length and whether retries are automatic at all (GitHub, for one, does not redeliver failures automatically; confirm in its docs). Look these up for each integration.
