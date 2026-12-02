---
title: Disaster Recovery and Migration
markmap:
  colorFreezeLevel: 2
  initialExpandLevel: 2
---

# Disaster Recovery and Migration

## Disaster Recovery (DR) Fundamentals on AWS

### Overview

- Definition: Any event negatively impacting a company's business continuity or finances.
- Purpose: Preparing for and recovering from a disaster.
- ![RPO and RTO on a timeline: the RPO is the last good backup before the disaster, the gap up to the disaster is the data loss window, and the RTO is when service is back, after the downtime window](../images/DRRPORTO.png)

### Types of Disaster Recovery Scenarios

- On-premise to On-premise: Traditional DR, often expensive.
- On-premise to AWS Cloud: Hybrid recovery.
- AWS Cloud Region A to AWS Cloud Region B.

### Key Metrics for DR

- **Recovery Point Objective (RPO)**: The maximum acceptable amount of data loss measured in time.
- **Recovery Time Objective (RTO)**: The maximum acceptable downtime for a system after a disaster.

## Disaster Recovery Strategies on AWS

### Spectrum of DR Strategies

- ![DR strategies from cheapest and slowest to fastest and most expensive: backup and restore, pilot light, warm standby, multi-site](../images/DRStrategies.png)

### Backup & Restore

- Characteristics: Typically associated with higher RPO and RTO.
- Process: Data is backed up from a corporate data center to AWS (e.g., S3, Glacier via Storage Gateway or Snowball) or within AWS (e.g., EBS snapshots, RDS snapshots to S3). Resources like EC2 instances (from AMIs) and RDS are restored from these backups in the DR region.
- ![Backup and restore: on-premises servers back up through Storage Gateway or Snowball to S3 and Glacier, AWS resources are backed up as EBS and RDS snapshots, and after a disaster EC2 is rebuilt from AMIs and RDS is restored from snapshots](../images/DRBackupRestore.png)

### Pilot Light

- Concept: A small version of the application's critical core is always running in the cloud.
- Functionality: Faster RTO than Backup & Restore as critical systems (e.g., database like RDS) are already running. EC2 instances might be set up but not running until a disaster. Data replication is key.
- Suited for: Critical core components of an application.
- Scenario question: Recommended when only critical infrastructure is needed up and running in AWS, and a longer RTO is acceptable.
- ![Pilot light: Route 53 sends traffic to the corporate data center, the database replicates continuously to a running RDS instance in AWS, and stopped EC2 instances are started on failover](../images/DRPilotLight.png)

### Warm Standby

- Concept: A scaled-down version of the full system is running in the DR region.
- Functionality: Upon disaster, the system is scaled up to production load. Involves services like Route 53 for DNS failover, ELB, EC2 Auto Scaling (at minimum capacity), and data replication (e.g., Master DB to RDS Slave).
- ![Warm standby: Route 53 sends traffic to the data center and fails over to AWS, where an ELB, an Auto Scaling group at minimum capacity and a running RDS replica fed by data replication are ready](../images/DRWarmStandby.png)
- Scenario question: Chosen when a scaled-down system is running and needs to scale up quickly during a disaster.

### Multi-Site / Hot Site Approach

- Concept: A full production scale of the application is running in both the primary and DR locations (on-premise and AWS, or AWS to AWS).
- Characteristics: Offers very low RTO (minutes or seconds) but is the most expensive.
- ![Multi-site: Route 53 sends traffic to both the data center and AWS, where an ELB and an Auto Scaling group at production size run against an RDS replica fed by data replication](../images/DRMultiSite.png)
- Architecture (On-premise to AWS): Active-active setup using Route 53, ELB, EC2 Auto Scaling (production scale), and data replication to an RDS slave.
- Architecture (All AWS Multi-Region): Active-active setup across regions using Route 53, ELB, EC2 Auto Scaling (production scale), and data replication (e.g., Aurora Global master to slave).
- Scenario question: Chosen for the lowest RTO and RPO, regardless of cost.

### Disaster Recovery Tips

- **Backup**: Utilize EBS Snapshots, RDS automated backups/Snapshots. Regularly push data to S3/S3 IA/Glacier with Lifecycle Policies and Cross Region Replication. Use Snowball or Storage Gateway for on-premise data.
- **High Availability (HA)**: Use Route 53 for DNS migration between regions. Employ RDS Multi-AZ, ElastiCache Multi-AZ, EFS, S3 for service resilience. Site-to-Site VPN can serve as a recovery option for Direct Connect.
- **Replication**: Use RDS Cross-Region Replication, AWS Aurora Global Databases. Replicate databases from on-premise to RDS. Storage Gateway can also facilitate replication.
- **Automation**: Use CloudFormation or Elastic Beanstalk to recreate environments. Recover/reboot EC2 instances with CloudWatch alarms. Use AWS Lambda for custom automation.
- **Chaos Engineering**: Test resilience by randomly terminating resources (e.g., Netflix's "simian-army" terminating EC2 instances).

## AWS Database Migration Service (DMS)

### Overview

- Purpose: Enables quick and secure migration of databases to AWS.
- Characteristics: Resilient and self-healing. The source database remains available during migration.
- Architecture: An EC2 instance runs the DMS replication tasks, connecting a source DB to a target DB.
    - ![DMS: a DMS replication instance reads the source database while it stays in use and writes to the target database](../images/DRDMSOverview.png)

### Supported Migrations

- Homogeneous migrations: e.g., Oracle to Oracle.
- Heterogeneous migrations: e.g., Microsoft SQL Server to Aurora.

### DMS Sources

- On-Premises and EC2 instances databases: Oracle, MS SQL Server, MySQL, MariaDB, PostgreSQL, MongoDB, SAP, DB2.
- Azure: Azure SQL Database.
- Amazon RDS: All types, including Aurora.
- Amazon S3.
- DocumentDB.

### DMS Targets

- On-Premises and EC2 instances databases: Oracle, MS SQL Server, MySQL, MariaDB, PostgreSQL, SAP.
- Amazon RDS.
- Redshift, DynamoDB, S3.
- OpenSearch Service.
- Kinesis Data Streams.
- Apache Kafka.
- DocumentDB & Amazon Neptune.
- Redis & Babelfish.

### AWS Schema Conversion Tool (SCT)

- ![Heterogeneous migration: SCT converts the Oracle schema and DMS moves the data to MySQL](../images/DRDMSSCT.png)
- Purpose: Converts database schema from one engine to another. Used in conjunction with DMS for heterogeneous migrations.
- Usage: Not needed for migrating the same DB engine (e.g., On-Premise PostgreSQL to RDS PostgreSQL).
- Scenario question: For Oracle on-premises to Aurora migration, use SCT for schema conversion and DMS for data migration.
- Examples
    - OLTP: SQL Server or Oracle to MySQL, PostgreSQL, Aurora.
    - OLAP: Teradata or Oracle to Redshift.

### Continuous Data Replication (CDC)

- Functionality: DMS supports continuous data replication using CDC.
- ![Oracle to RDS for MySQL: a server with SCT reads the Oracle schema and writes the converted schema to RDS for MySQL, while the DMS replication instance does the full load and continuous change data capture](../images/DRDMSCDC.png)

### Multi-AZ Deployment for DMS

- ![DMS Multi-AZ: the source feeds the primary DMS replication instance in AZ A, which keeps a synchronous standby in AZ B](../images/DRDMSMultiAZ.png)
- Concept: When Multi-AZ is enabled, DMS provisions and maintains a synchronous standby replica in a different Availability Zone.
- Benefits: Provides data redundancy, eliminates I/O freezes, and minimizes latency spikes.

## RDS & Aurora Migrations

### RDS MySQL to Aurora MySQL

- ![RDS MySQL to Aurora MySQL: either take a DB snapshot and restore it as an Aurora MySQL cluster, or replicate to an Aurora read replica and promote it](../images/DRRDSMySQLToAurora.png)
- **Option 1 (Snapshot)**: Restore DB snapshots from RDS MySQL as an MySQL Aurora DB cluster. This is often considered the best and most cost-effective way.
- **Option 2 (Read Replica)**: Create an Aurora Read Replica from your RDS MySQL. When replication lag is zero, promote it to its own DB cluster (can take time and cost).
- **Scenario question**: Migrating from RDS for MySQL to Aurora for MySQL for better performance and manageability.

### External MySQL to Aurora MySQL

- ![External MySQL to Aurora MySQL: either back up with Percona XtraBackup to S3 and create the Aurora cluster from S3, or use DMS while both databases are live](../images/DRExternalMySQLToAurora.png)
- **Option 1 (Backup to S3)**: Use Percona XtraBackup to create a file backup in Amazon S3, then create an Aurora MySQL DB from this S3 backup.
- **Option 2 (mysqldump)**: Create an Aurora MySQL DB and use the `mysqldump` utility to migrate MySQL into Aurora (slower than the S3 method).
- **Option 3 (DMS)**: Use DMS if both databases are up and running.

### RDS PostgreSQL to Aurora PostgreSQL

- ![RDS PostgreSQL to Aurora PostgreSQL: either restore a DB snapshot as an Aurora PostgreSQL cluster, or replicate to an Aurora read replica and promote it](../images/DRRDSPostgresToAurora.png)
- **Option 1 (Snapshot)**: Restore DB snapshots from RDS PostgreSQL as a PostgreSQL Aurora DB cluster.
- **Option 2 (Read Replica)**: Create an Aurora Read Replica from your RDS PostgreSQL. When replication lag is zero, promote it to its own DB cluster (can take time and cost).

### External PostgreSQL to Aurora PostgreSQL

- ![External PostgreSQL to Aurora PostgreSQL: either put a backup in S3 and import it with the aws_s3 extension, or use DMS while both databases are live](../images/DRExternalPostgresToAurora.png)
- **Option 1 (Backup to S3)**: Create a backup and put it in Amazon S3. Import it using the `aws_s3` Aurora extension.
- **Option 2 (DMS)**: Use DMS if both databases are up and running.

## AWS Backup

### Overview

- Definition: A fully managed service to centrally manage and automate backups across AWS services.
- Purpose: Eliminates the need for custom scripts and manual backup processes. Helps support regulatory compliance or business policies for data protection.
- ![AWS Backup: a backup plan assigns EC2 and EBS, S3, RDS and Aurora, DynamoDB, EFS, FSx and Neptune or DocumentDB resources by tag, and their recovery points are stored in a backup vault](../images/DRBackup.png)
- Scenario question: Used for an easy way to manage backups across multiple AWS services from a single place.

### Supported Services

- Amazon EC2 / Amazon EBS
- Amazon S3
- Amazon RDS (all DB engines) / Amazon Aurora / Amazon DynamoDB
- Amazon DocumentDB / Amazon Neptune
- Amazon EFS / Amazon FSx (Lustre & Windows File Server)
- AWS Storage Gateway (Volume Gateway)

### Key Features

- Cross-region backups.
- Cross-account backups.
- Point-in-Time Recovery (PITR) for supported services.
- On-Demand and Scheduled backups.
- Tag-based backup policies.

### Backup Plans (Backup Policies)

- Backup frequency (every 12 hours, daily, weekly, monthly, cron expression).
- Backup window.
- Transition to Cold Storage (Never, Days, Weeks, Months, Years).
- Retention Period (Always, Days, Weeks, Months, Years).

### AWS Backup Vault Lock

- Purpose: Enforces a WORM (Write Once Read Many) state for all backups in the AWS Backup Vault.
- Protection: Adds an additional layer of defense against inadvertent or malicious deletions, and updates that shorten or alter retention periods.
- Security: Even the root user cannot delete backups when enabled.
- ![Backup Vault Lock: AWS Backup stores a backup in a vault with a lock policy, and a delete attempt, even by the root user, is denied](../images/DRBackupVaultLock.png)

## Application Migration Service (MGN)

### Overview

- Purpose: A lift-and-shift (rehost) solution to simplify migrating applications to AWS.
- Evolution: Replaces AWS Server Migration Service (SMS); "AWS evolution" of CloudEndure Migration.
- Functionality: Converts physical, virtual, and cloud-based servers to run natively on AWS.
- Benefits: Supports a wide range of platforms, Operating Systems, and databases; minimal downtime; reduced costs.
- Scenario question: Used for lift-and-shift migration of websites, applications, servers, VMs, and data to AWS with minimum downtime and reduced costs.

### Migration Process with MGN

- ![Application Migration Service: servers with the replication agent in a data center or another cloud replicate continuously to EBS volumes in a low-cost staging area, and at cutover MGN launches target EC2 instances with production EBS volumes](../images/DRMGN.png)

### AWS Application Discovery Service (ADS)

- Purpose: Plans migration projects by gathering information about on-premises data centers. Gathers server utilization and dependency mappings.
- **Agentless Discovery (AWS Agentless Discovery Connector)**
    - Gathers: VM inventory, configuration, and performance history (CPU, memory, disk usage).
- **Agent-based Discovery (AWS Application Discovery Agent)**
    - Gathers: System configuration, system performance, running processes, and details of network connections between systems.
    - Data Management: Resulting data can be viewed within AWS Migration Hub.

## Other Migration & DR Considerations

### On-Premises Strategies with AWS

- Amazon Linux 2 AMI: Can be downloaded as a VM (.iso format) for VMWare, KVM, VirtualBox, Microsoft Hyper-V.
- VM Import/Export: Migrate existing applications into EC2. Create a DR repository for on-premises VMs. VMs can be exported back from EC2 to on-premises.
- AWS Server Migration Service (SMS) (being replaced by MGN): Incremental replication of on-premises live servers to AWS.

### Transferring Large Datasets into AWS

- Scenario: Transferring 200 TB with a 100 Mbps internet connection.
- **Over Internet / Site-to-Site VPN**
    - Setup: Immediate.
    - Time: ~185 days for 200TB at 100 Mbps.
- **Over Direct Connect (1 Gbps)**
    - Setup: Long (over a month).
    - Time: ~18.5 days for 200TB at 1 Gbps.
- **Ongoing Replication/Transfers**
    - Site-to-Site VPN or Direct Connect with DMS or DataSync.
- **Over Snowball**
    - Process: Uses 2-3 Snowballs in parallel.
    - Time: ~1 week for end-to-end transfer.
    - Combination: Can be combined with DMS.

### VMware Cloud on AWS

- Concept: Allows customers using VMware to manage their on-premises Data Center to extend their capacity to AWS while continuing to use VMware Cloud software.
- Architecture: Customer Data Center (with On-Premises vCenter, vSphere, NSX, VSAN) connects to VMware Cloud on AWS (running on Amazon EC2 bare metal), which can then integrate with other AWS services (S3, Direct Connect, FSx, RDS, Redshift).
- Scenario question: Used when a company wants to extend their VMware-based on-premises data center to AWS while keeping their VMware technology stack.
- Use Cases
    - Migrate VMware vSphere-based workloads to AWS.
    - Run production workloads.
    - Implement a disaster recovery strategy.
