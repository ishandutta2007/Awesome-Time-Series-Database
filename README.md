<p align="center">
  <img src="assets/banner.svg" alt="Awesome Time-Series Database Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Time-Series-Database/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Time-Series-Database?style=flat-square&color=gold" alt="Stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# ⏱️ Awesome-Time-Series-Database

## 🚀 Top Time-Series Database Tools Ecosystem

**Curated List of SaaS/Managed Platforms & Open-Source GitHub Projects**  

*Focused on High-Throughput Ingestion, Time-Bucketed Storage, Downsampling, IoT Telemetry, Observability Metrics & Real-Time Time-Series Analytics*  

**Last updated: December 2026**

This repository tracks notable **SaaS/managed platforms** and **open-source projects** for **Time-Series Databases (TSDB)**. These specialized databases are engineered to ingest, compress, index, downsample, and query massive volumes of timestamped events, IoT sensor readings, financial tick data, and infrastructure metrics at ultra-low latency.

**Examples** include MongoDB Time Series Collections, TimescaleDB, InfluxDB Cloud, QuestDB, Prometheus, VictoriaMetrics, TDengine, ClickHouse, Amazon Timestream, and Apache IoTDB (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for high-speed time-series storage engines, SQL/PromQL/Flux query engines, Rust/C++/Go TSDBs, IoT edge time-series stores, and distributed metric backends — ideal for IoT architects, quantitative engineers, SREs, and data platform builders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global time-series database market is estimated at roughly **$1.5B–$2.5B** in 2026, growing rapidly on the back of IoT telemetry, observability metrics, and real-time analytics workloads. The sector is **moderately fragmented**, with specialized open-source and cloud-native engines (e.g., Timescale, InfluxDB, Prometheus, VictoriaMetrics, ClickHouse, QuestDB) coexisting alongside hyperscaler offerings rather than a single winner-take-all leader.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon Timestream](https://aws.amazon.com/timestream/)** | Fast, scalable, serverless time-series database service on AWS for IoT and operational applications with automated memory-to-magnetic storage tiering. | **$0.50 per 1M writes** (1KB each), **$0.036/GB-hr** memory store, **$0.01/GB scanned** | **1-month free trial** via AWS Free Tier (up to **50 GB** magnetic storage & **750 hrs** In-Memory) | **~$2.3T** Market Cap (Amazon / AWS) |
| **[MongoDB Atlas (Time Series Collections)](https://mongodb.com)** | Managed multi-cloud document database featuring native columnar time-series collections, automatic bucketing, window functions, and TTL archival. | **$9/month** (Flex/M0+ paid) or **$0.08/hr** (M10 dedicated) | **Free Forever (M0)**: **512 MB** storage, shared RAM, up to **500** connections | **~$20B** Market Cap (Public: MDB) |
| **[Grafana Cloud Metrics (Mimir)](https://grafana.com)** | Horizontally scalable, long-term Prometheus-compatible time-series metrics service integrated with Grafana dashboards and alerting. | **$19/month** (Pro) + **$6.50 per 1k active series** overage | **Free Forever**: **10k** active Prometheus/Graphite series, **50 GB** logs, **14-day** retention | **~$6B** Valuation (Grafana Labs) |
| **[ClickHouse Cloud](https://clickhouse.com)** | Serverless columnar analytical and time-series database delivering extreme compression and real-time SQL aggregation over billions of rows. | **$50/month** (Basic) or **$0.214/hr** compute + **$25.32/TB-mo** storage | **30-day free trial** with **$300** in cloud credits | **~$2B** Valuation |
| **[Chronosphere](https://chronosphere.io)** | Cloud-native observability and high-cardinality time-series metrics platform built on open-source M3 technology for enterprise scale. | **$500/month** estimated enterprise starter (contracted per active series/GB) | **14-day free trial** / guided POC for enterprise teams | **~$1.6B** Valuation |
| **[InfluxDB Cloud (InfluxData)](https://influxdata.com)** | Serverless and dedicated cloud time-series platform built on Apache Arrow, Parquet, and DataFusion for high-cardinality metrics, events, and traces. | **$0.002/MB** data written + **$0.0005/GB-hr** storage (Serverless Pay-as-you-go) | **Free Forever**: **30-day** data retention, **5 MB/5 min** write limit, **10 GB** storage | **~$500M+** Valuation (InfluxData) |
| **[Timescale Cloud (TigerData)](https://tigerdata.com)** | Managed cloud PostgreSQL platform supercharged for time-series, real-time analytics, and vector workloads with automatic partitioning and tiered object storage. | **$29/month** (Starter: 0.5 vCPU, 2 GB RAM, 25 GB storage) | **30-day free trial** with full access to **100 GB** storage & **2 vCPU** | **~$350M+** Valuation (Timescale) |
| **[QuestDB Cloud](https://questdb.com)** | Managed high-performance time-series database engineered for sub-millisecond SQL queries, financial tick data, and high-throughput ingestion. | **$190/month** (4 vCPU, 16 GB RAM, 100 GB NVMe) | **14-day free trial** with **$200** in cloud credits | **~$200M+** Valuation |
| **[VictoriaMetrics Cloud](https://victoriametrics.com)** | Fully managed, cost-effective monitoring and time-series database-as-a-service supporting PromQL, MetricsQL, Graphite, and InfluxDB protocols. | **$0.05/hr** (~**$36/month** for 1 vCPU, 2 GB RAM, 50 GB storage) | **14-day free trial** with **$200** in cloud credits | **~$100M+** Valuation |
| **[TDengine Cloud](https://tdengine.com)** | Cloud-native time-series data platform designed for Industrial IoT and connected vehicles with built-in caching, stream processing, and data subscription. | **$99/month** (Starter: 2 vCPU, 4 GB RAM, 100 GB storage) | **Free Forever**: **10 GB** storage, **500K** write points/min, **1** database | **~$100M** Valuation |

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[Netdata](https://github.com/netdata/netdata)** <a href="https://github.com/netdata/netdata/stargazers"><img src="https://img.shields.io/github/stars/netdata/netdata?style=social&color=white" alt="GitHub_Stars"></a>  
  Real-time, per-second infrastructure monitoring and distributed time-series database engine with zero-configuration collectors and ML anomaly detection.

- **[Prometheus](https://github.com/prometheus/prometheus)** <a href="https://github.com/prometheus/prometheus/stargazers"><img src="https://img.shields.io/github/stars/prometheus/prometheus?style=social&color=white" alt="GitHub_Stars"></a>  
  CNCF graduated systems monitoring and time-series database featuring a multidimensional data model, PromQL query language, and pull-based scraping.

- **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** <a href="https://github.com/ClickHouse/ClickHouse/stargazers"><img src="https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white" alt="GitHub_Stars"></a>  
  Blazing-fast open-source column-oriented DBMS widely deployed for high-volume time-series analytics, log telemetry, and real-time observability.

- **[InfluxDB](https://github.com/influxdata/influxdb)** <a href="https://github.com/influxdata/influxdb/stargazers"><img src="https://img.shields.io/github/stars/influxdata/influxdb?style=social&color=white" alt="GitHub_Stars"></a>  
  Popular open-source time-series database built in Rust (v3 core on Apache Arrow/Parquet) for high-speed ingestion and SQL/InfluxQL querying of metrics and events.

- **[TDengine](https://github.com/taosdata/TDengine)** <a href="https://github.com/taosdata/TDengine/stargazers"><img src="https://img.shields.io/github/stars/taosdata/TDengine?style=social&color=white" alt="GitHub_Stars"></a>  
  High-performance open-source time-series database optimized for IoT, IIoT, and IT infrastructure with one-table-per-device modeling and SQL support.

- **[TimescaleDB](https://github.com/timescale/timescaledb)** <a href="https://github.com/timescale/timescaledb/stargazers"><img src="https://img.shields.io/github/stars/timescale/timescaledb?style=social&color=white" alt="GitHub_Stars"></a>  
  Open-source time-series and real-time analytics database packaged as a PostgreSQL extension with hypertables, continuous aggregates, and columnar compression.

- **[OpenObserve](https://github.com/openobserve/openobserve)** <a href="https://github.com/openobserve/openobserve/stargazers"><img src="https://img.shields.io/github/stars/openobserve/openobserve?style=social&color=white" alt="GitHub_Stars"></a>  
  Cloud-native observability platform written in Rust for logs, metrics, and time-series traces with Parquet storage and PromQL/SQL support.

- **[Vector](https://github.com/vectordotdev/vector)** <a href="https://github.com/vectordotdev/vector/stargazers"><img src="https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white" alt="GitHub_Stars"></a>  
  High-performance Rust-based observability data pipelines routing metrics and time-series events into TSDBs.

- **[VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics)** <a href="https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers"><img src="https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social&color=white" alt="GitHub_Stars"></a>  
  Fast, resource-efficient open-source time-series database and long-term remote storage for Prometheus offering high compression and MetricsQL.

- **[Telegraf](https://github.com/influxdata/telegraf)** <a href="https://github.com/influxdata/telegraf/stargazers"><img src="https://img.shields.io/github/stars/influxdata/telegraf?style=social&color=white" alt="GitHub_Stars"></a>  
  Plugin-driven open-source server agent used to collect and route time-series metrics from 300+ sources.

- **[QuestDB](https://github.com/questdb/questdb)** <a href="https://github.com/questdb/questdb/stargazers"><img src="https://img.shields.io/github/stars/questdb/questdb?style=social&color=white" alt="GitHub_Stars"></a>  
  Ultra-fast open-source time-series database featuring SIMD-accelerated column-oriented storage, InfluxDB Line Protocol ingestion, and PostgreSQL wire compatibility.

- **[Thanos](https://github.com/thanos-io/thanos)** <a href="https://github.com/thanos-io/thanos/stargazers"><img src="https://img.shields.io/github/stars/thanos-io/thanos?style=social&color=white" alt="GitHub_Stars"></a>  
  CNCF open-source highly available Prometheus setup with unlimited object-storage retention, global query view, and automatic downsampling.

- **[Apache Druid](https://github.com/apache/druid)** <a href="https://github.com/apache/druid/stargazers"><img src="https://img.shields.io/github/stars/apache/druid?style=social&color=white" alt="GitHub_Stars"></a>  
  High-performance, real-time open-source analytics database engineered for fast time-series slicing, event-driven ingestion, and sub-second OLAP queries.

- **[Nightingale](https://github.com/ccfos/nightingale)** <a href="https://github.com/ccfos/nightingale/stargazers"><img src="https://img.shields.io/github/stars/ccfos/nightingale?style=social&color=white" alt="GitHub_Stars"></a>  
  All-in-one cloud-native observability and alerting platform integrating seamlessly with Prometheus, VictoriaMetrics, and Mimir time-series backends.

- **[RisingWave](https://github.com/risingwavelabs/risingwave)** <a href="https://github.com/risingwavelabs/risingwave/stargazers"><img src="https://img.shields.io/github/stars/risingwavelabs/risingwave?style=social&color=white" alt="GitHub_Stars"></a>  
  Real-time SQL stream processing and continuous materialized rollups over incoming time-series streams.

- **[GreptimeDB](https://github.com/GreptimeTeam/greptimedb)** <a href="https://github.com/GreptimeTeam/greptimedb/stargazers"><img src="https://img.shields.io/github/stars/GreptimeTeam/greptimedb?style=social&color=white" alt="GitHub_Stars"></a>  
  Cloud-native, distributed open-source time-series database written in Rust supporting SQL, PromQL, and object-storage-backed separation of compute and storage.

- **[Apache IoTDB](https://github.com/apache/iotdb)** <a href="https://github.com/apache/iotdb/stargazers"><img src="https://img.shields.io/github/stars/apache/iotdb?style=social&color=white" alt="GitHub_Stars"></a>  
  Apache top-level open-source IoT native time-series database with edge-cloud synchronization, TsFile columnar format, and high-throughput ingestion.

- **[Apache Pinot](https://github.com/apache/pinot)** <a href="https://github.com/apache/pinot/stargazers"><img src="https://img.shields.io/github/stars/apache/pinot?style=social&color=white" alt="GitHub_Stars"></a>  
  Distributed open-source real-time OLAP and time-series datastore designed to ingest streaming events from Kafka and serve ultra-low-latency user-facing queries.

- **[Graphite (Carbon & Whisper)](https://github.com/graphite-project/graphite-web)** <a href="https://github.com/graphite-project/graphite-web/stargazers"><img src="https://img.shields.io/github/stars/graphite-project/graphite-web?style=social&color=white" alt="GitHub_Stars"></a>  
  Established open-source enterprise-ready monitoring and time-series storage engine for collecting, storing, and rendering numeric time-series data.

- **[Cortex](https://github.com/cortexproject/cortex)** <a href="https://github.com/cortexproject/cortex/stargazers"><img src="https://img.shields.io/github/stars/cortexproject/cortex?style=social&color=white" alt="GitHub_Stars"></a>  
  CNCF open-source horizontally scalable, multi-tenant Prometheus-as-a-Service time-series engine backed by cloud object stores and key-value databases.

- **[Grafana Mimir](https://github.com/grafana/mimir)** <a href="https://github.com/grafana/mimir/stargazers"><img src="https://img.shields.io/github/stars/grafana/mimir?style=social&color=white" alt="GitHub_Stars"></a>  
  Open-source, horizontally scalable, multi-tenant time-series database providing long-term storage for Prometheus metrics across object stores.

- **[OpenTSDB](https://github.com/OpenTSDB/opentsdb)** <a href="https://github.com/OpenTSDB/opentsdb/stargazers"><img src="https://img.shields.io/github/stars/OpenTSDB/opentsdb?style=social&color=white" alt="GitHub_Stars"></a>  
  Scalable, distributed open-source time-series database built atop Apache HBase and Cassandra for storing and serving massive infrastructure metrics.

- **[M3DB](https://github.com/m3db/m3)** <a href="https://github.com/m3db/m3/stargazers"><img src="https://img.shields.io/github/stars/m3db/m3?style=social&color=white" alt="GitHub_Stars"></a>  
  Distributed open-source time-series database and reverse index originally built at Uber to store billions of metrics with low-latency aggregation.

- **[Beringei](https://github.com/facebookarchive/beringei)** <a href="https://github.com/facebookarchive/beringei/stargazers"><img src="https://img.shields.io/github/stars/facebookarchive/beringei?style=social&color=white" alt="GitHub_Stars"></a>  
  Meta's Gorilla-paper in-memory time-series storage engine introducing delta-of-delta timestamp compression.

- **[Apache HoraeDB (CeresDB)](https://github.com/apache/horaedb)** <a href="https://github.com/apache/horaedb/stargazers"><img src="https://img.shields.io/github/stars/apache/horaedb?style=social&color=white" alt="GitHub_Stars"></a>  
  Apache open-source, high-performance distributed time-series database built in Rust for cloud-native observability and IoT workloads.

- **[GridDB](https://github.com/griddb/griddb)** <a href="https://github.com/griddb/griddb/stargazers"><img src="https://img.shields.io/github/stars/griddb/griddb?style=social&color=white" alt="GitHub_Stars"></a>  
  Open-source in-memory and disk-backed Key-Container time-series database tailored for IoT and big data.

- **[CnosDB](https://github.com/cnosdb/cnosdb)** <a href="https://github.com/cnosdb/cnosdb/stargazers"><img src="https://img.shields.io/github/stars/cnosdb/cnosdb?style=social&color=white" alt="GitHub_Stars"></a>  
  Cloud-native, distributed open-source time-series database written in Rust featuring high compression, multi-tenancy, and separation of compute and storage.

- **[RRDtool](https://github.com/oetiker/rrdtool-1.x)** <a href="https://github.com/oetiker/rrdtool-1.x/stargazers"><img src="https://img.shields.io/github/stars/oetiker/rrdtool-1.x?style=social&color=white" alt="GitHub_Stars"></a>  
  Classic open-source round-robin database and graphing system designed to store and consolidate fixed-size time-series network and system telemetry.

**Frameworks for building custom systems**: Combine **Telegraf** or **Vector** (telemetry ingestion), **TimescaleDB** or **QuestDB** (SQL time-series & financial ticks), **VictoriaMetrics** or **GreptimeDB** (high-cardinality Prometheus/IoT metrics), and **Grafana** (real-time visualization & alerting) for a complete open-source Time-Series Database stack.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful! ⭐

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Time-Series-Database&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Time-Series-Database&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Time-Series-Database&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Time-Series-Database&type=date&legend=top-left)

## 💖 Support

Thank you for visiting and using **Awesome-Time-Series-Database**! 🙏 If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new tools
- 📢 **Sharing** it with your team and community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Time-series databases handle continuous high-throughput write loads; production deployments require careful capacity planning around cardinality limits, retention/downsampling policies, disk IOPS, and compaction tuning.
- Self-hosted open-source TSDB clusters require proper authentication, TLS encryption, network isolation, and snapshot backups to object storage.

---
