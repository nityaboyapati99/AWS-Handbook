# AWS Solutions Architect Associate — Handbook

> A quick-reference guide covering all SAA-C03 services, how they connect, and multi-service scenario pointers.

---

# TABLE OF CONTENTS

1. [Compute](#compute)
2. [Storage](#storage)
3. [Networking & Content Delivery](#networking)
4. [Databases](#databases)
5. [Migration & Transfer](#migration)
6. [Security, Identity & Compliance](#security)
7. [Application Integration](#integration)
8. [Containers & Serverless](#serverless)
9. [Monitoring & Management](#monitoring)
10. [Analytics](#analytics)
11. [Machine Learning](#ml)
12. [Multi-Service Scenarios](#scenarios)

---

# 1. COMPUTE <a name="compute"></a>

---

## EC2 — Elastic Compute Cloud

**What it is:** Virtual machines in the cloud. You choose the OS, CPU, memory, storage.

### Instance Types

| Type                       | Use Case                            |
| -------------------------- | ----------------------------------- |
| General Purpose (t3, m6i)  | Web servers, small DBs              |
| Compute Optimized (c6i)    | HPC, batch processing, ML inference |
| Memory Optimized (r6i, x1) | In-memory DBs, real-time big data   |
| Storage Optimized (i3, d3) | High IOPS, data warehousing         |
| Accelerated (p4, g5)       | GPU workloads, ML training          |

### Purchasing Options

- **On-Demand** — pay per second, no commitment, most expensive
- **Reserved (1 or 3 yr)** — up to 72% savings (all upfront payment), commit to instance type/region
- **Convertible Reserved** — flexible instance type, typically 30-54% savings depending on payment option
- **Savings Plans** — commit to $/hr spend, flexible across compute types
- **Spot** — up to 90% savings, can be interrupted (2-min notice for capacity reclaim only; no notice for price-based termination), use for fault-tolerant workloads only
- **Dedicated Host** — physical server for you, needed for BYOL (Bring Your Own License)
- **Dedicated Instance** — runs on hardware dedicated to you, but AWS manages the host

### Storage Options for EC2

- **EBS (Elastic Block Store)** — persistent block storage, stays after instance stop
- **Instance Store** — ephemeral, fastest, lost when instance stops
- **EFS** — shared file system, multiple EC2s can mount it simultaneously

### EC2 Auto Scaling

- **Dynamic Scaling** — scale based on CloudWatch metrics (CPU, requests)
- **Scheduled Scaling** — scale at known times
- **Predictive Scaling** — ML-based, forecasts load
- **Scale-in protection** — prevents specific instances from being terminated during scale-in
- **Warm pools** — pre-initialized instances waiting to launch, reduces cold start

### Key Connections

- EC2 → EBS (block storage)
- EC2 → EFS (shared file storage)
- EC2 → S3 (object storage via SDK/CLI)
- EC2 → RDS (database)
- EC2 → ALB/NLB (load balancing)
- EC2 → IAM Role (permissions — never store credentials on EC2)
- EC2 → SSM (patch/manage without SSH)
- EC2 → CloudWatch (metrics/logs)

### Exam Traps

- Spot instances interrupted → use for stateless, fault-tolerant workloads only
- Reserved instances are for specific regions/AZs — Convertible if you need flexibility
- Instance store = fast but ephemeral — don't use for anything you need to keep
- Dedicated Host ≠ Dedicated Instance — Host gives you physical server control (BYOL)

---

## AMI — Amazon Machine Image

**What it is:** Template to launch EC2 instances (OS + pre-installed software + config)

- **AWS Managed AMIs** — Amazon Linux, Windows, Ubuntu
- **Custom AMIs** — your own golden image, speeds up auto scaling launch time
- **Marketplace AMIs** — third-party software pre-installed
- AMIs are **region-specific** — copy to other regions if needed
- Can be shared across accounts

---

## ELB — Elastic Load Balancer

**What it is:** Distributes incoming traffic across multiple targets (EC2, Lambda, containers)

### Types

| Type              | Layer     | Use Case                                        |
| ----------------- | --------- | ----------------------------------------------- |
| ALB (Application) | Layer 7   | HTTP/HTTPS, path/host-based routing, WebSockets |
| NLB (Network)     | Layer 4   | TCP/UDP, ultra-low latency, static IP, gaming   |
| GLB (Gateway)     | Layer 3   | Inline security appliances (firewalls, IDS/IPS) |
| CLB (Classic)     | Layer 4/7 | Legacy, avoid for new workloads                 |

### ALB Features

- Path-based routing: `/api` → Target Group A, `/web` → Target Group B
- Host-based routing: `api.example.com` vs `web.example.com`
- Weighted routing across target groups
- Supports Lambda as target
- X-Forwarded-For header → original client IP

### NLB Features

- Handles millions of requests per second
- Static IP / Elastic IP per AZ
- Preserves source IP
- Used with PrivateLink

### Key Connections

- ELB → EC2 / ECS / Lambda (targets)
- ELB → ACM (SSL certificates)
- ELB → WAF (only ALB)
- ELB → CloudWatch (access logs, metrics)
- ELB → Route 53 (DNS alias record)
- ELB → Auto Scaling Group (health checks trigger replacement)

---

## Lambda

**What it is:** Serverless compute — run code without managing servers. Triggered by events.

- Max execution time: **15 minutes**
- Memory: 128MB – 10GB (check AWS docs as limits are periodically updated)
- Scales automatically, pay per invocation + duration
- Supports: Node.js, Python, Java, Go, Ruby, .NET, custom runtimes

### Triggers

- API Gateway, ALB, S3 events, DynamoDB Streams, Kinesis, SQS, SNS, EventBridge, CloudFront (Lambda@Edge)

### Key Connections

- Lambda → S3 (read/write objects)
- Lambda → DynamoDB (read/write)
- Lambda → RDS Proxy (connect to RDS — use proxy to avoid connection exhaustion)
- Lambda → SQS (poll queue)
- Lambda → SNS (trigger on notification)
- Lambda → API Gateway (backend for REST/HTTP API)
- Lambda → VPC (can run inside VPC to access private resources, but loses internet access unless NAT Gateway/Instance is configured)
- Lambda → IAM Role (execution role for permissions)

### Exam Traps

- Lambda outside VPC cannot access private RDS — put it inside VPC or use RDS Proxy
- Lambda@Edge runs at CloudFront edge locations — for low-latency customisation
- Cold starts — use Provisioned Concurrency to pre-warm
- 15-min limit — not for long-running jobs, use ECS/Fargate or Step Functions

---

## ECS — Elastic Container Service

**What it is:** Managed container orchestration for Docker containers

### Launch Types

- **EC2 launch type** — you manage the EC2 instances, more control
- **Fargate launch type** — serverless containers, AWS manages infrastructure

### Key Concepts

- **Task Definition** — blueprint (image, CPU, memory, ports)
- **Task** — running instance of a task definition
- **Service** — maintains desired number of tasks, integrates with ALB
- **Cluster** — logical group of tasks/services

### Key Connections

- ECS → ECR (pull container images)
- ECS → ALB (route traffic to containers)
- ECS → IAM Role (task role for permissions)
- ECS → CloudWatch Logs (container logs)
- ECS → EFS (shared persistent storage for containers)
- ECS → Secrets Manager / Parameter Store (inject secrets)

---

## EKS — Elastic Kubernetes Service

**What it is:** Managed Kubernetes — run K8s without managing control plane

- Use when you already use Kubernetes or need K8s-native features
- Supports EC2 and Fargate node groups
- EKS Anywhere — run EKS on-premises

---

## Elastic Beanstalk

**What it is:** PaaS — deploy apps without managing infrastructure. AWS handles provisioning, load balancing, scaling, monitoring.

- Supports: Java, .NET, PHP, Node.js, Python, Ruby, Go, Docker
- You retain full control of underlying EC2 if needed
- Good for developers who don't want to manage infra

---

# 2. STORAGE <a name="storage"></a>

---

## S3 — Simple Storage Service

**What it is:** Object storage. Store any file, any size (up to 5TB per object). Unlimited capacity.

### Storage Classes

| Class                   | Use Case                       | Retrieval        |
| ----------------------- | ------------------------------ | ---------------- |
| S3 Standard             | Frequently accessed            | Milliseconds     |
| S3 Intelligent-Tiering  | Unknown access pattern         | Milliseconds     |
| S3 Standard-IA          | Infrequent access              | Milliseconds     |
| S3 One Zone-IA          | Infrequent, non-critical       | Milliseconds     |
| S3 Glacier Instant      | Archive, accessed once/quarter | Milliseconds     |
| S3 Glacier Flexible     | Archive                        | Minutes to hours |
| S3 Glacier Deep Archive | Long-term archive              | Up to 12 hours   |

### Key Features

- **Versioning** — keep multiple versions of objects
- **Lifecycle Rules** — auto-transition between storage classes or expire objects
- **Replication** — CRR (Cross-Region), SRR (Same-Region)
- **Event Notifications** → Lambda, SQS, SNS
- **S3 Select** — query CSV/JSON inside objects using SQL
- **Presigned URLs** — temporary access to private objects
- **MFA Delete** — require MFA to delete versioned objects
- **Object Lock** — WORM (Write Once Read Many), compliance mode
- **Transfer Acceleration** — use CloudFront edge locations to speed up uploads
- **Multipart Upload** — recommended for files >100MB, required for >5GB

### Security

- **Bucket Policy** — resource-based, controls who can access bucket
- **ACL** — legacy, use bucket policies instead
- **Block Public Access** — account or bucket level, overrides everything
- **SSE-S3** — AWS managed keys
- **SSE-KMS** — customer managed keys via KMS, audit trail
- **SSE-C** — customer provided keys
- **Client-side encryption** — encrypt before sending

### Key Connections

- S3 → CloudFront (CDN for static content)
- S3 → Lambda (event trigger on upload)
- S3 → Athena (query data directly)
- S3 → Glue (ETL, data catalog)
- S3 → Glacier (lifecycle archival)
- S3 → Replication → another S3 bucket (same or different region)
- S3 → VPC Endpoint (private access without internet)

---

## EBS — Elastic Block Store

**What it is:** Block storage attached to EC2. Like a hard drive for your VM.

### Volume Types

| Type    | Use Case                        | Max IOPS                            |
| ------- | ------------------------------- | ----------------------------------- |
| gp3     | General purpose, default        | 16,000                              |
| gp2     | General purpose, older          | 16,000                              |
| io1/io2 | High performance DBs            | 64,000 (256,000 with Block Express) |
| st1     | Throughput-optimized (big data) | 500                                 |
| sc1     | Cold HDD, lowest cost           | 250                                 |

- EBS volumes are **AZ-specific** — to move to another AZ, take snapshot → create volume in new AZ
- **Snapshots** — incremental backups stored in S3 (managed by AWS)
- Multi-attach: io1/io2 only — attach same volume to multiple EC2s in same AZ

### Key Connections

- EBS → EC2 (attached storage)
- EBS Snapshot → S3 (backup)
- EBS Snapshot → AMI (create machine image)
- EBS → KMS (encryption at rest)

---

## EFS — Elastic File System

**What it is:** Managed NFS (Network File System). Multiple EC2s can mount and share the same file system simultaneously.

- **Regional** — spans multiple AZs automatically
- **Performance Modes:** General Purpose, Max I/O
- **Throughput Modes:** Bursting, Provisioned, Elastic
- **Storage Tiers:** Standard, Infrequent Access (lifecycle policy moves files automatically)
- Linux only (NFSv4)
- More expensive than EBS but shared access

### Key Connections

- EFS → EC2 (multiple instances, shared access)
- EFS → ECS/Fargate (persistent container storage)
- EFS → Lambda (shared file access)
- EFS → KMS (encryption)
- EFS → VPC (mount target per AZ inside VPC)

---

## FSx

**What it is:** Managed file systems for specific workloads

| Type                        | Use Case                                          |
| --------------------------- | ------------------------------------------------- |
| FSx for Windows File Server | Windows SMB, Active Directory integration         |
| FSx for Lustre              | HPC, ML, fast scratch storage, integrates with S3 |
| FSx for NetApp ONTAP        | Multi-protocol, on-prem to cloud migration        |
| FSx for OpenZFS             | Linux workloads needing ZFS features              |

### Key Connections

- FSx for Windows → Active Directory (on-prem or AWS Managed AD)
- FSx for Lustre → S3 (lazy load data from S3, write back to S3)
- FSx → EC2 / ECS (mount as file system)

---

## Storage Gateway

**What it is:** Hybrid storage — connects on-premises to AWS storage seamlessly

### Types

| Type                    | What it does                                                      |
| ----------------------- | ----------------------------------------------------------------- |
| S3 File Gateway         | NFS/SMB interface on-prem → stores as objects in S3               |
| FSx File Gateway        | SMB on-prem → FSx for Windows (local cache for low latency)       |
| Volume Gateway (Stored) | Full data on-prem, async backup to S3 as EBS snapshots            |
| Volume Gateway (Cached) | Primary data in S3, frequently accessed cached on-prem            |
| Tape Gateway            | Virtual tape library → S3 Glacier (replace physical tape backups) |

### Key Connections

- Storage Gateway → S3 / Glacier (backend)
- Storage Gateway → EBS Snapshots (volume gateway)
- Storage Gateway → Direct Connect or VPN (private connectivity from on-prem)
- Storage Gateway → KMS (encryption)

---

## Snow Family

**What it is:** Physical devices to move large amounts of data to/from AWS when internet transfer is too slow/expensive

| Device                          | Storage            | Use Case                        |
| ------------------------------- | ------------------ | ------------------------------- |
| Snowcone                        | 8TB HDD / 14TB SSD | Small, rugged, edge collection  |
| Snowball Edge Storage Optimized | 80TB               | Large data migration            |
| Snowball Edge Compute Optimized | 42TB + GPU         | Edge computing + data transfer  |
| Snowmobile                      | 100PB              | Exabyte-scale migration (truck) |

- Data encrypted at rest (256-bit KMS)
- Snowball Edge can run EC2 instances and Lambda at the edge
- Use when: >1 week to transfer via internet, or no reliable internet

---

# 3. NETWORKING & CONTENT DELIVERY <a name="networking"></a>

---

## VPC — Virtual Private Cloud

**What it is:** Your private isolated network in AWS. All resources live inside a VPC.

### Components

- **Subnets** — subdivisions of VPC, tied to one AZ. Public (has route to IGW) or Private
- **Internet Gateway (IGW)** — allows internet access for public subnets
- **NAT Gateway** — allows private subnet instances to reach internet (outbound only), managed, AZ-specific
- **NAT Instance** — EC2-based NAT, self-managed, cheaper but less reliable
- **Route Tables** — control where traffic goes
- **Security Groups** — instance-level firewall, stateful (return traffic auto allowed)
- **NACL** — subnet-level firewall, stateless (must allow inbound AND outbound explicitly)
- **VPC Peering** — connect two VPCs privately (no transitive peering)
- **VPC Endpoints** — private access to AWS services without internet
  - **Gateway Endpoint** — S3 and DynamoDB only, free
  - **Interface Endpoint (PrivateLink)** — all other services, uses ENI, costs money
- **Flow Logs** — capture IP traffic metadata for VPC/subnet/ENI → CloudWatch or S3

### Key Connections

- VPC → Direct Connect (private dedicated line from on-prem)
- VPC → VPN (encrypted tunnel from on-prem over internet)
- VPC → Transit Gateway (hub connecting multiple VPCs + on-prem)
- VPC → VPC Peering (direct VPC-to-VPC)
- VPC → PrivateLink (expose services privately)

---

## Direct Connect

**What it is:** Dedicated private physical connection between on-premises and AWS. Not over the internet.

- Speeds: 1Gbps, 10Gbps, 100Gbps (hosted: 50Mbps–10Gbps)
- **Consistent latency**, no internet variability
- **Not encrypted by default** — add VPN over Direct Connect for encryption
- Takes weeks to provision
- **Direct Connect Gateway** — connect one Direct Connect to multiple VPCs across regions

### Connection Types

- **Dedicated** — physical port at AWS Direct Connect location, you own it
- **Hosted** — via a Direct Connect partner, shared capacity, faster to set up

### Key Connections

- Direct Connect → VGW (Virtual Private Gateway on VPC side)
- Direct Connect → Direct Connect Gateway → Multiple VPCs
- Direct Connect + VPN = encrypted private connection
- Direct Connect → Transit Gateway (for many VPCs)

---

## Site-to-Site VPN

**What it is:** Encrypted tunnel over the public internet between on-prem and AWS VPC

- Quick to set up (minutes vs weeks for Direct Connect)
- **VGW (Virtual Private Gateway)** — AWS side of VPN
- **CGW (Customer Gateway)** — on-prem device/software
- Two tunnels per VPN connection for redundancy
- Max bandwidth ~1.25Gbps

### Key Connections

- VPN → VGW → VPC
- VPN → Transit Gateway (attach multiple VPCs)
- VPN as backup for Direct Connect

---

## Transit Gateway

**What it is:** Central hub that connects multiple VPCs, VPNs, and Direct Connect connections. Solves the VPC peering mesh problem.

- Transitive routing — VPC A → TGW → VPC B → TGW → VPC C (all connected)
- Works across accounts (Resource Access Manager)
- **TGW Route Tables** — control which VPCs can talk to each other
- Multicast support

### Key Connections

- TGW → VPCs (multiple)
- TGW → Direct Connect Gateway
- TGW → Site-to-Site VPN
- TGW → another TGW (inter-region peering)

---

## Route 53

**What it is:** AWS DNS service + domain registration + health checking

### Routing Policies

| Policy       | Use Case                                            |
| ------------ | --------------------------------------------------- |
| Simple       | Single resource, no health check                    |
| Weighted     | Split traffic by % (A/B testing, gradual migration) |
| Latency      | Route to lowest latency region                      |
| Failover     | Active-passive, health check triggers failover      |
| Geolocation  | Route based on user's geographic location           |
| Geoproximity | Route based on location + bias (Traffic Flow)       |
| Multi-value  | Return multiple IPs, basic health check             |
| IP-based     | Route based on client IP CIDR                       |

### Key Connections

- Route 53 → ALB/NLB (Alias record)
- Route 53 → CloudFront (Alias record)
- Route 53 → S3 static website (Alias record)
- Route 53 → EC2 (A record)
- Route 53 Health Checks → SNS (alert on failure)
- Route 53 → on-prem DNS (Resolver inbound/outbound endpoints)

---

## CloudFront

**What it is:** CDN (Content Delivery Network) — caches content at edge locations worldwide for low latency

- **Origins:** S3, ALB, EC2, HTTP server, API Gateway
- **Edge Locations** — 400+ globally, cache content close to users
- **Regional Edge Cache** — between origin and edge, larger cache
- **TTL** — how long content is cached, controlled by Cache-Control headers or CloudFront settings
- **Invalidation** — force cache clear (costs money per path)
- **OAC (Origin Access Control)** — restrict S3 bucket to only allow CloudFront (replaces OAI)
- **Signed URLs** — time-limited access to specific file (e.g. video streaming)
- **Signed Cookies** — time-limited access to multiple files
- **Lambda@Edge** — run Lambda at edge locations (auth, redirects, header manipulation)
- **CloudFront Functions** — lightweight JS at edge, cheaper than Lambda@Edge, for simple transforms

### Key Connections

- CloudFront → S3 (static website / asset delivery)
- CloudFront → ALB (dynamic content)
- CloudFront → API Gateway (API acceleration)
- CloudFront → WAF (block malicious traffic at edge)
- CloudFront → ACM (SSL certificate — must be in us-east-1)
- CloudFront → Shield (DDoS protection)

---

## API Gateway

**What it is:** Managed service to create, publish, manage REST, HTTP, and WebSocket APIs

### Types

- **REST API** — full features, caching, usage plans, API keys
- **HTTP API** — simpler, cheaper, lower latency, OIDC/JWT auth
- **WebSocket API** — real-time two-way communication

### Key Connections

- API Gateway → Lambda (serverless backend)
- API Gateway → EC2 / ECS (HTTP backend)
- API Gateway → DynamoDB (direct integration)
- API Gateway → CloudFront (edge caching)
- API Gateway → Cognito (authentication)
- API Gateway → WAF (protection)

---

## Global Accelerator

**What it is:** Routes traffic through AWS global network to nearest AWS edge, improves performance for non-HTTP workloads

- Uses **Anycast IP** — two static IPs that work globally
- Works with TCP/UDP (NLB, ALB, EC2)
- **vs CloudFront:** CloudFront caches content, Global Accelerator routes traffic (no caching)
- Good for: gaming, IoT, VoIP, non-HTTP

---

# 4. DATABASES <a name="databases"></a>

---

## RDS — Relational Database Service

**What it is:** Managed relational database. AWS handles patching, backups, replication.

### Supported Engines

- MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, **Aurora**

### Key Features

- **Multi-AZ** — synchronous standby replica in another AZ, automatic failover, for HA not performance
- **Read Replicas** — async replication, for read scaling, can be cross-region
- **Automated Backups** — daily snapshot + transaction logs, restore to any point in time
- **Manual Snapshots** — persist until deleted
- **RDS Proxy** — connection pooling, reduces Lambda/serverless connection exhaustion
- **Encryption** — at rest (KMS), in transit (SSL), encrypt existing = snapshot → copy encrypted → restore
- **Parameter Groups** — DB engine config
- **Subnet Groups** — which subnets RDS can use (always use private subnets)

### Key Connections

- RDS → EC2 / Lambda (application layer)
- RDS → RDS Proxy (connection pooling)
- RDS → KMS (encryption)
- RDS → CloudWatch (metrics, enhanced monitoring)
- RDS → S3 (export snapshots, import/export data)
- RDS → Multi-AZ standby (HA)
- RDS Read Replica → another region (DR)

---

## Aurora

**What it is:** AWS-built relational DB, MySQL and PostgreSQL compatible. Up to 5x faster than MySQL, 3x faster than PostgreSQL.

### Key Features

- **Storage:** Auto-grows in 10GB increments up to 128TB, 6 copies across 3 AZs
- **Aurora Replicas** — up to 15, used for reads + automatic failover
- **Aurora Serverless v2** — auto-scales capacity instantly, good for variable workloads
- **Aurora Global Database** — primary region + up to 5 secondary regions, <1 second replication, for DR
- **Aurora Multi-Master** — multiple write nodes (rare exam topic)
- **Backtrack** — rewind DB to a point in time without restoring from backup (MySQL only)

### Key Connections

- Aurora → RDS Proxy (connection pooling)
- Aurora Global → secondary region (DR failover)
- Aurora → S3 (load/unload data)
- Aurora → Lambda (invoke from stored procedure)

---

## DynamoDB

**What it is:** Fully managed NoSQL key-value and document database. Serverless, millisecond latency at any scale.

### Key Concepts

- **Table → Items (rows) → Attributes (columns)**
- **Primary Key:** Partition Key only, or Partition Key + Sort Key
- **Read/Write Capacity:** Provisioned (fixed) or On-Demand (auto-scales)
- **DynamoDB Streams** — capture item-level changes, trigger Lambda
- **Global Tables** — multi-region, multi-active replication
- **DAX (DynamoDB Accelerator)** — in-memory cache, microsecond reads, sits in front of DynamoDB
- **TTL** — auto-delete items after expiry time
- **GSI (Global Secondary Index)** — query on non-primary key attributes, different partition key
- **LSI (Local Secondary Index)** — same partition key, different sort key, must be created at table creation

### Key Connections

- DynamoDB → Lambda (Streams trigger)
- DynamoDB → DAX (caching layer)
- DynamoDB → S3 (export table data)
- DynamoDB → IAM (fine-grained access control)
- DynamoDB Global Tables → multiple regions (active-active)
- DynamoDB → API Gateway (direct integration)

---

## ElastiCache

**What it is:** Managed in-memory caching. Reduces DB load for read-heavy workloads.

### Engines

| Engine    | Features                                                         |
| --------- | ---------------------------------------------------------------- |
| Redis     | Persistence, replication, pub/sub, sorted sets, Multi-AZ, backup |
| Memcached | Simple, multi-threaded, no persistence, horizontal scaling       |

- Use Redis when: you need persistence, replication, complex data types, pub/sub
- Use Memcached when: pure caching, simple, need multi-threading

### Caching Patterns

- **Lazy Loading** — cache miss → load from DB → store in cache
- **Write-through** — write to cache AND DB simultaneously
- **Session Store** — store user sessions in Redis (stateless apps)

### Key Connections

- ElastiCache → RDS (cache DB queries)
- ElastiCache → EC2 / Lambda (application reads from cache first)
- ElastiCache → CloudWatch (monitor cache hit/miss ratio)

---

## Redshift

**What it is:** Managed data warehouse for analytics. Columnar storage, petabyte-scale.

- **Redshift Serverless** — auto-scales, pay per use
- **Redshift Spectrum** — query S3 data directly without loading into Redshift
- **Enhanced VPC Routing** — force COPY/UNLOAD traffic through VPC
- **AQUA** — advanced query accelerator, distributed cache
- Not for OLTP (transactional), use for OLAP (analytical)

### Key Connections

- Redshift → S3 (COPY data in, UNLOAD data out)
- Redshift → Glue (ETL)
- Redshift Spectrum → S3 (query in place)
- Redshift → QuickSight (visualisation)
- Redshift → Kinesis / DMS (data ingestion)

---

## DocumentDB

**What it is:** MongoDB-compatible managed document database

- Good for: content management, catalogues, user profiles
- Stores JSON documents
- Scales storage automatically

---

## Neptune

**What it is:** Managed graph database

- Good for: social networks, recommendation engines, fraud detection, knowledge graphs
- Supports Gremlin and SPARQL query languages

---

## Keyspaces

**What it is:** Apache Cassandra-compatible managed database. Wide-column NoSQL.

---

## Timestream

**What it is:** Managed time-series database

- Good for: IoT sensor data, application metrics, telemetry

---

## QLDB — Quantum Ledger Database

**What it is:** Immutable, cryptographically verifiable transaction log

- Good for: financial transactions, audit history, supply chain
- Cannot be modified once written

---

# 5. MIGRATION & TRANSFER <a name="migration"></a>

---

## DMS — Database Migration Service

**What it is:** Migrate databases to AWS with minimal downtime

### Migration Types

- **Homogeneous** — same engine (MySQL → MySQL), simple
- **Heterogeneous** — different engine (Oracle → Aurora), use SCT first
- **SCT (Schema Conversion Tool)** — converts schema/code for heterogeneous migrations
- **CDC (Change Data Capture)** — ongoing replication after initial load (keeps source in sync)

### Key Connections

- DMS → RDS / Aurora / Redshift / DynamoDB / S3 (targets)
- DMS → any RDBMS on EC2 or on-prem (source)
- DMS → Replication Instance (EC2 that runs DMS, inside VPC)

---

## DataSync

**What it is:** Online data transfer service — move data between on-prem and AWS storage, or between AWS storage services

- Transfers: NFS, SMB (on-prem) → S3, EFS, FSx
- Scheduled or one-time
- Automatic encryption, integrity verification
- Much faster than manual transfer scripts
- **DataSync Agent** — installed on-prem (VM)

### Key Connections

- DataSync → S3 / EFS / FSx (destinations)
- DataSync → Direct Connect or VPN (private transfer path)
- DataSync Agent → on-prem NAS/NFS/SMB

---

## Transfer Family

**What it is:** Managed SFTP, FTPS, FTP server that stores files directly in S3 or EFS

- For customers/partners who use legacy FTP workflows
- No infrastructure to manage

---

## Application Migration Service (MGN)

**What it is:** Lift-and-shift migration of physical/virtual servers to AWS EC2

- Continuous block-level replication
- Replaces SMS (Server Migration Service)

---

## Application Discovery Service

**What it is:** Discover on-prem servers, dependencies, and performance data to plan migration

---

## Migration Hub

**What it is:** Central dashboard to track migration progress across multiple tools (DMS, MGN, etc.)

---

# 6. SECURITY, IDENTITY & COMPLIANCE <a name="security"></a>

---

## IAM — Identity and Access Management

**What it is:** Control who can do what in AWS

### Key Concepts

- **Users** — individual identities, long-term credentials (avoid for apps)
- **Groups** — collection of users, attach policies to group
- **Roles** — assumed by services/users/apps, temporary credentials
- **Policies** — JSON documents defining permissions
  - **Managed Policies** — AWS-managed or customer-managed, reusable
  - **Inline Policies** — embedded in user/group/role, 1:1 relationship
- **Permission Boundary** — sets max permissions a role/user can have
- **SCP (Service Control Policy)** — org-level guardrails, applied to accounts/OUs
- **Resource-based Policies** — attached to resources (S3 bucket policy, KMS key policy)

### Policy Evaluation Logic

1. Explicit Deny → always wins
2. SCP → must allow
3. Permission Boundary → must allow
4. Identity Policy → must allow
5. Resource Policy → can grant access

### Key Connections

- IAM Role → EC2 (instance profile)
- IAM Role → Lambda (execution role)
- IAM Role → ECS Task (task role)
- IAM → STS (assume role, generate temp credentials)
- IAM → Organizations (SCPs)

---

## KMS — Key Management Service

**What it is:** Create and manage encryption keys used across AWS services

- **CMK (Customer Managed Key)** — you create, control, rotate
- **AWS Managed Key** — AWS creates per service (e.g. aws/s3), less control
- **AWS Owned Key** — AWS internal, no visibility
- Key rotation: automatic (yearly) for CMKs
- **KMS Multi-Region Keys** — replicate key to other regions (for global encryption)
- Envelope encryption — KMS encrypts a data key, data key encrypts data

### Key Connections

- KMS → S3, EBS, RDS, DynamoDB, Lambda, Secrets Manager, SSM (encryption)
- KMS → CloudTrail (audit all key usage)

---

## Secrets Manager

**What it is:** Store, rotate, and retrieve secrets (DB passwords, API keys)

- **Auto rotation** — built-in Lambda rotates secrets on schedule
- **RDS integration** — automatic rotation for RDS/Aurora credentials
- Cross-account access via resource policy
- vs SSM Parameter Store: Secrets Manager costs more but has auto-rotation and better secret management

---

## SSM Parameter Store

**What it is:** Store configuration data and secrets (cheaper than Secrets Manager)

- **Standard** — free, 4KB limit
- **Advanced** — costs money, 8KB, parameter policies (TTL/expiry)
- SecureString type — encrypted with KMS
- No auto-rotation (use Lambda if needed)

---

## WAF — Web Application Firewall

**What it is:** Filter HTTP/HTTPS traffic based on rules (block IPs, SQL injection, XSS)

- Attaches to: **ALB, API Gateway, CloudFront, AppSync**
- **Web ACL** — collection of rules
- **Managed Rule Groups** — pre-built rules from AWS or marketplace
- **Rate-based rules** — block IPs exceeding request rate (DDoS protection)

---

## Shield

**What it is:** DDoS protection

- **Shield Standard** — free, automatic, protects against common L3/L4 attacks
- **Shield Advanced** — paid, 24/7 DRT support, financial protection, L7 protection with WAF

---

## GuardDuty

**What it is:** Intelligent threat detection using ML — analyses CloudTrail, VPC Flow Logs, DNS logs

- No agents needed
- Detects: crypto mining, credential theft, unusual API calls, port scanning
- Findings → EventBridge → Lambda/SNS for automated response

---

## Inspector

**What it is:** Automated vulnerability scanning for EC2, ECR container images, Lambda

- Checks for: CVEs, network exposure, unintended access
- Continuously scans, not just on-demand

---

## Macie

**What it is:** Uses ML to discover and protect sensitive data (PII) in S3

- Finds: credit card numbers, SSNs, passport numbers
- Sends findings to EventBridge

---

## Config

**What it is:** Track configuration changes to AWS resources over time, check compliance

- **Config Rules** — define desired state, flag non-compliant resources
- **Remediation** — auto-fix via SSM Automation
- **Aggregator** — multi-account, multi-region view

---

## CloudTrail

**What it is:** Audit log of all API calls made in your AWS account (who did what, when, from where)

- Enabled by default, 90-day history in console
- **Trail** — send logs to S3 for longer retention
- **Management Events** — control plane (create/delete/modify resources)
- **Data Events** — S3 object-level, Lambda invocations (disabled by default, extra cost)
- **Insights** — detect unusual activity patterns

---

## Cognito

**What it is:** User authentication for web/mobile apps

- **User Pools** — user directory, sign-up/sign-in, JWT tokens
- **Identity Pools** — grant AWS credentials to authenticated users (federated identity)
- Supports: social login (Google, Facebook), SAML, OIDC

---

## Organizations

**What it is:** Manage multiple AWS accounts centrally

- **Root → OUs (Organisational Units) → Accounts**
- **SCPs** — guardrails applied to OUs/accounts (cannot override root)
- **Consolidated Billing** — one bill for all accounts, volume discounts
- **Delegated Admin** — give an account admin rights for specific services

---

# 7. APPLICATION INTEGRATION <a name="integration"></a>

---

## SQS — Simple Queue Service

**What it is:** Managed message queue — decouple producers from consumers

### Queue Types

| Type     | Use Case                                                           |
| -------- | ------------------------------------------------------------------ |
| Standard | At-least-once delivery, best-effort ordering, unlimited throughput |
| FIFO     | Exactly-once, strict ordering, 300 msg/s (3000 with batching)      |

### Key Concepts

- **Visibility Timeout** — time message is hidden after consumer receives it (default 30s)
- **Dead Letter Queue (DLQ)** — messages that fail processing after max retries go here
- **Long Polling** — wait up to 20s for messages (reduces empty responses, cheaper)
- **Short Polling** — immediate response even if empty
- **Message Retention** — 1 min to 14 days (default 4 days)
- **Max Message Size** — 256KB (use S3 for larger payloads via Extended Client)
- **Delay Queue** — delay message delivery up to 15 minutes

### Key Connections

- SQS → Lambda (event source mapping, polls queue)
- SQS → EC2 / ECS (consumers poll queue)
- SQS → SNS (fan-out pattern: SNS → multiple SQS queues)
- SQS → S3 Event Notifications

---

## SNS — Simple Notification Service

**What it is:** Managed pub/sub messaging — one message to many subscribers

- **Topics** — channel that publishers send to
- **Subscriptions** — SQS, Lambda, HTTP/HTTPS, Email, SMS, mobile push
- **Fan-out pattern** — SNS topic → multiple SQS queues (parallel processing)
- **FIFO Topics** — ordered delivery to FIFO SQS queues
- **Message Filtering** — subscribers only receive messages matching their filter policy
- No message persistence — if subscriber is down, message is lost (use SQS for durability)

---

## EventBridge

**What it is:** Serverless event bus — route events from AWS services, SaaS apps, or custom apps to targets

- **Default Event Bus** — AWS service events
- **Custom Event Bus** — your app events
- **Partner Event Bus** — SaaS events (Datadog, Zendesk, etc.)
- **Rules** — match event patterns → route to target
- **Targets** — Lambda, SQS, SNS, ECS, Step Functions, API Gateway, Kinesis
- **Scheduled Rules** — cron-like scheduling (replaces CloudWatch Events)
- **Pipes** — point-to-point integration with filtering and enrichment

---

## Step Functions

**What it is:** Orchestrate multi-step workflows using state machines

- **Standard Workflows** — long-running (up to 1 year), exactly-once, audit history
- **Express Workflows** — high-volume, short-duration (up to 5 min), at-least-once
- Replace complex Lambda chains with visual workflows
- Built-in error handling, retries, parallel execution

---

## Kinesis

**What it is:** Real-time streaming data ingestion and processing

### Services

| Service                | Use Case                                                      |
| ---------------------- | ------------------------------------------------------------- |
| Kinesis Data Streams   | Real-time custom processing, low latency                      |
| Kinesis Data Firehose  | Load streaming data to S3/Redshift/OpenSearch/Splunk, no code |
| Kinesis Data Analytics | SQL or Apache Flink on streaming data                         |
| Kinesis Video Streams  | Stream video for ML/analytics                                 |

### Kinesis Data Streams

- **Shards** — unit of capacity (1MB/s in, 2MB/s out per shard)
- **Retention** — 24hrs default, up to 365 days
- **Consumers** — Lambda, EC2, KDA, Firehose
- **Enhanced Fan-out** — 2MB/s per consumer per shard (parallel)

---

## MQ

**What it is:** Managed message broker for ActiveMQ and RabbitMQ

- Use when: migrating on-prem apps that use AMQP, MQTT, STOMP protocols
- Use SQS/SNS for new cloud-native apps

---

# 8. CONTAINERS & SERVERLESS <a name="serverless"></a>

---

## ECR — Elastic Container Registry

**What it is:** Managed Docker container image registry

- **Private** — your images, access controlled by IAM
- **Public** — public images (ECR Public Gallery)
- Integrated with ECS, EKS, Lambda container images
- Image scanning for vulnerabilities
- Lifecycle policies — auto-delete old images

---

## App Runner

**What it is:** Fully managed service to deploy containerised web apps and APIs without managing infra

- Point to ECR image or source code repo → App Runner handles the rest
- Auto-scaling, load balancing, TLS, CI/CD

---

## SAM — Serverless Application Model

**What it is:** Framework for building serverless apps — extends CloudFormation with simplified syntax

- Transforms SAM template → CloudFormation template
- Local testing with `sam local invoke`

---

# 9. MONITORING & MANAGEMENT <a name="monitoring"></a>

---

## CloudWatch

**What it is:** Monitoring and observability for AWS resources and applications

### Components

- **Metrics** — numerical data points (CPUUtilization, NetworkIn, custom metrics)
- **Alarms** — trigger actions when metric crosses threshold (SNS, Auto Scaling, EC2 action)
- **Logs** — collect, store, query log data from EC2, Lambda, ECS, etc.
  - **Log Groups** → **Log Streams**
  - **Metric Filters** — extract metrics from logs
  - **Log Insights** — query logs with SQL-like syntax
- **Dashboards** — visualise metrics across services/regions
- **Events/EventBridge** — respond to state changes (now mostly EventBridge)
- **CloudWatch Agent** — collect system-level metrics and logs from EC2 (memory, disk — not default)
- **Container Insights** — ECS/EKS metrics and logs
- **Application Insights** — monitor .NET, SQL Server apps automatically

---

## CloudFormation

**What it is:** Infrastructure as Code — define AWS resources in JSON or YAML templates

- **Stacks** — deployed instance of a template
- **StackSets** — deploy stacks across multiple accounts/regions
- **Change Sets** — preview changes before applying
- **Drift Detection** — detect manual changes to stack resources
- **Nested Stacks** — reusable stack components
- **DeletionPolicy** — Retain/Snapshot/Delete on resource deletion

---

## Systems Manager (SSM)

**What it is:** Manage EC2 instances and on-prem servers at scale without SSH

### Key Features

- **Session Manager** — browser-based SSH/RDP, no open ports needed, fully audited
- **Patch Manager** — automate OS patching
- **Run Command** — run scripts across multiple instances
- **Parameter Store** — store config/secrets
- **Inventory** — collect software/hardware info
- **Automation** — define runbooks for operational tasks
- **SSM Agent** — must be installed on instances (pre-installed on Amazon Linux/Windows AMIs)

---

## Trusted Advisor

**What it is:** Automated recommendations across 5 categories

- Cost Optimisation, Performance, Security, Fault Tolerance, Service Limits
- **Basic/Developer** — 7 core checks
- **Business/Enterprise** — all checks + API access

---

## Service Catalog

**What it is:** Create and manage approved CloudFormation products for self-service deployment

---

## Cost Explorer

**What it is:** Visualise, understand, and manage AWS costs and usage

- Forecast future costs
- Reserved Instance recommendations
- Savings Plans recommendations

---

## Budgets

**What it is:** Set cost/usage/RI/Savings Plans budgets and get alerts

---

# 10. ANALYTICS <a name="analytics"></a>

---

## Athena

**What it is:** Serverless SQL query engine for data in S3

- No infrastructure, pay per query ($5 per TB scanned)
- Supports: CSV, JSON, ORC, Parquet, Avro
- Use Parquet/ORC + partitioning to reduce cost
- Use with Glue Data Catalog for table definitions

---

## Glue

**What it is:** Serverless ETL (Extract, Transform, Load) service

- **Glue Data Catalog** — metadata store for all your data assets
- **Glue Crawlers** — scan S3/RDS/DynamoDB, auto-create schema in catalog
- **Glue ETL Jobs** — Spark-based transformations
- **Glue DataBrew** — visual data preparation, no code

### Key Connections

- Glue → S3 (source/target)
- Glue → Athena (catalog)
- Glue → Redshift (load data)
- Glue → RDS (source)

---

## OpenSearch Service

**What it is:** Managed Elasticsearch — full-text search, log analytics, real-time dashboards

- **OpenSearch Dashboards** — Kibana-equivalent visualisation
- Common pattern: DynamoDB Streams → Lambda → OpenSearch (search layer on top of DynamoDB)

---

## EMR — Elastic MapReduce

**What it is:** Managed big data platform — run Hadoop, Spark, Hive, HBase at scale

- Master node, Core nodes, Task nodes
- Spot instances for task nodes (save cost)
- Data stored in S3 (EMRFS) or HDFS

---

## QuickSight

**What it is:** Serverless BI (Business Intelligence) tool — create dashboards and visualisations

- **SPICE** — in-memory cache for fast queries
- Connects to: S3, Athena, Redshift, RDS, Aurora, OpenSearch
- Column-level security, row-level security

---

# 11. MACHINE LEARNING <a name="ml"></a>

---

## Rekognition

**What it is:** Image and video analysis — object detection, facial recognition, text in images

## Transcribe

**What it is:** Speech to text

## Polly

**What it is:** Text to speech

## Translate

**What it is:** Neural machine translation

## Comprehend

**What it is:** NLP — sentiment analysis, entity recognition, topic modelling

## SageMaker

**What it is:** Build, train, and deploy ML models at scale

## Lex

**What it is:** Build conversational chatbots (same tech as Alexa)

## Kendra

**What it is:** Intelligent enterprise search powered by ML

## Personalize

**What it is:** Real-time personalised recommendations (like Amazon.com)

## Textract

**What it is:** Extract text and data from scanned documents (forms, tables)

## Forecast

**What it is:** Time-series forecasting using ML

---

# 12. MULTI-SERVICE SCENARIOS <a name="scenarios"></a>

---

## Scenario 1 — Static Website with Global Users

**Requirements:** Host a static website, low latency globally, secure, scalable

**Architecture:**

- S3 (static hosting) → CloudFront (CDN, global edge)
- Route 53 → CloudFront (Alias record)
- ACM certificate on CloudFront (must be us-east-1)
- OAC on S3 (only CloudFront can access bucket)
- WAF on CloudFront (block malicious traffic)

---

## Scenario 2 — Serverless API Backend

**Requirements:** REST API, no servers, scales automatically, secure

**Architecture:**

- Route 53 → API Gateway → Lambda → DynamoDB
- Cognito User Pool → API Gateway (JWT auth)
- ElastiCache / DAX (if caching needed)
- Lambda → Secrets Manager (DB credentials if RDS)
- CloudWatch → Lambda logs
- X-Ray → distributed tracing

---

## Scenario 3 — On-Premises to AWS Data Migration (Large Scale)

**Requirements:** Move 500TB from on-prem to S3, limited bandwidth

**Path 1 — Snowball:**

- Order Snowball Edge → load data on-prem → ship to AWS → data lands in S3

**Path 2 — DataSync:**

- Install DataSync Agent on-prem → transfer over Direct Connect/VPN → S3/EFS/FSx

**Path 3 — Storage Gateway:**

- S3 File Gateway on-prem → NFS/SMB interface → files stored as S3 objects

**Why Snowball vs DataSync:**

- Snowball: no internet/bandwidth, one-time bulk migration, >10TB
- DataSync: ongoing sync, smaller datasets, needs network path

---

## Scenario 4 — Hybrid Connectivity (On-Prem ↔ AWS)

**Requirements:** Private, reliable connection between DC and AWS VPC

**Option 1 — Direct Connect:**

- Physical dedicated line → consistent latency, high bandwidth
- Not encrypted → add VPN over DX for encryption
- Takes weeks to provision

**Option 2 — Site-to-Site VPN:**

- Encrypted tunnel over internet → quick setup (minutes)
- Variable latency, max ~1.25Gbps
- Good backup for Direct Connect

**Option 3 — Direct Connect + VPN backup:**

- DX as primary (low latency, high bandwidth)
- VPN as failover
- Route 53 health checks can detect DX failure

**Option 4 — Multiple VPCs + on-prem:**

- Transit Gateway → attach all VPCs + Direct Connect Gateway
- Single connection from on-prem reaches all VPCs

---

## Scenario 5 — Decoupled Event-Driven Architecture

**Requirements:** App produces messages, multiple consumers process independently

**Pattern 1 — SQS (one consumer):**

- Producer → SQS → Consumer (EC2/Lambda)
- DLQ for failed messages

**Pattern 2 — SNS Fan-out (multiple consumers):**

- Producer → SNS Topic → SQS Queue A (consumer A) + SQS Queue B (consumer B)
- Each consumer processes independently at own pace

**Pattern 3 — EventBridge (complex routing):**

- Multiple producers → EventBridge → rules filter events → different targets per event type
- Decouple microservices cleanly

---

## Scenario 6 — Disaster Recovery Strategies

**Cheapest → Fastest Recovery:**

| Strategy                 | RTO            | RPO       | Cost    | How                                                     |
| ------------------------ | -------------- | --------- | ------- | ------------------------------------------------------- |
| Backup & Restore         | Hours          | Hours     | Lowest  | S3 backups, restore when needed                         |
| Pilot Light              | 10s of minutes | Minutes   | Low     | Core services running in DR region, scale up on failure |
| Warm Standby             | Minutes        | Seconds   | Medium  | Scaled-down version running, scale up on failure        |
| Multi-Site Active-Active | Near zero      | Near zero | Highest | Full production in multiple regions simultaneously      |

**Key services:**

- Route 53 Failover routing → health checks → switch to DR region
- Aurora Global Database → promote secondary region
- S3 CRR → replicate data to DR region
- RDS Read Replica (cross-region) → promote to standalone

---

## Scenario 7 — Real-Time Data Streaming Pipeline

**Requirements:** Ingest millions of events/second, process and store

**Architecture:**

- Producers (IoT/apps) → Kinesis Data Streams
- Kinesis Data Streams → Lambda (real-time processing)
- Kinesis Data Streams → Kinesis Firehose → S3 (raw storage)
- Kinesis Data Analytics → real-time SQL/Flink processing
- S3 → Athena (batch queries on raw data)
- S3 → Redshift (load for analytics)
- QuickSight → Redshift/Athena (dashboards)

---

## Scenario 8 — Secure Multi-Account Architecture

**Requirements:** Multiple teams/environments, isolation, centralised governance

**Architecture:**

- AWS Organizations → Root → OUs (Prod OU, Dev OU, Security OU)
- SCPs on OUs → prevent teams from disabling CloudTrail, creating resources in wrong regions
- Security account → centralised CloudTrail, Config aggregator, GuardDuty delegated admin
- Shared Services account → Transit Gateway, shared DNS, shared VPC
- Network account → Direct Connect, centralized egress
- Individual team accounts → restricted by SCPs

---

## Scenario 9 — High Availability Web Application

**Requirements:** Multi-AZ, auto-scaling, no single point of failure

**Architecture:**

- Route 53 → ALB (multi-AZ)
- ALB → Auto Scaling Group (EC2 across 3 AZs)
- RDS Multi-AZ (synchronous standby, automatic failover)
- ElastiCache Redis Multi-AZ (session store, caching)
- S3 (static assets) → CloudFront
- EC2 → EFS (shared content if needed)
- CloudWatch Alarms → Auto Scaling policies

---

## Scenario 10 — Database Migration (On-Prem Oracle → Aurora PostgreSQL)

**Requirements:** Migrate with minimal downtime

**Steps:**

1. SCT (Schema Conversion Tool) → convert Oracle schema to PostgreSQL
2. DMS → initial full load from Oracle to Aurora PostgreSQL
3. DMS CDC → ongoing replication (keep source in sync)
4. Test application against Aurora
5. Cutover → point app to Aurora, stop DMS task
6. Decommission Oracle

---

## Scenario 11 — Cost Optimisation

**Patterns to know:**

- Spot Instances → batch jobs, stateless apps, fault-tolerant workloads
- Reserved/Savings Plans → steady-state workloads (commit for discount)
- S3 Intelligent-Tiering → unknown access patterns
- Lifecycle Rules → auto-archive to Glacier after 90 days
- RDS Reserved Instances → for always-on databases
- Lambda → pay per use, no idle cost
- Right-sizing → CloudWatch metrics → downsize over-provisioned EC2
- Data Transfer → keep traffic within same AZ (free) or same region where possible

---

## Scenario 12 — Container-Based Microservices

**Requirements:** Multiple services, independent scaling, CI/CD

**Architecture:**

- ECR → store Docker images
- ECS Fargate → run containers (no EC2 management)
- ALB → path-based routing to different services
- Service Discovery → Route 53 private hosted zone or Cloud Map
- ECS Services → auto-scaling based on CPU/memory
- Secrets Manager / Parameter Store → inject secrets
- CloudWatch Container Insights → monitor
- CodePipeline → CI/CD → ECR → ECS deployment

---

## Scenario 13 — IoT Data Collection and Processing

**Architecture:**

- IoT devices → IoT Core (managed MQTT broker)
- IoT Core → Rules Engine → Kinesis / SQS / Lambda / S3
- Kinesis → Lambda (process) → DynamoDB (store)
- Timestream → time-series data storage
- QuickSight / Grafana → visualise

---

## Scenario 14 — File Processing Pipeline

**Requirements:** Files uploaded, processed automatically, results stored

**Architecture:**

- S3 (upload bucket) → S3 Event Notification → SQS queue
- SQS → Lambda / ECS task (process file)
- Lambda writes result → S3 (output bucket)
- DynamoDB → track processing status
- SNS → notify on completion/failure
- DLQ → failed processing for reprocessing

---

## Scenario 15 — Search Layer on Top of DynamoDB

**Requirements:** DynamoDB for fast reads/writes, full-text search needed

**Architecture:**

- App → DynamoDB (write)
- DynamoDB Streams → Lambda → OpenSearch Service (index documents)
- App → OpenSearch (search queries)
- OpenSearch Dashboards → analytics

---

_End of Handbook — refer back to scenarios section when answering exam questions about "which services to use" and "how they connect"._
