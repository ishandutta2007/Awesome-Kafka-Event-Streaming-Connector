# 🎯 Awesome Kafka Event Streaming Connectors

![Awesome Kafka Event Streaming Connectors Banner](assets/banner.svg)

<!-- Badges -->
<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Kafka-Event-Streaming-Connector"><img alt="GitHub_Stars" src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Kafka-Event-Streaming-Connector?style=social&color=white" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Kafka-Event-Streaming-Connector/fork"><img alt="GitHub Forks" src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Kafka-Event-Streaming-Connector?style=social&color=white" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

---

## 📊 Sector Overview & Market Dynamics

| Metric | Details |
|--------|---------|
| **Estimated Market Size (2024)** | **$2.8B–$3.5B** (Kafka Connect & Managed Streaming connectors market) |
| **Projected CAGR (2024–2030)** | **~22–25%** driven by real-time analytics, CDC adoption, and cloud-native architectures |
| **Market Structure** | **Moderately Concentrated** — Top 3 vendors (Confluent, AWS, Redpanda) control ~55–60% of managed connector revenue; long tail of 50+ niche SaaS & open-source connectors creates healthy fragmentation at the integration layer |
| **Key Trends** | Diskless/cloud-native brokers (WarpStream, Redpanda), tiered connector pricing (Confluent), serverless per-request models (Upstash), BYOC deployments for data sovereignty |

> **Why this matters**: The connector layer is where the real differentiation happens. While broker compatibility is table stakes, the *breadth of managed connectors*, *pricing transparency*, and *operational simplicity* determine TCO. Open-source CDC (Debezium) remains the de facto standard for database→Kafka; the battle is now in *managed connector operations* and *pricing models*.

---

## ☁️ SaaS / Hosted Platforms

*Sorted by company valuation/revenue (descending)*

| # | Platform | Company Valuation / Revenue | Pricing (Starting Tier) | Free Tier Limits | Connector Count | Best For |
|---|----------|----------------------------|-------------------------|------------------|-----------------|----------|
| 1 | **Amazon MSK Connect** | **AWS: $1.3T market cap** (2024) | **$0.11 / MCU-hour** (1 MCU = 1 vCPU + 4 GB RAM) in `us-east-1`<br>~$80/mo for 1 MCU × 730 hrs | **AWS Free Tier**: 750 MCU-hours/month for 12 months (then pay-as-you-go) | 40+ (AWS + partner connectors) | AWS-native teams wanting managed Kafka Connect with MCU-based autoscaling |
| 2 | **Confluent Cloud** | **$7.2B market cap** (CFLT, Dec 2024) | **Task-based tiered pricing**:<br>• Object/File Stores: **$0.01–$0.05/task-hr**<br>• Data Warehouses/JDBC: **$0.02–$0.10/task-hr**<br>• SaaS/CDC/Databases: **$0.06–$0.30/task-hr**<br>• Premium: **$0.60–$3.00/task-hr**<br>+ **$0.28/hr** for Dedicated Connect cluster<br>+ **$0.03/task-hr** PrivateLink<br>+ **$0.05/task-hr** custom SMT<br>Throughput: **$0.10–$0.25/GB** (decompressed) | **Confluent Cloud Free Trial**: **$400 credits** for 60 days (~30 days typical eval). No perpetual free tier. After trial: pay-as-you-go only. | **120+** (80+ fully managed) | Teams wanting the broadest managed connector catalog with tiered pricing that rewards scale |
| 3 | **MongoDB Connector for Apache Kafka** | **MongoDB: $26B market cap** (MDB, Dec 2024) | **Connector is free** (Apache 2.0); hosting via **partner services** (Confluent Cloud, Aiven, Amazon MSK, self-managed). Partner pricing applies. | **MongoDB Atlas Free Tier**: **M0 cluster** (shared RAM, 512 MB storage, no replica set). Connector runs on partner — no separate free tier. | 2 (Source + Sink) | Teams wanting official MongoDB-maintained bidirectional Kafka↔MongoDB integration via partner hosting |
| 4 | **Redpanda Cloud** | **$1.0B valuation** (Series D, Nov 2023) | **BYOC (Bring Your Own Cloud)**: Custom quote. **Redpanda Serverless**: **$0.25/GB in** + **$0.15/GB out** + **$0.10/GB stored/mo**. Dedicated clusters: **~$0.45/hr per node** (3-node min). | **Redpanda Cloud Free Trial**: **$300 credits** for 30 days. No perpetual free tier. Self-managed OSS: free forever. | Native: Schema Registry, HTTP Proxy, Connect (beta). 50+ via Kafka Connect. | Teams wanting Kafka API compatibility with lower ops overhead, JVM-free, data sovereignty via BYOC |
| 5 | **Aiven for Apache Kafka** | **$3.2B valuation** (Series D, June 2022) | **Standard Kafka (diskless)**: **$0.18/GB/mo** storage + **$0.12/GB** network egress. **Kafka Connect**: **+$0.10/hr per worker** (Professional tier). **Classic Kafka**: node-based (~$0.15/hr per node). | **Aiven Free Tier**: **Developer plan** — **30 days free**, then **$0.00/mo** for hobby: **1 GiB storage, 10 GiB/mo network**, single-node, no SLA. Kafka Connect not included on free tier. | 80+ connectors (including Debezium, JDBC, Elasticsearch, S3, Snowflake, OpenSearch) | Teams wanting managed Kafka with path from free eval to production + MirrorMaker 2 for multi-region |
| 6 | **StreamSets (IBM)** | **IBM: $130B revenue** (2023) | **StreamSets Platform**: Custom enterprise licensing. **Cloud**: **~$2,000–$5,000/mo** starting (Control Hub + 2 engines). **Data Collector Edge**: free OSS. | **30-day free trial** (full platform). **Data Collector OSS**: free forever (self-managed). No perpetual SaaS free tier. | 50+ stages (Kafka, JDBC, HTTP, cloud storage, databases) | Enterprises wanting centralized pipeline control plane with on-prem data plane — not a pure connector catalog |
| 7 | **WarpStream** | **$150M valuation** (Series A, 2023) | **Standard Topics**: **$0.25/GB in** + **$0.15/GB out** + **$0.03/GB/mo** S3 storage. **Lightning Topics** (S3 Express One Zone): **~8× storage cost** ($0.24/GB/mo), **33 ms median produce latency**. Agent: **$0.10/hr per Agent**. | **WarpStream Free Trial**: **$100 credits** for 14 days. No perpetual free tier. BYOC — data plane in your VPC. | Kafka Connect compatible (run your own connectors on Agents). 19 Kafka protocol APIs. | Teams wanting cloud-native, diskless Kafka with zero inter-AZ fees & object-storage economics |
| 8 | **Upstash Kafka** | **~$50M valuation** (private, ~$50M raised) | **Serverless**: **$0.20 per 100k requests** ($0.60/GB). **Provisioned**: **$0.15/GB/mo** storage + **$0.10/GB** egress. | **Free Tier (forever)**: **10,000 messages/day**, **256 MB max storage**, **1 partition**, **1 consumer group**, **7-day retention**. No credit card required. | Native REST/WS producer/consumer. Kafka Connect via self-managed workers. | Teams wanting serverless Kafka with request-based pricing for low-volume, edge, or dev workloads |

---

## 🔓 Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending) — badges link to stargazers page*

| # | Project | ⭐ GitHub_Stars | Description | License | Primary Use Case |
|---|---------|---------|-------------|---------|------------------|
| 1 | **[Debezium](https://github.com/debezium/debezium)** | [![Debezium Stars](https://img.shields.io/github/stars/debezium/debezium?style=social&color=white)](https://github.com/debezium/debezium/stargazers) | Open-source CDC platform — captures row-level changes from PostgreSQL, MySQL, MongoDB, SQL Server, Oracle, and more. Streams to Kafka via Kafka Connect. | Apache 2.0 | **De facto standard** for database→Kafka change data capture |
| 2 | **[Redpanda](https://github.com/redpanda-data/redpanda)** | [![Redpanda Stars](https://img.shields.io/github/stars/redpanda-data/redpanda?style=social&color=white)](https://github.com/redpanda-data/redpanda/stargazers) | Kafka-compatible streaming platform in a single C++ binary — no JVM, no ZooKeeper, no KRaft. Built-in schema registry, HTTP proxy, Redpanda Console, `rpk` CLI. | BSL 1.1 (source-available) | High-throughput, low-latency Kafka alternative with simpler ops |
| 3 | **[Confluent Kafka Connect Connectors](https://github.com/confluentinc/kafka-connect-jdbc)** | [![Confluent Connectors Stars](https://img.shields.io/github/stars/confluentinc/kafka-connect-jdbc?style=social&color=white)](https://github.com/confluentinc/kafka-connect-jdbc/stargazers) | Battle-tested open-source connector plugins (JDBC, Elasticsearch, HDFS, S3, GCS, Azure Blob, JMS, Replicator, etc.) — all Apache 2.0. | Apache 2.0 | Self-managed Kafka Connect clusters needing production-grade connectors |
| 4 | **[kafka-wire](https://github.com/kafka-wire/kafka-wire)** | [![kafka-wire Stars](https://img.shields.io/github/stars/kafka-wire/kafka-wire?style=social&color=white)](https://github.com/kafka-wire/kafka-wire/stargazers) | Lightweight Kafka-compatible broker in a single Go binary — no ZooKeeper, no KRaft, no JVM. 19 Kafka protocol APIs, consumer groups, SASL/SCRAM, TLS, ACLs, Prometheus metrics. **Not replicated** (single node). | MIT | Edge, dev, single-node workloads accepting no replication/transactions |
| 5 | **[Aiven OpenSearch Connector](https://github.com/aiven/aiven-kafka-connect-opensearch)** | [![Aiven OpenSearch Stars](https://img.shields.io/github/stars/aiven/aiven-kafka-connect-opensearch?style=social&color=white)](https://github.com/aiven/aiven-kafka-connect-opensearch/stargazers) | Open-source Kafka Connect sink for OpenSearch / Elasticsearch. Exactly-once support, dynamic mapping, dead-letter queue. | Apache 2.0 | Teams needing a maintained OpenSearch/Elasticsearch sink connector |
| 6 | **[Strimzi](https://github.com/strimzi/strimzi-kafka-operator)** | [![Strimzi Stars](https://img.shields.io/github/stars/strimzi/strimzi-kafka-operator?style=social&color=white)](https://github.com/strimzi/strimzi-kafka-operator/stargazers) | Kubernetes Operator for running Apache Kafka & Kafka Connect on K8s. Manages clusters, topics, users, connectors, MirrorMaker 2 via CRDs. | Apache 2.0 | Teams running Kafka on Kubernetes wanting GitOps-native management |
| 7 | **[Vectorized](https://github.com/vectorizedio/redpanda)** | [![Vectorized Stars](https://img.shields.io/github/stars/vectorizedio/redpanda?style=social&color=white)](https://github.com/vectorizedio/redpanda/stargazers) | (Legacy repo — see Redpanda above) | BSL 1.1 | Historical reference |
| 8 | **[Benthos](https://github.com/redpanda-data/benthos)** | [![Benthos Stars](https://img.shields.io/github/stars/redpanda-data/benthos?style=social&color=white)](https://github.com/redpanda-data/benthos/stargazers) | High-performance stream processor (formerly Benthos, now Redpanda Connect). 200+ inputs/outputs/processors. Kafka native. Declarative YAML config. | MIT | Lightweight, stateless stream processing & integration without a heavy framework |

---

## 🛠️ How to Contribute

1. **Fork** the repo
2. **Add/edit** entries in `README.md` (follow existing table format)
3. **Include**: name, link, 1–2 sentence description, pricing specifics, free tier limits, valuation context, category (SaaS / Open-Source)
4. **Submit PR** with a short explanation

⭐ **Star the repo** if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Confluent Cloud billing nuances**: Pausing a connector stops message processing but **hourly task base costs continue** — delete connectors to stop billing. **Dedicated Connect clusters** add **$0.28/hr**; **PrivateLink** adds **$0.03/task-hr**; **custom SMT** adds **$0.05/task-hr**. Throughput is billed on **decompressed data** — expect connector metrics higher than cluster metrics.
- **kafka-wire is not replicated**: One node, one copy — **no replication**. It also has **no transaction coordinator** — clients must switch off idempotent producing. Do not deploy for production workloads requiring durability or exactly-once semantics.
- **WarpStream Lightning Topics** cost **~8× standard S3 storage**: The 33 ms median produce latency comes at a significant storage premium. **Ripcord Mode** is a resilience backstop — not a full-featured fallback during control plane outages.
- **MongoDB Connector for Apache Kafka** is Confluent-verified: MongoDB recommends **partner services** for hosting both the Kafka cluster and connector. Verify partner availability and costs before committing — self-hosted deployment is possible but not the recommended production path.
- **Valuations & pricing** reflect publicly available data as of **December 2026** and may have changed. Always verify with vendor before making architectural decisions.

---

## 🌟 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Kafka-Event-Streaming-Connector&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Kafka-Event-Streaming-Connector&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Kafka-Event-Streaming-Connector&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Kafka-Event-Streaming-Connector&type=date&legend=top-left)

---

## 💖 Support

If you find this curated list helpful, please consider:

- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing your favorite connectors
- 📢 **Sharing** with your team and network
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

> Thank you for being part of the Kafka community! Your support keeps this list fresh, accurate, and useful for everyone evaluating event streaming infrastructure.

---

## 🎉 Made for Data Engineers, Platform Teams & Developers

> Evaluating Kafka connector and event streaming infrastructure? Let's make connector choices more **open**, **billing-aware**, and **honestly scoped**.

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Last Updated](https://img.shields.io/badge/Last%20Updated-Dec%202026-orange.svg)](#)

---

*Generated with ❤️ for the Kafka community*
