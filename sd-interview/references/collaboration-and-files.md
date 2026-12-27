# Collaboration and files

Designs: Google Docs (real-time co-editing) and Dropbox (file sync). S3-type storage is in `infrastructure.md`.

## Design Google Docs

**Scope.** Several people edit one document at once and all see the same result; cursors; history; sharing with roles; offline edits. Quality: local typing feels instant (applied before any network trip), remote edits appear in under 300 ms, no acknowledged edit lost, all copies converge.

**Estimates.** 50M daily users, 2M documents open at peak, 500k people typing. Batching keystrokes every 200 ms gives at most 5 operation batches/s each: 2.5M/s worst case, realistically about a fifth of that. At 100 B a batch: 250 MB/s worst case. Documents average 100 KB, and 5 billion documents make 500 TB. The number that matters is *editors per document*: usually 1-3, capped at 100 or so. Each document is a small independent problem, which makes it easy to partition.

**Data model.**

```
documents(doc_id PK, title, owner_id, head_rev, snapshot_rev, snapshot_key)
ops(doc_id, rev, author_id, client_id, client_seq, op, created_at)   PK (doc_id, rev), UNIQUE (doc_id, client_id, client_seq)
snapshots(doc_id, rev -> object key)
acl(doc_id, principal, role)
comments(doc_id, comment_id, anchor, thread)
```

**API.**

```
GET /v1/docs/{id}                          -> {snapshot, rev, role}
WS  -> submit {base_rev, client_seq, ops}     <- ack {rev}     <- remote {rev, author, ops}
WS  -> presence {cursor, selection}                             (never stored)
GET /v1/docs/{id}/revisions?cursor=
```

**High-level design.**

```
client <=> gateway (sticky by doc_id) <=> document server (single owner of the doc: order, transform, log)
                                                 |-> ops log (durable before ack)
                                                 |-> snapshotter -> object store
                                                 |-> broadcast to other clients of the doc
```

One process owns a document at a time, through a lease with a fencing number. It gives every operation a revision, which removes most of the distributed difficulty.

**Deep dive 1: resolving concurrent edits.**

| | Operational transformation | CRDT | Differential sync |
|---|---|---|---|
| Idea | Shift an operation past the ones it did not see | Give each character a permanent ID, so operations commute | Diff against a shadow copy, send patches |
| Needs a central server | In the practical form, yes | No | Usually |
| Offline and peer-to-peer | Weaker: long transforms | Natural | Fair |
| Cost | Transform functions for each pair of operation types | Metadata per character, tombstones | Diffs for each client; fuzzy patches may fail |
| Used by | Google Docs family | Yjs, Automerge | google-mobwrite |

With a central server and rich text, choose OT with server ordering. Choose a CRDT library when offline-first, peer-to-peer or end-to-end encryption matters. Modern CRDTs compress well, so the old memory objection is weaker than it was.

Transform for plain inserts and deletes of one character:

```python
def transform(a, b, a_wins_tie):
    """Rewrite op a so that it can run after op b. op = ('ins', pos, ch) or ('del', pos)."""
    kind, pos = a[0], a[1]
    if b[0] == 'ins':
        if b[1] < pos or (b[1] == pos and (kind == 'del' or not a_wins_tie)):
            pos += 1
    else:
        if b[1] < pos:
            pos -= 1
        elif b[1] == pos and kind == 'del':
            return None                    # both deleted the same character
    return (kind, pos) + a[2:]
```

Example: "abc". Ann inserts X at 0, and Ben deletes position 2 ("c") at the same time. The server applies Ann's first, then Ben's becomes delete at 3. Everybody has "Xab". Without the transform, Ben would have deleted "b".

**Why the client does the hard part.** A transform solves exactly one situation: two operations that start from the *same* document state. Real sessions break that at once, since you type "b" on top of your own unconfirmed "a". The server could rebuild the missing in-between states, but it would have to keep some for each client. Google Wave and Novell Pulse avoid that with one rule, described in [an implementer's account](http://www.codecommit.com/blog/java/understanding-and-applying-operational-transformation) (2010): *every operation sent to the server must start from a revision in the server's own history*. From this follows the client:

1. Show local edits at once and collect them in a buffer.
2. Have at most one batch in flight. The next one cannot be sent earlier, because its starting point is the server's version of the first.
3. Rewrite each incoming operation past the in-flight batch, then past the buffer, and apply it. Rewrite both of those past the incoming one, so they stay valid.
4. The server sends every batch to everybody, the author included, in one order. Your own ID coming back is the acknowledgement; then send the buffer.

The server only transforms a batch past what was logged since its base revision. It needs no state per client.

```python
def cross(server_ops, client_ops):
    """Both lists start from one state. Returns each rewritten to run after the other."""
    out = []
    for s in server_ops:
        kept = []
        for c in client_ops:
            s2 = transform(s, c, True) if s else None      # the server wins ties, on both sides
            c = transform(c, s, False) if s else c
            s = s2
            if c:
                kept.append(c)
        client_ops = kept
        if s:
            out.append(s)
    return out, client_ops

class Client:
    def __init__(self, text, rev, send):
        self.text, self.rev, self.send = list(text), rev, send
        self.in_flight, self.buffer = None, []

    def apply(self, ops):
        for op in ops:
            if op[0] == 'ins':
                self.text.insert(op[1], op[2])
            else:
                del self.text[op[1]]

    def local(self, op):
        self.apply([op])                                   # screen first, network later
        self.buffer.append(op)
        self.flush()

    def flush(self):
        if self.in_flight is None and self.buffer:
            self.in_flight, self.buffer = self.buffer, []
            self.send(self.rev, self.in_flight)

    def receive(self, ops, mine):                          # in server order, without gaps
        self.rev += 1
        if mine:                                           # our own batch came back: the ack
            self.in_flight = None
            self.flush()
            return
        if self.in_flight is not None:
            ops, self.in_flight = cross(ops, self.in_flight)
        ops, self.buffer = cross(ops, self.buffer)
        self.apply(ops)
```

Tested with the `transform` above by random sessions of 2-4 clients with delayed messages: all copies converge. Two consequences to mention: a client sends at most one batch per round trip, so slow links produce larger batches and visible chunks of remote text, not more messages; and the channel must be ordered and gap-free, so after a reconnect fetch the missing revisions first.

*Operation format.* Production systems use one operation that walks the whole document: retain 8, delete "m", insert "M", retain 38. Two such operations in sequence can be composed into one, so 50 buffered keystrokes are sent, transformed and logged as one operation. A length mismatch also exposes a client that is out of sync.

**Deep dive 2: durability and loading.** Acknowledge after the operation is in the replicated log. Snapshot every few hundred operations or at idle, so opening a document is one snapshot plus a short tail. Batch history into readable versions by author and time gap.

**Deep dive 3: offline for three hours.** The client returns with base revision 900 and the head is at 5,000. The server transforms the batch past 4,100 operations. Merges are *consistent* but may not make sense when both people rewrote one paragraph, so show both in history and offer a review. Beyond a limit, save as a branch.

**Deep dive 4: permissions.** Check at connection and on each submit; push a revocation event that closes sockets, or a removed user continues editing.

> Source correction: persisting operations in a generic message queue and transforming them later in a separate server is a loose picture. The acknowledgement must wait until the operation is ordered and durable, so ordering, transform and log append belong to the document's owner.

**Bottlenecks and failures.**

| Failure | Response |
|---|---|
| Document server dies | Another takes the lease, loads snapshot plus log; clients resend unacknowledged batches; `client_seq` removes duplicates |
| Two owners after a pause | Fencing: the log rejects appends with an old lease number |
| A viral document with 10,000 viewers | Editors on the owner; viewers on read-only fan-out nodes |
| A huge document | Split into sections or pages with their own operation streams |

Watch: acknowledgement p99, transform depth, clients out of sync (compare checksums periodically), reload rate.

**Follow-ups.** Undo (invert your own operation, transformed past others), comments anchored to text (positions move by the same transform), suggestions mode, spreadsheets (operations on cells and structure), search. Reading: [Differential Synchronization](https://neil.fraser.name/writing/sync/).

## Design a file sync service like Dropbox

**Scope.** Folder on several devices kept the same; share folders; versions for 30 days; offline work. Quality: never lose or silently overwrite a file; a small change syncs in under 10 s; low bandwidth. Files up to 50 GB.

**Estimates.** 100M users, 20M active a day, 10 GB each: 1 EB logical. Deduplication and compression at an assumed 30% saving: 700 PB; with erasure coding at 1.5x: about 1 EB raw. Metadata: 100M users x 2,000 files x 500 B = 100 TB. Changes: 20M x 20 a day = 400M: 4,600/s, peak 15k/s. Long-lived notification connections: about 30M devices.

**Data model.**

```
files(namespace_id, path_lower, file_id, rev, blocklist[], size, mtime, deleted)
blocks(sha256 PK -> location, size)
journal(namespace_id, seq, file_id, op, rev)            -- ordered changes per namespace
cursors(device_id, namespace_id, seq);   members(namespace_id, user_id, role)
```

A *namespace* is a user's root or a shared folder. It is the partition key and the unit of ordering, so a shared folder is one journal that many users mount.

**API.**

```
POST /files/commit {namespace, path, parent_rev, blocklist[]} -> 200 {rev, seq} | 409 conflict | 412 need_blocks[]
PUT  /blocks/{sha256}      GET /blocks/{sha256}
GET  /delta?cursor=        -> {entries[], cursor, has_more}
GET  /longpoll?cursor=     -> {changes: true}   (no data, only a signal)
```

**High-level design.**

```
client: watcher -> chunker + hasher -> local database -> sync engine
   -> metadata service (relational, partitioned by namespace) -> journal -> notification service
   -> block service -> object storage
```

**Deep dive 1: upload.** Split in blocks (4 MB is a common choice), hash each, commit the list. The server answers with the blocks it lacks; the client uploads those and commits again. So metadata never points to missing data. Editing 1 MB of a 1 GB file sends 1-2 blocks instead of 256.

Fixed blocks fail for insertions: one byte added at the start shifts every boundary. Content-defined chunking puts boundaries where a rolling hash matches a pattern, so only blocks near the edit change. It costs CPU and gives variable sizes; use it when edits insert data.

**Deep dive 2: dedupe.** Identical blocks are stored once. Global dedupe saves the most, but across accounts it leaks: a client can learn that someone else has a file by offering its hash. Do global dedupe on the server after a full upload, and skip uploads only within an account. Per-user encryption keys rule out global dedupe.

**Deep dive 3: conflicts.** The commit names `parent_rev`. If the head has moved, return 409, and the client saves "report (conflicted copy, Ana)". Never merge binary files silently. Last write wins is data loss.

**Deep dive 4: getting changes.** Devices hold a long poll that says only "something changed", then call `delta` from their cursor. A lost notification is harmless, because the cursor is the truth. Notification servers therefore need no durable state.

**Deep dive 5: client correctness.** The hard engineering is on the device: partial writes, renames seen as delete plus create, case-insensitive file systems, locked files, a crash in the middle. Keep three trees (remote, local, last synced) and derive actions from their differences; test with random operation sequences.

**Bottlenecks and failures.** A folder with 100k members (fan out on read), a client that deletes everything (detect mass deletion, ask, allow rewind of the account), hot namespaces, garbage collection of unreferenced blocks (`infrastructure.md`). Watch: time to sync p95, 409 rate, blocks requested but never uploaded, cursor resets.

**Follow-ups.** Placeholders that download on open, sync between devices on one LAN, selective sync, team-wide permissions, ransomware recovery. Talk: [How we've scaled Dropbox](https://www.youtube.com/watch?v=PE4gwstWhmc).

## Design a Kanban board like Trello

**The hard part.** Several people drag cards at once, some of them offline. The scale of one board is tiny.

**Scope.** Boards with lists of cards; move and edit cards; others see it within a second; offline changes are sent later.

**Data model.** `boards(id, version)`, `lists(id, board_id, position)`, `cards(id, board_id, list_id, position, title, body, field_versions)`, `changes(board_id, seq, actor, op)`. Partition by `board_id`: all work happens within one board.

**Order without renumbering.** Give each card a sortable position *between* its neighbours. Moving a card then writes one row, not the whole list. Two people can choose the same position, so break ties by card ID. Positions grow longer with repeated inserts at one place, so rebalance a list now and then on the server.

**Live updates.** The client sends an operation with an ID. The server applies it in a transaction, takes the next `seq` of the board, stores the change and publishes it to the connections that watch this board. A client that sees a gap in `seq`, or reconnects, asks for the changes after its last number. If the log no longer reaches back, it reloads the board.

**Conflicts.** The [cheat sheet's sketch](https://systemdesign.one/system-design-interview-cheatsheet/) (2022) uses last-write-wins. Apply it per field and in server order: a title edit and a move at the same time should both survive. For the long description, either lock softly ("Ana is editing") or compare versions and offer both texts. Moving a card that was deleted meanwhile is rejected and shown.

**Failures.** Lost connection: keep working from the local copy with an outbox (`mobile-system-design.md`). Reading changes from a lagging replica right after reconnect can miss some, so read them from the primary or wait until the replica has reached the required `seq`.

**Follow-ups.** Automation rules (consumers of the change log), search, permissions per board checked at subscribe time, a board with 10,000 cards (load lists lazily, archive).
