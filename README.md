# Awesome-Kafka-Event-Streaming-Connector

# Top Kafka Event Streaming Connector Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Kafka Connect Connectors, Managed Streaming & Self-Hosted Brokers*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Kafka Event Streaming Connectors**. These tools connect Apache Kafka to external systems—databases, data lakes, SaaS applications—via source connectors (pulling data in) and sink connectors (pushing data out), so teams can stream changes without writing custom producers and consumers for every integration.

**Examples** include MongoDB Connector for Apache Kafka, Confluent Cloud, Redpanda, Debezium, Estuary Flow, Aiven for Apache Kafka, Upstash Kafka, WarpStream, Amazon MSK Connect, StreamSets, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the connector and broker layers**. **Debezium** is the de facto open-source CDC platform—capturing row-level changes from databases and streaming them to Kafka, with connectors for PostgreSQL, MySQL, MongoDB, and more . **Redpanda** is a Kafka-compatible broker in a single binary with no JVM dependency, built on C++ for up to 10× lower p99 latencies . **kafka-wire** is a lightweight Kafka-compatible broker in a single Go binary—no ZooKeeper, no KRaft, no JVM . The gap versus SaaS is **managed connector operations and enterprise support**—Confluent Cloud offers 120+ pre-built connectors with 80+ fully managed, tiered task pricing, and automatic discounts up to 80% as usage grows .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Confluent Cloud](https://www.confluent.io/)**  
  **Managed Kafka with 120+ pre-built connectors, 80+ fully managed**—billed on **task base price ($/task-hour)** and **throughput ($/GB written or read)** . **Tiered task pricing**: **Object & File Stores** $0.01–$0.05/task-hour; **Data Warehouses, JDBC & Messaging** $0.02–$0.10; **SaaS, FaaS, CDC & Databases** $0.06–$0.30; **Premium** $0.60–$3.00—with automatic discounts up to **80%** as task count grows . **Dedicated Connect cluster**: **$0.28/hr** additional charge; **PrivateLink** adds **$0.03/task-hour**; **custom SMT** adds **$0.05/task-hour** . **Custom connectors**: 2 GB memory allocation, billed on task base price and throughput . **Critical billing nuance**: pausing a connector stops message processing but **hourly task base costs continue**—delete connectors to stop billing . **Throughput billing** is based on **decompressed data** (the metric reported by the connector), while the Kafka cluster reports compressed data—expect connector throughput metrics to be higher than cluster metrics . **Best for**: teams wanting the broadest managed connector catalog with tiered pricing that rewards scale.

- **[MongoDB Connector for Apache Kafka](https://www.mongodb.com/docs/kafka-connector/current/)**  
  **Confluent-verified connector**—**Sink Connector** writes data from Kafka topics into MongoDB; **Source Connector** publishes MongoDB changes to Kafka topics . **Recommended hosting**: partner services for hosting both the Kafka cluster and the connector. **Migration path**: documented migration from the legacy Community Connector to the official MongoDB Kafka Connector . **Best for**: teams wanting the official MongoDB-maintained connector for bidirectional Kafka-MongoDB integration—accepting partner-hosted infrastructure for production.

- **[Redpanda Cloud](https://redpanda.com/)**  
  **Kafka-compatible event streaming platform in a single binary**—no JVM, no ZooKeeper, no KRaft . **Performance**: built on C++ for greater throughput and up to **10× lower p99 latencies** than other platforms . **Architecture**: Raft consensus for replication; **Tiered Storage** offloads log segments to object storage for long-term retention . **BYOC**: deploy in your own VPC—all data stays in your environment; Redpanda handles provisioning, monitoring, and upgrades without its control plane seeing your data . **Data Transforms**: simple scrubbing and filtering within the broker (beta) . **Best for**: teams wanting Kafka API compatibility with lower operational overhead and data sovereignty via BYOC.

- **[Aiven for Apache Kafka](https://aiven.io/kafka)**  
  **Fully managed Kafka with Standard and Classic tiers**—new customers create Standard Kafka (diskless topics, object storage, usage-based sizing on Aiven Cloud); Classic Kafka remains for existing customers . **Tiers**: **Free** (limited throughput/storage), **Developer** (higher limits, optional Kafka Connect billed separately), **Professional** (production workloads, Kafka Connect on Standard and Classic) . **Kafka Connect**: optional on Developer tier (billed separately), supported on Professional—available on Standard Kafka Professional tier . **MirrorMaker 2**: managed replication between clusters, regions, or cloud providers for migration, DR, and multi-region architectures . **BYOC**: Classic Kafka available with diskless topics as optional add-on . **Best for**: teams wanting managed Kafka with a path from free evaluation to production, plus MirrorMaker 2 for multi-region replication.

- **[Upstash Kafka](https://upstash.com/kafka)**  
  **Serverless Kafka with per-request pricing**—**$0.20 per 100k requests** ($0.60/GB); **Free tier**: 10k messages/day, max 256 MB storage . **Market position**: ~$50M private VC-backed, capturing the serverless per-request pricing and edge messaging segment . **Best for**: teams wanting serverless Kafka with request-based pricing for low-volume or edge workloads.

- **[WarpStream](https://www.warpstream.com/)**  
  **Diskless Kafka with stateless Agents and object storage**—founded 2023; Apache Kafka community validated the architecture by accepting **KIP-1150 (Diskless Topics)** in March 2026 . **Architecture**: Agents speak Kafka protocol but hold no local state—all data in S3/GCS/Azure Blob; **zero inter-AZ networking fees**; scaling is just adding/removing Agents . **Control plane**: WarpStream manages cluster metadata (which files map to which offsets) in a Cloud Metadata Store—**contains only metadata, never your data**; data plane runs in your VPC . **Lightning Topics**: S3 Express One Zone achieves **33ms median produce latency** (70% reduction vs. standard topics)—at ~8× S3 storage cost . **Ripcord Mode**: Agents continue processing writes during control plane outages (degraded—no idempotent producers, transactions, or all consumer operations) . **Agent Groups**: single logical cluster split into isolated groups for noisy-neighbor isolation and multi-region/multi-cloud clusters . **Best for**: teams wanting cloud-native Kafka with zero inter-AZ fees and object-storage economics—accepting diskless architecture trade-offs.

- **[Amazon MSK Connect](https://aws.amazon.com/msk/)**  
  **Managed Kafka Connect on AWS**—billed per **MCU-hour** (1 MCU = 1 vCPU + 4 GB memory); **$0.11/MCU-hour** in US East (N. Virginia) . **Example**: 2–4 workers auto-scaling over 31 days (8 hours/day at 4 workers, 16 hours/day at 2 workers, 1 MCU each) = **1,984 MCU-hours** = **$218.24/month** . **Best for**: AWS-native teams wanting managed Kafka Connect with MCU-based pricing—accepting MSK cluster dependency.

- **[StreamSets (IBM)](https://www.ibm.com/products/streamsets)**  
  **Cloud-native platform for building, running, and monitoring data pipelines**—**Control Hub** for building/managing/monitoring pipelines via web browser; **Data Collector** engine runs streaming pipelines that continuously read, process, and write data . **Architecture**: Control Hub deploys Data Collector engines in your corporate network (on-premises or protected cloud); engines send status updates and metrics back to Control Hub . **Use cases**: pipelines accessing cloud data lakes, warehouses, and on-premises relational databases—record-based transformations . **Best for**: enterprises wanting a pipeline platform with centralized control and on-premises data plane—not a pure Kafka Connect connector catalog.

## Open-Source GitHub Projects

- **[Debezium](https://github.com/debezium/debezium)**  
  **Open-source CDC platform**—captures row-level changes from databases and streams them to Kafka . **Connectors**: PostgreSQL, MySQL, MongoDB, SQL Server, Oracle, and more. **Spanner connector**: Google Cloud's Kafka connector for Spanner change streams is built on **Debezium**—publishes change events to Kafka topics, ordered by commit timestamp per primary key . **Output**: each data change record mod (insert/update/delete) generates a change event; Kafka Connect converters produce events in Protobuf, Avro, JSON, or JSON Schemaless . **Best for**: teams wanting the de facto open-source CDC platform for Kafka—accepting connector configuration and offset management.

- **[Redpanda (self-managed)](https://github.com/redpanda-data/redpanda)**  
  **Kafka-compatible streaming platform in a single binary**—no JVM, no ZooKeeper, no KRaft . **Deployment**: bare metal, containers, or VMs—runs on Linux machines or Kubernetes with minimal configuration . **Features**: built-in schema registry, HTTP proxy, and message broker in one binary; **Redpanda Console** for visual partition management and data observability; **rpk** CLI for node configuration and topic creation . **Performance**: C++ implementation delivers greater throughput and up to **10× lower p99 latencies** . **Best for**: teams wanting Kafka API compatibility with lower operational complexity and JVM-free deployment.

- **[kafka-wire](https://pkg.go.dev/module/kafka-wire)**  
  **Kafka-compatible message broker in a single Go binary**—no ZooKeeper, no KRaft, no JVM, no cluster to operate . **Protocol**: 19 Kafka protocol APIs, consumer groups, SASL/SCRAM, TLS, ACLs, Prometheus metrics—real Kafka clients connect without a shim or proxy . **Storage**: disk plus any S3 bucket—sealed segments tier to a directory or S3-compatible store; consumers fetching old offsets get transparent restoration . **Critical limitation**: **not replicated**—one node, one copy . **No transaction coordinator**: clients must switch off idempotent producing (librdkafka defaults it off) . **Best for**: lightweight Kafka-compatible broker for edge, development, or single-node workloads—accepting no replication and no transactions.

### Additional Strong Open-Source Options

- **Confluent Kafka Connect connectors (open source)** — The connector plugins themselves are open source (Apache 2.0)—including JDBC, Elasticsearch, HDFS, and more . **Best for**: teams running self-managed Kafka Connect wanting battle-tested connector implementations.
- **Aiven OpenSearch Connector** — Open-source Kafka connector for OpenSearch (Apache 2.0) . **Best for**: teams wanting a maintained OpenSearch sink connector.

**Frameworks for building custom systems**: For **open-source CDC from databases to Kafka**, **Debezium** provides the de facto platform—PostgreSQL, MySQL, MongoDB, and more . For **Kafka-compatible broker without JVM**, **Redpanda** delivers C++ performance and up to 10× lower p99 latencies—with Tiered Storage and BYOC . For **lightweight single-node Kafka compatibility**, **kafka-wire** runs in a single Go binary—accepting no replication or transactions . For **managed connectors with tiered pricing**, **Confluent Cloud** offers 120+ pre-built connectors with automatic discounts up to 80% . For **object-storage-native Kafka**, **WarpStream** eliminates inter-AZ fees with stateless Agents .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Confluent connector billing has hidden dimensions**: Pausing a connector stops message processing but **hourly task base costs continue**—delete connectors to stop billing . **Dedicated Connect clusters** add **$0.28/hr**; **PrivateLink** adds **$0.03/task-hour**; **custom SMT** adds **$0.05/task-hour** . Throughput is billed on **decompressed data**—expect connector metrics higher than cluster metrics .
- **kafka-wire is not replicated**: One node, one copy—**no replication** . It also has **no transaction coordinator**—clients must switch off idempotent producing . Do not deploy for production workloads requiring durability or exactly-once semantics.
- **WarpStream Lightning Topics cost ~8× standard S3 storage**: The 33ms median produce latency comes at a significant storage premium . **Ripcord Mode** is a resilience backstop—not a full-featured fallback during control plane outages .
- **MongoDB Connector for Apache Kafka is Confluent-verified**: MongoDB recommends **partner services** for hosting both the Kafka cluster and connector . Verify partner availability and costs before committing—self-hosted deployment is possible but not the recommended production path.

---

**Made for data engineers, platform teams, and developers evaluating Kafka connector and event streaming infrastructure.**  
Let's make connector choices more open, billing-aware, and honestly scoped.
