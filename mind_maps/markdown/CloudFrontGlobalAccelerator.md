---
title: CloudFront & Global Accelerator
markmap:
  colorFreezeLevel: 2
  initialExpandLevel: 2
---

# CloudFront & Global Accelerator

## AWS CloudFront

### Overview

- Content Delivery Network (CDN).
- Improves read performance by caching content at edge locations.
- Enhances user experience with low latency.
- Hundreds of Points of Presence (PoPs) worldwide (course: 216; the network keeps growing).
- DDoS protection via global distribution.
- Integrated with AWS Shield and AWS Web Application Firewall (WAF).
- ![CloudFront overview: clients send GET /beach.png to the nearest edge location; a cache hit is answered there, a miss is forwarded to the origin, an S3 bucket or any HTTP server](../images/CloudFrontOverview.png)

### Origins

- **S3 Bucket**
    - Distributes files and caches them at edge locations.
    - Enhanced security with CloudFront Origin Access Control (OAC).
    - OAC replaces Origin Access Identity (OAI).
    - Can be used for file uploads via CloudFront as ingress.
    - ![S3 origin with OAC: users in the US and India connect over HTTPS to the Los Angeles and Mumbai edges, which reach a private S3 bucket over the AWS network through the CloudFront distribution signing requests with Origin Access Control](../images/CloudFrontS3OAC.png)
- **Custom Origin (HTTP)**
    - Can use ALB, EC2 instances, or S3 Websites.
    - For S3 Websites, must enable the bucket for static hosting.
    - ![Custom origins: CloudFront to a public EC2 instance whose security group allows the CloudFront prefix list; CloudFront to a public ALB allowing the prefix list, in front of private EC2 instances allowing the ALB's security group; and CloudFront to an internal ALB in private subnets through a VPC origin](../images/CloudFrontCustomOrigins.png)
    - Public origin (EC2 or ALB) → its security group should allow only CloudFront: use the AWS-managed prefix list `com.amazonaws.global.cloudfront.origin-facing` (instead of listing edge IPs).
    - Behind a public ALB, the EC2 instances can stay private (allow the ALB's security group).
    - **VPC origins**: CloudFront can reach an internal ALB, NLB or EC2 instance in **private subnets** → no public origin at all.

### Key Features

- **Geo Restriction**
    - Restrict access to content based on geographic location.
    - Uses allowlist (approved countries) or blocklist (banned countries).
    - Country determination relies on a third-party Geo-IP database.
    - Use Cases
        - Compliance with copyright laws.
        - Controlling regional access to content.
- **CloudFront Pricing**
    - Costs vary by edge location.
    - Can reduce costs by limiting edge locations.
    - Three pricing classes
        - **Price Class All**: All regions—best performance.
        - **Price Class 200**: Most regions, excludes costly ones.
        - **Price Class 100**: Least expensive regions only.
- **Cache Invalidations**
    - Necessary when backend origin updates, as CloudFront won't refresh cached data until TTL expires.
    - Can bypass TTL by performing invalidations
        - Invalidate all files (`*`).
        - Invalidate specific paths (e.g., `/images/*`).
    - ![Cache invalidation: a developer uploads a new index.html to the S3 origin, invalidates /index.html and /images/* in the CloudFront distribution, the Frankfurt and Singapore edges drop their cached copies, and the next user request fetches the fresh copy from S3](../images/CloudFrontInvalidation.png)

### Comparisons

- **CloudFront vs S3 Cross Region Replication**
    - **CloudFront**
        - Caches files globally at **edge locations** for a defined TTL (e.g., one day).
        - Utilizes a **global content delivery network (CDN)** to deliver content with **high availability** and reduced latency.
        - Best suited for **static content** that needs global access.
        - Does not synchronize data changes but instead provides cached content delivery.
    - **S3 Cross Region Replication**
        - Replicates files to specific regions and updates them in **near real-time**.
        - Requires **explicit configuration** for each replication region.
        - Ideal for **dynamic content** requiring **low-latency access** in select regions.
        - Replicates data as **read-only** in the target regions.

## AWS Global Accelerator

### Overview

- Optimizes global applications by routing via AWS internal network.
- Minimizes latency and reduces internet hops for better speed.
- Uses globally available Edge Locations connected to AWS network.
- ![Without Global Accelerator: users in the US, Europe and Australia reach a public ALB in Tokyo through many public internet hops with variable latency](../images/GlobalAcceleratorProblem.png)

### Unicast IP vs Anycast IP

- **Unicast IP**: one server holds one IP address (e.g. `12.34.56.78`, `98.76.54.32`).
    - ![Unicast IP: the client calls 12.34.56.78 or 98.76.54.32, each address belongs to one server](../images/GlobalAcceleratorUnicast.png)
- **Anycast IP**
    - All servers share the same IP address.
    - Client is routed to the nearest available server.
    - ![Anycast IP: servers A and B both announce 12.34.56.78 and the client's call reaches the nearest one, server A](../images/GlobalAcceleratorAnycast.png)

### Key Features

- **Anycast IP**
    - Two Anycast IPs created for each application.
        - ![With Global Accelerator: users in the US, Europe and Australia call the anycast IP, enter AWS at the Seattle, Frankfurt and Sydney edges, and Global Accelerator carries the traffic over the AWS backbone to the ALB in Tokyo](../images/GlobalAcceleratorAnycastEdges.png)
    - Routes traffic to the nearest edge location.
    - Edge locations forward traffic to the application.
    - Works with Elastic IP, EC2 instances, ALB, NLB (public or private).
- **Consistent Performance**
    - Routes to lowest-latency paths.
    - Fast regional failover (deterministic).
    - Doesn't rely on client cache as IPs are static.
    - Leveraging AWS internal network improves reliability.
- **Health Checks**
    - Constantly monitors health of targeted applications.
    - Failover occurs in less than one minute for unhealthy applications.
    - Especially helpful for disaster recovery setups.
- **Security**
    - Only two external IPs need to be whitelisted.
    - DDoS protection integrated with AWS Shield.

### Comparisons

- **Global Accelerator vs CloudFront**
    - Both use AWS global network and Edge Locations worldwide.
    - Both integrate with AWS Shield for DDoS protection.
    - **CloudFront**
        - Optimizes for cacheable content like images and videos.
        - Suitable for dynamic site delivery (API acceleration).
        - Serves content directly at the edge.
    - **Global Accelerator**
        - Enhances apps over TCP and UDP, such as gaming or IoT (MQTT).
        - Maintains static IPs for HTTP/HTTPS use cases.
        - Provides fast and deterministic regional failover.
