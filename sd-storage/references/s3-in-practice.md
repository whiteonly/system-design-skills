# Using S3 well

Contents: limits, large uploads, multipart code, presigned URLs, upload service design, integrity, consistency, conditional writes, performance, security, compatibility, failure modes, monitoring.

Limits here were read from AWS docs on 2026-12-26 unless marked recalled. They have changed before; recheck. For classes and cost see `tiering-cost-and-backup.md`.

## Limits that shape designs

| Item | Value |
|---|---|
| Largest object | 48.8 TiB (10,000 parts x 5 GiB) |
| Single PUT | 5 GB |
| Parts | 1-10,000, each 5 MiB-5 GiB, last part any size |
| Request rate per partitioned prefix | At least 3,500 writes/s and 11,000 GET/HEAD per second; scales up gradually |
| First-byte latency, Standard | ~100-200 ms quoted for small objects; often lower in practice |
| Consistency | Strong read-after-write for objects and listings |

Older material says 5 TB maximum and 5,500 GETs per prefix. Both were true earlier.

## Uploading large files

A single PUT of a big file has three problems: one dropped connection restarts it, one TCP stream limits the speed, and 5 GB is the ceiling. Multipart upload solves all three. Use it from about 100 MB.

1. `CreateMultipartUpload` returns an `UploadId`.
2. `UploadPart` for each part, in parallel and in any order. Each returns an ETag. A failed part is retried alone; resending the same part number replaces it.
3. `CompleteMultipartUpload` with part numbers and ETags. The object appears atomically at this point.
4. Or `AbortMultipartUpload`. Until one of these happens the parts are stored and billed.

**Part size.** `part >= size / 10,000`. A 5 TiB file needs at least 525 MiB parts; 1 TiB needs 105 MiB. Within that, small parts waste less on retry and large parts cost fewer requests. 8-64 MiB suits most files; use 5-10 MiB for mobile.

**Speed.** 100 GB over one connection at 25 MB/s takes 67 minutes; 16 parallel parts take 4.2 minutes, if the client's uplink allows 400 MB/s. Parallelism does nothing once the uplink is full.

**Completion trap.** `CompleteMultipartUpload` can return HTTP 200 and then an error in the body, since it sends headers early to keep the connection alive. SDKs handle this; hand-written clients must parse the body.

```python
import boto3
from boto3.s3.transfer import TransferConfig
s3 = boto3.client("s3")
s3.upload_file("big.bin", "media", "u/42/big.bin", Config=TransferConfig(
    multipart_threshold=100*2**20, multipart_chunksize=64*2**20, max_concurrency=16))
```

Memory is about `chunksize x concurrency`: here 1 GiB in the worst case for streams. That kills small containers.

## Presigned URLs

Your server signs a request with its credentials; the client sends bytes straight to S3. Your API servers carry no file traffic.

```python
s3.generate_presigned_url("put_object", ExpiresIn=900,
    Params={"Bucket": "uploads", "Key": key, "ContentType": "image/png"})

# POST policy: the way to enforce a size range and a key prefix
s3.generate_presigned_post("uploads", key, ExpiresIn=900,
    Fields={"Content-Type": "image/png"},
    Conditions=[["content-length-range", 1, 20*2**20], {"Content-Type": "image/png"}])

# One URL per part for browser multipart
s3.generate_presigned_url("upload_part", ExpiresIn=3600,
    Params={"Bucket": "uploads", "Key": key, "UploadId": uid, "PartNumber": n})
```

- It is a bearer token. Anyone holding it can use it until expiry, any number of times. Keep it short, and keep URLs out of logs and `Referer`.
- The longest expiry is 7 days with SigV4, and it dies earlier if signed with temporary credentials that expire. "URLs break after an hour in production" is almost always a role session ending.
- A plain presigned PUT doesn't cap size unless the length itself is signed. Prefer POST policy, or check afterwards and delete.
- The client must send exactly the signed headers. A different `Content-Type` gives `SignatureDoesNotMatch`.
- Browser multipart needs CORS to expose `ETag`; without it the script reads null and can't complete.

```json
[{"AllowedOrigins": ["https://app.example.com"], "AllowedMethods": ["PUT", "POST", "GET"],
  "AllowedHeaders": ["*"], "ExposeHeaders": ["ETag"], "MaxAgeSeconds": 3000}]
```

For downloads at scale use CDN signed URLs or cookies, so that caching works. Signed S3 URLs differ per user and defeat it.

## An upload service end to end

```
POST /files {name, size, sha256}  -> check quota; row state=pending; key = tenant/uuid (never the user's filename)
                                  <- upload_id, part size, first batch of part URLs
client PUTs parts to a quarantine bucket; asks for more URLs as needed; resumes via ListParts
POST /files/:id/complete          -> server calls CompleteMultipartUpload
S3 event -> queue -> worker       -> HEAD size, verify checksum, sniff real type, malware scan
worker copies to the clean bucket, row state=ready, notifies the user
reconciler (hourly)               -> pending rows older than 24 h: check S3, repair or expire
```

Why each part exists:
- **UUID keys** avoid collisions, path tricks and leaking names. Serve the display name with `response-content-disposition`.
- **Quarantine** stops anyone linking to malware on your domain before the scan. Serve user content from a separate domain, so uploaded HTML can't reach your cookies.
- **Events are at-least-once and unordered.** Make the worker idempotent on (key, version).
- **The reconciler** covers lost events and clients that vanish. Without it, some files stay "processing" forever.

## Integrity

The ETag equals the MD5 of the content only for non-multipart objects that are plaintext or SSE-S3 encrypted. For multipart it is `md5(md5(part1) || md5(part2) || ...)` followed by `-<parts>`. With SSE-KMS or SSE-C it isn't an MD5 at all.

**Source correction.** One source calls a part's ETag "essentially" an MD5, which holds only under those encryption modes. Treat ETags as opaque version tags and use real checksums.

S3 now computes CRC64NVME when none is supplied, and current SDKs send a checksum by default. CRC64NVME, CRC32 and CRC32C can give a **full-object** checksum for multipart, since CRCs combine. SHA-256 is **composite** only (a hash of part hashes), so record a whole-file SHA-256 yourself if you need content identity.

## Consistency

Strong since December 2020: after a successful PUT or DELETE, later GET, HEAD and LIST calls reflect it. What you still don't get:

- **No multi-object transaction.** Write data objects first, then one manifest or pointer object. Readers start from the pointer.
- **No locking.** Concurrent PUTs to a key: last writer wins, by S3's own ordering.
- **Bucket configuration** (policy, versioning, lifecycle) propagates eventually.
- **Cross-region replicas** lag. **CDNs** serve stale until TTL: use versioned keys such as `app.3f9c.js`.

### Conditional writes

`If-None-Match: *` creates only when the key is absent. `If-Match: <etag>` replaces only when unchanged: compare-and-swap. Both work on PutObject, CopyObject and CompleteMultipartUpload.

| Response | Meaning | Do |
|---|---|---|
| 412 | Someone else won | Re-read, merge, try again |
| 409 | Raced with a concurrent request | Retry; for multipart, start a new upload |
| 404 on If-Match | Object was deleted meanwhile | Decide whether to recreate |

```python
def cas_update(s3, bucket, key, fn, attempts=8):
    import json, random, time
    from botocore.exceptions import ClientError
    for i in range(attempts):
        r = s3.get_object(Bucket=bucket, Key=key)
        new = json.dumps(fn(json.load(r["Body"]))).encode()
        try:
            return s3.put_object(Bucket=bucket, Key=key, Body=new, IfMatch=r["ETag"])
        except ClientError as e:
            if e.response["ResponseMetadata"]["HTTPStatusCode"] not in (409, 412): raise
            time.sleep(random.uniform(0, 0.05 * 2**i))
    raise RuntimeError("contention")
```

After a timeout your own write may have landed, so the retry gets 412 from yourself. Put a writer ID in the body to tell. This is enough for manifests, table commits and leader leases at a few updates a second. For more, use a database.

## Performance and prefixes

A prefix is any leading run of characters; `/` has no special meaning. S3 splits hot key ranges as sustained load shows up, and returns `503 Slow Down` while it does.

- Date-first keys (`2026/12/26/...`) send all writes to one range. Put a high-cardinality part first: `h=7f/2026/12/26/...` or a tenant ID. A small fixed set of hash prefixes is better than a random one, since scaling happens once per prefix.
- Below a few thousand requests a second, don't bother.
- For a launch, ramp up over minutes or ask AWS to pre-partition.
- Large reads: parallel byte ranges of 8-16 MB, about one connection per 85-90 MB/s wanted (recalled).
- Small hot reads: CDN, cache, or S3 Express One Zone (single-digit ms, one zone, different bucket type).
- Retry 503 with jittered exponential backoff, and hedge slow small GETs.
- LIST returns up to 1,000 keys a call. Walking a billion keys is a million sequential calls, so use S3 Inventory or keep your own index.

### Why key names matter

AWS's own [performance tips](https://aws.amazon.com/blogs/aws/amazon-s3-performance-tips-tricks-seattle-hiring-event/) (March 2012) explain the mechanism. S3 keeps a sorted map of `bucket/key`, cut into partitions. A partition splits when it holds too many keys or stays busy. With rising IDs or dates, all new keys land in one partition, while the older ones go cold and their request capacity is wasted. A split under heavy load hurts for a while, which is what you see as 503s.

Two ways to spread keys:

| Trick | Example | Listing afterwards |
|---|---|---|
| Reverse the ID | `2134857/...` becomes `7584312/...` | By one ID only; ranges of IDs are lost |
| Short hash in front | `c/service_log.2026-12-26-23.com.example.host1` | One parallel LIST per hash value: 16 for one hex digit |

After the hash, put the parts you filter by first, broadest on the left (service, hour, reversed domain, host), so that a prefix can select an hour or an hour plus a domain. Each hash digit multiplies the number of LIST calls by 16, so use the fewest that carry the load.

**Source correction.** The post's thresholds are history: it planned on 100 requests/s and 20 million keys per partition, and wanted two or three hash digits. At today's 3,500 writes/s per partitioned prefix, one digit already allows about 56,000 writes/s once S3 has split. Randomising every key has not been needed since the 2018 scaling change (recalled).

## Security

- Leave Block Public Access on, and serve through a CDN with origin access control. Use bucket policy, not ACLs.
- SSE-KMS makes KMS calls that can throttle and cost: turn on **Bucket Keys**.
- Never let users supply the key or bucket. A signing endpoint with an unchecked key exposes everything the role can read.
- Restrict access with a VPC endpoint policy, and use a gateway endpoint so traffic also skips NAT charges.
- Versioning plus Object Lock for anything ransomware could target. Trivago wrote about [recovering images with versioning](https://tech.trivago.com/2018/09/03/efficient-image-recovery-at-scale-using-amazon-s3-versioning/).
- CloudTrail data events for audit; they are billed per event, so scope them.

## S3-compatible stores

"Compatible" covers the core API. Test what you use: conditional writes, multipart copy, lifecycle, event notifications, virtual-host addressing. A frequent break: newer AWS SDKs send CRC checksum trailers that some stores reject. Set `request_checksum_calculation="when_required"` (and the response equivalent), or upgrade the store.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| 403 instead of 404 on a missing key | Caller lacks `s3:ListBucket` | Grant it, or treat both the same |
| `SignatureDoesNotMatch` | Header differs, proxy rewrote the path, wrong region | Compare the canonical request |
| `RequestTimeTooSkewed` | Client clock off by more than 15 min | Fix NTP; sign on the server |
| `EntityTooSmall` on complete | A part under 5 MiB that isn't last | Fix the buffering |
| Bill grows, visible size flat | Incomplete parts, noncurrent versions | Lifecycle rules; Storage Lens |
| 503 bursts at the top of the hour | Batch jobs hit one cold prefix | Spread, jitter, ramp |
| Event-driven job loops forever | Function writes to the bucket that triggers it | Separate buckets or a prefix filter |

## Monitor

CloudWatch request metrics (opt-in): `4xxErrors`, `5xxErrors`, `FirstByteLatency`, `TotalRequestLatency`. Storage Lens for incomplete multipart bytes and noncurrent bytes. `ReplicationLatency` and pending bytes. Your own: upload success rate by size and client, age of the oldest pending upload.
