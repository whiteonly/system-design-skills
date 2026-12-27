# Mobile system design

For rounds (and real projects) where the system is the app: its data flow, storage, sync and behaviour when the network, the battery or the operating system says no. The browser version of this round is in `frontend-design.md`. Shipping the app (stores, staged rollout, version gates, crash response) is in `sd-engineering-practice`, file `mobile-release.md`.

## What is different about the round

The backend is usually a box with an API. The marks are inside the client. A server design assumes a process that stays up and a network that mostly works; a phone gives you neither:

| Constraint | Consequence for the design |
|---|---|
| The process can be killed at any moment | Anything the user did must be on disk before the UI calls it done |
| The network comes, goes, and lies (connected but useless) | Every write can be repeated; every screen has an offline state |
| The radio and the CPU cost battery | Group work; let the operating system choose the time |
| Memory is small and shared | Bounded caches, images decoded at display size, windowed lists |
| Old versions live for months | The API and the local schema must both be compatible over many versions |
| The device belongs to the user, or an attacker | No secrets in the binary; prices, permissions and fraud checks stay on the server |

Some companies ask mobile candidates a backend question instead. Ask the recruiter which one it is.

## Time and levels

The [mobile interview guide](https://newsletter.systemdesign.one/p/mobile-system-design-interview) by Tjeerd in 't Veen (2026) describes this shape. For 45 minutes take the low end of most ranges:

| Phase | Minutes | Leave it with |
|---|---|---|
| Requirements and scope | 5-10 | Offline level, freshness, platforms, devices, what is out |
| API and data needs | 5-10 | Calls per screen, cursors, what is pushed and what is fetched |
| Client architecture | 10-15 | Layers, source of truth, one read and one write traced |
| Deep dive | 15-20 | One flow in detail, or a new constraint absorbed |
| Wrap-up | 1-5 | Decisions, costs, what to measure |

What separates the levels, in our summary of the same guide:

- **Junior to mid**: asks questions, draws an architecture without big gaps, knows caching, lifecycle and background work. It is fine to admit never having merged offline edits, and to propose last-write-wins plus a question about what may be lost.
- **Senior**: raises the unspoken requirements (data plans, memory pressure, large uploads) and adapts when one changes.
- **Staff**: asks whether offline support is worth having at all, and brings in module ownership, build times, compatibility and how the design ages.

**Questions that change a mobile design**

1. What must work with no network: nothing, reading what was already loaded, or creating and editing?
2. How fresh must it be: pull to refresh, seconds, or live?
3. What is the content: text, images, video? This decides cache size and prefetching.
4. Can two devices or two people edit the same thing?
5. Which platforms, and what is the weakest device we support?
6. Is there an existing API, login or design system to fit into?

Restate the answer in one sentence and get a yes before drawing: "An image-heavy feed, readable offline for content already seen, refreshed by pulling down." Naming an architecture pattern before asking any of this is the guide's example of a failed opening. A vague word such as "fast" gets the same treatment: start time, scrolling, or time to first image?

## A client architecture to start from

```
UI  <--observes--  view model  <--observes--  repository  <--reads--  local database  (source of truth for the UI)
 |                                              |    ^                       ^
 +--- user action ----------------------------> |    +-- outbox (pending) ---+ same transaction
                                                v
                                           sync engine  <--->  API / BFF
                                                ^
                         triggers: app opened, network back, push hint, scheduled job
```

- **One direction.** The network writes to the database, and the UI reads only from the database. A screen then behaves the same online and offline, and there is no second path to keep consistent.
- **Thick or thin?** A thin client only shows server answers: easy to change, dead without a network. A thick client holds data and logic. The [concepts guide, part 1](https://newsletter.systemdesign.one/p/mobile-system-design) (Jangid, 2026) suggests a thick client for the everyday flow, with login, prices, payment and fraud decisions kept on the server.
- **Offline-first is a cost, not a default.** It needs a local database, a sync engine, conflict rules and migrations. For a screen that is useless when stale (a taxi's arrival time), cache the last answer, show its age, and stop there.
- **Modules by feature.** Separate feed, login and checkout modules with small public interfaces allow separate ownership and rebuild only what changed ([part 3](https://newsletter.systemdesign.one/p/system-design-mobile), 2026). Shared things such as navigation, analytics and the design system go in a core module. Two features that import each other are a sign that the boundary is wrong. Do it before the app is large; splitting later is slow.
- **A backend for the front end (BFF).** One request per screen instead of five. It selects, joins and trims; business rules stay in the services behind it. Details in `sd-api-design`.

## Network use

**Choosing how updates arrive**

| Situation | Use | Remember |
|---|---|---|
| App open, two-way (chat, game) | WebSocket | Heartbeat, reconnect with jitter, close when the app goes to the background |
| App open, one-way (live score, status) | SSE or a short poll | `EventSource` is a browser API; a native app needs a library or a streaming HTTP reader |
| App in the background or closed | APNs or FCM push | Best effort, small payload (about 4 KB), may be delayed, merged or switched off |
| Data that changes a few times a day | Fetch when opened, plus a scheduled refresh | Cheapest |

Treat a push as a *hint* that something changed. The truth comes from a sync when the app opens. A silent push may wake the app to fetch, but the system limits how often, and iOS does not deliver it after the user has force-quit the app. No feature may depend on it.

**Batching has two different purposes.** Collecting calls for 50-100 ms and sending them together saves round trips. Saving battery needs a longer view: the cellular radio stays in a high-power state for some seconds after each transfer, so one analytics event every 20 seconds is much worse than thirty events every ten minutes.

> Source correction: part 1 says that ten separate requests wake the radio ten times. Ten requests in one burst share one wake-up; ten requests spread over minutes do not. What costs is the spacing, not the count.

A batch needs a result per item, since three of ten operations can fail.

**Retries.** Exponential delay with random jitter, a cap, and a limit after which the user sees "not sent, tap to retry". Retry timeouts, 429 and 5xx. Do not retry a 400 or 403: it will never succeed and it blocks the queue. Jitter matters even more here than between servers, because millions of phones notice the end of the same outage together.

**Idempotency keys** are created with the *action*, not with the request, and stored with it on disk. If the app is killed after sending, the restarted app must send the same key.

> Source correction: part 1 says that Stripe requires an idempotency key on payment calls. Its public API accepts one on `POST` requests and recommends it, but a call without one is processed. So the server you design should decide whether to reject a payment without a key.

**Large uploads.** Open an upload session, send chunks, ask the server for the confirmed offset after a break, continue from there. Choose the chunk by expected loss, not by habit: at 5 Mbps a 10 MB chunk takes 16 s and a 1 MB chunk 1.6 s, and a break throws away one chunk at most. Hand the transfer to the system's background uploader so that it survives the app.

**Images.** Usually most of the bytes. Ask for the size the view needs, use WebP or AVIF, prefetch about one screen ahead and cancel when the user turns back, and show a tiny blurred placeholder (BlurHash or a low-quality version). Use names that contain a hash or version so files can be cached for a year. Decoded size is what fills memory: 4000 x 3000 pixels at 4 bytes is 48 MB however small the file is.

## Caching on the device

Memory, then disk, then network. Image loaders such as SDWebImage and Kingfisher work this way. Give each layer a size limit and an eviction rule.

> Source correction: part 1 says that `NSCache` and Android's `LruCache` both shed items when memory is short. `NSCache` does. `LruCache` only enforces the size you gave it; reacting to memory pressure is your job, through the `onTrimMemory` callback.

| Data | Freshness rule |
|---|---|
| Versioned images, fonts | Long expiry; a new URL replaces them |
| Feed, article list | Show the stored copy, refresh behind it (`stale-while-revalidate`) |
| Catalogue | Minutes, plus an `ETag` so an unchanged answer costs a 304 and no body |
| Price, stock | Show the cached value, but the server decides again at checkout |
| Balance, permissions | Fetch; if offline, show the last value with its time |

Clear all of it on logout, including image files and search history. The next person on the phone may be somebody else.

## Local database

SQLite, directly or through Room, Core Data or similar. The rules differ from a server's:

- **Shape rows for the screen.** Store the sender's name with the message so that a list needs no joins. Accept the update work when a name changes, or keep the names in a small in-memory map.
- **Index for the list query**: `(conversation_id, sort_key DESC)`. The guide's illustration is a list of 50,000 messages where a missing index turns 1 ms into 500 ms. At 60 frames a second a frame has 16.7 ms.
- **Write in groups.** 200 rows in one transaction is one disk commit instead of 200.
- **Set a budget.** Keep, for example, the last 1,000 messages per conversation and 200 MB of images, and evict by last use. Never evict rows that wait in the outbox.
- **Cursor pagination** for anything that grows at the head; the reasoning is in `sd-api-design`. On the device, remember where the loaded ranges have gaps, or the list will silently skip items between an old page and a new one.

**Migrations run on millions of machines that you cannot log in to.** A user may jump from version 1 to 5, so every single step ships in every release and the steps run in order. Test from every old version still in use. Prefer added columns and tables.

If a migration fails, part 1 recommends resetting the database and downloading again rather than crashing at each start. That is right for cached data only. **The outbox and unsent drafts exist nowhere else.** Keep them in a separate small database file, or export them before the reset.

## Sync

**The outbox.** The heart of most mobile deep dives. The local change and the instruction to send it are saved in one transaction:

```sql
BEGIN;
INSERT INTO messages(local_id, conversation_id, body, state)
  VALUES ('m-7f3', 42, 'Hi', 'pending');
INSERT INTO outbox(op_id, entity, kind, payload, attempts, next_try_at)
  VALUES ('m-7f3', 'conversation:42', 'send_message', '{"body":"Hi"}', 0, 0);
COMMIT;
```

The sync engine takes the oldest due operation for each entity, sends it with `op_id` as the idempotency key, and on success stores the server's ID and deletes the outbox row in one transaction. Order is kept within an entity, while different entities go in parallel, so one broken conversation does not block the rest. A permanent rejection marks the item "failed" and releases the queue. Collapse operations that cancel out: like, unlike, like is one like.

**Triggers.** Opening the app, regained connectivity (`NWPathMonitor` on iOS, `ConnectivityManager` on Android), a push hint, and the system scheduler (`BGTaskScheduler`, `WorkManager`). [Part 2](https://newsletter.systemdesign.one/p/mobile-system-design-concepts) (2026) warns that background time is short and unpredictable, so the sync at app start is the one you can rely on. "Connected" from the system does not mean that your server is reachable; only a successful request proves it.

**Delta sync.** The client sends an opaque token and receives what changed since, including deletions:

```http
GET /v1/sync?token=opaque-981&limit=500
{ "changed": [...], "deleted": ["c-17"], "next": "opaque-1204", "more": false }
```

- The token stands for a position in a *server* sequence. Phone clocks are wrong, sometimes by days.
- Apply the page and save the new token in the same local transaction. Otherwise a crash between them loses or repeats changes.
- Deletions need tombstones. They cannot be kept for ever, so a token older than their retention gets "token expired", and the client does a full sync. Design that answer from the start.
- With plain timestamps, a transaction that commits late can fall behind the token and never be seen. Use a change log or a commit-ordered sequence.

What it saves, on assumed numbers: 5,000 contacts at 400 B are 2 MB. Ten changed contacts are 4 KB. At six syncs a day for 10M users that is 120 TB a day against 240 GB.

**Conflicts.** Choose by data type, not once for the whole app:

| Data | Rule |
|---|---|
| Like, read marker, setting | Last write wins per field, ordered by the server |
| Record edited rarely by two people | Send the version you edited; on a mismatch the server returns its copy; merge field by field or ask |
| Text or drawing edited together | CRDT or operational transformation (`collaboration-and-files.md`) |
| Counters | Send "+1" as an operation with an ID, never the new total |
| Stock, booking, money | The server decides; the client shows "requested" |

> Source corrections to part 2: (1) It files Dropbox under last-write-wins and also mentions its "conflicted copy". Those are opposites: a conflicted copy keeps both versions. (2) It calls Figma's system CRDT-based. Figma has said that its design borrows from CRDTs but relies on a central server to order changes. (3) It describes a single tick in WhatsApp as sent from the device. The tick means that the *server* has the message; before that a clock is shown. Your own states need the same distinction: saved locally, accepted by the server, delivered, read.

**Optimistic UI.** Change the local state at once, and correct it when the server refuses. Good for likes, comments and messages. For payments, bookings and permanent deletion show a real pending state instead, because "undone" is a bad surprise there. Keep the server's version next to the pending change, so that a rollback restores the *current* server value and not the one from before.

## Changing an app that is already installed

- **The server supports every living version.** Expand, move clients, measure the traffic of old versions, then contract. Part 3 removes the old fields once all users have updated. In practice that day never comes, so agree on a minimum supported version and enforce it with the version gate in `mobile-release.md`.
- **Flags and remote configuration** separate release from launch, and are the only fast way back, because app review takes time (part 3 says up to three days; it varies). Every flag needs a default in the binary, an owner and an end date.
- Mention these in the wrap-up; they show production experience.

## Worked example: a photo feed that opens offline

**Scope.** Scroll a feed, like, post a photo. Content already seen is readable offline; likes and posts made offline are sent later. Pull to refresh. Out: live updates, video, comments.

**Estimates (assumptions).** Page of 20 posts: 20 x 1.5 KB = 30 KB of JSON. Images at phone width, 150 KB each: 3 MB a page. So the network budget is images by 100 to 1. Keeping 200 posts offline costs 300 KB of rows and 30 MB of images: affordable, and it covers ten pages.

**API.** `GET /v1/feed?after=<cursor>&limit=20` returns posts with author name, image URL template, size and blur string, liked flag and count. `PUT` and `DELETE /v1/posts/{id}/like`. `POST /v1/uploads` returns a session; `POST /v1/posts {upload_id, caption}` carries an idempotency key.

**Local data.** `posts(id, sort_key, author_name, image_url, w, h, blur, like_count, liked_server, liked_pending)`, `feed_ranges(start, end)` for gaps, `outbox`, and an image directory of about 30 MB with eviction by last use.

**Read path.** Start: show rows from the database in the first frame, then ask for the newest page. If the new page overlaps the stored one, join them. If not, record a gap and fill it when the user scrolls there. Do not move the list under the user's finger: show "new posts".

**Write path, photo.** Copy the photo into the app's own storage, insert the post as pending together with an outbox row, and show it at the top. Scale to the maximum upload size, send in 1 MB chunks through the system uploader, then create the post. If the app dies, the outbox still has the step it had reached.

**Deep dive: memory.** A 1080 x 1350 image at 4 bytes per pixel is 5.8 MB when decoded. Twenty of them are 117 MB. So decode off the main thread and at view size, keep about three screens in memory, and cancel requests for cells that left the screen.

**Failures.**

| Event | What the user sees |
|---|---|
| No network at start | Stored feed with "last updated 2 h ago" |
| Like refused (post deleted) | The heart reverts and the post disappears at the next sync |
| Upload stops at 80% | Continues later from the confirmed chunk |
| Session expired while offline | Feed stays readable; the outbox waits until login, for the *same* user only |
| Disk full | Images are evicted first; the outbox last |

**Measure.** Cold start to first content (p90), share of image views served from cache, outbox age (p95) and permanent failures, crash-free sessions, bytes per session.

**What changes if.** Video: adaptive streaming and preloading of the first seconds, on Wi-Fi more than on mobile data. Live updates: an SSE hint "new posts" rather than pushing content. Editing captions on two devices: a version number per post.

## Mistakes

- Drawing the backend for 30 minutes.
- Two sources of truth: some screens read the network, others the database.
- An outbox with no answer to a permanent rejection.
- A retry with a new idempotency key after a restart.
- Relying on silent push or background jobs for correctness.
- Ordering by the phone's clock.
- Wiping the database after a failed migration, with unsent work in it.
- Offline-first for a screen that nobody needs offline.

The free text of parts 2 and 3 stops before their sections on security, battery, rendering and monitoring, so nothing here is attributed to those. For tokens and app attestation see `sd-security-identity` and `mobile-release.md`.
