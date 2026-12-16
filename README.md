# Awesome-Data-Intelligence-Lakehouse-Platform

## Top Data Intelligence & Lakehouse Platform Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Open Table Formats (Iceberg, Delta, Hudi), Distributed SQL Query Engines, Lakehouse Catalogs, Real-Time OLAP Warehouses & AI-Native Data Platforms*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Intelligence & Lakehouse Platforms**. These platforms unify low-cost cloud object storage with ACID transactional reliability, high-speed distributed SQL analytics, streaming ingestion, governance catalogs, and native ML/AI workloads—eliminating silos between data lakes and enterprise data warehouses.



**Examples** include Databricks Data Intelligence Platform, Snowflake AI Data Cloud, Google BigQuery, Amazon Redshift, Microsoft Fabric, Teradata VantageCloud, Starburst Galaxy, Dremio Cloud, ClickHouse Cloud, and MotherDuck (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for open ACID lakehouse table formats (`Apache Iceberg`, `Delta Lake`, `Apache Hudi`, `Apache Paimon`), distributed & embedded SQL query engines (`Trino`, `Presto`, `DuckDB`, `Apache Doris`, `StarRocks`, `ClickHouse`, `Apache DataFusion`), unified lakehouse catalogs & governance (`Unity Catalog OSS`, `Apache Polaris`, `Project Nessie`, `Apache Gravitino`), and distributed compute & storage backbones (`Apache Spark`, `Apache Flink`, `MinIO`, `LakeFS`) — ideal for data architects, platform engineers, and AI infrastructure teams building sovereign lakehouse stacks.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| --- | --- | --- | --- | --- |
| **[Amazon Redshift](https://amazon.com)** | Cloud data warehouse and lakehouse analytics service integrating directly with Amazon S3 open table formats (Redshift Spectrum), zero-ETL operational database syncs, and SageMaker AI. | Serverless starts at **$0.375/RPU-hour** (60-sec min) + **$0.024/GB-mo** storage | **90-day free trial** with **$300 in credits** for Redshift Serverless compute | **$716.9B** FY2025 revenue (Amazon) |
| **[Google BigQuery](https://google.com)** | Serverless, petabyte-scale enterprise data warehouse and lakehouse engine with built-in BigLake Iceberg support, BigQuery ML, Vertex AI integration, and BI Engine acceleration. | On-demand queries start at **$6.25/TiB** scanned + **$0.023/GiB-mo** active storage | **Free forever**: **1 TiB/month** query processing & **10 GiB/month** active storage (BigQuery Sandbox) | **$402.8B** FY2025 revenue (Alphabet) |
| **[Microsoft Fabric](https://microsoft.com)** | All-in-one SaaS data analytics and lakehouse platform built around OneLake (Parquet/Delta), Synapse Data Engineering, Real-Time Intelligence, Power BI, and Copilot. | Pay-as-you-go F2 capacity starts at **$0.36/hr** (~$262.80/mo always-on) + **$0.023/GB-mo** OneLake storage | **60-day free trial** with F64-equivalent capacity & up to **1 TB** OneLake storage | **$281.7B** FY2025 revenue (Microsoft) |
| **[Databricks Data Intelligence Platform](https://databricks.com)** | Unified cloud lakehouse platform combining Apache Spark, Delta Lake, Unity Catalog governance, Databricks SQL, Mosaic AI, and Lakehouse Apps on open cloud storage. | Standard/Jobs Light starts at **$0.35–$0.50+/DBU** (plus cloud VM/storage costs) | **14–28 day free trial** with **~$400 in DBU credits** (plus free Community Edition for learning) | **$190B** valuation (~$7B+ ARR) |
| **[Snowflake AI Data Cloud](https://snowflake.com)** | Multi-cloud elastic data warehouse and lakehouse platform featuring separated storage and compute, native Apache Iceberg support, Snowpark, Cortex AI, and zero-copy Data Sharing. | Standard Edition starts at **$2.00/credit** + **$23/TB-mo** storage | **30-day free trial** with **$400 in credits** (no credit card required) | **~$75B–$90B** market cap ($4.68B FY2026 revenue) |
| **[ClickHouse Cloud](https://clickhouse.com)** | Serverless, ultra-fast columnar OLAP and real-time analytics cloud service powered by open-source ClickHouse with separated object storage and shared-merge-tree scaling. | Basic tier starts at **$0.2181/compute unit-hr** (~$159.21/mo always-on) + **$25.30/TB-mo** storage | **30-day free trial** with **$300 in credits** | **$25B** valuation (~$400M–$500M ARR) |
| **[Starburst Galaxy](https://starburst.io)** | Fully managed distributed SQL and Iceberg lakehouse platform powered by Trino enabling federated queries and cross-cloud analytics without data movement. | Pro tier starts at **$0.50/credit** (Enterprise $0.75/credit) | **30-day free trial** with **$500 in credits**; downgrades to **forever-free tier** (up to 3 clusters) | **$3.35B** valuation ($100M+ ARR) |
| **[Teradata VantageCloud](https://teradata.com)** | Enterprise hybrid and multi-cloud analytics and lakehouse platform uniting high-concurrency SQL, ClearScape Analytics AI/ML, and open object-store integration. | Elastic compute starts around **$4.80–$7.20+/hr** + **$23/TB-mo** storage | **30-day free trial** (Vantage Trial sandbox via request) | **~$3.0B–$3.5B** market cap ($1.67B TTM revenue) |
| **[Dremio Cloud](https://dremio.com)** | Self-service Apache Iceberg lakehouse platform featuring Apache Arrow acceleration, automated Reflections caching, Git-like Nessie catalog management, and semantic views. | Pay-as-you-go starts at **$0.20/DCU** (XS 32-DCU engine ~$6.40/hr) | **Free forever tier** (capped at Small engine size & metadata object limits) | **$2.0B** valuation (~$42M–$66M est. revenue) |
| **[MotherDuck](https://motherduck.com)** | Serverless cloud data warehouse built around open-source DuckDB enabling hybrid local-and-cloud SQL execution, instant Parquet/Iceberg querying, and effortless sharing. | Business plan starts at **$250/org/mo** + usage | **Free forever (Lite plan)**: **10 GB** storage, **10 hrs/mo** Pulse compute, up to 3 users | **$400M** valuation (~$10M–$13M est. revenue) |



## Open-Source GitHub Projects



- **[Apache Iceberg](https://github.com)**  

  The industry-standard open table format for huge analytic datasets bringing ACID transactions, hidden partitioning, schema evolution, and time travel to S3/GCS/ADLS object storage.



- **[Delta Lake](https://github.com)**  

  Open-source ACID transactional storage layer for data lakes providing time travel, Liquid Clustering, unified batch/streaming reads and writes, and multi-engine interoperability.



- **[Trino](https://github.com)**  

  High-performance distributed SQL query engine engineered for fast interactive analytics across Iceberg/Delta data lakes and federated relational/NoSQL databases.



- **[DuckDB](https://github.com)**  

  Blazing-fast in-process analytical SQL database serving as the premier single-node lakehouse engine for querying Parquet, Iceberg, Delta, and S3 files at memory bandwidth speeds.



- **[ClickHouse](https://github.com)**  

  Ultra-fast open-source columnar OLAP database capable of real-time ingestion and sub-second analytical SQL queries over trillions of rows and S3 data lake tables.



- **[Apache Spark](https://github.com)**  

  The foundational unified analytics engine for large-scale data engineering, distributed SQL, streaming processing, and machine learning across cloud lakehouses.



- **[Apache Doris](https://github.com)** & **[StarRocks](https://github.com)**  

  Next-generation MPP analytical databases and lakehouse query accelerators delivering sub-second BI concurrency over Apache Iceberg, Hudi, Delta Lake, and Hive tables.



- **[Unity Catalog (Open Source)](https://github.com)**  

  Open, multi-modal catalog for data and AI governing tabular datasets (Delta, Iceberg, UniForm), unstructured files, AI functions, and Delta Sharing across compute engines.



- **[Apache Polaris (Incubating)](https://github.com)**  

  Vendor-neutral open-source catalog implementation for Apache Iceberg supporting the Iceberg REST Catalog protocol, credential vending, and fine-grained RBAC.



- **[Apache Hudi](https://github.com)**  

  Open-source transactional data lake platform specializing in streaming upserts, incremental data processing, record-level indexing, and automated table compaction.



- **[Apache Paimon](https://github.com)**  

  Lakehouse storage format built for real-time streaming updates and high-throughput Flink/Spark CDC ingestion with primary-key LSM-tree merges.



- **[Project Nessie](https://github.com)**  

  Git-like transactional catalog for Apache Iceberg enabling multi-table atomic commits, zero-copy data branching, tagging, and CI/CD isolation across lakehouse tables.



- **[Apache Gravitino](https://github.com)**  

  High-performance federated metadata lake managing relational, lakehouse (Iceberg/Hudi/Paimon), messaging, and AI/fileset catalogs under a single unified namespace.



- **[Presto (PrestoDB)](https://github.com)**  

  Distributed SQL query engine created at Meta for low-latency, interactive ad-hoc analytics over petabyte-scale data lakes and heterogeneous data sources.



- **[Apache DataFusion](https://github.com)**  

  Extensible, high-speed query execution engine written in Rust on top of Apache Arrow, powering modern cloud-native lakehouse engines and custom analytical systems.



- **[MinIO](https://github.com)** & **[LakeFS](https://github.com)**  

  High-performance Kubernetes-native S3 object storage (`MinIO`) paired with Git-like data version control (`LakeFS`) for sovereign, reproducible lakehouse storage.



- **[Apache Flink](https://github.com)**  

  Stateful stream-processing framework powering continuous real-time lakehouse ingestion, streaming ETL, and event-driven intelligence pipelines.



- **[Apache XTable (formerly OneTable)](https://github.com)**  

  Omnidirectional metadata translator providing zero-copy interoperability across Apache Iceberg, Delta Lake, and Apache Hudi table formats.



### Additional Strong Open-Source Options



- **[dbt Core](https://github.com)** and **[SQLMesh](https://github.com)** for modular SQL transformations, testing, and Virtual Data Environments atop lakehouse engines.

- **[Apache Arrow & Parquet](https://github.com)** as the universal open columnar in-memory and storage standards underpinning the modern lakehouse ecosystem.

- **[Apache Superset](https://github.com)** and **[Metabase](https://github.com)** for self-service BI dashboards and SQL exploration directly over Trino, StarRocks, ClickHouse, and DuckDB.

- **[DataHub](https://github.com)** and **[OpenMetadata](https://github.com)** for enterprise data discovery, column-level lineage, and glossary governance.

- **[Ray](https://github.com)** and **[MLflow](https://github.com)** for distributed AI/ML training, inference, and model lifecycle management directly over lakehouse tables.
