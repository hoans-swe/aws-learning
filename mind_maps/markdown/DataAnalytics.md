---
title: Data & Analytics
markmap:
  colorFreezeLevel: 2
  initialExpandLevel: 2
---

# Data & Analytics

## Amazon Athena

### Overview

- Serverless interactive query service for data in Amazon S3.
- Uses standard SQL (based on Presto engine).
- Supported Formats: CSV, JSON, ORC, Avro, Parquet.
- Pricing: Pay per TB of data scanned ($5/TB).
- Integrations: Commonly used with Amazon QuickSight for visualization.
- Use Cases: BI/analytics, reporting, querying service logs (VPC Flow Logs, ELB Logs, CloudTrail), ad-hoc S3 data analysis.
- ![Athena: users load data into S3, Athena queries it with SQL, and QuickSight builds dashboards on the results](../images/DataAnalyticsAthena.png)

### Performance Improvement

- **Use Columnar Formats**: Apache Parquet or ORC (reduces data scanned). Recommend using AWS Glue for conversion.
- **Compress Data**: Reduces amount of data transferred (bzip2, gzip, snappy, zstd, etc.).
- **Partition Data**: Partition datasets in S3 based on common query filters (e.g., `/year=2024/month=05/`). Allows Athena to scan less data.
- **Use Larger Files**: Consolidate small files into larger ones (>128MB) to reduce overhead.

### Federated Query

- Query data across multiple sources (relational, non-relational, object, custom) beyond S3.
- Uses Lambda-based Data Source Connectors.
- Supported Sources (Examples): S3, RDS, Aurora, DynamoDB, DocumentDB, ElastiCache, Redshift, CloudWatch Logs, HBase on EMR, On-Premises Databases.
- Query results can be stored back in S3.
- ![Athena federated query: Athena invokes Lambda data source connectors that reach ElastiCache, DocumentDB, DynamoDB, Redshift, Aurora or RDS, HBase on EMR, CloudWatch Logs, on-premises databases and S3](../images/DataAnalyticsAthenaFederated.png)

## Amazon Redshift

### Overview

- Fully managed data warehouse service based on PostgreSQL.
- Optimized for OLAP (Online Analytical Processing) - analytics and complex queries, not OLTP.
- Uses columnar storage and massively parallel processing (MPP).
- Performance: Claims 10x better performance than other data warehouses, scales to Petabytes.
- Query Interface: Standard SQL.
- Integrations: BI tools like QuickSight, Tableau.
- Modes: Provisioned Cluster (choose instances) or Serverless Cluster.
- vs. Athena: Often faster for complex queries, joins, aggregations due to optimized storage, indexes, and compute nodes.

### Architecture (Provisioned)

- **Leader Node**: Manages client connections, query planning, aggregates results.
- **Compute Nodes**: Execute query steps in parallel, send results to leader.

### Loading Data

- **Methods**: `COPY` command from S3 (most common), Kinesis Data Firehose, JDBC inserts (use batches for efficiency).
- **Enhanced VPC Routing**: Forces `COPY`/`UNLOAD` traffic between Redshift and data repositories (S3, DynamoDB, EMR) through your VPC.

### Redshift Spectrum

- Query data directly in Amazon S3 without loading it into Redshift tables.
- Requires an active Redshift cluster to initiate queries.
- Queries execute on separate, scalable Redshift Spectrum nodes.

### Snapshots & DR

- **Snapshots**: Point-in-time backups stored internally on S3, incremental.
- **Automated Snapshots**: Scheduled frequency or size threshold, configurable retention.
- **Manual Snapshots**: Retained until manually deleted.
- **Restore**: Snapshots restore to a *new* cluster.
- **Cross-Region Snapshots**: Configure automatic copy of automated or manual snapshots to another AWS Region for DR.
- **Multi-AZ**: Available for some cluster types to improve availability.
- ![Redshift disaster recovery: a Redshift cluster in us-east-1 takes a snapshot, which is copied automatically or manually to eu-west-1 and restored into a new cluster](../images/DataAnalyticsRedshiftSnapshots.png)

## Amazon OpenSearch Service (formerly Elasticsearch Service)

### Overview

- Managed service for OpenSearch (search and analytics engine, successor to Elasticsearch).
- Use Cases: Log analytics, real-time application monitoring, website search, clickstream analysis, security monitoring.
- Search Capabilities: Full-text search, search across any field, partial matches (complements databases like DynamoDB).
- Modes: Managed Cluster or Serverless.
- Querying: Primarily uses OpenSearch API/DSL; SQL support available via plugin.
- Integrations: Ingest data from Kinesis Data Firehose, Kinesis Data Streams, CloudWatch Logs, AWS IoT. Security via IAM/Cognito. Visualization with OpenSearch Dashboards.
- Typical pattern: **DynamoDB** (by key) for CRUD + **OpenSearch** for search on any field / partial text, e.g. search orders by product name.
- Security: Cognito & IAM for access, **KMS** at rest, **TLS** in flight.
- No native SQL (plugin needed) → exam: "search any field / full-text" = OpenSearch; "SQL on S3" = Athena.

### Ingestion Patterns

- DynamoDB → DynamoDB Stream → Lambda → OpenSearch.
    - ![Search DynamoDB with OpenSearch: DynamoDB changes flow through DynamoDB Streams to Lambda, which indexes them in OpenSearch; the app searches OpenSearch, then gets the item from DynamoDB](../images/DataAnalyticsOpenSearchDynamoDB.png)
- CloudWatch Logs → Subscription Filter → Lambda (real-time) → OpenSearch.
- CloudWatch Logs → Subscription Filter → Kinesis Data Firehose (near real-time) → OpenSearch.
- Kinesis Data Streams → Lambda (real-time) → OpenSearch.
- Kinesis Data Streams → Kinesis Data Firehose (near real-time, optional Lambda transform) → OpenSearch.
- ![Streaming into OpenSearch: CloudWatch Logs subscription filters and Kinesis Data Streams send records either to Lambda in real time or to Data Firehose in near real time, and both deliver to OpenSearch](../images/DataAnalyticsOpenSearchIngestion.png)

## Amazon EMR (Elastic MapReduce)

### Overview

- Managed service for running big data frameworks like Apache Hadoop, Spark, Hive, Presto, Flink, HBase on scalable clusters.
- Handles cluster provisioning, configuration, management, scaling.
- Use Cases: Large-scale data processing, ETL, machine learning, web indexing, genomics, financial analysis.

### Node Types

- **Master Node**: Manages and coordinates the cluster.
- **Core Node**: Runs tasks and stores data (HDFS).
- **Task Node**: Optional nodes that only run tasks (no data storage), often use Spot Instances.

### Purchasing & Cluster Options

- **Instance Pricing**: On-Demand, Reserved Instances, Spot Instances.
- **Cluster Lifecycle**: Can be long-running or transient (terminate after job completion).

## Amazon QuickSight

### Overview

- Serverless, ML-powered Business Intelligence (BI) service.
- Creates interactive dashboards and visualizations.
- **Features**: Auto-scaling, embeddable dashboards, per-session pricing.
- **SPICE Engine**: Super-fast, Parallel, In-memory Calculation Engine used when data is imported into QuickSight.
- **Use Cases**: Business analytics, dashboarding, ad-hoc data exploration, generating insights.

### Integrations - Data Sources

- ![QuickSight data sources: RDS, Aurora, Redshift, Athena, S3, OpenSearch and Timestream in AWS, plus on-premises databases over JDBC, SaaS apps such as Salesforce and Jira, and uploaded files](../images/DataAnalyticsQuickSight.png)
- RDS
- Aurora
- Redshift
- Athena
- S3
- OpenSearch
- Timestream
- On-prem DBs (JDBC)
- SaaS apps (Salesforce, Jira)
- File uploads (CSV, TSV, JSON, XLSX, etc.)

### Sharing & Security

- Users/Groups defined within QuickSight (separate from IAM).
- **Analysis**: The workspace where visualizations are built.
- **Dashboard**: A published, read-only version of an analysis, shared with users.
- **Enterprise Edition**: Supports Row-Level Security (RLS) and Column-Level Security (CLS).

## AWS Glue

### Overview

- Fully serverless ETL (Extract, Transform, Load) service.
- Discovers, prepares, moves, and integrates data from multiple sources.
- **Use Cases**
    - Data cleansing, transformation, cataloging
        - ![Glue ETL: Glue extracts data from S3 and RDS, transforms it and loads it into Redshift](../images/DataAnalyticsGlueETL.png)
    - ETL pipeline orchestration, converting data formats (e.g., JSON to Parquet for Athena).
        - ![Convert to Parquet: a CSV upload to the input bucket sends an S3 event to Lambda or EventBridge, which starts a Glue ETL job that reads the CSV and writes Parquet to the output bucket for Athena to query](../images/DataAnalyticsGlueParquet.png)

### Components

- ![Glue Data Catalog: a Glue crawler scans S3, RDS and DynamoDB and writes table metadata to the Glue Data Catalog, which Athena, Redshift Spectrum, EMR and Glue jobs use](../images/DataAnalyticsGlueCatalog.png)
- **Glue Data Catalog**: Central metadata repository (database schemas, table definitions). Populated by Glue Crawlers scanning data sources (S3, RDS, DynamoDB, JDBC). Acts as a central schema registry for Athena, Redshift Spectrum, EMR.
- **Glue Crawlers**: Automatically discover datasets, infer schemas, and populate the Data Catalog.
- **Glue ETL Jobs**: Run scripts (Python or Scala with Spark) to perform data transformations. Can be triggered on schedule or by events.

### Features

- **Glue Job Bookmarks**: Automatically track data processed by ETL jobs to prevent reprocessing duplicates on subsequent runs.
- **Glue Elastic Views**: was announced in preview (virtual materialized views across sources) but never became generally available; not in the current Glue docs.
- **Glue DataBrew**: Visual data preparation tool for cleaning/normalizing data with pre-built transformations, requiring no code.
- **Glue Studio**: Graphical interface for creating, running, and monitoring ETL jobs.
- **Glue Streaming ETL**: Process streaming data from Kinesis Data Streams, Apache Kafka, and MSK using Spark Structured Streaming.

## AWS Lake Formation

### Overview

- Service to build, secure, and manage data lakes easily.
- Automates steps like data ingestion, cleaning, cataloging, transformation.
- Centralizes data governance and provides fine-grained access control (table, column, row-level security) across various analytics services.
- Built on top of AWS Glue (uses Glue Data Catalog, ETL jobs).
- ![Lake Formation: data from S3, RDS, Aurora and on-premises databases is ingested by Lake Formation into a data lake in S3, and analysts query it through Athena, Redshift and EMR with Lake Formation permissions](../images/DataAnalyticsLakeFormation.png)

### Workflow

- Register data sources (S3, RDS, etc.) with Lake Formation.
- Crawl data and populate the Glue Data Catalog.
- Define permissions and access policies within Lake Formation.
- Use services like Athena, Redshift, EMR, QuickSight to query/analyze data, respecting Lake Formation permissions.

## Amazon Managed Service for Apache Flink (formerly Kinesis Data Analytics)

### Overview

- Run Apache Flink applications (Java/Scala/SQL) to process streaming data in real-time.
- Managed service: handles provisioning, scaling, application backups (checkpoints/snapshots).
- Sources: Kinesis Data Streams, Amazon MSK.
- Note: Does *not* directly read from Kinesis Data Firehose.

## Amazon MSK (Managed Streaming for Apache Kafka)

### Overview

- Fully managed service for Apache Kafka.
- Simplifies setup, scaling, management of Kafka clusters (brokers, Zookeeper nodes).
- Features: Multi-AZ deployment, automated failure recovery, EBS storage for data retention, MSK Serverless option.
    - Cluster runs **in your VPC**, brokers spread over up to **3 AZs**.
    - MSK creates/updates/deletes the **broker** and **ZooKeeper** nodes for you.
    - Data kept on **EBS** as long as you want (Kinesis has a retention limit).
    - **MSK Serverless**: no capacity to manage; compute and storage scale automatically.
- How Kafka works: **producers** (your code) write to a **topic** → brokers **replicate** its partitions → **consumers** (your code) **poll** the topic.
- ![MSK: orders-api and IoT devices write to a topic, three brokers in three AZs replicate it, Lambda, EC2/ECS/EKS apps and Flink/Glue poll it](../images/MSKKafka.png)
- Use Cases: Real-time data streaming, event sourcing, log aggregation, messaging queue (alternative to Kinesis).

### Consumers & Comparison

- **Consumers**: Lambda, Managed Service for Apache Flink, Glue Streaming ETL, applications on EC2/ECS/EKS.
- **MSK vs. Kinesis Data Streams**
    - **Message size**: Kinesis max **1 MB** vs MSK 1 MB default, configurable higher (e.g. 10 MB).
    - **Unit of scale**: Kinesis **shards** (split and merge) vs Kafka **topics with partitions** (can only **add** partitions).
    - **In-flight encryption**: Kinesis TLS vs MSK **PLAINTEXT or TLS**.
    - **At rest**: both KMS.

## Example Big Data Ingestion Pipeline

### Goal

- Serverless real-time data collection, transformation, querying, and visualization.

### Flow

- ![Big-data ingestion pipeline: IoT Core streams to Kinesis Data Streams, Data Firehose with a Lambda transform writes to the ingestion bucket every minute, an S3 event goes through SQS to Lambda, which runs an Athena query whose results land in a reporting bucket read by QuickSight or Redshift](../images/DataAnalyticsPipeline.png)

<!-- end of list -->

1. **Ingest**: IoT Core (or other sources) → Kinesis Data Streams (real-time capture).
2. **Deliver & Transform**: Kinesis Data Streams → Kinesis Data Firehose (batch delivery to S3, near real-time, optional Lambda for transformation) → S3 Ingestion Bucket.
3. **Trigger Analysis**: S3 PUT event → SQS → Lambda (decoupled trigger). (Alternatively: S3 → Lambda directly or S3 → EventBridge → Lambda).
4. **Query**: Lambda triggers → Athena (queries transformed data in S3) → S3 Reporting Bucket (stores query results).
5. **Visualize/Warehouse**: QuickSight (dashboards from Athena results) or Load data into Redshift.
