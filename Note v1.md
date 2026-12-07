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

# Chapter 2: EC2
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

