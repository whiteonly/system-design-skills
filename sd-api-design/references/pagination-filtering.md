# Pagination, filtering and sorting

## Techniques compared

| Technique | Request | Cost of a deep page | Stable under writes | Jump to page | Use |
|---|---|---|---|---|---|
| Offset | `?offset=40&limit=20` | O(offset + limit) | no | yes | small, admin tables |
| Page number | `?page=3&size=20` | same as offset | no | yes | same thing, friendlier |
| Keyset | `?after_id=102&limit=20` | O(log n + limit) with an index | yes for immutable keys | no | large or live lists |
| Cursor | `?cursor=…&limit=20` | whatever it encodes | depends | no | **public default** |
| Time window | `?from=…&to=…` | index range | not on its own | by time | exports, logs |
| Hybrid | time filter + cursor | keyset | yes | by time | feeds, audit logs |

Cursor and keyset are not rivals. Keyset is a query technique; a cursor is an opaque token that hides the position, and usually wraps a keyset. *Source corrections:* a cursor need not be a record's ID, and time windows alone do not guarantee completeness (see late arrivals below).

## Why offset fails

`OFFSET 1000000 LIMIT 20` makes the database produce 1,000,020 rows and discard a million. It also drifts: newest first with page size 20, five inserts between page 1 and page 2 push five already-seen rows onto page 2; deletions make rows vanish unseen.

Offset is fine when the total is bounded (say under 10,000 rows) and people want numbered pages. Cap the depth and return a clear 400 beyond it.

## Keyset done properly

The sort key must be **unique**, so add a tie-breaker:

```sql
CREATE INDEX orders_feed ON orders (tenant_id, created_at DESC, id DESC);

SELECT id, created_at, total
FROM orders
WHERE tenant_id = $1
  AND (created_at, id) < ($2, $3)      -- row comparison, uses the index
ORDER BY created_at DESC, id DESC
LIMIT 21;                              -- page size + 1 tells you has_more
```

- Without `id`, rows sharing a timestamp at a page edge are skipped.
- Row comparison needs all columns in the same direction. For mixed directions, or engines that optimise it badly, expand to `created_at < $2 OR (created_at = $2 AND id < $3)` and check the plan.
- NULLs break comparisons. Sort by a non-null expression.
- Match precision: a cursor holding milliseconds against a microsecond column skips or repeats rows.
- Mutable sort keys (`updated_at`, score) make items move between pages. Accept that, or snapshot.

## Cursor design

```json
{"v":1,"k":["2026-03-01T10:00:00.123456Z","ord_91"],"f":"9a1c","d":"next"}
```

Base64url-encode it. `f` hashes filter and sort: return 400 if the client changes filters mid-walk. Sign or encrypt it if it reveals anything or you would trust its contents; take the tenant from auth, never from the cursor. Document cursors as opaque and possibly expiring, so you can change storage engine later.

Respond with `{"data":[…], "has_more":true, "next_cursor":"…"}`. The end is signalled by `has_more:false` or an absent cursor, never by a short page: permission filtering after the fetch can yield short or empty pages with more behind them.

- `limit`: default 20-50, hard maximum in the 100-1000 range. Clamp or reject, and document which.
- **Total counts**: an exact `COUNT(*)` scans the match set. Omit it, make it opt-in, cap it ("10,000+"), or return an estimate.
- Retrofitting pagination is a breaking change, so paginate every collection from day one.

## Sharded and search-backed lists

With hash shards, a page of 20 needs up to 20 rows from each shard, merged: 16 shards → up to 320 rows read for 20 returned. Offset is worse: each shard must return offset + limit rows. The cursor can hold one global keyset position (all shards sorted by the same key) or one position per shard. Elasticsearch behaves the same way, which is why it caps from+size at 10,000 by default (`index.max_result_window`) and offers `search_after` with a point in time.

## Consistent walks and sync feeds

To copy everything, paging over a changing list is not enough:
1. **Snapshot**: pin a point in time and expire it. Strong, but costs storage or long transactions.
2. **Change feed**: `GET /changes?cursor=…` ordered by a sequence, with tombstones for deletions. Best for sync.
3. **Async export** to a file for whole-dataset pulls ([idempotency-batch-lro.md](idempotency-batch-lro.md)).

**Late arrivals**: a row gets its timestamp or sequence value at insert but becomes visible at commit. A slow transaction with an older value commits after the reader has passed it, and the reader never sees it. Fixes: read only up to a safe watermark (e.g. now − 30 s, longer than your longest transaction), overlap windows and dedupe by ID, or derive order from the commit log (CDC, sd-messaging-events).

## Filtering, sorting and search syntax

- Start flat: `?status=open&created_at[gte]=2026-01-01`. Repeat a parameter for OR within a field.
- Sort: `?sort=-created_at,id`, from an allow-list where each option has an index.
- Beyond that, adopt an existing grammar (AIP-160, OData, RSQL) and parse it to an AST; never concatenate into SQL.
- Reject unknown parameters with 400. Silently ignoring `?stauts=open` returns everything, which is dangerous when the caller then acts on the result.
- Free filter combinations defeat indexes. Publish supported combinations, set a statement timeout, or route to a search index (sd-search-geo-bigdata).

## Failure modes and monitoring

| Symptom | Cause | Fix |
|---|---|---|
| Latency grows with page depth | offset | keyset |
| Items missing between pages | non-unique sort key, precision loss, late commits | tie-breaker, full precision, watermark |
| Infinite loop in a client | server returned the same cursor | test that the cursor advances; SDK aborts on repeat |
| DB CPU spikes nightly | a consumer walks everything to sync | change feed or export |
| Broken lists after deploy | cursor format changed | version field; accept the old one for its lifetime |

Watch rows examined per row returned, the distribution of `limit`, page depth per caller, and the share of requests that are full walks.
