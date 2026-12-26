# Worked outlines for the 27 design questions

The source repo lists the questions without answers. These outlines are original and show one defensible design each, not the only one. Numbers marked "assume" are placeholders to replace with the interviewer's.

How to use: clarify, frame, give a baseline, then go deep where the difficulty lies. Each outline names that point as **Crux**. General interview method is in `sd-interview`.

Index: 1 Story difficulty · 2 Card fraud · 3 Replacement items · 4 Who to follow · 5 Related searches · 6 Image search · 7 Trending hashtags · 8 Ranking answers · 9 Rental search · 10 Text completion · 11 Duplicate questions · 12 Pool matching · 13 Fake schools · 14 Trigger word · 15 Stopped watching · 16 Birthdays · 17 Language identification · 18 House prices · 19 Next app · 20 Nicknames · 21 Faster purchase · 22 Hotel chatbot · 23 Document QA · 24 Jaguar · 25 Portfolio swap · 26 Shapes · 27 CIFAR in or out

## 1. Story difficulty for language learners

- **Clarify**: difficulty for whom? It depends on the learner's level and first language.
- **Frame**: two models. Text difficulty on a scale such as CEFR A1-C2, and P(learner understands story). Recommend stories with predicted comprehension around 80-90%, slightly harder over time.
- **Data**: graded readers and expert ratings to start; then quiz results, word look-ups, reading speed, abandonment. Use pairwise "which is harder?" ratings, which are more consistent than absolute ones.
- **Baseline**: sentence length plus word-frequency bands. Then features: share of words the learner hasn't met, grammar patterns, cognates; or a fine-tuned encoder. Item response theory puts learner ability and story difficulty on one scale: P = σ(ability − difficulty).
- **Editing difficulty**: an LLM rewrites with constraints (allowed vocabulary list, maximum sentence length, keep the plot). Verify with the difficulty model, a vocabulary check and a meaning check; loop until inside the band, then human review before publishing.
- **Evaluate**: rank correlation with experts; online, learning gain on delayed tests, not only completion.
- **Crux**: selection bias. Advanced learners read hard stories, so raw quiz scores make hard stories look easy. The joint ability-difficulty model corrects this.

## 2. Credit-card fraud from labelled purchases

- **Clarify**: at authorisation time (under about 100 ms) or after? Who bears the loss? How were labels made?
- **Frame**: calibrated P(fraud), then allow, challenge, review or decline by expected cost.
- **Data**: time split with a gap for chargeback delay, grouped by card. Declined purchases have no true label.
- **Model**: rules and logistic regression, then boosted trees with velocity, novelty and mismatch features from a streaming store.
- **Evaluate**: PR-AUC, money saved at a fixed false-decline rate, by amount band.
- **Crux**: rare positives and late, censored labels. Full treatment with cost arithmetic in [fraud](fraud-and-moderation.md).

## 3. Replacement for an unavailable item

- **Clarify**: is the item out of stock or discontinued? Shown on the product page, or chosen automatically in a grocery order?
- **Frame**: rank available items by P(accepted as a substitute | original item, user).
- **Data**: purchases right after viewing an out-of-stock page, accepted and refused substitutions, items viewed together. Note that *bought together* means complement, not substitute: a phone case doesn't replace a phone.
- **Candidates**: same category with hard constraints (size, compatibility, allergens), image and text embeddings, co-view graph.
- **Rank**: attribute match, price difference, brand loyalty, rating, delivery date.
- **Evaluate**: acceptance rate, returns, revenue kept. Offline, hide an in-stock item and predict the user's next choice.
- **Crux**: substitute against complement, and live stock. Check availability at request time, and avoid sending all demand to one item.

## 4. Who to follow

- **Frame**: P(follow and later engage), not follow alone.
- **Candidates**: friends of friends, accounts followed by similar users, contacts with consent, topic and location, popular accounts.
- **Rank**: mutual count, interaction strength, topic similarity, reciprocity, account quality. Boosted trees, then graph or two-tower embeddings.
- **New user**: a short interest picker, region and referrer, a diverse starter set, then update within the session after each follow.
- **Limits of data-driven approach**: popular accounts get more popular, echo chambers, new voices lack data, spam rings game graph signals, and it can expose private ties (a therapist's clients suggested to each other). Counter with exploration, caps, exclusion rules, opt-out.
- **Sizing**: 2-hop expansion can reach hundreds of thousands of nodes; sample neighbours or precompute daily, and add recent follows online.
- **Evaluate**: follows kept after 30 days, engagement created; cluster-randomise since a follow affects two people.
- **Crux**: the optimised signal and network effects.

## 5. Related searches

- **Frame**: for query q, a short, varied list of queries likely to help the user continue.
- **Sources**: queries that follow q in the same session; queries leading to clicks on the same pages (random walk over the query-click graph); embedding neighbours; LLM proposals checked against the real query log.
- **Rank**: P(click and then success), penalise near-duplicates of q, enforce variety.
- **Serve**: precompute for head queries into a key-value store; nearest neighbour for the tail; cache; refresh hourly for news.
- **Safety**: need a minimum number of distinct users before showing any query, since rare queries can hold personal data. Block defamatory or sensitive associations.
- **Evaluate**: clicks that end in success, reformulation rate, human ratings.
- **Cold case**: some users have no query at all. At Indeed a quarter of searches gave only a location ([2016](http://engineering.indeedblog.com/blog/2016/04/building-a-large-scale-machine-learning-pipeline-for-job-recommendations/)); there, suggest first queries from place and history.
- **Crux**: refinement against mere paraphrase, and privacy of the log.

## 6. Images for a text query

- **Offline**: crawl or upload → safety check → deduplicate by perceptual hash → image embedding from a text-image model, plus captions, page text, OCR and tags → vector and lexical indexes.
- **Online**: encode the query, search both, fuse, rerank the top few hundred with quality, freshness, click and page signals, diversify.
- **Training**: start with a pretrained contrastive model; fine-tune with clicked pairs, correcting position bias.
- **Sizing**: 1B images × 512 dimensions × 4 bytes = 2 TB; 64-byte product quantisation = 64 GB plus ids. Shard and rerank with full vectors. Feasible in practice: eBay reported 200 neighbours from 1.7B listings in 12 ms at p95 ([2023](https://tech.ebayinc.com/engineering/ebays-blazingly-fast-billion-scale-vector-similarity-engine/)).
- **"More like this" button**: reuse the image vector as the query. It serves people who can't put a style into words, the reason Flickr gave for its version ([2017](https://code.flickr.net/2017/03/07/introducing-similarity-search-at-flickr/)).
- **Evaluate**: graded relevance NDCG by head and tail; online success and long clicks.
- **Crux**: words such as names and attributes are weak in embeddings, so keep the lexical side; also composition ("red cube on blue ball").

## 7. Trending hashtags

- **Clarify**: window, region, personal or global?
- **Frame**: trending means *unusual growth*, not volume. Otherwise the same daily tags always win.
- **Baseline and method**: streaming counts per tag, region and 5-minute bucket; expected rate from history (same hour, same weekday); score = (observed − expected) / √(expected + c). A count of 400 against 100 expected scores 300/√100 = 30 (with c near 0); 10,100 against 10,000 scores 1.
- **Scale**: count-min sketch and heavy hitters per partition, merge top candidates; count distinct users, not posts.
- **Clean**: bot discount, coordinated bursts, merge variants (#WorldCup, #worldcup26), policy filter, human check for promoted spots.
- **Learning part**: predict whether growth lasts; personalise by interest.
- **Evaluate**: precision by editors, lead time against news, click and hide rate.
- **Crux**: baseline choice and resistance to manipulation. Much of this isn't ML, and saying so is a good sign.

## 8. Ranking answers to a question

- **Frame**: score answer quality for the question; pairwise or listwise within question.
- **Labels**: votes adjusted for exposure time and position, expert grades on a sample, writer credentials, edits, reports.
- **Features**: relevance between question and answer (cross-encoder), author's record in topic, structure, sources, vote rate as a lower confidence bound (Wilson) so 5 of 5 doesn't beat 480 of 500, freshness.
- **Compute**: features and score per answer are computed on write and on vote events, not per view. Cost per view is a sort of tens of stored scores. If 1M answers change a day at 20 ms GPU each: 20,000 s, about 5.6 GPU-hours. Personalisation adds a light step per request.
- **Evaluate**: NDCG on expert grades, reading time, reports.
- **Crux**: position feedback buries late good answers, so give new answers test exposure. Also guard against polished machine-written nonsense.

## 9. Top ten rental listings

- **Frame**: rank available listings by P(booking completed) with quality limits. A booking needs guest and host to agree.
- **Pipeline**: geo and date filter (hard constraints) → a few hundred candidates → ranker → diversity by price and area → 10.
- **Features**: price against comparable listings, location against the search area, review quality smoothed, photos, host acceptance, trip fit, listing embeddings from sessions.
- **Labels**: booked 1, contacted some, clicked little, seen 0; cancellations and bad reviews negative.
- **Model**: boosted trees with LambdaMART, later neural.
- **New listings**: estimate from similar homes nearby, plus an exposure allowance.
- **Evaluate**: NDCG on booking; A/B with care, because one guest's booking removes stock for the other arm.
- **Crux**: two-sided market, scarce inventory, and fairness (host rejection by guest group must be watched).

## 10. Text completion on a phone

- **Constraints**: under about 50 ms per key, on-device, offline, private, tens of MB.
- **Frame**: next-word and whole-phrase prediction given prefix; show only when expected keystrokes saved beat the distraction.
- **Baseline**: n-gram with back-off plus personal dictionary. Then a small quantised transformer with KV cache, beam limited to the visible bar.
- **Typing noise**: combine language probability with key-touch probability: P(word | context) × P(touches | word).
- **Personalise**: on-device cache of the user's words blended with the base; federated learning with secure aggregation and differential privacy.
- **Safety**: never suggest offensive text or leak others' data (names, numbers); suppress in password fields.
- **Evaluate**: keystrokes saved, acceptance, later deletion of accepted text, battery.
- **Crux**: latency, privacy and knowing when to stay silent.

## 11. Similar questions while typing

- **Frame**: retrieve existing questions with the same *answer*. Recall in retrieval, precision in what is shown.
- **Pipeline**: debounce typing → lexical plus embedding retrieval over titles, bodies, tags → cross-encoder on the top 50 → show five above a threshold.
- **Labels**: moderator duplicate links; hard negatives share words but differ (same error, another language version).
- **Domain**: error messages and code tokens must match exactly, so keep the lexical part and normalise paths and numbers.
- **Evaluate**: recall@50 and precision@5; online, fewer duplicates closed later without fewer good questions.
- **Sizing**: 25M questions × 384 dimensions × 4 bytes = 38 GB, one machine.
- **Crux**: near-identical wording with a different problem. False "already asked" discourages newcomers, so suggest rather than block.

## 12. Matching pooled riders

- **Not one ML problem.** Predictions: travel time between points, demand per zone in the next minutes, P(cancel). Optimisation: choose groupings and routes.
- **Constraints**: maximum detour (for example 20%), seats, pick-up wait, one-way streets.
- **Method**: batch requests for a few seconds; for each, find drivers and riders with compatible direction using a spatial index; compute feasible pairs and best stop order; maximise total saving by matching on the shareability graph; re-run as requests arrive.
- **Baseline**: greedy insertion into the closest feasible route.
- **Wait or assign?** Compare the present saving with the predicted chance of a better partner soon. Dense areas can wait.
- **Evaluate**: simulate on past requests, then switchback by city and time. Measures: match rate, vehicle distance per rider distance, detour, cancellations, driver earnings.
- **Crux**: separating prediction and optimisation, and interference in tests. Consider safety preferences too.

## 13. Which listed high schools are real

- **Estimate first.** Sample at random. Two different percentages: of distinct school entries, and of user mentions. Entries are mostly long-tail typos and jokes, while mentions concentrate on real schools. With n = 1,000 entries checked by hand and 60% real, the 95% interval is ±3 points (1.96 × √(0.24/1000) = 0.030). Stratify by country and mention count.
- **Scale**: normalise names, match to official registries with fuzzy text, city and country blocking; the unmatched go to a classifier.
- **Features**: number of members, spread of graduation years, friend density among listed classmates (real schools form tight clusters by year), geography, name pattern, creation date.
- **Labels**: registry matches as positives, reviewed samples as negatives. Registry gaps differ by country, so absence isn't proof.
- **Deploy**: merge duplicates, autocomplete from verified schools to prevent new bad entries, queue uncertain ones by member count.
- **Crux**: which denominator, and real schools missing from registries (closed, renamed, small). Don't delete a user's history on a model's word.

## 14. Detecting "activate" in a 10-second clip

- **Frame**: sequence labelling per frame, positive for a short span just after the word ends.
- **Data**: record the word from many speakers, then synthesise clips: background noise + inserted positives at random times + other words, including near ones ("active", "deactivate", "captivate"). Labels come free from the insertion time. Hold out real recordings and *speakers* for testing.
- **Input**: log-mel spectrogram, 25 ms window, 10 ms hop: about 1,000 frames for 10 s.
- **Model**: small 1-D convolution then a causal recurrent or convolutional stack, per-frame sigmoid. Threshold smoothed output, then ignore repeats for about a second.
- **Baseline**: general speech recogniser plus text match: good for one clip offline, too heavy for always-on.
- **Imbalance**: widen the positive label span, weight, mine false accepts.
- **Evaluate**: miss rate at fixed false accepts per hour, by accent, distance and noise.
- **Crux**: near-sounding negatives and realistic noise. If streaming, add a two-stage design as in [speech](forecasting-vision-nlp.md).

## 15. Finished with a show, or just pausing

- **Frame**: at each moment since last viewing, P(returns to this show within 30 days). Survival analysis fits: hazard of returning, with viewers who haven't returned yet treated as censored.
- **Labels**: defined by hindsight, "no return for 60 days" while still active on the service. Separate from leaving the service and from having finished the show.
- **Features**: gap against the user's normal rhythm, stop point (mid-episode is a bad sign), pace, share of season watched, other shows started, episode release dates, holidays, shared profiles.
- **Baseline**: gap longer than 3× the user's median gap.
- **Use**: position in "continue watching", reminder timing, honest removal. Treat it as uplift: remind those whose behaviour a reminder changes.
- **Evaluate**: calibration by days since last view, time-based split; A/B on resumed viewing and notification opt-outs.
- **Crux**: censoring and label definition.

## 16. Estimating birthdays

- **Raise the ethics first.** Inferring personal data that people chose not to give needs a lawful purpose, notice and often consent. Birthdays help identity theft. Ask why it is needed. Alternatives: ask the user, or use only day-level aggregates.
- **If approved** (say, for users who opted in): signal is a burst of greetings on one day each year. Count "happy birthday" messages and posts *received*, distinct senders, across years.
- **Model**: score each calendar day by greeting count against normal; combine years; posterior over 366 days; answer only when the top day holds, say, over 90%.
- **Labels**: users who state a birthday, noting that some give false ones (1 January is over-represented) and that such users differ from the rest.
- **Noise**: late or early wishes (spread across ±1-2 days), time zones, greetings meant for a child or a pet, no signal for quiet users.
- **Evaluate**: exact and ±1 day accuracy at chosen coverage; prior guess is right 1 in 365.
- **Crux**: consent and abstention. Don't scan private messages for this, and never show the inferred date.

## 17. Language of a text

- **Clarify**: how many languages, text length, mixed languages, on device?
- **Baseline that is nearly the answer**: script detection narrows first (Hangul, Thai), then character n-grams (1-5) into a linear or fastText-type classifier. A few MB, microseconds.
- **Data**: Wikipedia and parallel texts are formal; add social media text, transliterated text, names, URLs stripped.
- **Hard cases**: under about 20 characters; close pairs (Danish and Norwegian, Croatian and Serbian in Latin script, Indonesian and Malay); code-switching. Output a distribution, use a prior from interface language and region, tag by span for mixed text, allow "unknown".
- **Evaluate**: macro F1 across languages and by length bucket, confusion matrix.
- **Crux**: short, noisy text. A large model isn't required.

## 18. House price, then where to invest

- **Price model**: predict log price; features for size, age, condition, geography, nearby recent sales, listing text and photos. Baseline: median price per area × area. Boosted trees plus quantiles for uncertainty.
- **Data traps**: only sold homes have prices; date features to stop leakage of later sales; the listing price is a strong feature but may not exist yet. Unique homes and thin areas have wide error.
- **Metric**: median absolute percentage error, share within 10%, bias by price band and district (valuation bias by neighbourhood composition is a known fairness issue).
- **Investment is a different question.** Needs forecast of city price change, rental yield, transaction, renovation and holding costs, liquidity, and risk. Aggregate the home model into a quality-adjusted index per city, forecast that with scenarios, and buy where the *lower* quantile of return clears the hurdle.
- **Adverse selection**: sellers accept offers mostly when the model overpays. With unbiased error of ±7%, the accepted deals are the overpriced ones. Discount offers, cap exposure, and learn from completed resales.
- **Crux**: predictive accuracy isn't investment return. Start with a small capital limit and a halt rule for falling markets.

## 19. Next app on the phone, right 90% of the time

- **Question the target**: one suggestion with 90% accuracy across all opens is probably above what the behaviour allows. Offer 90% *precision at some coverage* (show only when confident), or 90% hit rate in the top 4-8. Estimate the ceiling per user from how predictable their habits are.
- **Frame**: score (context, app) pairs; candidates are installed apps, so new ones work.
- **Features**: last app, time, weekday, location class, headphones or car connected, recent notification, recency and frequency.
- **Baseline**: most frequent app; then last app → next app transition table with time of day.
- **Model**: small boosted trees or a compact sequence model on the device. Shared base trained with privacy, personal counts updated locally.
- **Evaluate**: per user, time split, precision against coverage; online, share of opens through suggestions and time to open.
- **Feedback**: the suggestion makes itself true, since showing an app raises its use; hold back randomly.
- **Crux**: renegotiating the metric, privacy, battery.

## 20. Nicknames to formal names

- **Clarify**: purpose? Record linkage needs recall with other evidence; greeting someone needs precision (and just use what they typed).
- **Frame**: many-to-many with probability. Alex may be Alexander, Alexandra or Alejandro; Nick isn't always Nicholas, it may be the full name.
- **Baseline**: curated dictionary per language. It covers most volume.
- **Learn**: pairs from accounts where the same person appears under both (same email or verified identity, with permission); P(formal | nickname, region, birth cohort). For unseen names, a character-level model on edit patterns, or an LLM proposing pairs for review.
- **Use in matching**: feed as one weighted signal with date of birth and address, never alone.
- **Evaluate**: precision and recall on held-out names by culture.
- **Crux**: ambiguity and cultural coverage. Russian Sasha, Spanish Pepe and Chinese given names follow quite different rules.

## 21. Shortening time to purchase

- **Split the time**: search → choose → checkout → pay. Log each step and find where minutes go. ML may not be the first fix; page speed and guest checkout often are.
- **Ideas by step**: better search and autocomplete; "buy again" and size recommendation; ranked reviews and comparison summaries; default address, delivery and payment method predicted; fewer fraud challenges for low-risk buyers; predict abandonment and offer help.
- **Prioritise**: affected users × seconds saved × confidence / effort.
- **Metric**: median time from intent to purchase *with* conversion and returns as guardrails. Average time only among buyers is misleading: helping hesitant people buy raises it. Use a survival curve over all sessions.
- **Test** one change at a time.
- **Crux**: choose the target bottleneck, and avoid pushing hurried purchases that come back as returns.

## 22. Hotel booking chatbot

- **Clarify**: search only or real bookings and changes? Channels, languages, human support?
- **Design**: an LLM collects slots (place, dates, guests, budget, wishes) and calls typed tools: search, details, quote, hold, book, cancel. State lives in the application, not in the chat text. A few buttons beat free text for dates.
- **Correctness**: price, availability and terms come only from tools, displayed by template. Before booking show a summary, and require explicit confirmation. Payment goes through a hosted form; card data never enters the chat.
- **Failure**: idempotency key on booking, recheck price at the end, hand over to a person with the transcript.
- **Security**: hotel descriptions and reviews are untrusted text and may carry injected instructions; book as the signed-in user only.
- **Baseline**: a normal search form. The bot must win on complex wishes or changes.
- **Evaluate**: simulated conversations scored on the final booking record, unsafe actions = 0, completion, hand-over rate, complaints.
- **Crux**: transaction safety. Details in [LLM applications](llm-applications.md).

## 23. Answers from a large document collection

- **Clarify**: extractive span or written answer? Need citations? Permissions? How often do documents change?
- **Design**: parse and chunk → hybrid index → rerank → reader. Extractive reader (encoder marking start and end) gives verbatim spans; an LLM writes a synthesis with citations. Either must be able to say "no answer".
- **Sizing**: 10M documents × 5 chunks × 768 bytes (int8) = 38 GB plus graph links. Latency: search 50 ms, rerank 100 ms, first token about 500 ms.
- **Evaluate**: retrieval recall@k separately from answer correctness and support; include unanswerable questions.
- **Crux**: retrieval usually fails before reading does. Stage diagnosis in [LLM applications](llm-applications.md).

## 24. Jaguar: animal or car

- **Frame**: word sense disambiguation, binary, plus "other" (the team, the old operating system, the aircraft).
- **Labels cheaply**: Wikipedia links pointing to each sense; seed words (jungle, prey against engine, dealer) as weak supervision; sentences where only one meaning fits; label a few hundred by hand for testing.
- **Baseline**: nearby-words bag into logistic regression. **Next**: contextual embedding of the target token with a linear head, needing perhaps tens of examples per sense. An LLM prompt works too and can label data.
- **Traps**: "the jaguar roared past" fits both; capital letter helps but fails at sentence start and in lower-case text; document-level context helps.
- **Evaluate**: by sense, source and difficulty; include an "uncertain" output.
- **Generalise**: for thousands of words, link to entries in a knowledge base by comparing context with sense descriptions.
- **Crux**: getting labels without much work and handling extra senses.

## 25. Which holding to sell to fund a new one

This is a system design outline, not investment advice.

- **Reframe**: don't rank stocks in isolation and drop the worst. Choose new weights w to maximise `expected return − λ × risk − trading cost − tax`, with the purchase as a constraint. The sold position might be a slice of several.
- **Inputs**: expected returns (very noisy: shrink towards the market or equal), covariance (factor model or shrinkage), costs and market impact, tax lots, client mandates and limits.
- **Heuristic baseline**: sell what has the lowest expected return per unit of *marginal* risk after tax and cost, preferring positions highly correlated with the new stock.
- **Challenge** "definitely must buy": what does that belief imply in size? Limit exposure to any single view.
- **Test**: walk-forward backtest with costs, delisted companies included, few trials; report uncertainty. A strategy chosen from hundreds of variants will look good by luck.
- **Controls**: suitability per client, pre-trade checks, human approval, audit log.
- **Crux**: portfolio interaction and estimation error, not predicting prices precisely.

## 26. Triangle, circle or square

- **Clarify**: clean drawings or photos? One shape? Rotated, hollow, hand-drawn? "None of these" possible?
- **Clean images: no ML.** Threshold, find the contour, approximate the polygon. 3 corners: triangle; 4 with equal sides and right angles: square. Circle by circularity 4πA/P²: circle 1.0, square π/4 = 0.785, equilateral triangle 0.605.
- **Messy images**: small CNN trained on synthetic shapes with random size, rotation, colour, noise, line width and background, then tested on real images. A rotated square is still a square, so rotation is a valid augmentation.
- **Reject**: rectangles, ellipses, pentagons as an "other" class.
- **Evaluate**: per class and by noise, size and rotation.
- **Crux**: recognising that the simple method may suffice, and the gap from synthetic to real.

## 27. Is this one of the ten CIFAR-10 classes

- **Only positives are given**, no examples of "other". So this is out-of-distribution detection, not a normal binary classifier.
- **Baseline**: train the 10-class classifier, use maximum softmax probability as the score. **Better**: energy score on logits, or distance in feature space (nearest neighbour or Mahalanobis) to training embeddings; add an ensemble if affordable.
- **Create negatives without outside data**: hold out classes in turn (train on 8, treat 2 as unknown) to choose method and threshold; synthetic outliers from strong distortions or mixing features. Generative likelihood alone is unreliable: such models can score simpler unseen datasets *higher*.
- If the rule permits, a pretrained encoder or outside images as outliers help greatly; "given only CIFAR-10" suggests asking.
- **Threshold**: set to keep 95% of real in-class images; report the false-positive rate there and AUROC.
- **Hard unknowns**: near classes such as bus against truck, wolf against dog. Distant ones (digits) are easy and flatter the result, so report separately. Also decide whether a *cartoon* cat counts.
- **Crux**: no negatives, and honest testing on near-miss unknowns.
