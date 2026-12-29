# Sources (126 links)

Every link the nine source repos list for this topic, grouped as they group them. Availability was not checked, and some are old. Search this file by company or technology instead of reading it whole.

## system-design-primer

### Asynchronism > Message queues

- [Redis](https://redis.io/)
- [RabbitMQ](https://www.rabbitmq.com/)
- [Amazon SQS](https://aws.amazon.com/sqs/)

### Asynchronism > Task queues

- [Celery](https://docs.celeryproject.org/en/stable/)

### Asynchronism > Back pressure

- [Back pressure](http://mechanical-sympathy.blogspot.com/2012/05/apply-back-pressure-when-overloaded.html)
- [exponential backoff](https://en.wikipedia.org/wiki/Exponential_backoff)

### Asynchronism > Source(s) and further reading

- [It's all a numbers game](https://www.youtube.com/watch?v=1KRYH75wgy4)
- [Applying back pressure when overloaded](http://mechanical-sympathy.blogspot.com/2012/05/apply-back-pressure-when-overloaded.html)
- [Little's law](https://en.wikipedia.org/wiki/Little%27s_law)
- [What is the difference between a message queue and a task queue?](https://www.quora.com/What-is-the-difference-between-a-message-queue-and-a-task-queue-Why-would-a-task-queue-require-a-message-broker-like-RabbitMQ-Redis-Celery-or-IronMQ-to-function)

## system-design-101

### cloud-distributed-systems (49)

- [How do we incorporate Event Sourcing into systems?](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/how-do-we-incorporate-event-sourcing-into-the-systems.md)
- [Top 6 Cloud Messaging Patterns](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/top-6-cloud-messaging-patterns.md)

### database-and-storage (47)

- [Can Kafka Lose Messages?](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/can-kafka-lose-messages.md)
- [Delivery Semantics](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/delivery-semantics.md)
- [Differences in Event Sourcing System Design](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/differences-in-event-sourcing-system-design.md)
- [Explaining the 4 Most Commonly Used Types of Queues](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/explaining-the-4-most-commonly-used-types-of-queues-in-a-single-diagram.md)
- [IBM MQ -> RabbitMQ -> Kafka -> Pulsar: Message Queue Evolution](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/how-do-message-queue-architectures-evolve.md)
- [The Ultimate Kafka 101 You Cannot Miss](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/the-ultimate-kafka-101-you-cannot-miss.md)
- [Top 5 Kafka Use Cases](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/top-5-kafka-use-cases.md)
- [Types of Message Queues](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/types-of-message-queue.md)
- [Why is Kafka Fast?](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/why-is-kafka-fast.md)

## system-design

###  > **Chapter III**

- [Message Brokers](https://github.com/karanpratapsingh/system-design#message-brokers)
- [Message Queues](https://github.com/karanpratapsingh/system-design#message-queues)
- [Publish-Subscribe](https://github.com/karanpratapsingh/system-design#publish-subscribe)
- [Enterprise Service Bus (ESB)](https://github.com/karanpratapsingh/system-design#enterprise-service-bus-esb)
- [Event-Driven Architecture (EDA)](https://github.com/karanpratapsingh/system-design#event-driven-architecture-eda)
- [Event Sourcing](https://github.com/karanpratapsingh/system-design#event-sourcing)
- [Command and Query Responsibility Segregation (CQRS)](https://github.com/karanpratapsingh/system-design#command-and-query-responsibility-segregation-cqrs)

## system-design-resources

### Intra-Service Messaging

- [What is a message queue](https://www.cloudamqp.com/blog/what-is-message-queuing.html)
- [AirBnb Idempotency](https://medium.com/airbnb-engineering/avoiding-double-payments-in-a-distributed-payments-system-2981f6b070bb)
- [Meta Async Task Computing](https://engineering.fb.com/2023/01/31/production-engineering/meta-asynchronous-computing/)

### Message Queue Antipattern

- [DB as queue Antipattern](https://en.wikipedia.org/wiki/Database-as-IPC)
- [Using a database as a message queue](https://softwareengineering.stackexchange.com/questions/231410/why-database-as-queue-so-bad)
- [Anti-pattern of DB as a queue](http://mikehadlow.blogspot.com/2012/04/database-as-queue-anti-pattern.html)
- [Drawbacks of DB as a queue](https://www.cloudamqp.com/blog/why-is-a-database-not-the-right-tool-for-a-queue-based-system.html)

### Publisher Subscriber

- [Oracle Publisher Subscriber](https://docs.oracle.com/cd/B10501_01/appdev.920/a96590/adg15pub.htm)
- [Amazon Pub Sub Messaging](https://aws.amazon.com/pub-sub-messaging/)
- [Asynchronous processing](http://blog.codepath.com/2013/01/06/asynchronous-processing-in-web-applications-part-2-developers-need-to-understand-message-queues/) (not found, December 2026)
- [Async Request Response](https://www.enterpriseintegrationpatterns.com/patterns/conversation/RequestResponse.html)

### Event Driven Architectures

- [Martin Fowler- Event Driven Architecture](https://www.youtube.com/watch?v=STKCRSUsyP0)
- [Event Driven Architecture](https://martinfowler.com/articles/201701-event-driven.html)

### Batch Processing

- [Map Reduce Architecture](https://static.googleusercontent.com/media/research.google.com/en//archive/mapreduce-osdi04.pdf)

### Real Time Stream Processing

- [LinkedIn Brooklin- Real-time data streaming](https://engineering.linkedin.com/blog/2019/brooklin-open-source)
- [Netflix Real Time Stream Processing](https://netflixtechblog.com/keystone-real-time-stream-processing-platform-a3ee651812a)
- [KSQLDB for Kafka](https://docs.ksqldb.io/en/latest/operate-and-deploy/how-it-works/)
- [Netflix Psyberg](https://netflixtechblog.com/1-streamlining-membership-data-engineering-at-netflix-with-psyberg-f68830617dd1)

## awesome-scalability

### Scalability

- [Distributed Messaging, Queuing, and Event Streaming](https://arxiv.org/pdf/1704.00411.pdf)

### Scalability > Distributed Messaging, Queuing, and Event Streaming

- [Cape: Event Stream Processing Framework at Dropbox](https://dropbox.tech/infrastructure/introducing-cape)
- [Brooklin: Distributed Service for Near Real-Time Data Streaming at LinkedIn](https://engineering.linkedin.com/blog/2019/brooklin-open-source)
- [Samza: Stream Processing System for Latency Insighs at LinkedIn](https://engineering.linkedin.com/blog/2018/04/samza-aeon--latency-insights-for-asynchronous-one-way-flows)
- [Bullet: Forward-Looking Query Engine for Streaming Data at Yahoo](https://yahooeng.tumblr.com/post/161855616651/open-sourcing-bullet-yahoos-forward-looking)
- [EventHorizon: Tool for Watching Events Streaming at Etsy](https://codeascraft.com/2018/05/29/the-eventhorizon-saga/)
- [Qmessage: Distributed, Asynchronous Task Queue at Quora](https://quoraengineering.quora.com/Qmessage-Handling-Billions-of-Tasks-Per-Day)
- [Cherami: Message Queue System for Transporting Async Tasks at Uber](https://eng.uber.com/cherami/) (not found, December 2026)
- [Dynein: Distributed Delayed Job Queueing System at Airbnb](https://medium.com/airbnb-engineering/dynein-building-a-distributed-delayed-job-queueing-system-93ab10f05f99)
- [Timestone: Queueing System for Non-Parallelizable Workloads at Netflix](https://netflixtechblog.com/timestone-netflixs-high-throughput-low-latency-priority-queueing-system-with-built-in-support-1abf249ba95f)
- [Messaging Service at Riot Games](https://engineering.riotgames.com/news/riot-messaging-service)
- [Messaging System Model at Dropbox](https://dropbox.tech/infrastructure/infrastructure-messaging-system-model-async-platform-evolution)
- [Debugging Production with Event Logging at Zillow](https://www.zillow.com/engineering/debugging-production-event-logging/)
- [Cross-platform In-app Messaging Orchestration Service at Netflix](https://medium.com/netflix-techblog/building-a-cross-platform-in-app-messaging-orchestration-service-86ba614f92d8)
- [Video Gatekeeper at Netflix](https://medium.com/netflix-techblog/re-architecting-the-video-gatekeeper-f7b0ac2f6b00)
- [Scaling Push Messaging for Millions of Devices at Netflix](https://www.infoq.com/presentations/neflix-push-messaging-scale) (video, 2018; abstract only as text)
- [Delaying Asynchronous Message Processing with RabbitMQ at Indeed](http://engineering.indeedblog.com/blog/2017/06/delaying-messages/)
- [Benchmarking Streaming Computation Engines at Yahoo](https://yahooeng.tumblr.com/post/135321837876/benchmarking-streaming-computation-engines-at)
- [Improving Stream Data Quality With Protobuf Schema Validation at Deliveroo](https://deliveroo.engineering/2019/02/05/improving-stream-data-quality-with-protobuf-schema-validation.html)
- [Scaling Email Infrastructure at Medium](https://medium.engineering/scaling-email-infrastructure-for-medium-digest-254223c883b8)
- [Real-time Messaging at Slack](https://slack.engineering/real-time-messaging/)
- [Event Stream Database at Nike](https://medium.com/nikeengineering/moving-faster-with-aws-by-creating-an-event-stream-database-dedec8ca3eeb)
- [Event Tracking System at Udemy](https://medium.com/udemy-engineering/designing-the-new-event-tracking-system-at-udemy-a45e502216fd)
- [Event-Driven Messaging](https://martinfowler.com/articles/201701-event-driven.html)
- [Pub-Sub Messaging](https://aws.amazon.com/pub-sub-messaging/)
- [Kafka - Message Broker](https://martin.kleppmann.com/papers/kafka-debull15.pdf)
- [Stream Data Deduplication](https://en.wikipedia.org/wiki/Data_deduplication)

### Scalability > Distributed Messaging, Queuing, and Event Streaming > Event-Driven Messaging

- [Domain-Driven Design at Alibaba](https://medium.com/swlh/creating-coding-excellence-with-domain-driven-design-88f73d2232c3)
- [Domain-Driven Design at Weebly](https://medium.com/weebly-engineering/how-to-organize-your-monolith-before-breaking-it-into-services-69cbdb9248b0)
- [Domain-Driven Design at Moonpig](https://engineering.moonpig.com/development/modelling-for-domain-driven-design)
- [Scaling Event Sourcing for Netflix Downloads](https://www.infoq.com/presentations/netflix-scale-event-sourcing) (video, 2017; abstract only as text)
- [Scaling Event-Sourcing at Jet.com](https://medium.com/@eulerfx/scaling-event-sourcing-at-jet-9c873cac33b8)
- [Event Sourcing (2 parts) at eBay](https://www.ebayinc.com/stories/blogs/tech/event-sourcing-in-action-with-ebays-continuous-delivery-team/)
- [Event Sourcing at FREE NOW](https://medium.com/inside-freenow/event-sourcing-an-evolutionary-perspective-31e7387aa6f1)
- [Scalable content feed using Event Sourcing and CQRS patterns at Brainly](https://medium.com/engineering-brainly/scalable-content-feed-using-event-sourcing-and-cqrs-patterns-e09df98bf977)

### Scalability > Distributed Messaging, Queuing, and Event Streaming > Pub-Sub Messaging

- [Pulsar: Pub-Sub Messaging at Scale at Yahoo](https://yahooeng.tumblr.com/post/150078336821/open-sourcing-pulsar-pub-sub-messaging-at-scale)
- [Wormhole: Pub-Sub System at Facebook](https://code.facebook.com/posts/188966771280871/wormhole-pub-sub-system-moving-data-through-space-and-time/)
- [MemQ: Cloud Native Pub-Sub System at Pinterest](https://medium.com/pinterest-engineering/memq-an-efficient-scalable-cloud-native-pubsub-system-4402695dd4e7)
- [Pub-Sub in Microservices at Netflix](https://medium.com/netflix-techblog/how-netflix-microservices-tackle-dataset-pub-sub-4a068adcc9a)

### Scalability > Distributed Messaging, Queuing, and Event Streaming > Kafka - Message Broker

- [Kafka at LinkedIn](https://engineering.linkedin.com/kafka/running-kafka-scale)
- [Kafka at Pinterest](https://medium.com/pinterest-engineering/how-pinterest-runs-kafka-at-scale-ff9c6f735be)
- [Kafka at Trello](https://tech.trello.com/why-we-chose-kafka/) (dead: now opens the Atlassian blog home page)
- [Kafka at Salesforce](https://engineering.salesforce.com/how-apache-kafka-inspired-our-platform-events-architecture-2f351fe4cf63)
- [Kafka at The New York Times](https://open.nytimes.com/publishing-with-apache-kafka-at-the-new-york-times-7f0e3b7d2077)
- [Kafka at Yelp](https://engineeringblog.yelp.com/2016/07/billions-of-messages-a-day-yelps-real-time-data-pipeline.html)
- [Kafka at Criteo](https://medium.com/criteo-labs/upgrading-kafka-on-a-large-infra-3ee99f56e970)
- [Kafka on Kubernetes at Shopify](https://shopifyengineering.myshopify.com/blogs/engineering/running-apache-kafka-on-kubernetes-at-shopify)
- [Kafka on PaaSTA: Running Kafka on Kubernetes at Yelp (2 parts)](https://engineeringblog.yelp.com/2022/03/kafka-on-paasta-part-two.html)
- [Migrating Kafka's Zookeeper with No Downtime at Yelp](https://engineeringblog.yelp.com/2019/01/migrating-kafkas-zookeeper-with-no-downtime.html)
- [Reprocessing and Dead Letter Queues with Kafka at Uber](https://eng.uber.com/reliable-reprocessing/) (not found, December 2026)
- [Chaperone: Audit Kafka End-to-End at Uber](https://eng.uber.com/chaperone/) (not found, December 2026)
- [Finding Kafka throughput limit in infrastructure at Dropbox](https://dropbox.tech/infrastructure/finding-kafkas-throughput-limit-in-dropbox-infrastructure)
- [Cost Orchestration at Walmart](https://medium.com/walmartlabs/cost-orchestration-at-walmart-f34918af67c4)
- [InfluxDB and Kafka to Scale to Over 1 Million Metrics a Second at Hulu](https://medium.com/hulu-tech-blog/how-hulu-uses-influxdb-and-kafka-to-scale-to-over-1-million-metrics-a-second-1721476aaff5)
- [Scaling Kafka to Support Data Growth at PayPal](https://medium.com/paypal-tech/scaling-kafka-to-support-paypals-data-growth-a0b4da420fab)

### Scalability > Distributed Messaging, Queuing, and Event Streaming > Stream Data Deduplication

- [Exactly-once Semantics with Kafka](https://www.confluent.io/blog/exactly-once-semantics-are-possible-heres-how-apache-kafka-does-it/)
- [Real-time Deduping at Tapjoy](http://eng.tapjoy.com/blog-list/real-time-deduping-at-scale) (not found, December 2026)
- [Deduplication at Segment](https://segment.com/blog/exactly-once-delivery/)
- [Deduplication at Mail.Ru](https://medium.com/@andrewsumin/efficient-storage-how-we-went-down-from-50-pb-to-32-pb-99f9c61bf6b4)
- [Petabyte Scale Data Deduplication at Mixpanel](https://medium.com/mixpaneleng/petabyte-scale-data-deduplication-mixpanel-engineering-e808c70c99f8)

## Links inside the source text

Links the repos mention in passing: product pages, definitions and further reading.

- [NATS](https://nats.io)
- [Apache Kafka](https://kafka.apache.org)
- [ActiveMQ](https://activemq.apache.org)
- [ZeroMQ](https://zeromq.org)
- [Amazon SNS](https://aws.amazon.com/sns)
- [Google Pub/Sub](https://cloud.google.com/pubsub)
- [Azure Service Bus](https://azure.microsoft.com/en-in/services/service-bus)
- [IBM App Connect](https://www.ibm.com/in-en/cloud/app-connect)
- [Apache Camel](https://camel.apache.org)
- [Fuse ESB](https://www.redhat.com/en/technologies/jboss-middleware/fuse)
- [Amazon EventBridge](https://aws.amazon.com/eventbridge)
- [Greg Young](https://twitter.com/gregyoung)

## system-design-academy

Articles from The System Design Newsletter, fetched on 2026-12-27. "Public part only" means the rest is behind a sign-up or paywall and was not read.


### System design fundamentals

- [How Kafka Works](https://newsletter.systemdesign.one/p/how-kafka-works)
- [How Message Queues Work](https://newsletter.systemdesign.one/p/what-is-a-message-queue) (public part only)

## awesome-system-design-resources

Links opened on 2026-12-29. A few repeat links listed above.

### Asynchronous Communication

- [Pub/Sub](https://algomaster.io/learn/system-design/pub-sub)
- [Message Queues](https://algomaster.io/learn/system-design/message-queues)
- [Message Brokers](https://algomaster.io/learn/system-design/message-brokers)

### Architectural Patterns

- [Event-Driven Architecture](https://www.confluent.io/learn/event-driven-architecture/)

### System Design Tradeoffs

- [Batch vs Stream Processing](https://blog.algomaster.io/p/batch-processing-vs-stream-processing)
- [Synchronous vs. asynchronous communications](https://blog.algomaster.io/p/aec1cebf-6060-45a7-8e00-47364ca70761) (draft link; the topic is now part of Message Queues)
