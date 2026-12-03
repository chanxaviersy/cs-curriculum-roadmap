# Data and Systems

The data engineering, distributed systems, and cloud area of the MSc catalogue. This is the area for people who want to build the infrastructure that everything else runs on.

```text
Storage and query   Advanced Database Systems
                    Big Data Management
                    Management of Complex Data Types
                    Advanced Topics in Data Science
                    Data Mining
Systems              Cluster and Cloud Computing
                    Network Data Analytics
                    Distributed Ledger and Blockchain Technology
                    Introduction to Web3 and Blockchain
                    Topic in Computer Network and Systems
```

## Advanced Database Systems

**What it is.** The research-level course on database internals: storage engines, query processing, and the design decisions behind modern systems.

**What you should be able to do afterwards.**
- Explain how a storage engine turns a record into bytes and back
- Compare LSM trees and B+ trees for different workloads
- Design a query execution strategy and read a query plan critically
- Implement the core of a database from scratch

**Core topics.**
- Storage: pages, slotted pages, tuple layout, compression
- Buffer management: replacement policies, pinning
- B+ trees: structure, concurrency, and search
- LSM trees: compaction, bloom filters, and read amplification
- Index types: hash, bitmap, covering, clustered, partial
- Query execution: iterator model, materialisation, and pipelining
- Join algorithms: nested loop, sort-merge, hash join, and their cost models
- Query optimisation: plan space, heuristics, dynamic programming, cardinality estimation
- Transactions and concurrency control in detail
- Recovery: WAL, ARIES, and checkpointing
- Distributed transactions and two-phase commit
- Workload-aware database design

**Hands-on exercise.** Implement a buffer pool with a clock replacement policy and a B+ tree with concurrent access, then build a query executor for a small SQL subset with cost-based join ordering. This is essentially the CMU BusTub project, and it is the single most valuable database exercise available.

**Resources.**
- [CMU 15-445/645 Intro to Database Systems](https://15445.courses.cs.cmu.edu/fall2026/schedule.html) — slides, notes, videos
- [CMU 15-445 (Spring 2025)](https://15445.courses.cs.cmu.edu/spring2025/schedule.html)
- [CMU 15-445 Project: BusTub](https://15445.courses.cs.cmu.edu/fall2026/project1/)
- [BusTub educational DBMS on GitHub](https://github.com/cmu-db/bustub)
- [Database System Concepts](https://15445.courses.cs.cmu.edu/fall2026/) — the standard textbook, with the course schedule that shows how it is actually taught
- [CMU 15-795 Advanced Database Systems](https://www.cs.cmu.edu/~15721-f25/)

## Big Data Management

**What it is.** Managing data that does not fit on one machine, with emphasis on the storage formats and query engines that made that tractable.

**What you should be able to do afterwards.**
- Explain why columnar formats changed analytics
- Describe how a distributed query engine executes a join across machines
- Choose between batch and streaming for a given problem
- Build a pipeline that is fault tolerant

**Core topics.**
- Distributed storage: HDFS, object stores, and their consistency models
- Data formats: row versus columnar, Parquet, ORC, Arrow, Avro
- Compression in analytics: RLE, dictionary, bitpacking, ZSTD
- MapReduce and the dataflow execution model
- Spark: RDDs, DataFrames, Catalyst, and the Catalyst optimiser
- Shuffle, exchange, and data skew
- Streaming systems: Kafka, Flink, and exactly-once semantics
- Lakehouse architectures and open table formats
- Query engines: Trino, Presto, DuckDB, ClickHouse
- Cost-based optimisation in distributed settings
- Data engineering practice: partitioning, bucketing, compaction

**Hands-on exercise.** Write a query engine over Parquet files: implement predicate pushdown, projection pushdown, and a hash aggregation. Then run the same workload on your engine and on DuckDB, and explain the performance difference in terms of the optimisations each one applied.

**Resources.**
- [CMU 15-445 lectures on storage and execution](https://15445.courses.cs.cmu.edu/fall2026/schedule.html)
- [DuckDB architecture](https://www.duckdb.org/2026/11/10/ducks-in-a-column) — a very readable modern engine
- [Apache Arrow documentation](https://arrow.apache.org/docs/)
- [Parquet format documentation](https://parquet.apache.org/docs/)
- [Spark: The Definitive Guide (free chapters)](https://www.oreilly.com/library/view/spark-the-definitive/9781492050032/)
- [Flink documentation](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/overview/)
- [Designing Data-Intensive Applications (free excerpts)](https://dataintensive.net/)

## Management of Complex Data Types

**What it is.** Data that does not fit neatly into rows and columns: graphs, vectors, time series, geospatial data, and documents. The course on the awkward data problems.

**What you should be able to do afterwards.**
- Choose a data model that fits the access pattern
- Work with a graph database and write graph queries
- Handle vector search and understand its index structures
- Build an embedding pipeline and know its operational cost

**Core topics.**
- The relational model's limits
- Semi-structured and document data
- Graph data models: property graphs, RDF, and the tradeoffs
- Graph algorithms: traversal, centrality, community detection
- Graph storage: adjacency lists, compressed sparse row
- Query languages for graphs: GQL, openCypher, Gremlin, SPARQL
- Vector data and similarity search
- Vector index structures: HNSW, IVF, and the recall-latency tradeoff
- Time-series data: windowing, downsampling, retention
- Geospatial data: spatial indexing, R-trees, and coordinate systems
- Polyglot persistence and why one database rarely fits
- Data integration and schema evolution

**Hands-on exercise.** Build a vector search engine from scratch: an HNSW index over embeddings, with a recall benchmark against brute-force search. Then expose it behind an API and build a semantic search over a document collection.

**Resources.**
- [Neo4j GQL documentation](https://neo4j.com/docs/cypher-manual/current/)
- [Gremlin documentation](https://tinkerpop.apache.org/docs/current/reference/)
- [Faiss documentation](https://faiss.ai/) — vector search
- [Pinecone ANN benchmarks](https://ann-benchmarks.com/) — the reference benchmark suite
- [Elasticsearch reference](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html)
- [Database System Concepts](https://15445.courses.cs.cmu.edu/)

## Cluster and Cloud Computing

**What it is.** Running systems at scale on rented infrastructure. The course that covers scheduling, elasticity, and the failure modes that only appear when you have thousands of machines.

**What you should be able to do afterwards.**
- Explain how a cluster scheduler places work and why it makes the choices it does
- Design an autoscaling policy and know its failure modes
- Build a system that degrades gracefully instead of falling over
- Apply cost-aware design

**Core topics.**
- Cluster architectures: nodes, racks, datacentres, and the network between them
- Scheduling: FIFO, fair share, Gang scheduling, and priority
- Resource managers and workload managers
- Virtualisation and containers: the difference and when each applies
- Cloud service models: IaaS, PaaS, SaaS, and serverless
- Elasticity and autoscaling: policies, warm-up, and oscillation
- Load balancing and traffic management
- Reliability engineering: failure domains, redundancy, and blast radius
- Microservices architecture and the operational consequences
- Serverless: cold starts, state, and cost
- Cost optimisation and the FinOps model
- Multi-cloud and portability
- Serverless edge computing

**Hands-on exercise.** Deploy a containerised service to a cluster, configure autoscaling, then deliberately induce failures: kill nodes, throttle the network, saturate a dependency. Document how the system degraded and redesign it to degrade gracefully. Then produce a cost estimate and reduce it.

**Resources.**
- [MIT 6.172 Performance Engineering of Software Systems](https://ocw.mit.edu/courses/6-172-performance-engineering-of-software-systems-fall-2018/)
- [Kubernetes documentation](https://kubernetes.io/docs/home/)
- [Kubernetes the Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way) — free, for understanding the internals
- [Designing Data-Intensive Applications](https://dataintensive.net/) — the essential book
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
- [Site Reliability Engineering (free)](https://sre.google/books/)

---

**Continue reading.** [Structure and Streams](../structure/) · [Financial Computing and Web3](../fintech-web3/) · [Projects](../../projects/)
