# Double-entry ledger design

Contents: model, account types, schema, posting, holds, worked entries, invariants, balances over time, hotspot accounts, scaling, build or buy, failure modes, monitoring.

## Double-entry model

Every transaction has two or more entries whose debits equal credits **per currency**. Nothing appears or vanishes, so a bug shows up as an imbalance rather than as a mystery. The ledger is append-only: errors are corrected by a new reversing transaction linked to the original.

| Account type | Increases with | Payment examples |
|---|---|---|
| Asset | Debit | Bank cash, receivable from PSP |
| Expense | Debit | Processing fees, chargeback losses |
| Liability | Credit | Customer wallets, seller payable, refunds in transit |
| Revenue | Credit | Commission, FX margin |
| Equity | Credit | Paid-in capital |

A customer's wallet is a **liability** of yours: you owe them. "Credit" on a bank statement is from the bank's point of view, which is why it confuses engineers.

## Ledger schema

PostgreSQL. `direction` is +1 for debit and -1 for credit, amounts are positive minor units.

```sql
CREATE TABLE account (
  id       bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  code     text NOT NULL UNIQUE,            -- 'liability:wallet:u_42:USD'
  type     text NOT NULL CHECK (type IN ('asset','expense','liability','revenue','equity')),
  currency char(3) NOT NULL,
  floor_zero boolean NOT NULL DEFAULT false, -- refuse to go below zero
  UNIQUE (id, currency)
);
CREATE TABLE ledger_txn (
  id           uuid PRIMARY KEY,
  idem_key     text NOT NULL UNIQUE,         -- 'capture:<payment id>:<capture id>'
  payload_hash bytea NOT NULL,
  kind         text NOT NULL,
  effective_at timestamptz NOT NULL,         -- business time
  posted_at    timestamptz NOT NULL DEFAULT now(),
  reverses     uuid UNIQUE REFERENCES ledger_txn
);
CREATE TABLE entry (
  id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  txn_id     uuid NOT NULL REFERENCES ledger_txn,
  account_id bigint NOT NULL,
  currency   char(3) NOT NULL,
  direction  smallint NOT NULL CHECK (direction IN (1,-1)),
  amount     bigint NOT NULL CHECK (amount > 0),
  FOREIGN KEY (account_id, currency) REFERENCES account (id, currency)
);
CREATE INDEX ON entry (account_id, id);
CREATE INDEX ON entry (txn_id);

CREATE TABLE account_balance (               -- cache of entry, same transaction
  account_id     bigint PRIMARY KEY REFERENCES account,
  debits_posted  bigint NOT NULL DEFAULT 0,
  credits_posted bigint NOT NULL DEFAULT 0,
  debits_held    bigint NOT NULL DEFAULT 0
);

CREATE FUNCTION assert_balanced() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  IF EXISTS (SELECT 1 FROM entry WHERE txn_id = NEW.txn_id
             GROUP BY currency HAVING SUM(direction * amount) <> 0) THEN
    RAISE EXCEPTION 'unbalanced ledger transaction %', NEW.txn_id;
  END IF;
  RETURN NULL;
END $$;
CREATE CONSTRAINT TRIGGER entry_balanced AFTER INSERT ON entry
  DEFERRABLE INITIALLY DEFERRED FOR EACH ROW EXECUTE FUNCTION assert_balanced();
```

Notes:
- The composite foreign key prevents a EUR entry on a USD account.
- `reverses UNIQUE` prevents reversing twice.
- Grant the application only `EXECUTE` on a posting function (`SECURITY DEFINER`), with no `UPDATE` or `DELETE` on `entry` and `ledger_txn`. Otherwise "append-only" is a convention, not a property.
- The trigger runs once per row. At high volume validate in the posting function and check by batch job instead.
- `bigint` cents holds about 9.2 x 10^16 dollars. For 18-decimal tokens use `numeric(38,0)`.

## Posting algorithm

```sql
BEGIN;
INSERT INTO ledger_txn (id, idem_key, payload_hash, kind, effective_at)
VALUES ($1,$2,$3,$4,$5) ON CONFLICT (idem_key) DO NOTHING;
-- 0 rows: already posted. Compare payload_hash; same -> return the old result, different -> error.

-- lock in ascending account id to avoid deadlocks
SELECT account_id FROM account_balance WHERE account_id = ANY($6)
ORDER BY account_id FOR UPDATE;

-- wallet spend: a debit on a liability account with floor_zero
UPDATE account_balance SET debits_posted = debits_posted + $amt
WHERE account_id = $wallet
  AND credits_posted - debits_posted - debits_held >= $amt;   -- 0 rows: insufficient funds, ROLLBACK
UPDATE account_balance SET credits_posted = credits_posted + $amt WHERE account_id = $merchant;
INSERT INTO entry (txn_id, account_id, currency, direction, amount)
VALUES ($1,$wallet,'USD',1,$amt), ($1,$merchant,'USD',-1,$amt);
INSERT INTO outbox (topic, payload) VALUES ('ledger.posted', $json);
COMMIT;
```

Under Read Committed, a concurrent insert of the same key waits for the first to commit and then affects zero rows, which gives at-most-once posting. Read-then-write in application code without the condition or lock causes double spend. If the business failure (insufficient funds) must be remembered under the key, store it in the request table, not the ledger.

## Holds and available balance

Two-phase transfer: **reserve** (raise `debits_held`), then **post** (lower held, raise posted) or **void**, with an expiry. For a credit-normal account:

`posted = credits_posted - debits_posted`, `available = posted - debits_held`

Example: posted 500, hold 120, available 380. Capturing 100 of the hold: held 0, debits +100, posted 400, available 400. Keep each hold as a row with its own ID, remaining amount and expiry; the column is only the total. Late capture after expiry needs an explicit policy: force post into negative, or refuse.

## Worked entries

Marketplace sale $100.00, commission $10.00, PSP fee $3.20:

| Event | Debit | Credit | USD |
|---|---|---|---|
| Capture | PSP receivable | Seller payable | 90.00 |
| | PSP receivable | Commission revenue | 10.00 |
| PSP settles net | Bank cash | PSP receivable | 96.80 |
| | Processing fee expense | PSP receivable | 3.20 |
| Payout | Seller payable | Payout in transit | 90.00 |
| Bank confirms | Payout in transit | Bank cash | 90.00 |

PSP receivable: +100 - 96.80 - 3.20 = 0. Cash: 96.80 - 90 = 6.80 = 10.00 commission - 3.20 fee. If either fails to hold, find out why.

Refund $100 after payout: debit seller payable 90 (now negative: the seller owes you), debit commission 10, credit refund payable 100, cleared when the PSP deducts it. The card fee is often not returned.

Chargeback: debit disputes receivable, credit PSP receivable. Won: reverse. Lost: move to the seller or to loss expense. Dispute fees are separate entries.

FX: balance each currency separately through position accounts, see `wallets-qr-fx.md`.

## Ledger invariants

1. Per transaction and currency, debits = credits.
2. Over the whole ledger and currency, the sum is 0.
3. `account_balance` = sum of `entry` for every account.
4. Clearing accounts (receivable, in transit, suspense) trend to 0 and hold nothing older than the rail's normal time.
5. Customer liabilities <= safeguarded cash (a regulatory check for wallets).
6. Each business event has exactly one ledger transaction, joined by `idem_key`.

Test with property-based runs: random operations, concurrent, with injected crashes and replays, then assert 1-3. Nubank does this for its ledger because the possible orders of events are far too many for hand-written cases: generate a random starting state, add one late event, check the invariants, repeat thousands of times. It found real bugs ([talk, 2017](https://www.infoq.com/presentations/nubank-architecture)).

## Balances over time

- **Bitemporal**: `effective_at` (when it counts) versus `posted_at` (when you learned it). A June chargeback discovered in July belongs in July's books if June is closed. Never back-date into a closed period: post in the open one with a reference.
- **Order changes the meaning, not only the sum.** A customer who owes 80 late and pays 100 has no late balance of -20; they have 0 late and 20 prepaid. If the payment is processed before the purchase it settles, the split differs. So when a payment that counts from Friday arrives on Monday, take the state before Friday, replay the later events in business order, and post the *difference* as new entries (interest and late fees included). Keep the rules that turn one business event into entries as pure, versioned functions, or the replay gives another answer.
- **As-of balance**: nightly snapshot + entries after it. Do not sum from the beginning of time.
- **Sequence trap**: identity values are allocated before commit, so "entries with id > last seen" can skip a transaction that commits late. Use a per-account sequence assigned under the balance lock, log-based change capture, or a safety lag.
- Partition `entry` by month; keep it queryable for the retention your jurisdiction requires (often 5-10 years).

## Hotspot accounts

A hot account is one row that many concurrent transactions update: a large merchant on a sale day, the platform's fee account, a cash account. Total throughput is limited by lock hold time: if the row stays locked for 5 ms (including commit), its ceiling is 1 / 0.005 = 200 postings/s however large the server is.

| Technique | How | Cost |
|---|---|---|
| Shorten the lock | Touch the hot row last, no network calls inside, one round trip | First thing to do; perhaps 2-5x. Balance it against lock ordering: put hot accounts last in a *global* order |
| Do not maintain it synchronously | Insert entries only, roll the balance up asynchronously | Balance lags. Fine for revenue, fee and cash accounts, which need no floor check |
| Batch | One writer groups N postings per commit | 100 per 10 ms commit = 10,000/s; adds up to a batch interval of latency |
| Split into sub-accounts | Credit a random one of K shards; balance = sum | Debits are harder: one shard may lack funds that the total has |
| Buffer credits | Queue credits durably, apply in aggregate; debits stay synchronous against the confirmed balance | Merchant sees funds a few seconds late; never oversold |
| Single-threaded in memory | Partition by account, replicate a log | Highest throughput; you now run a specialised database |
| Rate limit | Reject or delay | Last resort: you are refusing sales |

**Sub-account detail.** With K = 16 shards and the 200/s row above, the ideal ceiling is 3,200 credits/s; random choice makes some shards busier, so plan on much less. For withdrawals keep one main shard with a sweeper moving funds from the others, and withdraw only from main; or lock shards in index order until the sum suffices.

**Caution on cache-first balances.** The source suggests updating balance in a cache and persisting later. If the cache loses writes you have paid out money that nobody recorded. It is acceptable only when a durable log is written *before* success is returned and the cache can be rebuilt from it. A plain Redis counter with an asynchronous database write is not that.

Rule: credits commute and need no check, so make them cheap and asynchronous. Debits with a floor must be serialised per account. Hot accounts are nearly always credit-heavy.

## Scaling a ledger

For scale: Stripe's internal ledger is reported to record about 5 billion events a day ([blueprint](https://newsletter.systemdesign.one/p/design-a-payment-system), 2026), an average of 57,900/s. A platform with 100,000 payments a day and 10 entries each writes 1 M rows a day, or 11.6/s: stay at step 1.

1. One primary with synchronous standby. Thousands of postings/s with short transactions.
2. Partition tables by time; read replicas for statements (never for available-balance checks).
3. Shard by account owner. Put the owner's ID on every row and event from day one; adding it later is the costly part. If batch jobs and queues are at their limit as well, clone the whole environment per customer group (Nubank in `architecture.md`). A transfer across shards then needs two local transactions joined by a clearing account: shard A debits payer and credits `in_transit`; shard B debits `in_transit` and credits payee. Each is balanced, and the sum of in-transit across shards returns to 0. This beats two-phase commit for availability; the trade is a visible intermediate state.
4. Purpose-built: TigerBeetle (debit/credit primitives, two-phase transfers, batch-first), or distributed SQL.

Etsy's [Vitess series](https://www.etsy.com/sg-en/codeascraft/scaling-etsy-payments-with-vitess-part-3--reducing-cutover-risk) is a real case of sharding payment data. Moving a ledger: backfill, dual-post with the same idempotency keys, compare balances daily for weeks, switch reads, then writes.

## Build or buy a ledger

Build on your relational database when volume is modest and entries must commit with other state. Buy or adopt when you need multi-entity accounting, audit-ready controls or very high volume. The general ledger (NetSuite, SAP) is *not* your transaction ledger: send it daily summarised journals with a drill-down reference.

Event sourcing is a natural fit but not required: a double-entry table already is an event log with a checksum.

## Ledger failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Balance differs from entry sum | Code path updating the balance alone; manual SQL | One posting function, revoked privileges, nightly check |
| One-cent drift | Each split rounded independently | Allocate remainders; rounding account |
| Deadlocks at peak | Accounts locked in different orders | Global order; retry on SQLSTATE 40P01 and 40001 |
| Suspense account grows | No owner for unmatched items | Ageing alert and named owner |
| Wrong-sign entries | Developers think in plus and minus | Named templates per event (`post_capture`), not free-form entries |
| Statement changed after sending | Back-dated posting | Closed-period guard |

## Ledger monitoring

Invariants 1-3 continuously on a sample and nightly in full; posting latency p99 and lock wait time by account (finds hotspots); idempotency conflicts with differing hash (a caller bug); negative balances on floored accounts (must be 0); ageing of clearing accounts; outbox lag.
