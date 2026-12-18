# AWS Certified Solutions Architect – Associate (SAA-C03) Study Notes (V3)

> Complete single-file edition with expanded SAA-C03 exam coverage (missing services & deep-dive features filled in), comparison tables, clickable Table of Contents, and all 221 architecture diagrams preserved.

---

## Table of Contents

- [Chapter 1: IAM Users, Policies, Roles & Global Infrastructure](#chapter-1-iam-users-policies-roles--global-infrastructure)
- [Chapter 2: EC2 Basics, Security Groups & Purchasing Options](#chapter-2-ec2-basics-security-groups--purchasing-options)
- [Chapter 3: EC2 Networking & Storage (ENI, EBS, AMI, EFS)](#chapter-3-ec2-networking--storage-eni-ebs-ami-efs)
- [Chapter 4: High Availability & Scalability (ELB & ASG)](#chapter-4-high-availability--scalability-elb--asg)
- [Chapter 5: Relational Databases & Caching (RDS, Aurora, ElastiCache)](#chapter-5-relational-databases--caching-rds-aurora-elasticache)
- [Chapter 6: DNS & Traffic Routing (Route 53)](#chapter-6-dns--traffic-routing-route-53)
- [Chapter 7: Classic Solutions Architecture & Elastic Beanstalk](#chapter-7-classic-solutions-architecture--elastic-beanstalk)
- [Chapter 8: Amazon S3 Storage & Security](#chapter-8-amazon-s3-storage--security)
- [Chapter 9: CloudFront CDN & Global Accelerator](#chapter-9-cloudfront-cdn--global-accelerator)
- [Chapter 10: Hybrid Storage & Data Migration](#chapter-10-hybrid-storage--data-migration)
- [Chapter 11: Decoupling & Messaging (SQS, SNS, Kinesis, MQ)](#chapter-11-decoupling--messaging-sqs-sns-kinesis-mq)
- [Chapter 12: Containers on AWS (ECS, ECR, EKS, App Runner)](#chapter-12-containers-on-aws-ecs-ecr-eks-app-runner)
- [Chapter 13: Serverless Computing & Databases (Lambda, DynamoDB, API Gateway, Cognito)](#chapter-13-serverless-computing--databases-lambda-dynamodb-api-gateway-cognito)
- [Chapter 14: Serverless Architecture Case Studies](#chapter-14-serverless-architecture-case-studies)
- [Chapter 15: Choosing the Right Database](#chapter-15-choosing-the-right-database)
- [Chapter 16: Data Analytics & Big Data Pipelines](#chapter-16-data-analytics--big-data-pipelines)
- [Chapter 17: Machine Learning & GenAI Managed Services](#chapter-17-machine-learning--genai-managed-services)
- [Chapter 18: Monitoring, Auditing & Governance (CloudWatch, X-Ray, EventBridge, CloudTrail, Config)](#chapter-18-monitoring-auditing--governance-cloudwatch-x-ray-eventbridge-cloudtrail-config)
- [Chapter 19: Multi-Account Access & Identity Control](#chapter-19-multi-account-access--identity-control)
- [Chapter 20: Encryption, Secrets & Network Security](#chapter-20-encryption-secrets--network-security)
- [Chapter 21: Amazon VPC & Hybrid Networking](#chapter-21-amazon-vpc--hybrid-networking)
- [Chapter 22: Disaster Recovery & Migration](#chapter-22-disaster-recovery--migration)
- [Chapter 23: Architecture Strategies (Events, Caching, HPC, HA vs DR)](#chapter-23-architecture-strategies-events-caching-hpc-ha-vs-dr)
- [Chapter 24: Other Key AWS Services & Cost Management](#chapter-24-other-key-aws-services--cost-management)
- [Chapter 25: AWS Whitepapers & Trusted Advisor](#chapter-25-aws-whitepapers--trusted-advisor)

---

## Chapter 1: IAM Users, Policies, Roles & Global Infrastructure

### 1.1 IAM Core Concepts
- **Root Account**: Never use the root account for day-to-day operations. Lock it down with MFA, delete its access keys, and create **IAM Users** with least-privilege permissions.
- **IAM Alias**: Maps a friendly name to your AWS Account ID for sign-in URLs; an alias is not a separate AWS account.
- **MFA (Multi-Factor Authentication)**: Strongly recommended for both Root and IAM users (virtual MFA apps, hardware key fobs, or FIDO/U2F security keys).
- **IAM Groups**: Collections of IAM users. Attach permission policies to groups rather than individual users (users can belong to multiple groups; groups cannot contain other groups).
- **IAM Roles & STS**: Temporary sets of permissions assumed via **AWS STS (`AssumeRole`)** by AWS services, applications, or federated/cross-account users. Every role has both a **Permission Policy** (what it can do) and a **Trust Policy** (who can assume it).
- **IAM Permissions Boundaries**: Advanced guardrail that sets the **maximum** permissions an identity-based policy can grant to an IAM user or role (commonly used when delegating user/role creation to developers).
- **IAM Access Analyzer**: Identifies resources (S3 buckets, KMS keys, IAM roles, SQS queues, Lambda functions) shared with external entities outside your account/organization.

### 1.2 Identity-Based Policy (IAM Policy Language)
IAM policies are JSON documents attached to IAM users, groups, or roles. Explicit **Deny** always overrides any **Allow**:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowS3BucketReadWrite",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::corp-prod-data-bucket",
        "arn:aws:s3:::corp-prod-data-bucket/*"
      ]
    },
    {
      "Sid": "DenyActionsOutsideTokyoRegion",
      "Effect": "Deny",
      "NotAction": [
        "iam:*",
        "organizations:*",
        "support:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": "ap-northeast-1"
        }
      }
    }
  ]
}
```

### 1.3 AWS Global Infrastructure & Security Tools
- **Regions**: Clusters of data centers around the world. Choose a region based on **compliance/data residency, latency to users, service availability, and pricing**.
- **Availability Zones (AZs)**: Typically **3** (range: 3–6) per region. Each AZ consists of one or more discrete data centers with redundant power, networking, and connectivity, physically separated for disaster isolation and interconnected via ultra-low-latency links.
- **CLI & CloudShell Access**: Programmatic access uses **Access Keys** (Access Key ID + Secret Access Key). Never hardcode them in source code.
- **IAM Security Audit Tools**:
  - **IAM Credentials Report** *(account-level)*: Lists all account users and the status of their credentials (passwords, access keys, MFA).
  - **IAM Access Advisor** *(user-level)*: Shows service permissions granted to a user and when those services were last accessed (helps trim unused permissions).

![Summary of Chapter 1](assets/image.webp)

[↑ Back to Top](#table-of-contents)

---

## Chapter 2: EC2 Basics, Security Groups & Purchasing Options

### 2.1 EC2 Overview & AWS-to-Alibaba Cloud Mapping
**Amazon EC2 (Elastic Compute Cloud)** is AWS's core IaaS compute service ecosystem:

| AWS | Alibaba Cloud | Key Variants | Core SAA-C03 Note |
| :--- | :--- | :--- | :--- |
| **EC2** | **ECS** | On-Demand, RI/Savings Plans, Spot | Single-AZ VM; Spot gives a 2-min interruption notice. |
| **EBS** | **Cloud Disk** | `gp3`/`gp2`, `io2`, `st1`/`sc1` | AZ-bound (cross-AZ via snapshot); `gp3` decouples IOPS from size. |
| **ELB** | **SLB** | ALB (L7), NLB (L4), GWLB (L3) | ALB for HTTP/WAF; NLB for L4 low latency & static EIP per AZ. |
| **ASG** | **ESS** | EC2 Auto Scaling, App Auto Scaling | Decouples VM scaling (EC2 ASG) from PaaS scaling (App ASG). |

### 2.2 Sizing, Bootstrapping, IMDSv2 & Lifecycle
- **Configuration Options**:
  - **OS**: Linux, Windows, macOS
  - **Compute & Memory**: vCPUs and RAM
  - **Storage**: Network-attached (**EBS**, **EFS**) vs. hardware-attached (**EC2 Instance Store**)
  - **Networking**: Bandwidth, speed, Public IP / Elastic IP (default soft limit: **5 EIPs per region**), Security Groups
  - **Bootstrap Script**: **EC2 User Data** (runs **only once** at first launch as `root`).
- **EC2 Instance Metadata Service (IMDS)**: Accessible at `http://169.254.169.254/latest/meta-data/` from inside the instance (retrieves instance ID, IAM role temporary credentials, public IP). Always enforce **IMDSv2** (session-oriented, requires `PUT` token) to protect against SSRF attacks.
- **Lifecycle**:
  - **Stop vs. Terminate**: Stopping preserves the root EBS volume (you still pay for EBS storage, not EC2 compute); terminating deletes the root EBS volume by default (`DeleteOnTermination`).

### 2.3 EC2 Instance Families
Example naming convention: **`m5.2xlarge`** → `m` (instance class) · `5` (generation) · `2xlarge` (size).

| Category | Class | Key Trait | Primary Use Case |
| :--- | :--- | :--- | :--- |
| **General Purpose** | **`M`** | Balanced vCPU/RAM (1:4) | Web/app servers, microservices |
| | **`T`** | Burstable CPU + Credits | Dev/test, spiky low-traffic apps |
| | **`A`** | Legacy ARM (now `g` suffix) | ARM scale-out workloads |
| | **`Mac`** | Mac mini (Dedicated Host) | iOS/macOS Xcode builds |
| **Compute Optimized** | **`C`** | High CPU ratio (1:2) | Batch jobs, media transcoding, gaming, HPC web servers |
| **Memory Optimized** | **`R`** | High RAM ratio (1:8) | Relational DBs, Redis/Memcached, real-time analytics |
| | **`X`** | Extreme RAM (multi-TB) | SAP HANA, Spark, EDA |
| | **`U`** | Ultra-high RAM (3–32 TiB) | Massive enterprise ERP DBs |
| | **`Z`** | High clock (>4 GHz) + RAM | Per-core licensed DBs (e.g., Oracle) |
| **Storage Optimized** | **`I`** | Local NVMe SSD, high IOPS | High-frequency OLTP, NoSQL (Cassandra), OpenSearch |
| | **`D`** | Dense HDD, high throughput | Data warehouses (HDFS), log processing |
| | **`H`** | High-throughput HDD (16 TB) | MapReduce, Kafka, distributed file systems |
| **Accelerated** | **`P`** | High-end NVIDIA GPUs | DL/LLM training, HPC |
| | **`G`** | Graphics/inference GPUs | 3D rendering, ML inference |
| | **`Trn`** | AWS Trainium chips | Cost-effective AI training |
| | **`Inf`** | AWS Inferentia chips | Low-latency ML inference |
| | **`F`** | FPGA hardware | Genomics, real-time analytics |
| | **`VT`** | Video transcoder ASICs | Live 4K UHD transcoding |
| | **`DL`** | 3rd-party AI chips (Gaudi) | Specialized DL workloads |
| **HPC** | **`Hpc`** | EFA network, high bandwidth | Tightly coupled MPI (CFD, weather) |

### 2.4 Security Groups & IAM Roles on EC2
- **Security Groups (SGs)** act as virtual stateful firewalls outside the EC2 instance:
  - Contain **only `Allow` rules** (Inbound & Outbound).
  - Default: **All inbound blocked**, **all outbound allowed**.
  - **N-to-N relationship** between EC2 instances and SGs; scoped to a **Region + VPC**.
  - Can reference **IP/CIDR** or **another Security Group** (allowing traffic from any instance associated with the referenced SG).
  - Best practice: Maintain a separate SG for SSH access (or replace SSH entirely with **SSM Session Manager**).
- **Troubleshooting Tip**:
  - **Connection Timeout** → Likely a **Security Group** (or NACL/routing) issue.
  - **Connection Refused** → Traffic reached the instance; check the **application/service** itself.
- **Common Ports**: `21` (FTP), `22` (SSH/SFTP), `80` (HTTP), `443` (HTTPS), `3306` (MySQL), `3389` (RDP).
- **EC2 Instance Connect**: Browser-based SSH for Amazon Linux 2 / Ubuntu without managing local SSH keys.
- **IAM Roles for EC2**: **Never** store AWS credentials on an EC2 instance. Attach an **IAM Role** (Instance Profile) instead.

![Security Group Referencing](assets/image-1.webp)

### 2.5 EC2 Purchasing Options & IPv4 Pricing
| Purchasing Option | Commitment | Best For | Key Exam Details |
| :--- | :--- | :--- | :--- |
| **On-Demand** | Pay per second/hour | Short-term, unpredictable workloads | Highest cost, zero upfront commitment. |
| **Reserved Instances (RI)** | 1 or 3 years | Steady-state workloads (e.g., DBs) | Upfront: No / Partial / All. Scope: `Regional` or `Zonal`. **Convertible RI** allows changing family/OS/tenancy for less discount. Can sell on RI Marketplace. |
| **Savings Plans** | 1 or 3 years ($/hr) | Consistent compute spend | **Compute SP** (up to 66% off, flexible across EC2/Fargate/Lambda/Region/family) vs. **EC2 Instance SP** (up to 72% off, locked to family & region). Overage billed at On-Demand. |
| **Spot Instances** | None (market price) | Fault-tolerant, batch, stateless jobs | Steepest discount (up to 90%); **2-minute grace period** on interruption. |
| **Dedicated Host** | On-Demand / RI | Compliance & **BYOL** (per-socket/core) | Whole physical server with visibility into sockets/cores/Host ID. |
| **Dedicated Instance** | On-Demand / RI | Hardware isolation | Isolated from other AWS accounts, but **no control over Host ID** or placement. |
| **Capacity Reservation** | No discount / time lock | Guaranteed AZ capacity (e.g., Black Friday) | Reserves capacity in a specific **AZ**; pair with Regional RI or Savings Plans for billing discounts. |

![Purchasing Options Comparison](assets/image-3.webp)
![Dedicated Instances vs Dedicated Host](assets/image-2.webp)

- **Public IPv4 Pricing**: Charged at **$0.005/hour** (new accounts get 750 hrs/month free tier for EC2 only; ELB and RDS Public IPv4 have no free tier). IPv6 is free. Use **Amazon VPC IPAM** to manage IP space centrally.

#### Spot Instances & Spot Fleet Details
- If Spot price > your max price (or capacity is reclaimed) → **2-minute grace period** to stop or terminate.
- **To stop a Spot Instance**: Cancel the Spot Request first, then stop the instance (otherwise a `Persistent` request will relaunch it). `OneTime` requests do not relaunch after termination.
- **Spot Fleet** = Set of Spot Instances + optional On-Demand instances across multiple launch pools (types, OS, AZ).
  - **Strategies**: `lowestPrice`, `diversified`, `capacityOptimized`, **`priceCapacityOptimized`** *(recommended for most workloads)*.

### 2.6 EC2 Placement Groups
- **Cluster**: Packs instances close together in a **single AZ** for ultra-low latency and high network throughput, but higher failure risk. *Best for HPC and big data.*
- **Spread**: Distributes instances across distinct underlying hardware across **multiple AZs** (max **7 instances per AZ**). *Best for critical applications.*
- **Partition**: Up to **7 partitions per AZ**, each on isolated hardware, supporting up to **100s of EC2 instances** total. *Best for distributed systems like Hadoop, Kafka, HBase, Cassandra.*

[↑ Back to Top](#table-of-contents)

---

## Chapter 3: EC2 Networking & Storage (ENI, EBS, AMI, EFS)

### 3.1 Elastic Network Interface (ENI)
- A logical virtual network card in a VPC, **bound to a specific AZ**.
- Attributes: Primary private IPv4 + multiple secondary private IPv4s, one Elastic IP per private IPv4, one public IPv4, one or more Security Groups, and a MAC address.
- **Failover**: A secondary ENI can be detached and reattached to another EC2 instance in the **same AZ**.

![ENI Failover](assets/image-4.webp)

### 3.2 EC2 Hibernate, EBS, Snapshots & AMI
- **EC2 Hibernate**: Saves in-memory RAM state to the root EBS volume on stop and restores it on start for fast boot (requires encrypted root EBS volume and RAM ≤ 150 GB).
- **EBS (Elastic Block Store)**:
  - Network-attached block storage; **locked to a single AZ** (move across AZs via **Snapshots**).
  - Pre-provisioned capacity; root volume is deleted on termination by default, while secondary/detached volumes are preserved.
  - **EBS Snapshots**: Incremental backups stored in S3; can be copied across AZs and Regions.
    - **EBS Snapshot Archive**: Up to 75% lower cost, 24–72 hours to restore.
    - **Recycle Bin**: Retention rules to protect against accidental snapshot deletion.
    - **FSR (Fast Snapshot Restore)**: Instant full-performance restore (no initialization latency, expensive).
- **AMI (Amazon Machine Image)**: Region-scoped template (public, custom, or Marketplace) that can be copied across Regions.
- **EC2 Instance Store**: Physically attached NVMe/SSD storage offering ultra-high IOPS/throughput, but **ephemeral** (data lost on stop/terminate; survives reboot).

### 3.3 EBS Volume Types & Encryption
- **SSD Volumes** *(only SSDs can be boot volumes)*:
  - **`gp3`** *(recommended)*: Baseline **3,000 IOPS** and **125 MB/s** included free regardless of size; IOPS (up to 16,000) and throughput (up to 1,000 MB/s) scale independently.
  - **`gp2`**: Baseline scales with size (3 IOPS/GB, min 100, max 16,000 IOPS).
  - **`io1` / `io2` Block Express**: Highest IOPS (up to 256,000 on `io2` Block Express) and sub-ms latency for mission-critical DBs. Supports **EBS Multi-Attach** (up to **16** EC2 instances in the same AZ; requires cluster-aware file system like GFS2/OCFS2).
- **HDD Volumes**:
  - **`st1`**: Throughput-optimized HDD for frequent, sequential workloads (big data, Kafka, log processing; up to 500 MB/s).
  - **`sc1`**: Cold HDD for infrequently accessed data (lowest cost; up to 250 MB/s).
- **EBS Encryption**: Uses **AWS KMS (AES-256)**. To encrypt an unencrypted volume: create a snapshot → copy snapshot with encryption enabled → create a new encrypted volume from the encrypted snapshot → attach to EC2.

![Summary of EBS](assets/image-5.webp)

### 3.4 Amazon EFS (Elastic File System)
- Managed **NFSv4.1** network file system; **Linux-only** (not Windows).
- **Cross-AZ**: Can be mounted concurrently by thousands of EC2 instances, ECS/Fargate tasks, and Lambda functions across multiple AZs.
- **Performance Modes**: **General Purpose** *(default, low latency for web/CMS)* vs. **Max I/O** *(higher latency, massive parallel throughput)*.
- **Throughput Modes**: **Bursting** *(scales with size)*, **Provisioned** *(fixed MB/s independent of size)*, **Elastic** *(auto-scales for unpredictable workloads)*.
- **Storage Classes & Lifecycle**: **EFS Standard** + **EFS Infrequent Access (IA)** + **EFS Archive**; use Lifecycle Management to auto-move files after N days (e.g., 30 days) for up to 92% cost savings.
- Access controlled via **Security Groups** on EFS mount targets and **IAM / EFS Access Points** (POSIX permissions).

![Summary of EFS](assets/image-6.webp)

[↑ Back to Top](#table-of-contents)

---

## Chapter 4: High Availability & Scalability (ELB & ASG)

### 4.1 Elastic Load Balancing (ELB)
Integrates natively with EC2, ASG, ECS, ACM, CloudWatch, Route 53, AWS WAF, and Global Accelerator.

- **CLB (Classic Load Balancer – L4/L7)**: Legacy; HTTP/HTTPS/TCP/SSL.
- **ALB (Application Load Balancer – L7)**: HTTP/HTTPS/WebSocket/gRPC. Ideal for microservices and containers; routes based on **URL path, hostname, query string, or HTTP headers**. Targets: EC2 instances, IP addresses, **Lambda functions**, ECS tasks.
  ![ALB Overview](assets/image-7.webp)
  ![ALB Routing](assets/image-8.webp)
- **NLB (Network Load Balancer – L4)**: TCP/TLS/UDP. Ultra-low latency, handles millions of req/sec, provides **1 static Elastic IP per AZ** (ideal for firewall whitelisting & **AWS PrivateLink**); can sit in front of an ALB.
  ![NLB Overview](assets/image-9.webp)
  ![NLB Architecture](assets/image-10.webp)
- **GWLB (Gateway Load Balancer – L3)**: IP protocol (`GENEVE` port 6081). Transparently routes traffic through 3rd-party virtual security appliances (firewalls, IDS/IPS, DPI).
  ![GWLB Architecture](assets/image-11.webp)

#### Key ELB Features
- **Sticky Sessions (Session Affinity)**: Supported on CLB, ALB, and NLB (not GWLB). CLB/ALB use cookies (`AWSALB` duration-based cookies or application-based custom cookies).
- **Cross-Zone Load Balancing**:
  - **ALB**: Enabled by default, **no** cross-AZ data transfer charge.
  - **NLB / GWLB**: Disabled by default; cross-AZ data transfer is **charged** when enabled.
  ![Cross-Zone Load Balancing](assets/image-12.webp)
- **SSL/TLS & SNI (Server Name Indication)**:
  - Attach CA certificates (via ACM) to encrypt traffic in flight.
  - **SNI** allows hosting **multiple SSL certificates on a single load balancer** for different domains (supported on **ALB, NLB, and CloudFront**).
  ![SNI Diagram](assets/image-13.webp)
- **Connection Draining (Deregistration Delay)**: Allows in-flight requests to finish (default 300s) before an unhealthy or deregistering instance is removed.

### 4.2 Auto Scaling Groups (ASG)
![ASG Overview](assets/image-14.webp)

- **Scaling Policies**:
  - **Dynamic**: **Target Tracking** *(simplest, e.g., keep CPU at 40%)*, **Step Scaling**, **Simple Scaling**.
  - **Scheduled**: Scale based on predictable time patterns.
  - **Predictive**: ML-based forecasting of future traffic.
- **Common Metrics**: `CPUUtilization`, `RequestCountPerTarget`, `NetworkIn`/`NetworkOut`, or custom CloudWatch metrics (e.g., SQS queue depth).
- **Warm Pools**: Pre-initialized EC2 instances (in `Stopped` or `Running` state) that join the ASG much faster during scale-out events.
- **Termination Policy**: Default balances AZs first, then terminates the instance with the oldest Launch Template/Configuration.
- **Default Cooldown**: 300 seconds (5 minutes). Use pre-baked AMIs for faster instance boot times.

[↑ Back to Top](#table-of-contents)

---

## Chapter 5: Relational Databases & Caching (RDS, Aurora, ElastiCache)

### 5.1 Amazon RDS
- Managed PaaS supporting **PostgreSQL, MySQL, MariaDB, Oracle, IBM Db2, SQL Server, and Aurora**.
- **RDS Storage Options**:
  - **`gp2`** (General Purpose SSD): 20 GiB – 64 TiB; 3 IOPS/GiB (baseline 100–16,000 IOPS, bursts to 3,000).
  - **`gp3`** (General Purpose SSD): Baseline **3,000 IOPS** and **125 MB/s** included (scales independently up to 64,000 IOPS).
  - **`io1` / `io2`** (Provisioned IOPS SSD): Mission-critical OLTP needing > 16,000–256,000 IOPS and consistent sub-ms latency.
  - Supports **Storage Auto Scaling (SAS)** (automatically expands storage when free space drops below threshold).
- **RDS Custom**: Grants underlying OS and EC2 access for legacy/custom DB requirements (Oracle, SQL Server).
- **IAM DB Authentication**: Authenticate to MySQL/PostgreSQL/Aurora using IAM roles/tokens (valid 15 min) instead of database passwords.

#### Read Replicas vs. Multi-AZ
| Feature | RDS Read Replicas | RDS Multi-AZ |
| :--- | :--- | :--- |
| **Purpose** | **Read Scalability** (analytics, reporting) | **High Availability / Disaster Recovery** |
| **Replication** | **Asynchronous** | **Synchronous** |
| **Scope** | Same AZ, Cross-AZ, or **Cross-Region** | **Same Region** (Cross-AZ) |
| **Max Replicas** | Up to **15** | 1 Standby (or Multi-AZ DB Cluster with 2 readable standbys) |
| **Endpoint** | Separate read-only endpoints | Single DNS endpoint with automatic failover |
| **Network Cost** | Free within same region | Free replication |
| **Conversion** | Can be promoted to standalone DB | Zero-downtime modify from Single-AZ to Multi-AZ |

### 5.2 Amazon Aurora
- AWS cloud-native SQL engine (MySQL & PostgreSQL compatible); **HA-native** (up to 5x faster than MySQL, 3x faster than PostgreSQL).
- **Storage Architecture**: Stores **6 copies across 3 AZs** (needs **4/6** for writes, **3/6** for reads), self-healing peer-to-peer replication striped across hundreds of volumes (auto-scales in 10 GB increments up to **128 TiB**).
- **Aurora Storage Options**:

| Storage Configuration | Billing Model | Best For |
| :--- | :--- | :--- |
| **Aurora Standard** *(default)* | Pay per GB-month + **per-million I/O requests** | Low-to-moderate I/O workloads (I/O < 25% of total DB bill) |
| **Aurora I/O-Optimized** | ~30% higher compute/storage price, **$0 I/O charges** | I/O-intensive workloads (when I/O > 25% of total Aurora spend; predictable billing) |
- **Cluster Topology**: 1 Writer (Master) + up to **15 Read Replicas** behind cluster (writer) and reader (load-balanced) endpoints.
- **Advanced Aurora Features**:
  - **Auto Scaling**: Dynamically adds/removes Aurora Read Replicas.
  ![Aurora Auto Scaling](assets/image-15.webp)
  - **Custom Endpoints**: Group specific Aurora replicas for dedicated workloads (e.g., analytics on larger instances).
  ![Aurora Custom Endpoints](assets/image-17.webp)
  - **Aurora Serverless v2**: Scales compute capacity in fine-grained increments (ACUs) within milliseconds for spiky/unpredictable workloads.
  - **Aurora Backtrack**: Rewinds the database in-place to a prior point in time (e.g., after an accidental `DROP TABLE`) **without restoring from a backup**.
  - **Global Aurora**: 1 Primary Region (Read/Write) + up to **5 Secondary Regions** (Read-only, up to 16 instances each); typical cross-region replication **< 1 second**; RPO ~1s, RTO <1 min.
  - **Aurora Machine Learning**: Call SageMaker/Comprehend directly via SQL queries.
  ![Aurora Machine Learning](assets/image-18.webp)

### 5.3 Backups, Restore, Cloning & Security
- **Automated Backups**: Daily snapshots + transaction logs every 5 minutes (retention: **1–35 days**), enabling Point-in-Time Recovery (PITR).
- **Manual Snapshots**: Retained indefinitely until deleted (tip: snapshot + delete idle RDS to save cost).
- **Restore from S3**: Backup on-premises MySQL (use **Percona XtraBackup** for Aurora MySQL) to S3 and restore directly to RDS/Aurora.
- **Aurora Database Cloning**: Uses **Copy-on-Write** protocol — faster and more space-efficient than snapshot restore for staging/testing.
- **Security & RDS Proxy**:
  ![RDS & Aurora Security](assets/image-19.webp)
  - **RDS Proxy**: Serverless connection pooler that reduces DB connection overhead (ideal for **AWS Lambda**). Must reside in a **private subnet** and can enforce **IAM Authentication** + Secrets Manager.
  ![RDS Proxy](assets/image-20.webp)

### 5.4 Amazon ElastiCache (Redis vs. Memcached)
Managed in-memory caching for offloading RDS reads, storing user sessions, or building real-time leaderboards.

| Feature | Amazon ElastiCache for Redis | Amazon ElastiCache for Memcached |
| :--- | :--- | :--- |
| **Multi-AZ & Auto Failover** | **Yes** (Read Replicas + Automatic Failover) | **No** (sharded, no replication) |
| **Data Persistence & Backups** | **Yes** (AOF / RDB snapshots & restore) | **No** |
| **Data Types** | Rich (Strings, Lists, Sets, **Sorted Sets** for leaderboards) | Simple Key-Value strings only |
| **Multi-Threaded** | Single-threaded core (Cluster Mode scales out) | **Yes** (multi-threaded) |
| **Security** | **Redis AUTH**, IAM Auth, TLS encryption | SASL auth |

![ElastiCache Overview](assets/image-21.webp)
![Redis Real-Time Leaderboard](assets/image-22.webp)

[↑ Back to Top](#table-of-contents)

---

## Chapter 6: DNS & Traffic Routing (Route 53)

![DNS Domain Hierarchy](assets/image-23.webp)

### 6.1 Route 53 Fundamentals
- Fully managed, authoritative DNS, domain registrar, and health-checking service — the only AWS service with a **100% SLA**.
- **Record Types**:
  - **`A`**: Hostname → IPv4
  - **`AAAA`**: Hostname → IPv6
  - **`CNAME`**: Hostname → Hostname (cannot be used on Root/Apex domain)
  - **`NS`**: Name Servers for a Hosted Zone
- **Hosted Zones**: **Public** (internet traffic) or **Private** (internal VPC traffic).
- **TTL (Time to Live)**: Duration clients cache DNS results before re-querying Route 53. Mandatory for all records **except Alias**.
- **CNAME vs. Alias**:
  - **Alias** maps a hostname (including **Root/Zone Apex**, e.g., `example.com`) directly to an AWS resource (ELB, CloudFront, S3 website, API Gateway, Elastic Beanstalk — **not** EC2 DNS names or RDS/Aurora). Alias queries to AWS resources are **free**.

### 6.2 Route 53 Routing Policies
| Policy | Behavior |
| :--- | :--- |
| **Simple** | Routes to a single resource (or multiple IPs randomly); **no health checks**. |
| **Weighted** | Splits traffic by percentage weights (records must share name and type; weight `0` stops traffic to that record). |
| **Latency-based** | Routes users to the AWS Region with the lowest network latency. |
| **Failover** | Active-Passive failover using Primary and Secondary records + Health Checks. |
| **Geolocation** | Routes based on user's geographic location (requires a **Default** fallback record). |
| **Geoproximity** | Routes based on user/resource location with an adjustable **Bias** value (`-99` to `+99`). |
| **IP-based** | Routes based on client CIDR blocks to optimize performance or cost. |
| **Multi-Value** | Returns up to 8 healthy records for client-side load balancing (not a replacement for ELB). |

### 6.3 Health Checks & Hybrid DNS
- **Health Checks**: Only monitor **public** endpoints. If **< 18%** of global health checkers report healthy, the endpoint is marked unhealthy.
- **Calculated Health Checks**: Combine multiple child health checks into a parent health check (OR / AND / M-of-N).
- **Monitoring Private Endpoints**: Create a **CloudWatch Metric/Alarm** inside the VPC and link a Route 53 Health Check to that alarm.
- **Route 53 Resolver (Hybrid DNS)**:
  - **Inbound Endpoint**: Allows on-premises DNS servers to resolve AWS Private Hosted Zones over VPN/Direct Connect.
  - **Outbound Endpoint**: Allows AWS VPCs to forward DNS queries to on-premises DNS servers.

[↑ Back to Top](#table-of-contents)

---

## Chapter 7: Classic Solutions Architecture & Elastic Beanstalk

- **Classic Multi-Tier Web Architecture**: Route 53 → ELB (Multi-AZ) → EC2 + ASG (Stateless) → RDS/Aurora (Multi-AZ) + ElastiCache.
- **AWS Elastic Beanstalk**: Developer-centric PaaS that automates provisioning of EC2, ELB, ASG, and RDS. **Beanstalk itself is free** (you pay only for underlying resources).
  - **Web Server Tier**: Handles HTTP requests behind an ELB.
  - **Worker Tier**: Processes background jobs by polling an **SQS queue**.
  - **Deployment Modes**: All at once, Rolling, Rolling with additional batch, Immutable, Blue/Green (via CNAME swap).

![Elastic Beanstalk Overview](assets/image-24.webp)
![Elastic Beanstalk Components](assets/image-25.webp)
![Elastic Beanstalk Web Tier](assets/image-26.webp)
![Elastic Beanstalk Worker Tier](assets/image-27.webp)

[↑ Back to Top](#table-of-contents)

---

## Chapter 8: Amazon S3 Storage & Security

### 8.1 S3 Basics & Consistency
- **Regional service** with globally unique bucket names; objects consist of a **Key** (`prefix + object name`), Value (up to **5 TB**; use **Multipart Upload** for > 100 MB, required > 5 GB), Metadata, Tags, and Version ID.
- **Strong Read-After-Write Consistency**: Immediately after a `PUT` (new or overwrite) or `DELETE`, all reads return the latest state.
- Supports **Static Website Hosting** directly over HTTP.
- **Versioning**: Protects against accidental overwrites and deletions (deletions add a Delete Marker).

### 8.2 S3 Security & Bucket Policies
- **User-based**: IAM Policies (what an IAM user/role can do).
- **Resource-based**: S3 Bucket Policies (JSON, supports cross-account and public access), Object/Bucket ACLs (legacy, disabled by default).
- **S3 Block Public Access**: Account-level and bucket-level safety net to prevent accidental public exposure.

![S3 Security](assets/image-28.webp)
![S3 Bucket Policies](assets/image-29.webp)

### 8.3 Replication (CRR & SRR)
- Requires **Versioning enabled** on both source and destination buckets; replication is **asynchronous**.
- **CRR (Cross-Region Replication)**: Compliance, lower-latency regional access, cross-account backups.
- **SRR (Same-Region Replication)**: Log aggregation, live sync between prod and dev/test accounts.
- Replication only applies to **new** objects; use **S3 Batch Replication** for existing objects. Delete markers are not replicated by default (can be enabled).

### 8.4 S3 Storage Classes, Lifecycle & Glacier Restore
- **Standard** → **Standard-IA** *(min 30 days)* → **One Zone-IA** *(min 30 days, single AZ)* → **Glacier Instant Retrieval** *(ms retrieval, min 90 days)* → **Glacier Flexible Retrieval** *(min 90 days; restore: Expedited 1–5 min, Standard 3–5 hrs, Bulk 5–12 hrs)* → **Glacier Deep Archive** *(min 180 days; restore: Standard 12 hrs, Bulk 48 hrs)*.
- **Intelligent-Tiering**: Automatically moves objects between Frequent, Infrequent, and Archive Instant tiers based on access patterns (small monthly monitoring fee, **no retrieval fees**).
- **S3 Express One Zone**: Single-AZ high-performance tier with single-digit millisecond latency (up to 10x faster than S3 Standard).
- **S3 Lifecycle Rules**: **Transition actions** (move to cheaper storage class) and **Expiration actions** (auto-delete objects/old versions/incomplete multipart uploads).
- **Requester Pays**: Shifts data transfer and request costs from the bucket owner to the requester (requester must be authenticated).

![S3 Storage Classes Part 1](assets/image-30.webp)
![S3 Storage Classes Part 2](assets/image-31.webp)
![S3 Storage Classes Summary](assets/image-32.webp)
![S3 Express One Zone](assets/image-33.webp)
![S3 Lifecycle Rules](assets/image-34.webp)

### 8.5 Events, Performance, Batch & Storage Lens
- **S3 Event Notifications**: Trigger **SNS, SQS, or Lambda** on object events, or send all events to **Amazon EventBridge** for advanced filtering across 18+ targets.
  ![S3 Event Notifications](assets/image-35.webp)
- **Performance Optimization**:
  - **Baseline**: 3,500 PUT/COPY/POST/DELETE and 5,500 GET/HEAD requests per second **per prefix**.
  - **Uploads**: Multipart upload + parallel threads.
  - **Downloads**: Byte-range fetches + **S3 Transfer Acceleration** (uses CloudFront edge locations) or CloudFront caching.
- **S3 Batch Operations**: Perform bulk actions (copy, tag, encrypt, restore, invoke Lambda) across millions/billions of objects in one job.
  ![S3 Batch Operations](assets/image-36.webp)
- **S3 Storage Lens**: Organization-wide analytics dashboard covering Summary, Cost Optimization, Data Protection, Access Management, Event, Performance, Activity, and Detailed Status Code metrics.
  ![S3 Storage Lens](assets/image-37.webp)

### 8.6 Encryption, CORS & Advanced Features
- **Server-Side Encryption**:
  - **SSE-S3** *(default)*: AES-256 managed by AWS (`x-amz-server-side-encryption: AES256`).
  - **SSE-KMS**: Keys managed in AWS KMS with CloudTrail audit trails (subject to KMS API throttling limits; enable **S3 Bucket Keys** to reduce KMS costs by up to 99%).
  - **SSE-C**: Customer-provided keys; **HTTPS is mandatory**.
- **Client-Side Encryption**: Encrypted before upload using client SDKs.
- **Encryption in Transit**: SSL/TLS enforced via bucket policy (`aws:SecureTransport: false` → `Deny`).

![Object Encryption Overview](assets/image-38.webp)
![SSE Comparison](assets/image-39.webp)
![Client-Side Encryption](assets/image-40.webp)
![Force Encryption in Transit](assets/image-41.webp)

- **CORS (Cross-Origin Resource Sharing)**: Browser security mechanism (`Origin = scheme + host + port`). Browsers send an `OPTIONS` preflight request; the target S3 bucket must return `Access-Control-Allow-Origin` (ACAO).
  ![CORS Diagram 1](assets/image-42.webp)
  ![CORS Diagram 2](assets/image-43.webp)
- **Other S3 Features**:
  - **MFA Delete**: Requires MFA (Root account only) to permanently delete object versions or disable versioning.
  - **S3 Server Access Logs**: Logs requests to another S3 bucket in the **same region**.
  - **Pre-Signed URLs**: Grant temporary, time-limited access to private S3 objects.
  - **Glacier Vault Lock & S3 Object Lock (WORM)**: Enforce write-once-read-many compliance (**Governance Mode** vs. **Compliance Mode**; requires versioning for Object Lock).
  ![S3 Object Lock](assets/image-44.webp)
  - **S3 Access Points** & **S3 Object Lambda**: Simplify per-team bucket permissions and transform objects on the fly during GET requests.
  ![S3 Access Point 1](assets/image-45.webp)
  ![S3 Access Point 2](assets/image-46.webp)
  ![S3 Object Lambda Access Point](assets/image-47.webp)

[↑ Back to Top](#table-of-contents)

---

## Chapter 9: CloudFront CDN & Global Accelerator

### 9.1 Amazon CloudFront
- **Origins**:
  - **S3 Buckets**: Secure private S3 origins using **OAC (Origin Access Control)** *(replaces legacy OAI; supports SSE-KMS)* so users can only access S3 through CloudFront.
  - **VPC Origins**: Private ALB/NLB/EC2 without public IPs.
  - **Custom HTTP Origins**: Any HTTP/HTTPS backend.
- **How It Works**: Edge locations cache content closer to users before hitting the origin.
  ![CloudFront High Level](assets/image-48.webp)
- **CloudFront vs. S3 CRR**:
  - **CloudFront**: Global edge caching; ideal for **static content** accessed worldwide.
  - **S3 CRR**: No caching, read-only replicas; ideal for **dynamic content** needed at low latency in a few specific regions.
- **Signed URLs vs. Signed Cookies**:
  - **Signed URL**: Access to **one** individual file (e.g., private video download).
  - **Signed Cookie**: Access to **multiple** restricted files without changing URLs (e.g., paid subscriber site).
- **Field-Level Encryption**: Encrypts sensitive POST fields (e.g., credit card numbers) at the Edge using an asymmetric public key so only the backend with the private key can decrypt them.
- **Pricing**: Data transfer out varies by edge location geographic Price Class (`PriceClass_All`, `200`, `100`).
  ![CloudFront Pricing](assets/image-49.webp)
- **Cache Invalidation**: Force-refresh cached objects across edge locations before TTL expires (`/*` or specific paths).
  ![CloudFront Cache Invalidation](assets/image-50.webp)

### 9.2 AWS Global Accelerator
- **Unicast vs. Anycast IP**: Unicast = 1 server per IP; **Anycast** = multiple edge locations share the same IP, routing clients to the nearest healthy edge.
- Provides **2 globally fixed static Anycast IPs** that route traffic over the AWS backbone directly to Elastic IPs, EC2 (public or private), ALB, or NLB.
- **Benefits**: Consistent performance (no DNS cache lag), sub-minute cross-region failover (< 30s), only 2 static IPs to whitelist, built-in **AWS Shield** DDoS protection.

![Global Accelerator Overview](assets/image-51.webp)
![CloudFront vs Global Accelerator](assets/image-52.webp)

| Use Case / Exam Requirement | Preferred Service | Key Reason |
| :--- | :--- | :--- |
| **Static Content Delivery** (images, videos, JS/CSS caching) | **Amazon CloudFront** | Global edge caching reduces latency and origin bandwidth costs |
| **Dynamic HTTP/HTTPS API Acceleration & S3 Protection** | **Amazon CloudFront** | Edge TLS termination + persistent connections over AWS backbone; native S3 OAC & edge AWS WAF |
| **Non-HTTP/HTTPS Protocols** (gaming UDP, VoIP, IoT MQTT) | **AWS Global Accelerator** | Operates at L3/L4 with native **TCP / UDP** support (CloudFront only supports L7 HTTP/HTTPS) |
| **Compliance / Firewall IP Whitelisting** (permanent static IPs) | **AWS Global Accelerator** | Provides **2 globally fixed static Anycast IPs** (CloudFront edge IPs change dynamically) |
| **Cross-Region Sub-Minute Failover** (bypass DNS caching) | **AWS Global Accelerator** | Instant BGP Anycast rerouting to healthy Regions (< 30s), unaffected by DNS TTL caching |
| **Accelerating Private EC2 Instances** (without public IPs) | **AWS Global Accelerator** | Routes public edge traffic directly to private-subnet EC2 instances inside a VPC |

[↑ Back to Top](#table-of-contents)

---

## Chapter 10: Hybrid Storage & Data Migration

### 10.1 AWS Snow Family
- Portable, rugged devices for edge computing and offline petabyte-scale data migration into AWS (**Snowcone**, **Snowball Edge Storage Optimized**, **Snowball Edge Compute Optimized**).
- **Snowball to Glacier**: Snowball **cannot** import directly to Glacier — import to **S3** first, then use **S3 Lifecycle policies** to transition to Glacier.

![Snowball Overview 1](assets/image-53.webp)
![Snowball Overview 2](assets/image-54.webp)
![Snowball Edge](assets/image-55.webp)

### 10.2 Amazon FSx (Managed Third-Party File Systems)
- **FSx for Windows File Server**: Supports SMB, NTFS, Active Directory, DFS; **can also be mounted on Linux EC2**.
  ![FSx for Windows](assets/image-56.webp)
- **FSx for Lustre**: High-performance parallel file system for **HPC and Machine Learning**; integrates natively with S3 (lazy-loads S3 objects and writes results back to S3).
  ![FSx for Lustre](assets/image-57.webp)
- **FSx for NetApp ONTAP**: Highest protocol compatibility (NFS, SMB, iSCSI), snapshots, cloning, compression, deduplication.
  ![FSx for NetApp ONTAP](assets/image-59.webp)
- **FSx for OpenZFS**: Managed ZFS file system for Linux workloads (up to 1M+ IOPS, point-in-time snapshots).
  ![FSx for OpenZFS](assets/image-60.webp)
- **Deployment Options**: **Scratch** (high-burst temporary single-AZ, no replication) vs. **Persistent** (long-term, replicated within the same AZ).
  ![FSx Scratch vs Persistent](assets/image-58.webp)
  ![FSx Summary](assets/image-61.webp)

### 10.3 Storage Gateway, Transfer Family & DataSync
- **AWS Storage Gateway**: Bridges on-premises environments to AWS cloud storage (deployed on-premises as VM/hardware appliance):
  - **S3 File Gateway**: NFS/SMB access backed by S3 with local caching.
    ![S3 File Gateway](assets/image-62.webp)
  - **Volume Gateway**: iSCSI block storage backed by EBS snapshots (Cached or Stored modes).
    ![Volume Gateway](assets/image-63.webp)
  - **Tape Gateway**: Virtual Tape Library (VTL) backed by S3 and Glacier.
  ![Storage Gateway Summary](assets/image-64.webp)
- **AWS Transfer Family**: Managed FTP, FTPS, and SFTP service directly into **S3 or EFS** (for legacy FTP clients rather than S3 API).
- **AWS DataSync**: Automated, high-speed scheduled data transfer between on-premises/other clouds and AWS (or AWS-to-AWS). Preserves file permissions and metadata. For offline locations without network connectivity, use **Snowcone** with DataSync pre-installed.
  ![AWS DataSync](assets/image-66.webp)

### 10.4 Storage Services Comparison
![Storage Comparison](assets/image-67.webp)

[↑ Back to Top](#table-of-contents)

---

## Chapter 11: Decoupling & Messaging (SQS, SNS, Kinesis, MQ)

### 11.1 Amazon SQS (Simple Queue Service)
![SQS Overview](assets/image-68.webp)
- Used to **decouple** producers and consumers:
  - Unlimited throughput and unlimited messages in queue.
  - Retention: **4 days default** (1 minute to **14 days** max); max message size **256 KB** (use Extended Client Library with S3 for larger payloads up to 2 GB).
  - **Standard Queue**: At-least-once delivery (possible duplicates, best-effort ordering).
  - **FIFO Queue**: Exact ordering (`MessageGroupId`) and deduplication (300 msg/s without batching, 3,000 msg/s with batching; up to 70,000+ with high-throughput mode).
- **Key SQS Mechanics**:
  - **Visibility Timeout**: Period (default **30s**, max **12 hours**) a message is invisible to other consumers while being processed. If not deleted before timeout, it reappears in the queue.
  - **Dead-Letter Queue (DLQ)**: Captures messages that fail processing after `maxReceiveCount` attempts for debugging.
  - **Delay Queues**: Postpones delivery of new messages for up to **15 minutes**.
  - **Long Polling (`WaitTimeSeconds` 1–20s)**: Reduces empty API responses and lowers cost.
  ![SQS Polling](assets/image-69.webp)
  ![SQS with ASG](assets/image-70.webp)
- **Scaling with ASG**: Scale EC2 ASG based on CloudWatch metric `ApproximateNumberOfMessagesVisible`.
- **Write Buffering**: Use SQS in front of RDS/DynamoDB to absorb traffic spikes and prevent database write drops.
  ![SQS as Write Buffer](assets/image-71.webp)

### 11.2 Amazon SNS (Simple Notification Service)
- Pub/Sub messaging: **1 Publisher → many Subscribers** (SQS, Lambda, HTTP/S, Email, SMS, Mobile Push).
  ![SNS Overview](assets/image-72.webp)
  ![SNS Integrations](assets/image-73.webp)
- **SNS + SQS Fan-Out Pattern**: Publish once to SNS, deliver reliably to multiple independent SQS queues (also supports **SNS FIFO → SQS FIFO**).
- **Message Filtering**: JSON filter policies let subscribers receive only matching messages.
  ![SNS Message Filtering](assets/image-74.webp)

### 11.3 Amazon Kinesis & Amazon MQ
- **Kinesis Data Streams**: Real-time streaming data ingestion and storage; retention **24 hours default** (up to **365 days**; data cannot be deleted early).
  - **Shard Capacity**: Each shard supports **1 MB/sec (or 1,000 records/sec) write** and **2 MB/sec read** (shared across consumers; use **Enhanced Fan-Out** for dedicated 2 MB/sec per consumer).
  - **Capacity Modes**: **Provisioned** (manual shard count) vs. **On-Demand** (auto-scales shards).
  ![Kinesis Data Streams](assets/image-75.webp)
  ![Kinesis Details](assets/image-76.webp)
- **Amazon Data Firehose**: Near-real-time managed delivery service that buffers, optionally transforms (via Lambda), and batch-writes streams to S3, Redshift, OpenSearch, or 3rd-party destinations (no shard management, pay for data volume).
  ![Data Firehose](assets/image-77.webp)
  ![Firehose Architecture](assets/image-78.webp)
- **SQS vs. SNS vs. Kinesis**:
  ![SQS vs SNS vs Kinesis](assets/image-79.webp)
- **Amazon MQ**: Managed message broker for **RabbitMQ / ActiveMQ** when migrating legacy apps using open protocols (AMQP, MQTT, STOMP, OpenWire) instead of proprietary SQS/SNS APIs (supports Active/Standby Multi-AZ).
  ![Amazon MQ](assets/image-80.webp)

[↑ Back to Top](#table-of-contents)

---

## Chapter 12: Containers on AWS (ECS, ECR, EKS, App Runner)

- **Amazon ECS (Elastic Container Service)**:
  - **EC2 Launch Type**: You provision and manage underlying EC2 instances (ECS Agent runs on each EC2).
  - **Fargate Launch Type**: **Serverless** containers — AWS manages the underlying infrastructure; pay per vCPU/RAM of each task.
  ![ECS Launch Types](assets/image-81.webp)
- **IAM Roles for ECS**: **Task Execution Role** (used by ECS agent/Fargate to pull ECR images & push logs to CloudWatch) vs. **Task Role** (used by the application inside the container to access S3/DynamoDB/SQS).
- **Load Balancing & Storage**: Integrates with ALB (recommended, supports dynamic host port mapping) and NLB (high throughput / PrivateLink). Supports **EFS** volumes (Fargate + EFS = fully serverless stateful containers).
- **Scaling**:
  - **ECS Service Auto Scaling**: Scales task count using Application Auto Scaling.
  - **ECS Cluster Capacity Providers (CCP)**: Automatically scales underlying EC2 instances (or Fargate Spot) based on task demand (e.g., triggered by SQS backlog).
- **EventBridge Integration**: Trigger scheduled/cron ECS tasks or react to S3 uploads / task state failures (alert via SNS).
  ![Serverless Image Processing with ECS](assets/image-82.webp)
- **Amazon ECR**: Managed private Docker container registry (supports lifecycle policies, cross-region replication, image vulnerability scanning).
- **Amazon EKS**: Managed Kubernetes control plane for teams standardizing on K8s (supports EC2 Managed Node Groups and Fargate).
- **AWS App Runner**: Fully managed service to deploy web apps/APIs directly from source code or ECR images with zero infrastructure setup.
- **AWS App2Container (A2C)**: CLI tool to containerize legacy `.NET` and `Java` applications into Docker containers.

[↑ Back to Top](#table-of-contents)

---

## Chapter 13: Serverless Computing & Databases (Lambda, DynamoDB, API Gateway, Cognito)

### 13.1 AWS Lambda
![Serverless Overview](assets/image-83.webp)
![AWS Lambda](assets/image-84.webp)
![Lambda Integrations](assets/image-85.webp)

- **Regional Limits**:
  - **Execution**: RAM `128 MB – 10 GB` (CPU scales linearly with RAM) · Max timeout `900s (15 min)` · Env vars `4 KB` · `/tmp` ephemeral disk `512 MB – 10 GB` · Default account concurrency `1,000`.
  - **Deployment**: Max zipped package `50 MB` · Max unzipped `250 MB` (or up to **10 GB** as container image).
- **Concurrency & Cold Starts**:
  - **Reserved Concurrency**: Caps max concurrency for a function AND guarantees it has that capacity. Throttled async invocations queue up to **6 hours**; sync returns `429`.
  - **Provisioned Concurrency**: Keeps execution environments warm to eliminate cold starts.
  - **SnapStart**: Pre-initializes functions (Java/Python/.NET) and snapshots memory/disk state for sub-second startup.
- **Lambda Features**:
  - **Lambda Layers**: Share common libraries/dependencies across multiple Lambda functions.
  - **Lambda Destinations**: Route async invocation results (Success or Failure) to SQS, SNS, Lambda, or EventBridge (preferred over DLQ for async).
  - **Event Source Mapping (ESM)**: Lambda polls **SQS, Kinesis, DynamoDB Streams, MSK** and invokes your function in batches.
- **Edge Compute**:
  - **CloudFront Functions**: Lightweight JS at edge locations (viewer req/resp, <1 ms, URL rewrites/headers, no network/filesystem access).
  - **Lambda@Edge**: Full Node.js/Python at Regional Edge Caches (all 4 CloudFront events, complex logic/network/AWS SDK calls).
  ![CloudFront + Lambda@Edge](assets/image-86.webp)
  ![CloudFront Functions](assets/image-87.webp)
  ![Lambda@Edge](assets/image-88.webp)
  ![CloudFront Functions vs Lambda@Edge](assets/image-89.webp)
- **Lambda in VPC & Databases**:
  - By default, Lambda runs outside your VPC (needs internet/NAT to reach public endpoints, cannot reach private VPC resources). To access private VPC resources, attach VPC ID + Subnets + Security Groups (creates an ENI via Hyperplane).
  ![Lambda in VPC](assets/image-90.webp)
  - Use **RDS Proxy** (private subnet) to pool connections from Lambda to RDS/Aurora.
  - **Invoking Lambda from RDS/Aurora**: Trigger Lambda directly from DB stored procedures/queries (unlike RDS Event Notifications, which only emit infrastructure events without row data).
  ![Invoke Lambda from DB](assets/image-91.webp)

### 13.2 Amazon DynamoDB
![DynamoDB Overview](assets/image-92.webp)
- Fully managed, multi-AZ **NoSQL** key-value and document database; max item size **400 KB**; schema-less attributes.
- **Capacity Modes**: **Provisioned** (RCU/WCU + Auto Scaling) vs. **On-Demand** (pay per request, unpredictable spikes).
  ![DynamoDB R/W Capacity](assets/image-93.webp)
- **Secondary Indexes**:
  - **LSI (Local Secondary Index)**: Same Partition Key, different Sort Key; must be created **at table creation** (max 5 per table).
  - **GSI (Global Secondary Index)**: Different Partition Key (and optional Sort Key); can be **added/modified anytime** (has its own RCU/WCU).
- **Optimistic Locking**: Conditional writes using a version attribute to prevent concurrent overwrites without locking rows.
- **DAX (DynamoDB Accelerator)**: Microsecond-latency in-memory cache for read-heavy DynamoDB workloads.
  ![DynamoDB DAX](assets/image-94.webp)
- **DynamoDB Streams**: Ordered log of item-level changes (24h retention; triggers Lambda or EventBridge Pipes).
  ![DynamoDB Streams](assets/image-95.webp)
- **Global Tables**: Multi-region, active-active replication (requires DynamoDB Streams enabled).
- **TTL (Time to Live)**: Automatically expires and deletes items (e.g., user sessions) within ~48 hours at no extra WCU cost.
- **PITR (Point-in-Time Recovery)** & **S3 Export/Import**: Continuous backups up to 35 days; export/import directly to/from S3 without consuming table RCU/WCU.
  ![DynamoDB PITR](assets/image-96.webp)
  ![DynamoDB and S3](assets/image-97.webp)

### 13.3 API Gateway, Step Functions & Cognito
- **Amazon API Gateway**: Serverless front door for REST, HTTP (cheaper/faster, fewer features), and WebSocket APIs with caching, throttling, and usage plans/API keys.
  ![API Gateway Overview](assets/image-98.webp)
  ![API Gateway Integrations](assets/image-99.webp)
  - **Endpoint Types**: Edge-Optimized, Regional, Private (VPC Endpoint).
  - **Security / Authorizers**: **IAM Permissions** (SigV4), **Cognito User Pools**, or **Lambda Authorizer** (custom JWT/OAuth/bearer token validation).
  ![API Gateway Endpoint Types](assets/image-100.webp)
  ![API Gateway Security](assets/image-101.webp)
- **AWS Step Functions**: Visual serverless workflow orchestrator (DAG / state machines) for chaining Lambda, ECS, SNS, SQS, and human approvals.
  - **Standard Workflows**: Up to **1 year** duration, exactly-once execution, auditable history.
  - **Express Workflows**: Up to **5 minutes** duration, high-volume event processing (>100k/sec), at-least-once/at-most-once.
- **Amazon Cognito**: Identity management for web/mobile users outside AWS.
  ![Amazon Cognito](assets/image-102.webp)
  - **Cognito User Pools (CUP)**: Serverless user directory (sign-up/sign-in, MFA, social/SAML federation) issuing JWTs.
  - **Cognito Identity Pools**: Exchanges tokens for temporary AWS IAM credentials to access S3/DynamoDB directly.
  ![Cognito User Pools](assets/image-103.webp)

[↑ Back to Top](#table-of-contents)

---

## Chapter 14: Serverless Architecture Case Studies

### 14.1 Mobile App with Cognito
![Mobile App with Cognito](assets/image-104.webp)
- Serverless REST API: HTTPS → API Gateway → Lambda → DynamoDB (cached with **DAX** and **API Gateway Cache**).
- **Cognito** authenticates users and generates temporary AWS credentials so the mobile app can access restricted S3 buckets or DynamoDB directly.

### 14.2 Serverless Blog / Website
![Serverless Website](assets/image-105.webp)
- Static assets served via **CloudFront + S3**.
- Public REST API via API Gateway + Lambda + **DynamoDB Global Tables** (or Aurora Global Database).
- **DynamoDB Streams** trigger Lambda to send notification emails via **Amazon SES (Simple Email Service)**.

### 14.3 Microservices & Software Update Offloading
![Microservices Architecture](assets/image-106.webp)
- **Synchronous**: API Gateway, ALB/NLB. **Asynchronous**: SQS, SNS, Kinesis, S3/Lambda triggers.
- Serverless (API Gateway + Lambda) eliminates per-service server management overhead, scales automatically, and exports client SDKs via OpenAPI/Swagger.
- **Software Update Offloading**: Place **CloudFront** in front of S3/EC2 to absorb massive download spikes without scaling backend servers.

[↑ Back to Top](#table-of-contents)

---

## Chapter 15: Choosing the Right Database

| Workload / Pattern | Recommended AWS Service | Key Reason |
| :--- | :--- | :--- |
| **Relational / OLTP / Joins** | **Amazon RDS / Aurora** | ACID transactions, SQL queries, complex joins |
| **Key-Value / Document (NoSQL)** | **Amazon DynamoDB** | Serverless, single-digit ms latency, auto-scaling, TTL |
| **MongoDB-Compatible Document** | **Amazon DocumentDB** | Managed MongoDB-compatible JSON document DB |
| **Cassandra-Compatible Wide-Column** | **Amazon Keyspaces** | Serverless Apache Cassandra-compatible DB |
| **In-Memory Caching / Sessions** | **Amazon ElastiCache** | Sub-ms latency (Redis / Memcached); note: DynamoDB TTL can replace simple session stores |
| **Object / Binary / Backup** | **Amazon S3 / Glacier** | Unlimited durability (11 9s), static assets, archives |
| **Data Warehouse / OLAP / BI** | **Amazon Redshift** | Columnar SQL analytics, complex aggregations |
| **Serverless SQL on S3** | **Amazon Athena** | Ad-hoc SQL queries directly on S3 data |
| **Hadoop / Spark Processing** | **Amazon EMR** | Managed big data clusters |
| **Full-Text Search / Logs** | **Amazon OpenSearch** | Keyword search, fuzzy matching, log analytics |
| **Graph Relationships** | **Amazon Neptune** | Social networks, fraud detection, knowledge graphs |
| **Immutable Ledger** | **Amazon QLDB** | Cryptographically verifiable transaction log |
| **Time-Series Data** | **Amazon Timestream** | IoT telemetry, DevOps metrics over time |

[↑ Back to Top](#table-of-contents)

---

## Chapter 16: Data Analytics & Big Data Pipelines

### 16.1 Athena, Redshift & OpenSearch
- **Amazon Athena**: Serverless interactive SQL query service on S3 (pay per TB scanned).
  ![Amazon Athena](assets/image-108.webp)
  - **Performance & Cost Optimization**: Use **columnar formats** (Parquet/ORC), **compression** (Snappy/Gzip), **partitioning**, and **larger files** (128 MB+) to minimize S3 scans.
  - **Federated Query**: Query RDS, DynamoDB, or on-premises DBs using Lambda-based **Data Source Connectors**.
  ![Athena Federated Query](assets/image-109.webp)
- **Amazon Redshift**: PostgreSQL-based **OLAP** data warehouse (Provisioned or Serverless). Faster joins/aggregations than Athena via indexes and columnar storage; integrates with QuickSight/Tableau.
  - Architecture: **Leader Node** + **Compute Nodes**; **Redshift Spectrum** queries S3 directly without loading data; **Concurrency Scaling** handles burst read queries automatically.
  - **Distribution Styles**: `AUTO`, `EVEN` (round-robin), `KEY` (colocate joined tables on same node), `ALL` (copy small dimension table to every node).
  ![Redshift Architecture](assets/image-110.webp)
  ![Redshift Snapshots and DR](assets/image-111.webp)
- **Amazon OpenSearch Service**: Full-text search and log analytics without rigid SQL schemas (supports SQL via plugin).
  ![OpenSearch 1](assets/image-112.webp)
  ![OpenSearch 2](assets/image-113.webp)
  ![OpenSearch 3](assets/image-114.webp)

### 16.2 EMR, QuickSight, Glue, Lake Formation & MSK
- **Amazon EMR**: Managed Hadoop, Spark, Hive, Presto, and Flink clusters (supports Spot instances for Task Nodes to cut cost).
- **Amazon QuickSight**: Serverless BI dashboards integrating with RDS, Aurora, Redshift, Athena, S3, and more (uses **SPICE** in-memory engine for fast queries; per-user/session pricing).
  ![Amazon QuickSight](assets/image-115.webp)
- **AWS Glue**: Serverless **ETL** (Extract, Transform, Load) + **Glue Crawlers** + **Glue Data Catalog** for schema discovery (Apache Spark under the hood).
  ![AWS Glue](assets/image-116.webp)
- **AWS Lake Formation**: Centralizes **fine-grained access control** (row/column-level security) and blueprints to build S3-based Data Lakes quickly.
  ![AWS Lake Formation](assets/image-117.webp)
- **Amazon MSK (Managed Streaming for Apache Kafka)**: Managed Kafka alternative to Kinesis when existing Kafka tooling/APIs are required.
  ![Amazon MSK](assets/image-118.webp)
  ![Kafka vs Kinesis](assets/image-119.webp)

### 16.3 Serverless Big Data Ingestion Pipeline
![Big Data Ingestion Pipeline](assets/image-120.webp)
- **Flow**: IoT Core / Producers → **Kinesis Data Streams** → **Data Firehose** (transforms via **Lambda**, delivers in ~1 min) → **S3** → triggers SQS/Lambda → queried by **Athena** → visualized in **QuickSight** / loaded into **Redshift**.

[↑ Back to Top](#table-of-contents)

---

## Chapter 17: Machine Learning & GenAI Managed Services

| Service | Primary Capability & Exam Use Case |
| :--- | :--- |
| **Amazon Bedrock** | Serverless **Generative AI** service to access Foundation Models (Claude, Llama, Titan, etc.) via API with **Knowledge Bases (RAG)**, **Guardrails**, and **Agents** — no model infrastructure to manage. |
| **Amazon Rekognition** | Image and video analysis: object/scene detection, facial recognition, celebrity detection, inappropriate content moderation. |
| **Amazon Transcribe** | Automatic Speech Recognition (**ASR**): converts audio/video speech into text (supports PII redaction & speaker identification). |
| **Amazon Polly** | Text-to-Speech (**TTS**): turns text into lifelike speech (supports SSML & custom lexicons). |
| **Amazon Translate** | Fast, neural machine translation across dozens of languages (batch or real-time). |
| **Amazon Lex + Connect** | **Lex**: Builds conversational voice/text chatbots (same engine as Alexa). **Connect**: Cloud contact center; pair together for automated customer support. |
| **Amazon Comprehend** | Natural Language Processing (**NLP**): extracts sentiment, entities, key phrases, language, and topics from text. |
| **Comprehend Medical** | Extracts medical conditions, medications, dosages, and **PHI** (Protected Health Information) from clinical notes. |
| **Amazon SageMaker** | End-to-end ML platform to build, label, train, tune, and deploy **custom ML models** at scale. |
| **Amazon Kendra** | Intelligent enterprise document search powered by ML (semantic & natural-language Q&A across S3, SharePoint, Confluence, RDS). |
| **Amazon Personalize** | Fully managed real-time **recommendation engine** (e-commerce "customers also bought", media recommendations). |
| **Amazon Textract** | Extracts printed/handwritten text, tables, and key-value **forms** from scanned PDFs and images (invoices, IDs). |

[↑ Back to Top](#table-of-contents)

---

## Chapter 18: Monitoring, Auditing & Governance (CloudWatch, X-Ray, EventBridge, CloudTrail, Config)

### 18.1 Amazon CloudWatch & AWS X-Ray
- **CloudWatch Metrics**: Time-series metrics organized by **Namespaces** and **Dimensions** (up to 30 dimensions per metric). Default EC2 resolution is **5 min** (enable **Detailed Monitoring** for **1 min**). Supports custom metrics (e.g., EC2 RAM/disk usage).
- **CloudWatch Logs**:
  - Organized into **Log Groups** (application) and **Log Streams** (instances/containers); configurable retention (1 day to 10 years or never expire).
  - Encrypted by default (optional KMS CMK).
  - Export/stream logs to **S3, Kinesis Data Streams, Data Firehose, Lambda, or OpenSearch**; query interactively with **CloudWatch Logs Insights**.
  - Use the **CloudWatch Unified Agent** on EC2 or on-premises servers to collect OS-level logs and RAM/disk metrics.
- **CloudWatch Alarms**: States are `OK`, `INSUFFICIENT_DATA`, `ALARM`. Standard resolution is 60s; high-resolution custom metrics support `10s` or `30s`. Use **Composite Alarms** to combine multiple alarms (reduces alert noise).
- **Specialized Insights**:
  - **Container Insights**: Collects, aggregates, and summarizes metrics & logs for ECS, EKS, and Fargate.
    ![CloudWatch Container Insights](assets/image-124.webp)
  - **Lambda Insights**: Collects system-level metrics (CPU, memory, cold starts) and diagnostics for Lambda functions.
  - **Contributor Insights**: Analyzes CloudWatch Logs in real time to find top-N contributors (heavy hitters, top error sources, bad IPs).
    ![CloudWatch Contributor Insights](assets/image-126.webp)
  - **Application Insights**: Automated monitoring setup and anomaly detection for .NET, Java, and enterprise apps.
- **AWS X-Ray**: End-to-end **distributed tracing** for microservices and serverless apps (EC2, ECS, Lambda, API Gateway, SQS, SNS). Visualizes service maps, latency bottlenecks, and throttles/errors across service hops.

### 18.2 Amazon EventBridge
- Serverless event bus routing events from AWS services, SaaS partners, and custom apps to 18+ targets.
- Supports **Default Event Bus**, **Partner Event Bus**, and **Custom Event Bus**, plus **Event Archive & Replay** and **Schema Registry**.

![EventBridge Overview](assets/image-121.webp)
![EventBridge Rules](assets/image-122.webp)
![EventBridge Archive and Replay](assets/image-123.webp)

### 18.3 AWS CloudTrail & AWS Config
- **AWS CloudTrail**: Records **all API calls** across your AWS account (Management Events, Data Events for S3/Lambda, Insights Events); **enabled by default** (90-day Event History retention; create a Trail to deliver long-term logs to S3).
  - **CloudTrail Insights**: Automatically detects unusual API activity (e.g., spikes in IAM/EC2 calls or error rates).
  ![CloudTrail Overview](assets/image-127.webp)
  ![CloudTrail Architecture](assets/image-128.webp)
  ![CloudTrail Insights](assets/image-129.webp)
  ![CloudTrail Event Retention](assets/image-130.webp)
  ![CloudTrail Summary](assets/image-131.webp)
- **AWS Config**: Records resource **configuration history and compliance** over time (tracks *who changed what config when*).
  - **Config Rules**: AWS-managed rules or custom rules backed by **AWS Lambda**.
  - Supports **Auto-Remediation** (via SSM Automation) and **SNS/EventBridge notifications**.
  ![AWS Config Overview](assets/image-132.webp)
  ![AWS Config Rules](assets/image-133.webp)
  ![AWS Config Remediation](assets/image-134.webp)
  ![AWS Config Notifications](assets/image-135.webp)

### 18.4 CloudWatch vs. CloudTrail vs. Config
![CloudWatch vs CloudTrail vs Config](assets/image-136.webp)
![ELB Monitoring Example](assets/image-137.webp)

[↑ Back to Top](#table-of-contents)

---

## Chapter 19: Multi-Account Access & Identity Control

### 19.1 AWS Organizations, SCPs & AWS RAM
- **Global service** to manage multiple AWS accounts under one **Management Account** and multiple **Member Accounts** (each member can belong to only one Organization).
- **Benefits**: **Consolidated Billing**, volume pricing discounts across accounts, and shared **Reserved Instances / Savings Plans** discounts.
- **Organizational Units (OUs)** & **Service Control Policies (SCPs)**:
  - SCPs set maximum permission guardrails on OUs/accounts (applied to IAM users and roles, **never affect the Management Account**). Explicit Allow is required at every OU level from Root down to the account.
- **Tag Policies**: Enforce standardized resource tagging across OUs.
- **IAM Conditions**: Fine-grained policy conditions (e.g., `aws:RequestedRegion`, `aws:SourceIp`, `aws:MultiFactorAuthPresent`, `aws:PrincipalTag`).
- **AWS RAM (Resource Access Manager)**: Securely share AWS resources across accounts or within an Organization without duplicating them — **VPC Subnets, Transit Gateway, Route 53 Resolver Rules, License Manager, Aurora/RDS Snapshots**.

![AWS Organizations](assets/image-138.webp)
![Organizational Units 1](assets/image-139.webp)
![Organizational Units 2](assets/image-140.webp)
![Service Control Policies](assets/image-141.webp)
![Tag Policies](assets/image-142.webp)
![IAM Conditions 1](assets/image-143.webp)
![IAM Conditions 2](assets/image-144.webp)
![IAM Conditions 3](assets/image-145.webp)
![IAM Conditions 4](assets/image-146.webp)

### 19.2 IAM Roles vs. Resource-Based Policies
- **IAM Role**: Assuming a role temporarily **replaces** your original permissions with the role's permissions.
- **Resource-Based Policy** (S3, SQS, SNS, KMS, etc.): Principal **retains** its original permissions while also gaining access to the target resource (ideal for cross-account workflows like scanning DynamoDB in Account A and writing to S3 in Account B).

![IAM Roles vs Resource-Based Policies](assets/image-147.webp)
![Cross-Account Access](assets/image-148.webp)
![IAM Permission Policies 1](assets/image-149.webp)
![IAM Permission Policies 2](assets/image-150.webp)
![IAM Policy Evaluation](assets/image-151.webp)

### 19.3 IAM Identity Center, Managed AD & Control Tower
- **IAM Identity Center (formerly AWS SSO)**: Centralized single sign-on across all AWS Organizations accounts and business apps using **Permission Sets** and SAML 2.0 / Active Directory integration.
  ![IAM Identity Center 1](assets/image-152.webp)
  ![IAM Identity Center 2](assets/image-153.webp)
- **AWS Directory Service (Managed Microsoft AD)**: Managed Active Directory on AWS (supports trust relationships with on-premises AD), **AD Connector** (proxy to on-prem AD), and **Simple AD** (Samba-based standalone).
  ![AWS Directory Service 1](assets/image-154.webp)
  ![AWS Directory Service 2](assets/image-155.webp)
- **AWS Control Tower**: Automates setting up a compliant multi-account landing zone using AWS Organizations and **Guardrails** (preventive via SCPs, detective via AWS Config).
  ![AWS Control Tower](assets/image-156.webp)

[↑ Back to Top](#table-of-contents)

---

## Chapter 20: Encryption, Secrets & Network Security

### 20.1 AWS KMS (Key Management Service)
- Three encryption modes: **In-flight (TLS/SSL)**, **Server-side at rest**, and **Client-side**.
- KMS integrates seamlessly with EBS, S3, RDS, SSM, and CloudTrail (every key usage is audited). **Never store plaintext secrets in code.**
- **Key Types**:
  - **Symmetric**: Single AES-256 key for both encryption and decryption.
  - **Asymmetric**: Public/private key pair (external parties encrypt with public key).
  - **Key Management Options**: **AWS Owned Keys** (free), **AWS Managed Keys** (`aws/s3`, free, 1-year auto-rotation), **Customer Managed Keys (CMK)** ($1/mo + API calls, full policy control & configurable rotation).
  ![KMS Key Types](assets/image-157.webp)
- **Key Scope & Policies**: KMS keys are **regional**; access is controlled via **KMS Key Policies** (without a key policy, even IAM admins cannot access the key).
  ![KMS Scope](assets/image-158.webp)
  ![KMS Key Policies](assets/image-159.webp)
- **Multi-Region Keys**: Replicate identical key material across regions so data encrypted in Region A can be decrypted in Region B without re-encrypting (not global — Primary + Replicas managed independently).
  ![KMS Multi-Region Keys](assets/image-160.webp)
- **S3 Replication with Encryption**: Replicating SSE-KMS objects across regions requires KMS permissions for both source and destination keys.
  ![S3 Replication with Encryption](assets/image-161.webp)

### 20.2 SSM Parameter Store & AWS Secrets Manager
| Feature | SSM Parameter Store | AWS Secrets Manager |
| :--- | :--- | :--- |
| **Primary Use** | App configuration & simple secrets | Sensitive credentials (especially **RDS/Aurora/Redshift**) |
| **Secret Rotation** | Manual / custom EventBridge + Lambda | **Built-in automatic rotation** every N days |
| **RDS Integration** | Manual | **Native** (MySQL, PostgreSQL, Aurora) |
| **Encryption** | Optional KMS | Mandatory KMS |
| **Tiers & Cost** | Standard (free, max 4 KB, 10,000 params) / Advanced ($0.05/param, 8 KB, TTL policies) | $0.40/secret/month + $0.05 per 10,000 API calls |

![SSM Parameter Store](assets/image-163.webp)

### 20.3 ACM, WAF, Shield, Firewall Manager & Threat Detection
- **AWS Certificate Manager (ACM)**: Provisions, manages, and auto-renews TLS/SSL certificates for ALB, CloudFront, and API Gateway (imported 3rd-party certs do **not** auto-renew).
  ![ACM Overview](assets/image-164.webp)
  ![ACM Public Cert](assets/image-165.webp)
  ![ACM Details 1](assets/image-167.webp)
  ![ACM Details 2](assets/image-168.webp)
  ![ACM Details 3](assets/image-169.webp)
- **AWS WAF**: L7 web application firewall protecting **ALB, API Gateway, CloudFront, AppSync, and Cognito User Pools** (SQLi, XSS, rate-limiting, geo-blocking, managed rule groups).
  ![AWS WAF 1](assets/image-170.webp)
  ![AWS WAF 2](assets/image-171.webp)
- **AWS Shield**:
  - **Standard** *(free, automatic)*: Protects against L3/L4 DDoS attacks (SYN/UDP floods).
  - **Advanced** *($3,000/mo, 1-year commitment)*: 24/7 DDoS Response Team (DRT), DDoS cost protection, and enhanced protection for EC2/ELB/CloudFront/Route 53/Global Accelerator.
- **AWS Firewall Manager**: Centrally manages WAF rules, Shield Advanced, VPC Security Groups, AWS Network Firewall, and Route 53 Resolver DNS Firewall across all accounts in **AWS Organizations** (regional policies, auto-applied to new resources).
  ![WAF vs Firewall Manager vs Shield](assets/image-172.webp)
- **Amazon GuardDuty**: Intelligent threat detection analyzing **CloudTrail Events, VPC Flow Logs, DNS Logs**, plus optional S3/EKS/RDS/Lambda protection using ML.
  ![Amazon GuardDuty](assets/image-173.webp)
- **Amazon Inspector**: Automated vulnerability scanning (CVEs & network reachability) for **EC2 instances (via SSM Agent), ECR container images, and AWS Lambda functions**.
- **Amazon Macie**: Fully managed data security service using ML to discover and protect **sensitive data (PII, credit cards, credentials) in Amazon S3**.
- **Amazon Detective**: Analyzes GuardDuty/CloudTrail/VPC Flow Logs to visually investigate and find the **root cause** of security findings.
- **AWS Security Hub**: Central security dashboard aggregating findings from GuardDuty, Inspector, Macie, Firewall Manager, and IAM Access Analyzer across accounts.
- **AWS Artifact**: Self-service portal for downloading **AWS compliance reports** (SOC 2, ISO 27001, PCI-DSS) and managing BAA/NDA agreements.

[↑ Back to Top](#table-of-contents)

---

## Chapter 21: Amazon VPC & Hybrid Networking

![VPC Master Diagram](assets/image-174.webp)

### 21.1 VPC, Subnets, IGW, Bastion & NAT
- **VPC**: Regional isolated virtual network (up to 5 CIDRs, non-overlapping; `/16` to `/28` IPv4; AWS reserves **5 IPs per subnet** — first 4 and last 1).
- **Subnets**: AZ-scoped IP ranges (Public = route to IGW; Private = no direct route to IGW).
- **Internet Gateway (IGW)**: **1 IGW per VPC**; public subnets require a route `0.0.0.0/0 → igw-xxx` in their Route Table.
- **Bastion Hosts**: Jump boxes in a **public subnet** used to SSH into private EC2 instances (prefer **SSM Session Manager** for keyless, port-22-free access).
  ![Bastion Hosts](assets/image-175.webp)
- **NAT Instance vs. NAT Gateway**:
  - **NAT Gateway**: AWS-managed, AZ-specific, uses an **Elastic IP**, scales automatically from **5 Gbps to 100 Gbps**, no Security Groups needed. Placed in a **public subnet** (`Private Subnet → NATGW → IGW`). Deploy 1 NATGW per AZ for HA.
  ![NAT Instance](assets/image-176.webp)
  ![NAT Gateway](assets/image-177.webp)

### 21.2 Security Groups vs. Network ACL (NACL) & Ephemeral Ports
- **Security Group**: **Stateful** (allow rules only), operates at the **instance/ENI level**.
- **NACL**: **Stateless** (explicit Allow & Deny rules evaluated in ascending rule-number order), operates at the **subnet level** (1 NACL per subnet; 1 NACL can cover multiple subnets). Ideal for **blocking specific malicious IPs**.
  - Because NACLs are stateless, outbound/inbound rules must allow **ephemeral ports** (`1024–65535`) for return traffic.

![SG and NACL Overview](assets/image-178.webp)
![NACL Rules](assets/image-179.webp)
![Ephemeral Ports 1](assets/image-180.webp)
![Ephemeral Ports 2](assets/image-181.webp)
![SG vs NACL Comparison](assets/image-182.webp)

### 21.3 VPC Peering, Endpoints, PrivateLink & Flow Logs
- **VPC Peering**: Private connection between two VPCs (same or cross-region/account). CIDRs **must not overlap**, **not transitive**, and route tables must be updated in both VPCs.
- **VPC Endpoints**: Private connectivity from VPC to AWS services without traversing the public internet:
  - **Gateway Endpoint** *(free)*: Supports **S3 and DynamoDB** only — always prefer this when available (configured via Route Table prefix list).
  - **Interface Endpoint (AWS PrivateLink)**: ENI-backed private IP for most other AWS services, cross-VPC services, or on-premises access via VPN/DX.
  - **AWS PrivateLink (Custom Services)**: Expose your own service (behind an **NLB** or GWLB) privately to thousands of consumer VPCs **without VPC Peering, CIDR overlap issues, or IGW**.
  ![VPC Endpoints Overview](assets/image-183.webp)
  ![VPC Endpoint Types](assets/image-184.webp)
- **VPC Flow Logs**: Captures IP traffic metadata (`ACCEPT` / `REJECT`) at VPC, Subnet, or ENI level (including ELB, RDS, ElastiCache, NATGW, TGW); exports to **S3, CloudWatch Logs, or Data Firehose**.
  ![VPC Flow Logs](assets/image-185.webp)
- **VPC Reachability Analyzer**: Static configuration analysis tool to troubleshoot why two endpoints (e.g., EC2 to RDS) cannot communicate without sending actual packets.

### 21.4 Hybrid Connectivity (S2S VPN, Client VPN, Direct Connect, Transit Gateway)
- **AWS Site-to-Site VPN**: Encrypted IPsec tunnel over the public internet using a **VGW** (Virtual Private Gateway on VPC) and **CGW** (Customer Gateway on-premises) with route propagation enabled.
  ![Site-to-Site VPN 1](assets/image-186.webp)
  ![Site-to-Site VPN 2](assets/image-187.webp)
- **AWS Client VPN**: Managed OpenVPN-based VPN allowing remote users/laptops to securely access AWS VPC and on-premises resources.
- **AWS Direct Connect (DX)**: Dedicated private physical fiber connection (`1 / 10 / 100 Gbps`; takes **> 1 month** to provision). Still requires a VGW; use **Direct Connect Gateway** to connect to multiple VPCs across regions. Note: DX is **not encrypted by default** — pair with IPsec VPN (for encryption + failover) or MACsec.
  ![Direct Connect Overview](assets/image-188.webp)
  ![Direct Connect Gateway](assets/image-189.webp)
  ![Direct Connect Details 1](assets/image-190.webp)
  ![Direct Connect Details 2](assets/image-191.webp)
  ![Direct Connect Encryption/Backup](assets/image-192.webp)
- **AWS Transit Gateway (TGW)**: Hub-and-spoke router connecting thousands of VPCs, VPNs, and Direct Connect Gateways (supports transitive routing & ECMP bandwidth aggregation); **only AWS service supporting IP multicast**.
  ![Transit Gateway 1](assets/image-193.webp)
  ![Transit Gateway 2](assets/image-194.webp)
  ![Transit Gateway 3](assets/image-195.webp)
- **Traffic Mirroring**: Copies network packets from an ENI to security/monitoring appliances for deep packet inspection.
- **IPv6 in VPC**: Publicly routable by default; use **Egress-Only Internet Gateway** for private-subnet outbound-only IPv6 traffic.
  ![IPv6 in VPC](assets/image-196.webp)

### 21.5 VPC Summary, Cost Optimization & Network Firewall
![VPC Summary 1](assets/image-197.webp)
![VPC Summary 2](assets/image-198.webp)
![VPC Summary 3](assets/image-199.webp)

- **VPC Cost Rules**:
  - Ingress traffic is **free**; traffic within the **same AZ** (private IP) is **free**.
  - Cross-AZ, cross-region, and public IP egress traffic incur charges.
  - Minimize cost by reducing egress, using Gateway Endpoints for S3/DynamoDB, and co-locating Direct Connect locations in the same AWS Region.
  ![VPC Cost Overview](assets/image-200.webp)
  ![S3 Transfer Cost](assets/image-201.webp)
  ![Gateway Cost](assets/image-202.webp)
- **AWS Network Firewall**: Managed L3–L7 stateful firewall protecting the entire VPC perimeter (domain filtering, IPS, Suricata rules).

[↑ Back to Top](#table-of-contents)

---

## Chapter 22: Disaster Recovery & Migration

### 22.1 Disaster Recovery (DR) Strategies
- **RPO (Recovery Point Objective)**: Maximum acceptable data loss (time since last backup).
- **RTO (Recovery Time Objective)**: Maximum acceptable downtime to recover.
- **4 Core DR Strategies** *(from lowest cost / highest RTO to highest cost / lowest RTO)*:
  1. **Backup & Restore** (hours)
  2. **Pilot Light** (tens of minutes — minimal core DB/services always running, scale up compute on disaster)
  3. **Warm Standby** (minutes — scaled-down full environment always running)
  4. **Multi-Site Active-Active** (seconds/near-zero — full capacity running in multiple regions simultaneously)

![RPO and RTO](assets/image-203.webp)
![DR Strategies](assets/image-204.webp)

### 22.2 DMS, AWS Backup & Migration Services
- **AWS DMS (Database Migration Service)**: Homogeneous and heterogeneous DB migrations with minimal downtime (supports CDC continuous replication); pair with **AWS SCT (Schema Conversion Tool)** for heterogeneous engines (e.g., Oracle → PostgreSQL, OLAP → Redshift).
  ![AWS DMS](assets/image-205.webp)
  ![AWS SCT](assets/image-206.webp)
- **AWS Backup**: Centralized backup policies, retention, **Cross-Region / Cross-Account** copies, and **Vault Lock (WORM)** across EBS, EFS, RDS, Aurora, DynamoDB, FSx, Storage Gateway, and EC2.
  ![AWS Backup](assets/image-207.webp)
- **AWS Application Discovery Service & AWS Application Migration Service (MGN)**: Discover on-premises servers/dependencies and lift-and-shift VMs to EC2 with continuous block-level replication.
  ![Application Discovery Service](assets/image-208.webp)
  ![Application Migration Service](assets/image-209.webp)

[↑ Back to Top](#table-of-contents)

---

## Chapter 23: Architecture Strategies (Events, Caching, HPC, HA vs DR)

### 23.1 Event Processing & Caching
![Event Processing 1](assets/image-210.webp)
![Event Processing 2](assets/image-211.webp)
![Caching Strategy](assets/image-212.webp)

### 23.2 High Performance Computing (HPC)
- **Data Transfer**: Direct Connect (high bandwidth), Snow Family (offline), DataSync (automated).
- **Compute & Networking**: CPU/GPU-optimized EC2, **Cluster Placement Groups**, **Enhanced Networking (SR-IOV / ENA)** up to 100+ Gbps, and **EFA (Elastic Fabric Adapter)** *(Linux-only, OS-bypass for ultra-low-latency MPI)*.
- **Storage**: Instance Store (highest IOPS), EBS, S3, EFS, **FSx for Lustre**.
- **Orchestration**: **AWS Batch** and **AWS ParallelCluster**.

### 23.3 High Availability (HA) vs. Disaster Recovery (DR)
- **HA**: Fault tolerance **within a single Region across multiple AZs** (e.g., Multi-AZ RDS, ASG + ELB, or CloudWatch Alarm → Lambda → start standby EC2 & reassign Elastic IP).
- **DR**: Recovery across **multiple Regions** for catastrophic region-wide outages.
- **ASG + EBS Persistence Pattern**: Use an ASG Lifecycle Hook on termination to snapshot EBS to S3 and recreate the volume on replacement.

[↑ Back to Top](#table-of-contents)

---

## Chapter 24: Other Key AWS Services & Cost Management

- **AWS CloudFormation**: Infrastructure as Code (IaC) to provision and manage AWS stacks repeatably.
  - **StackSets**: Deploy CloudFormation stacks across multiple accounts and Regions in one operation.
  - **Drift Detection**: Detects manual configuration changes made outside CloudFormation.
  - **DeletionPolicy**: Set `Retain` or `Snapshot` on RDS/S3/EBS resources so deleting a stack doesn't wipe data.
  ![CloudFormation 1](assets/image-213.webp)
  ![CloudFormation 2](assets/image-214.webp)
  ![CloudFormation 3](assets/image-215.webp)
- **AWS CDK (Cloud Development Kit)**: Define cloud infrastructure using familiar programming languages (TypeScript, Python, Java, Go) that synthesize into CloudFormation templates.
- **Amazon SES (Simple Email Service)**: Transactional and bulk email sending (pay per email).
  ![Amazon SES](assets/image-216.webp)
- **Amazon Pinpoint**: Scalable two-way multi-channel marketing communications (email, SMS, push, voice).
  ![Amazon Pinpoint](assets/image-217.webp)
- **AWS Systems Manager (SSM)**:
  - **Session Manager**: Secure browser/CLI shell access to EC2 without opening port `22`, SSH keys, or Bastion hosts.
  - **Run Command**: Execute scripts/commands across fleets of EC2/on-prem instances at scale.
  - **Patch Manager**: Automate OS patching on schedules (Maintenance Windows).
  ![SSM Session Manager](assets/image-218.webp)
- **Cost Management Suite**:
  - **AWS Cost Explorer**: Visualize, filter, and forecast historical & future AWS spend (up to 12 months forecast).
  - **AWS Cost Anomaly Detection**: ML-powered alerts when spend spikes unexpectedly.
  - **AWS Budgets**: Set custom cost/usage/RI/Savings Plan budgets and trigger SNS/email alerts or automatic IAM/SCP actions when thresholds are exceeded.
  - **AWS Compute Optimizer**: ML recommendations to right-size EC2, ASG, EBS, Lambda, and ECS Fargate based on CloudWatch metrics.
- **AWS Outposts**: Managed AWS hardware racks installed in your on-premises data center for ultra-low-latency hybrid workloads and local data residency.
  ![AWS Outposts](assets/image-219.webp)
- **AWS Batch**: Fully managed batch computing that dynamically provisions EC2/Spot capacity for Dockerized jobs on ECS.
  ![AWS Batch](assets/image-220.webp)
- **Amazon AppFlow**: No-code SaaS data integration (Salesforce, Slack, Zendesk ↔ S3/Redshift) with KMS encryption and PrivateLink support.
  ![Amazon AppFlow](assets/image-221.webp)
- **AWS Amplify**: Full-stack web and mobile app development and hosting platform (Auth, GraphQL/REST APIs, Storage, CI/CD).
  ![AWS Amplify](assets/image-222.webp)
- **Instance Scheduler on AWS**: CloudFormation solution to automatically stop/start EC2 and RDS instances on a schedule to save non-prod costs.
  ![Instance Scheduler](assets/image-223.webp)

[↑ Back to Top](#table-of-contents)

---

## Chapter 25: AWS Whitepapers & Trusted Advisor

![AWS Well-Architected Framework 1](assets/image-224.webp)
![AWS Well-Architected Framework 2](assets/image-225.webp)

- **AWS Well-Architected Framework (6 Pillars)**:
  1. **Operational Excellence**
  2. **Security**
  3. **Reliability**
  4. **Performance Efficiency**
  5. **Cost Optimization**
  6. **Sustainability**
- **AWS Trusted Advisor**: Evaluates your AWS account against best practices across **Cost Optimization, Performance, Security, Fault Tolerance, and Service Limits**. *(Basic/Developer plans get 7 core security/limit checks; Business/Enterprise Support plans unlock all checks and API/EventBridge automation.)*

![AWS Trusted Advisor](assets/image-226.webp)

[↑ Back to Top](#table-of-contents)
