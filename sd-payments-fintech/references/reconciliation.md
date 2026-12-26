# Reconciliation

## What reconciliation proves

Reconciliation compares independent records of the same money and explains every difference. It is needed even with perfect idempotency, because the other party has bugs, fees, cut-offs and manual corrections too.

Three-way match for a merchant or platform:

1. **Internal**: orders/payments <-> your ledger. Did we record what we did?
2. **Processor**: ledger <-> PSP or scheme transaction report. Did they do what we think?
3. **Cash**: PSP payout report <-> bank statement (camt.053, MT940, BAI2, CSV or API). Did the money arrive?

Doing only 2 misses payouts that never landed; doing only 3 gives a lump sum that hides offsetting errors.

Payout example: gross sales 10,000.00 over 100 payments; fees 2.9% + 0.30 each = 290.00 + 30.00 = 320.00; refunds 500.00; one chargeback 100.00 + 15.00 fee. Expected deposit: 10,000 - 320 - 500 - 115 = 9,065.00. The bank shows one line of 9,065.00, so you need the PSP's payout-to-transaction breakdown to clear 100+ ledger items.

## Reconciliation pipeline

```
fetch (API/SFTP) -> store raw immutable + hash -> parse -> normalise -> match -> classify breaks
      -> auto-resolve | case queue -> adjusting ledger transactions -> sign-off report
```

### Data normalisation

Canonical row: `source, external_id, our_ref, type, gross_minor, fee_minor, net_minor, currency, event_time_utc, value_date, batch_id, raw_file_id, line_no`. Convert timestamps to UTC but **keep the original zone and business date**. Traps: signs (refund as positive with a type), decimal commas, amounts in major units, zero-decimal currencies, trailing spaces, IDs that spreadsheets turned into scientific notation, corrected files re-sent under the same name.

Completeness first: check that the file arrived, its control totals match its rows, and `opening balance + movements = closing balance`. Matching an incomplete file generates thousands of false breaks.

### Matching rules

Run from strict to loose; each match records the rule that made it.

1. Exact on shared ID, amount, currency.
2. Exact ID, differing amount -> amount break (fee, FX, partial capture).
3. No shared ID: amount + currency + date within a window + party reference, only if **unique on both sides**.
4. One-to-many: a payout versus its transactions, through batch ID. General subset-sum matching is exponential and yields false matches, so insist on batch IDs.

```sql
SELECT COALESCE(l.our_ref, p.our_ref) AS ref, l.amount_minor AS ledger, p.gross_minor AS psp,
  CASE WHEN p.our_ref IS NULL THEN 'missing_external'
       WHEN l.our_ref IS NULL THEN 'missing_internal'
       WHEN l.currency <> p.currency THEN 'currency'
       WHEN l.amount_minor <> p.gross_minor THEN 'amount'
       ELSE 'matched' END AS result
FROM      (SELECT * FROM ledger_view WHERE business_date BETWEEN $d - 1 AND $d + 1) l
FULL JOIN (SELECT * FROM psp_rows   WHERE business_date BETWEEN $d - 1 AND $d + 1) p
  ON p.our_ref = l.our_ref AND p.type = l.type;
```

Report only rows whose date on either side is `$d`: rows at the edges of the window may have partners outside it. Deduplicate each side on the join key first: a duplicate row on one side silently becomes two "matches".

## Break types and handling

| Break | Typical cause | Handling |
|---|---|---|
| Timing | Cut-off differences | Carry forward automatically; escalate after N business days |
| Missing internally | Lost webhook, crash after charge | Serious: fetch from PSP, replay through the normal transition |
| Missing externally | We marked success wrongly; report incomplete | Query PSP; if truly absent, reverse and stop fulfilment |
| Amount | Fee netted, FX, partial capture, rounding | Post the difference to its proper account |
| Duplicate | Double charge or duplicate file | Refund, or drop the file by hash |
| Status | Refund failed later, dispute | Apply the event |

### Cut-off time problem

A payment at 23:59:55 in your clock may be 00:00:30 the next day at the provider. Not an error, so mark it a **timing break** and offer it to the next day's match. Better: reconcile by *batch or payout ID* instead of calendar day, match over a sliding window, and agree on the provider's reporting timezone in config. A timing break that survives two or three cycles turns into a real one. Do not widen the window until everything matches: that hides genuine losses.

### Resolving breaks

Fix by posting new, reasoned ledger transactions (`kind='recon_adjustment'`, link to case and approver), never by editing entries. Hold unexplained items in a **suspense account** with an owner and ageing. Allow automatic write-off only under a small amount per item *and* a daily total cap, since a systematic one-cent bug multiplied by millions matters. Replays should go through the ordinary idempotent path so a late webhook cannot apply twice.

## Batch or streaming reconciliation

| | Batch | Near-real-time |
|---|---|---|
| Input | Settlement files, statements | Webhooks, PSP list API, ledger events |
| Finds problems in | A day | Minutes |
| Authority | Final | Provisional |
| Fit | Everyone | High volume, instant payouts, crypto withdrawals |

Volume: 10 M payments/day with 2 sides x 500 bytes = 10 GB/day. A warehouse or a partitioned SQL join handles this comfortably; Spark is for larger sizes or long history. Hash-partition both sides by reference so that partitions match independently.

Streaming design: key by payment reference, hold the first side in state, emit a match when the second arrives, and emit a break when a timer fires (longer than the provider's usual delay). Flink's keyed state and event-time timers fit. State size: 200 payments/s x 3,600 s x 1 KB = 720 MB for a one-hour timer. Keep the daily batch as the authority.

Cheap first step for a small company: a job every 15 minutes that lists PSP charges for the last two hours and compares them with the ledger, plus a daily payout match.

## Operating reconciliation

- Track by **value and age**, not by count: break value open > 1, 3, 7 days; match rate by rule; percentage auto-resolved; file lateness; suspense balance.
- Compare each clearing account's ledger balance with the external balance daily. If the difference is zero, item-level work can wait; if not, item-level matching finds why.
- Separate duties: whoever posts adjustments does not approve them.
- Rerun must be safe: matching is a pure function of stored inputs and rule version.
- Seed known breaks regularly to prove that detection works. A reconciliation that reports zero breaks for months may be broken itself.

| Failure | Sign | Fix |
|---|---|---|
| Report format changed | Match rate falls to near 0 | Schema validation at ingest, alert before matching |
| Break backlog grows | Ageing curve rising | Classify the top cause and fix upstream; do not add staff first |
| Everything matches but cash is short | Payout-to-bank leg not reconciled | Add the cash match |
| False matches | Loose rule ignoring uniqueness | Require unique candidates, sample-audit |
