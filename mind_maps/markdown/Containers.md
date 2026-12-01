---
title: "Containers: ECS, Fargate, ECR & EKS"
markmap:
  colorFreezeLevel: 2
  initialExpandLevel: 2
---

# Containers: ECS, Fargate, ECR & EKS

## Docker Fundamentals

### Overview

- Software platform to deploy applications in containers.
- Ensures apps run consistently across environments.
- Benefits: No compatibility issues, predictable behavior, less work, easier maintenance/deployment.
- Works with any language, OS, technology.
- Use Cases: Microservices, lift-and-shift applications.

### Docker vs. Virtual Machines (VMs)

- Docker shares resources with the host OS, allowing many containers per server.
    - ![Containers vs virtual machines: on an EC2 instance, many containers run on the Docker daemon, the host OS and the infrastructure; with virtual machines each app has its own guest OS on a hypervisor, host OS and infrastructure](../images/ContainersDockerVsVMs.png)
- VMs require a guest OS for each application, consuming more resources.

### Docker Image Storage

- **Docker Hub**: Public repository for base images (Ubuntu, MySQL, etc.).
- **Amazon ECR (Elastic Container Registry)**: AWS's private and public container registry.

### Getting Started with Docker

- **Dockerfile**: Defines how to build a Docker image.
- **Build**: Creates a Docker image from a Dockerfile.
- **Push/Pull**: Store/retrieve images from a Docker Repository (Docker Hub, ECR).
- **Run**: Executes a Docker container from an image.
- ![Docker workflow: a Dockerfile is built into an image, the image is run as a container, and images are pushed to and pulled from a repository in Docker Hub or Amazon ECR](../images/ContainersDockerWorkflow.png)

## AWS Container Management Services

- **Amazon ECS (Elastic Container Service)**: AWS's proprietary container orchestration service.
- **Amazon EKS (Elastic Kubernetes Service)**: AWS's managed Kubernetes service.
- **AWS Fargate**: Serverless compute engine for containers (works with ECS and EKS).
- **Amazon ECR (Elastic Container Registry)**: Stores container images.

## Amazon ECS (Elastic Container Service)

### Overview

- Launch Docker containers (ECS Tasks) on ECS Clusters.

### Launch Types

- **EC2 Launch Type**
    - ![ECS on EC2: a new task is placed by ECS on one of three EC2 instances that run the ECS agent inside the ECS cluster](../images/ContainersECSEC2LaunchType.png)
    - Requires provisioning and managing EC2 instances.
    - EC2 instances need the ECS Agent installed to register with the cluster.
- **Fargate Launch Type**
    - ![ECS on Fargate: a new task with 0.5 vCPU and 1 GB is run by ECS on serverless Fargate capacity next to the existing tasks, with no instances to manage](../images/ContainersECSFargate.png)
    - Serverless - no need to manage EC2 instances.
    - Define tasks, and AWS runs them based on specified CPU/RAM.
    - Scaling involves adjusting the number of tasks.

### IAM Roles

- **EC2 Instance Profile (EC2 Launch Type Only)**
    - Used by the ECS Agent on EC2 instances.
    - Permissions needed: Call ECS API, send logs to CloudWatch, pull images from ECR, access Secrets Manager/SSM Parameter Store.
- **ECS Task Role**
    - Grants specific permissions to individual ECS tasks.
    - Allows different roles for different services/tasks.
    - Defined within the ECS Task Definition.
    - ![ECS IAM roles: on the EC2 instance the instance profile lets the ECS agent call the ECS API, pull from ECR and write CloudWatch Logs; the task A role allows S3 and the task B role allows DynamoDB](../images/ContainersECSIAMRoles.png)

### Load Balancer Integration

- **Application Load Balancer (ALB)**: Recommended for most use cases.
- **Network Load Balancer (NLB)**: For high throughput/performance or AWS PrivateLink integration.
- **Classic Load Balancer (CLB)**: Supported but not recommended (lacks features, no Fargate support).
- ![ECS with an ALB: users connect over HTTPS 443 to the Application Load Balancer, which spreads requests over four tasks on two instances in the ECS cluster](../images/ContainersECSALB.png)

### Data Volumes (Amazon EFS)

- Mount EFS file systems onto ECS tasks.
- Compatible with both EC2 and Fargate launch types.
- Provides persistent, multi-AZ shared storage for containers.
- Enables serverless persistent storage.
- ![ECS with EFS: tasks on EC2 and tasks on Fargate in the ECS cluster mount the same Amazon EFS file system](../images/ContainersECSEFS.png)

### ECS Service Auto Scaling

- Automatically adjusts the number of running ECS tasks.
- Uses AWS Application Auto Scaling.
- **Scaling Metrics**
    - ECS Service Average CPU Utilization.
    - ECS Service Average Memory Utilization.
    - ALB Request Count Per Target.
- **Scaling Policies**
    - **Target Tracking**: Maintain a metric around a target value.
    - **Step Scaling**: Scale based on CloudWatch Alarm thresholds.
    - **Scheduled Scaling**: Scale based on a predictable schedule.

### EC2 Launch Type - Auto Scaling EC2 Instances

- Scales the underlying EC2 infrastructure to support ECS task scaling.
- **Auto Scaling Group (ASG) Scaling**: Scale ASG based on EC2 metrics (e.g., CPU).
- **ECS Cluster Capacity Provider**
    - Automates infrastructure provisioning for ECS tasks.
    - Links an ASG to ECS, adding EC2 instances when tasks need more capacity (CPU, RAM).
- ![ECS service auto scaling: users load service A, its CPU metric triggers a CloudWatch alarm, service auto scaling adds task 3, and optionally a capacity provider adds EC2 instances to the Auto Scaling group](../images/ContainersECSAutoScaling.png)

### ECS Solution Architectures

- **Event-Driven Tasks (EventBridge)**: Trigger ECS tasks based on events (e.g., S3 object upload).
    - ![Event-driven ECS task: a client uploads to an S3 bucket, the event reaches an EventBridge rule that runs a Fargate task, which gets the object from S3 and saves the result in DynamoDB using its task role](../images/ContainersECSEventDriven.png)
- **Scheduled Tasks (EventBridge Schedule)**: Run ECS tasks on a schedule (e.g., hourly batch jobs).
    - ![Scheduled ECS task: an EventBridge schedule runs a Fargate task every hour, which does batch processing on S3 using its task role](../images/ContainersECSScheduled.png)
- **Queue Processing (SQS)**: ECS tasks poll an SQS queue for messages and process them; can auto-scale based on queue length.
    - ![ECS and SQS: producers send messages to an SQS queue and three tasks in an auto-scaled ECS service poll the queue](../images/ContainersECSSQS.png)
- **Monitoring Stopped Tasks (EventBridge)**: Capture task state changes (e.g., "STOPPED") and trigger actions (e.g., send SNS notification).
    - ![Alert on stopped tasks: a stopped ECS task sends a state change event to an EventBridge rule, which triggers an SNS topic that emails the admin](../images/ContainersECSStoppedTasks.png)

## Amazon ECR (Elastic Container Registry)

- **Overview**: Managed Docker container image registry service.
- **Repository Types**: Private and Public (Amazon ECR Public Gallery).
- **Integration**: Integrates with ECS, EKS, Fargate; backed by Amazon S3.
- **Access Control**: Managed via IAM policies.
- **Features**: Image vulnerability scanning, versioning, image tags, lifecycle policies.
- ![Amazon ECR: the EC2 instance in the ECS cluster pulls images A and B from the ECR repository, authorized by an IAM role](../images/ContainersECR.png)

## Amazon EKS (Elastic Kubernetes Service)

### Overview

- Managed Kubernetes service on AWS.
- Kubernetes: Open-source container orchestration system.
- Alternative to ECS.

### Use Cases

- Migrating existing Kubernetes workloads from on-premises or other clouds.
- Requires cloud-agnostic container orchestration.

### Node Types

- **Managed Node Groups**: EKS manages EC2 nodes via ASGs (On-Demand or Spot).
- **Self-Managed Nodes**: User manages EC2 nodes and ASGs (using EKS Optimized AMI).
- **AWS Fargate**: Run pods serverlessly without managing nodes.

### Data Volumes

- Relies on Kubernetes `StorageClass` and Container Storage Interface (CSI) drivers.
- Supported Storage: Amazon EBS, Amazon EFS (works with Fargate), Amazon FSx for Lustre, Amazon FSx for NetApp ONTAP.

### Architecture diagram

- ![Amazon EKS: across three Availability Zones, public subnets hold public load balancers and NAT gateways, and private subnets hold the EKS worker nodes running pods in an Auto Scaling group](../images/ContainersEKS.png)

## AWS App Runner

- Overview: Fully managed service to deploy web applications and APIs from source code or container images.
- Ease of Use: No infrastructure experience required.
- **Features**
    - Automatic build and deployment.
    - Automatic scaling.
    - High availability.
    - Built-in load balancing and encryption.
    - VPC access support for private resources.
- Use Cases: Web apps, APIs, microservices, rapid production deployments.
- ![App Runner: a container image from ECR or a source code repository is deployed to App Runner with vCPU, memory and scaling settings, and users reach it over HTTPS at an awsapprunner.com URL](../images/ContainersAppRunner.png)

## AWS App2Container (A2C)

- Overview: CLI tool to modernize and migrate Java & .NET web applications to containers.
- Functionality: Lift-and-shift apps from bare metal, VMs, or other clouds to AWS containers.
- Benefits: Accelerates modernization, often without code changes, migrates legacy apps.
- **Process**
    - Discover & Analyze: Inventory apps and analyze dependencies.
    - Extract & Containerize: Package app and dependencies into a Docker image.
    - Create Deployment Artifacts: Generate ECS Task/EKS Pod definitions, CloudFormation templates, CI/CD pipelines.
    - Deploy to AWS: Store image in ECR, deploy to ECS, EKS, or App Runner.
