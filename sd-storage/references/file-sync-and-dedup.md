# File sync, chunking and deduplication

For "design Dropbox / Google Drive / OneDrive", backup tools, artifact stores and anything that sends the same bytes twice.

## Shape of a sync system

```
client: watcher -> chunker/hasher -> local DB (last synced state) <-> sync engine
server: metadata service (files, versions, journal)   block service (chunk by hash -> object storage)
        notification service (tells clients "namespace N changed")
```

Metadata and blocks go by separate paths, as in an object store. A file version is an ordered list of chunk hashes, so a file is a manifest and chunks are immutable and content-addressed.

## Chunking

| | Fixed size (e.g. 4 MB) | Content-defined (CDC) |
|---|---|---|
| Boundary | Every N bytes | Where a rolling hash of the last bytes matches a mask |
| Insert 1 byte at the start | Every later chunk changes | Only the chunk around the edit changes |
| CPU | Hash only | Hash plus boundary scan (GB/s with FastCDC) |
| Fits | Media, append-only, random access | Documents, source, VM images, backups |

Set minimum, average and maximum sizes. The minimum stops tiny chunks; the maximum bounds runs with no boundary, such as zeros.

```python
import hashlib, random
_r = random.Random(1); GEAR = [_r.getrandbits(64) for _ in range(256)]   # must be fixed forever
def cdc(data: bytes, lo=256*1024, avg_bits=20, hi=4*1024*1024):
    mask = ((1 << avg_bits) - 1) << (64 - avg_bits)     # high bits depend on ~64 past bytes
    start = 0
    while start < len(data):
        end, h, cut = min(start + hi, len(data)), 0, None
        for i in range(min(start + lo, end), end):
            h = ((h << 1) + GEAR[data[i]]) & 0xFFFFFFFFFFFFFFFF
            if h & mask == 0: cut = i + 1; break
        cut = cut or end
        yield start, cut, hashlib.sha256(data[start:cut]).hexdigest()
        start = cut
```

It shows the logic; use a native FastCDC library in production. Changing the gear table, mask or limits moves every boundary and resets dedup to zero, so version the parameters.

Chunk size trades three things. Smaller chunks dedup better and re-send less, but multiply metadata and requests. Index memory for 1 PB of unique data at 1 MB chunks and 64 bytes per entry: `1e9 x 64 = 64 GB`; at 8 KB chunks it would be about 7.8 TB. That is why backup systems use a Bloom filter first and locality-based prefetch of index pages (Data Domain, FAST 2008).

Compressed or encrypted files share almost nothing after an edit. Dedup first, then compress, then encrypt.

### Delta sync

rsync works without stored chunks: the receiver sends weak (rolling) and strong hashes of its blocks, and the sender slides a window over its file to find matches at any offset. Best for one-to-one transfer of large, slightly changed files. For many clients, content-addressed chunks win because the server can answer from an index and any device can fetch any chunk.

## Deduplication

Ratio = logical bytes / physical bytes. Typical ground: repeated full backups 10-20x, VM images high, photos and video close to 1x. Measure on a sample before building it.

- **Scope**: per user, per tenant, or global. Global saves more and leaks more.
- **Inline** (before writing) saves IO; **post-process** (later) keeps write latency low and needs landing space.
- **Collisions**: with SHA-256 and 10^12 chunks the chance is about `n^2 / 2^257 = 4e-54`. Hardware corruption is vastly likelier. Don't use MD5 or SHA-1, for which an attacker can craft collisions.

**Security of cross-user dedup.** If the server says "already have it", a client learns that someone else stored that file, and a client knowing only a hash could claim the content. Defences: dedup within an account or tenant, always upload across that line, or demand proof of ownership over random ranges. Convergent encryption (key derived from content) allows dedup of ciphertext, but guessable files can be confirmed by anyone. End-to-end encrypted products usually give up cross-user dedup.

## Upload and commit protocol

1. Client chunks the file and sends the hash list.
2. Server returns the hashes it lacks (within the permitted dedup scope).
3. Client uploads those in parallel, straight to storage; the server verifies each hash against the bytes.
4. Client commits: `commit(path, chunk_list, parent_version, client_op_id)`.
5. Server, in one transaction: checks the parent is current, inserts the version, appends to the namespace **journal**, updates quota.
6. Notify other devices.

The commit is refused if any chunk is missing. `client_op_id` makes a retried commit idempotent.

```sql
files(file_id, ns_id, parent_dir, name, latest_version, deleted)   -- UNIQUE(ns_id, parent_dir, lower(name))
versions(file_id, version, size, chunk_hashes, author_device, created_at)
journal(ns_id, seq, file_id, version, op)                          -- PRIMARY KEY(ns_id, seq)
devices(device_id, user_id, ns_id, cursor)
```

**Cursor sync.** A client asks "changes in namespace N after seq 1041" and gets an ordered, gap-free list. Offline for a month or a second, the code path is the same. `seq` must be assigned in commit order: a plain auto-increment can expose 1043 before 1042 commits, and a reader that advances past the gap loses that change forever. Lock the namespace row, or read only up to the lowest open transaction.

Partition metadata by namespace (user, team folder), so commits stay on one shard. Moves between namespaces then become a cross-shard copy plus delete: make them a resumable workflow.

**Identify files by ID, not path**, so renaming a folder of 100,000 files is one row, not 100,000.

## Notification

Long polling is enough: the client holds a request for about 60 s, the server answers "something changed", and the client then reads the journal. The message carries no data, so losing one is harmless; the next poll catches up. WebSocket or SSE also work (`sd-networking`). Add jitter to reconnects: 10 million clients reconnecting within 10 s of a restart is a million connections a second.

## Conflicts

Two devices edit version 7 offline. The first commit makes version 8. The second carries parent 7 and is refused.

- **Conflicted copy**: keep both, name the second "report (Ana's conflicted copy)". Loses nothing, works on any type, and is the right default for opaque files.
- **Last writer wins**: simple, silently destroys work. Tolerable only with version history.
- **Merge**: needs to know the format. OT or CRDT, a different product (`sd-consistency-transactions`).

Edge cases that decide quality: edit against delete (the edit wins, restore the file), two directory moves that form a cycle (server rejects), names equal except for case on macOS and Windows, names illegal on Windows (`:`, trailing dot), Unicode NFC against NFD, files being written while hashed (compare size and mtime before and after; retry), and files locked by an application.

Never let a client infer mass deletion from an empty or unmounted folder. Ask when a sync would delete more than some share of files.

## Client engine

Keep three trees: **remote** (last seen on the server), **local** (on disk), **synced** (the last state both agreed on). Comparing local and remote with synced tells who changed what; with only two trees, "added there" and "deleted here" look the same.

Write downloads to a temp file, fsync, then rename. File system watchers (inotify, FSEvents, ReadDirectoryChangesW) drop events on overflow, so run a periodic full scan as well. Battery and metered networks need a pause policy. Placeholder files fetched on demand need OS support (Cloud Files API, File Provider).

## Garbage collection of chunks

A chunk may go when no version refers to it.

- **Reference counts** drift with bugs and retries, and become hot rows for common chunks.
- **Mark and sweep** is safer: gather live hashes from manifests, sweep the rest after a grace period.

The classic race: the server tells client A "chunk X exists", GC deletes X, A commits a manifest pointing to it. Fix by refreshing a lease on X whenever it is reported present, never sweeping chunks with recent leases, and rechecking existence inside the commit.

Version history keeps chunks alive; retention (30 days, 180 days) is what frees space.

## Sizing

10 million daily users, 2 edited files a day, 1 MB of new chunks each:

| Quantity | Calculation | Result |
|---|---|---|
| New data | 10M x 2 x 1 MB | 20 TB/day, 7.3 PB/year before dedup |
| Average upload | 20e12 / 86,400 | 231 MB/s (1.9 Gb/s) |
| Commits | 20M / 86,400 | 231/s average; plan ~2,000/s peak |
| Device fetches at 3 devices, 2 others each | 20 TB x 2 | 40 TB/day down |
| Journal rows | 20M/day | 7.3 B/year: partition and trim |

Long-poll connections dominate server count, not commits: 5 million connected at 50,000 per node is 100 nodes.

LAN sync (fetching chunks from a peer on the same network) cuts downloads for teams: hashes make untrusted peers safe to read from, though access still needs a token.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Client re-uploads everything after an update | Chunking parameters changed | Version them; keep reading old manifests |
| Two devices upload and download the same file forever | mtime or line endings changed by an app, or case conflicts | Compare content hash, not mtime |
| File missing on one device | Journal gap skipped | Gap-free sequence; periodic full compare by hash tree |
| "Missing chunk" on download | GC race | Leases, grace, restore from trash |
| Metadata database hot | One huge shared folder | Rate-limit per namespace; batch commits |

## Monitor

Time from commit to visible on another device (p50, p99), sync failures by OS and version, conflict rate, dedup ratio, share of chunk checks that hit, journal lag, GC deletions, clients stuck on an old cursor.

## Further

Tridgell and Mackerras, "The rsync algorithm"; Xia et al., "FastCDC" (ATC 2016); Zhu et al., "Avoiding the Disk Bottleneck in the Data Domain Deduplication File System" (FAST 2008); Harnik et al. on side channels in cloud dedup (2010). Tools worth reading: restic and Borg (CDC repositories), Git packfiles, casync. Dropbox's block layer is linked as [Magic Pocket](https://dropbox.tech/infrastructure/inside-the-magic-pocket).
