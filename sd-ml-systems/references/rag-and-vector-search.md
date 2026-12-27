# RAG in depth: pipeline, vector index, GraphRAG, knowledge Q&A

Contents: Is retrieval the right tool · Buy or build · Ingestion by content type · Chunking · What embeddings miss · Query handling · Fixed, multi-step or agentic · How an HNSW index works · Do you need a vector database · GraphRAG: the idea · Building the graph · Communities and summaries · Asking the graph · GraphRAG or plain RAG · Outline: internal knowledge Q&A · Failures

Read first: [llm-applications.md](llm-applications.md) for the short pipeline, stage-by-stage diagnosis and the long-context choice. Index types, memory sizing, filtered search, rank fusion and Elasticsearch settings are in the `sd-search-geo-bigdata` skill, file `references/hybrid-and-vector-search.md`; they aren't repeated here.

The linked articles are secondary explanations, partly behind a paywall. Only their public parts were used.

## Is retrieval the right tool

[How RAG works](https://newsletter.systemdesign.one/p/how-rag-works) (2026) compares three ways to give a model knowledge. Side by side:

| | Retrieval | Fine-tuning | Everything in the prompt |
|---|---|---|---|
| Update a fact | Re-index one document | Train again | Edit the text |
| Show the source | Yes | No | Yes, if marked |
| Different rights per user | Filter | No | Only by building a prompt per user |
| Corpus size | Millions of documents | Not a store | What fits |
| Changes style or format | Weakly | Yes | By example |
| New failure | Wrong passage | Stale or blended facts | Overlooked detail, cost |

They combine: tune for form, retrieve for facts, and give a long-context model the 20 best passages rather than three.

The term comes from a 2020 paper that joined a model's trained weights with an external index which can be swapped without training. That is still the main operational benefit.

**Source corrections**

- The article says that accuracy for some models fell to about 25% when the key passage sat in the middle of 20 documents. As I recall the paper ("Lost in the Middle"), the *fall* was about 20 points, to a little above 50%. Read the paper before quoting either.
- It gives hallucination rates from 1% to over 58%. These come from different kinds of task, so they are not a range for your system. Measure your own.
- It says fine-tuning takes days or weeks. A small adapter can train in hours; data preparation and evaluation take the time. The case against tuning for facts rests on updates, citations and access rights, not on duration.

## Buy or build

[A design walk-through for knowledge Q&A](https://newsletter.systemdesign.one/p/ai-based-knowledge-management-system) (2026) lists reasons to build: regulated data, sources spread over many tools, control of versions, and audit.

**Source correction.** It says that customer records, contracts or medical files can't go into an off-the-shelf tool. That is too strong. Enterprise products offer data processing agreements, regional storage and connectors that respect permissions. Whether one is allowed depends on your contract and counsel. Ask instead:

- Does the connector copy each document's permissions, and how fast does a revoked right take effect?
- Can you see which passages were used, and export the logs?
- Can you tune parsing and ranking when answers are wrong?
- What does it cost at your number of seats, against one or two engineers to run your own?

Build when two or more of the first three are "no" and matter.

## Ingestion by content type

Errors here can't be repaired later. The walk-through lists the special cases; the handling below adds checks.

| Content | Goes wrong when | Do |
|---|---|---|
| Headings, pages | Dropped | Keep section path and page number: citations need them |
| Tables | Flattened into a sentence | Keep as Markdown or HTML, repeat the header in each chunk; large ones go to SQL |
| Code | Whitespace stripped | Split by function or class, keep file path |
| Images, diagrams | Skipped silently | Caption or describe with a vision model; mark the text as generated |
| Scans | No text layer | OCR for clean pages, vision model for poor ones; keep the confidence |
| Exact copies | Fill all top results | Content hash |
| Near copies, versions | Old one retrieved | Fuzzy match, then a version chain with one marked current |
| Headers, footers, menus | Match everything | Remove lines that repeat on most pages |

**OCR takes planning.** The source says several seconds per page. At 3 s, 200,000 pages take 600,000 s, about 167 hours for one worker or 8.3 hours for 20. Run it as a queue with retries, and process the most used documents first.

**Count what you lose.** Per source, report documents found, parsed, empty, and failed. A page that yields 12 characters is a scan or an error. Sample 50 random chunks and read them; this finds more defects than any metric.

## Chunking

| Method | Splits at | Extra cost | Choose for |
|---|---|---|---|
| Fixed size | Every N tokens | None | Uniform text, first baseline |
| Recursive | Paragraph, then sentence, then word | None | General default |
| By structure | Headings, clauses, functions | Parser work | Manuals, contracts, code |
| Semantic | Where neighbouring sentence groups differ most in meaning | Embedding calls for every group | Transcripts and prose without headings |

The [GraphRAG article](https://newsletter.systemdesign.one/p/graph-retrieval-augmented-generation) gives 200-1,000 tokens as typical, and the walk-through suggests 500-800 with 50-100 overlap. Both are starting points. Sweep three sizes on your labelled questions and choose by recall at a fixed number of *tokens* sent to the model, not a fixed number of chunks: ten large chunks usually beat ten small ones on recall, and cost more.

Overlap isn't free. 600-token chunks with 75 overlap store 600 / 525 = 1.14 times the text, and the same sentence can take two places in the results. Merge neighbours after retrieval.

## What embeddings miss

Similar vectors mean "about the same subject", not "the same statement".

| Query | Why vectors fail | Use |
|---|---|---|
| "Drugs that do *not* interact with X" | Negation barely moves the vector | Structured field, or a reranker or model that reads the passages |
| "Error E-4012", order number | Identifiers have little meaning | Lexical or exact match |
| "Customers above 5M revenue" | A comparison, not a similarity | SQL |
| "Latest policy" | Time isn't in the vector | Date filter or sort |
| In-house abbreviations | Unknown to a general model | Glossary expansion, lexical search |

All but "latest policy" come from the [walk-through](https://newsletter.systemdesign.one/p/ai-based-knowledge-management-system). Put 10 test questions of each kind in the evaluation set. An average recall hides all of them.

"I forgot my password" and "I can't sign in" get *close* vectors, not almost identical ones as often claimed. The second can also mean a locked account. That difference is what a reranker is for.

Query and documents need the same embedding model. Changing it means embedding everything again, but this isn't a lifetime commitment: keep the source text, store the model version with each vector, and build the new index beside the old one. Shortlist models on a public benchmark such as MTEB, and decide on your own questions.

## Query handling

| Problem | Example | Fix |
|---|---|---|
| Different words | User: "downtime"; document: "service interruption" | Hybrid search, synonyms, rewriting |
| Several documents needed | "What did the CFO say about the launch?" | Split into sub-questions; retrieve for each |
| Two meanings | "Tell me about Apple" | Use profile or session; if still unclear, ask |
| Vague | "Why is my app slow?" | Rewrite into search terms, keep the original as a second query |
| Follow-up | "And for contractors?" | Make it standalone from the history |

- Rewriting can change the meaning. Search with both versions and fuse the results.
- Log the rewritten query. Many "bad retrieval" reports are bad rewrites.
- **K**: the walk-through suggests 5 to 10 passages to begin with. Treat K as two numbers: fetch 50-100, send as few as answer well. Fewer when scores drop sharply, none when nothing passes the threshold.

## Fixed, multi-step or agentic

| Design | Adds | Extra model calls | Use for |
|---|---|---|---|
| Fixed | Retrieve once, answer | 0 | Direct questions |
| Multi-step | Intent, rewrite, rerank, optional web search | 1-3, known in advance | Mixed traffic; the usual production design |
| Agentic | The model judges results, searches again, picks sources | Open-ended | Hard questions with time to spare |

Route by difficulty: send direct questions through the fixed path, and go agentic when the top score is weak or the question has several parts. Cap rounds and tokens. An agentic path needs source rules more than a fixed one, since the model may open any page; a web result shouldn't override an internal policy.

## How an HNSW index works

[This explanation](https://newsletter.systemdesign.one/p/hnsw-vector-search-explained) (2026) uses a road map: motorways, main roads, streets. In mechanism:

1. **Layers.** Each new vector draws a random top layer, with exponentially falling odds. All vectors are in layer 0. With `M` = 16 and the usual setting, about 1 in 16 reaches each next layer.
2. **Build.** For each vector, search the existing graph for `ef_construction` candidates, then link to up to `M` of them (layer 0 usually allows 2M). The choice prefers links in *different directions*. Linking only to the nearest would create closed groups with no way out.
3. **Search.** Start at the single top entry point. Move greedily to whichever neighbour is closer, drop a layer when none is, and repeat. In layer 0 keep a list of the best `ef_search` candidates, expand the closest unexplored one, and stop when it can't improve the list.

For 100M vectors and M = 16, the expected layers hold 100M, 6.25M, 390,625, 24,414, 1,526, 95 and 6 vectors. So a few steps in the upper layers bring the search near the target, and almost all distance calculations happen in layer 0.

What follows from this:

- **`ef_search` must be at least k.** It is the one knob you can change per query: raise it for important queries, lower it under load.
- **M and `ef_construction` are fixed at build time.** Poor recall that `ef_search` can't cure needs a rebuild.
- The article's sample (50 gives 92% recall at 8 ms, 200 gives 98% at 20 ms) is illustrative. The shape is right: missed results fall from 8% to 2%, a factor of 4, for 2.5 times the latency. Draw this curve for your data.
- **Search jumps around in memory.** When the index no longer fits in RAM, latency rises sharply, not gradually.
- **Deletes** usually leave a marker in the graph, so it wears out. Plan rebuilds.
- **Results can differ between rebuilds**, because layers are random and insert order matters. Compare recall, not lists of ids.

**Metric.** Use the one the embedding model was trained with. For vectors of length 1, cosine, dot product and Euclidean distance give the same order, so choose the fastest (dot product). The advice "Euclidean for images" is a habit, not a rule.

**Source corrections**

- 8-bit vectors save about 75% of the *vector* memory, not of the index. For 100M × 768 dimensions at M = 16: 307 GB of vectors plus 12.8 GB of links is 320 GB. With 8 bits, 77 + 12.8 = 90 GB, a saving of 72%. At M = 64 the links are 51 GB and the saving is 64%.
- The article opens with a Shazam-style search. As I recall, Shazam's published method matches *fingerprints* of spectrogram peaks by exact hash, not embeddings. Exact recording: fingerprint. Humming or "sounds like": embedding.
- It describes approximate search in general as exploring promising clusters. That is the IVF family. HNSW follows links.

## Do you need a vector database

[A vector database guide](https://newsletter.systemdesign.one/p/what-is-a-vector-database) (2026) explains that ordinary indexes jump to exact values, while similarity has no value to jump to, so without a vector index each query scans everything.

**Source correction.** Its numbers overstate the pain. It assumes 0.1 ms per comparison, so 10,000 vectors take 1 s and 10 million take 1,000 s. Comparing two 1,536-dimension vectors in optimised code takes about a microsecond or less. A better estimate is memory read per query:

- 10,000 × 1,536 × 4 bytes = 61 MB: a few milliseconds on one core.
- 10 million: 61 GB. At 100 GB/s of memory bandwidth, about 0.6 s, using the whole machine for one query.

So exact search is fine for small or well-filtered sets, and hopeless for 100 queries per second over 10 million. The conclusion stands; the threshold is roughly a hundred times higher than the example suggests.

**When does Postgres stop being enough?** Sources disagree. The guide says `pgvector` suits fewer than 100,000 vectors, the Q&A walk-through about a million chunks, and the search skill a few million. It isn't a fixed count, since `pgvector` has HNSW indexes too. Check your case:

- Do vectors and links fit in memory beside the rest of the workload? 1M × 1,536 float32 is 6.1 GB, plus links.
- Can the index build run without hurting other tables?
- Do filtered queries still return k good results?
- Does p95 hold at your real query rate?

Move when one of these fails after tuning, not at a count.

**Questions for any engine**, prompted by the same guide: Is a write durable when it is acknowledged? How soon does it appear in search? What happens to a half-written segment after a crash? How long from restart to normal latency, including loading or rebuilding the index? For 100M vectors a rebuild can take hours, so keep a replica or a snapshot, and time the recovery once before launch.

## GraphRAG: the idea

Plain RAG scores each chunk on its own. Two question types suffer:

- **Linked facts**: "Which teams own services that depend on the library with this vulnerability?" The answer is a chain over documents that don't resemble the question or one another.
- **Whole corpus**: "What themes come up in 5,000 incident reports?" No top-10 list contains that.

[GraphRAG](https://newsletter.systemdesign.one/p/graph-retrieval-augmented-generation) (2026) extracts entities and relations with a model, stores them as a graph, and retrieves by following links. The name covers the general approach. Microsoft's implementation of that name adds clusters of entities with a written summary for each.

**Source corrections**

- The article says that plain RAG can't reason across documents. It can when all the needed passages are retrieved: the model joins them. What it lacks is a way to *find* a passage that is related only through another one. Sub-questions or an agentic loop often solve two-step cases without any graph. Try them first.
- It mentions a 12% loss of accuracy when a collection grows from 10,000 to 100,000 pages, without naming the test. The direction is plausible, since more passages compete for the same places. Measure recall as your corpus grows.
- It contrasts "knowledge graph" with "property graph" as facts without and with details. Both RDF and property graphs can store a knowledge graph. RDF uses triples with shared identifiers and suits merging data between organisations, but a plain triple can't carry an attribute on the relation itself. A property graph can, for example `since` or `confidence`, and is the usual choice here. See the `sd-databases` skill, `references/graph.md`.

## Building the graph

```
chunks -> extract (entity, relation, entity, evidence) -> validate against schema
 -> resolve duplicates -> graph store + chunk links -> cluster -> summarise clusters
```

**Schema.** Top-down (define types first) when the domain is known and terms must be consistent. Bottom-up (look at what extraction finds) when it isn't. In practice start with five to ten entity types and about as many relations from your *real questions*, extract from 100 documents, then adjust.

Common schema faults from the article, with a control for each:

| Fault | Control |
|---|---|
| One person as three nodes | Resolution: normalise, block by name, compare context, person decides on doubtful pairs |
| WROTE, AUTHORED and IS_AUTHOR_OF side by side | Closed list of relations; reject others and review the rejects |
| Missing links | Measure extraction recall on hand-labelled documents |
| Attributes as nodes (every email address) | A node only if you start from it or travel through it |
| Built for one question | Test the schema against 20 questions of several kinds |

**Wrong merges are worse than duplicates.** Two people joined into one node give confident false links, and splitting them later is hard. Store the original mentions, so that a merge can be undone.

**Extraction quality multiplies along a path.** If each needed relation was extracted with 80% probability, a three-step chain is complete in 0.8³ = 51% of cases. So keep links to the source chunks, and let text search cover the gaps.

**Every edge stores** source chunk id, document version, extraction model version, confidence and permissions. When a document changes, delete the edges that rest only on it, then extract again. An edge is visible only to someone who may read a source for it, or the graph leaks what the documents protect.

**Cost.** Take 8.6M chunks of 400 tokens. Assume 2,000 input tokens per extraction call with instructions, 300 output tokens, and prices of 0.30 and 1.50 dollars per million:

- Extraction: 17.2B × 0.30/M + 2.58B × 1.50/M = 5,160 + 3,870 = 9,030 dollars.
- Embedding at 0.02 per million: 3.44B tokens = 69 dollars.

That is about 130 times more, before clustering, summaries and repeats for each schema change. Pilot on a part of the corpus.

## Communities and summaries

A community is a group of entities with more links inside than to the outside. Leiden is the usual algorithm. It improves on Louvain, which can produce communities that are badly connected inside. Label propagation is fast and less stable.

A model writes a report for each community. Broad questions are then answered from reports instead of raw text.

- Reports are generated text. An error in one spreads to many answers, so keep links to sources and sample them for review.
- They go stale. Rebuild only the communities whose members changed, and record the date.
- **A report mixes documents with different permissions.** Either build it per access group, or use this only for a corpus that all users may read.

## Asking the graph

| Question | Retrieval |
|---|---|
| About one thing ("What do we know about supplier X?") | Find the entity by text or vector search, take its neighbours and their source chunks |
| Chain ("Who is affected if X fails?") | Traverse named relations with a hop limit |
| Themes, trends | Search the community reports, answer from each, then combine |
| Plain fact | Vector or hybrid search, no graph |

```cypher
// services that depend on $svc, directly or through others, with evidence
MATCH p = (d:Service)-[:DEPENDS_ON*1..3]->(:Service {name: $svc})
WHERE all(r IN relationships(p) WHERE r.confidence >= 0.7)
RETURN DISTINCT d.name, [r IN relationships(p) | r.source_chunk] AS evidence
LIMIT 50
```

- **Limit the expansion.** At 20 links per node, three hops reach up to 20³ = 8,000 nodes. Restrict relation types, hops and result count. Nodes that link to everything ("Company", "Email") need excluding.
- Send the *source text* of the path to the model, not only the triples. Triples lose conditions such as "until 2024" or "except in France".
- If a model writes the query, use a read-only role, a time limit and the closed schema. Prefer tested query templates with parameters for common questions.

## GraphRAG or plain RAG

| Choose a graph when | Stay with hybrid search when |
|---|---|
| Questions follow named relations: ownership, dependency, citation, corporate structure | Most answers sit in one or two passages |
| Users ask about the corpus as a whole | Users ask for policies and procedures |
| Relations are stable, and wrong ones are detectable | Documents change daily |
| Someone will own schema and entity quality | Nobody will |

**First check for a graph that already exists.** Service catalogues, HR systems, code dependency tools and CRMs hold exact relations. Querying them with a tool beats extracting the same facts from prose.

Decide by test: collect 50 real multi-step questions and compare hybrid search plus reranking, the same with sub-questions, and a graph pilot. Count correctness, cost and freshness. Test simple questions as well, because a graph can make those worse.

## Outline: internal knowledge Q&A

Assume 5,000 staff, 2 questions each per working day, 2M documents.

1. **Load.** 10,000 questions a day. If the busiest hour has 20%, that is 2,000 an hour, about 0.6 per second. Query throughput isn't the hard part. Permissions, parsing and trust are.
2. **Size.** About 8.6M chunks; the sum is in [llm-applications.md](llm-applications.md#rag-ingestion). One machine and a replica hold the index.
3. **Freshness.** Change feeds where the source has them, polling elsewhere. State a target for each source, such as policies within 15 minutes and archives daily. Deletions and revoked rights travel in the fast lane.
4. **Permissions.** Store allowed groups with each chunk, filter inside the search, and check again against the source before showing a passage from a sensitive system.
5. **Answer path.** Rewrite, hybrid search, rerank, threshold, generate with citations, check that the citations exist and support the claim.
6. **No answer.** Say so, show the nearest documents, name the owning team. Log it: unanswered questions are the list of missing documentation.
7. **Ownership.** Each source has an owner who receives reports about wrong or old pages. [Uber's assistant](llm-applications.md#two-internal-support-assistants) scores its documents for this reason.
8. **Launch.** One department and its sources first. Expand when correctness on its real questions holds, not when the connectors are finished.

## Failures

| Symptom | Cause | Fix |
|---|---|---|
| Recall fell as the corpus grew | More near matches compete | Metadata filters, reranker, separate indexes by type |
| Top five are one passage | Copies and overlap | Hash, merge neighbours, limit per document |
| Answers with the opposite of the policy | Negation lost, or an exception in the next chunk | Return the parent section, rerank, test negated questions |
| Empty results from one source | Scans without OCR, expired connector login | Per-source counts and alerts |
| Search is good in tests, slow after restart | Index not in memory yet | Warm-up before taking traffic |
| Recall stuck whatever `ef_search` is | Weak graph, wrong metric, or missing query prefix | Check metric and prefix, then rebuild |
| Graph says two people are one | Bad merge | Keep mentions, undo, raise the threshold |
| Graph answer cites a repealed rule | Edges outlive their document | Version on edges, delete with the source |
| User sees a fact from a hidden file | Rights not carried to edges or reports | Permissions on both |
| Agentic search never settles | No limit, no source order | Round cap, ranked sources |
