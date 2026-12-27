# Payment correctness: no double charge, no lost payment

Contents: exactly-once effect, key design, state machine, calling the PSP, unknown outcomes, webhooks, several PSPs, payouts, testing, failure modes, monitoring.

## Avoiding double payment

A network cannot guarantee exactly-once *delivery*. You can achieve an exactly-once *effect*:

- **At least once**: persist the intent, retry until the outcome is definitive.
- **At most once**: each hop recognises a repeat and returns the earlier result.

It has to hold on every hop, since each can duplicate independently:

| Hop | Duplicate source | Guard |
|---|---|---|
| User -> client | Double click, page refresh, two tabs | One server-created payment per order; key bound to the checkout, not to the click |
| Client -> API | Mobile retry after timeout | `UNIQUE (merchant_id, idempotency_key)` |
| API -> worker | Queue redelivery | State transition guarded by version |
| Worker -> PSP | Timeout and retry | Attempt ID sent as the PSP idempotency key |
| PSP -> webhook | Redelivery, reordering | Inbox keyed by event ID |
| Event -> ledger | Replays | `idem_key` unique on the ledger transaction |

A UUID per HTTP call protects against none of the first row: reload the page and there is a new UUID. Derive uniqueness from business identity too, e.g. a unique index allowing one live payment per order.

## Idempotency key handling

1. Insert key + request hash + `in_progress`. If it exists and is finished: same hash returns the stored response, different hash returns 422. If in progress: 409 with `Retry-After`.
2. Scope keys by tenant and operation.
3. Retain them longer than any client, queue or human could replay. Stripe's v1 API may remove keys once they are at least 24 hours old, after which the same key is a *new* request ([docs](https://docs.stripe.com/api/idempotent_requests), checked December 2026). So a job stuck over a weekend that then retries with its old key can charge again: look up the PSP object by your reference before retrying anything old.
4. Decide what to remember. Remember definitive results; do not cache your own validation failures or transient 503 as the permanent answer. Stripe v1 replays even a 500 once execution began; its v2 API behaves differently.
5. Read key state from the primary. A lagging replica turns a retry into a second charge.

General mechanics and storage options: `sd-reliability`.

## Payment state machine

```
created -> processing -> requires_action -> processing
processing -> authorized -> partially_captured -> captured
processing -> failed            (definitive only)
processing -> unknown -> authorized | captured | failed
authorized -> voided | expired
captured -> partially_refunded -> refunded
captured -> disputed -> captured (won) | charged_back (lost)
```

- Keep payment, attempt, refund and dispute as separate machines. One status enum for all explodes, because a payment may be partially refunded *and* disputed.
- Never represent a timeout as `failed`.
- Terminal does not mean immutable forever: refunds, disputes and bank returns arrive months later.
- Append each transition to `payment_event(payment_id, seq, from, to, cause, source_event_id)` in the same transaction.

Guarded transition:

```sql
UPDATE payment SET status = 'captured', captured_minor = captured_minor + $amt, version = version + 1
WHERE id = $id AND version = $v AND status IN ('authorized','partially_captured')
  AND captured_minor + $amt <= amount_minor;
```

Zero rows means that somebody else moved it: reload, and decide whether the desired state is already reached (success), or impossible (alert). In the same transaction post the ledger entries and the outbox row.

## Calling the PSP safely

```
tx1:  insert attempt(status='sent', sent_at=now, next_check_at=now+2min); commit
call: psp.charge(amount, token, idempotency_key=attempt.id, metadata={payment_id, attempt_id})
tx2:  success     -> attempt succeeded, payment captured, ledger, outbox
      declined    -> attempt failed(class)
      other/timeout-> attempt unknown, next_check_at = now + backoff
sweeper: every minute pick attempts 'sent' or 'unknown' past next_check_at (FOR UPDATE SKIP LOCKED) -> resolve
```

Why commit *before* calling: if the process dies mid-call, the sweeper finds the row. If you call first, a crash leaves a charge that nobody knows about. Why not one transaction around the call: a slow PSP would hold locks and connections (174 in flight in the sizing example in `architecture.md`) and a rollback cannot undo the charge.

Airbnb describes this shape as separate phases before, during and after the remote call in [its double-payment article](https://medium.com/airbnb-engineering/avoiding-double-payments-in-a-distributed-payments-system-2981f6b070bb).

Put your own IDs in PSP metadata. It is the only join that still works when you never received the PSP's ID.

Timeouts: set the client timeout above the PSP's own worst case (often tens of seconds for authorisations), not to your usual 2 s, otherwise you manufacture unknowns. Hide it from the user with an asynchronous "processing" state.

## Resolving unknown outcomes

1. Repeat the *same* request with the *same* key while inside the PSP's key retention: it returns the original result or completes it.
2. Otherwise search by your reference.
3. "Not found" soon after a timeout is not proof: the request may still be in flight. Require not-found after a delay longer than the PSP's processing limit, ideally twice.
4. Then either mark failed (allowing a new attempt), or send a void/reversal, which is safe whether or not the original happened if the rail supports it.
5. After a deadline (say 24 h) escalate to a person; the settlement report is the final arbiter.

Show the customer "we are confirming your payment", keep the order reserved, and block a second attempt with another card until resolution or an explicit void.

## Webhook processing

```python
import hashlib, hmac, time

def verify(raw_body: bytes, header: str, secrets: list[bytes], tolerance=300, now=None) -> bool:
    parts = [p.split("=", 1) for p in header.split(",") if "=" in p]
    ts = next((v for k, v in parts if k.strip() == "t"), None)
    sigs = [v for k, v in parts if k.strip() == "v1"]
    if ts is None or not ts.isdigit():
        return False
    if abs((now or time.time()) - int(ts)) > tolerance:
        return False
    for s in secrets:                       # several during rotation
        want = hmac.new(s, ts.encode() + b"." + raw_body, hashlib.sha256).hexdigest()
        if any(hmac.compare_digest(want.encode(), g.encode()) for g in sigs):
            return True
    return False
```

This matches Stripe's documented `t=...,v1=...` scheme; prefer the official library, and note that other providers differ.

Ingress: verify against the **raw bytes** -> `INSERT INTO inbox (psp, event_id, body) ON CONFLICT DO NOTHING` -> 200. A worker does the rest. Stripe is reported to give up on a delivery after about 20 seconds ([blueprint](https://newsletter.systemdesign.one/p/design-a-payment-system), 2026), so business logic inside the handler turns one slow query into redeliveries. Rules:

- **Order is not guaranteed**, and timestamps may tie. Do not build on sequence: treat an event as a hint, fetch the current object from the PSP API, and apply that. It costs one API call, so watch rate limits in bursts. Numbers for that: sizing section of `architecture.md`.
- **Duplicates happen**, sometimes as two events with different IDs for the same change; the guarded transition handles those.
- **Worker failures**: park one bad event with its error in a dead-letter table and replay it after the fix. If the PSP API itself is failing, pause the worker instead; lag drains by itself, thousands of parked events do not (Nubank does both, see `architecture.md`).
- An event for an unknown payment: do not discard. It may have beaten your own commit, or show a charge you lost. Retry for a few minutes, then alert.
- Providers stop retrying eventually (Stripe: up to three days in live mode, checked December 2026). After an outage, backfill by listing events or objects over the window. Run a daily sweep anyway.
- Never trust the browser's return URL as proof of payment. It is a user-experience signal only.
- The amount, currency and merchant in the event must equal those on your record before fulfilment.

## PSP integration and multi-PSP routing

Normalise: status, error class (hard, soft, authentication, unknown), amount units, capabilities (multi-capture, partial refund, methods, currencies).

Why add a second PSP: resilience, approval rate by region, cost, bargaining. Costs: two sets of tokens, reports and dispute flows. Below meaningful volume one PSP with good retries usually wins.

Routing order: capability -> health -> expected approval -> cost. Failover rules:

| Outcome at PSP A | Try PSP B? |
|---|---|
| Connection refused, never sent | Yes |
| Explicit "issuer unavailable" or processor error with no charge | Yes, once |
| Hard decline | No |
| Timeout or 5xx after sending | **No**, resolve first |

Health must be judged on approval rate per segment as well as on error rate: a PSP can return clean declines for everything. Use a bandit or small exploration share, so a demoted route can prove it has recovered.

## Payout correctness

Same machinery, stricter: reserve ledger funds first; one instruction per payout ID; bank file immutable; `unknown` never auto-retries on irrevocable rails; daily total compared between ledger, instructions and bank acceptance before release. See `architecture.md` for controls.

## Testing payment flows

- Kill the process at each step between tx1 and tx2, and assert that one charge and one ledger transaction eventually exist.
- PSP simulator returning success-but-timeout, decline-then-late-success, duplicate and reversed webhooks, and 10-second latency.
- 100 parallel requests with the same key: exactly one attempt.
- Same key with a different amount: rejected.
- Clock tests: DST, month end, key expiry.
- Model-check the state machine (TLA+ or stateful property tests) for "two live attempts".
- In production: synthetic low-value payments with automatic refund, on every rail.

## Correctness failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Two charges, different keys | Key generated per click or per retry | Bind to order + attempt number |
| Order unpaid, customer charged | Webhook lost, response timed out | Sweeper + daily comparison |
| Order paid, no charge | Trusted redirect or forged webhook | Verify signature and re-fetch |
| Double refund | Support tool without a key | Refund row with unique request ID; `refunded <= captured` check |
| Status goes backwards | Old webhook applied late | Guarded transitions, re-fetch |
| Signature failures after deploy | Framework re-serialised JSON | Verify raw bytes |

## Correctness monitoring

Unknown attempts by age; sweeper resolutions by result (a rise in "charged but we thought failed" is a serious defect); same-key different-hash count; webhook events for unknown payments; PSP charges with no ledger transaction and the opposite, run daily; duplicate detector: same customer, amount, merchant within 10 minutes and different payments.
