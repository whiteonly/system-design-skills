# Forecasting, computer vision, NLP and speech systems

Contents: Forecasting (framing, models, uncertainty, backtest, operation) · Arrival times and dispatch · Pricing · Computer vision · Document reading · NLP · Speech and audio · Knowledge graphs and clustering · Failures

## Forecasting

**Frame by the decision.** Staffing needs hourly quantiles by site for two weeks ahead; finance needs monthly totals with explanation. Fix horizon, granularity, refresh, and what is known in advance (holidays, planned promotions) against only in hindsight (weather actuals). Using actual weather in training and forecast weather in serving is leakage.

**Models**

| Situation | Try |
|---|---|
| Any | Seasonal naive: same hour last week. Beat this first |
| Few long series | Exponential smoothing, ARIMA, regression with holidays |
| Thousands of related series | One global boosted-tree model on lags, rolling statistics, calendar, item attributes |
| Very many series, complex patterns | Global deep models; pretrained time-series models as zero-shot candidates |
| Intermittent demand | Count models, Croston-type methods, or aggregate first |
| Long horizon, structural change | Scenario models with explicit drivers, expert input |

Trees cannot extrapolate a trend: difference or detrend, or predict a ratio to a recent level.

**Demand is censored.** Sales during a stock-out are not demand. Mask those periods or model lost sales, or the system learns to order less of what sells out.

**Uncertainty.** Under-forecast cost Cu and over-forecast cost Co give the best quantile Cu / (Cu + Co). Lost margin 4 against waste 1: order at the 80th percentile. Train with pinball loss, `L = max(q × (y − ŷ), (q − 1) × (y − ŷ))`, or wrap any model with conformal intervals. Check coverage: do 80% intervals hold 80% of outcomes, by segment?

Quantiles don't add up. The p90 of a total is lower than the sum of p90s when errors are partly independent; use simulated sample paths for totals.

**Metrics.** WAPE = Σ|error| / Σ|actual| for volume; MASE, scaled by the naive forecast, across series; bias (mean signed error) always. Avoid MAPE with small or zero actuals.

**Backtest** by rolling origin at the real horizon with the data that was available then. Include holidays and an unusual period.

**Hierarchies.** Product, shop and region forecasts must agree. Reconcile (bottom-up for operations, MinT-type methods if accuracy matters) and publish one version.

**Operation.** Log each forecast with its creation time, so accuracy can be measured by lead time. Allow manual overrides, record who and why, and score them against the model: many overrides make things worse. For shocks, shorten history, add an event flag, or fall back to recent-level scaling.

**One model per kind of market.** Spotify forecasts users in over 180 countries ([2022](https://engineering.atspotify.com/2022/06/how-we-built-infrastructure-to-run-user-forecasts-at-spotify/)) and splits them three ways. Mature markets get time-series models, with one-off disruptions removed from history. New markets have no history, so they are clustered on outside data (economy, music market) and borrow the launch curves of similar countries. A few markets get a custom model with input from people who know them. Planners can enter known future campaigns.

Operating points: forecasts run weekly and on demand, with charts that let business users spot an odd result. Core logic has strict tests, while the code around it moves faster. Work is spread over many machines only where the volume needs it, because parallel jobs carry their own overhead. The post gives no accuracy figures.

Public examples: Uber on [forecasting](https://eng.uber.com/forecasting-introduction/) and [finance](https://eng.uber.com/transforming-financial-forecasting-machine-learning/), [Lyft long-term](https://eng.lyft.com/making-long-term-forecasts-at-lyft-fac475b3ba52).

## Arrival times and dispatch

- Predict a residual over a routing engine's estimate instead of starting from zero. It keeps the physics and learns the correction.
- Split into stages with separate labels (accept, prepare, travel, hand over). Errors become traceable.
- Promise a quantile, not the mean. Instacart's post on [quantile regression](https://tech.instacart.com/how-instacart-delivers-on-time-using-quantile-regression-2383e2e03edb) is on this point.
- The promise changes behaviour: a longer quoted time loses orders, so optimise conversion and lateness together.
- **Measure broken promises, not only error.** Yelp's restaurant waitlist ([2019](https://engineeringblog.yelp.com/2019/12/architecting-wait-time-estimations.html)) gives as an example metric the share of diners who waited more than five minutes past their quote. It weighs two sides: guests want no overrun, and restaurants want neither empty tables nor everyone arriving at once. Clip impossible answers too, such as a wait that runs past closing time.
- **Shape of such a system** (same post): XGBoost trained in Spark on tens of millions of rows; a Java model server; slow features from batch jobs in Cassandra; live queue state in MySQL; a Python service joining them. New restaurants work from day one because trees accept missing features, with weaker accuracy until retraining catches up.
- **Prediction feeds optimisation.** Dispatch is matching or routing over predicted costs. Batch requests for a few seconds, solve an assignment problem, re-solve on change. A small gain in prediction may be worth less than a longer batching window; test end to end in simulation, then by switchback.

See also [Go-Jek matching](https://blog.gojekengineering.com/how-we-use-machine-learning-to-match-drivers-riders-b06d617b9e5) and Instacart's [Space, Time and Groceries](https://tech.instacart.com/space-time-and-groceries-a315925acf3a), which the source describes as assigning shoppers and routing them.

## Pricing

Price prediction (what will it sell for) differs from price setting (what should we charge). The second needs the causal effect of price, and historic prices were raised when demand was high, so naive regression can show higher prices raising sales. Use randomised price tests or instruments, bound the changes, forbid personal attributes, log the reason for each price. Another case: [GoDaddy domain value](https://sg.godaddy.com/engineering/2019/07/26/domain-name-valuation/).

**Case of price prediction: [Skyscanner PricingNet](https://hackernoon.com/pricingnet-modelling-the-global-airline-industry-with-neural-networks-833844d20ea6) (2017).** A thesis project, not a launched feature. It predicts the cheapest direct one-way fare a searcher will see, using over 200M observations from 60 days. Complexity was added one step at a time, which shows where accuracy comes from:

| Step | Change | Error (MAE) against previous step |
|---|---|---|
| Linear, 2 inputs | days left, flight duration | baseline |
| 2 hidden layers | same inputs, non-linear | −40% |
| + airport embeddings | the route | −48% |
| + weekday, week of year | the calendar | −13.5% |

Together that leaves 0.60 × 0.52 × 0.865 = 27% of the first error. The inputs did more than the network. Limits: 60 days cannot teach yearly seasons (the author suggests at least two years), no tree or "same route last week" baseline is reported, and the split was by flight, not by time ([why that matters](data-and-features.md)). The author also advised against showing travellers exact figures: a trend line without price labels promises no more than the model knows. Use that idea for any weak forecast.

## Computer vision

**Task to approach**

| Task | Default |
|---|---|
| Classification | Pretrained backbone, linear head, then fine-tune |
| Detection | One-stage detector fine-tuned; open-vocabulary detector to bootstrap labels |
| Segmentation | Promptable foundation model for labelling; compact model for serving |
| Same or similar item | Metric-learning embeddings plus ANN |
| Open questions about an image | Multimodal LLM; distil if volume is high |

**Pipeline**: upload → decode in a sandbox → strip metadata → orientation and resize → model → thresholds → store embeddings. Decoding is often the bottleneck; use GPU or hardware decoders. Store embeddings once and hang many cheap heads on them.

**Data**: near-duplicate removal before splitting; augment only in ways that occur in reality (don't mirror text); cover lighting, device and background. Models learn backgrounds: test with swapped backgrounds and look at saliency.

**Unknown classes**: softmax must choose one of the known classes. Add an "other" class with varied negatives, plus an energy or embedding-distance score, and set the threshold on realistic unknowns.

**Sizing**: 10M images/day = 116/s, peak 350/s. At 500 images/s per GPU measured, one device is enough and a second gives redundancy.

Examples: [Airbnb amenities](https://medium.com/airbnb-engineering/amenity-detection-and-beyond-new-frontiers-of-computer-vision-at-airbnb-144a4441b72e), [YouTube thumbnails](https://youtube-eng.googleblog.com/2015/10/improving-youtube-video-thumbnails-with_8.html), [Netflix media ML](https://netflixtechblog.com/scaling-media-machine-learning-at-netflix-f19b400243).

**Where similarity vectors come from.** A classifier's last layer throws away colour, layout and texture to name the class. The layer before it keeps them, so its output works as a "looks and means the same" vector. Flickr built its similar-photo search this way from a tagging network ([2017](https://code.flickr.net/2017/03/07/introducing-similarity-search-at-flickr/)). The limit is that similarity follows the task the network learned; for "same product", train with metric learning. Decide which similarity you mean (colour, texture, meaning) before choosing a model.

**Geometry before learning.** Zillow's phone-made home tours ([2018](https://www.zillow.com/engineering/behind-zillow-3d-home-backend-algorithms/)) are mostly classical vision. Frames are aligned by matched points, or by the phone's motion sensors where blank walls offer no points; optical flow repairs parallax; a global optimisation spreads the remaining error so the circle closes. Learning appears in one place: recognising steps in noisy motion data, because integrating acceleration twice drifts quickly. If physics gives the equation, use it and learn only the residual or the noisy part.

**Visual defect checks.** eBay trained a classifier on 10,000 images of one home-page module, made by deliberately breaking design mock-ups (missing images, shifted layout). It reports 97% accuracy and caught a real rendering fault in Internet Explorer 11 that scripted tests would miss ([2018](https://www.ebayinc.com/stories/blogs/tech/gui-testing-powered-by-deep-learning/)). Read the number with care: the share of defects isn't given, nor the false-alarm rate, and training defects were synthetic. Each module needs its own cut-off, and mid-range scores (they suggest 0.4 to 0.7) should go to a person whose answer becomes training data. It complements functional tests; it can't tell whether a button works. For a stable page, comparing screenshots pixel by pixel is the baseline to beat.

## Document reading

Classic: detect page → deskew → find text lines → recognise characters → language model correction → layout → fields. The source describes Dropbox building a word detector and a recogniser as separate pipelines, then tuning them end to end. Now a document vision-language model can do several steps at once.

- Choose the classic path for exact transcription at high volume, with coordinates and low cost. Choose the multimodal model for messy layouts and direct field extraction.
- Generative readers can invent plausible text. Validate: checksums, totals that add up, dates in range, agreement of two readers, and show the source region.
- Route by confidence: auto-accept, human check, reject.
- Measure field-level exact match, not only character error.
- First ask if the PDF already contains text.

### Reading billions of files: cut the work first

Dropbox held over 20 billion images and PDFs when it made the English text in them searchable for some paid plans ([2018](https://dropbox.tech/machine-learning/using-machine-learning-to-index-text-from-billions-of-images)). Most of the design is deciding what *not* to read.

1. **Measure the mix.** About 9% of JPEGs were likely to hold text. Of PDF pages, 69% already had embedded text, 28% were images of text and 3% had little text.
2. **Find the real load.** There were two JPEGs per PDF, but a PDF averages 8.8 pages. Per PDF that is 8.8 × 0.28 = 2.5 pages to read, against 2 × 0.09 = 0.18 JPEGs: PDFs are over 10 times the work.
3. **Cap it.** Half of PDFs have one page and about 90% have ten or fewer, so only the first ten pages are read. Good enough to *find* a document; wrong for contracts or compliance search, where page 40 matters.
4. **Gate, then process.** File type and embedded-text check → cheap "has readable text?" classifier → find the four corners and straighten → read → add to the user's index. Corners are predicted on a small image, then refined on a sharper patch around each.
5. **Render whole pages** rather than pulling images out of the PDF: this keeps reading order and reuses the preview system.
6. **Test on live traffic before sizing.** The first version needed an unaffordable cluster, and traffic was about twice the forecast. The largest reported fix was configuration: one single-threaded sandbox per core was running a multi-threaded TensorFlow, and switching that off gave about 3 times the throughput. A corner model nearly twice as fast and slightly less accurate was accepted after an A/B test on *how often users corrected the corners*.

Retrying failed remote calls with exponential backoff and jitter cut failures in PDF metadata extraction by 88%.

## NLP

| Need | First choice | At scale |
|---|---|---|
| Classify, route | LLM prompt to define classes and label | Small fine-tuned encoder |
| Extract fields | LLM with schema-constrained output | Token classifier for fixed schema |
| Language identification | Character n-gram classifier | Same: tiny and fast |
| Similar text, deduplicate | Embeddings with ANN; MinHash for near-copies | Same |
| Topics | Embed, cluster, let an LLM name the clusters | Same |
| Summarise, answer | LLM with retrieval | Same with caching and routing |
| Translate | Specialised or LLM | Same, plus glossary checks |

Support-ticket routing is a strong first project: labels exist in history, errors are cheap, suggestions help even when imperfect ([Uber COTA](https://eng.uber.com/cota/)). Watch for labels that record the team's old habits.

**Extract, then aggregate.** To build a list from thousands of texts, don't ask one model for the list. Tag mentions per text, merge variants, count, then post-filter. Yelp's inferred menus work so ([2019](https://engineeringblog.yelp.com/2019/10/discovering-popular-dishes-with-deep-learning.html)): each word in a review gets one of five tags (begin, inside, end, single, outside), spans are joined ("mac and cheese" with "macaroni & cheese"), and counts rank the dishes. A CRF output layer rules out impossible tag orders such as "begin, outside, end"; with an LLM, schema-constrained output plus a check that the span exists in the text does that job. Single extraction errors fade in the counts, and every result links to its evidence. Restaurants with a real menu skip the model and use matching only.

Text pitfalls: normalise Unicode; version tokenisers; long texts truncate silently; personal data everywhere; quality differs across languages, so measure each.

## Speech and audio

- **Wake word**: a small streaming network over 20-40 ms frames of log-mel features, smoothed posteriors, threshold, then a second larger verifier. Metric: false accepts per hour at a given miss rate. One false accept per 24 h with 10 decisions/s means a false rate below about 1 in 864,000 decisions.
- **Transcription**: streaming (partial results, latency) against batch (better accuracy, diarisation). Bias with domain vocabulary. Report word error rate per accent and noise level.
- **Voice agents**: speech in, model, speech out. Total delay below roughly 800 ms feels conversational; stream every stage and support interruption.

## Knowledge graphs and clustering

- **Knowledge graph**: useful for entity disambiguation, structured attributes and explainable links. Main cost is entity resolution and upkeep. LLM extraction lowers build cost but needs provenance per fact. See [Airbnb](https://medium.com/airbnb-engineering/contextualizing-airbnb-by-building-knowledge-graph-b7077e268d5a).
- **Clustering**: choose the method by shape. DBSCAN or HDBSCAN for places and noise ([Foursquare pins](https://engineering.foursquare.com/you-are-probably-here-better-map-pins-with-dbscan-random-forests-9d51e8c1964d)), neighbours within a radius for stories (below), Dirichlet-process mixtures when the count is unknown ([Monsanto](http://engineering.monsanto.com/2015/11/23/chinese-restaurant-process/)). Judge by use, and keep ids stable between runs or downstream users break.
- **Grouping a stream of news.** K-means doesn't fit: the number of stories is unknown and articles keep arriving. Flipboard ([2017](http://engineering.flipboard.com/2017/02/storyclustering)) reduced each article to a mix of 1,000 or fewer topics, found near neighbours with an approximate index, and used *two* radii: very close means the same article (drop the copy), a little further means another view of the same event (show it). Add a time window, or this year's election joins the last one (our addition).
- The reducer there was LDA, whose topics replace words so that "kitten" and "feline" articles meet. Sampling tricks (alias tables with Metropolis-Hastings) made its cost nearly independent of topic count: on 60,000 documents, 1,000 topics fell from 57,492 s to 685 s (84×), 100 topics from 3,428 s to 601 s (6×). Today a pretrained text embedding is the usual reducer; the two-radius method is unchanged. **Source correction.** In the article's final code listing the accept and reject branches are swapped: a draw *below* the acceptance probability must accept the proposed topic.

## Failures

| Symptom | Cause | Fix |
|---|---|---|
| Forecast good on average, stock-outs continue | Mean used where a quantile was needed | Newsvendor quantile |
| Backtest far better than live | Future covariates, revised data | Store data as it was known |
| Vision model fails on new phones | Camera pipeline shift | Device slice, augmentation, new data |
| Text model fails on one language | Tokeniser or coverage | Per-language evaluation |
| Wake word fires on television | Missing negatives | Mine false accepts, second stage |
| Extraction looks perfect but is wrong | Fluent invention | Validation rules, source highlight |
