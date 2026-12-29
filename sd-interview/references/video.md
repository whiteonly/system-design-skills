# Video and audio streaming

Designs: on-demand streaming (Netflix, YouTube), live sports broadcast (ESPN), live social streaming (Twitch), music streaming (Spotify). Shared base first.

## How streaming works

A video is cut into segments of 2-6 s and encoded at several bitrates (a *ladder*). A manifest lists the variants and segments. The player downloads the manifest, picks a variant by measured throughput and buffer level, and switches at segment boundaries: adaptive bitrate. Everything is plain HTTP objects, so ordinary edge caches serve it.

| Protocol | Role | Typical delay | Notes |
|---|---|---|---|
| RTMP | Ingest from encoder | 1-3 s | Old but universal; no longer used for playback |
| SRT, RIST | Ingest over poor networks | 1-3 s | Retransmission over UDP |
| WebRTC (WHIP for ingest) | Ingest and interactive playback | under 1 s | Costly to scale to millions |
| HLS | Playback | 10-30 s classic | Native on Apple devices; H.264, HEVC, AV1 where decoders exist |
| MPEG-DASH | Playback | 10-30 s classic | Codec-neutral; players run on Media Source Extensions |
| Low-latency HLS or DASH | Playback | 2-6 s | Partial segments, chunked transfer |

CMAF lets HLS and DASH share the same fragmented MP4 files, so you store one set and two manifests. Manifests come in two levels: a *master* list of renditions, which hardly changes, and per rendition a *media* list of segments, which in a live stream changes with each segment. Hence two cache lifetimes: long for segments and master, very short for live media lists.

> Source corrections: DASH is not simply impossible on Apple devices. Safari on macOS and iPadOS runs DASH players through Media Source Extensions, and recent iPhones offer Managed Media Source. HLS remains the safe choice there. HLS is also not limited to H.264 and H.265.

**The transport matters too: congestion control.** Players stall when the download rate falls below the bitrate. Loss-based algorithms such as CUBIC take a few random losses for congestion and slow down; BBR estimates bandwidth and round-trip time and keeps its rate. Only the sender changes, so you can test it with a server setting.

Case: [Spotify's A/B test](https://labs.spotify.com/2018/08/31/smoother-streaming-with-bbr/) (2018), audio fetched as HTTP ranges of about 512 kB. Stutter fell 6-10% and bandwidth rose 5-7% at the median, 10-15% for slow connections; start-up latency did not change. Asia-Pacific gained most (17% less stutter), Europe and North America least (3-5%). When a provider in South America was congested, stutter in Peru rose 400-500% with CUBIC and 30-50% with BBR. Rule: test by region and look at the slowest tenth, not at the average. BBR may take bandwidth from CUBIC flows that share the link; Spotify saw no sign of it in its own traffic, but measure the control group against an untouched CDN as they did.

An example ladder for H.264: 240p 0.4 Mbps, 360p 0.8, 480p 1.4, 720p 2.8, 1080p 5.0; total 10.4 Mbps, or 4.7 GB per hour of source.

## Design an on-demand streaming service (Netflix or YouTube)

**Scope.** Upload, process, play, search, resume. Extended: comments, geo-blocking, recommendations. Quality: start-up under 2 s p95; rebuffering below 0.5% of watch time; an accepted upload is never lost; playback availability 99.99%.

First question: *professional catalogue or user uploads?* It changes the design.

| | Netflix type | YouTube type |
|---|---|---|
| Catalogue | Tens of thousands of titles | Billions, long tail |
| Ingest | Few, scheduled, high quality | Hundreds of hours a minute, any format |
| Encoding | Spend heavily per title | Cheap first pass, better codecs for popular ones |
| Edge | Pre-position files overnight | Cache on demand |
| Policy | Licences by country, DRM | Moderation, copyright matching |

**Estimates.** 200M daily users x 1 h at 5 Mbps: 8.3M concurrent on average, 25M at peak, 125 Tbps of peak egress, 450 PB a day. Upload side for a YouTube type at 500 hours a minute: 720,000 hours a day x 4.7 GB = 3.4 PB a day of renditions. Encoding at an assumed 10 core-hours per content hour: 7.2M core-hours a day, 300,000 cores busy all day. So encoding is a compute-scheduling problem, and delivery is a network problem.

**Data model.**

```
videos(video_id PK, owner_id, title, status, duration, regions_allowed, created_at)
renditions(video_id, codec, height, bitrate, manifest_key)
playback_position(user_id, video_id, seconds, device, updated_at)      -- last write wins
views -> event log -> aggregates;   comments partitioned by video_id
```

**API.**

```
POST /v1/uploads                       -> resumable session, part URLs
POST /v1/uploads/{id}/complete         -> 202 {video_id}
GET  /v1/videos/{id}/playback          -> {manifest_url (signed), licence_url, resume_at}
PUT  /v1/videos/{id}/position {seconds}
GET  /v1/search?q=&cursor=
```

For large files the upload needs arithmetic. The [YouTube article](https://newsletter.systemdesign.one/p/youtube-system-design) (2026) sets a limit of 256 GB. S3-type multipart uploads allow at most 10,000 parts, so parts must be at least 256 GB / 10,000 = 25.6 MB; use 32 or 64 MB. Each part has its own signed URL, handed out in batches because they expire, and the client stores which parts are done so that it can resume after a restart.

The player pulls segments from the edge. No API "streams" bytes with an offset; the player seeks by choosing a segment.

**High-level design.**

```
upload:  client -> presigned multipart -> object store (source) -> event -> workflow engine
           split -> encode segments in parallel -> check -> package + encrypt -> publish metadata -> warm edge
play:    client -> playback service (rights, region, session) -> signed manifest -> edge caches -> origin shield -> object store
events:  player -> log -> quality metrics, view counts, recommendations
```

**Deep dive 1: the processing pipeline.** Split at keyframes into chunks of a few seconds to a minute, and encode each chunk and rung as one job. A 2-hour film in 1-minute chunks with 5 rungs is 600 jobs; with 600 workers it takes about as long as the slowest job. Rules that make it reliable:

- Jobs are idempotent: output key = hash of (source, chunk, settings). A retry overwrites the same object.
- A workflow engine tracks the graph, retries, and holds the manifest back until every required rung exists. Publish 360p early so the video is watchable, then add rungs.
- Separate queues for short, premium and re-encode work. Use spot capacity, since a lost chunk costs a minute.
- Stitching needs closed groups of pictures and aligned keyframes, or adaptive switching glitches.

Content checks run in parallel: hash and fingerprint matching for copyright, classifiers for policy, human review for the uncertain band.

> Source correction: cutting on scene boundaries does not mainly prevent interruptions. The gain is compression: each shot gets settings that fit its complexity. Interruptions are governed by buffer, segment length and network. Also, HDFS is a batch file system, not a good origin for user playback; use object storage.

**Deep dive 2: codecs and cost.** HEVC, VP9 and AV1 save roughly 30-50% of bits against H.264 at much higher encoding cost. Encode in the better codec only where views x bytes saved is worth more than the compute. Views follow a steep power law, so that is a small share of titles.

**Deep dive 3: edge delivery.** With a fixed catalogue, predict tomorrow's demand by region and fill caches at night, when the boxes are idle (around 4 a.m. in [one description](https://interviewready.io/learn/system-design-course/netflix_movie_onboarding/video_processing), which credits them with about 90% of Netflix traffic; undated). Netflix's Open Connect places appliances inside access networks, and CloudFront offers embedded points of presence there too ([When you press Play](http://highscalability.com/blog/2017/12/11/netflix-what-happens-when-you-press-play.html)). For a long tail, use tiered caches: edge, regional, shield, origin. Evict by frequency and size, not plain LRU, because one-hit videos flush useful ones. Steer clients with several candidate hosts in the manifest, so the player can switch by itself mid-film. (`sd-traffic-management`, `sd-networking`)

**Deep dive 4: start-up time.** DNS + TLS + playback call + manifest + first segments. Prefetch the manifest and first segment for likely next titles; start at a modest rung; use short first segments.

**Rights.** Check region from the network address with a licence table at playback time (accept VPN leakage and block known exits). DRM: common encryption with Widevine, PlayReady and FairPlay; licences are short-lived and tied to the device. Signed URLs stop hotlinking but not copying.

**Resume.** Write position every 10-30 s and at pause: 25M streams / 15 s = 1.7M writes/s at peak, so buffer in memory and coalesce to the last value. Losing 30 s of position is harmless.

> Source correction: the [YouTube article](https://newsletter.systemdesign.one/p/youtube-system-design) says that progress updates alone make millions of writes a second, for 1M uploads a day and 100 views per upload. That is 100M views a day; at an assumed 10 minutes each, 700,000 play at once, and one update per 10 s is 70,000/s. Millions are right only at the scale used here. Derive this number, do not quote it. Its idea of answering without waiting for the write is fine, as the position is a last-write-wins value.

**View counts.** Count from events with fraud filtering; show approximate numbers fast and exact numbers later. Creator payment uses the audited batch figure.

**Bottlenecks and failures.** Launch spike (pre-position), origin overload on a cold cache (shield and coalescing), playback service down (keep it small and multi-region; long-lived sessions continue), a bad encode (automatic quality check, roll back the manifest). Watch: start-up time, rebuffer ratio, average bitrate, error rate by device and network.

**Follow-ups.** Downloads (renewable offline licences), subtitles and audio tracks as separate streams, thumbnails for scrubbing (sprite sheets), comments, recommendations (`search-crawl-rank.md`), account-sharing limits. Also [YouTube architecture](http://highscalability.com/youtube-architecture) and [Scalability at YouTube 2012](https://www.youtube.com/watch?v=G-lGCC4KKok).

## Design a live broadcast like ESPN

One source, millions of viewers, everybody starting within minutes of kick-off.

**Scope.** Few high-value channels, 10M concurrent viewers, pause and rewind, ads, scores alongside. Quality: 99.99% during the event, delay from the pitch under 15 s (social media spoils the goal otherwise), no single point of failure.

**Estimates.** 10M viewers x 5 Mbps = 50 Tbps. With 4-s segments: 2.5M segment requests/s plus, for classic HLS, 2.5M manifest requests/s, all at the edge. Storage is trivial: a 3-hour event x 4.7 GB = 14 GB.

**Data model.** `events(event_id, start, rights, status)`, `streams(event_id, path A/B, manifest)`, `ad_breaks(event_id, time, duration)`; scores as `match_state(event_id, version, json)`. **API.** `GET /v1/events/{id}/playback`; scores over server-sent events or short-TTL polling at the edge.

**High-level design.**

```
venue -> encoder A -> network 1 -> region 1: transcode -> package -> origin 1 \
      -> encoder B -> network 2 -> region 2: transcode -> package -> origin 2  -> multiple CDNs -> players
```

At the size of the [live streaming article](https://newsletter.systemdesign.one/p/live-streaming-system-design) (2026), 50M viewers x 5 Mbps = 250 Tbps. With 2-s segments that is 25M segment requests/s and as many manifest requests, five to ten times the design here, so capacity is a matter of contracts with several CDNs made months before.

**Deep dives.**

- *From venue to cloud.* A dedicated line (AWS Direct Connect, Azure ExpressRoute) gives steady bandwidth, and on it RTMP over TCP is acceptable. Over the open internet prefer SRT: it resends lost packets only within a delay you set, then gives up on them, where TCP would hold back everything behind the lost packet. Classic RTMP carries H.264; H.265 needs newer extensions on both ends. WebSocket has no media timing or loss handling, so keep it for chat ([same article](https://newsletter.systemdesign.one/p/live-streaming-system-design)).
- *Partial failure.* If the 1080p encoder dies, keep publishing 720p and below, and let players step down. Whatever coordinates the pipeline must treat each rendition as its own unit. Take the dead rendition out of the master list for new viewers, and keep the segment numbers aligned so it can return.
- *Two full paths.* Hot-hot from the camera on, with synchronised timecodes so segments from A and B are interchangeable. The packager or player switches path if one stalls.
- *Thundering herd on each segment.* All players want segment N in the same second. Edge caches must coalesce requests, with a shield above them. Cache the live manifest for about half a segment, segments for long. Do not cache "404 for a segment that is not ready" for more than a second.
- *Delay budget.* Capture and encode 2 s, transcode 2 s, segment 4 s, edge 1 s, player buffer 2-3 segments (8-12 s): 17-21 s. To get under 15 s, cut segments to 2 s (the article reports that Netflix does this for live events) or use partial segments. Each cut reduces the buffer and raises rebuffering.
- *Joining spike.* Millions authenticate in five minutes: 10M / 300 s = 33k/s. Pre-issue tokens, open a lobby early, pre-scale (autoscaling is too slow), and prepare a degraded mode that skips entitlement checks and settles later.
- *Ads.* Server-side insertion stitches ads into each viewer's manifest, which makes manifests personal and hard to cache; keep the segments shared. Replacing the billboards *inside* the picture needs a separate rendition per audience group, so use few groups; colour keying is cheap but fails on shirts and skin of the same colour, which is why object segmentation is used ([options compared](https://interviewready.io/learn/system-design-course/netflix_movie_onboarding/video_processing)).
- *Transcode workers.* Send references through the queue and keep the video in storage; a worker writes its output, then publishes "done" ([course outline](https://interviewready.io/learn/system-design-course/live_streaming_system/live_streaming_requirement_breakdown)).
- *Scores.* 10M users polling every 5 s is 2M/s: a tiny JSON with a 2-s edge TTL reduces the origin to a few requests per edge site.

> Source correction: that outline picks RTMP because TCP "loses no data". TCP does resend, but a live encoder cannot wait: when the uplink is too slow it drops frames or falls behind. Reliability comes from two paths, spare uplink capacity, or SRT with a fixed delay budget.

**Bottlenecks.** Edge capacity contracts in one country, a single upstream network. Have a runbook with bitrate caps to shed load: dropping the top rung from 5 to 3 Mbps saves 40%. **Follow-ups.** Rewind (longer manifest window), instant replay clips, multi-camera, blackout regions. See [ESPN at 100,000 a second](http://highscalability.com/blog/2013/11/4/espns-architecture-at-scale-operating-at-100000-duh-nuh-nuhs.html).

## Design a live social streaming app like Twitch

Many sources, most with few viewers, and chat matters as much as video.

**Scope.** Anyone can go live; discovery; chat; follows and alerts; recordings. Quality: 2-5 s delay so that streamers can answer chat.

**Estimates.** 100,000 concurrent streams, 5M concurrent viewers. Ingest: 100k x 6 Mbps = 600 Gbps. Egress: 5M x 4 Mbps = 20 Tbps. Transcoding every stream to a full ladder at an assumed 4 cores per stream is 400,000 cores, while most streams have under 5 viewers. Recording 100k x 6 Mbps is 6.5 PB a day if all are kept.

**Data model.** `channels(channel_id, stream_key_hash, title, category)`, `sessions(session_id, channel_id, started_at, ingest_node, state)`, `follows`, `chat(channel_id, msg_id, ...)` with short retention. **API.** RTMP or WHIP ingest with a stream key; `GET /v1/channels/{id}/playback`; WebSocket chat.

**High-level design.** The streamer connects to the nearest ingest point; it authenticates the key, and routes to a transcoding cluster over a private backbone; packaged segments flow to origin, then edges. A control service holds the mapping from channel to origin. Chat is a separate system.

**Deep dives.**

- *Pay for transcoding only where it matters.* Pass through the source rendition for small channels; start the ladder when viewers pass a threshold or the partner tier demands it. Hardware encoders cut cost.
- *Delivery by popularity.* For 5 viewers, serve from a regional origin; for 100k, replicate to all edges. Pull-based caching does this naturally if the first request can find the origin.
- *Chat fan-out.* 100k viewers and 50 messages/s is 5M deliveries/s for one channel. Split the channel over many connection servers; each subscribes once to the channel and fans out locally. Beyond what a person can read (about 10-20 lines/s), sample per viewer. Slow mode and moderation run before the fan-out.
- *Ingest drop.* Hold the session for 30-60 s so a reconnect continues the same stream instead of ending it.
- *Go-live alerts.* A streamer with 5M followers triggers a notification burst; see `messaging-and-email.md`.
- *Viewer counts.* Count heartbeats per edge, sum every 10 s; use HyperLogLog for unique viewers.

**Bottlenecks and failures.** Ingest region loss (client retries the next nearest), a raid that moves 100k viewers to a small channel in seconds (coalescing and a pre-warm on the raid event), chat floods. **Follow-ups.** Clips (reference segment ranges, copy on save), subscriptions and gifts (`commerce-and-money.md`), co-streaming over WebRTC, muted copyrighted audio. For very large single streams: [Facebook Live to 800,000 viewers](http://highscalability.com/blog/2016/6/27/how-facebook-live-streams-to-800000-simultaneous-viewers.html), [Justin.tv](http://highscalability.com/blog/2010/3/16/justintvs-live-video-broadcasting-architecture.html).

## Design a music streaming service like Spotify

Like on-demand video with small files. Delivery gets easy, and the catalogue, playlists, offline use and honest play counts carry the interview.

**Scope.** Search and play songs, playlists, artist uploads, offline downloads. Quality: sound within 200-300 ms of the tap, no gap between tracks, almost no stalls.

**Estimates.** The [article](https://newsletter.systemdesign.one/p/spotify-system-design) (2025) takes a small service: 500,000 users, 30M songs of about 3 MB. 90 TB of audio, 3 GB of song metadata, 0.5 GB of user data. At 12 songs a day each: 6M plays a day, 70/s, about 21 TB a day, 2 Gbps on average. So metadata fits on one SQL server, and storage and egress are the bill.

> Source correction: 90 TB is one file per song, but the same article offers 64, 128 and 320 kbps. For 3.5 minutes those are 1.7, 3.4 and 8.4 MB, 13.4 MB together: 400 TB per codec, 800 TB if every song exists in both Ogg and AAC. Copies in other regions come on top.

**At the size of a world leader.** The [AlgoMaster lesson](https://algomaster.io/learn/system-design-interviews/design-spotify) (June 2026) assumes 200M daily users, 1 billion plays a day and 100M songs. That is 11.6k play starts/s (35k at 3x), and at 4 minutes and 160 kbps 4.8 MB a play: about 5 PB a day, about 440 Gbps on average. At the $0.05-0.09 per GB it quotes, 5 PB costs $250,000-450,000 *a day*, so the edge contract is the business case. About 2.8M people listen at any moment. The API side stays small.

> Source corrections: its 1 PB for the catalogue counts 10 MB a song. The four bitrates that it lists add up to 640 kbps, which for 4 minutes is 19 MB: 1.9 PB. And it combines "1% of songs make 90% of plays" with an edge hit rate of 80-90%. Even at 90% the origin still sends 500 TB a day, 46 Gbps, so size the origin for the long tail.

**Data model.** `tracks(track_id, title, album_id, duration, rights_by_country)`, `files(track_id, codec, bitrate, object_key)`, `playlists(playlist_id, owner_id, version)`, `playlist_items(playlist_id, position_key, track_id)`, `plays` as an event log. Use a position key that allows inserting between two others, so that moving one song rewrites one row. The lesson above shows what happens otherwise: with `PRIMARY KEY (playlist_id, position)` and whole-number positions in Cassandra, adding a song at the top of a 5,000-song playlist rewrites 5,000 rows, and two people adding at the same position silently overwrite each other, because an insert there is an upsert. Key the row by a unique item ID and sort by the position key. Its history table has the same flaw: `(user_id, listened_at)` loses one of two plays with an equal timestamp, so add the `play_id`.

**API.** `GET /v1/tracks/{id}/playback` returns signed URLs and bitrates; `POST /v1/plays {play_id, track_id, ms_played}`; playlist edits with `If-Match: version`.

**High-level design.** The app gets metadata and a short-lived signed URL from the API, then reads audio from the edge cache, never through the API servers. Artists upload to object storage; a worker checks, normalises loudness, encodes every bitrate, and publishes the track when all files exist.

**Deep dives.**

- *Two ways to deliver.* Whole files read with HTTP range requests, or segments with a manifest (HLS or DASH). Ranges are simpler and cache well; Spotify's own test at the top of this file fetched ranges of about 512 kB. With whole files you change bitrate at the next range or track. Segments pay off with DRM or when one player must also play video.
- *Fast start and no gap.* The next song is usually known. Fetch its first seconds while the current one plays, and hold recent songs in an encrypted cache on the device. A repeated song then costs no network at all.
- *Signed URLs and the cache.* If the signature is part of the edge cache key, each listener gets a private copy and the hit rate drops to nothing. Let the edge check the signature, then drop it from the key. A signed URL is also not bound to a person: whoever has it can use it until it expires.
- *Popularity.* A few songs make most plays, and tens of millions are hardly played. Edge caches serve the first group; the long tail comes from the origin, so keep only one or two bitrates of rarely played songs and encode the rest on demand.
- *Play counts are money.* Royalties follow them. The client sends events with a `play_id`, also later after offline use. Deduplicate, apply the rule for what counts as a play, filter bots, and pay from the batch result, not from the live counter. The common rule is 30 seconds *played*, so add up the listened ranges; start and end times alone would count a skip to the end. In the usual pool model a month's revenue is divided by share of plays, so a fake play takes money from every other artist. Hence the fraud signals: one track in a loop, one artist only with no browsing, two distant places within minutes, emulators.
- *Offline.* Encrypted files plus a licence that must be renewed, for example each month. Limit devices per account.
- *Rights.* A track may be allowed in one country only. Check at playback, and show greyed-out entries in playlists instead of removing them.

**Bottlenecks and failures.** State the order of sacrifice: recommendations fall back to a chart, search to recent items, playlists to read-only, and playback goes last. An album release (one album, everybody, one minute: warm the edges and coalesce), the metadata database (cache; the app keeps playing what it has), an object store region (second copy). Watch: time to first sound, stalls per hour, edge hit ratio by bytes. **Follow-ups.** Shared playlists edited together, recommendations (`search-crawl-rank.md`), playing on another device (one session with one active device), podcasts, lyrics in time with the music.
