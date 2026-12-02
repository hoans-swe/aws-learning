---
title: "Decoupling applications: SQS, SNS, Kinesis, Active MQ"
markmap:
  colorFreezeLevel: 2
  initialExpandLevel: 2
---

# Decoupling applications: SQS, SNS, Kinesis, Active MQ

## Application Decoupling

### Communication Patterns

- Synchronous (Application-to-Application): Potential issues with traffic spikes
- Asynchronous / Event-Based (Application-to-Queue/Topic-to-Application): Better for handling variable loads

### Benefits of Decoupling

- Services scale independently from the application
- Improved resilience and fault tolerance

### AWS Decoupling Services

- SQS (Queue Model)
- SNS (Pub/Sub Model)
- Kinesis (Real-time Streaming Model)

## Service Comparison Summary (SQS vs SNS vs Kinesis)

### SQS

- Model: Queue (Pull/Poll)
- Persistence: Yes (until deleted)
- Consumers: Many workers polling
- Ordering: Best-effort (Standard), FIFO (FIFO Queue)
- Use Case: Decoupling, work queues, buffering

### SNS

- Model: Pub/Sub (Push)
- Persistence: No (unless using SQS subscriber)
- Consumers: Many subscribers receiving pushes
- Ordering: Best-effort (Standard), FIFO (FIFO Topic)
- Use Case: Fan-out, notifications, event triggering

### Kinesis (Data Streams)

- Model: Stream (Pull - Standard Consumer, Push - Enhanced Fan-Out)
- Persistence: Yes (configurable retention, 1-365 days)
- Consumers: Multiple applications can read the same data (replayable)
- Ordering: Guaranteed per partition key/shard
- Use Case: Real-time data streaming, analytics, log aggregation

## Amazon SQS (Simple Queue Service)

### Overview

- Fully managed message queuing service
- Used to decouple applications
- Oldest AWS offering (>10 years)
- ![SQS overview: three producers send messages to an SQS queue and three consumers poll messages from it](../images/DecouplingSQSOverview.png)

### Attributes (Standard Queue)

- Throughput: Unlimited
- Number of Messages: Unlimited
- Message Size Limit: 1 MiB (1,024 KB; previously 256 KB)
- Message Retention: Default 4 days, max 14 days
- Latency: Low (<10 ms publish/receive)
- Delivery: At-least-once (duplicates possible)
- Ordering: Best-effort

### Core Concepts

- **Producers**
    - Messages are sent using the `SendMessage` API.
    - Messages are stored in SQS until consumed and deleted.
    - Retention: default 4 days and up to 14 days
    - Attributes (e.g., order ID, customer ID) can be sent with the message.
    - ![SQS producer: the order service calls SendMessage and the message for order 1036 is stored in the SQS queue](../images/DecouplingSQSProducer.png)
- **Consumers**
    - Consumers *poll* the queue, retrieving up to 10 messages at a time.
    - Consumers process the messages and delete them with the `DeleteMessage` API.
    - Multiple consumers can process messages in parallel for higher throughput.
    - Message visibility timeout ensures no message is processed by multiple consumers simultaneously.
    - ![SQS consumer: the consumer receives up to 10 messages from the queue, inserts them into RDS, then calls DeleteMessage](../images/DecouplingSQSConsumer.png)

### Features

- **Visibility Timeout**
    - Message becomes invisible after being polled
    - Default: 30 seconds
    - Purpose: Prevent multiple consumers from processing the same message simultaneously
    - Behavior: Message becomes visible again if not deleted within the timeout
    - Risk: Potential for double processing if timeout is too short or consumer crashes
    - Adjustment: Can be changed (`ChangeMessageVisibility` API)
    - ![SQS visibility timeout: the first ReceiveMessage returns the message, later requests during the visibility timeout get nothing, and after the timeout the undeleted message is returned again](../images/DecouplingSQSVisibilityTimeout.png)
- **Long Polling**
    - Consumer waits for messages if the queue is empty
    - Wait Time: 1 to 20 seconds (20s preferred)
    - Benefits: Reduces API calls, increases efficiency, lowers latency
    - Configuration: Queue level or API level (`WaitTimeSeconds`)
    - ![Long polling: the consumer sends ReceiveMessage with a 20 second wait to an empty queue and gets the message as soon as the producer's message arrives](../images/DecouplingSQSLongPolling.png)
- **Dead-Letter Queues (DLQ)**
    - Handles messages that fail processing multiple times

### Queue Types

- **Standard Queue (Default)**
    - Unlimited throughput
    - At-least-once delivery
    - Best-effort ordering
- **FIFO (First-In, First-Out) Queue**
    - Ordering: Guaranteed First-In, First-Out
    - Delivery: Exactly-once processing (achieved via deduplication)
    - Deduplication ID: Used to prevent duplicate messages
    - Message Group ID: Ensures ordering within a specific group of messages (mandatory)
    - Throughput: Limited (300 msg/s standard, 3000 msg/s with batching)
    - ![FIFO queue: the producer sends messages 1, 2, 3, 4 to orders.fifo and the consumer receives them in the same order](../images/DecouplingSQSFIFO.png)
    - **High-throughput mode** raises these limits a lot (per-message-group throughput).

### Use Cases & Patterns

- Scaling consumers independently using Auto Scaling Groups (ASG) based on queue length (`ApproximateNumberOfMessagesVisible` metric)
    - ![Scaling consumers: EC2 consumers in an Auto Scaling group poll an SQS queue; the queue-length metric breaches a CloudWatch alarm that scales the Auto Scaling group out or in](../images/DecouplingSQSASG.png)
- Decoupling microservices or application tiers
    - ![Decoupled tiers: users send requests to front-end apps in an Auto Scaling group, which send messages to SQS; back-end workers in their own Auto Scaling group receive them and write results to S3](../images/DecouplingSQSDecoupleTiers.png)
- Buffering requests (e.g., database writes) to handle load spikes
    - ![Buffering writes: web servers enqueue writes into an SQS queue and workers dequeue them and insert into DynamoDB, Aurora or RDS at a steady pace](../images/DecouplingSQSBuffer.png)
- Sending large messages (beyond the message size limit, e.g. 1 GB): **SQS Extended Client** (Java library)
    - Producer → send the large payload to an S3 bucket
    - Producer → send a small metadata message (pointer to the S3 object) to the SQS queue
    - Consumer → receive the metadata message → retrieve the large payload from S3
    - ![SQS Extended Client: producer sends the large message to S3 and a small metadata message to SQS; consumer retrieves the large message from S3](../images/SQSExtendedClient.png)

### Security

- Access Control: IAM policies
- Resource Policies: SQS Access Policies (similar to S3 Bucket Policies) for cross-account access or granting service permissions (e.g., SNS, S3)
- Encryption
    - Encryption In-flight: HTTPS
    - Encryption At-rest: KMS keys
    - Client-Side Encryption: Option for clients

## Amazon SNS (Simple Notification Service)

### Overview

- Fully managed publish/subscribe (Pub/Sub) messaging service
- Enables sending messages to a large number of subscribers
- ![SNS overview: the buying service publishes to an SNS topic which delivers a copy to an email, the fraud service Lambda, the shipping service and an SQS queue](../images/DecouplingSNSOverview.png)

### Core Concepts

- Topic: A communication channel where messages are published
- Publisher: An entity (application, service) that sends messages to an SNS topic
- Subscriber: An endpoint (e.g., SQS queue, Lambda function, email address) that receives messages from a topic

### Attributes & Limits

- Subscriptions per Topic: Up to 12,500,000
- Topics per Account: 100,000 limit
- Delivery: Pushes messages to subscribers
- Persistence: Messages are generally not persisted by SNS itself (lost if not delivered)

### Subscribers (Endpoints)

- ![SNS subscribers: an SNS topic publishes to SQS, Lambda, Data Firehose, email, SMS and mobile push, and HTTP(S) endpoints](../images/DecouplingSNSSubscribers.png)
- SQS Queues
- AWS Lambda functions
- Kinesis Data Firehose
- HTTP/HTTPS endpoints
- Email / Email-JSON
- SMS messages
- Mobile Push Notifications (Apple APNS, Google GCM/FCM, Amazon ADM)

### Publishers

- ![SNS publishers: CloudWatch alarms, AWS Budgets, Lambda, Auto Scaling notifications, S3 events, DynamoDB, CloudFormation, DMS and RDS events publish to an SNS topic](../images/DecouplingSNSPublishers.png)
- Many AWS Services can send data directly to SNS for notifications
- CloudWatch Alarms
- AWS Budgets
- Lambda
- Auto Scaling Group
- S3 Bucket (Events)
- DynamoDB
- CloudFormation (State Changes)
- … (also DMS new replication, RDS events)

### Publishing Methods

- Topic Publish: Standard method via SDK/API to a specific topic
- Direct Publish: For mobile push notifications, publish to a specific platform endpoint

### Features

- **Fan Out Pattern (SNS + SQS)**
    - Publish once to SNS, deliver to multiple SQS queues
    - Provides decoupling and persistence (via SQS)
    - Allows delayed processing and retries (via SQS)
    - SQS queue policy must allow SNS to write
    - Supports Cross-Region delivery to SQS queues
    - ![Fan-out: the buying service publishes to an SNS topic that delivers to two SQS queues, polled by the fraud service and the shipping service](../images/DecouplingSNSFanOut.png)
- **Message Filtering**
    - Subscribers can define a filter policy (JSON format)
    - Receive only messages matching the policy attributes
    - Subscriptions without filters receive all messages
    - ![SNS message filtering: the buying service publishes orders to an SNS topic; subscriptions with filter policies receive only placed, cancelled or declined orders, an email subscription gets cancelled orders, and a queue without a filter gets all orders](../images/DecouplingSNSFiltering.png)
    - Example: new transaction → SNS topic → filter `State: Placed` → SQS (placed orders); `State: Cancelled` → SQS + email (cancelled orders); `State: Declined` → SQS (declined orders); no filter → SQS (all)
- **FIFO Topics**
    - Guarantees First-In, First-Out ordering
    - Requires Message Group ID for ordering
    - Supports content-based or explicit Deduplication ID for exactly-once publishing
    - Throughput limited (same as SQS FIFO)
    - Can have SQS Standard and FIFO queues as subscribers

### Use Cases & Integrations

- Event Notifications: Trigger actions based on events from other AWS services (CloudWatch Alarms, S3 Events, RDS Events, ASG Notifications, etc.)
- Fan Out: Distribute a single event to multiple processing systems (e.g., S3 event to multiple SQS queues)
- Mobile Push Notifications
- Sending data to long-term storage via Kinesis Data Firehose (SNS → Firehose → S3)

### Security

- Access Control: IAM policies
- Resource Policies: SQS Access Policies (similar to S3 Bucket Policies) for cross-account access or granting service permissions (e.g., SNS, S3)
- Encryption
    - Encryption In-flight: HTTPS
    - Encryption At-rest: KMS keys
    - Client-Side Encryption: Option for clients

## Amazon Kinesis

### Overview

- Platform for streaming data on AWS
- ![Kinesis Data Streams: producers such as apps with click streams, IoT devices and the Kinesis Agent write to Kinesis Data Streams, read by consumers such as KCL apps, Lambda, Data Firehose and Managed Apache Flink](../images/DecouplingKinesisOverview.png)

### Kinesis Data Streams

- Purpose: Collect, process, and store real-time data streams
- Data Types: Clickstreams, IoT device data, logs, metrics
- **Core Concepts**
    - Stream: Ordered sequence of data records
    - Shard: Base throughput unit within a stream
    - Partition Key: Determines which shard a data record goes to; guarantees order for records with the same key
    - Producers: Applications, Kinesis Agent, KPL (Kinesis Producer Library), IoT devices
    - Consumers: Applications (using KCL - Kinesis Client Library or API), Lambda, Kinesis Data Firehose, Kinesis Data Analytics (Managed Flink)
- **Attributes & Features**
    - Record Size: Up to 1MB
    - Retention Period: Default 24 hours, max 365 days
    - Replay Capability: Consumers can re-read data from the stream
    - Ordering: Guaranteed within a partition key (shard level)
    - Real-time processing
- **Capacity Modes**
    - **Provisioned Mode**
        - Manually manage number of shards
        - Each shard: 1MB/s or 1000 records/s IN, 2MB/s OUT
        - Pay per shard-hour
    - **On-Demand Mode**
        - Automatic scaling based on usage
        - No shard provisioning
        - Default 4MB/s IN
        - Pay per stream-hour and data GB IN/OUT
- **Security**
    - In-flight (HTTPS)
    - At-rest (KMS)
- **Hands-on lab**: [Kinesis Lab: Produce and Consume Data Streams with the CLI](https://hoans-swe.github.io/aws-learning/labs/kinesis/01_data_streams_cli/)

### Amazon Data Firehose (Formerly Kinesis Data Firehose)

- Purpose: Easily load streaming data into data stores and analytics tools (ETL focus)
- ![Amazon Data Firehose: sources such as apps, the SDK or agent, Kinesis Data Streams and CloudWatch Logs send records up to 1 MB to Data Firehose, which can transform them with Lambda and batch-writes them to S3, Redshift, OpenSearch or HTTP partner endpoints](../images/DecouplingFirehose.png)
- **Core Concepts**
    - Delivery Stream: The Firehose resource that captures, transforms, and loads data
    - Sources: Kinesis Data Streams, Direct PUT (SDK, Agent), CloudWatch Logs/Events, AWS IoT
    - Destinations: Amazon S3, Amazon Redshift (via S3), Amazon OpenSearch Service, Custom HTTP Endpoints, 3rd Party Partners (Splunk, MongoDB, Datadog, NewRelic etc.)
- **Attributes & Features**
    - Fully Managed & Serverless
    - Automatic Scaling
    - Near Real-Time delivery (buffering involved)
    - Buffering: Configurable by size (e.g., 1MB-128MB) or time (e.g., 60s-900s)
    - Data Transformation: Optional, using AWS Lambda functions (e.g., CSV to JSON)
    - Data Format Conversion: Supports converting input (e.g., JSON) to Parquet or ORC for S3 delivery
    - Compression: Supports Gzip, Snappy, ZIP (for S3)
    - S3 Backup: Option to back up all or only failed data to an S3 bucket
    - No Data Storage within Firehose itself
    - No Replay Capability
    - Pay for data ingested
- **Hands-on lab**: [Data Firehose Lab: Deliver a Kinesis Data Stream to S3](https://hoans-swe.github.io/aws-learning/labs/firehose/01_kinesis_data_streams_to_s3/)

### Comparison: Data Firehose versus Kinesis Data Streams

- **Data Streams**
    - Streaming data collection
    - Real-time
    - Data storage (1-365 days)
    - Replay capability
    - Requires consumer development (KCL/API/Lambda)
    - Manual (provisioned) or auto (on-demand) scaling
- **Data Firehose**
    - Load streaming data into S3 / Redshift / OpenSearch / 3rd party / custom HTTP
    - Near real-time
    - No storage
    - No replay
    - Fully managed loading
    - Automatic scaling

## Amazon Message Broker - MQ

### Overview

- Managed message broker service for migrating traditional applications
- Alternative to re-engineering applications for SQS/SNS

### Supported Protocols/Brokers

- Protocols: MQTT, AMQP, STOMP, OpenWire, WSS
- Brokers: RabbitMQ, Apache ActiveMQ

### Architecture & Features

- Runs on underlying EC2 instances (not serverless like SQS/SNS)
- Supports Multi-AZ deployment with failover for High Availability (HA)
- Uses Amazon EFS for storage in HA configurations
- Provides both Queue (like SQS) and Topic (like SNS) features

### Comparison (vs SQS/SNS)

- Less scalable than SQS/SNS
- Suitable when existing applications rely on open protocols
- Requires broker instance management (updates, sizing) unlike fully managed SQS/SNS

## Amazon SES (Simple Email Service)

### Overview

- Fully managed service to **send** (and **receive**) emails securely, globally, at scale.
- Send from your app with the **SES API**, the **SMTP** interface, or the console.
- Use cases: **transactional** (order confirmation from `orders-api`), **marketing**, **bulk** email.

### Features

- Reputation dashboard, performance insights, anti-spam feedback.
- Statistics: deliveries, **bounces**, complaints (feedback loop), opens.
- Email authentication: **DKIM** and **SPF**.
- IP options: **shared**, **dedicated**, or **bring your own** IPs.
- vs SNS: SNS email is for simple notifications to subscribers; SES is a real email platform (HTML, templates, any recipient, deliverability tools).
