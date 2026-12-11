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

![summery of chapter 1](image.png)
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
![alt text](image-1.png)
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
  ![what suit for me](image-3.png)
  ![Dedicated Instances versus Dedicated Host](image-2.png)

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
![alt text](image-4.png) 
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
![summary of EBS](image-5.png)
![summary of EFS](image-6.png)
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
  ![alt text](image-7.png)
  ![alt text](image-8.png)
- NLB: network, TCP TLS UDP (L4)
  - NLB can balance ALB
  ![alt text](image-9.png)
  ![alt text](image-10.png)
- GWLB: gateway, IP Protocol (L3)
  - it can LB 3rd party services
  ![alt text](image-11.png) 
4. `Session Affiniy` or Sticky Sessions is mean that the same client always get service from the same server or instance. Except GWLB, rest of ELB are availble.
1. CLB, ALB use cookies to do that.
1. Application based cookies: **custom cookies** and **Application cookies**
1. Duration based cookies: generate by loadbalance
1. **`Cross Zone Load Balancing`** CLB ALB would not charge for CZLB, but NLB GWLB does
![alt text](image-12.png)

1. **`SSL`**: allow your client and load balancer to be encrypted in transit (in flight encrytion)
1. **`TLS`**: newer veriosn of SSL, stands for *Transport layer Security*
1. You should attach certification from Certifcate Authorities to load balancer

1. **`SNI`** server name indication
- SNI solves the problem of loading multiple SSL certification onto one web server to serve multiple websit
- SNi ONLY Works for ALB and NLB and CloudFront
- ![alt text](image-13.png)

1. Conection Drainning is basically a Health cheack, it let unhealthy instance finishs in-flight jobs or request before de-registering 

## Auto Scaling Groups for Scalability
1. ASG is pretty much the same as you have learned before.
- ![alt text](image-14.png)
2. policies of ASG: 
- Dynamic
- Schedule
- Predictive

3. metric to scale on: CPU utilization, RequestCountPerTarget, Average Network in/out, Any custom metirc
1. default cooldown period is 5 minuts
1. use public AMI for faster deployment and flexible cooldown times 