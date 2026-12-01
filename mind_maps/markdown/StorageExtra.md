---
title: Storage Extra
markmap:
  colorFreezeLevel: 2
  initialExpandLevel: 2
---

# Storage Extra

## AWS Snowball

### Overview

- Highly-secure, portable devices to collect and process data at the edge, and migrate data into and out of AWS.
- Part of the AWS Snow Family for offline data transfers.
- **Availability**: Snowball Edge is no longer available to new customers → use **DataSync** (online) or **AWS Data Transfer Terminal** (bring your own storage to an AWS location).
- Effective solution for
    - limited connectivity.
    - bandwidth challenges.
    - high network cost.
    - shared bandwidth.
    - connection stability.

### Usage Process

1. Request Snowball devices via AWS Console.
2. Install Snowball Client / AWS OpsHub on your servers.
3. Connect Snowball device to servers and copy files using the client.
4. Ship back the device to AWS facilities after use.
5. Data is loaded into an Amazon S3 bucket.
6. Snowball is completely wiped after the process.

<!-- end of numbered list -->

- ![Snowball process: on your site, file servers copy data to a Snowball Edge with OpsHub, the device is shipped to AWS and its data is imported into an S3 bucket](../images/StorageExtraSnowballProcess.png)

### Edge Computing

- Process data as it's created at edge locations (e.g., trucks, ships, mining stations).
- Ideal for locations with limited or no internet access.
- Supports running EC2 instances or AWS Lambda functions at the edge.
- **Devices**
    - **Snowcone**: 2 CPUs, 4GB memory, wired or wireless access.
    - **Snowball Edge**
        - Compute Optimized.
        - Storage Optimized.
- **Use cases**
    - preprocess data.
    - machine learning.
    - media transcoding.

### Integration with Glacier

- Snowball cannot directly import to Amazon Glacier.
- Requires importing into Amazon S3 first, then leveraging a lifecycle policy to transition data to Glacier.
- ![Snowball to Glacier: Snowball Edge imports into S3 Standard, then an S3 lifecycle rule moves the objects to S3 Glacier](../images/StorageExtraSnowballGlacier.png)

## Amazon FSx

### Overview

- Fully managed service to launch third-party high-performance file systems on AWS.
- Types
    - FSx for Lustre.
    - FSx for NetApp ONTAP.
    - FSx for Windows File Server.
    - FSx for OpenZFS.

### FSx for Windows File Server

- Fully-managed Windows file system with Server Message Block (SMB) protocol and NTFS support.
- Integration with Microsoft Active Directory, ACLs, and user quotas.
- Supports Distributed File System (DFS) Namespaces.
- Can be mounted on Linux EC2 instances.
- Backup to S3, Multi-AZ capabilities, and on-premises accessibility.
- Storage options
    - SSD: Low latency for workloads like databases, analytics, and media processing.
    - HDD: Ideal for broad workloads like CMS and home directories.

### FSx for Lustre

- Parallel distributed file system designed for high-performance computing.
- Scales to 100s GB/s throughput, sub-ms latencies, and millions of IOPS.
- Seamless integration with Amazon S3 for reading and writing data.
- Supports on-premises deployment via VPN or AWS Direct Connect.
- Storage options
    - SSD: Low-latency, IOPS-intensive workloads.
    - HDD: Throughput-intensive, large sequential workloads.

### Other FSx Services

- **FSx for NetApp ONTAP**
    - ![FSx for NetApp ONTAP: EC2, ECS, EKS, VMware Cloud on AWS, WorkSpaces and on-premises servers all mount the same file system over NFS, SMB or iSCSI](../images/StorageExtraFSxONTAP.png)
    - Managed NetApp ONTAP compatible with NFS, SMB, and iSCSI.
    - Offers snapshots, compression, replication, and data de-duplication.
    - Works with Linux, Windows, macOS, and VMware environments.
    - Provides point-in-time cloning.
    - Clients: EC2, ECS, EKS, VMware Cloud on AWS, Amazon AppStream 2.0, Amazon WorkSpaces, On-Premises Server
- **FSx for OpenZFS**
    - ![FSx for OpenZFS: EC2, ECS, EKS, VMware Cloud on AWS, WorkSpaces and on-premises servers mount the file system over NFS v3, v4, v4.1 or v4.2](../images/StorageExtraFSxOpenZFS.png)
    - Managed ZFS file system supporting NFS protocol (v3, v4, v4.1, v4.2).
    - Ideal for workloads running on Open ZFS.
    - Offers high performance with 1,000,000 IOPS and 0.5ms latency.
    - Supports snapshots, compression, and point-in-time cloning.

### Deployment Options

- **Scratch File System**
    - Temporary storage with high burst throughput.
    - Non-replicated storage; data does not persist on file server failures.
- **Persistent File System**
    - Long-term storage with replication within the same AZ.
    - Replaces failed files in minutes.

## AWS Transfer Family

### Overview

- Fully managed service for file transfers into and out of AWS S3/EFS.
- Protocols: FTP, FTPS, SFTP.
- Supports AWS-native credential storage or external authentication (e.g., AD, LDAP, Amazon Cognito).
- Useful for CRM, ERP, public data sharing.
- ![Transfer Family: partners with SFTP clients connect through a Route 53 custom domain to the Transfer Family server, which authenticates them with Directory Service or LDAP and uses an IAM role to read and write S3 or EFS](../images/StorageExtraTransferFamily.png)

## AWS DataSync

### Overview

- Automate moving large data volumes to/from AWS via SMB, NFS, HDFS, or S3 APIs.
- Can migrate data across AWS services (e.g., S3 ↔ FSx).
- Supports all S3 storage classes and options like lifecycle policies or replication.
- On-premises ↔ AWS needs a **DataSync agent** next to your storage; AWS ↔ AWS transfers need no agent.
- ![DataSync: an on-premises NFS or SMB server is read by the DataSync agent, which sends the data over TLS to DataSync in the AWS Region, which writes to S3, EFS or FSx](../images/StorageExtraDataSync.png)

## Storage Comparisons

### Overview

- **S3**: Object-based storage.
- **S3 Glacier**: Archival storage.
- **EBS Volumes**: Network storage for single EC2 instances.
- **Instance Store**: Physical EC2 storage with extremely high IOPS.
- **EFS**: Network File System (Linux, POSIX compliant).
- **FSx**
    - For Windows File Server: SMB, NTFS, MSSQL support.
    - For Lustre: HPC workloads.
    - For NetApp ONTAP: High interoperability.
    - For OpenZFS: POSIX file system with advanced features.
- **AWS Snow Family**: Physical devices for offline migration or processing large datasets.
- **AWS Storage Gateway**: Hybrid bridge between on-prem and AWS storage.
- **AWS Transfer Family**: FTP family protocols to store files in S3/EFS.
- **AWS DataSync**: Scheduled data replication/synchronization.

## Hybrid Cloud for Storage

### Overview

- Mix of cloud and on-prem infrastructure due to long migrations, compliance, or IT strategies.
- AWS Storage Gateway bridges on-prem data and AWS cloud.
- ![Storage Gateway overview: on-premises apps in the corporate data center talk NFS, SMB or iSCSI to Storage Gateway, which stores the data over HTTPS in S3, EBS snapshots or Glacier](../images/StorageExtraStorageGatewayOverview.png)
- Exposes S3 data as NFS/SMB protocols for on-prem access.
- Use cases
    - Disaster Recovery
    - Backup & Storage
    - Tiered Storage
    - On-Premises Cache & Low-latency Files Access

### Storage Gateway Options

- **S3 File Gateway**
    - Expose S3 buckets as NFS/SMB.
    - Supports caching of recently used data.
    - Bucket access controlled by IAM roles.
    - SMB protocol integrates with Active Directory.
    - ![S3 File Gateway: an application server uses NFS or SMB shares on the S3 File Gateway cache, which writes the files over HTTPS as objects in S3 Standard or IA, and a lifecycle rule moves them to S3 Glacier](../images/StorageExtraS3FileGateway.png)
- **FSx File Gateway**
    - ![FSx File Gateway: SMB clients in the corporate data center use the FSx File Gateway cache, which syncs with FSx for Windows File Server in AWS](../images/StorageExtraFSxFileGateway.png)
    - **No longer available to new customers** (existing customers can keep using it).
    - Native access to FSx for Windows File Server.
    - Includes local caching.
    - Ideal for group file sharing.
- **Volume Gateway**
    - ![Volume Gateway: application servers mount iSCSI volumes on the Volume Gateway, which stores them over HTTPS in S3 with EBS snapshots](../images/StorageExtraVolumeGateway.png)
    - iSCSI protocol-backed block storage synced with S3.
    - Cached Volumes: Low-latency access to recent data.
    - Stored Volumes: On-premise datasets with scheduled S3 backups.
    - Backed by S3 bucket + Amazon EBS snapshots
- **Tape Gateway**
    - ![Tape Gateway: a backup server writes to the Tape Gateway virtual tape library over iSCSI; virtual tapes are stored in S3 and ejected tapes are archived to Glacier](../images/StorageExtraTapeGateway.png)
    - Virtual tape library (VTL) backed by Amazon S3 and Glacier.
    - Works with backup software while using existing tape-based processes.
    - Useful for backup/archival scenarios.
    - Virtual tapes stored in S3; archived tapes stored in Glacier
- **Storage Gateway - Hardware Appliance**
    - ![Storage Gateway types: file share users use the S3 File Gateway over NFS or SMB to S3, application servers use the Volume Gateway over iSCSI to S3 and EBS snapshots, and backup servers use the Tape Gateway over iSCSI VTL to S3 and Glacier](../images/StorageExtraStorageGatewayTypes.png)
    - Physical device for NFS, Volume, and Tape Gateways.
    - Suitable for setups without virtualization infrastructure.
    - SSD cache resources for faster local access.
    - Gateway deployment options: VM (VMware, Hyper-V, KVM) or Hardware Appliance
