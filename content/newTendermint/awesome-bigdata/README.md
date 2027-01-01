# Track Awesome Bigdata Updates Daily

A curated list of awesome big data frameworks, ressources and other awesomeness.

[🏠 Home](/README.md) · [🔍 Search](https://www.trackawesomelist.com/search/) · [🔥 Feed](https://www.trackawesomelist.com/newTendermint/awesome-bigdata/rss.xml) · [📮 Subscribe](https://trackawesomelist.us17.list-manage.com/subscribe?u=d2f0117aa829c83a63ec63c2f&id=36a103854c) · [❤️  Sponsor](https://github.com/sponsors/theowenyoung) · [😺 newTendermint/awesome-bigdata](https://github.com/oxnr/awesome-bigdata) · ⭐ 15K · 🏷️ Big Data

[ Daily / [Weekly](/content/newTendermint/awesome-bigdata/week/README.md) / [Overview](/content/newTendermint/awesome-bigdata/readme/README.md) ]

## [Jan 01, 2027](/content/2027/01/01/README.md)

### Document Data Model

*   [OliviaDB (⭐58)](https://github.com/OliviaDB/oliviadb) - open-source hierarchical database that stores each record as a tree and reads it in one call, with serializable transactions and field-level access rules.

### Graph Data Model

*   [TerminusDB (⭐3.5k)](https://github.com/terminusdb/terminusdb) - the open-source knowledge graph database with git-like version control.

### Columnar Databases

*   [LynxDB (⭐511)](https://github.com/lynxbase/lynxdb) - S3-native search and columnar analytics database for logs and unstructured data, with PPL, SQL and LogSQL query frontends.

### SQL-like processing

*   [QueryFlux (⭐172)](https://github.com/lakeops-org/queryflux) - open-source SQL proxy and router written in Rust that puts one endpoint in front of Trino, DuckDB, StarRocks, Athena, ClickHouse, and other engines, and translates between SQL dialects.

### Data Ingestion

*   [FileFeed](https://www.filefeed.io) - hosted SFTP ingestion as a service that maps recurring CSV and Excel files to a schema and delivers JSON by webhook and API.

### Data Quality and Observability

*   [FeedLatch (⭐0)](https://github.com/kinglongxxx/feedlatch) - open-source JavaScript checks for repeated supplier CSV snapshots, missing SKUs, stockouts and large price changes before ingestion.
*   [LakeOps](https://lakeops.dev) - managed control plane for Apache Iceberg tables that monitors table health and runs compaction, snapshot expiry, manifest rewrites, and orphan file cleanup.
*   [shopify-csv-preflight (⭐0)](https://github.com/ww1049282751/shopify-csv-preflight) - zero-dependency Node.js CLI preflight validator for Shopify & WooCommerce supplier CSVs that catches Excel 1.23E+11 scientific-notation barcodes, stripped leading zeros, European comma decimals, UTF-8 BOM header drift, formula injection, and duplicate SKUs.

### Machine Learning

*   [DataVec (⭐14k)](https://github.com/deeplearning4j/deeplearning4j/tree/master/datavec) - A vectorization and data preprocessing library for deep learning in Java and Scala. Part of the Deeplearning4j ecosystem.
*   [ND4J (⭐14k)](https://github.com/deeplearning4j/deeplearning4j/tree/master/nd4j) - A matrix library for the JVM. Numpy for Java.

### Security

*   [RowFence (⭐0)](https://github.com/NGrey9/rowfence) - local-first zero-dependency PostgreSQL and Supabase Row-Level Security (RLS) static policy auditor, 4x4 multi-tenant access matrix simulator, zero-downtime migration gate, and pgTAP test generator (Node.js 24, MIT).

### Business Intelligence

*   [FinHot](https://finhot.wangdada8208.xyz/en) - free, anonymous read-only bilingual (EN/ZH) financial and tech market intelligence platform with clustered hot topics, daily/weekly/monthly briefings, REST API v1 (OpenAPI 3.1), bilingual RSS feeds, and a zero-key remote MCP server.
*   [hypequery](https://hypequery.com) - open-source semantic layer for ClickHouse: define metrics and tenant rules once in TypeScript or Python (beta), then use them in APIs, dashboards and AI agents.
*   [QueryGlow](https://queryglow.com/) - self-hosted web SQL client for browsing and querying TimescaleDB, CockroachDB and PostgreSQL databases.

### Data Visualization

*   [Neo.mjs (⭐3.4k)](https://github.com/neomjs/neo) - MIT-licensed JavaScript application engine with row and column virtualization, worker-owned data stores, and native multi-window dashboards; see the [50,000-record DevIndex](https://neomjs.com/devindex/).

## [Dec 25, 2026](/content/2026/12/25/README.md)

### Data Ingestion

*   [Filament (⭐386)](https://github.com/galaxy-io/filament) - open source data replication engine written in Go that moves data between databases, APIs, queues and warehouses using full, incremental or change data capture (CDC) replication, with durable checkpoints and batch verification.

### Data Quality and Observability

*   [quorumproof-verify (⭐0)](https://github.com/Quorum-Proof/quorumproof-verify) - open-source Python 3.10+ CLI and offline stdio MCP server for exact-decimal .NET vs SQL Server rounding tie-outs across CSV/TSV/JSON batches, multiset duplicate-row reconciliation, and SHA-256/Ed25519 release artifact verification.

### Business Intelligence

*   [DbSchema](https://dbschema.com/) - desktop SQL client and database design tool that draws ER diagrams from warehouses and databases such as Snowflake, Redshift, ClickHouse and Hive.
*   [Maestro B2B Ad Library](https://maestrogtm.com/b2b-ad-library/) - searchable LinkedIn and Meta ad archive with weekly counts of distinct ads and median run times by advertiser.
*   [schemagate (⭐130)](https://github.com/ashishsinha1602/schemagate) - picks the few tables (and the joins between them) a question needs from a large schema, so text-to-SQL prompts stay small, with role-based table and column access rules. Python library, MCP server and CLI.

## [Dec 18, 2026](/content/2026/12/18/README.md)

### Distributed Filesystem

*   [s3-orchestrator (⭐95)](https://github.com/afreidah/s3-orchestrator) - storage orchestration layer that places, replicates and moves data across S3-compatible providers behind one S3 endpoint, with read failover, per-provider quotas, and optional compression and encryption.

### Columnar Databases

*   [Databend (⭐9.5k)](https://github.com/databendlabs/databend) - open-source cloud data warehouse written in Rust that stores data on object storage (S3, GCS, Azure Blob) and scales compute separately.

### Vector Databases

*   [Infino (⭐241)](https://github.com/infino-ai/infino) - open-source embedded library for BM25, vector and SQL search, with the index stored inside standard Parquet files on local disk or object storage.

### Data Ingestion

*   [CocoIndex (⭐12k)](https://github.com/cocoindex-io/cocoindex) - open-source incremental data transformation framework for AI: declare in Python how sources map to vector indexes, databases, and knowledge graphs, and a Rust engine keeps them in sync, reprocessing only what changed.

### Data Quality and Observability

*   [CAT by justcat.it](https://justcat.it) - data quality toolkit for data teams: shared tests for databases, BI models and files, run from a desktop app, the command line or a pipeline, and written by people or coding agents.
*   [market-data-sanity-checker (⭐6)](https://github.com/pacocartones/market-data-sanity-checker) - open-source CLI, TypeScript library and GitHub Action with 39 built-in data quality rules for daily market data (prices, volumes, splits, dividends, fundamentals), a 0-100 score and cross-source comparison.

### Business Intelligence

*   [Improvado AI Agent](https://improvado.io/products/ai-agent) - Hosted marketing analytics for comparing campaign performance and building dashboards from connected advertising and analytics data.

### Data Visualization

*   [IceGraph (⭐26)](https://github.com/YanivZalach/IceGraph) - read-only Apache Iceberg debugger that shows table metadata, snapshots, manifests, and data files as an interactive graph, using Spark Connect, DuckDB, or PyIceberg.

## [Nov 13, 2026](/content/2026/11/13/README.md)

### Distributed Tracing Platform

*   [Zipkin](https://zipkin.io/) - Zipkin is a distributed tracing system. It helps gather timing data needed to troubleshoot latency problems in service architectures. Features include both the collection and lookup of this data.

### SQL-like processing

*   [Opteryx](https://opteryx.app/) - hosted single-node SQL engine that queries Parquet and JSONL files where they live (GCS, S3, HTTP), with Iceberg and PostgreSQL sources.
*   [Timeplus Proton (⭐2.3k)](https://github.com/timeplus-io/proton) - streaming SQL engine in a single C++ binary, powered by ClickHouse, for streaming ETL, windowed aggregations, joins and materialized views over Kafka and other sources.

### Interesting Readings

*   [WebSocket fan-out with Redis pub/sub](https://sifting.io/blog/websocket-fan-out-redis-pub-sub-one-market-data-connection) - Practical guide to sharing one upstream data stream across services, with subscription budgets, last-value caching and reconnect handling.

## [Nov 06, 2026](/content/2026/11/06/README.md)

### Distributed Programming

*   [CardinalityEstimation (⭐100)](https://github.com/saguiitay/CardinalityEstimation) - C# library for approximate distinct counting with HyperLogLog and mergeable estimators for partitioned data.

### Data Ingestion

*   [Hydra ETL (⭐8)](https://github.com/bejaouibechir/Hydra) - open-source declarative ETL engine: pipelines are YAML files validated before they run, executed with pandas or DuckDB, from a CLI, a REST API or a visual editor.

### Data Quality and Observability

*   [Data Contract CLI](https://cli.datacontract.com) - open-source CLI for testing data in Spark, Databricks, Snowflake, BigQuery, Kafka and other sources against data contracts in the Open Data Contract Standard (ODCS).

### Business Intelligence

*   [MAD Designer (⭐4)](https://github.com/mthomason/MAD) - open-source ad-hoc SQL query builder, banded report designer, and headless rendering engine for PostgreSQL, MySQL/MariaDB, SQL Server, and SQLite.

## [Oct 30, 2026](/content/2026/10/30/README.md)

### Graph Data Model

*   [AgensGraph (⭐1.5k)](https://github.com/skaiworldwide-oss/agensgraph) - multi-model graph database based on PostgreSQL with SQL, openCypher and ISO GQL.

### Data Quality and Observability

*   [Dex (⭐169)](https://github.com/exmergo/dex) - open-source agent skills for analytics engineering that profile warehouse tables read-only, flag PII and grain problems, verify joins, and detect schema, volume, and grain drift in dbt projects.

### Business Intelligence

*   [Better Analyst](https://betteranalyst.com/) - AI data analyst that connects GA4, Sheets, SQL and BigQuery, answers questions in plain English with the SQL/Python shown, and builds dashboards and scheduled reports.

## [Oct 23, 2026](/content/2026/10/23/README.md)

### Data Quality and Observability

*   [DataOps TestGen (⭐83)](https://github.com/DataKitchen/dataops-testgen) - open-source data quality tool that profiles tables, generates tests from the profiling results, and monitors freshness, volume, and schema, with a web UI.

## [Oct 21, 2026](/content/2026/10/21/README.md)

### Distributed Tracing Platform

*   [Jaeger](https://www.jaegertracing.io/) - Jaeger: open source, distributed tracing platform for monitor and troubleshoot workflows in complex distributed systems

### Columnar Databases

*   [KoldStore (⭐6)](https://github.com/kalamdb/koldstore) - experimental PostgreSQL tiered-storage extension that moves historical rows to Parquet and queries supported hot and cold data through the original table; not production-ready.

### Data Ingestion

*   [Datanika](https://datanika.io) - open-source ELT platform pairing dlt extract-and-load with dbt-core transformations, plus scheduling and run history in one self-hosted UI.
*   [OLake (⭐2.8k)](https://github.com/datazip-inc/olake) - Open-source replication of Postgres, MySQL, MongoDB, Oracle, SQL Server, DB2, Kafka and S3 into Apache Iceberg, with CDC and table maintenance. Written in Go.

### Benchmarking

*   [HiBench Next (⭐1)](https://github.com/mgarralda/HiBench-Next) - Modernized HiBench suite for reproducible Apache Spark benchmarking, featuring 24 Scala/PySpark workloads, Web UI, REST API, and CLI.
*   [DeathStarBench (⭐973)](https://github.com/delimitrou/DeathStarBench) - Open-source benchmark suite for cloud microservices.
*   [CloudSuite (⭐239)](https://github.com/parsa-epfl/cloudsuite) - A Benchmark Suite for Cloud Services.
*   [YCSB (⭐5.2k)](https://github.com/brianfrankcooper/YCSB) - Yahoo! Cloud Serving Benchmark
*   [TailBench](https://tailbench.csail.mit.edu/) - TailBench: A Benchmark Suite and Evaluation Methodology for Latency-Critical Applications
*   [SProBench (⭐2)](https://github.com/apurvkulkarni7/SProBench) - SProBench: Stream Processing Benchmark for High Performance Computing

### Applications

*   [TradeData](https://tradedata.io) - API for customs, shipment and international trade data, supporting supply-chain and market analysis.

### Search engine and framework

*   [Manticore Search (⭐12k)](https://github.com/manticoresoftware/manticoresearch) - open-source search database for full-text, vector, and hybrid search with real-time indexing and SQL.

### Business Intelligence

*   [Beekeeper Studio](https://www.beekeeperstudio.io/) - cross-platform SQL client for querying and exploring analytical databases and warehouses like ClickHouse, BigQuery, Redshift, and DuckDB.
*   [DAC (⭐812)](https://github.com/bruin-data/dac) - dashboard-as-code tool defining dashboards in YAML and TSX, with a built-in semantic layer.

### Data Visualization

*   [FlexViz (⭐86)](https://github.com/flex-analytics/flexviz) - open-source Python library for interactive cross-filter dashboards on large datasets, answering each zoom and selection with a lazy Polars aggregation instead of sending rows to the browser.

## [Jul 31, 2026](/content/2026/07/31/README.md)

### SQL-like processing

*   [chDB (⭐2.9k)](https://github.com/chdb-io/chdb) - in-process OLAP SQL engine powered by ClickHouse, callable from Python with native pandas/Arrow DataFrame interop.

### Vector Databases

*   [Zvec (⭐16k)](https://github.com/alibaba/zvec) - open-source, in-process vector database for dense, sparse, and hybrid similarity search.

### Data Ingestion

*   [Duckle (⭐1.6k)](https://github.com/slothflowlabs/duckle) - open-source visual ETL/ELT platform built on DuckDB with connectors, data quality checks, and lineage.

## [May 19, 2026](/content/2026/05/19/README.md)

### Frameworks

*   [Numaflow (⭐2.8k)](https://github.com/numaproj/numaflow) - Kubernetes-native stream processing platform.

### Distributed Programming

*   [Apache Gearpump](https://gearpump.github.io/gearpump/) - real-time big data streaming engine based on Akka.

### Distributed Filesystem

*   [JuiceFS (⭐15k)](https://github.com/juicedata/juicefs) - distributed POSIX file system built on object storage.

### Graph Data Model

*   [ArcadeDB](https://arcadedb.com/) - multi-model database with graph, document, key-value, time-series and vector support.
*   [Facebook TAO](https://engineering.fb.com/2013/06/25/core-infra/tao-the-power-of-the-graph/) - TAO is the distributed data store that is widely used at Facebook to store and serve the social graph.
*   [Nebula Graph](https://www.nebula-graph.io/) - distributed graph database for large-scale graphs with low-latency queries.

### Columnar Databases

*   [ClickHouse](https://clickhouse.com/) - an open-source column-oriented database management system that allows generating analytical data reports in real time.

### NewSQL Databases

*   [Pivotal GemFire XD](https://gemfire.docs.pivotal.io/93/gemfire/getting_started/gemfire_overview.html) - Low-latency, in-memory, distributed SQL data store. Provides SQL interface to in-memory table data, persistable in HDFS.

### Time-Series Databases

*   [M3DB](https://m3db.io/) - a distributed time series database that can be used for storing realtime metrics at long retention.

### Lakehouse Table Formats

*   [Apache Hudi](https://hudi.apache.org/) - open data lakehouse platform and table format for high-throughput incremental data pipelines.
*   [Apache Iceberg](https://iceberg.apache.org/) - open table format for huge analytic datasets with schema evolution, hidden partitioning, and time travel.
*   [Apache Paimon](https://paimon.apache.org/) - lake format for building real-time lakehouse architectures with Flink and Spark.
*   [Apache XTable](https://xtable.apache.org/) - incubating Apache project for interoperability across lakehouse table formats.
*   [Delta Lake](https://delta.io/) - open-source storage framework for building lakehouse architectures on data lakes.

### SQL-like processing

*   [Apache Doris](https://doris.apache.org/) - real-time analytical database for high-concurrency SQL analytics, search, and warehousing.
*   [DuckDB](https://duckdb.org/) - in-process analytical SQL database for local analytics over files, data lakes, and data frames.
*   [rawquery](https://rawquery.dev/) - managed lakehouse query service using DuckDB over Apache Iceberg tables on object storage.
*   [StarRocks](https://www.starrocks.io/) - high-performance MPP SQL engine for real-time analytics and lakehouse queries.
*   [Trino](https://trino.io/) - distributed SQL query engine for querying large datasets across heterogeneous data sources.

### Vector Databases

*   [Chroma](https://www.trychroma.com/) - open-source embedding database for AI applications.
*   [Infinity (⭐4.8k)](https://github.com/infiniflow/infinity) - AI-native database for hybrid vector, sparse vector, tensor, full-text, and structured search.
*   [LanceDB](https://www.lancedb.com/) - open-source embedded vector database built on the Lance columnar format.
*   [Milvus (⭐47k)](https://github.com/milvus-io/milvus) - open-source vector database for scalable similarity search.
*   [Qdrant](https://qdrant.tech/) - vector database and similarity search engine with REST, gRPC, and client SDKs.
*   [Weaviate](https://weaviate.io/) - open-source vector database for semantic search with structured filtering.

### Data Ingestion

*   [Airbyte](https://airbyte.com/) - open-source data movement platform for ELT pipelines and connector-based replication.
*   [Apache SeaTunnel](https://seatunnel.apache.org/) - high-performance, distributed data integration platform for batch and streaming synchronization.
*   [Bruin (⭐1.8k)](https://github.com/bruin-data/bruin) - end-to-end data pipeline tool combining ingestion, transformations, and data quality checks.
*   [DataRaven](https://dataraven.io/) - managed cloud object storage transfers for data ingestion workflows.
*   [DBConvert Streams](https://streams.dbconvert.com/cdc-replication/) - self-hosted CDC replication and database migration tool.
*   [Debezium](https://debezium.io/) - open-source distributed platform for change data capture.
*   [Flink CDC](https://nightlies.apache.org/flink/flink-cdc-docs-stable/) - streaming data integration tool powered by Apache Flink.
*   [Graylog](https://www.graylog.org/) - log management platform for collecting, storing, searching, and alerting on machine data.
*   [Hevo](https://hevodata.com/) - managed data pipeline platform for moving data from databases, SaaS apps, cloud storage, SDKs, and streaming services.
*   [Hightouch](https://hightouch.com/) - reverse ETL platform for syncing warehouse data into business applications.
*   [ingestr (⭐4.1k)](https://github.com/bruin-data/ingestr) - CLI tool for copying data between sources and destinations.
*   [Metricbeat](https://www.elastic.co/beats/metricbeat) - lightweight shipper for system and service metrics.

### Data Quality and Observability

*   [DataKitchen Open Source Data Observability](https://docs.datakitchen.io/observability/get-started/) - open-source data observability for monitoring data journeys, data quality, and pipeline events.
*   [Great Expectations](https://greatexpectations.io/) - open-source framework for validating, documenting, and testing data quality.
*   [OpenLineage](https://openlineage.io/) - open standard and reference implementation for collecting lineage metadata from data pipelines.
*   [Soda Core](https://docs.soda.io/soda-core/overview-main.html) - open-source Python library and CLI for data quality tests.

### Machine Learning

*   [Aim (⭐6.3k)](https://github.com/aimhubio/aim) - open-source AI metadata tracker for experiments and training runs.
*   [isolation-forest (⭐268)](https://github.com/linkedin/isolation-forest) - distributed Spark and Scala implementation of isolation forest for unsupervised outlier detection.
*   [Neptune](https://neptune.ai/) - experiment tracking and model registry for research and production machine learning teams.

### Benchmarking

*   [Apache JMeter](https://jmeter.apache.org/) - load testing tool for measuring performance of services and distributed systems.

### Security

*   [FileShot (⭐32)](https://github.com/FileShot/FileShotZKE) - zero-knowledge encrypted file transfer for sharing large datasets.

### System Deployment

*   [Terraform](https://www.terraform.io/) - infrastructure as code tool for provisioning and managing cloud and on-premises infrastructure.

### Applications

*   [Gigasheet](https://www.gigasheet.com/) - cloud spreadsheet for exploring and analyzing large datasets.

### Business Intelligence

*   [Query.me](https://query.me/) - collaborative SQL notebooks for querying, scheduling, and sharing reporting workflows.
*   [Datapallas](https://datapallas.com/) - BI and data platform with AI exploration, dashboards, and pixel-perfect report generation; formerly ReportBurster.

### Data Visualization

*   [Flexmonster Pivot Table & Charts](https://www.flexmonster.com/) - JavaScript component for pivot tables, charts, and web reporting.
*   [WebDataRocks](https://www.webdatarocks.com/) - free web pivot table component for embedding analytics in applications.

### Books / Streaming

*   [Fusion in Action](https://www.manning.com/books/fusion-in-action-cx) - Fusion in Action teaches you to build a full-featured data analytics pipeline, including document and data search and distributed data clustering.
*   [Data Analysis with Python and PySpark](https://www.manning.com/books/data-analysis-with-python-and-pyspark) - tutorial for using PySpark to build data-driven applications at scale.
*   [Data Pipelines with Apache Airflow](https://www.manning.com/books/data-pipelines-with-apache-airflow) - practical guide to building and maintaining data pipelines with Airflow.

### Data Visualization / Graph Based approach

*   Data Annotation and Labeling Tools [awesome-open-data-annotation (⭐737)](https://github.com/zenml-io/awesome-open-data-annotation).

## [Feb 06, 2026](/content/2026/02/06/README.md)

### Graph Data Model

*   [Actionbase (⭐230)](https://github.com/kakao/actionbase) - a database for user interactions (likes, views, follows) with precomputed reads, supports HBase.

## [Nov 27, 2025](/content/2025/11/27/README.md)

### Data Ingestion

*   [Estuary](https://estuary.dev) - SaaS platform based on Gazette with plug-and-play connectors.

### Benchmarking

*   [Estuary Benchmark Report (⭐3)](https://github.com/estuary/estuary-warehouse-benchmark) - reproducible, vendor-neutral data warehouse benchmark.

## [Feb 14, 2025](/content/2025/02/14/README.md)

### Applications

*   [Comet](https://www.comet.com/site/) - Comet provides an end-to-end model evaluation platform for AI developers, with best in class LLM evaluations, experiment tracking, and production monitoring.
*   [Opik](https://www.comet.com/site/products/opik/) - Debug, evaluate, and monitor your LLM applications, RAG systems, and agentic workflows with comprehensive tracing, automated evaluations, and production-ready dashboards.

### Business Intelligence

*   [Lightdash (⭐6.3k)](https://github.com/lightdash/lightdash) - The open source Looker alternative built on dbt

## [May 31, 2023](/content/2023/05/31/README.md)

### Data Ingestion

*   [Zilla (⭐1.7k)](https://github.com/aklivity/zilla) - An API gateway built for event-driven architectures and streaming that supports standard protocols such as HTTP, SSE, gRPC, MQTT and the native Kafka protocol.

### Benchmarking

*   [UCSB (⭐58)](https://github.com/unum-cloud/ucsb) - extended Yahoo Cloud Serving Benchmark for NoSQL databases.

### Applications

*   [Substation (⭐411)](https://github.com/brexhq/substation) - Substation is a cloud native data pipeline and transformation toolkit written in Go.

## [Oct 01, 2021](/content/2021/10/01/README.md)

### Time-Series Databases

*   [InfluxDB](https://www.influxdata.com/) - a time series database with optimised IO and queries, supports pgsql and influx wire protocols.
*   [QuestDB](https://questdb.io/) - high-performance, open-source SQL database for applications in financial services, IoT, machine learning, DevOps and observability.

## [Mar 24, 2021](/content/2021/03/24/README.md)

### Internet of things and sensor data

*   [Ably](https://ably.com/) - Pub/sub messaging platform for IoT

## [Mar 11, 2021](/content/2021/03/11/README.md)

### Data Ingestion

*   [Census](https://getcensus.com/) - A reverse ETL product that let you sync data from your data warehouse to SaaS Applications. No engineering favors required—just SQL.

### Data Visualization

*   [Dekart](https://dekart.xyz/) - Large scale geospatial analytics for Google BigQuery based on Kepler.gl.

## [Mar 01, 2021](/content/2021/03/01/README.md)

### Frameworks

*   [Smooks (⭐421)](https://github.com/smooks/smooks) - An extensible Java framework for building XML and non-XML (CSV, EDI, Java, etc...) streaming applications.

## [Feb 11, 2021](/content/2021/02/11/README.md)

### Scheduling

*   [Cronicle (⭐5.9k)](https://github.com/jhuckaby/Cronicle) - Distributed, easy to install, NodeJS based, task scheduler

### Data Visualization

*   [Dash (⭐25k)](https://github.com/plotly/dash) - Analytical Web Apps for Python, R, Julia, and Jupyter. Built on top of plotly, no JS required

## [Feb 06, 2021](/content/2021/02/06/README.md)

### Data Visualization / Graph Based approach

*   [Google Bigtable (⭐55)](https://github.com/zrosenbauer/awesome-bigtable).

## [Feb 02, 2021](/content/2021/02/02/README.md)

### Business Intelligence

*   [Count](https://count.co) - notebook-based anlytics and visualisation platform using SQL or drag-and-drop.

## [Jan 01, 2021](/content/2021/01/01/README.md)

### Machine Learning

*   [Shapley (⭐228)](https://github.com/benedekrozemberczki/shapley) - A data-driven framework to quantify the value of classifiers in a machine learning ensemble.

## [Dec 17, 2020](/content/2020/12/17/README.md)

### Applications

*   [HASH](https://hash.ai) - open source simulation and visualization platform.

## [Nov 17, 2020](/content/2020/11/17/README.md)

### Machine Learning

*   [PyTorch Geometric Temporal (⭐3k)](https://github.com/benedekrozemberczki/pytorch_geometric_temporal) - a temporal extension library for PyTorch Geometric .

## [Nov 05, 2020](/content/2020/11/05/README.md)

### Books / Streaming

*   [Azure Data Engineering](https://www.manning.com/books/azure-data-engineering) - A book about data engineering in general and the Azure platform specifically

## [Oct 02, 2020](/content/2020/10/02/README.md)

### Key-value Data Model

*   [Graviton (⭐423)](https://github.com/deroproject/graviton) - a simple, fast, versioned, authenticated, embeddable key-value store database in pure Go(lang).

## [Sep 17, 2020](/content/2020/09/17/README.md)

### Videos

*   [Elasticsearch 7 and Elastic Stack](https://www.manning.com/livevideo/elasticsearch-7-and-elastic-stack) - LiveVideo tutorial that covers searching, analyzing, and visualizing big data on a cluster with Elasticsearch, Logstash, Beats, Kibana, and more.

## [Sep 16, 2020](/content/2020/09/16/README.md)

### Scheduling

*   [Dagster (⭐17k)](https://github.com/dagster-io/dagster) - a data orchestrator for machine learning, analytics, and ETL.

## [Aug 24, 2020](/content/2020/08/24/README.md)

### Videos

*   [Data warehouse schema design - dimensional modeling and star schema](https://snir.dev/talks/data-warehouse-schema-design) - Introduction to schema design for data warehouse using the star schema method.

## [Aug 19, 2020](/content/2020/08/19/README.md)

### SQL-like processing

*   [Invantive SQL](https://documentation.invantive.com/2017R2/invantive-sql-grammar/invantive-sql-grammar-17.30.html) - SQL engine for online and on-premise use with integrated local data replication and 70+ connectors.

## [Aug 07, 2020](/content/2020/08/07/README.md)

### SQL-like processing

*   [Materialize (⭐6.4k)](https://github.com/materializeinc/materialize) - is a streaming database for real-time applications using SQL for queries and supporting a large fraction of PostgreSQL.

## [Jul 18, 2020](/content/2020/07/18/README.md)

### Key-value Data Model

*   [GhostDB (⭐754)](https://github.com/jakekgrog/GhostDB) - a distributed, in-memory, general purpose key-value data store that delivers microsecond performance at any scale.

### Data Ingestion

*   [Apache Pulsar (⭐15k)](https://github.com/apache/pulsar) - a distributed pub-sub messaging platform with a very flexible messaging model and an intuitive client API.

## [Jun 12, 2020](/content/2020/06/12/README.md)

### Books / Streaming

*   [Grokking Streaming Systems](https://www.manning.com/books/grokking-streaming-systems) - Grokking Streaming Systems helps you unravel what streaming systems are, how they work, and whether they’re right for your business. Written to be tool-agnostic, you’ll be able to apply what you learn no matter which framework you choose.

## [May 21, 2020](/content/2020/05/21/README.md)

### Data Ingestion

*   [redpanda](https://vectorized.io/redpanda) - A Kafka® replacement for mission critical systems; 10x faster. Written in C++.

## [May 18, 2020](/content/2020/05/18/README.md)

### Machine Learning

*   [Little Ball of Fur (⭐715)](https://github.com/benedekrozemberczki/littleballoffur) - A subsampling library for graph structured data. Python

## [May 07, 2020](/content/2020/05/07/README.md)

### Data Ingestion

*   [RudderStack (⭐4.5k)](https://github.com/rudderlabs/rudder-server) - an open source customer data infrastructure (segment, mParticle  alternative) written in go.

## [Apr 29, 2020](/content/2020/04/29/README.md)

### Data Ingestion

*   [Gazette (⭐802)](https://github.com/gazette/core) - Distributed streaming infrastructure built on cloud storage which makes it easy to mix and match batch and streaming paradigms.

## [Mar 08, 2020](/content/2020/03/08/README.md)

### Frameworks

*   [Bistro (⭐1k)](https://github.com/facebook/bistro) - general-purpose data processing engine for both batch and stream analytics. It is based on a novel data model, which represents data via *functions* and processes data via *column operations* as opposed to having only set operations in conventional approaches like MapReduce or SQL.

### NewSQL Databases

*   [BayesDB (⭐887)](https://github.com/probcomp/BayesDB) - statistic oriented SQL database.

### Machine Learning

*   [Oryx (⭐1.8k)](https://github.com/OryxProject/oryx) - Lambda architecture on Apache Spark, Apache Kafka for real-time large scale machine learning.
*   [Lambdo (⭐1)](https://github.com/johnsonc/lambdo) - Lambdo is a workflow engine which significantly simplifies the analysis process by unifying feature engineering and machine learning operations.

### 2001 - 2010

*   [2009](http://www.cs.umd.edu/~abadi/papers/hadoopdb.pdf) - HadoopDB: An Architectural Hybrid of MapReduce and DBMS Technologies for Analytical Workloads.
*   [2008](https://cwiki.apache.org/confluence/download/attachments/120729877/chukwa_cca08.pdf?version=1\&modificationDate=1562667399000\&api=v2) - **AMPLab** - Chukwa: A large-scale monitoring system.

## [Jan 25, 2020](/content/2020/01/25/README.md)

### Machine Learning

*   [Karate Club (⭐2.3k)](https://github.com/benedekrozemberczki/karateclub) - An unsupervised machine learning library for graph structured data. Python

## [Jan 13, 2020](/content/2020/01/13/README.md)

### System Deployment

*   [Linkis (⭐3.4k)](https://github.com/WeBankFinTech/Linkis) - Linkis helps easily connect to various back-end computation/storage engines.

### Data Visualization

*   [DataSphere Studio (⭐3.3k)](https://github.com/WeBankFinTech/DataSphereStudio) - one-stop data application development management portal.

## [Jan 10, 2020](/content/2020/01/10/README.md)

### Distributed Programming

*   [Apache Spark Streaming](https://spark.apache.org/docs/latest/streaming-programming-guide.html) - framework for stream processing, part of Spark.

## [Dec 26, 2019](/content/2019/12/26/README.md)

### NewSQL Databases

*   [yugabyteDB (⭐11k)](https://github.com/YugaByte/yugabyte-db) - open source, high-performance, distributed SQL database compatible with PostgreSQL.

## [Dec 13, 2019](/content/2019/12/13/README.md)

### Data Visualization / Graph Based approach

*   Monte Carlo Tree Search Papers [awesome-monte-carlo-tree-search-papers (⭐719)](https://github.com/benedekrozemberczki/awesome-monte-carlo-tree-search-papers).

## [Dec 04, 2019](/content/2019/12/04/README.md)

### Time-Series Databases

*   [TDengine (⭐25k)](https://github.com/taosdata/TDengine/) - open-source time-series database with high-performance ingestion, SQL support, and IoT-oriented storage.

### Business Intelligence

*   [Saiku Analytics](https://www.meteorite.bi/) - Open source analytics platform.

## [Oct 08, 2019](/content/2019/10/08/README.md)

### NewSQL Databases

*   [KarelDB (⭐388)](https://github.com/rayokota/kareldb) - a relational database backed by Apache Kafka.

## [Oct 06, 2019](/content/2019/10/06/README.md)

### Business Intelligence

*   [Knowage](https://www.knowage-suite.com/) - open source business intelligence platform. (former [SpagoBi](http://www.spagobi.org/))

## [Oct 02, 2019](/content/2019/10/02/README.md)

### Search engine and framework

*   [Facebook Faiss (⭐42k)](https://github.com/facebookresearch/faiss) - is a library for efficient similarity search and clustering of dense vectors. It contains algorithms that search in sets of vectors of any size, up to ones that possibly do not fit in RAM. It also contains supporting code for evaluation and parameter tuning. Faiss is written in C++ with complete wrappers for Python/numpy.
*   [Annoy (⭐14k)](https://github.com/spotify/annoy) - is a C++ library with Python bindings to search for points in space that are close to a given query point. It also creates large read-only file-based data structures that are mmapped into memory so that many processes may share the same data.

## [Sep 17, 2019](/content/2019/09/17/README.md)

### Videos

*   [Machine Learning, Data Science and Deep Learning with Python ](https://www.manning.com/livevideo/machine-learning-data-science-and-deep-learning-with-python) - LiveVideo tutorial that covers machine learning, Tensorflow, artificial intelligence, and neural networks.

## [Sep 14, 2019](/content/2019/09/14/README.md)

### Machine Learning

*   [ML Workspace (⭐3.5k)](https://github.com/ml-tooling/ml-workspace) - All-in-one web-based IDE specialized for machine learning and data science.

## [Sep 09, 2019](/content/2019/09/09/README.md)

### Business Intelligence

*   [intermix.io](https://intermix.io/) - Performance Monitoring for Amazon Redshift

## [Aug 30, 2019](/content/2019/08/30/README.md)

### SQL-like processing

*   [Apache HCatalog](https://cwiki.apache.org/confluence/display/Hive/HCatalog) - table and storage management layer for Hadoop.

## [Jul 17, 2019](/content/2019/07/17/README.md)

### Applications

*   [Indicative](https://www.indicative.com/) - Web & mobile analytics tool, with data warehouse (AWS, BigQuery) integration.

## [Jul 14, 2019](/content/2019/07/14/README.md)

### Data Visualization / Graph Based approach

*   Graph Classification [awesome-graph-classification (⭐4.8k)](https://github.com/benedekrozemberczki/awesome-graph-classification).

## [Jul 08, 2019](/content/2019/07/08/README.md)

### SQL-like processing

*   [Dremio](https://www.dremio.com/) - an open-source, SQL-like Data-as-a-Service Platform based on Apache Arrow.

## [Jun 19, 2019](/content/2019/06/19/README.md)

### Time-Series Databases

*   [IronDB](https://www.circonus.com/irondb/) - scalable, general-purpose time series database.

### Applications

*   [Jupyter](https://jupyter.org/) - Notebook and project application for interactive data science and scientific computing across all programming languages.

### Business Intelligence

*   [Blazer (⭐4.8k)](https://github.com/ankane/blazer) - business intelligence made simple.

### Books / Streaming

*   [Spark in Action](https://www.manning.com/books/spark-in-action) & [Spark in Action 2nd Ed.](https://www.manning.com/books/spark-in-action-second-edition) - Spark in Action teaches you the theory and skills you need to effectively handle batch and streaming data using Spark. Fully updated for Spark 2.0.

### Data Visualization / Graph Based approach

*   Kafka [awesome-kafka (⭐216)](https://github.com/monksy/awesome-kafka).

## [May 28, 2019](/content/2019/05/28/README.md)

### Data Visualization / Graph Based approach

*   Decision Tree Papers [awesome-decision-tree-papers (⭐2.5k)](https://github.com/benedekrozemberczki/awesome-decision-tree-papers).
*   Fraud Detection Papers [awesome-fraud-detection-papers (⭐1.9k)](https://github.com/benedekrozemberczki/awesome-fraud-detection-papers).
*   Gradient Boosting Papers [awesome-gradient-boosting-papers (⭐1.1k)](https://github.com/benedekrozemberczki/awesome-gradient-boosting-papers).

## [May 26, 2019](/content/2019/05/26/README.md)

### Time-Series Databases

*   [VictoriaMetrics (⭐18k)](https://github.com/VictoriaMetrics/VictoriaMetrics) - fast, scalable and resource-effective open-source TSDB compatible with Prometheus. Single-node and cluster versions included

## [May 24, 2019](/content/2019/05/24/README.md)

### Distributed Programming

*   [Ray (⭐45k)](https://github.com/ray-project/ray) - A fast and simple framework for building and running distributed applications.

## [Feb 01, 2019](/content/2019/02/01/README.md)

### Data Visualization

*   [Vega (⭐12k)](https://github.com/vega/vega) - a visualization grammar.

## [Jan 31, 2019](/content/2019/01/31/README.md)

### Graph Data Model

*   [JanusGraph](http://janusgraph.org) - open-source, distributed graph database
    with multiple options for storage backends (Bigtable, HBase, Cassandra, etc.)
    and indexing backends (Elasticsearch, Solr, Lucene).

## [Jan 26, 2019](/content/2019/01/26/README.md)

### Data Visualization / Graph Based approach

*   Network Embedding [awesome-network-embedding (⭐2.6k)](https://github.com/chihming/awesome-network-embedding).
*   Community Detection [awesome-community-detection (⭐2.5k)](https://github.com/benedekrozemberczki/awesome-community-detection).

## [Jan 25, 2019](/content/2019/01/25/README.md)

### Frameworks

*   [Polyaxon (⭐3.8k)](https://github.com/polyaxon/polyaxon) - A platform for reproducible and scalable machine learning and deep learning.

## [Jan 07, 2019](/content/2019/01/07/README.md)

### Machine Learning

*   [Feast (⭐7.4k)](https://github.com/gojek/feast) - A feature store for the management, discovery, and access of machine learning features. Feast provides a consistent view of feature data for both model training and model serving.

## [Nov 16, 2018](/content/2018/11/16/README.md)

### Business Intelligence

*   [Numeracy](https://numeracy.co/) - Fast, clean SQL client and business intelligence.

## [Oct 31, 2018](/content/2018/10/31/README.md)

### Interesting Readings

*   [Monitoring Cassandra performance](https://www.datadoghq.com/blog/how-to-monitor-cassandra-performance-metrics/?ref=awesome) - Guide to monitoring Cassandra, including native methods for metrics collection.

## [Oct 29, 2018](/content/2018/10/29/README.md)

### Service Programming

*   [Mara (⭐2.1k)](https://github.com/mara/data-integration) - A lightweight opinionated ETL framework, halfway between plain scripts and Apache Airflow

## [Oct 27, 2018](/content/2018/10/27/README.md)

### Books / Streaming

*   [Data Science at Scale with Python and Dask](https://www.manning.com/books/data-science-at-scale-with-python-and-dask) - Data Science at Scale with Python and Dask teaches you how to build distributed data projects that can handle huge amounts of data.

## [Oct 21, 2018](/content/2018/10/21/README.md)

### Books / Graph Based approach

*   [Graph-Powered Machine Learning](https://www.manning.com/books/graph-powered-machine-learning) - Alessandro Negro. Combine graph theory and models to improve machine learning projects

## [Oct 02, 2018](/content/2018/10/02/README.md)

### Data Visualization

*   [Frappe Charts](https://frappe.io/charts) - GitHub-inspired simple and modern SVG charts for the web with zero dependencies.

## [Oct 01, 2018](/content/2018/10/01/README.md)

### Graph Data Model

*   [Microsoft Graph Engine (⭐2.3k)](https://github.com/Microsoft/GraphEngine) - a distributed in-memory data processing engine, underpinned by a strongly-typed in-memory key-value store and a general distributed computation engine.

### Data Ingestion

*   [Amazon Web Services Glue](https://aws.amazon.com/glue/) -  serverless fully managed extract, transform, and load (ETL) service

## [Aug 25, 2018](/content/2018/08/25/README.md)

### NewSQL Databases

*   [ActorDB (⭐1.9k)](https://github.com/biokoda/actordb) - a distributed SQL database with the scalability of a KV store, while keeping the query capabilities of a relational database.
*   [Map-D](https://www.mapd.com/) - GPU in-memory database, big data analysis and visualization platform.
*   [VoltDB](https://www.voltdb.com/) - claims to be fastest in-memory database.

### Business Intelligence

*   [Metabase (⭐51k)](https://github.com/metabase/metabase) - The simplest, fastest way to get business intelligence and analytics to everyone in your company.

## [Jul 13, 2018](/content/2018/07/13/README.md)

### Data Visualization

*   [DevExtreme React Chart](https://devexpress.github.io/devextreme-reactive/react/chart/) - High-performance plugin-based React chart for Bootstrap and Material Design.

## [Jul 09, 2018](/content/2018/07/09/README.md)

### Columnar Databases

*   [Google BigQuery](https://cloud.google.com/bigquery/what-is-bigquery) - Google's cloud offering backed by their pioneering work on Dremel.
*   [Amazon Redshift](https://aws.amazon.com/redshift/) - Amazon's cloud offering, also based on a columnar datastore backend.
*   [IndexR (⭐449)](https://github.com/shunfei/indexr) - an open-source columnar storage format for fast & realtime analytic with big data.
*   [LocustDB (⭐1.6k)](https://github.com/cswinter/LocustDB) - an experimental analytics database aiming to set a new standard for query performance on commodity hardware.

## [Jun 21, 2018](/content/2018/06/21/README.md)

### Distributed Programming

*   [Apache Beam](https://beam.apache.org/) - an unified model and set of language-specific SDKs for defining and executing data processing workflows.

## [May 20, 2018](/content/2018/05/20/README.md)

### Time-Series Databases

*   [Thanos (⭐14k)](https://github.com/improbable-eng/thanos) - Thanos is a set of components to create a highly available metric system with unlimited storage capacity using multiple (existing) Prometheus deployments.

## [Apr 20, 2018](/content/2018/04/20/README.md)

### Distributed Index

*   [Pilosa (⭐2.5k)](https://github.com/pilosa/pilosa) Open source distributed bitmap index that dramatically accelerates queries across multiple, massive data sets.

## [Feb 26, 2018](/content/2018/02/26/README.md)

### Data Visualization / Graph Based approach

*   Public Datasets [awesome-public-datasets (⭐81k)](https://github.com/awesomedata/awesome-public-datasets).

## [Feb 19, 2018](/content/2018/02/19/README.md)

### System Deployment

*   [Kubernetes](https://kubernetes.io/) - a system for automating deployment, scaling, and management of containerized applications.

## [Jan 12, 2018](/content/2018/01/12/README.md)

### Internet of things and sensor data

*   [NetLytics (⭐9)](https://github.com/marty90/netlytics/) - Analytics platform to process network data on Spark.

## [Dec 27, 2017](/content/2017/12/27/README.md)

### Videos

*   [Spark in Motion](https://www.manning.com/livevideo/spark-in-motion) - Spark in Motion teaches you how to use Spark for batch and streaming data analytics.

## [Dec 25, 2017](/content/2017/12/25/README.md)

### Key-value Data Model

*   [Ignite](https://ignite.apache.org/index.html) - is an in-memory key-value data store providing full SQL-compliant data access that can optionally be backed by disk storage.

## [Dec 20, 2017](/content/2017/12/20/README.md)

### Data Ingestion

*   [Apache NiFi](https://nifi.apache.org/) - Apache NiFi is an integrated data logistics platform for automating the movement of data between disparate systems.

## [Dec 06, 2017](/content/2017/12/06/README.md)

### Graph Data Model

*   [Neo4j](https://neo4j.com/) - graph database written entirely in Java.

## [Nov 28, 2017](/content/2017/11/28/README.md)

### Distributed Programming

*   [Baidu Bigflow](http://bigflow.cloud/en/index.html) - an interface that allows for writing distributed computing programs providing lots of simple, flexible, powerful APIs to easily handle data of any scale.

## [Nov 17, 2017](/content/2017/11/17/README.md)

### Business Intelligence

*   [SparklineData SNAP](http://sparklinedata.com/) - modern B.I platform powered by Apache Spark.

## [Nov 16, 2017](/content/2017/11/16/README.md)

### Books / Streaming

*   [Kafka in Action](https://www.manning.com/books/kafka-in-action) - Kafka in Action is a fast-paced introduction to every aspect of working with Kafka you need to really reap its benefits.
*   [Reactive Data Handling](https://www.manning.com/books/reactive-data-handling) - Reactive Data Handling is a collection of five hand-picked chapters, selected by Manuel Bernhardt, that introduce you to building reactive applications capable of handling real-time processing with large data loads--free eBook!

## [Oct 31, 2017](/content/2017/10/31/README.md)

### Search engine and framework

*   [Vespa](http://vespa.ai/) - is an engine for low-latency computation over large data sets. It stores and indexes your data such that queries, selection and processing over the data can be performed at serving time.

## [Oct 27, 2017](/content/2017/10/27/README.md)

### NewSQL Databases

*   [SenseiDB](http://senseidb.github.io/sensei/) - distributed, realtime, semi-structured database.

## [Oct 23, 2017](/content/2017/10/23/README.md)

### Time-Series Databases

*   [SiriDB (⭐515)](https://github.com/transceptor-technology/siridb-server) Highly-scalable, robust and fast, open source time series database with cluster functionality.

## [Oct 14, 2017](/content/2017/10/14/README.md)

### RDBMS

*   [Teradata](http://www.teradata.com/products-and-services/teradata-database/) - high-performance MPP data warehouse platform.

### Distributed Filesystem

*   [Apache Kudu](http://kudu.apache.org/) - Hadoop's storage layer to enable fast analytics on fast data.

### SQL-like processing

*   [Aster Database](http://www.teradata.com/products-and-services/Teradata-Aster/teradata-aster-database) - SQL-like analytic processing for MapReduce.

## [Oct 13, 2017](/content/2017/10/13/README.md)

### Time-Series Databases

*   [Axibase Time Series Database](http://axibase.com/products/axibase-time-series-database/) - Integrated time series database on top of HBase with built-in visualization, rule-engine and SQL support.

## [Oct 11, 2017](/content/2017/10/11/README.md)

### Applications

*   [AthenaX (⭐1.2k)](https://github.com/uber/AthenaX) - a streaming analytics platform that enables users to run production-quality, large scale streaming analytics using Structured Query Language (SQL).

## [Oct 08, 2017](/content/2017/10/08/README.md)

### Books / Streaming

*   [Kafka Streams in Action](https://www.manning.com/books/kafka-streams-in-action) - Kafka Streams in Action teaches you everything you need to know to implement stream processing on data flowing into your Kafka platform, allowing you to focus on getting more from your data without sacrificing time or effort.
*   [Big Data](https://www.manning.com/books/big-data) - Big Data teaches you to build big data systems using an architecture that takes advantage of clustered hardware along with new tools designed specifically to capture and analyze web-scale data.

## [Sep 27, 2017](/content/2017/09/27/README.md)

### Distributed Programming

*   [Wallaroo](http://www.wallaroolabs.com/community) - The ultrafast and elastic data processing engine. Big or fast data - no fuss, no Java needed.

## [Sep 24, 2017](/content/2017/09/24/README.md)

### Security

*   [BDA (⭐104)](https://github.com/kotobukki/BDA/) - The vulnerability detector for Hadoop and Spark

## [Aug 03, 2017](/content/2017/08/03/README.md)

### Scheduling

*   [Apache Airflow (⭐48k)](https://github.com/apache/incubator-airflow) - a platform to programmatically author, schedule and monitor workflows.
*   [Azure Data Factory](https://docs.microsoft.com/en-us/azure/data-factory/data-factory-introduction) - cloud-based pipeline orchestration for on-prem, cloud and HDInsight

## [Jul 21, 2017](/content/2017/07/21/README.md)

### PostgreSQL forks and evolutions

*   [PipelineDB](https://www.pipelinedb.com/) - The Streaming SQL Database. An open-source relational database that runs SQL queries continuously on streams, incrementally storing results in tables
*   [TimescaleDB](http://www.timescale.com/) - An open-source time-series database optimized for fast ingest and complex queries

## [Jul 12, 2017](/content/2017/07/12/README.md)

### NewSQL Databases

*   [Comdb2 (⭐1.5k)](https://github.com/bloomberg/comdb2) - a clustered RDBMS built on optimistic concurrency control techniques.

## [Jul 06, 2017](/content/2017/07/06/README.md)

### RDBMS

*   [MySQL](https://www.mysql.com/) The world's most popular open source database.
*   [PostgreSQL](https://www.postgresql.org/) The world's most advanced open source database.

### Distributed Programming

*   [Apache MapReduce](https://wiki.apache.org/hadoop/MapReduce/) - programming model for processing large data sets with a parallel, distributed algorithm on a cluster.
*   [Apache S4](http://incubator.apache.org/projects/s4.html) - framework for stream processing, implementation of S4.
*   [Google Dataflow](https://googledevelopers.blogspot.it/2014/06/cloud-platform-at-google-io-new-big.html) - create data pipelines to help them ingest, transform and analyze data.
*   [Google MapReduce](https://research.google.com/archive/mapreduce.html) - map reduce framework.
*   [Google MillWheel](https://research.google.com/pubs/pub41378.html) - fault tolerant stream processing framework.
*   [Onyx](http://www.onyxplatform.org/) - Distributed computation for the cloud.
*   [Pinterest Pinlater](https://medium.com/@Pinterest_Engineering/pinlater-an-asynchronous-job-execution-system-b8664cb8aa7d) - asynchronous job execution system.
*   [Twitter TSAR](https://blog.twitter.com/engineering/en_us/a/2014/tsar-a-timeseries-aggregator.html) - TimeSeries AggregatoR by Twitter.

### Distributed Filesystem

*   [BeeGFS](https://www.beegfs.io/content/) - formerly FhGFS, parallel distributed file system.
*   [Google Megastore](https://research.google.com/pubs/pub36971.html) - scalable, highly available storage.
*   [GridGain](https://www.gridgain.com/) - GGFS, Hadoop compliant in-memory file system.
*   [Red Hat GlusterFS](http://gluster.org/) - scale-out network-attached storage file system.

### Document Data Model

*   [Actian Versant](https://www.actian.com/data-management/ingres-sql-rdbms/) - commercial object-oriented database management systems .
*   [LinkedIn Espresso](https://engineering.linkedin.com/data) - horizontally scalable document-oriented NoSQL data store.
*   [Microsoft Azure DocumentDB](https://azure.microsoft.com/en-us/services/cosmos-db/) - NoSQL cloud database service with protocol support for MongoDB
*   [MongoDB](https://www.mongodb.com/) - Document-oriented database system.
*   [RethinkDB](https://rethinkdb.com/) - document database that supports queries like table joins and group by.

### Key Map Data Model

*   [Google BigTable](http://static.googleusercontent.com/media/research.google.com/en//archive/bigtable-osdi06.pdf) - column-oriented distributed datastore.
*   [Twitter Manhattan](https://blog.twitter.com/engineering/en_us/a/2014/manhattan-our-real-time-multi-tenant-distributed-database-for-twitter-scale.html) - real-time, multi-tenant distributed database for Twitter scale.

### Key-value Data Model

*   [Amazon DynamoDB](https://aws.amazon.com/dynamodb/) - distributed key/value store, implementation of Dynamo paper.
*   [Redis](https://redis.io/) - in memory key value datastore.

### Graph Data Model

*   [GCHQ Gaffer (⭐1.8k)](https://github.com/gchq/Gaffer) - Gaffer by GCHQ is a framework that makes it easy to store large-scale graphs in which the nodes and edges have statistics.
*   [Google Cayley (⭐15k)](https://github.com/cayleygraph/cayley) - open-source graph database.

### Columnar Databases

*   [Pivotal Greenplum](https://pivotal.io/pivotal-greenplum) - purpose-built, dedicated analytic data warehouse that offers a columnar engine as well as a traditional row-based one.
*   [SQream DB](http://sqream.com/) - A GPU powered big data database, designed for analytics and data warehousing, with ANSI-92 compliant SQL, suitable for data sets from 10TB to 1PB.

### NewSQL Databases

*   [Google F1](https://research.google.com/pubs/pub41344.html) - distributed SQL database built on Spanner.
*   [Google Spanner](https://research.google.com/archive/spanner.html) - globally distributed semi-relational database.
*   [SAP HANA](https://hana.sap.com/abouthana.html) - is an in-memory, column-oriented, relational database management system.

### Time-Series Databases

*   [Prometheus](https://prometheus.io/) - a time series database and service monitoring system.

### SQL-like processing

*   [Actian SQL for Hadoop](http://www.actian.com/analytic-database/vectorh-sql-hadoop) - high performance interactive SQL access to all Hadoop data.
*   [Cloudera Impala](https://www.cloudera.com/products/apache-hadoop/impala.html) - framework for interactive analysis, Inspired by Dremel.
*   [Google BigQuery](https://research.google.com/pubs/pub36632.html) - framework for interactive analysis, implementation of Dremel.
*   [Splice Machine](https://www.splicemachine.com/) - a full-featured SQL-on-Hadoop RDBMS with ACID transactions.
*   [Stinger](https://hortonworks.com/innovation/stinger/) - interactive query for Hive.

### Data Ingestion

*   [Amazon Kinesis](https://aws.amazon.com/kinesis/) - real-time processing of streaming data at massive scale.
*   [Embulk](http://www.embulk.org) - open-source bulk data loader that helps data transfer between various databases, storages, file formats, and cloud services.
*   [Google Photon](https://research.google.com/pubs/pub41318.html) - geographically distributed system for joining multiple continuously flowing streams of data in real-time with high scalability and low latency.
*   [LinkedIn Databus](https://engineering.linkedin.com/data) - stream of change capture events for a database.

### Service Programming

*   [Google Chubby](https://research.google.com/archive/chubby.html) - a lock service for loosely-coupled distributed systems.
*   [Linkedin Norbert](https://engineering.linkedin.com/data) - cluster manager.
*   [OpenMPI](https://www.open-mpi.org/) - message passing framework.
*   [Serf](https://www.serf.io/) - decentralized solution for service discovery and orchestration.

### Machine Learning

*   [MonkeyLearn](https://monkeylearn.com/) - Text mining made easy. Extract and classify data from text.
*   [PredictionIO](http://predictionio.incubator.apache.org/index.html) - machine learning server built on Hadoop, Mahout and Cascading.

### Security

*   [Apache Eagle](http://eagle.apache.org/) - real time monitoring solution

### System Deployment

*   [Apache YARN](https://hortonworks.com/hadoop/yarn/) - Cluster manager.
*   [Google Borg](https://www.wired.com/2013/03/google-borg-twitter-mesos/all/) - job scheduling and monitoring system.
*   [Hortonworks HOYA](https://hortonworks.com/blog/introducing-hoya-hbase-on-yarn/) - application that can deploy HBase cluster on YARN.

### Applications

*   [Apache Metron](http://metron.apache.org/) - a platform that integrates a variety of open source big data technologies in order to offer a centralized tool for security monitoring and analysis.
*   [Hunk](https://www.splunk.com/en_us/download/hunk.html) - Splunk analytics for Hadoop.
*   [MADlib](http://madlib.incubator.apache.org/community/) - data-processing library of an RDBMS to analyze data.
*   [Splunk](https://www.splunk.com/) - analyzer for machine-generated data.
*   [Sumo Logic](https://www.sumologic.com/) - cloud based analyzer for machine-generated data.
*   [Talend](http://www.talend.com/products/big-data/) - unified open source environment for YARN, Hadoop, HBASE, Hive, HCatalog & Pig.

### Search engine and framework

*   [Elassandra (⭐1.7k)](https://github.com/strapdata/elassandra) - is a fork of Elasticsearch modified to run on top of Apache Cassandra in a scalable and resilient peer-to-peer architecture.
*   [Enigma.io](https://www.enigma.com/) – Freemium robust web application for exploring, filtering, analyzing, searching and exporting massive datasets scraped from across the Web.
*   [Google Percolator](https://research.google.com/pubs/pub36726.html) - continuous indexing system.
*   [LinkedIn Galene](https://engineering.linkedin.com/search/did-you-mean-galene) - search architecture at LinkedIn.

### MySQL forks and evolutions

*   [Amazon RDS](https://aws.amazon.com/rds/) - MySQL databases in Amazon's cloud.
*   [Google Cloud SQL](https://cloud.google.com/sql/docs/) - MySQL databases in Google's cloud.
*   [MySQL Cluster](https://www.mysql.com/products/cluster/) - MySQL implementation using NDB Cluster storage engine.

### PostgreSQL forks and evolutions

*   [Yahoo Everest](https://www.scribd.com/doc/3159239/70-Everest-PGCon-RT) - multi-peta-byte database / MPP derived by PostgreSQL.

### Embedded Databases

*   [BerkeleyDB](https://www.oracle.com/database/berkeley-db/index.html) - a software library that provides a high-performance embedded database for key/value data.
*   [LMDB](https://symas.com/mdb/) - ultra-fast, ultra-compact key-value embedded data store developed by Symas.

### Business Intelligence

*   [BIME Analytics](https://www.bimeanalytics.com/?lang=en) - business intelligence platform in the cloud.
*   [datapine](https://www.datapine.com/) - self-service business intelligence tool in the cloud.
*   [GoodData](https://www.gooddata.com/) - platform for data products and embedded analytics.
*   [Jedox Palo](https://www.jedox.com/en/) - customisable Business Intelligence platform.
*   [Jethrodata](https://jethro.io/) - Interactive Big Data Analytics.
*   [Microstrategy](https://www.microstrategy.com/) - software platforms for business intelligence, mobile intelligence, and network applications.
*   [Qlik](http://www.qlik.com/us/) - business intelligence and analytics platform.
*   [Redash](https://redash.io/) - Open source business intelligence platform, supporting multiple data sources and planned queries.
*   [Zoomdata](https://www.zoomdata.com/) - Big Data Analytics.

### Data Visualization

*   [D3](https://d3js.org/) - javaScript library for manipulating documents.
*   [FnordMetric](https://metrictools.org/) - write SQL queries that return SVG charts rather than tables
*   [Grafana](https://grafana.com/) - graphite dashboard frontend, editor and graph composer.
*   [Graphite](http://graphiteapp.org/) - scalable Realtime Graphing.
*   [Highcharts](https://www.highcharts.com/) - simple and flexible charting API.
*   [Metricsgraphic.js](https://metricsgraphicsjs.org/) - a library built on top of D3 that is optimized for time-series data
*   [Superset (⭐76k)](https://github.com/apache/incubator-superset) - a data exploration platform designed to be visual, intuitive and interactive, making it easy to slice, dice and visualize data and perform analytics at the speed of thought.
*   [Zeppelin (⭐403)](https://github.com/ZEPL/zeppelin) - a notebook-style collaborative data analysis.
*   [Zing Charts](https://www.zingchart.com/) - JavaScript charting library for big data.

### Internet of things and sensor data

*   [ThingWorx](https://www.thingworx.com/) - Rapid development and connection of intelligent systems

### Interesting Readings

*   [NoSQL Comparison](https://kkovacs.eu/cassandra-vs-mongodb-vs-couchdb-vs-redis) - Cassandra vs MongoDB vs CouchDB vs Redis vs Riak vs HBase vs Couchbase vs Neo4j vs Hypertable vs ElasticSearch vs Accumulo vs VoltDB vs Scalaris comparison.

### 2013 - 2014

*   [2013](http://static.googleusercontent.com/media/research.google.com/en//pubs/archive/40671.pdf) - **Google** - HyperLogLog in Practice: Algorithmic Engineering of a State of The Art Cardinality Estimation Algorithm.
*   [2013](http://static.googleusercontent.com/media/research.google.com/en/us/pubs/archive/41344.pdf) - **Google** - F1: A Distributed SQL Database That Scales.

### 2011 - 2012

*   [2012](https://arxiv.org/pdf/1203.5485.pdf) - **AMPLab** - BlinkDB: Queries with Bounded Errors and Bounded Response Times on Very Large Data.
*   [2012](http://static.googleusercontent.com/media/research.google.com/en//archive/spanner-osdi2012.pdf) - **Google** - Spanner: Google’s Globally-Distributed Database.
*   [2011](http://static.googleusercontent.com/media/research.google.com/en//pubs/archive/36971.pdf) - **Google** - Megastore: Providing Scalable, Highly Available Storage for Interactive Services.

### 2001 - 2010

*   [2010](http://static.googleusercontent.com/media/research.google.com/en//pubs/archive/36726.pdf) - **Google** - Large-scale Incremental Processing Using Distributed Transactions and notifications base of Percolator and Caffeine.
*   [2010](http://static.googleusercontent.com/media/research.google.com/en//pubs/archive/36632.pdf) - **Google** - Dremel: Interactive Analysis of Web-Scale Datasets.
*   [2006](http://static.googleusercontent.com/media/research.google.com/en//archive/chubby-osdi06.pdf) - **Google** - The Chubby lock service for loosely-coupled distributed systems.
*   [2004](http://static.googleusercontent.com/media/research.google.com/en//archive/mapreduce-osdi04.pdf) - **Google** - MapReduce: Simplied Data Processing on Large Clusters.
*   [2003](http://static.googleusercontent.com/media/research.google.com/en//archive/gfs-sosp2003.pdf) - **Google** - The Google File System.

### Books / Streaming

*   [Unified Log Processing](https://www.manning.com/books/event-streams-in-action) - Unified Log Processing is a practical guide to implementing a unified log of event streams (Kafka or Kinesis) in your business

## [Jun 27, 2017](/content/2017/06/27/README.md)

### Data Ingestion

*   [Alooma](https://www.alooma.com/integrations/mysql) - data pipeline as a service enabling moving data sources such as MySQL into data warehouses.

## [Jun 19, 2017](/content/2017/06/19/README.md)

### Key-value Data Model

*   [BTDB (⭐144)](https://github.com/Bobris/BTDB) - Key Value Database in .Net with Object DB Layer, RPC, dynamic IL and much more

## [Jun 03, 2017](/content/2017/06/03/README.md)

### Key-value Data Model

*   [Badger](https://open.dgraph.io/post/badger/) - a fast, simple, efficient, and persistent key-value store written natively in Go.

## [May 25, 2017](/content/2017/05/25/README.md)

### Search engine and framework

*   [MG4J](http://mg4j.di.unimi.it/) - MG4J (Managing Gigabytes for Java) is a full-text search engine for large document collections written in Java. It is highly customisable, high-performance and provides state-of-the-art features and new research algorithms.

## [Mar 31, 2017](/content/2017/03/31/README.md)

### Distributed Programming

*   [IBM Streams](https://www.ibm.com/analytics/us/en/technology/stream-computing/) - platform for distributed processing and real-time analytics.  Provides toolkits for advanced analytics like geospatial, time series, etc. out of the box.
*   [streamsx.topology (⭐29)](https://github.com/IBMStreams/streamsx.topology) - Libraries to enable building IBM Streams application in Java, Python or Scala.

### Internet of things and sensor data

*   [Apache Edgent (Incubating)](http://edgent.apache.org/) - a programming model and micro-kernel style runtime that can be embedded in gateways and small footprint edge devices enabling local, real-time, analytics on the edge devices.

## [Mar 22, 2017](/content/2017/03/22/README.md)

### Books / Distributed systems

*   [Distributed Systems for fun and profit](http://book.mixu.net/distsys/) – Theory of distributed systems. Include parts about time and ordering, replication and impossibility results.

## [Feb 28, 2017](/content/2017/02/28/README.md)

### Distributed Filesystem

*   [Microsoft Azure Data Lake Store](https://hadoop.apache.org/docs/current/hadoop-azure-datalake/index.html) - HDFS-compatible storage in Azure cloud

### SQL-like processing

*   [Pivotal HDB](https://pivotal.io/pivotal-hdb) - SQL-like data warehouse system for Hadoop.

### Machine Learning

*   [Azure ML Studio](https://studio.azureml.net/) - Cloud-based AzureML, R, Python Machine Learning platform

### Security

*   [Apache Ranger](http://ranger.apache.org/) - Central security admin & fine-grained authorization for Hadoop

### Internet of things and sensor data

*   [Azure IoT Hub](https://azure.microsoft.com/en-us/services/iot-hub/) - Cloud-based bi-directional monitoring and messaging hub

## [Feb 23, 2017](/content/2017/02/23/README.md)

### Distributed Programming

*   [Rackerlabs Blueflood](http://blueflood.io/) - multi-tenant distributed metric processing system

### Key Map Data Model

*   [ScyllaDB](http://www.scylladb.com/) - column-oriented distributed datastore written in C++, totally compatible with Apache Cassandra.

### Benchmarking

*   [Yahoo Gridmix3](http://yahoohadoop.tumblr.com/post/98294079296/gridmix3-emulating-production-workload-for) - Hadoop cluster benchmarking from Yahoo engineer team.

### Data Visualization

*   [Lumify](http://lumify.io/) - open source big data analysis and visualization platform

## [Feb 08, 2017](/content/2017/02/08/README.md)

### Frameworks

*   [Pachyderm](http://pachyderm.io/) - Pachyderm is a data storage platform built on Docker and Kubernetes to provide reproducible data processing and analysis.

## [Feb 02, 2017](/content/2017/02/02/README.md)

### Service Programming

*   [Hydrosphere Mist (⭐324)](https://github.com/Hydrospheredata/mist) - a service for exposing Apache Spark analytics jobs and machine learning models as realtime, batch or reactive web services.

## [Jan 26, 2017](/content/2017/01/26/README.md)

### Key-value Data Model

*   [Edis (⭐517)](https://github.com/cbd/edis) - is a protocol-compatible Server replacement for Redis.

### Data Ingestion

*   [Kestrel](https://github.com/papertrail/kestrel) - distributed message queue system.

## [Dec 23, 2016](/content/2016/12/23/README.md)

### Time-Series Databases

*   [Beringei (⭐3.1k)](https://github.com/facebookincubator/beringei) - Facebook's in-memory time-series database.

## [Nov 23, 2016](/content/2016/11/23/README.md)

### Distributed Programming

*   [Skale (⭐397)](https://github.com/skale-me/skale-engine) - High performance distributed data processing in NodeJS.

## [Nov 14, 2016](/content/2016/11/14/README.md)

### Applications

*   [Rakam (⭐788)](https://github.com/rakam-io/rakam) - open-source real-time custom analytics platform powered by Postgresql, Kinesis and PrestoDB.

## [Oct 25, 2016](/content/2016/10/25/README.md)

### Key Map Data Model

*   [Baidu Tera (⭐1.9k)](https://github.com/baidu/tera) - an Internet-scale database, inspired by BigTable.

### Key-value Data Model

*   [SummitDB (⭐1.4k)](https://github.com/tidwall/summitdb) - an in-memory, NoSQL key/value database, with disk persistence and using the Raft consensus algorithm.
*   [Tile38 (⭐9.8k)](https://github.com/tidwall/tile38) - a geolocation data store, spatial index, and realtime geofence, supporting a variety of object types including latitude/longitude points, bounding boxes, XYZ tiles, Geohashes, and GeoJSON

### Graph Data Model

*   [EliasDB (⭐1k)](https://github.com/krotik/eliasdb) - a lightweight graph based database that does not require any third-party libraries.

### NewSQL Databases

*   [Bedrock](http://bedrockdb.com/) - a simple, modular, networked and distributed transaction layer built atop SQLite.

### Applications

*   [411 (⭐964)](https://github.com/etsy/411) - an web application for alert management resulting from scheduled searches into Elasticsearch.
*   [Atlas (⭐3.6k)](https://github.com/Netflix/atlas) - a backend for managing dimensional time series data.

## [Oct 24, 2016](/content/2016/10/24/README.md)

### Distributed Filesystem

*   [Baidu File System (⭐2.8k)](https://github.com/baidu/bfs) - distributed filesystem.

## [Oct 21, 2016](/content/2016/10/21/README.md)

### Machine Learning

*   [Deeplearning4j](https://github.com/deeplearning4j) - Fast, open deep learning for the JVM (Java, Scala, Clojure). A neural network configuration layer powered by a C++ library. Uses Spark and Hadoop to train nets on multiple GPUs and CPUs.
*   [H2O (⭐7.5k)](https://github.com/h2oai/h2o-3/) - statistical, machine learning and math runtime with Hadoop. R and Python.
*   [Keras (⭐64k)](https://github.com/fchollet/keras) - An intuitive neural net API inspired by Torch that runs atop Theano and Tensorflow.
*   [Mahout](http://mahout.apache.org/) - An Apache-backed machine learning library for Hadoop.
*   [Sibyl](https://users.soe.ucsc.edu/~niejiazhong/slides/chandra.pdf) - System for Large Scale Machine Learning at Google.
*   [TensorFlow (⭐200k)](https://github.com/tensorflow/tensorflow) - Library from Google for machine learning using data flow graphs.
*   [Theano](https://github.com/theano) - A Python-focused machine learning library supported by the University of Montreal.
*   [Torch](https://github.com/torch) - A deep learning library with a Lua API, supported by NYU and Facebook.
*   [Velox (⭐110)](https://github.com/amplab/velox-modelserver) - System for serving machine learning predictions.

### Benchmarking

*   [Deeplearning4j Benchmarks](https://github.com/deeplearning4j/dl4j-benchmark)

## [Sep 29, 2016](/content/2016/09/29/README.md)

### Time-Series Databases

*   [Druid (⭐14k)](https://github.com/druid-io/druid/) Column oriented distributed data store ideal for powering interactive applications
*   [Riak-TS](http://basho.com/products/riak-ts/) Riak TS is the only enterprise-grade NoSQL time series database optimized specifically for IoT and Time Series data.
*   [Akumuli (⭐838)](https://github.com/akumuli/Akumuli) Akumuli is a numeric time-series database. It can be used to capture, store and process time-series data in real-time. The word "akumuli" can be translated from esperanto as "accumulate".
*   [Rhombus](https://github.com/Pardot/Rhombus) A time-series object store for Cassandra that handles all the complexity of building wide row indexes.
*   [Dalmatiner DB (⭐687)](https://github.com/dalmatinerdb/dalmatinerdb) Fast distributed metrics database
*   [Blueflood (⭐599)](https://github.com/rackerlabs/blueflood) A distributed system designed to ingest and process time series data
*   [Timely (⭐403)](https://github.com/NationalSecurityAgency/timely) Timely is a time series database application that provides secure access to time series data based on Accumulo and Grafana.

## [Sep 23, 2016](/content/2016/09/23/README.md)

### Interesting Readings

*   [Monitoring Kafka performance](https://www.datadoghq.com/blog/monitoring-kafka-performance-metrics?ref=awesome) - Guide to monitoring Apache Kafka, including native methods for metrics collection.
*   [Monitoring Hadoop performance](https://www.datadoghq.com/blog/monitor-hadoop-metrics?ref=awesome) - Guide to monitoring Hadoop, with an overview of Hadoop architecture, and native methods for metrics collection.

## [Sep 14, 2016](/content/2016/09/14/README.md)

### Books / Streaming

*   [Streaming Data](https://www.manning.com/books/streaming-data) - Streaming Data introduces the concepts and requirements of streaming and real-time data systems.
*   [Storm Applied](https://www.manning.com/books/storm-applied) - Storm Applied is a practical guide to using Apache Storm for the real-world tasks associated with processing and analyzing real-time data streams.
*   [Fundamentals of Stream Processing: Application Design, Systems, and Analytics](http://www.cambridge.org/us/academic/subjects/engineering/communications-and-signal-processing/fundamentals-stream-processing-application-design-systems-and-analytics) - This comprehensive, hands-on guide combining the fundamental building blocks and emerging research in stream processing is ideal for application designers, system builders, analytic developers, as well as students and researchers in the field.
*   [Stream Data Processing: A Quality of Service Perspective](http://www.springer.com/us/book/9780387710020) - Presents a new paradigm suitable for stream and complex event processing.

## [Aug 30, 2016](/content/2016/08/30/README.md)

### SQL-like processing

*   [Apache Calcite](http://calcite.apache.org/) - framework that allows efficient translation of queries involving heterogeneous and federated data.

## [Aug 19, 2016](/content/2016/08/19/README.md)

### Distributed Filesystem

*   [Ambry (⭐1.8k)](https://github.com/linkedin/ambry) - a distributed object store that supports storage of trillion of small immutable objects as well as billions of large objects.

### Key-value Data Model

*   [Bolt (⭐15k)](https://github.com/boltdb/bolt) - an embedded key-value database for Go.
*   [BuntDB (⭐4.9k)](https://github.com/tidwall/buntdb) - a fast, embeddable, in-memory key/value database for Go with custom indexing and geospatial support.
*   [HyperDex (⭐1.4k)](https://github.com/rescrv/HyperDex) - a scalable, next generation key-value and document store with a wide array of features, including consistency, fault tolerance and high performance.

### Columnar Databases

*   [EventQL](http://eventql.io/) - a distributed, column-oriented database built for large-scale event collection and analytics.

### Applications

*   [ElastAert (⭐8k)](https://github.com/Yelp/elastalert) - ElastAlert is a simple framework for alerting on anomalies, spikes, or other patterns of interest from data in ElasticSearch.
*   [Kapacitor (⭐2.4k)](https://github.com/influxdata/kapacitor) - an open source framework for processing, monitoring, and alerting on time series data.

## [Aug 17, 2016](/content/2016/08/17/README.md)

### Data Visualization

*   [ReCharts](http://recharts.org/) - A composable charting library built on React components

## [Jul 02, 2016](/content/2016/07/02/README.md)

### Time-Series Databases

*   [Chronix](http://chronix.io/) - a time series storage built to store time series highly compressed and for fast access times.

## [Jun 02, 2016](/content/2016/06/02/README.md)

### Time-Series Databases

*   [Cube](http://square.github.io/cube/) - uses MongoDB to store time series data.
*   [Newts](https://opennms.github.io/newts/) - a time series database based on Apache Cassandra.
*   [TrailDB](http://traildb.io/) - an efficient tool for storing and querying series of events.

### Data Visualization

*   [AnyChart](http://www.anychart.com) - fast, simple and flexible JavaScript (HTML5) charting library featuring pure JS API.

## [May 28, 2016](/content/2016/05/28/README.md)

### Data Visualization

*   [Bloomery (⭐18)](https://github.com/ufukomer/bloomery) - Web UI for Impala.

## [May 27, 2016](/content/2016/05/27/README.md)

### Time-Series Databases

*   [Kairosdb (⭐1.8k)](https://github.com/kairosdb/kairosdb) - similar to OpenTSDB but allows for Cassandra.

## [May 26, 2016](/content/2016/05/26/README.md)

### Distributed Programming

*   [Twitter Heron (⭐3.6k)](https://github.com/twitter/heron) - Heron is a realtime, distributed, fault-tolerant stream processing engine from Twitter replacing Storm.

## [May 23, 2016](/content/2016/05/23/README.md)

### Machine Learning

*   [MOA](http://moa.cms.waikato.ac.nz) - MOA performs big data stream mining in real time, and large scale machine learning.

## [May 17, 2016](/content/2016/05/17/README.md)

### Distributed Programming

*   [Apache APEX](https://apex.apache.org/) - a unified, enterprise platform for big data stream and batch processing.

## [Apr 20, 2016](/content/2016/04/20/README.md)

### Data Visualization

*   [chartd](http://chartd.co/) - responsive, retina-compatible charts with just an img tag.

## [Apr 06, 2016](/content/2016/04/06/README.md)

### Key-value Data Model

*   [TiKV (⭐17k)](https://github.com/pingcap/tikv) - a distributed key-value database powered by Rust and inspired by Google Spanner and HBase.

## [Mar 29, 2016](/content/2016/03/29/README.md)

### Distributed Programming

*   [Netflix PigPen (⭐566)](https://github.com/Netflix/PigPen) - map-reduce for Clojure which compiles to Apache Pig.
*   [Streamdrill](https://streamdrill.com/) - useful for counting activities of event streams over different time windows and finding the most active one.

## [Mar 21, 2016](/content/2016/03/21/README.md)

### Graph Data Model

*   [DGraph (⭐22k)](https://github.com/dgraph-io/dgraph) - A scalable, distributed, low latency, high throughput graph database aimed at providing Google production level scale and throughput, with low enough latency to be serving real time user queries, over terabytes of structured data.

## [Mar 14, 2016](/content/2016/03/14/README.md)

### Distributed Filesystem

*   [Alluxio](http://www.alluxio.org/) - reliable file sharing at memory speed across cluster frameworks.

## [Mar 11, 2016](/content/2016/03/11/README.md)

### 2015 - 2016

*   [2015](http://www.vldb.org/pvldb/vol8/p1804-ching.pdf) - **Facebook** - One Trillion Edges: Graph Processing at Facebook-Scale.

## [Mar 06, 2016](/content/2016/03/06/README.md)

### Data Ingestion

*   [Skizze (⭐771)](https://github.com/skizzehq/skizze) - sketch data store to deal with all problems around counting and sketching using probabilistic data-structures.

## [Mar 01, 2016](/content/2016/03/01/README.md)

### Data Visualization

*   [Shiny](http://shiny.rstudio.com/) - a web application framework for R.

## [Feb 28, 2016](/content/2016/02/28/README.md)

### Key-value Data Model

*   [GridDB (⭐2.5k)](https://github.com/griddb/griddb_nosql) - suitable for sensor data stored in a timeseries.

## [Feb 23, 2016](/content/2016/02/23/README.md)

### Applications

*   [SnappyData (⭐1k)](https://github.com/SnappyDataInc/snappydata) - a distributed in-memory data store for real-time operational analytics, delivering stream analytics, OLTP (online transaction processing) and OLAP (online analytical processing) built on Spark in a single integrated cluster.

## [Jan 20, 2016](/content/2016/01/20/README.md)

### Distributed Programming

*   [Tuktu (⭐59)](https://github.com/UnderstandLingBV/Tuktu) - Easy-to-use platform for batch and streaming computation, built using Scala, Akka and Play!

### Document Data Model

*   [RavenDB](https://ravendb.net/) - A transactional, open-source Document Database.

### Key Map Data Model

*   [Hypertable](http://www.hypertable.org/) - column-oriented distributed datastore, inspired by BigTable.

### Applications

*   [Countly](https://count.ly/) - open source mobile and web analytics platform, based on Node.js & MongoDB.
*   [Kylin](http://kylin.apache.org/) - open source Distributed Analytics Engine from eBay.

### Data Visualization

*   [Redash (⭐29k)](https://github.com/getredash/redash) - open-source platform to query and visualize data.

## [Dec 14, 2015](/content/2015/12/14/README.md)

### Data Visualization

*   [D3.compose (⭐694)](https://github.com/CSNW/d3.compose) - Compose complex, data-driven visualizations from reusable charts and components.

## [Dec 08, 2015](/content/2015/12/08/README.md)

### Machine Learning

*   [BidMach (⭐918)](https://github.com/BIDData/BIDMach) - CPU and GPU-accelerated Machine Learning Library.

## [Dec 02, 2015](/content/2015/12/02/README.md)

### RDBMS

*   [Oracle Database](http://www.oracle.com/us/corporate/features/database-12c/index.html) - object-relational database management system.

## [Nov 24, 2015](/content/2015/11/24/README.md)

### Distributed Programming

*   [Apache REEF](http://reef.apache.org/) - retainable evaluator execution framework to simplify and unify the lower layers of big data systems.

## [Nov 23, 2015](/content/2015/11/23/README.md)

### Time-Series Databases

*   [Heroic](https://spotify.github.io/heroic/#!/index) - is a scalable time series database based on Cassandra and Elasticsearch.

## [Nov 18, 2015](/content/2015/11/18/README.md)

### Data Visualization

*   [Plotly.js (⭐18k)](https://github.com/plotly/plotly.js) The open source javascript graphing library that powers plotly.

## [Nov 14, 2015](/content/2015/11/14/README.md)

### Distributed Filesystem

*   [Lustre file system](http://wiki.lustre.org/) - high-performance distributed filesystem.

### Machine Learning

*   [SAMOA](http://samoa.incubator.apache.org/) - distributed streaming machine learning framework.

### Data Visualization

*   [Bokeh](http://bokeh.pydata.org/en/latest/) - A powerful Python interactive visualization library that targets modern web browsers for presentation, with the goal of providing elegant, concise construction of novel graphics in the style of D3.js, but also delivering this capability with high-performance interactivity over very large or streaming datasets.

### 2001 - 2010

*   [2010](http://leoneu.github.io/) - **Yahoo** - S4: Distributed Stream Computing Platform.

## [Nov 13, 2015](/content/2015/11/13/README.md)

### Distributed Programming

*   [Apache Flink](http://flink.apache.org/) - high-performance runtime, and automatic program optimization.
*   [Apache Spark](http://spark.apache.org/) - framework for in-memory cluster computing.
*   [Apache Storm](http://storm.apache.org) - framework for stream processing by Twitter also on YARN.
*   [Apache Samza](http://samza.apache.org/) - stream processing framework, based on Kafka and YARN.
*   [Apache Tez](http://tez.apache.org/) - application framework for executing a complex DAG (directed acyclic graph) of tasks, built on YARN.
*   [Pydoop](http://crs4.github.io/pydoop/) - Python MapReduce and HDFS API for Hadoop.

### Distributed Filesystem

*   [Quantcast File System QFS](https://www.quantcast.com/about-us/quantcast-file-system/) - open-source distributed file system.

### Key Map Data Model

*   [Google Cloud Datastore](https://cloud.google.com/datastore/docs/concepts/overview) - is a fully managed, schemaless database for storing non-relational data over BigTable.
*   [Tephra (⭐158)](https://github.com/caskdata/tephra) - Transactions for HBase.

### Key-value Data Model

*   [EventStore](https://geteventstore.com/) - distributed time series database.

### Graph Data Model

*   [Apache Spark Bagel](http://spark.apache.org/docs/0.7.3/bagel-programming-guide.html) - implementation of Pregel, part of Spark.
*   [ArangoDB](https://www.arangodb.com/) - multi model distributed database.
*   [OrientDB](http://orientdb.com/) - document and graph database.

### Columnar Databases

*   [Parquet](http://parquet.apache.org/) - columnar storage format for Hadoop.
*   [Vertica](https://www.vertica.com/) - is designed to manage large, fast-growing volumes of data and provide very fast query performance when used for data warehouses.

### NewSQL Databases

*   [CitusDB](https://www.citusdata.com/) - scales out PostgreSQL through sharding and replication.
*   [HandlerSocket](https://www.percona.com/doc/percona-server/5.5/performance/handlersocket.html) - NoSQL plugin for MySQL/MariaDB.

### SQL-like processing

*   [Apache Drill](http://drill.apache.org/) - framework for interactive analysis, inspired by Dremel.
*   [Apache Phoenix](http://phoenix.apache.org/index.html) - SQL skin over HBase.
*   [Concurrent Lingual](http://www.cascading.org/projects/lingual/) - SQL-like query language for Cascading.
*   [Facebook PrestoDB](https://prestodb.io/) - distributed SQL query engine.
*   [SparkSQL](https://databricks.com/blog/2014/03/26/spark-sql-manipulating-structured-data-using-spark-2.html) - Manipulating Structured Data Using Spark.
*   [Tajo](http://tajo.apache.org/) - distributed data warehouse system on Hadoop.

### Data Ingestion

*   [Apache Chukwa](http://chukwa.apache.org/) - data collection system.
*   [Facebook Scribe (⭐3.9k)](https://github.com/facebookarchive/scribe) - streamed log data aggregator.
*   [Fluentd](http://www.fluentd.org) - tool to collect events and logs.
*   [Logstash](https://www.elastic.co/products/logstash) - a tool for managing events and logs.

### Service Programming

*   [Twitter Elephant Bird (⭐1.1k)](https://github.com/twitter/elephant-bird) - libraries for working with LZOP-compressed data.

### Scheduling

*   [Apache Aurora](http://aurora.apache.org/) - is a service scheduler that runs on top of Apache Mesos.
*   [Apache Falcon](http://falcon.apache.org/) - data management framework.
*   [Schedoscope (⭐98)](https://github.com/ottogroup/schedoscope) - Scala DSL for agile scheduling of Hadoop jobs.

### Machine Learning

*   [Concurrent Pattern](http://www.cascading.org/projects/pattern/) - machine learning library for Cascading.
*   [ENCOG](http://www.heatonresearch.com/encog/) - machine learning framework that supports a variety of advanced algorithms, as well as support classes to normalize and process data.
*   [GraphLab Create](https://dato.com/products/create/) - A machine learning platform in Python with a broad collection of ML toolkits, data engineering, and deployment tools.

### Applications

*   [PivotalR (⭐127)](https://github.com/pivotalsoftware/PivotalR) - R on Pivotal HD / HAWQ and PostgreSQL.
*   [Qubole](https://www.qubole.com/) - auto-scaling Hadoop cluster, built-in data connectors.

### Search engine and framework

*   [ElasticSearch](https://www.elastic.co/) - Search and analytics engine based on Apache Lucene.
*   [Google Caffeine](https://googleblog.blogspot.it/2010/06/our-new-search-index-caffeine.html) - continuous indexing system.

### MySQL forks and evolutions

*   [Percona Server](https://www.percona.com/software/mysql-database/percona-server) - enhanced, drop-in replacement for MySQL.
*   [TokuDB](https://www.percona.com/) - TokuDB is a storage engine for MySQL and MariaDB.

### Embedded Databases

*   [LevelDB (⭐40k)](https://github.com/google/leveldb) - a fast key-value storage library written at Google that provides an ordered mapping from string keys to string values.

### Business Intelligence

*   [Tableau](https://www.tableau.com/) - business intelligence platform.

### Data Visualization

*   [Kibana](https://www.elastic.co/products/kibana) - visualize logs and time-stamped data
*   [Plot.ly](https://plot.ly/) - Easy-to-use web service that allows for rapid creation of complex charts, from heatmaps to histograms. Upload data to create and style charts with Plotly's online spreadsheet. Fork others' plots.

### Internet of things and sensor data

*   [TempoIQ](https://www.tempoiq.com/) - Cloud-based sensor analytics.
*   [Pubnub](https://www.pubnub.com/) - Data stream network

## [Oct 17, 2015](/content/2015/10/17/README.md)

### Search engine and framework

*   [Sphinx Search Server](http://sphinxsearch.com/) - fulltext search engine.

## [Sep 21, 2015](/content/2015/09/21/README.md)

### Key Map Data Model

*   [Apache Accumulo](http://accumulo.apache.org/) - distributed key/value store, built on Hadoop.
*   [Apache Cassandra](http://cassandra.apache.org/) - column-oriented distributed datastore, inspired by BigTable.
*   [Apache HBase](http://hbase.apache.org/) - column-oriented distributed datastore, inspired by BigTable.

## [Sep 08, 2015](/content/2015/09/08/README.md)

### NewSQL Databases

*   [TiDB (⭐41k)](https://github.com/pingcap/tidb) - TiDB is a distributed SQL database. Inspired by the design of Google F1.

## [Sep 06, 2015](/content/2015/09/06/README.md)

### Applications

*   [Hermes (⭐872)](https://github.com/allegro/hermes) - asynchronous message broker built on top of Kafka.

## [Aug 10, 2015](/content/2015/08/10/README.md)

### Distributed Filesystem

*   [Seaweed-FS (⭐47)](https://github.com/chrislusf/seaweedfs) - simple and highly scalable distributed file system.

## [Jul 03, 2015](/content/2015/07/03/README.md)

### Key Map Data Model

*   [InfiniDB (⭐248)](https://github.com/infinidb/infinidb/) - is accessed through a MySQL interface and use massive parallel processing to parallelize queries.

### Scheduling

*   [Chronos](http://mesos.github.io/chronos/) - distributed and fault-tolerant scheduler.
*   [Linkedin Azkaban](https://azkaban.github.io/) - batch workflow job scheduler.

### System Deployment

*   [Apache Slider (⭐79)](https://github.com/apache/incubator-slider) - is a YARN application to deploy existing distributed applications on YARN.

### Applications

*   [Domino](https://www.dominodatalab.com/) - Run, scale, share, and deploy models — without any infrastructure.

### Data Visualization

*   [CartoDB](https://github.com/CartoDB/cartodb) - open-source or freemium hosting for geospatial databases with powerful front-end editing capabilities and a robust API.
*   [Crossfilter](http://square.github.io/crossfilter/) -  JavaScript library for exploring large multivariate datasets in the browser. Works well with dc.js and d3.js.
*   [Gephi (⭐6.7k)](https://github.com/gephi/gephi) - An award-winning open-source platform for visualizing and manipulating large graphs and network connections. It's like Photoshop, but for graphs. Available for Windows and Mac OS X.

## [Apr 20, 2015](/content/2015/04/20/README.md)

### Distributed Filesystem

*   [Tahoe-LAFS](https://www.tahoe-lafs.org/trac/tahoe-lafs) - decentralized cloud storage system.

## [Apr 14, 2015](/content/2015/04/14/README.md)

### Data Ingestion

*   [Linkedin Gobblin (⭐2.3k)](https://github.com/linkedin/gobblin) - linkedin's universal data ingestion framework.

## [Mar 30, 2015](/content/2015/03/30/README.md)

### Frameworks

*   [Tigon (⭐284)](https://github.com/caskdata/tigon) - High Throughput Real-time Stream Processing Framework.

## [Mar 22, 2015](/content/2015/03/22/README.md)

### Distributed Filesystem

*   [Google GFS](http://static.googleusercontent.com/media/research.google.com/en//archive/gfs-sosp2003.pdf) - distributed filesystem.

## [Mar 07, 2015](/content/2015/03/07/README.md)

### Data Visualization

*   [Airpal (⭐2.7k)](https://github.com/airbnb/airpal) - Web UI for PrestoDB.

## [Feb 28, 2015](/content/2015/02/28/README.md)

### Distributed Programming

*   [Metamarkets Druid](http://druid.io/) - framework for real-time analysis of large datasets.

## [Jan 18, 2015](/content/2015/01/18/README.md)

### Data Visualization

*   [D3Plus](http://d3plus.org) - A fairly robust set of reusable charts and styles for d3.js.

## [Jan 08, 2015](/content/2015/01/08/README.md)

### Data Visualization

*   [Echarts (⭐68k)](https://github.com/ecomfe/echarts) - Baidus enterprise charts.

## [Dec 29, 2014](/content/2014/12/29/README.md)

### Internet of things and sensor data

*   [IFTTT](https://ifttt.com/) - If this then that
*   [Evrything](https://evrythng.com/)- Making products smart

## [Nov 19, 2014](/content/2014/11/19/README.md)

### Data Visualization

*   [Banana (⭐674)](https://github.com/LucidWorks/banana) - visualize logs and time-stamped data stored in Solr. Port of Kibana.

## [Oct 22, 2014](/content/2014/10/22/README.md)

### Data Visualization / Graph Based approach

*   [The beauty of data visualization](https://www.youtube.com/watch?v=5Zg-C8AAIGg)
*   [Designing Data Visualizations with Noah Iliinsky](https://www.youtube.com/watch?v=R-oiKt7bUU8)
*   [Hans Rosling's 200 Countries, 200 Years, 4 Minutes](https://www.youtube.com/watch?v=jbkSRLYSojo)
*   [Ice Bucket Challenge Data Visualization](https://www.youtube.com/watch?v=qTEchen97rQ)

## [Oct 15, 2014](/content/2014/10/15/README.md)

### Internet of things and sensor data

*   [2lemetry](http://2lemetry.com/) - Platform for Internet of things.

## [Oct 14, 2014](/content/2014/10/14/README.md)

### Data Visualization

*   [C3](http://c3js.org/) - D3-based reusable chart library

## [Sep 07, 2014](/content/2014/09/07/README.md)

### Data Visualization

*   [Chartist.js (⭐94)](https://github.com/gionkunz/chartist-js) - another open source HTML5 Charts visualization.

## [Aug 24, 2014](/content/2014/08/24/README.md)

### Data Visualization / Graph Based approach

*   Other awesome lists [awesome-awesomeness (⭐34k)](https://github.com/bayandin/awesome-awesomeness).
*   Even more lists [awesome (⭐562k)](https://github.com/sindresorhus/awesome).
*   Another list? [list (⭐12k)](https://github.com/jnv/lists).
*   WTF! [awesome-awesome-awesome (⭐2.3k)](https://github.com/t3chnoboy/awesome-awesome-awesome).
*   Analytics [awesome-analytics (⭐4.3k)](https://github.com/onurakpolat/awesome-analytics).

## [Aug 20, 2014](/content/2014/08/20/README.md)

### Distributed Filesystem

*   [Disco DDFS](http://disco.readthedocs.org/en/latest/howto/ddfs.html) - distributed filesystem.

### Applications

*   [Adobe spindle (⭐330)](https://github.com/adobe-research/spindle) - Next-generation web analytics processing with Scala, Spark, and Parquet.

## [Aug 19, 2014](/content/2014/08/19/README.md)

### Key-value Data Model

*   [Aerospike](http://www.aerospike.com/) - NoSQL flash-optimized, in-memory. Open source and "Server code in 'C' (not Java or Erlang) precisely tuned to avoid context switching and memory copies."
*   [TreodeDB (⭐177)](https://github.com/Treode/store) - key-value store that's replicated and sharded and provides atomic multirow writes.

## [Aug 17, 2014](/content/2014/08/17/README.md)

### Data Visualization

*   [DC.js](http://dc-js.github.io/dc.js/) - Dimensional charting built to work natively with crossfilter rendered using d3.js. Excellent for connecting charts/additional metadata to hover events in D3.
*   [IPython](http://ipython.org/) - provides a rich architecture for interactive computing.

### 2013 - 2014

*   [2014](http://infolab.stanford.edu/~ullman/mmds/book.pdf) - **Stanford** - Mining of Massive Datasets.

## [Aug 05, 2014](/content/2014/08/05/README.md)

### Key Map Data Model

*   [Facebook HydraBase](https://code.facebook.com/posts/321111638043166/hydrabase-the-evolution-of-hbase-facebook/) - evolution of HBase made by Facebook.

### Columnar Databases

*   [Columnar Storage](http://the-paper-trail.org/blog/columnar-storage/) - an explanation of what columnar storage is and when you might want it.
*   [Actian Vector](http://www.actian.com/) - column-oriented analytic database.
*   [MonetDB](https://www.monetdb.org/) - column store database.

## [Aug 03, 2014](/content/2014/08/03/README.md)

### 2011 - 2012

*   [2012](http://vldb.org/pvldb/vol5/p1771_georgelee_vldb2012.pdf) - **Twitter** - The Unified Logging Infrastructure
    for Data Analytics at Twitter.

## [Aug 02, 2014](/content/2014/08/02/README.md)

### Frameworks

*   [Apache Hadoop](http://hadoop.apache.org/) - framework for distributed processing. Integrates MapReduce (parallel processing), YARN (job scheduling) and HDFS (distributed file system).

### Distributed Programming

*   [AddThis Hydra (⭐435)](https://github.com/addthis/hydra) - distributed data processing and storage system originally developed at AddThis.
*   [Apache DataFu](http://incubator.apache.org/projects/datafu.html) - collection of user-defined functions for Hadoop and Pig developed by LinkedIn.
*   [DataTorrent StrAM](https://www.datatorrent.com/) - real-time engine is designed to enable distributed, asynchronous, real time in-memory big-data computations in as unblocked a way as possible, with minimal overhead and impact on performance.

### Document Data Model

*   [Facebook Apollo](http://www.infoq.com/news/2014/06/facebook-apollo) - Facebook’s Paxos-like NoSQL database.

### Key-value Data Model

*   [Oracle NoSQL Database](http://www.oracle.com/technetwork/database/database-technologies/nosqldb/overview/index.html) - distributed key-value database by Oracle Corporation.

### Graph Data Model

*   [Gremlin (⭐1.9k)](https://github.com/tinkerpop/gremlin) - graph traversal Language.
*   [Infovore (⭐148)](https://github.com/paulhoule/infovore) - RDF-centric Map/Reduce framework.

### NewSQL Databases

*   [Actian Ingres](http://www.actian.com/products/operational-databases/) - commercially supported, open-source SQL relational database management system.
*   [Cockroach (⭐33k)](https://github.com/cockroachdb/cockroach) - Scalable, Geo-Replicated, Transactional Datastore.
*   [FoundationDB](https://foundationdb.com/) - distributed database, inspired by F1.
*   [Oracle TimesTen in-Memory Database](http://www.oracle.com/technetwork/database/database-technologies/timesten/overview/index.html) - in-memory, relational database management system with persistence and recoverability.

### Time-Series Databases

*   [OpenTSDB](http://opentsdb.net) - distributed time series database on top of HBase.

### SQL-like processing

*   [RainstorDB](http://rainstor.com/products/rainstor-database/) - database for storing petabyte-scale volumes of structured and semi-structured data.
*   [Trafodion](https://wiki.trafodion.org/wiki/index.php/Main_Page) - enterprise-class SQL-on-HBase solution targeting big data transactional or operational workloads.

### Data Ingestion

*   [LinkedIn White Elephant (⭐190)](https://github.com/linkedin/white-elephant) - log aggregator and dashboard.

### Service Programming

*   [Spotify Luigi (⭐19k)](https://github.com/spotify/luigi) - a Python package for building complex pipelines of batch jobs. It handles dependency resolution, workflow management, visualization, handling failures, command line integration, and much more.

### Scheduling

*   [Apache Oozie](http://oozie.apache.org/) - workflow job scheduler.

### Benchmarking

*   [PUMA Benchmarking](https://issues.apache.org/jira/browse/MAPREDUCE-5116) - benchmark suite for MapReduce applications.

### Security

*   [Apache Sentry](http://incubator.apache.org/projects/sentry.html) - security module for data stored in Hadoop.

### System Deployment

*   [Brooklyn](http://brooklyncentral.github.io/) - library that simplifies application deployment and management.

### Applications

*   [Apache OODT](http://oodt.apache.org/) - capturing, processing and sharing of data for NASA's scientific archives.

### Search engine and framework

*   [HBase Coprocessor](https://blogs.apache.org/hbase/entry/coprocessor_introduction) - implementation of Percolator, part of HBase.
*   [Lily HBase Indexer](http://ngdata.github.io/hbase-indexer/) - quickly and easily search for any content stored in HBase.

### PostgreSQL forks and evolutions

*   [HadoopDB](http://db.cs.yale.edu/hadoopdb/hadoopdb.html) - hybrid of MapReduce and DBMS.
*   [IBM Netezza](http://www-01.ibm.com/software/data/netezza/) - high-performance data warehouse appliances.
*   [Postgres-XL](http://www.postgres-xl.org/) - Scalable Open Source PostgreSQL-based Database Cluster.
*   [RecDB](http://www-users.cs.umn.edu/~sarwat/RecDB/) - Open Source Recommendation Engine Built Entirely Inside PostgreSQL.
*   [Stado](http://www.stormdb.com/community/stado) - open source MPP database system solely targeted at data warehousing and data mart applications.

### Memcached forks and evolutions

*   [Twemproxy (⭐12k)](https://github.com/twitter/twemproxy) - A fast, light-weight proxy for memcached and redis.

### Embedded Databases

*   [Actian PSQL](http://www.actian.com/products/operational-databases/) - ACID-compliant DBMS developed by Pervasive Software, optimized for embedding in applications.

### Data Visualization

*   [Cytoscape](http://cytoscape.github.io/) - JavaScript library for visualizing complex networks.
*   [Google Charts](https://developers.google.com/chart/) - simple charting API.
*   [Peity (⭐4.2k)](https://github.com/benpickles/peity) - Progressive SVG bar, line and pie charts.

## [Jul 29, 2014](/content/2014/07/29/README.md)

### Data Visualization

*   [Freeboard (⭐6.5k)](https://github.com/Freeboard/freeboard) - pen source real-time dashboard builder for IOT and other web mashups.

## [Jul 28, 2014](/content/2014/07/28/README.md)

### NewSQL Databases

*   [Datomic](http://www.datomic.com/) - distributed database designed to enable scalable, flexible and intelligent applications.

### Data Ingestion

*   [Heka (⭐3.4k)](https://github.com/mozilla-services/heka) - open source stream processing software system.

## [Jul 19, 2014](/content/2014/07/19/README.md)

### Business Intelligence

*   [Chartio](https://chartio.com) - lean business intelligence platform to visualize and explore your data.

## [Jul 12, 2014](/content/2014/07/12/README.md)

### Key-value Data Model

*   [Riak (⭐4k)](https://github.com/basho/riak) - a decentralized datastore.

### Applications

*   [Eventhub (⭐1.3k)](https://github.com/Codecademy/EventHub) - open source event analytics platform.

### Data Visualization

*   [Arbor (⭐2.7k)](https://github.com/samizdatco/arbor) - graph visualization library using web workers and jQuery.
*   [Cubism (⭐4.9k)](https://github.com/square/cubism) - JavaScript library for time series visualization.
*   [Envisionjs (⭐1.6k)](https://github.com/HumbleSoftware/envisionjs) - dynamic HTML5 visualization.
*   [Matplotlib (⭐24k)](https://github.com/matplotlib/matplotlib) - plotting with Python.
*   [Recline (⭐2.4k)](https://github.com/okfn/recline) - simple but powerful library for building data applications in pure Javascript and HTML.
*   [Sigma.js (⭐12k)](https://github.com/jacomyal/sigma.js) - JavaScript library dedicated to graph drawing.

## [Jul 11, 2014](/content/2014/07/11/README.md)

### Machine Learning

*   [brain (⭐8k)](https://github.com/harthur/brain) - Neural networks in JavaScript.
*   [convnetjs (⭐11k)](https://github.com/karpathy/convnetjs) - Deep Learning in Javascript. Train Convolutional Neural Networks (or ordinary ones) in your browser.
*   [Decider (⭐383)](https://github.com/danielsdeleo/Decider) - Flexible and Extensible Machine Learning in Ruby.
*   [MLPNeuralNet (⭐896)](https://github.com/nikolaypavlov/MLPNeuralNet) - Fast multilayer perceptron neural network library for iOS and Mac OS X.
*   [nupic (⭐6.3k)](https://github.com/numenta/nupic) - Numenta Platform for Intelligent Computing: a brain-inspired machine intelligence platform, and biologically accurate neural network based on cortical learning algorithms.
*   [scikit-learn (⭐69k)](https://github.com/scikit-learn/scikit-learn) - scikit-learn: machine learning in Python.

### Applications

*   [Snowplow (⭐7.1k)](https://github.com/snowplow/snowplow) - enterprise-strength web and event analytics, powered by Hadoop, Kinesis, Redshift and Postgres.

## [Jul 10, 2014](/content/2014/07/10/README.md)

### Key-value Data Model

*   [Tarantool (⭐3.7k)](https://github.com/tarantool/tarantool) - an efficient NoSQL database and a Lua application server.

## [Jul 09, 2014](/content/2014/07/09/README.md)

### SQL-like processing

*   [Apache Hive](http://hive.apache.org/) - SQL-like data warehouse system for Hadoop.
*   [Datasalt Splout SQL](http://www.datasalt.com/products/splout-sql/) - full SQL query engine for big datasets.
*   [Spark Catalyst (⭐45k)](https://github.com/apache/spark/tree/master/sql) - is a Query Optimization Framework for Spark and Shark.

### Data Ingestion

*   [Apache Flume](http://flume.apache.org/) - service to manage large amount of log data.
*   [Apache Kafka](http://kafka.apache.org/) - distributed publish-subscribe messaging system.
*   [Apache Sqoop](http://sqoop.apache.org/) - tool to transfer data between Hadoop and a structured datastore.
*   [HIHO (⭐91)](https://github.com/sonalgoyal/hiho) - framework for connecting disparate data sources with Hadoop.
*   [LinkedIn Kamikaze (⭐22)](https://github.com/linkedin/kamikaze) - utility package for compressing sorted integer arrays.
*   [Netflix Suro (⭐798)](https://github.com/Netflix/suro) - log agregattor like Storm and Samza based on Chukwa.
*   [Pinterest Secor (⭐1.9k)](https://github.com/pinterest/secor) - is a service implementing Kafka log persistance.

### Service Programming

*   [Akka Toolkit](http://akka.io/) - runtime for distributed, and fault tolerant event-driven applications on the JVM.
*   [Apache Avro](http://avro.apache.org/) - data serialization system.
*   [Apache Curator](http://curator.apache.org/) - Java libraries for Apache ZooKeeper.
*   [Apache Karaf](http://karaf.apache.org/) - OSGi runtime that runs on top of any OSGi framework.
*   [Apache Thrift](http://thrift.apache.org//) - framework to build binary protocols.
*   [Apache Zookeeper](http://zookeeper.apache.org/) - centralized service for process management.
*   [Spring XD (⭐472)](https://github.com/spring-projects/spring-xd) - distributed and extensible system for data ingestion, real time analytics, batch processing, and data export.
*   [Twitter Finagle](https://twitter.github.io/finagle/) - asynchronous network stack for the JVM.

### Scheduling

*   [Sparrow (⭐328)](https://github.com/radlab/sparrow) - scheduling platform.

### Machine Learning

*   [etcML](http://www.etcml.com/) - text classification with machine learning.
*   [Etsy Conjecture (⭐358)](https://github.com/etsy/Conjecture) - scalable Machine Learning in Scalding.
*   [MLbase](http://www.mlbase.org/) - distributed machine learning libraries for the BDAS stack.
*   [Spark MLlib](http://spark.apache.org/docs/0.9.0/mllib-guide.html) - a Spark implementation of some common machine learning (ML) functionality.
*   [Vowpal Wabbit (⭐8.8k)](https://github.com/JohnLangford/vowpal_wabbit/wiki) - learning system sponsored by Microsoft and Yahoo!.
*   [WEKA](http://www.cs.waikato.ac.nz/ml/weka/) - suite of machine learning software.

### Benchmarking

*   [Berkeley SWIM Benchmark (⭐128)](https://github.com/SWIMProjectUCB/SWIM/wiki) - real-world big data workload benchmark.
*   [Intel HiBench (⭐1.5k)](https://github.com/intel-hadoop/HiBench) - a Hadoop benchmark suite.

### Security

*   [Apache Knox Gateway](http://knox.apache.org/) - single point of secure access for Hadoop clusters.

### System Deployment

*   [Apache Ambari](http://ambari.apache.org/) - operational framework for Hadoop management.
*   [Apache Bigtop](http://bigtop.apache.org//) - system deployment framework for the Hadoop ecosystem.
*   [Apache Helix](http://helix.apache.org/) - cluster management framework.
*   [Apache Mesos](http://mesos.apache.org/) - cluster manager.
*   [Apache Whirr](http://whirr.apache.org/) - set of libraries for running cloud services.
*   [Buildoop](http://buildoop.github.io/) - Similar to Apache BigTop based on Groovy language.
*   [Cloudera HUE](http://gethue.com/) - web application for interacting with Hadoop.
*   [Facebook Prism](http://www.wired.com/2012/08/facebook-prism/) - multi datacenters replication system.
*   [Google Omega](https://www.youtube.com/watch?v=0ZFMlO98Jkc) - job scheduling and monitoring system.
*   [Marathon (⭐4k)](https://github.com/mesosphere/marathon) - Mesos framework for long-running services.

### Applications

*   [Apache Nutch](http://nutch.apache.org/) - open source web crawler.
*   [Apache Tika](https://tika.apache.org/) - content analysis toolkit.
*   [Eclipse BIRT](http://www.eclipse.org/birt/) - Eclipse-based reporting system.
*   [SparkR](http://amplab-extras.github.io/SparkR-pkg/) - R frontend for Spark.

### Search engine and framework

*   [Apache Lucene](http://lucene.apache.org/) - Search engine library.
*   [Apache Solr](http://lucene.apache.org/solr/) - Search platform for Apache Lucene.
*   [LinkedIn Bobo](http://senseidb.github.io/bobo/) - is a Faceted Search implementation written purely in Java, an extension to Apache Lucene.
*   [LinkedIn Cleo (⭐565)](https://github.com/linkedin/cleo) - is a flexible software library for enabling rapid development of partial, out-of-order and real-time typeahead search.
*   [LinkedIn Zoie (⭐368)](https://github.com/senseidb/zoie) - is a realtime search/indexing system written in Java.

### MySQL forks and evolutions

*   [Drizzle](http://www.drizzle.org/) - evolution of MySQL 6.0.
*   [MariaDB](https://mariadb.org/) - enhanced, drop-in replacement for MySQL.
*   [ProxySQL (⭐25)](https://github.com/renecannao/proxysql) - High Performance Proxy for MySQL.
*   [WebScaleSQL](http://webscalesql.org/) - is a collaboration among engineers from several companies that face similar challenges in running MySQL at scale.

### Memcached forks and evolutions

*   [Facebook McDipper](https://www.facebook.com/notes/facebook-engineering/mcdipper-a-key-value-cache-for-flash-storage/10151347090423920) - key/value cache for flash storage.
*   [Facebook Memcached](https://www.facebook.com/notes/facebook-engineering/scaling-memcache-at-facebook/10151411410803920) - fork of Memcache.
*   [Twitter Fatcache (⭐1.3k)](https://github.com/twitter/fatcache) - key/value cache for flash storage.
*   [Twitter Twemcache (⭐928)](https://github.com/twitter/twemcache) - fork of Memcache.

### Embedded Databases

*   [HanoiDB (⭐313)](https://github.com/krestenkrab/hanoidb) - Erlang LSM BTree Storage.
*   [RocksDB](http://rocksdb.org/) - embeddable persistent key-value store for fast storage based on LevelDB.

### Business Intelligence

*   [Jaspersoft](https://www.jaspersoft.com/) - powerful business intelligence suite.
*   [Microsoft](http://www.microsoft.com/en-us/server-cloud/solutions/business-intelligence/default.aspx) - business intelligence software and platform.
*   [Pentaho](http://www.pentaho.com/) - business intelligence platform.

### Data Visualization

*   [Chart.js](http://www.chartjs.org/) - open source HTML5 Charts visualizations.
*   [NVD3](http://nvd3.org/) - chart components for d3.js.

### Interesting Readings

*   [Big Data Benchmark](https://amplab.cs.berkeley.edu/benchmark/) - Benchmark of Redshift, Hive, Shark, Impala and Stiger/Tez.

### 2013 - 2014

*   [2013](https://amplab.cs.berkeley.edu/wp-content/uploads/2013/03/eurosys13-paper83.pdf) - **AMPLab** - Presto: Distributed Machine Learning and Graph Processing with Sparse Matrices.
*   [2013](https://amplab.cs.berkeley.edu/wp-content/uploads/2013/01/dmx1.pdf) - **AMPLab** - MLbase: A Distributed Machine-learning System.
*   [2013](https://amplab.cs.berkeley.edu/wp-content/uploads/2013/02/shark_sigmod2013.pdf) - **AMPLab** - Shark: SQL and Rich Analytics at Scale.
*   [2013](https://amplab.cs.berkeley.edu/wp-content/uploads/2013/05/grades-graphx_with_fonts.pdf) - **AMPLab** - GraphX: A Resilient Distributed Graph System on Spark.
*   [2013](http://research.microsoft.com/pubs/200169/now-vldb.pdf) - **Microsoft** - Scalable Progressive Analytics on Big Data in the Cloud.
*   [2013](http://static.druid.io/docs/druid.pdf) - **Metamarkets** - Druid: A Real-time Analytical Data Store.
*   [2013](http://db.disi.unitn.eu/pages/VLDBProgram/pdf/industry/p764-rae.pdf) - **Google** - Online, Asynchronous Schema Change in F1.
*   [2013](http://db.disi.unitn.eu/pages/VLDBProgram/pdf/industry/p734-akidau.pdf) - **Google** - MillWheel: Fault-Tolerant Stream Processing at Internet Scale.
*   [2013](http://db.disi.unitn.eu/pages/VLDBProgram/pdf/industry/p767-wiener.pdf) - **Facebook** - Scuba: Diving into Data at Facebook.
*   [2013](http://db.disi.unitn.eu/pages/VLDBProgram/pdf/industry/p871-curtiss.pdf) - **Facebook** - Unicorn: A System for Searching the Social Graph.
*   [2013](https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf) - **Facebook** - Scaling Memcache at Facebook.

### 2011 - 2012

*   [2012](https://amplab.cs.berkeley.edu/wp-content/uploads/2013/04/blinkdb_vldb12_demo.pdf) - **AMPLab** - Blink and It’s Done: Interactive Queries on Very Large Data.
*   [2012](https://www.usenix.org/system/files/login/articles/zaharia.pdf) - **AMPLab** - Fast and Interactive Analytics over Hadoop Data with Spark.
*   [2012](https://amplab.cs.berkeley.edu/wp-content/uploads/2012/03/mod482-xin1.pdf) - **AMPLab** - Shark: Fast Data Analysis Using Coarse-grained Distributed Memory.
*   [2012](https://www.usenix.org/legacy/event/nsdi11/tech/full_papers/Bolosky.pdf) - **Microsoft** - Paxos Replicated State Machines as the Basis of a High-Performance Data Store.
*   [2012](http://research.microsoft.com/pubs/178045/ppaoxs-paper29.pdf) - **Microsoft** - Paxos Made Parallel.
*   [2012](http://vldb.org/pvldb/vol5/p1436_alexanderhall_vldb2012.pdf) - **Google** - Processing a trillion cells per mouse click.
*   [2011](https://amplab.cs.berkeley.edu/wp-content/uploads/2011/06/euro118-ananthanarayanan.pdf) - **AMPLab** - Scarlett: Coping with Skewed Popularity Content in MapReduce Clusters.
*   [2011](https://amplab.cs.berkeley.edu/wp-content/uploads/2011/06/Mesos-A-Platform-for-Fine-Grained-Resource-Sharing-in-the-Data-Center.pdf) - **AMPLab** - Mesos: A Platform for Fine-Grained Resource Sharing in the Data Center.

### 2001 - 2010

*   [2010](https://www.usenix.org/legacy/event/osdi10/tech/full_papers/Beaver.pdf) - **Facebook** - Finding a needle in Haystack: Facebook’s photo storage.
*   [2010](https://amplab.cs.berkeley.edu/wp-content/uploads/2011/06/Spark-Cluster-Computing-with-Working-Sets.pdf) - **AMPLab** - Spark: Cluster Computing with Working Sets.
*   [2010](http://kowshik.github.io/JPregel/pregel_paper.pdf) - **Google** - Pregel: A System for Large-Scale Graph Processing.
*   [2007](http://www.read.seas.harvard.edu/~kohler/class/cs239-w08/decandia07dynamo.pdf) - **Amazon** - Dynamo: Amazon’s Highly Available Key-value Store.
*   [2006](http://static.googleusercontent.com/external_content/untrusted_dlcp/research.google.com/en//archive/bigtable-osdi06.pdf) - **Google** - Bigtable: A Distributed Storage System for Structured Data.

## [Jul 08, 2014](/content/2014/07/08/README.md)

### Distributed Programming

*   [AMPLab SIMR](http://databricks.github.io/simr/) - run Spark on Hadoop MapReduce v1.
*   [Apache Crunch](http://crunch.apache.org/) - a simple Java API for tasks like joining and data aggregation that are tedious to implement on plain MapReduce.
*   [Apache Gora](http://gora.apache.org/) - framework for in-memory data model and persistence.
*   [Apache Hama](http://hama.apache.org/) - BSP (Bulk Synchronous Parallel) computing framework.
*   [Apache Pig](https://pig.apache.org/) - high level language to express data analysis programs for Hadoop.
*   [Apache Twill](https://incubator.apache.org/projects/twill.html) - abstraction over YARN that reduces the complexity of developing distributed applications.
*   [Cascalog](http://cascalog.org/) - data processing and querying library.
*   [Cheetah](http://vldbarc.org/pvldb/vldb2010/pvldb_vol3/I08.pdf) - High Performance, Custom Data Warehouse on Top of MapReduce.
*   [Concurrent Cascading](http://www.cascading.org/) - framework for data management/analytics on Hadoop.
*   [Damballa Parkour (⭐257)](https://github.com/damballa/parkour) - MapReduce library for Clojure.
*   [Datasalt Pangool (⭐57)](https://github.com/datasalt/pangool) - alternative MapReduce paradigm.
*   [Facebook Corona](https://www.facebook.com/notes/facebook-engineering/under-the-hood-scheduling-mapreduce-jobs-more-efficiently-with-corona/10151142560538920) - Hadoop enhancement which removes single point of failure.
*   [Facebook Peregrine](http://peregrine_mapreduce.bitbucket.org/) - Map Reduce framework.
*   [Facebook Scuba](https://www.facebook.com/notes/facebook-engineering/under-the-hood-data-diving-with-scuba/10150599692628920) - distributed in-memory datastore.
*   [JAQL](https://code.google.com/p/jaql/) - declarative programming language for working with structured, semi-structured and unstructured data.
*   [Kite](http://kitesdk.org/docs/current/) - is a set of libraries, tools, examples, and documentation focused on making it easier to build systems on top of the Hadoop ecosystem.
*   [Nokia Disco](http://discoproject.org/) - MapReduce framework developed by Nokia.
*   [Stratosphere](http://stratosphere.eu/) - general purpose cluster computing framework.
*   [Twitter Scalding (⭐3.5k)](https://github.com/twitter/scalding) - Scala library for Map Reduce jobs, built on Cascading.
*   [Twitter Summingbird (⭐2.1k)](https://github.com/twitter/summingbird) - Streaming MapReduce with Scalding and Storm, by Twitter.

### Distributed Filesystem

*   [Apache HDFS](http://hadoop.apache.org/) - a way to store large files across multiple machines.
*   [Ceph Filesystem](http://ceph.com/ceph-storage/file-system/) - software storage platform designed.
*   [Facebook Haystack](https://www.facebook.com/note.php?note_id=76191543919) - object storage system.

### Document Data Model

*   [Crate Data](https://crate.io/) - is an open source massively scalable data store. It requires zero administration.
*   [jumboDB](http://comsysto.github.io/jumbodb/) - document oriented datastore over Hadoop.
*   [MarkLogic](http://www.marklogic.com/) - Schema-agnostic Enterprise NoSQL database technology.

### Key-value Data Model

*   [ElephantDB (⭐559)](https://github.com/nathanmarz/elephantdb) - Distributed database specialized in exporting data from Hadoop.
*   [LinkedIn Krati (⭐26)](https://github.com/linkedin-sna/sna-page/tree/master/krati) - is a simple persistent data store with very low latency and high throughput.
*   [Linkedin Voldemort](http://www.project-voldemort.com/voldemort/) - distributed key/value storage system.
*   [Storehaus (⭐466)](https://github.com/twitter/storehaus) - library to work with asynchronous key value stores, by Twitter.

### Graph Data Model

*   [Google Pregel](http://kowshik.github.io/JPregel/pregel_paper.pdf) - graph processing framework.
*   [GraphX](https://amplab.cs.berkeley.edu/publication/graphx-grades/) - resilient Distributed Graph System on Spark.
*   [Phoebus (⭐385)](https://github.com/xslogic/phoebus) - framework for large scale graph processing.
*   [Titan](http://thinkaurelius.github.io/titan/) - distributed graph database, built over Cassandra.

### NewSQL Databases

*   [Amazon RedShift](http://aws.amazon.com/redshift/) - data warehouse service, based on PostgreSQL.
*   [H-Store](http://hstore.cs.brown.edu/) - is an experimental main-memory, parallel database management system that is optimized for on-line transaction processing (OLTP) applications.
*   [Haeinsa (⭐160)](https://github.com/VCNC/haeinsa) - linearly scalable multi-row, multi-table transaction library for HBase based on Percolator.
*   [InfiniSQL](http://www.infinisql.org/) - infinity scalable RDBMS.
*   [MemSQL](http://www.memsql.com/) - in memory SQL database witho optimized columnar storage on flash.
*   [NuoDB](http://www.nuodb.com/) - SQL/ACID compliant distributed database.
*   [Sky](http://skydb.io/) - database used for flexible, high performance analysis of behavioral data.
*   [SymmetricDS](http://www.symmetricds.org/) - open source software for both file and database synchronization.