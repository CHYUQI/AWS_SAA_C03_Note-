# Chapter 1: IAM user and polices, roles, groups 
1. ROOT account is not recommend to use, instead you should create IAM USERs to access all aws resources.
1. Alias of IAM login refers to the account id. It does not mean IAM is a account.
1. MFA is mostly required in ROOT and IAM, you should create MFA in virtual MFA devices or MFA Key Fob,  third party or exclusive.
1. Group is a set of users, a group can be attached with permission polices, usally required.
1. Role is a set of permission policies for temporary usage, must contain trust policies. We will talk about that later.
1. In this chapter, the JSON we talk about, is **Identity-based Policy**, it looks like this:
```JSON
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
- This is can be mounted on IAM users, IAM groups and IAM roles.
- In the futrue, there are lots of differnt JSON, but they are all called:

- **IAM Policy Languages**

7. Region and AZ is the basic of AWS services, but not all the services are provided in all regions.
1. A region is a cluster of data centers, choose the closest region around you or your customers.
1. Prices all also various from regions to regions.
1. THere are 3 to 6 AZs in a region, usally 3.
1. An AZ is composed of one or more discrete data centers with all redundance.
1. The reson why AZ are seperated from each others is for disaster isolation.
1. AvabilityZones are connected in networks.
1. CLI and cloudshell are EZ, so nothing to say about it, except accesskey.
1. Acess Keys has ID and secret.
1. AWS provieds security tools such as IAM Credentials Report (account-level) and IAM Acess Advisor (users-level).

![summery of chapter 1](assets/image.webp)
---
<br>
<br>
<br>
<br>
<br>
<br>
<br>

# Chapter 2: Basic EC2 Concept And Usage
1. EC2 is a IaaS service.
1. Don't confuse EC2 to ECS, although they are the same services from differnt companies.
1. EC2 stands for elastic compute cloud.
1. EC2 is a serises of services, which includes:
- **EC2** instances
- **EBS** storage
- **ELB** elastic load balance
- **ASG** auto scaling tools for scaling various of services, not only EC2.

   *here are the mapping of AWS to Aliyun:*
  
| AWS | Alibaba Cloud | Key Variants | Core SAA-C03 Note |
| --- | --- | --- | --- |
| **EC2** | **ECS** | On-Demand, RI/Savings Plans, Spot | Single-AZ VM; Spot gives a 2-min interruption notice. |
| **EBS** | **Cloud Disk** | `gp3`/`gp2`, `io2`, `st1`/`sc1` | AZ-bound (cross-AZ via snapshot); `gp3` decouples IOPS from size. |
| **ELB** | **SLB** | ALB (L7), NLB (L4), GWLB (L3) | ALB for HTTP/WAF; NLB for L4 low latency & static EIP per AZ. |
| **ASG** | **ESS** | EC2 Auto Scaling, App Auto Scaling | Decouples VM scaling (EC2 ASG) from PaaS scaling (App ASG). |

5. **sizing and configuration options**:
- OS: Linux, Windows and **MacOS**
- How many CPUs
- How much RAMs
- How mucb storages *AND* how they are attached:  **Network-attached(EBS EFS)**, **hardware(EC2 instance store)**
- Types of Networks: speed, bandwidth, Public ip  
- sercuity group
- bootstrap script(config at first launch): EC2 User Data

6. **Bootstrape** means launching commands when a machine starts.
1. **EC2 user data** only run once at the first time start.
1. EC2 User Data is used to do automations, you kwon that, no mentions here.
1. EC2 user data run everything in root, use sudo.
1. most EC2 instances types are EBS only.
1. Stop an instance is differnt to Terminate it. In deafault, Terminate a EC2 instance will delete its EBS volumn.
1. **There are 7 types of EC2 Instances**,in each types, there are different **famnilies**:

| Types | Instance Class | Key Trait | Primary Use Case |
| :--- | :--- | :--- | :--- |
| **General Purpose** | **`M`** | Balanced vCPU/RAM (1:4) | Web/app servers, microservices |
| | **`T`** | Burstable CPU + Credits | Dev/test, spiky low-traffic apps |
| | **`A`** | Legacy ARM (now `g` suffix) | ARM scale-out workloads |
| | **`Mac`** | Mac mini (Dedicated Host) | iOS/macOS Xcode builds |
| **Compute** | **`C`** | High CPU ratio (1:2) | Batch jobs, transcoding, gaming |
| **Memory** | **`R`** | High RAM ratio (1:8) | DBs, Redis/Memcached |
| | **`X`** | Extreme RAM (multi-TB) | SAP HANA, Spark, EDA |
| | **`U`** | Ultra-high RAM (3–32 TiB) | Massive enterprise ERP DBs |
| | **`Z`** | High clock (>4 GHz) + RAM | Per-core licensed DBs (Oracle) |
| **Storage** | **`I`** | Local NVMe SSD, high IOPS | NoSQL (Cassandra), OpenSearch |
| | **`D`** | Dense HDD, high throughput | Data warehouses (HDFS), logs |
| | **`H`** | High-throughput HDD (16 TB) | MapReduce, Kafka |
| **Accelerated** | **`P`** | High-end NVIDIA GPUs | DL/LLM training, HPC |
| | **`G`** | Graphics/inference GPUs | 3D rendering, ML inference |
| | **`Trn`** | AWS Trainium chips | Cost-effective AI training |
| | **`Inf`** | AWS Inferentia chips | Low-latency ML inference |
| | **`F`** | FPGA hardware | Genomics, real-time analytics |
| | **`VT`** | Video transcoder ASICs | Live 4K UHD transcoding |
| | **`DL`** | 3rd-party AI chips (Gaudi) | Specialized DL workloads |
| **HPC** | **`Hpc`** | EFA network, high bandwidth | Tightly coupled MPI (CFD, weather) |

Here is a example of Instance name:

- **`m5.2xlarge`**
- m: instance class
- 5: genrations 
- 2xlarge: size within instance class

## Now we talk about types of instance
- **General Purpose**: great for a diversity of workload
- **Compute Optimized**: batch proccess, media transcoding, machine learning, HPC demanded or HP web server
- **Memorey Optimized**: HP databases, distributed web scale web cached storage, in-memory DB optimized for business intelligent, real-time proccessing of big unstructured data
- **Storage Optimized**: high frequncy OLTP, Relational & NoSQL DB, cache for in-memory DB, Data warehouse, Distribute file systerms
---
<br>

13. Security groups only contains **`allow`**. It is composed of **inbound** and **outbound**.
1. **Security groups rules can reference by ip or by other security groups**, we will talk about it later.
1. WTF is **Security Groups can reference by security groups?** If instances are in some SG, when you reference that Security group into your new Security Groups, it will allow traffic from that security groups.
![alt text](assets/image-1.webp)
1. Security Groups are basically a "firewall" for EC2 instances.
1. Something about Security Groups:
- It is n to n between EC2 instance and Security Groups 
- Every Security Group is locked down to region/VPC
- EC2 don't know the exist of Security Group, is a "outside firewall" on switches
- you should maintain a seperated security group for ssh
- **if applications timeout**, mostly is your security groups issue
- **if application connection refused**, is your app issue
- **all inbound traffic is blocked by default**
- **all outbound traffic is authorised by  default**
18. ports: 22 for SSH and SFTP, 21 for FTP,80 443, 3389 for rdp, 3306
1. EC2 instance connection only works for AWS Linux2 ?
1. **NEVER EVER** enter your credantial on a EC2 instance, it will let every one who access this account is able to access all the resources, so IAM Roles comes to place.
1. A IAM Role is attached to a EC2 instances or sth else, it showes trust policy(who can use) and permission policy(use what, how) to eliminate usage, instead of just log in with credantials.
<br>

## Instances Purchasing Options 
- On-Demand: short works, on shot, pay by seconds
- Reserved (1&3 years): long workloads (Reserved Instances) and flexible (Convertible Reserved Instances)
- Saving plans (1&3 years): commitment to the amount of usage for long workloads
- Spot instances: cheap as fuck, short workloads but can lose instance(less reliable)
- Dedicated Host: book an entire physical server **with hypervisor**, controll instances placement
- Dedicated Instance: no other customers will share your hardware of your instacnes
- Capacity reservation: reserve capacity in a specific **` AZ `** for any duration, not REGION

**Lets talk about each of them**:
- On-Demand: Cost the most but no upfront payment, **recommended for short-term and uninterrupted workloads,where you can't predict the behave**

- Reserved (1&3 years): a period contract of how long you use for discount, you can't cancel but you can sell this contract on the market. It is more like a financal product. 

  **Period can be 1 or 3 years**; **Upfront: No, Partial, All**

  **` Reserved Instance's Scope `**:`regional` or `zonal`

  Recommend for steady-state usage app (DataBase like)

  **Convertible Reserved Instance** is less discount but enable you to change EC2 instance type, famliy, OS, scope and tenancy.

- Saving plans (1&3 years): charge you the same money for every hour, if you use more than commitment, AWS will charge you the same price of On-Demand Instances

  locked to a specific instance family and region, but flexible across instance size, os and tenancy

- Spot instances: useful for workloads that resilient to failure 

- Dedicated Host: compliance requirements and BYOL (bring your own licence), On-Demand or Reserved  
- Dedicated Instance: share hardware within the same account but no control over instance placement, **it will not promise for the same HOST ID and hardware**
- Capacity reservation: No time commitment or billing discount, just make sure you always have access to On-Demand Instance. For example, Black Fridays or double 11. **Different from Reserved**, it is more like a **Insurance for abundant of EC2 instance**.

  In lots of cases, it is recommended to use it with Regional Reserved Instance and Saving Plans to benifit from biling discounts.
  ![what suit for me](assets/image-3.webp)
  ![Dedicated Instances versus Dedicated Host](assets/image-2.webp)

22. ipv4 are now charged for 0.005$/hour, but new account has 750hours/month of free tier. **Only EC2 instances can retrive free IPV4 usage.**
1. But if you use ELB, in that case every Public IPv4 is required for every AZ, there is no free tier, keep that in mind.
1. RDS IPv4 has no free IPV4 as well.
1. Ipv6 seems free.
1. IPAM (Amazon VPC IP Address Manager) is the dashboard for your all ip addresses.

1. **Spot Instances**:
- Define max spot price and get your instance, if current spot price > max:
- either you stop or terminate your instances in 2 minuts grace period
- prices varies from time to time based on capacity and offer
- **If you want to stop your Spot Instance**, you should cancel Spot Request first, **then stop your instance**. Otherwise, your persistent spot request will launch your instance all the time.
- Spot Fleet = a set of Spot instance + On-Demand Instances, it will try to meet target capacity with price constrains:
  - define possible launch pool with instances types, os, AZ
  - you can have mutiple launch pools for spot fleet to choose from
  - fleet will stop launching instance when reaching capacity or budget
- Strategies:
  - lowestPrice: low cost, short works
  - diversified: long workloads and availability
  - capacityOptimized
  - priceCapacityOptimized(recommended): find the pools with highest capacity available, then select the dirt cheap one of them. Usally use this for all works.
- Basically Spot Fleet is a automation for you to request Spot Instacne in lowest price.
- Besides, `OneTime` will not restart a new instance when you terminate one, but `Persistent` will do, because is a state machine.

28. **Placement Groups**: typically you let AWS control where your instances are placed
- `cluster `: all instance are placed (grouped) in one single AZ for high performance and low latency but at high risk and low availability. **good for big data calculation**
- `spread`: spread all your instances can spread across all AZs in one region, maximum 7 instance per AZ, because in `spread`, every instance get different physical hardware for risk redution and high availability. **great for critical applications**
- `partition`: Up to 7 partition per AZ, each partition get its own physical hardware, just like spread. But in partitions, you cam create multiple instances, up to 100 EC2 instancs, partitions are isolated from failure. **best for distribute applications like *HADOOP*, *Kafka*, *Hbase* and more **

---
<br>
<br>
<br>
<br>
<br>
<br>
<br>

# Chapter 3: Breakdown of EC2 components EBS&EFS
1. **`ENI`**: Elastic Network Interfaces, it's a logical component IN the vpc that represent a virtual network card
1. ENI has multiple attribute:
- Primary private IPV4 and nultiple secondary IPV4s
- one elastic IP per private ipv4
- one public ipv4
- multiple security groups attached
- a mac address
2. **ENI are bound to specific `AZ`!**
1. **Secondary** ENI can be removed and atteched to other instances within an AZ, for failover.
![alt text](assets/image-4.webp) 
- if a instance fail, you can move that eni to a new instancs for failover

4. EC2 Hibernate is to put RAM into EBS, when you start again, it put that stuff in to the ram.
1. EBS is a network drive that you can attached multiple of them to the running  instances, it may has latency. It can be detached and attached.
1. EBS is locked down to AZ, to move across AZ, you should snapshot it first.
1. EBS should be provisioned ahead.
1. EBS can be deleted on termination, the detached EBS volume would not be deleted by default.
1. **snapshot** is a backup for your EBS.
1. Snapshot cam be move across AZ or region
1. features of EBS:
- EBS Snapshot Archieve: cheaper, but longer time to restore
- Recycle Bin for EBS Snapshot: you can specify retention
- FSR(fast snapshot restore): expensive but fucking quick
12. **`AMI`**: Amazon Machine Image: customed iamge for EC2 images. They are build for regions, but can be moved across region
1. AMI TYPES : public, your own, marketplace, it's the same as aliyun.
1. you can build your AMI based on your current running instance
1. **`EC2 Instance store`** is on hardware connected for high performance
1. **EBS Volume Types** there are 6 different types:
- for SSDs:
  - gp2/gp3: general purpose
  - io1/io2 Block Express: Highest performance for mission-critical low-latency or high-throughput workloads
- for HDDs:
  - st1: low cost EBS volume for frequntly access and throughput-insensive workloads
  - sc1: dirt cheap but trash
17. EBS volumes are various in size|throughput|IOPS
1. **Only SSD can be used as boot volume**    
1. Only io1/io2 EBS volume can be attached to multiple EC2 instances: EBS-Multi-Attach, for higher application availbility and concurrent. Up to 16 EC2 instance per instance.
1. EBS Encrypiton leverage keys from KMS(AES 256)
1. usally you should encrypt a EBS Snapshot, then create a new volume from that snapshot and finally attached the new encrypted volume to your instances.
1. **`EFS`**: Elastic File System, manage NFS (network file system)
1. EFS can be mounted on many EC2 instances
1. **EFS works across AZ**.
1. EFS are Expensive as hell, but highly available and great for web serving and data sharing
1. EFS use NFSv4.1 protocol
1. **USE Security Groups attached to EFS to controll access** EFS is serverless, the reason why they are expensive because they copy across multiple AZs.
1. EFS only compatible with LINUX based AMI
![summary of EBS](assets/image-5.webp)
![summary of EFS](assets/image-6.webp)
---
<br>
<br>
<br>
<br>
<br>
<br>
<br>

# Chapter 4: High Availablity And Scalability

## ELB for High Availablity
1. AWS call their LB ELB, it's a no brain service and cost a fraction of money.
1. ELB is integrated to EC2, EC2 ASG, ECS, ACM, cloudwatch, router53, WAF, AWS GA and so on
1. Types of ELB:
- CLB: classic, HTTP/S TCP SSL (L7)
- ALB: application, HTTP/S WEBSOCKET (L7)
  - ALB is great for micro services and container based app, it routing based on URL
  ![alt text](assets/image-7.webp)
  ![alt text](assets/image-8.webp)
- NLB: network, TCP TLS UDP (L4)
  - NLB can balance ALB
  ![alt text](assets/image-9.webp)
  ![alt text](assets/image-10.webp)
- GWLB: gateway, IP Protocol (L3)
  - it can LB 3rd party services
  ![alt text](assets/image-11.webp) 
4. `Session Affiniy` or Sticky Sessions is mean that the same client always get service from the same server or instance. Except GWLB, rest of ELB are availble.
1. CLB, ALB use cookies to do that.
1. Application based cookies: **custom cookies** and **Application cookies**
1. Duration based cookies: generate by loadbalance
1. **`Cross Zone Load Balancing`** CLB ALB would not charge for CZLB, but NLB GWLB does
![alt text](assets/image-12.webp)

1. **`SSL`**: allow your client and load balancer to be encrypted in transit (in flight encrytion)
1. **`TLS`**: newer veriosn of SSL, stands for *Transport layer Security*
1. You should attach certification from Certifcate Authorities to load balancer

1. **`SNI`** server name indication
- SNI solves the problem of loading multiple SSL certification onto one web server to serve multiple websit
- SNi ONLY Works for ALB and NLB and CloudFront
- ![alt text](assets/image-13.webp)

1. Conection Drainning is basically a Health cheack, it let unhealthy instance finishs in-flight jobs or request before de-registering 

## Auto Scaling Groups for Scalability
1. ASG is pretty much the same as you have learned before.
- ![alt text](assets/image-14.webp)
2. policies of ASG: 
- Dynamic
- Schedule
- Predictive

3. metric to scale on: CPU utilization, RequestCountPerTarget, Average Network in/out, Any custom metirc
1. default cooldown period is 5 minuts
1. use public AMI for faster deployment and flexible cooldown times 

---
<br>
<br>
<br>
<br>
<br>
<br>
<br>

# Chapter 5: RDS and Aurora

1. RDS provide Postgres, MySQL, MariaDB, Oracle, DB2, SQL Server, Aurora as Engine
1. RDS provide SAS(Storage Auto Scaling)
1. **RDS Read Replicas** for read scalability
- up to 15 replicas (if plus 1 main node, that is 16)
- replicas can be cross AZ or cross region
- replications are async
- repilcas can be promoted to their own DB
- **RDS Read Replicas typical usage**: production application is already use the main data base, but a new report application wants to use the same DB, but the DB has taken yoo much load = use RDS Read Replicas
- Read Replicas only works for **READ**! (SELECT IN SQL) 
- If RDS Read Replicas are within the same region, it's free for network cost

4. **RDS multi AZ** for Disaster Recovery, is sync replication.
1. RDS Multi AZ use one DNS name for all RDS  across az for automatically failover, **it's not for scalingt**, although RDS Read Replicas across AZs can be used for DR 
1. RDS from single AZ to multi AZ is a zero down time operation, just click modify
- snapshot first
- use that snapshot to create new RDS in differen AZ
- sync these two RDSs
7. RDS still rely on EC2 instances while you dont need to worry about it. It's a PAAS service.
1. RDS Custom can let use access that underlaying OS and EC2 instacne

1. **Aurora** is AWS own SQL engine and it's cloud native, so it is HA native.
1. As metioned ahead, HA native: Aurora make 6 copies of your data across 3 AZ:
  - 4 copies out of 6 needed for write
  - 3 out of 6 needed for read
  - self healing with peer to peer replication
  - storage is striped across 100s of volumes
  - (kind of like Polar DB) It has master node, multiple replicas up to 15
  - support cross region repilcation
11. Aurora Cluster is kind of like Polar DB, master node WR, replicas for R only, all the replicas is connected to an ELB
1. Aurora **Advanced feature**:
- Auto Scaling

- ![alt text](assets/image-15.webp)

- Custom Endpoints : define a subset of Aurora instances as a custom endpoint

- ![alt text](assets/image-17.webp)

- Aurora Serverless: no worry of instances spec or scaling, just simp
- Global Aurora: One primary region for WR, up to 5 secondary regions for read only, up to 16 instances per secondary region. **Typical cross-region replication takes less than 1 sec**

- Aurora Machine learning:
 ![alt text](assets/image-18.webp)

13. **RDS Backup**: 
- Automated backups: daliy and the transcation logs are backed-up by RDS every 5 mins. These backups can be retained up to 35 days
- Manual Snapshots: retaintion of backup for as long as you want (a trick using snapshot to replace stopped RDS for way less cost)

14. **RDS & Aurora Restore Options**:
- create a new database
- restore MySQL Database from S3: create a backups from an on-premises database, then store it in S3, finally restore a new MYSQL RDS database from the backup files in the S3 (if wants to restore MySQL compatible Aurora cluster, backup your on-premises DB using Percona XtraBackup)

15. **Aurora Database Clonning**: using copy-on-write for faster than snapshot and create a new DB. Copy-on-write protocol is an incremental storage method using the same current RDS volume than adding extra volume

1. RDS and Aurora Security:
![alt text](assets/image-19.webp)

1. You can use `RDS proxy` to handle many connections a the same time to reduce RDS stress and increse performance while minimizing open connection
- serverless, HA
- **RDS proxy only works on private subnet** and enforce IAM Authentication for DB
- serverless service need this stuff like `lambda functions`
![alt text](assets/image-20.webp)

18. Elastic Cache: Cache your RDS, your app logs or user session 
- Redis or Memcached
- ![alt text](assets/image-21.webp)

19. Typical Redis use case: gaming real time leaderboard
- ![alt text](assets/image-22.webp)

---
<br>
<br>
<br>
<br>
<br>
<br>
<br>

# Chapter 6: DNS and Router
1. DNS domain: ![alt text](assets/image-23.webp)
1. Router 53 is a HA, scalable, fully  managed and Authoritative DNS and Domain Registrar, also provide health check of your resources.
1. only services provide 100% SLA (HOW??!)
1. `Records`: How you want to route your trafiic for a domain
- Domain/subDomain
- Record Type - e.g. A, CNAME, AAAA
- Value - e.g. 12.34.56.78
- routing policy
- TTL
- Records types: A/AAAA/CNAME/NS  

5. `A` maps a hostname to ipv4
1. `AAAA` maps a hostname to ipv6
1. `CNAME` maps a hostname to another hostname, but can't create a CNAME record for a TLD
1. `NS` Name Server for Host Zone
1. **Host Zone** is a container that define how to route traffic to a domain and its subdomains: Public for internet, Private for vpc(e.g. access.cauc.com)
1. `TTL` Time to live . In the TTL, clients would cache the result of the records and **do not send new queries to the authoritative DNS server (Route 53)** until the TTL expires.
- high TTL: less traffic but might be outdated 
- low TTL: expensive
- TTL is **madatory** for any DNS records except Alias

11. CNAME and Alias: CNAME point hostname to hostname, alias point hostname to an AWS resource **except** EC2 DNS name and RDS Aurora
1. Alias is free and CAN be used on root domain
1. **`Router53`**: a DNS, support these routing policies:
- **Simple**: route traffic to a single records or multiple records , A or AAAA, but single Alias. Simple dose not have health check.
- **Weighted**: DNS records must has same name and types  
- **Latency-based**: redirected to the resource that has lowest latency
- **Failover**: automatically routing DNS records to the healthy ones. One primary and multiple secondary
- **Geolocation**: based on the user where they are located **According to label**. You should create a default records for it, kind of like switch-case.
- **Geoproximity**: route the traffic based on your bias of region with **real ip location**, geolocation doesnt know where the hell your resources is 
- **ip based**: EZ for performance enhancing and reduce network costs
- **Multi-Value**: routing traffic to multiple resources
14. Health Check of Router53 only works for public resources.
1. Multiple global health checker check the endpoint, support many protocol. If less than 18 percents of checker reported that endpoint is healthy, than router53 would mark that endpoint as unhealthy
1. Calculated Health Checks: combine all the health check to the parent health check. Usally for performing maintances the websit without letting all your health checker to fail
1. **IF you want health check your private endpoints**: setup a CloudWathcer Alarm in side your VPC to moniter your subnet, than use health checks on your CW
1. Domain Regitar vs DNS Service: buying a domain nam usally provides you a DNS service to manage DNS records
1. Route 53 Resolver is the default server to answer the DNS queries for local domain names of EC2 instances, private hosted zone or else
1. Hybrid DNS is connecting your on-premises DNS server to the Router53 Resolver for the situation like: you create a VPN or DX connection between your on-premises VPC and cloud VPC, you don't want to access AWS resources in ip but your local DNS can't route your hostname to cloud VPC IP. So you need a `Resolver Inbound Endpoint` that allows your DNS resolve domain names for AWS resources and records in Private Hosted Zone
1. If backwards, using `Resolver Outbound Endpoint`.

---
<br>
<br>
<br>
<br>
<br>
<br>
<br>

# Chapter 7: Solutions Architectures

1. Stateless Websit
1. **`Elastic Beanstalk`**: deploy same architecture reusing the components you used before. You developer just write codes. **Beansatlk** itself is free.
1. Conponents of Elastic Beanstalk:
- ![alt text](assets/image-24.webp)
- ![alt text](assets/image-25.webp)
4. Worker tier of elastic beanstalk has no access to the instances, you just read the messages from SQS queue
1. Web tier of elastic beanstalk just like a tradition architecture which you can access your instances
- ![alt text](assets/image-26.webp)
- ![alt text](assets/image-27.webp)

## This chapter just told you using ELB within your VPC then using ROUTER53 to route the traffic to your application. If stateful applications, just using RDS or Aurora, or even Elastic cache. Multi AZ is important for HA.

---
<br>
<br>
<br>
<br>
<br>
<br>
<br>

# Chapter 8: S3 Storage
1. It is a bucket storage for backups and storage, DR, archieve, hybrid storage...
1. Bucket storage is a thing that you are familiar with.
1. S3 is a **region services**
1. Object have a Key, the key is the full path of the object
1. the key is composed of prefix and objectname
1. max object size is 5tb, bigger than that using multi-part
1. Objects have metadata, tags, vaesion id
1. **S3 Security**:
- User-based: IAM POLICIES
- Resource-Based: Bucket-policies, Obejct ACL, Buket ACL
- ![alt text](assets/image-28.webp)
9. Bucket Policies:
  ![alt text](assets/image-29.webp)

1. **S3 can host a static websit and have them accessible to the internet**
1. Versioning prevents unintented deletion.
1. **S3 Replication**: CRR ans SRR (C for CROSS REGION, S for SINGLE REGION)
- must enable versioning
- copying is async
- must give proper permissions to S3
- CRR for compliance, lower latency access or replication
- SRR for log aggregation, live replication between production and test accounts 
- S3 Replication only replicates new objects. For replicating all the objects, using **Batch Replication**
13. **Classe of S3:**
- Standard
- Standard Infrequent Access
- One Zone Infrequnet Access
- Glacier Instant Retrieval
- Glacier Flexible Retrieval
- Glacier Deep Archieve
- Intelligent Tiering
- ![alt text](assets/image-30.webp)
- ![alt text](assets/image-31.webp)
- ![alt text](assets/image-32.webp) 
- S3 Express One Zone: single AZ but high performance
- ![alt text](assets/image-33.webp)

14. **S3 Lifecycle Rules**: Transaction or Expiration
  ![alt text](assets/image-34.webp)
1. S3 payments consist of bucket owner and requester: Usally the owner pays for the bucket and networking, but sometime requester need to pay the networks fee
1. **Event Notifications**: when S3 storage do sth, it will send notifications to your SNS, SQS or lambda
1. it is kind of like DB TRIGGER
  ![alt text](assets/image-35.webp)
1. all the events of S3 eventually goes to `Event Bridge`, where you can set rules to send the events to 18 different AWS services
1. To increse S3 performance:
- for upload: partition and pararell 
- for download: byte-range fetch or pararell, and edge locations

20. Bathc Operations in S3:
  ![alt text](assets/image-36.webp)
1. **S3 storage lens**: Aggragate datas for many uses:
![alt text](assets/image-37.webp)
1. Metrics of Lens:
- Summary Metric: for gernal insight about your S3 storage to identiy bucket usage and prefix usage
- Cost Optimization Metrics: Provide insights to manage your budget
- Data Protection Metric: identifying buckets that dont follow data-protection metrics
- Access-Management Mectric
- Evetn
- Performance
- Activity
- Detailed Status Code
23. Object Encryption:
  ![alt text](assets/image-38.webp)
1. S3 Encryption SSE-S3: AWS has the AES256 KEY FOR you, it is default. You should access the S3 with correct header
1. S3 Encryption SSE-KMS: you have the key and managed by AWS KMS, using CloudTrail Audit
1. SSE is all server-side encrypted
  ![alt text](assets/image-39.webp)
1. using sse-kms may lead to lower throughput performance.
1. SSE-C: the key is managed by 3rd party, HTTPS is required
1. Client-Side encryption: ![alt text](assets/image-40.webp)
1. Encryption in flight: SSL TLS
1. Force Encryption in Transit: ![alt text](assets/image-41.webp)
1. **`CORS`**: Cross-Origin Resource Sharing, it is a browser rules
1. **Origin** = scheme(protocol)+host(domain)+port
- you are visiting A server, the script from A ask for the resource from B server. 
At this point, your browser need to send a **Preflight Request** with OPTIONS/,
the B server can do **Preflight Request** only when CORS is allowed and ACAO is in the list
![alt text](assets/image-42.webp)![alt text](assets/image-43.webp)
34. MFA Delete is a Feature for S3.
1. S3 Access Logs: the logs would be logged into another same region S3 bucket
1. Presigned-URL is for **temporary access** to the private S3 which has expiration for the user not the owner.
1. Glacier Vault lock: Object can't be deleted
1. Objectlock: when versioning is enabled, can set the version that can't be deleted![alt text](assets/image-44.webp)
1. S3 Access Point: ![alt text](assets/image-45.webp)
  ![alt text](assets/image-46.webp)
1. S3 lambda Access Point: ![alt text](assets/image-47.webp)

---
<br>
<br>
<br>
<br>
<br>
<br>
<br>

# Chapter 9: CloudFront CDN
1. **For CloudFront distributions with custom domain names, ACM public certificates must be requested from us-east-1.**
1. Origins: S3 Buckets, VPC Origin(Private Only) or Custom Origin(HTTP)
1. CloudFront at a high level:
- CloudFront Edge Location
- Client get the cache from the Edge Location before request the Origin
- ![alt text](assets/image-48.webp)
3. CloudFront vs S3 Cross Region Replication:
- CloudFront CDN is basically a Edge network, and it caches files, great for static content **every where**
- S3 Cross Region Replication has no caching and must be set up ahead **READ ONLY** but great for dynamic content **within a few the region**
4. If you want to use ALB or EC2 instances as origin, **Using VPC origins** for everything in private.
5. CloudFront cost various for the data per edge location based on the geographic location![alt text](assets/image-49.webp)
1. Cache Invaildation: CloudFront doesn't know about the content has been updated,
 so the client still gets the old cache untill TTL timeout, **but you can force refreshing all or partial using Cache Invalidation**
 ![alt text](assets/image-50.webp)
1. Unicast ip: one server holds one ip
1. Anycast ip: multiple server hold same ip, and the clients route to the nearest one 
1. Global Accelerator: minimize latency![alt text](assets/image-51.webp)
1. In Global Accelerator, **2 Anycast IPs** are set for your application, they send traffic to edge locations, 
the edge locations send traffic to your application
1. GA is works with Elastic Ip, EC2 instances, ALB, NLB, public or private
- provide consistent performance: route to lowest and fastest edge location, no issue with client cache
- health checks: failover fast and great for DR
- security: only 2 external IP need to  be whitelisted and DDoS protected from AWS shield
12. GA vs CF: HTTP/S and cache everything else->CF; TCP/UDP and fixed IP->GA 
![alt text](assets/image-52.webp)

| Use Case / Exam Requirement | Preferred Service | Key Reason |
| :--- | :--- | :--- |
| **Static Content Delivery** (images, videos, JS/CSS caching) | **Amazon CloudFront** | Global edge caching reduces latency and origin bandwidth costs |
| **Dynamic HTTP/HTTPS API Acceleration & S3 Protection** | **Amazon CloudFront** | Edge TLS termination + persistent connections over AWS backbone; native S3 OAC & edge AWS WAF |
| **Non-HTTP/HTTPS Protocols** (gaming UDP, VoIP, IoT MQTT) | **AWS Global Accelerator** | Operates at L3/L4 with native **TCP / UDP** support (CloudFront only supports L7 HTTP/HTTPS) |
| **Compliance / Firewall IP Whitelisting** (permanent static IPs) | **AWS Global Accelerator** | Provides **2 globally fixed static Anycast IPs** (CloudFront edge IPs change dynamically) |
| **Cross-Region Sub-Minute Failover** (bypass DNS caching) | **AWS Global Accelerator** | Instant BGP Anycast rerouting to healthy Regions (< 30s), unaffected by DNS TTL caching |
| **Accelerating Private EC2 Instances** (without public IPs) | **AWS Global Accelerator** | Routes public edge traffic directly to private-subnet EC2 instances inside a VPC |

---
<br>
<br>
<br>
<br>
<br>
<br>
<br>

# Chapter 10: AWS data storages services
1. **Snowball** is a highly secure, portable device to collect and process the data at the edge just like rolling a snowball, then mirgrate the data into AWS, up to petabytes of data.
1. Snowball Edge storage/computing optimized: literally.
![alt text](assets/image-53.webp)
![alt text](assets/image-54.webp)
![alt text](assets/image-55.webp)
1. Snowball to Glacier: **Snowball** cannot import to Glacier directly, impport your data to S3 then run the lifecycle policies to make it become Glacier
1. **FSx**: launch 3rd party file system on AWS in one AZ only
- FSx for Windows: supports SMB and Windows NTFS, DFS, **CAN BE MOUNTED ON LINUX EC2**
 ![alt text](assets/image-56.webp)
- FSx for Lustre: FOR HPC and machine learning
![alt text](assets/image-57.webp) 
- FSx for NetApp ONTP: highest compatiblity
![alt text](assets/image-59.webp)
- FSx for open ZFS: only for ZFS
![alt text](assets/image-60.webp)
3. Scratch FSx: high burst temporary sigle zone copy
1. Persistent FSx: Long-term replicated in same AZ
![alt text](assets/image-58.webp)

![alt text](assets/image-61.webp)

1. **Storage gateway**: bridge between on-premise data and cloud 
for DR, backup&restore, tiered storage, on-premise cache and low latency files access
1. tpyes of Storage Gateway:
- S3 file gateway
![alt text](assets/image-62.webp)
- Volume Gateway (BLOCK): usally for backup
![alt text](assets/image-63.webp)
- Tape Gateway: similar to volume gateway
5. Storage Gateway **Must** be installed on your on-premise server
![alt text](assets/image-64.webp)

1. **AWS transfer family**: a service for transfer files to S3 or EFS using FTP **not API** (WHY?)
1. **Data Sync**: Sync whatever data you want to from om-premise/other cloud to AWS or AWS TO AWS
![alt text](assets/image-66.webp)
1. if there is no networks for DataSync, using a Snowcone(preinstalled agent of DataSync) device to do syncronised data transfer

## storage comparison:
![alt text](assets/image-67.webp)

---
<br>
<br>
<br>
<br>
<br>
<br>
<br>

# Chapter 11: Messaging
1. **SQS Queue** (Producer & Consumer)
![alt text](assets/image-68.webp)
1. SQS is used to decouple applications
1. Attribute:
- unlimited throughput, unlimited number of messages in the queue
- default retention of message is 4 days, max 14
- low lantency
- 256kb max per msg
4. can have dup msg
1. can have no order msg
1. **Producing Messages**: producer do that using SDK, the message will be in the queue untill consumer deleted it
1. **Consuming Messages** : Consumer polls messages and processed it
![alt text](assets/image-69.webp)
it usally works with ASG![alt text](assets/image-70.webp)
1. long polling: SQS consumer create a long request instead of request for multiple times
1. FIFO SQS: seqeuncial send with limit throughput to remove duplicate
1. If you want to use ASG with SQS, you need a CloudWatch metric and CloudWarch Alarm
11. **sometimes too much inserts may cause data lost**: using SQS as a cache for DB
![alt text](assets/image-71.webp)
1. SQS commence to decouple front and backend
1. **SNS Topuc** (Publisher & Subscriber) like
![alt text](assets/image-72.webp)
![alt text](assets/image-73.webp)
1. **SNS + SQS fan out**: push one in SNS, receive in all SQS queues that are subscribers
1. Message Filtering: JSON policies for filering msg sent to subscribers 
![alt text](assets/image-74.webp)
1. **Kinesis Data Streams**: Collect and store streaming data in **real-time**
![alt text](assets/image-75.webp)
up to 365 day retention, data cant be deleted from Kinese until expires
![alt text](assets/image-76.webp)
1. **Data Firehose** collect datas and cache them, clean or process them before batch write to detination
![alt text](assets/image-77.webp)
![alt text](assets/image-78.webp)
## SQS vs SNS vs Kinesis
![alt text](assets/image-79.webp)
18. SQS SNS use proprietary protocols to messaging, what if you want to use other protocols?
1. **Amazon MQ** comes to help, using open protocols, you need to consider HA 
![alt text](assets/image-80.webp)

---
<br>
<br>
<br>
<br>
<br>
<br>
<br>

# Chapter 12: Container
1. Amazon **ECS** stands for elastic container service:
- ECS-EC2 launch type: you must provision and maintain instances in the ECS cluster 
- ECS-Fargate type: serverless
![alt text](assets/image-81.webp)
2. ECS has loader balanceer integrated: ALB supported, NLB recommanded only when high throughput and HP use cases or Pravate link paired
1. ECS tasks uses EFS, FArget+EFS = serverless
1. ECS service auto scalling is different from ASG, this shit auto scalling the count of tasks, using application scalling.
1. if you want to scalling your cluster, using ASG or ECS cluster capacity provider, ECS CCP first.
1. ![alt text](assets/image-82.webp) **example of severless processing images** using Event Bridge to trigger ECS task
1.  Event Brigde is also used to cron or delay trigger ECS task
1. ECS CCP can be used for SQS when SQS has more msg, ECS CCP will automatically scale up
1. ECS task fail trigger EventBridge, then using SNS too send email to user
1. AWS has its own Register of docker images call **ECR**
1. **EKS** can be a alternitive for ECS for similar goal, but you don need to build your own control plane
1. **AWS App Runner**: no-brainer deployment using docker images
1. **App 2 Container**: migrate .net or java app into docker container

---
<br>
<br>
<br>
<br>
<br>
<br>
<br>

# Chapter 13: serverless
1. serverless means you don't need to manage the server or instances to build or deploy something
![alt text](assets/image-83.webp)
1. **Lambda** simple, just write code and simp ![alt text](assets/image-84.webp) cheap also
1. basically Lambda is a PaaS
1. some Lambda intigrations: ![alt text](assets/image-85.webp)
1. Lambda limits **per region**
  \
  Execution:  
- ram: 128mb to 10 gb
- max execution time is 900 seconds
- environment variables: 4kb max
- disk capacity: 512mb to 10gb 
- concurrency: 1000
\
  Deployment:
- max compressed size: 50mb
- max uncompressed size: 250mb
- can use /tmp to load other files needed 
- environment variables: 4kb max

6. if you don't set a limit for concurrency, other lambda funtions in the same region could get throttled
1. if you limit too much for the concurrency, some lambda functions may throttling 429 or 500, but the request will be in the queue for 6 hours
1. **Provision Concurrency** used to deal with cold start
1. **SnapStart**: pre init your functions, make it a snapshot for later
1. ClondFront+Lambda@Edge :
![alt text](assets/image-86.webp)
1. **CloudFront Functions**: ![alt text](assets/image-87.webp)
1. **Lambda@Edge**: ![alt text](assets/image-88.webp)
![alt text](assets/image-89.webp)
1. lambda is launched default outside your VPC
1. Lambda in VPC: define a VPC ID, subnet and SG, then lambda will creata a ENI for lambda in your subnet![alt text](assets/image-90.webp)
1. Lambda with RDS Proxy: to avoid too much connection, improve availability and security. This service need your Lambda deployed in your VPC because RDS Proxy is never public
1. Invoke lambda functions from within your DB:
![alt text](assets/image-91.webp)
1. It is different from RDS Event Notification, more freedom and RDS Event Notification will not have any imformation about DATA, literally "event notification"
1. **DynamoDB**: fully managed, HA, with replications across multiple AZs, **NO SQL**
![alt text](assets/image-92.webp)
1. DynamoDB is made of table, PK, infinity items, attributes for items(can be null or added over time)
1. max item size is 400KB
1. DynamoDB is great for rapidly evolve  schemes (fast as hell)
1. R/W capacity mode:
![alt text](assets/image-93.webp)
1. DynamoDB Accelerator (DAX): cache for DynamoDB
![alt text](assets/image-94.webp)
1. DynamoDB Streams: when app do something on DynamoDB, it will send something, but different from kinesis
![alt text](assets/image-95.webp)
1. DynamoDB Gobal Table: cross Region
1. DynamoDB ttl: delete the item when TTL attributes expire for eamples like session handling
1. DynamoDB PITR ![alt text](assets/image-96.webp)
1. DynamoDB and S3: ![alt text](assets/image-97.webp)
1. API Gateway: create RestAPI to proxy request AWS resources ![alt text](assets/image-98.webp)![alt text](assets/image-99.webp)
1. API Gateway Endpoint Types and Security:
![alt text](assets/image-100.webp)
![alt text](assets/image-101.webp)
1. Step Functions: Orchestrate your lambda functions with DAG
1. Amazon Cognito: give user outside AWS an identity to interact with our app or web
![alt text](assets/image-102.webp)
1. CUP (Cognito User Pools): simple serverless DB for identity
![alt text](assets/image-103.webp)

---
<br>
<br>
<br>
<br>
<br>
<br>
<br>

# Chapter 14: Cases of Serverless
## Mobile Applications with cognito
![alt text](assets/image-104.webp)
1. Serverless REST API: HTTPS, API Gateway, Lambda, DynamoDB
1. Using Cognito to generate temporary credentials to access S3 bucket
with restricted policy. App users can directly access AWS resources this
way
1. Pattern can be applied to DynamoDB, Lambda ...
1. Caching the reads on DynamoDB using DAX
1. Caching the REST requests at the API Gateway level
1. Security for authentication and authorization with Cognito
<br>
<br>

## Serverless Websit bloger
![alt text](assets/image-105.webp)
AWS Hosted Website Summary

1. We've seen static content being distributed using CloudFront with S3
1. The REST API was serverless, didn't need Cognito because public
1. We leveraged a Global DynamoDB table to serve the data globally
1. (we could have used Aurora Global Database)
1. We enabled DynamoDB streams to trigger a Lambda function
1. The lambda function had an IAM role which could use SES
1. SES (Simple Email Service) was used to send emails in a serverless way
1. S3 can trigger SQS / SNS / Lambda to notify of events

## Microservices (Docker)
![alt text](assets/image-106.webp)
Discussions on Micro Services

1. You are free to design each micro-service the way you want
1. Synchronous patterns: API Gateway, Load Balancers
1. Asynchronous patterns: SQS, Kinesis, SNS, Lambda triggers (S3)
1. Challenges with micro-services:
1. repeated overhead for creating each new microservice,
    - issues with optimizing server density/utilization
    - complexity of running multiple versions of multiple microservices simultaneously
1. proliferation of client-side code requirements to integrate with many separate services.
1. Some of the challenges are solved by Serverless patterns:
1. API Gateway, Lambda scale automatically and you pay per usage
1. You can easily clone API, reproduce environments
1. Generated client SDK through Swagger integration for the API Gateway

## software updates offloading
1. just using CloudFront CDN for that, CDN cache the update for you, dont care about ASG

---
<br>
<br>
<br>
<br>
<br>
<br>
<br>

# Chapter 15: Choose Database ?!
## Database Types
1. RDBMS (SQL/OLTP): RDS, Aurora - great for joins
1. NoSQL: DynamoDB(~json), ElastiCache (Key/Pair like Redis), Neptune (graphs), DocumnetDB, Keyspace(for cassandra) - for multiple format and no SQL
1. Object Store: S3/Glacier
1. Data Warehouse (SQL Analytics/BI): Redshift(OLAP), Anthena, EMR
1. Search: OpenSearch
1. Graphs: Amazon Neptune - displays relationships between data
1. Ledger: Amazon Quantum Ledger Database
1. Time series: Amazon Timestream 

## Some Extra after summary
1. ElastiCache requires some code changes, great for web session caching but no SQL
1. SQL like DB are great for traditional SQL query
1. Aurora is less maintain more flexibility
1. DynamoDB is fast NoSQL **serverless** DB that can auto scalling capacity on-demand or provisioned
1. DynamoDB can replace ElastiCache for TTL

---
<br>
<br>
<br>
<br>
<br>
<br>
<br>

# Chapter 16: Data Analysis
## Athena
![alt text](assets/image-108.webp)
1. performance enhancing:
    - Use columnar datd for cost savings(less sacn)
    - compressed data
    - Partition
    - use larger files to minimize overhead
1. Federated Query: Athena can query anywhere using a Lambda funtion call **Data Source Connector** to run Federated Query
1. ![alt text](assets/image-109.webp)

## Redshift 
1. Based on Postgre but not for OLTP but **OLAP**
1. Two modes: Provisioned cluster or Serverless cluster
1. Has a SQL interface for performing the queries
1. BI tools such as Amazon Quicksight or Tableau integrate with it
1. vs Athena: faster queries / joins / aggregations thanks to indexes
1. Redshift cluster: leader node and compute node:
![alt text](assets/image-110.webp)
1. Snapshots and DR:
![alt text](assets/image-111.webp)
1. copying to Rdshift: Data Firehose or S3 copy command or  EC2 instance JDBC driver
1. Redshift Spectrum : sub agents of compute nodes
## OpenSearch
1. no brainer search without SQL gramma or caring about keys or fields in DB
1. natively does not support SQL but you can use a pluging
![alt text](assets/image-112.webp)
![alt text](assets/image-113.webp)
![alt text](assets/image-114.webp)

<br>

1. **Elastic MapReduce** or **EMR**: literally, hadoop

1. **QuickSight**: business intelligent dashboard that can integrated pretty much everything
![alt text](assets/image-115.webp)

1. **AWS Glue**: glue the data from different sources into various format, serverless for ETL
![alt text](assets/image-116.webp)

1. **Lake Formation**: 
    - Data Lake = central place to have all your data for analysis purpose
    - Lake Formation help you build Data lakes fast
    - combine structured and unstructured data in the data lake
    - oobe blueprints: S3 RDS....
    - fine-grain Access Control
  ![alt text](assets/image-117.webp)
1. Lake Formation is to centralize permission

1. **MSK**: Managed Streaming service For Kafka
![alt text](assets/image-118.webp)
1. difference between kafka and kinesis:;
![alt text](assets/image-119.webp)
## Big Data Ingestion Pipeline
1. We want the ingestion pipeline to be fully serverless
1. We want to collect data in real time
1. We want to transform the data
1. We want to query the transformed data using SQL
1. The reports created using the queries should be in S3
1. We want to load that data into a warehouse and create dashboards 
![alt text](assets/image-120.webp)
1. loT Core allows you to harvest data from loT devices
1. Kinesis is great for real-time data collection
1. Firehose helps with data delivery to S3 in near real-time (I minute)
1. Lambda can help Firehose with data transformations
1. Amazon S3 can trigger notifications to SQS
1. Lambda can subscribe to SQS (we could have connecter S3 to Lambda)
1. Athena is a serverless SQL service and results are stored in S3
1. The reporting bucket contains analyzed data and can be used by
1. reporting tool such as AWS QuickSight, Redshift, etc ...

---
<br>
<br>
<br>
<br>
<br>
<br>
<br>

# Chapter 17: Machine Learning SaaS
1. Rekognition for image tag
1. Transcribe for vocal to text
1. Polly for text to vocal
1. Translate
1. Lex + Connect for Alexa like chat bot for phone
1. Comprehend for NLP understanding (LM)
1. Comprehend Medical for NLP PHI to diagram
1. **SageMaker AI** for users to build their own ML model
1. Kendra for "context7"
1. Personalize
1. Textract for text extract from pdf or images or so on

---
<br>
<br>
<br>
<br>
<br>
<br>
<br>

# Chapter 18: Monitoring
## CloudWatch Metrics
1. CloudWatch provides metrics for every services in AWS
1. Metric is a variable to monitor (CPUUtilization, Networkln ... ) 
1. Metrics belong to namespaces
1. Dimension is an attribute of a metric (instance id, environment, etc ... ).
1. Up to 30 dimensions per metric
1. Metrics have timestamps
1. Can create CloudWatch dashboards of metrics
1. Can create CloudWatch Custom Metrics (for the RAM for example)
## CloudWatch Logs
1. Log groups: arbitrary name, usually representing an application
1. Log stream: instances within application / log files / containers
1. Can define log expiration policies (never expire, I day to 10 years ... )
1. CloudWatch Logs can send logs to:
1. Amazon S3 (exports)
1. Kinesis Data Streams
1. Kinesis Data Firehose
1. AWS Lambda
1. OpenSearch
1. Logs are encrypted by default
1. Can setup KMS-based encryption with your own keys
- Using CW logs insights for dashboard and query
- CloudWatch Logs can be export to S3 or else
- CloudWatch Logs for EC2 can be deployed on on-premise by installing agents
- that agent is CloudWatch Unified Agent
## CloudWatch Alarm
1. Alarms are used to trigger notifications for any metric
1. Various options (sampling, %, max, min, etc ... )
1. Alarm States:
1. OK
1. INSUFFICIENT_DATA
1. ALARM
1. Period:
1. Length of time in seconds to evaluate the metric
1. High resolution custom metrics: 10 sec, 30 sec or multiples of 60 sec
- CW alarm is on a single metric
- using **Composite Alarms** for multi-status alarms
## Event Bridge
![alt text](assets/image-121.webp)
- it collect and managed all the events in your AWS resources 
![alt text](assets/image-122.webp)
- Event Bridge is the default Event Bus
- but there are Partner Event Bus and Custom Event Bus
- Event Bridge can archieve and replay events
![alt text](assets/image-123.webp)
## CloudWatch Container Insights
1. Collect aggregate summarize metrics and log in containers
- ![alt text](assets/image-124.webp)
## CloudWatch Lambda Insights
- similar to last one
## CloudWatch Contributor Insights
- ![alt text](assets/image-126.webp)
## CloudWatch Application Insights
- same

## CloudTrail
1. records all api calls with in your account by everyone
1. provides governance, compliance and **audit** for your **AWS account**
1. It is enabled by default
![alt text](assets/image-127.webp)
![alt text](assets/image-128.webp)
1. **CloudTrail Insights**  is used for detecting unusal activities in your AWS account
![alt text](assets/image-129.webp)
1. **CloudTrail Event Retention**: before loading your Events into S3, there are 90 days of retention period
![alt text](assets/image-130.webp)
![alt text](assets/image-131.webp)
## AWS Config
1. Helps you to auditing and recording **compliance** of your AWS resources
![alt text](assets/image-132.webp) 
1. **Config Rules**:
    - either use the AWS managed rules 
    - or custom your rule (must using a lambda)
  ![alt text](assets/image-133.webp)
1. Remediation
  ![alt text](assets/image-134.webp)
1. Nofitications:
  ![alt text](assets/image-135.webp)
## CloudWatch vs CloudTrail vs Config
![alt text](assets/image-136.webp)
example for a ELB:
![alt text](assets/image-137.webp)

---
<br>
<br>
<br>
<br>
<br>
<br>
<br>

# Chapter 19: Security on Control and Access
## Organizations: *organise multiple AWS account*
1. Global service
1. Allows to manage multiple AWS accounts
1. The main account is the management account
1. Other accounts are member accounts
1. Member accounts can only be part of one organization
1. Consolidated Billing across all accounts - single payment method
1. Pricing benefits from aggregated usage (volume discount for EC2, S3 ... )
1. Shared reserved instances and Savings Plans discounts across accounts
1. API is available to automate AWS account creation
![alt text](assets/image-138.webp)
1. Organizztional Units : groups of users
![alt text](assets/image-139.webp)
![alt text](assets/image-140.webp)
1. Service Control Policies: control your OU access to resources
1. SCP never viable for ROOT account
![alt text](assets/image-141.webp)
1. Tag Policies: consist the tag across OU
![alt text](assets/image-142.webp)
1. IAM Conditions 
![alt text](assets/image-143.webp)
![alt text](assets/image-144.webp)
![alt text](assets/image-145.webp)
![alt text](assets/image-146.webp)

## IAM Roles vs Resource Based Policies
![alt text](assets/image-147.webp)
· When you assume a role (user, application or service), you give up your
original permissions and take the permissions assigned to the role

. When using a resource-based policy, the principal doesn't have to give
up his permissions

. Example: User in account A needs to scan a DynamoDB table in
Account A and dump it in an S3 bucket in Account B.

. Supported by: Amazon S3 buckets, SNS topics, SQS queues, etc ...

![alt text](assets/image-148.webp)

1, IAM Permission Policies
![alt text](assets/image-149.webp)
![alt text](assets/image-150.webp)
## IAM POLICY 
![alt text](assets/image-151.webp)

## IAM Idenity Center
1. one shot for all
![alt text](assets/image-152.webp)
![alt text](assets/image-153.webp)
## AWS Windows AD services
![alt text](assets/image-154.webp)
![alt text](assets/image-155.webp)

## AWS Control Tower
1. **Create compliant and governed mulit-account environment** using **AWS Orgnazations**
1. Guadrails
![alt text](assets/image-156.webp)

---
<br>
<br>
<br>
<br>
<br>
<br>
<br>

# Chapter 20: Security on Encryption
1. **Encryption in flight (TLS/SSL)**: encrypted before sending to ensure no MITM
1. **Server-side encryption at rest**: data is encrypted to store and decrypted during sent
1. **Client-side Encryption**: data is only encrypted by client and never decrypted by server

## AWS KMS
1. Anytime you hear"encryption" for an AWS service, it's most likely KMS
1. AWS manages encryption keys for us
1. Fully integrated with IAM for authorization
1. Easy way to control access to your data
1. Able to audit KMS Key usage using CloudTrail
1. Seamlessly integrated into most AWS services (EBS, S3, RDS, SSM ... )
1. Never ever store your secrets in plaintext, especially in your code!
1. KMS Key Encryption also available through API calls (SDK, CLI)
1. Encrypted secrets can be stored in the code / environment variables
1. you never access to the keys, but using a API call to use it

- **Key Types of KMS**
  - Symmetric: Single AES256 for both encryption and decryption
  - Asymmetric: Key Pairs, Public key for outsider to encrypt their data
  ![alt text](assets/image-157.webp)
- KMS keys are scoped in region
![alt text](assets/image-158.webp)
- **Key Policies**
  - control access to KMS keys similar to S3 bucket policies
  - differet from S3 policies, you cannot control access without policies
  ![alt text](assets/image-159.webp)

- **Multi-Region Keys**
  - replica identical keys from the main region to others
  - is used for encryption in the A region and decryption in B Region without re-encryptions or making API calls
  - KMS Multi-Region are NOT global (Primary + Replicas)
  - Each Multi-Region key is managed independently
  - exmaples:
  ![alt text](assets/image-160.webp)

- **S3 Replicate with Encryption**
  ![alt text](assets/image-161.webp)

## SSM Parameter Store
1. Secure storage for configuration and secrets
1. Optional Seamless Encryption using KMS
1. Serverless, scalable, durable, easy SDK
1. Version tracking of configurations / secrets
1. Security through IAM
1. Notifications with Amazon EventBridge
1. Integration with CloudFormation
![alt text](assets/image-163.webp)

## AWS Secrets Manager
1. different from SSM parameter store, this one can force rotation of secrets every N days 
1. Automate generation of secrets on rotation (uses Lambda)
1. Integration with Amazon RDS (MySQL, PostgreSQL, Aurora)
1. Secrets are encrypted using KMS
1. Mostly meant for RDS integration

## AWS Certificate Manager (ACM)
1. provision, manage and deploy TLS certificates for in-flight encryption
1. cert for HTTPS
![alt text](assets/image-164.webp)

- to request a public cert:
    ![alt text](assets/image-165.webp)
- if you have your cert from elsewhere, there is no auto renewal for it
 ![alt text](assets/image-167.webp)
 ![alt text](assets/image-168.webp)
 ![alt text](assets/image-169.webp)

 ## WAF
 - protect you @ L7
 - can be deployed on ALB, API GATEWAY, CloudFront, Cognito user pool...
 ![alt text](assets/image-170.webp)
 ![alt text](assets/image-171.webp)

 ## Shield 
 - free DDoS protection
 - optional DDoS Advanced

 ## Firewall Manager
 - Manange rules across all accounts in Organisation
 1. Security policy: common set of security rules
1. WAF rules (Application Load Balancer, API Gateways, CloudFront)
1. AWS Shield Advanced (ALB, CLB, NLB, Elastic IP, CloudFront)
1. Security Groups for EC2, Application Load BAlancer and ENI resources in VPC
1. AWS Network Firewall (VPC Level)
1. Amazon Route 53 Resolver DNS Firewall
1. Policies are created at the region level
1. Rules are applied to new resources as they are created (good for
compliance) across all and future accounts in your Organization

## WAF vs Firewall Manager vs Shield 
![alt text](assets/image-172.webp)

## GuradDuty
- ![alt text](assets/image-173.webp)

## Amazon Inspector
- auto security assessment for EC2 instances, ECR images, lambda, 
- CVE search and network reachability

## AWS Security Hub performs security best practice checks, aggregates alerts, and enables automated remediation.

---
<br>
<br>
<br>
<br>
<br>
<br>
<br>

# Chapter 21: VPC
![alt text](assets/image-174.webp)
## VPC
1. VPC is scoped by regions
1. CIDR of your subnet should not overlap
1. technically, VPC is a IP pools

## Subnet
1. subnet is used for clarify boundaries of networks and instances

## IGW
- allow resources in access the Internet
- IGW cannot access Internet on their own, you should edit **route table**
- **ONE VPC one IGW**
- to have access to the internet, your route table should associate the public subnet **AND** edit the route 

## Bastion Hosts
- a way to SSH to private EC2 instances
- bastion hosts must be in public subnet 
![alt text](assets/image-175.webp)
- basically is using your bastion host to SSH into your private instances

## NAT(Network Address Translation)
- **NAT Instance**
![alt text](assets/image-176.webp)
- **NAT Gateway**
    - no more instance but AWS managed NAT
    - AWS-managed NAT, higher bandwidth, high availability, no administration
  - Pay per hour for usage and bandwidth
  - NATGW is created in a specific Availability Zone, uses an Elastic IP
  - Can't be used by EC2 instance in the same subnet (only from other
subnets)
  - Requires an IGW (Private Subnet => NATGW => IGW)
  - 5 Gbps of bandwidth with automatic scaling up to 100 Gbps
  - No Security Groups to manage / required
![alt text](assets/image-177.webp)

## Security Groups and NACL
- Security is stateful and NACL is not 
- that means whatever can go inbound from **Security Groups** can go out, **NACL** is not
![alt text](assets/image-178.webp)
- breifly, NACL defines inbound and outbound seperately, and Security Groups did that at once. Fuerther more, NACL is "outside" your subnet and Security Groups are in your subnets
- one NACL per subnet and new subnets are assigned by default NACL
- one subnet can only have one NACL, but one NACL can be associate with multiple subnets
- NACL rules have priority, simaller the number is, more priority that rule has
- **NACL is great for blocking specific IP at the subnet level**
![alt text](assets/image-179.webp)

## Ephemeral Ports
- ephemeral ports are on the clients for establishing a connection to the fixed port on the server
![alt text](assets/image-180.webp)
- because NACL must define ports on rules, your destination client ephemeral ports should be a range like this:
![alt text](assets/image-181.webp)

## SG vs NACL
![alt text](assets/image-182.webp)

## VPC Peering
- connect to VPC together like they are in the same network
1. Privately connect two VPCs using AWS'
network
1. Make them behave as if they were in the
same network
1. Must not have overlapping CIDRs
1. **VPC Peering connection is NOT transitive**
(must be established for each VPC that
need to communicate with one another)
1. also you need to update route tables in each VPC subnet to ensure the instances can communicate with each other

- VPC peering can be cross regions and accounts
- once you peered your VPCS, maintain them like one VPC

## VPC endpoint
- you want to connect your private instances to the public resources but you dont want do it publically, using a VPC endpoints to access AWS resources 
![alt text](assets/image-183.webp)
- types of endpoints
- ![alt text](assets/image-184.webp)
- always prefer Gateway Endpoint and Interface Gateway only for on-premise resources, different VPC or different region

## VPC Flow logs
1. Capture information about IP traffic going into your interfaces:
1. VPC Flow Logs
1. Subnet Flow Logs
1. Elastic Network Interface (ENI) Flow Logs
1. Helps to monitor & troubleshoot connectivity issues
1. Flow logs data can go to S3, CloudWatch Logs, and Kinesis Data Firehose
1. Captures network information from AWS managed interfaces too: ELB,
RDS, ElastiCache, Redshift, WorkSpaces, NATGW,Transit Gateway ...
![alt text](assets/image-185.webp)

## AWS S2S VPN
- used for VPC and your own data center connection
- you need a **VGW** vitrual private gateway one your VPC and a **CGW** customer gateway on your data center. After all this , you should enable route propagation
![alt text](assets/image-186.webp)
![alt text](assets/image-187.webp)

## Direct Connect (DX)
- provide a dedicated private connection from a remote network to your VPC
- different from VPN but still need a VGW
- able to access AWS resources in one connection
- is not public connection
![alt text](assets/image-188.webp)

- **If you want to connect to multiple VPC**: use **DX Gateway**
![alt text](assets/image-189.webp)
 
**Warning, DX usally takes more than a MONTH to establish**
![alt text](assets/image-190.webp)
![alt text](assets/image-191.webp)
![alt text](assets/image-192.webp)

- DX IS expensivee, using S2S VPN as a backup

## Transit Gateway
- network topology can be DIFFICULT TO HANDLE
- Transit Gateway simplify this
- only way to support multi-cast 
![alt text](assets/image-193.webp)
![alt text](assets/image-194.webp)
![alt text](assets/image-195.webp)

## Traffic Mirroring
- mirroring traffic from A TO B optional with filters for troubleshooting

## IPV6
![alt text](assets/image-196.webp)

## VPC session summary
![alt text](assets/image-197.webp)
![alt text](assets/image-198.webp)
![alt text](assets/image-199.webp)

## VPC COST
- free traffic in
- free traffic within AZ
- charged across AZs and regions
- public is expensiver than private
- ![alt text](assets/image-200.webp)
- to minimize cost:
  - less Egress Traffic
  - more Ingress Traffic
  - choose DX location that are co-locted in the same AWS region 
- S3 cost
 - ![alt text](assets/image-201.webp)

- gateway cost
  - ![alt text](assets/image-202.webp)

## Protection of VPC
- **Network Firewall**: protect your VPC outside it @ L3 TO L7

---
<br>
<br>
<br>
<br>
<br>
<br>
<br>

# Chapter 22: DR and Migration
1. What kind of disaster recovery?
1. On-premise => On-premise: traditional DR, and very expensive
1. On-premise => AWS Cloud: hybrid recovery
1. AWS Cloud Region A => AWS Cloud Region B
1. Need to define two terms:
1. RPO: Recovery Point Objective
1. RTO: Recovery Time Objective

![alt text](assets/image-203.webp)
- Strategies to DR
  - Backup and Recovery
  - Pilot Light: a small version of app always running in cloud 
  - Warm Standby
  - Multi-Site
  - All Multi Region
  - ![alt text](assets/image-204.webp)

## DMS Database Migration Service
![alt text](assets/image-205.webp)
- using SCT(Schema Convertion tool) to convert OLTP to SQL and OLAP to Redshift

![alt text](assets/image-206.webp)

## AWS Backup
- a center place for backup everything
![alt text](assets/image-207.webp)

## AWS application Discovery Service and migration service
- ![alt text](assets/image-208.webp)
- ![alt text](assets/image-209.webp)

---
<br>
<br>
<br>
<br>
<br>
<br>
<br>

# Chapter 23: Strategies 
## Event Processing
![alt text](assets/image-210.webp)
![alt text](assets/image-211.webp)
## Caching
![alt text](assets/image-212.webp)

## HPC
- Data Management and Transfer
  - DX for incredible network spped
  - snowfamily for physical data transaction
  - DataSync for large data copy
- Compute and networking
  - EC2 CPU/GPU OPT
  - placement groups: cluster for good network performance
  - EC2 inhanced networking (SR-IOV)
    - higher bandwidth, PPS, low latency
    - Elastic Network Adapter ENA
    - intel 82599
  - EFA (Elastic Fiber Adapter) improved ENA for Linux only
  - this bad boy will bypass the kernal to get best HPC networks
- Storage
  - EBS (although it is attached by networks, EBS is a instance storage because of method to access and the interface is not via networks)
  - INSTANCE STORE
  - S3
  - EFS
  - FSx 
- Automation and Orchestration
  - AWS batch
  - ParallelCluster

## HA
- Remember, HA is NOT DR
- **HA** considers availbility within the same Region arcoss AZs for minor issues backup
- **DR** is designed for extrem condition when the whole region is down and rebuilding or transfer services into another region
- First way to do HA, is make a standby instances or ASG. If the main server accurr some errors, cloudwatch alarm will trigger a lambda function to start that standby and even attached the original elastic ip to the standby one.
- similar with ASG
- ASG + EBS
  - use a lifecycle hook when main ASG is down to build a snapshot of EBS to S3. Afterwards create a new EBS volume with that snapshot

  ---
<br>
<br>
<br>
<br>
<br>
<br>
<br>

# Chapter 24: Other Services
## Deploying and Managing Infrastructure at Scale Section
- CloudFormation

![alt text](assets/image-213.webp)
- Benifits:
  - Infrastrutres as codes
  - save costs
  - great for productivity
  - don't re-invent the wheel
  - support almost all services
![alt text](assets/image-214.webp)
![alt text](assets/image-215.webp)

- SES: simple email service
![alt text](assets/image-216.webp)

- Amazon Pinpoint for ADs and Marketing
![alt text](assets/image-217.webp)

- Systems Manager SSM Sesion Manager: no SSH or port 22 for EC2 connection
![alt text](assets/image-218.webp)

- Cost Explorer: literally
- Cost Anomaly Detection: Literally

- AWS outposts
![alt text](assets/image-219.webp)
 hybrid cloud but further

- AWS batch
  - Fully managed batch processing at any scale
  - Efficiently run 100,000s of computing batch jobs on AWS
  - A "batch" job is a job with a start and an end (opposed to continuous)
  - Batch will dynamically launch EC2 instances or Spot Instances
  - AWS Batch provisions the right amount of compute / memory
  - You submit or schedule batch jobs and AWS Batch does the rest!
  - Batch jobs are defined as Docker images and run on ECS
  - Helpful for cost optimizations and focusing less on the infrastructure
![alt text](assets/image-220.webp)

- AppFLOW
![alt text](assets/image-221.webp)

- AWS Amplify: build your fullstack app or web using all bucket of AWS
![alt text](assets/image-222.webp)
- kind of like beanstalk

- Instance Scheduler: literally but through CloudFormation
![alt text](assets/image-223.webp)

  ---
<br>
<br>
<br>
<br>
<br>
<br>
<br>

# Chapter 25: Whitepaper
![alt text](assets/image-224.webp)
![alt text](assets/image-225.webp)

- Trusted Adviser: advices to do sth


![alt text](assets/image-226.webp)

EOF