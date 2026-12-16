<p align="center">
  <img src="assets/banner.svg" alt="Awesome Data Intelligence & Lakehouse Platform Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/Data%20Lakehouse-Open%20Table%20Formats-0EA5E9?style=flat-square" alt="Data Lakehouse" />
  <img src="https://img.shields.io/badge/Updated-December%202026-10B981?style=flat-square" alt="Last Updated" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Data Intelligence & Lakehouse Platform

> **Curated List of Top SaaS Data Intelligence Platforms & Open-Source Lakehouse GitHub Projects**  
> *Focused on Open Table Formats (Apache Iceberg, Delta Lake, Apache Hudi, Apache Paimon), Distributed SQL Query Engines, Lakehouse Catalogs, Real-Time OLAP Warehouses & AI-Native Data Platforms.*

**Last updated: December 2026**

This repository tracks the leading **cloud SaaS platforms** and **open-source GitHub projects** in the **Data Intelligence & Lakehouse Platform** ecosystem. Modern lakehouse architectures unify low-cost cloud object storage (S3, GCS, ADLS) with ACID transactional reliability, high-speed distributed SQL analytics, streaming ingestion, unified governance catalogs, and native ML/AI workloads—eliminating silos between data lakes and enterprise data warehouses.

**Key Topics:** `data-lakehouse` · `data-intelligence` · `apache-iceberg` · `delta-lake` · `distributed-sql` · `olap` · `unity-catalog` · `duckdb`

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global data lakehouse market is estimated at **$17.1 billion to $20.5 billion in 2026** (up from ~$15.8 billion in 2025), expanding at an **18%–23% CAGR** driven by enterprise GenAI pipelines and lake-warehouse consolidation. The commercial market is **concentrated (oligopolistic)** rather than fragmented, with the **top 5 players** (Databricks, Microsoft, AWS, Google, and Snowflake) commanding **over 68% of total market share** while the ecosystem standardizes around open table formats like Apache Iceberg and Delta Lake.

---

## ☁️ SaaS/Hosted Platforms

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

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending). Click any Stars_Badge to view the repository's stargazers.*

- **[MinIO](https://github.com/minio/minio)** [![GitHub_Stars](https://img.shields.io/github/stars/minio/minio?style=social&color=white)](https://github.com/minio/minio/stargazers)  
  High-performance, Kubernetes-native S3-compatible object storage serving as the sovereign storage backbone for modern data lakehouses.

- **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  Ultra-fast open-source columnar OLAP database capable of real-time ingestion and sub-second analytical SQL queries over trillions of rows and S3 data lake tables.

- **[Apache Spark](https://github.com/apache/spark)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/spark?style=social&color=white)](https://github.com/apache/spark/stargazers)  
  The foundational unified analytics engine for large-scale data engineering, distributed SQL, streaming processing, and machine learning across cloud lakehouses.

- **[DuckDB](https://github.com/duckdb/duckdb)** [![GitHub_Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  Blazing-fast in-process analytical SQL database serving as the premier single-node lakehouse engine for querying Parquet, Iceberg, Delta, and S3 files at memory bandwidth speeds.

- **[Apache Flink](https://github.com/apache/flink)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/flink?style=social&color=white)](https://github.com/apache/flink/stargazers)  
  Stateful stream-processing framework powering continuous real-time lakehouse ingestion, streaming ETL, and event-driven intelligence pipelines.

- **[Apache Arrow](https://github.com/apache/arrow)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/arrow?style=social&color=white)](https://github.com/apache/arrow/stargazers)  
  Universal cross-language columnar in-memory data format and zero-copy IPC standard underpinning modern lakehouse query engines.

- **[Presto (PrestoDB)](https://github.com/prestodb/presto)** [![GitHub_Stars](https://img.shields.io/github/stars/prestodb/presto?style=social&color=white)](https://github.com/prestodb/presto/stargazers)  
  Distributed SQL query engine created at Meta for low-latency, interactive ad-hoc analytics over petabyte-scale data lakes and heterogeneous data sources.

- **[Apache Doris](https://github.com/apache/doris)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers)  
  Next-generation MPP analytical database and lakehouse query accelerator delivering sub-second BI concurrency over Apache Iceberg, Hudi, Delta Lake, and Hive tables.

- **[Trino](https://github.com/trinodb/trino)** [![GitHub_Stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers)  
  High-performance distributed SQL query engine engineered for fast interactive analytics across Iceberg/Delta data lakes and federated relational/NoSQL databases.

- **[StarRocks](https://github.com/StarRocks/starrocks)** [![GitHub_Stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers)  
  Linux Foundation-hosted MPP analytical database offering vectorized execution and materialized views directly over open lakehouse table formats.

- **[Apache DataFusion](https://github.com/apache/arrow-datafusion)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/arrow-datafusion?style=social&color=white)](https://github.com/apache/arrow-datafusion/stargazers)  
  Extensible, high-speed query execution engine written in Rust on top of Apache Arrow, powering modern cloud-native lakehouse engines and custom analytical systems.

- **[Apache Iceberg](https://github.com/apache/iceberg)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/iceberg?style=social&color=white)](https://github.com/apache/iceberg/stargazers)  
  The industry-standard open table format for huge analytic datasets bringing ACID transactions, hidden partitioning, schema evolution, and time travel to S3/GCS/ADLS object storage.

- **[Delta Lake](https://github.com/delta-io/delta)** [![GitHub_Stars](https://img.shields.io/github/stars/delta-io/delta?style=social&color=white)](https://github.com/delta-io/delta/stargazers)  
  Open-source ACID transactional storage layer for data lakes providing time travel, Liquid Clustering, unified batch/streaming reads and writes, and multi-engine interoperability.

- **[Apache Hudi](https://github.com/apache/hudi)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/hudi?style=social&color=white)](https://github.com/apache/hudi/stargazers)  
  Open-source transactional data lake platform specializing in streaming upserts, incremental data processing, record-level indexing, and automated table compaction.

- **[LakeFS](https://github.com/treeverse/lakeFS)** [![GitHub_Stars](https://img.shields.io/github/stars/treeverse/lakeFS?style=social&color=white)](https://github.com/treeverse/lakeFS/stargazers)  
  Git-like data version control for object storage enabling zero-copy branching, atomic commits, and reproducible CI/CD workflows for data lakes.

- **[Unity Catalog (Open Source)](https://github.com/unitycatalog/unitycatalog)** [![GitHub_Stars](https://img.shields.io/github/stars/unitycatalog/unitycatalog?style=social&color=white)](https://github.com/unitycatalog/unitycatalog/stargazers)  
  Open, multi-modal catalog for data and AI governing tabular datasets (Delta, Iceberg, UniForm), unstructured files, AI functions, and Delta Sharing across compute engines.

- **[Apache Gravitino](https://github.com/apache/gravitino)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/gravitino?style=social&color=white)](https://github.com/apache/gravitino/stargazers)  
  High-performance federated metadata lake managing relational, lakehouse (Iceberg/Hudi/Paimon), messaging, and AI/fileset catalogs under a single unified namespace.

- **[Apache Paimon](https://github.com/apache/paimon)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/paimon?style=social&color=white)](https://github.com/apache/paimon/stargazers)  
  Lakehouse storage format built for real-time streaming updates and high-throughput Flink/Spark CDC ingestion with primary-key LSM-tree merges.

- **[Apache Polaris (Incubating)](https://github.com/apache/polaris)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/polaris?style=social&color=white)](https://github.com/apache/polaris/stargazers)  
  Vendor-neutral open-source catalog implementation for Apache Iceberg supporting the Iceberg REST Catalog protocol, credential vending, and fine-grained RBAC.

- **[Project Nessie](https://github.com/projectnessie/nessie)** [![GitHub_Stars](https://img.shields.io/github/stars/projectnessie/nessie?style=social&color=white)](https://github.com/projectnessie/nessie/stargazers)  
  Git-like transactional catalog for Apache Iceberg enabling multi-table atomic commits, zero-copy data branching, tagging, and CI/CD isolation across lakehouse tables.

---

## 🤝 How to Contribute

Contributions are welcome! Open a Pull Request to add or update SaaS platforms or open-source lakehouse projects. Please keep descriptions factual, include official links, and verify pricing/star metrics.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Data-Intelligence-Lakehouse-Platform&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Data-Intelligence-Lakehouse-Platform&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Data Intelligence & Lakehouse Platform**! If you found this curated list helpful:

- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize your own lakehouse stack reference
- 📢 **Share** it with data engineers, architects, and AI infrastructure teams
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing curation and updates!
