# Sources (101 links)

Every link the nine source repos list for this topic, grouped as they group them. Availability was not checked, and some are old. Search this file by company or technology instead of reading it whole.

## system-design-primer

### Database > Source(s) and further reading: replication

- [Scalability, availability, stability, patterns](http://www.slideshare.net/jboner/scalability-availability-stability-patterns/)
- [Multi-master replication](https://en.wikipedia.org/wiki/Multi-master_replication)

### Database > Disadvantage(s): federation

- [server link](http://stackoverflow.com/questions/5145637/querying-data-by-joining-two-tables-in-two-database-on-different-servers)

### Database > Source(s) and further reading: federation

- [Scaling up to your first 10 million users](https://www.youtube.com/watch?v=kKjm4ehYiMs)

### Database > Disadvantage(s): sharding

- [consistent hashing](http://www.paperplanes.de/2011/12/9/the-magic-of-consistent-hashing.html)

### Database > Source(s) and further reading: sharding

- [The coming of the shard](http://highscalability.com/blog/2009/8/6/an-unorthodox-approach-to-database-design-the-coming-of-the.html)
- [Shard database architecture](https://en.wikipedia.org/wiki/Shard_(database_architecture) (not found, December 2026)
- [Consistent hashing](http://www.paperplanes.de/2011/12/9/the-magic-of-consistent-hashing.html)

## system-design-101

### cloud-distributed-systems (49)

- [Explaining 5 Unique ID Generators](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/explaining-5-unique-id-generators-in-distributed-systems.md)
- [Unique ID Generator](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/unique-id-generator.md)
- [Vertical vs Horizontal Partitioning](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/vertical-partitioning-vs-horizontal-partitioning.md)

### database-and-storage (47)

- [7 Must-Know Strategies to Scale Your Database](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/7-must-know-strategies-to-scale-your-database.md)
- [A Crash Course on Database Sharding](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/a-crash-course-in-database-sharding.md)
- [Change Data Capture: Key to Leverage Real-time Data](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/change-data-capture-key-to-leverage-real-time-data.md)
- [Consistent Hashing Explained](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/consistent-hashing.md)
- [How to Implement Read Replica Pattern](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/how-to-implement-read-replica-pattern.md)
- [Key Concepts to Understand Database Sharding](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/key-concepts-to-understand-database-sharding.md)
- [Read Replica Pattern](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/read-replica-pattern.md)
- [Top 4 Data Sharding Algorithms Explained](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/top-4-data-sharding-algorithms-explained.md)

### software-architecture (24)

- [Database Middleware](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/database-middleware.md)

## system-design

###  > **Chapter II**

- [Database Replication](https://github.com/karanpratapsingh/system-design#database-replication)
- [Sharding](https://github.com/karanpratapsingh/system-design#sharding)
- [Consistent Hashing](https://github.com/karanpratapsingh/system-design#consistent-hashing)
- [Database Federation](https://github.com/karanpratapsingh/system-design#database-federation)

## system-design-resources

### Database Replication

- [Database replication](https://dev.mysql.com/doc/refman/8.0/en/replication.html)
- [Netflix Data replication - Change Data Capture](https://netflixtechblog.com/dblog-a-generic-change-data-capture-framework-69351fb9099b)
- [LinkedIn Logging Usecases](https://engineering.linkedin.com/distributed-systems/log-what-every-software-engineer-should-know-about-real-time-datas-unifying) (not found, December 2026)
- [Uber Trillions of indexes in LedgerStore](https://www.uber.com/en-IN/blog/how-ledgerstore-supports-trillions-of-indexes)

## awesome-scalability

### Principle

- [How Sharding Works](https://medium.com/@jeeyoungk/how-sharding-works-b4dec46b3f6) (not found, December 2026)
- [Consistent Hashing](http://www.tom-e-white.com/2007/11/consistent-hashing.html)
- [Consistent Hashing: Algorithmic Tradeoffs](https://medium.com/@dgryski/consistent-hashing-algorithmic-tradeoffs-ef6b8e2fcae8)
- [Don’t be tricked by the Hashing Trick](https://booking.ai/dont-be-tricked-by-the-hashing-trick-192a6aae3087)
- [Uniform Consistent Hashing at Netflix](https://medium.com/netflix-techblog/distributing-content-to-open-connect-3e3e391d4dc9)

### Scalability > Relational Databases

- [Replication](https://docs.microsoft.com/en-us/sql/relational-databases/replication/types-of-replication)
- [Sharding](https://quabase.sei.cmu.edu/mediawiki/index.php/Shard_data_set_across_multiple_servers_(Range-based)

### Scalability > Relational Databases > Replication

- [MySQL Parallel Replication (4 parts) at Booking.com](https://medium.com/booking-com-infrastructure/evaluating-mysql-parallel-replication-part-4-annex-under-the-hood-eb456cf8b2fb)
- [Mitigating MySQL Replication Lag and Reducing Read Load at Github](https://githubengineering.com/mitigating-replication-lag-and-reducing-read-load-with-freno/)
- [Read Consistency with Database Replicas at Shopify](https://shopify.engineering/read-consistency-database-replicas)
- [Black-Box Auditing: Verifying End-to-End Replication Integrity between MySQL and Redshift at Yelp](https://engineeringblog.yelp.com/2018/04/black-box-auditing.html)
- [Partitioning Main MySQL Database at Airbnb](https://medium.com/airbnb-engineering/how-we-partitioned-airbnb-s-main-database-in-two-weeks-55f7e006ff21)
- [Herb: Multi-DC Replication Engine for Schemaless Datastore at Uber](https://eng.uber.com/herb-datacenter-replication/) (not found, December 2026)

### Scalability > Relational Databases > Sharding

- [Sharding MySQL at Pinterest](https://medium.com/@Pinterest_Engineering/sharding-pinterest-how-we-scaled-our-mysql-fleet-3f341e96ca6f)
- [Sharding MySQL at Twilio](https://www.twilio.com/engineering/2014/06/26/how-we-replaced-our-data-pipeline-with-zero-downtime)
- [Sharding MySQL at Square](https://medium.com/square-corner-blog/sharding-cash-10280fa3ef3b)
- [Sharding MySQL at Quora](https://www.quora.com/q/quoraengineering/MySQL-sharding-at-Quora)
- [Sharding Layer of Schemaless Datastore at Uber](https://eng.uber.com/schemaless-rewrite/) (not found, December 2026)
- [Sharding & IDs at Instagram](https://instagram-engineering.com/sharding-ids-at-instagram-1cf5a71e5a5c)
- [Sharding Postgres at Notion](https://www.notion.so/blog/sharding-postgres-at-notion)
- [Sharding Postgres at Figma](https://www.figma.com/blog/how-figmas-databases-team-lived-to-tell-the-scale/)
- [Solr: Improving Performance for Batch Indexing at Box](https://blog.box.com/blog/solr-improving-performance-batch-indexing/)
- [Geosharded Recommendations (3 parts) at Tinder](https://medium.com/tinder-engineering/geosharded-recommendations-part-3-consistency-2d2cb2f0594b)
- [Scaling Services with Shard Manager at Facebook](https://engineering.fb.com/production-engineering/scaling-services-with-shard-manager/)

## Links inside the source text

Links the repos mention in passing: product pages, definitions and further reading.

- [transactions](https://en.wikipedia.org/wiki/Database_transaction)
- [Shard database architecture](https://en.wikipedia.org/wiki/Shard_(database_architecture))
- [PostgreSQL](https://en.wikipedia.org/wiki/PostgreSQL)
- [materialized views](https://en.wikipedia.org/wiki/Materialized_view)
- [Denormalization](https://en.wikipedia.org/wiki/Denormalization)
- [books](https://www.amazon.com/s/ref=nb_sb_noss_2?url=search-alias%3Daps&field-keywords=sql+tuning)
- [ab](http://httpd.apache.org/docs/2.2/programs/ab.html)
- [slow query log](http://dev.mysql.com/doc/refman/5.7/en/slow-query-log.html)
- [improve search performance](http://stackoverflow.com/questions/1017239/how-do-null-values-affect-performance-in-a-database-search)
- [B-tree](https://en.wikipedia.org/wiki/B-tree)
- [query cache](https://dev.mysql.com/doc/refman/5.7/en/query-cache.html) (not found, December 2026)
- [performance issues](https://www.percona.com/blog/2016/10/12/mysql-5-7-performance-tuning-immediately-after-installation/)
- [Tips for optimizing MySQL queries](http://aiddroid.com/10-tips-optimizing-mysql-queries-dont-suck/)
- [Is there a good reason i see VARCHAR(255) used so often?](http://stackoverflow.com/questions/1217466/is-there-a-good-reason-i-see-varchar255-used-so-often-as-opposed-to-another-l)
- [lexicographic order](https://en.wikipedia.org/wiki/Lexicographical_order)
- [Key-value database](https://en.wikipedia.org/wiki/Key-value_database)
- [Disadvantages of key-value stores](http://stackoverflow.com/questions/4056093/what-are-the-disadvantages-of-using-a-key-value-table-over-nullable-columns-or)
- [Redis architecture](http://qnimate.com/overview-of-redis-architecture/) (not found, December 2026)
- [Memcached architecture](https://adayinthelifeof.nl/2011/02/06/memcache-internals/)
- [MongoDB](https://www.mongodb.com/mongodb-architecture)
- [CouchDB](https://blog.couchdb.org/2016/08/01/couchdb-2-0-architecture/)
- [DynamoDB](http://www.read.seas.harvard.edu/~kohler/class/cs239-w08/decandia07dynamo.pdf)
- [Document-oriented database](https://en.wikipedia.org/wiki/Document-oriented_database)
- [Elasticsearch architecture](https://www.elastic.co/blog/found-elasticsearch-from-the-bottom-up)
- [Bigtable](http://www.read.seas.harvard.edu/~kohler/class/cs239-w08/chang06bigtable.pdf)
- [HBase](https://www.edureka.co/blog/hbase-architecture/)
- [Cassandra](http://docs.datastax.com/en/cassandra/3.0/cassandra/architecture/archIntro.html)
- [SQL & NoSQL, a brief history](http://blog.grio.com/2015/11/sql-nosql-a-brief-history.html)
- [Graph database](https://en.wikipedia.org/wiki/Graph_database)
- [Neo4j](https://neo4j.com/)
- [FlockDB](https://blog.twitter.com/2010/introducing-flockdb)
- [Explanation of base terminology](http://stackoverflow.com/questions/3342497/explanation-of-base-terminology)
- [NoSQL databases a survey and decision guidance](https://medium.com/baqend-blog/nosql-databases-a-survey-and-decision-guidance-ea7823a822d#.wskogqenq)
- [Scalability](https://web.archive.org/web/20220602114024/https://www.lecloud.net/post/7994751381/scalability-for-dummies-part-2-database)
- [Introduction to NoSQL](https://www.youtube.com/watch?v=qI_g07C_Q5I)
- [NoSQL patterns](http://horicky.blogspot.com/2009/11/nosql-patterns.html)
- [SQL vs NoSQL differences](https://www.sitepoint.com/sql-vs-nosql-differences/)
- [Apache Cassandra](https://cassandra.apache.org)
- [Amazon DynamoDB](https://aws.amazon.com/dynamodb)

## system-design-academy

Articles from The System Design Newsletter, fetched on 2026-12-27. "Public part only" means the rest is behind a sign-up or paywall and was not read.


### System design case study

- [How Cloudflare Was Able to Support 55 Million Requests per Second With Only 15 Postgres Clusters](https://newsletter.systemdesign.one/p/postgresql-scalability)
- [This Is How Quora Shards MySQL to Handle 13+ Terabytes](https://newsletter.systemdesign.one/p/mysql-sharding)
- [Tumblr Shares Database Migration Strategy With 60+ Billion Rows](https://newsletter.systemdesign.one/p/how-to-migrate-a-mysql-database)
- [How YouTube Was Able to Support 2.49 Billion Users With MySQL](https://newsletter.systemdesign.one/p/vitess-mysql)

### System design fundamentals

- [Consistent Hashing](https://systemdesign.one/consistent-hashing-explained/)

## awesome-system-design-resources

Links opened on 2026-12-29. A few repeat links listed above.

### Core Concepts

- [Consistent Hashing](https://algomaster.io/learn/system-design/consistent-hashing)

### Database Fundamentals

- [Database Partitioning](https://algomaster.io/learn/system-design/database-partitioning)
- [Database Sharding](https://algomaster.io/learn/system-design/sharding)
- [Database Replication](https://algomaster.io/learn/system-design/database-replication)

### Asynchronous Communication

- [Change Data Capture (CDC)](https://algomaster.io/learn/system-design/change-data-capture-cdc)
