# Feeds and social graph

Designs: Twitter home timeline and search, Facebook news feed ranking, profile timeline, Instagram-type photo sharing, social graph and shortest path, graph search.

Contents: [Twitter](#design-the-twitter-timeline-and-search) · [News feed](#design-the-facebook-news-feed) · [Profile timeline](#design-the-facebook-timeline) · [Photo sharing](#design-a-photo-sharing-app-like-instagram) · [Social graph](#design-the-data-structures-for-a-social-network) · [Graph search](#design-graph-search)

## Design the Twitter timeline and search

**Scope.** Post (text up to 280 characters, optional media), follow, home timeline (people I follow), user timeline (my own posts), keyword search. Out: ads, direct messages. Quality: home timeline p99 under 200 ms; a post reaches most followers within 5 s; stale by seconds is fine, losing a post is not; the author sees their own post at once.

**Estimates.** 100M active users, 500M posts a day (5,800/s), 250 billion timeline reads a month (96k/s), 10 billion searches a month (3,900/s). Average fan-out 10, so 58k deliveries/s. Text row about 300 B: 150 GB a day. With an average of 10 KB of media per post: 5 TB a day, 150 TB a month.

> Source correction: one source works from 200M daily users and later prints 100M in its summary table. Keep one number through the whole estimate.

**Data model.**

```
posts(post_id PK, author_id, text, media_keys[], reply_to, repost_of, created_at)   -- time-ordered ID
user_timeline: partition author_id, sort post_id desc                               -- index on posts
follows(follower_id, followee_id, since)   PK (follower_id, followee_id)
followers(followee_id, follower_id)        -- same edge stored the other way
home_timeline: per user, capped list of (post_id, author_id, flags)                 -- in memory, rebuildable
counters(post_id, likes, reposts, replies)                                          -- approximate, async
```

Store both edge directions because you ask both questions: "who do I follow?" and "who must receive this?". (On a single database node one table with a second index on `followee_id` does it; the second copy becomes necessary when you partition, since the index no longer lives with the rows.) A repost is a row that points at the original, so edits and deletions need one change. Partition posts by `post_id` for even load, and keep the author index separately; partitioning by author makes celebrity partitions hot.

**API.**

```
POST /v1/posts {text, media_ids[]}  Idempotency-Key      -> 201 {post_id}
GET  /v1/timeline/home?cursor=&limit=50                  -> {items[], next_cursor}
GET  /v1/users/{id}/posts?cursor=
PUT  /v1/follows/{user_id}      DELETE /v1/follows/{user_id}
GET  /v1/search?q=&cursor=
```

**High-level design.**

```
post:  client -> post service -> posts store -> log (PostCreated)
                                                  |-> fan-out workers -> home timeline cache
                                                  |-> search indexer -> index
                                                  |-> notifications, media, counters
read:  client -> timeline service -> cache (IDs) -> merge big accounts -> hydrate posts + users -> rank/filter
```

**Deep dive 1: fan-out.**

| | On write (push) | On read (pull) | Hybrid |
|---|---|---|---|
| Read cost | One list read | One query per followee, then merge | One read plus a few |
| Write cost | One insert per follower | One insert | Bounded |
| Bad case | 50M followers: 50M inserts | Following 5,000 accounts | Threshold tuning |
| Waste | Timelines of absent users | None | Little |

Use the hybrid. Push for accounts under a threshold (start at about 10k-100k followers and tune it on delivery lag). For accounts above it, write only to their own timeline; at read time merge the recent posts of the big accounts that this user follows. A few thousand big accounts mean their recent posts fit in a cache replicated to every timeline node. Do not push to users idle for 30 days; rebuild their list on return from the follow table and author timelines.

Fan-out worker: read followers in pages of a few thousand, group by timeline shard, pipeline the inserts, trim to 800. Make inserts idempotent (sorted set keyed by post ID), since the log redelivers. Split a large job into sub-jobs so one big account does not block the queue behind it.

**Deep dive 2: read path.** The cache holds IDs only. Hydration does a multi-get for posts, authors and counters. Filter blocked, muted, deleted and private content *at read time*, because relations change after fan-out. Page with a cursor on `post_id`, never with offsets: new items at the head would shift the pages.

**Deep dive 3: replies before originals.** Asynchronous fan-out may deliver a reply before its parent. Order by post ID when serving, and fetch missing parents during hydration.

**Deep dive 4: search.** Tokenise, then index `term -> post IDs in reverse time order`. Partition by time first (recent segments in memory, older on disk), then by document hash. A query goes to every shard of the newest partition, and moves back in time only if it has too few results. Index lag of a few seconds is fine. Rank with recency, text match and engagement. (`sd-search-geo-bigdata`)

**Trending** is in `search-crawl-rank.md`.

**Bottlenecks and failures.**

| Failure | Symptom | Response |
|---|---|---|
| Fan-out lag | Posts arrive late | Scale workers; separate queues by account size; alert on oldest message age |
| Timeline cache node lost | Empty or slow feeds for a slice | Replicas; rebuild on demand with a concurrency limit; fall back to pull |
| Hot post | One cache key hammered | Local cache for 1-2 s, coalescing |
| Counter store slow | Slow page | Counters are optional: time out and omit |

**Follow-ups.** Edits (version rows; caches hold IDs, so only the post cache is invalidated). Delete (tombstone, purge caches and index; never wait for timelines to be cleaned). "While you were away" (rank across a longer window). Multi-region (posts replicate asynchronously; each region fans out for its home users). The same product as a front-end question (windowed list, client store, optimistic likes) is in `frontend-design.md`. Public accounts of the real design: [Timelines at scale](https://www.infoq.com/presentations/Twitter-Timeline-Scalability), [150M active users, 300K QPS](http://highscalability.com/blog/2013/7/8/the-architecture-twitter-uses-to-deal-with-150m-active-users.html).

## Design the Facebook news feed

Same storage and fan-out questions. The differences are symmetric friendships with a cap (5,000 friends), many story types, and ranking as the core of the product.

**Scope.** Ranked home feed of friends, groups and pages; near-real-time; no repeats of seen stories.

**Estimates.** 1 billion daily users opening the feed 8 times: 8 billion loads a day, 93k/s, peak 250k/s. If each load considers 1,500 candidates, that is 140M candidate scorings a second on average, so a first pass must be very cheap.

**Data model.** `actions(actor_id, action_id desc, type, object_id, privacy)`, held in memory for recent days and partitioned by actor; `seen(user_id, story_id)` with expiry; features in a feature store.

**API.** `GET /v1/feed?cursor=&session=`. The cursor pins a ranked session, so page two agrees with page one.

**High-level design.** Pull suits this product better than for Twitter, because ranking at read time needs fresh features, and the friend cap bounds the fan-in.

```
feed request -> aggregator -> leaf nodes (recent actions by actor) -> ~1,500 candidates
   -> light ranker (top ~300) -> heavy model -> rules: diversity, integrity, ads -> hydrate -> client
```

**Deep dive: ranking.** The historic teaching model is EdgeRank: the sum over interactions of affinity x weight x time decay. Affinity is how close the viewer is to the actor; weight depends on the action type (a comment counts more than a like); decay falls with age. Today it is a multi-task model: predict the probability of each action, then combine P(like), P(comment), P(share), P(hide) with product-chosen weights. Say out loud what the objective rewards, since optimising for engagement alone promotes outrage and clickbait; add quality and integrity terms and hold-out groups. (`sd-ml-systems`)

**Deep dive: story aggregation.** "Ana and 12 others commented" means grouping by object before ranking.

**Bottlenecks.** Leaf fan-in tail latency (time out at about 100 ms and rank what arrived), feature-store load, ranking compute. **Degrade** to the light ranker or reverse chronology when compute is short. **Follow-ups.** Real-time insertion (show "new posts" rather than reordering under the reader's thumb), privacy checks at read time, experiments on ranking changes (`analytics-and-ops.md`), a chronological option.

**Case: a feed without a big team, Etsy (January 2011).** [The talk](http://www.slideshare.net/danmckinley/etsy-activity-feeds-architecture) shows the middle way between push and pull: build each user's feed offline and cache it.

- *Storage.* An activity is (subject, verb, object), copied once per interested owner to that owner's shard: "Kyle favourited an item" is stored for Kyle, the shop and the item. Follow edges are stored in both directions with an affinity weight.
- *Aggregation*, a background job per user: pick connections; load their recent activities; set flags from the *viewer's* point of view ("features your shop"); score (at that time only age decay); drop copies of the same event; merge into the cached feed; trim the tail.
- *Triggers.* Login, own actions, and a schedule. Rebuilding all your connections when you act was in use too, and the author called it a hack that will not scale.
- *Display.* Group similar stories into rollups, but inside sections of the feed, or one giant "favourites" block swallows the page. Cache shared details separately from viewer-specific wording.
- *Speed.* Render right after aggregation although nobody is waiting, so nearly all views hit a warm cache; let small things such as avatars be minutes old; load below the fold on scroll.

Scale: a peak of about 25 aggregations a second and about a dozen connections per user. With thousands of followees or ranking on fresh features, use the leaf design above.

## Design the Facebook timeline

A profile page: one person's life, by year and month, fast, even for posts from 15 years ago.

**Scope.** View a profile grouped by period, with highlights for old periods; jump to a year; respect per-post privacy. **Estimates.** 2 billion profile views a day: 23k/s, peak 70k/s. 1 billion users x 5,000 lifetime actions x 200 B = 1 PB of rows.

**Data model.** Denormalise: `timeline_units(owner_id, year_month, rank, action_id, type, summary, audience)`, partitioned by owner. The normalised rows remain the source of truth. **API.** `GET /v1/profiles/{id}/timeline?period=2014-06&cursor=`.

**High-level design.** A backfill job joins old normalised tables into units; new actions append through a change stream; a ranking job picks highlights for each closed period; reads take one partition plus a cache of recent months.

**Deep dives.** *Why denormalise*: the normalised version needs many random reads across tables per page, and old data is cold on disk; one sorted range per owner needs only a few reads. Caching alone does not solve it, since most of a lifetime of posts is hardly ever viewed. *Privacy*: store the audience with the unit but evaluate it per viewer, and never cache a rendered page across viewers. *Migration*: dual-write, backfill, compare, then switch reads.

**Bottlenecks.** Backfill load on source databases (throttle it, read replicas), celebrity profiles (cache the public view), drift between source and units (periodic reconcile). **Follow-ups.** Deleting an account or a year; tagging by others; exports.

**Case: Facebook (built in six months, summary of January 2012).** According to [High Scalability's digest](http://highscalability.com/blog/2012/1/23/facebook-timeline-brought-to-you-by-the-power-of-denormaliza.html) of the engineers' own article:

- It reused MySQL, Memcached, Thrift and the existing feed aggregator instead of new storage, because the schedule was short.
- Two caches for two kinds of data. Recent activity changes all the time, so it stays in the database's row cache, extended onto flash. Results over closed periods ("rank all of 2010") hardly change, so they go to Memcached.
- Ranking and grouping (nearby check-ins, for example) run on each database host, and only what will be shown crosses the network.
- Migration was a project of its own: hundreds of MySQL servers to pull from the old systems, flash to speed up the joins, a proxy to run queries in parallel, and a small language for the conversions.
- Interface, backend, migration and load tests advanced in parallel against simulated counterparts.

## Design a photo sharing app like Instagram

**Scope.** Upload photo with caption, follow, feed, like, comment. Extended: stories that vanish after 24 h. Settle the comment model early, since recursion changes the schema: [one course answer](https://interviewready.io/learn/system-design-course/instagram_design/requirements13) limits it to likes on comments and a single level of replies.

**Estimates.** 200M daily users, 50M uploads a day (580/s, peak 1,700/s). Original 2 MB plus four renditions totalling 0.5 MB: 125 TB a day, 46 PB a year before redundancy. Views: 200M x 100 photos = 20 billion a day, 231k/s, x 100 KB = 23 GB/s (185 Gbps) average egress. At a 95% edge hit rate the origin sees 1.2 GB/s.

**Data model.** `photos(photo_id, owner_id, caption, renditions, status, created_at)`, `likes(photo_id, user_id)` with a unique key, `comments(photo_id, comment_id, user_id, text)`, `follows` as above. Media in object storage under unguessable, immutable keys.

**API.**

```
POST /v1/uploads {content_type, size, sha256}   -> {upload_id, presigned_urls[]}
POST /v1/photos  {upload_id, caption}           -> 202 {photo_id, status: processing}
GET  /v1/feed?cursor=      PUT /v1/photos/{id}/like     GET /v1/photos/{id}/comments?cursor=
```

**High-level design.** The client uploads straight to object storage with a presigned URL, so app servers never carry image bytes. Completion triggers a queue; workers strip location metadata, generate renditions, compute a blur placeholder, and scan for policy violations; then the photo becomes visible and fan-out begins (the hybrid model above).

**Posts with several photos or videos.** Separate `posts(post_id, ...)` from `media(media_id, post_id, position, status)`. The client uploads the files in parallel, each with its own signed URL, then sends the *upload IDs*. The server checks that each object exists, belongs to this user and is an allowed type; it never trusts media URLs sent by the client. The post becomes visible when its last file is ready, in one conditional update, so no reader sees half a carousel.

**Deep dives.**

- *Renditions.* Generate the common sizes at upload and rare ones on demand at the edge. Use AVIF or WebP with a JPEG fallback.
- *Likes.* 5 billion a day is 58k/s, and one viral photo can take thousands a second. Store each like as a row for correctness ("did I like it?"), count with sharded counters aggregated asynchronously, and update the client optimistically.
- *Small-file storage.* With billions of small files, a filesystem spends several disk reads on metadata per photo. Facebook's Haystack packs photos in large volumes and keeps the offsets in memory, for about one read per photo ([paper](https://www.usenix.org/legacy/event/osdi10/tech/full_papers/Beaver.pdf)). (`sd-storage`)
- *Stories.* A separate table with a 24-hour TTL, a ring of "authors with unseen stories", and view receipts.

> Source corrections to the [AlgoMaster Instagram lesson](https://algomaster.io/learn/system-design-interviews/design-instagram) (June 2026). (1) 36.5 billion posts a year x 500 B is 18 TB of metadata, not 90 TB. (2) "50 billion feed requests a day" counts *posts seen*; at 10 posts a page it is 5 billion requests, 58k/s. (3) Its feed API pages by number, so new posts shift the pages; use a cursor. (4) It copies caption and URL into every follower's list; keep IDs there, or an edit must find millions of copies. Its useful number: with 20% of uploads being 10 MB videos, video is 200 of 280 TB a day, so clips, not photos, decide the storage bill.

**Bottlenecks.** Processing queue lag at peak (autoscale on oldest message age), hot photos (edge), origin storms after a cache purge (origin shield). **Follow-ups.** Albums, explore page (recommendations, `search-crawl-rank.md`), private accounts with signed URLs, deleting everywhere within a legal deadline. Early designs were small: [Instagram at 14 million users](http://highscalability.com/blog/2011/12/6/instagram-architecture-14-million-users-terabytes-of-photos.html).

## Design the data structures for a social network

The prompt: show the shortest chain of friends between two people, without a graph database.

**Scope.** 100M users, 50 friends each, 1 billion path searches a month (386/s, peak about 1,200/s). Unweighted, undirected. The path may be up to N hops, then "not closely connected".

**Estimates.** 100M x 50 = 5 billion adjacency entries (2.5 billion friendships, each stored twice). At 8 B an ID: 40 GB; about 60-80 GB with overhead. That fits in one large machine's memory, so partitioning is for request rate and availability.

**Data model.** `adjacency(user_id -> sorted array of friend IDs)`, partitioned by a hash of `user_id`. Profiles (name, photo) live in another service; the search touches IDs only.

**API.** `GET /v1/paths?to={user_id}` returns `{path: [id...], degrees}` or `{path: null, reason: "limit"}`.

**High-level design.** API, then a graph service that runs the search, then adjacency servers in memory, with a durable store behind them. A shard map (consistent hashing or a partition table) is cached in the graph service, so locating a user costs no extra call.

**Deep dive: why plain BFS fails.** With branching factor 50, a 5-hop search touches up to 50^5 = 312M, which means the entire network. Search from both ends and meet in the middle: 50^3 + 50^2 = 127,500 entries in the frontiers, 2,400 times less.

```python
def shortest_path(neighbours, src, dst, max_hops=6):
    """neighbours(ids) -> {id: iterable of friend ids}; one batched call per level."""
    if src == dst:
        return [src]
    parents = ({src: None}, {dst: None})
    frontier = [{src}, {dst}]
    for _ in range(max_hops):
        side = 0 if len(frontier[0]) <= len(frontier[1]) else 1      # expand the smaller side
        mine, other = parents[side], parents[1 - side]
        nxt = set()
        for node, friends in neighbours(frontier[side]).items():
            for f in friends:
                if f not in mine:
                    mine[f] = node
                    nxt.add(f)
        meet = next((n for n in nxt if n in other), None)
        if meet is not None:
            return _join(parents, meet)
        if not nxt:
            return None
        frontier[side] = nxt
    return None

def _join(parents, meet):
    left, right = [], []
    n = meet
    while n is not None:
        left.append(n); n = parents[0][n]
    n = parents[1][meet]
    while n is not None:
        right.append(n); n = parents[1][n]
    return left[::-1] + right
```

Every step expands one full level, so the first meeting node gives a shortest path.

**Batching.** Group the frontier by shard and send one request per shard per level. With 100 shards, a 5-hop search costs at most 500 calls in 5 rounds, instead of 127,500 single lookups. At about 2 ms a round that is 10 ms plus processing.

**More optimisations.** Cache the adjacency of people with many friends, who appear in most searches. Cache results for popular pairs for an hour. Partitioning by community or region cuts cross-shard traffic but brings hot spots. Pre-compute distances to a few hundred well-connected landmarks for a quick upper bound. Limit total visited nodes and time, and return "more than N degrees".

> Source corrections: the reference code fetches one friend per remote call, which is the main cost. It advises starting from people with many friends; the useful rule is to expand the *smaller* frontier. It also names GraphQL as a graph query language: GraphQL is an API query language, and graph databases use Cypher, Gremlin or GQL.

**Bottlenecks.** Super-nodes (cap friends, or sample), tail latency across shards, privacy (a hidden friend list must not be revealed through a path; filter edges by viewer). **Follow-ups.** Mutual friends (intersect two sorted lists, O(a + b)); friend suggestions (count two-hop neighbours: 50 x 50 = 2,500 candidates, then a model; order by the number of shared friends *before* the limit, and exclude the user, who is also a friend of their friends); weighted closeness (Dijkstra); blocked users. Real systems: [TAO](https://cs.uwaterloo.ca/~brecht/courses/854-Emerging-2014/readings/data-store/tao-facebook-distributed-datastore-atc-2013.pdf), [Who to Follow](https://web.stanford.edu/~rezab/papers/wtf_overview.pdf).

## Design graph search

"Photos of my friends taken in Paris", "restaurants liked by people from my home town".

**Scope.** Typed query over people, places, photos and their relations; autocomplete; results the viewer may see. **Estimates.** 1 billion users, 100 billion edges; 1 billion queries a day is 11.6k/s; an edge posting at 8 B gives 800 GB per direction before compression.

**Data model.** An inverted index whose terms are *edges*: `friend:123 -> [user IDs]`, `lives-in:paris -> [user IDs]`, `tagged:123 -> [photo IDs]`. Posting lists are sorted by a static rank and held in memory, partitioned by result ID.

**API.** `GET /v1/graph-search?q=` for text with suggestions; internally a structured query such as `and(lives-in:paris, friend:me)`.

**High-level design.** Text goes to a parser (grammar plus entity recognition), which gives candidate structured queries; the user picks one; the aggregator sends it to index shards; results are scored, checked for privacy, and hydrated.

**Deep dives.**

- *Operators.* `AND` and `OR` intersect and merge posting lists. An *apply* step does a two-hop query: compute the inner set (my friends), then use each member as a term in the outer query (photos tagged with any of them). Cap the inner set.
- *Intersection cost.* Start from the shortest list and skip through the longer ones.
- *Privacy.* Check the viewer against each result, and also against the edge that made it match: finding a person through a hidden attribute leaks the attribute.
- *Freshness.* A batch-built base index plus a small real-time layer from the change stream, merged at query time.

**Bottlenecks.** Queries over broad terms (early termination by static rank), per-result permission checks (batch and cache them), ambiguous language (show the interpretations). **Follow-ups.** Ranking for diversity, multi-language grammar, abuse such as scraping by attribute. Facebook described its version in three posts on [infrastructure](https://www.facebook.com/notes/facebook-engineering/under-the-hood-building-out-the-infrastructure-for-graph-search/10151347573598920), [indexing and ranking](https://www.facebook.com/notes/facebook-engineering/under-the-hood-indexing-and-ranking-in-graph-search/10151361720763920) and the [language interface](https://www.facebook.com/notes/facebook-engineering/under-the-hood-the-natural-language-interface-of-graph-search/10151432733048920).

## Design a tagging service

**The hard part.** A few tags hold a large share of all items, while most tags hold a handful.

**Scope.** Add and remove tags on an item, list items with a tag (newest first), suggest tags while typing. As in Jira, Stack Overflow or hashtags.

**Data model.** `tags(id, normalised_name UNIQUE, display_name)` and `item_tags(tag_id, created_at, item_id)` with the primary key in that order for "items with this tag", plus a unique index `(item_id, tag_id)` for "tags of this item", which also makes adding twice harmless. Normalise case and Unicode before the lookup, or "Go" and "go" become two tags. Synonyms point to a main tag.

**Read path.** Ordinary tags: one index range read with a cursor. Very popular tags: cache the newest thousand item IDs, then fetch the items in one batch call. The [cheat sheet's version](https://systemdesign.one/system-design-interview-cheatsheet/) (2022) keeps a separate service that knows which tags are popular; a cache with ordinary eviction finds them by itself.

**Several tags at once** ("java AND spring"). Start from the rarer tag and test the other. When filters multiply, feed a search index instead (`sd-search-geo-bigdata`).

**Partitioning.** By item, tagging is local but a tag page asks every partition. By tag, the page is local but popular tags are hot. Until one database is full, neither is needed. After that keep items as the truth and build the tag view from the change stream.

**Counts and suggestions.** Counts are approximate and updated in batches. Suggestions are the most used tags per prefix, computed ahead.

**Failures.** Cache lost: the popular tags hit the database together, so coalesce the reloads. View behind: a new tag shows on the item at once and on the tag page seconds later; say so in the requirements.
