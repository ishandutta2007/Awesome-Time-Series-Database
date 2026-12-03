# Awesome-Time-Series-Database

# Top Time-Series Database Tools Ecosystem

**Curated List of SaaS/Managed Platforms & Open-Source GitHub Projects**  
*Focused on High-Throughput Ingestion, Time-Bucketed Storage, Downsampling, IoT Telemetry, Observability Metrics & Real-Time Time-Series Analytics*  
**Last updated: December 2026**

This repository tracks notable **SaaS/managed platforms** and **open-source projects** for **Time-Series Databases (TSDB)**. These specialized databases are engineered to ingest, compress, index, downsample, and query massive volumes of timestamped events, IoT sensor readings, financial tick data, and infrastructure metrics at ultra-low latency.

**Examples** include MongoDB Time Series Collections, TimescaleDB, InfluxDB Cloud, QuestDB, Prometheus, VictoriaMetrics, TDengine, ClickHouse, Amazon Timestream, and Apache IoTDB (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for high-speed time-series storage engines, SQL/PromQL/Flux query engines, Rust/C++/Go TSDBs, IoT edge time-series stores, and distributed metric backends — ideal for IoT architects, quantitative engineers, SREs, and data platform builders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[MongoDB Atlas (Time Series Collections)](https://mongodb.com)**  
  Managed multi-cloud document database featuring native columnar time-series collections, automatic bucketing, window functions, and TTL archival.

- **[Timescale Cloud (TigerData)](https://tigerdata.com)**  
  Managed cloud PostgreSQL platform supercharged for time-series, real-time analytics, and vector workloads with automatic partitioning and tiered object storage.

- **[InfluxDB Cloud (InfluxData)](https://influxdata.com)**  
  Serverless and dedicated cloud time-series platform built on Apache Arrow, Parquet, and DataFusion for high-cardinality metrics, events, and traces.

- **[QuestDB Cloud](https://questdb.com)**  
  Managed high-performance time-series database engineered for sub-millisecond SQL queries, financial tick data, and high-throughput ingestion.

- **[VictoriaMetrics Cloud](https://victoriametrics.com)**  
  Fully managed, cost-effective monitoring and time-series database-as-a-service supporting PromQL, MetricsQL, Graphite, and InfluxDB protocols.

- **[TDengine Cloud](https://tdengine.com)**  
  Cloud-native time-series data platform designed for Industrial IoT and connected vehicles with built-in caching, stream processing, and data subscription.

- **[ClickHouse Cloud](https://clickhouse.com)**  
  Serverless columnar analytical and time-series database delivering extreme compression and real-time SQL aggregation over billions of rows.

- **[Amazon Timestream](https://amazon.com)**  
  Fast, scalable, serverless time-series database service on AWS for IoT and operational applications with automated memory-to-magnetic storage tiering.

- **[Grafana Cloud Metrics (Mimir)](https://grafana.com)**  
  Horizontally scalable, long-term Prometheus-compatible time-series metrics service integrated with Grafana dashboards and alerting.

- **[Chronosphere](https://chronosphere.io)**  
  Cloud-native observability and high-cardinality time-series metrics platform built on open-source M3 technology for enterprise scale.


## Open-Source GitHub Projects

- **[TimescaleDB](https://github.com)**  
  Open-source time-series and real-time analytics database packaged as a PostgreSQL extension with hypertables, continuous aggregates, and columnar compression.

- **[InfluxDB](https://github.com)**  
  Popular open-source time-series database built in Rust (v3 core on Apache Arrow/Parquet) for high-speed ingestion and SQL/InfluxQL querying of metrics and events.

- **[QuestDB](https://github.com)**  
  Ultra-fast open-source time-series database featuring SIMD-accelerated column-oriented storage, InfluxDB Line Protocol ingestion, and PostgreSQL wire compatibility.

- **[Prometheus](https://github.com)**  
  CNCF graduated systems monitoring and time-series database featuring a multidimensional data model, PromQL query language, and pull-based scraping.

- **[VictoriaMetrics](https://github.com)**  
  Fast, resource-efficient open-source time-series database and long-term remote storage for Prometheus offering high compression and MetricsQL.

- **[TDengine](https://github.com)**  
  High-performance open-source time-series database optimized for IoT, IIoT, and IT infrastructure with one-table-per-device modeling and SQL support.

- **[ClickHouse](https://github.com)**  
  Blazing-fast open-source column-oriented DBMS widely deployed for high-volume time-series analytics, log telemetry, and real-time observability.

- **[Apache IoTDB](https://github.com)**  
  Apache top-level open-source IoT native time-series database with edge-cloud synchronization, TsFile columnar format, and high-throughput ingestion.

- **[GreptimeDB](https://github.com)**  
  Cloud-native, distributed open-source time-series database written in Rust supporting SQL, PromQL, and object-storage-backed separation of compute and storage.

- **[Grafana Mimir](https://github.com)**  
  Open-source, horizontally scalable, multi-tenant time-series database providing long-term storage for Prometheus metrics across object stores.

- **[Thanos](https://github.com)**  
  CNCF open-source highly available Prometheus setup with unlimited object-storage retention, global query view, and automatic downsampling.

- **[Cortex](https://github.com)**  
  CNCF open-source horizontally scalable, multi-tenant Prometheus-as-a-Service time-series engine backed by cloud object stores and key-value databases.

- **[M3DB](https://github.com)**  
  Distributed open-source time-series database and reverse index originally built at Uber to store billions of metrics with low-latency aggregation.

- **[OpenTSDB](https://github.com)**  
  Scalable, distributed open-source time-series database built atop Apache HBase and Cassandra for storing and serving massive infrastructure metrics.

- **[Apache Druid](https://github.com)**  
  High-performance, real-time open-source analytics database engineered for fast time-series slicing, event-driven ingestion, and sub-second OLAP queries.

- **[Apache Pinot](https://github.com)**  
  Distributed open-source real-time OLAP and time-series datastore designed to ingest streaming events from Kafka and serve ultra-low-latency user-facing queries.

- **[CnosDB](https://github.com)**  
  Cloud-native, distributed open-source time-series database written in Rust featuring high compression, multi-tenancy, and separation of compute and storage.

- **[Lindorm / CeresDB (HoraeDB)](https://github.com)**  
  Apache open-source, high-performance distributed time-series database built in Rust for cloud-native observability and IoT workloads.

- **[RRDtool](https://github.com)**  
  Classic open-source round-robin database and graphing system designed to store and consolidate fixed-size time-series network and system telemetry.

- **[Graphite (Carbon & Whisper)](https://github.com)**  
  Established open-source enterprise-ready monitoring and time-series storage engine for collecting, storing, and rendering numeric time-series data.

### Additional Strong Open-Source Options

- **[Telegraf](https://github.com)** for the plugin-driven open-source server agent used to collect and route time-series metrics from 300+ sources.
- **[Vector](https://github.com)** for high-performance Rust-based observability data pipelines routing metrics and time-series events into TSDBs.
- **[Beringei](https://github.com)** for Meta's Gorilla-paper in-memory time-series storage engine introducing delta-of-delta timestamp compression.
- **[GridDB](https://github.com)** for an open-source in-memory and disk-backed Key-Container time-series database tailored for IoT and big data.
- **[RisingWave](https://github.com)** for real-time SQL stream processing and continuous materialized rollups over incoming time-series streams.

**Frameworks for building custom systems**: Combine **Telegraf** or **Vector** (telemetry ingestion), **TimescaleDB** or **QuestDB** (SQL time-series & financial ticks), **VictoriaMetrics** or **GreptimeDB** (high-cardinality Prometheus/IoT metrics), and **Grafana** (real-time visualization & alerting) for a complete open-source Time-Series Database stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Time-series databases handle continuous high-throughput write loads; production deployments require careful capacity planning around cardinality limits, retention/downsampling policies, disk IOPS, and compaction tuning.
- Self-hosted open-source TSDB clusters require proper authentication, TLS encryption, network isolation, and snapshot backups to object storage.

---
