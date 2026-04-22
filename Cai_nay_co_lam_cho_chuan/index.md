# `Domain 1: Design Secure Architectures (30%)`
## Task Statement 1.1: Design secure access to AWS resources
🔹 IAM & Access Management
1. AWS IAM (Identity and Access Management)
    - IAM Users, Groups, Roles
    - Inline vs Managed Policies (AWS Managed, Customer Managed)
    - Identity-based policies vs Resource-based policies
    - Permissions boundaries
    - IAM Access Analyzer
2. AWS IAM Identity Center (AWS Single Sign-On)
    - Quản lý truy cập nhiều AWS accounts
    - Tích hợp với [Active Directory](../ExerciseAws.md#active-directory-là-gì) / Okta / Azure AD (federation)
    - Quản lý quyền dựa trên nhóm
3. AWS STS (Security Token Service)
    - AssumeRole (cross-account access, temporary credentials)
    - Role chaining, role switching
    - Federation (SAML, OIDC)

🔹 Multi-Account Management  

4. AWS Organizations
    - Organizational Units (OUs)
    - Consolidated Billing
    - Service Control Policies (SCPs)
5. AWS Control Tower
    - Tự động hóa việc tạo multi-account landing zone
    - Guardrails (preventive/detective controls)

🔹 Security Best Practices

- Root user protection: bật MFA, không dùng thường xuyên
- MFA (Multi-Factor Authentication) cho IAM users & roles
- Principle of Least Privilege: chỉ cấp quyền cần thiết
6. [AWS Trusted Advisor](../ExerciseAws.md#aws-trusted-advisor-là-gì): kiểm tra bảo mật IAM
7. AWS Well-Architected Framework – Security Pillar (nắm guideline)

🔹 Core Concepts

8. AWS Global Infrastructure
    - Regions, Availability Zones → liên quan cross-region access
9. AWS Shared Responsibility Model
    - Security of the cloud (AWS) vs Security in the cloud (bạn)

## Task Statement 1.2: Design secure workloads and applications  

🔹 Application Security & Credentials  
1. [AWS Secrets Manager](../ExerciseAws.md#aws-secrets-manager-là-gì)  
   - Lưu trữ & xoay vòng secrets (database passwords, API keys)  
   - Tích hợp trực tiếp với RDS, [Lambda](../ExerciseAws.md#lambda-là-gì)  
2. AWS Systems Manager Parameter Store  
   - Lưu trữ thông tin cấu hình & secrets (có versioning, KMS encryption)  
3. AWS Certificate Manager (ACM)  
   - Quản lý TLS/SSL certificates cho ứng dụng web & load balancer  
4. AWS KMS (Key Management Service)  
   - Mã hóa dữ liệu nhạy cảm, quản lý khóa để bảo mật ứng dụng  

🔹 Networking & VPC Security  

5. Amazon VPC  
   - Security Groups (stateful firewall cho EC2, RDS, Lambda ENI)  
   - Network ACLs (stateless, subnet-level)  
   - Route tables (định tuyến public/private subnet)  
   - NAT Gateway (cho private subnet ra internet an toàn)  
6. AWS PrivateLink & VPC Endpoints  
   - Kết nối private tới dịch vụ AWS mà không qua internet  
7. AWS Transit Gateway / VPC Peering  
   - Liên kết VPC với bảo mật & kiểm soát traffic tốt hơn  

🔹 [Threat Protection & Monitoring](../ExerciseAws.md#phân-biệt-các-dịch-vụ-threat-protection--monitoring)

8. AWS Shield  
   - Shield Standard: bảo vệ DDoS cơ bản (free)  
   - Shield Advanced: bảo vệ nâng cao (Layer 3/4/7, 24/7 DRT support)  
9. AWS WAF (Web Application Firewall)  
   - Bảo vệ chống SQL Injection, XSS  
   - Kết hợp với ALB, CloudFront, API Gateway  
10. Amazon GuardDuty  
    - Threat detection, machine learning phát hiện truy cập bất thường  
11. Amazon Macie  
    - Tìm & bảo vệ dữ liệu nhạy cảm (PII) trong S3  
12. AWS Inspector  
    - Tự động quét lỗ hổng bảo mật & compliance cho EC2, ECR  

🔹 Identity & Access for Applications  

13. Amazon Cognito  
    - Authentication & authorization cho ứng dụng web/mobile  
    - User pools (sign-up/sign-in), Identity pools (AWS resource access)  
14. IAM Identity Center (SSO)  
    - Kiểm soát truy cập app nội bộ & cloud app qua single sign-on  

🔹 External Network Security  

15. AWS Site-to-Site VPN  
    - Kết nối on-premises ↔ AWS VPC an toàn qua IPsec  
16. AWS Direct Connect  
    - Kết nối dedicated, private, low-latency từ datacenter đến AWS  

🔹 Security Best Practices  
- Luôn segment workload: Public subnet (ALB) / Private subnet (EC2, RDS)  
- Bật encryption cho data in-transit (TLS/SSL với ACM) & at-rest (KMS)  
- Principle of Least Privilege khi app truy cập service AWS  
- Logging & monitoring qua **[CloudTrail](../ExerciseAws.md#aws-cloudtrail-là-gì), CloudWatch Logs, VPC Flow Logs**  

## Task Statement 1.3: Determine appropriate data security controls  

🔹 Data Access & Governance  
1. AWS IAM & Resource Policies  
   - Quản lý quyền truy cập dữ liệu (S3 bucket policies, DynamoDB policies)  
   - Principle of Least Privilege cho data access  
2. AWS Lake Formation  
   - Quản lý quyền truy cập dữ liệu tập trung trong data lake (trên S3)  
   - [Khác biệt AWS Glue và AWS Lake Formation](../ExerciseAws.md#khác-biệt-aws-glue-và-aws-lake-formation)
3. AWS CloudTrail & [AWS Config](../ExerciseAws.md#aws-config)  
   - Audit data access & governance compliance  

🔹 Data Recovery & Backup  

4. [AWS Backup](../ExerciseAws.md#aws-backup-là-gì)  
   - Centralized backup cho [EBS](../ExerciseAws.md#các-loại-ebs), RDS, DynamoDB, FSx, EFS  
   - Lifecycle policies & cross-region backup  
5. Amazon S3 Versioning + Replication  
   - Object versioning để khôi phục dữ liệu  
   - Cross-Region Replication (CRR), Same-Region Replication (SRR)  
6. Amazon RDS / Aurora Backup  
   - Automated backups & snapshots  
   - Point-in-Time Recovery (PITR)  

🔹 Data Retention & Classification  

7. Amazon Macie  
   - Phát hiện dữ liệu nhạy cảm (PII, PCI, HIPAA) trong S3  
8. Amazon S3 Object Lifecycle Policies  
   - Chuyển object sang storage tier rẻ hơn (Standard IA, Glacier)  
   - Xóa dữ liệu theo retention requirements  
9. AWS Organizations + SCPs  
   - Thiết lập chính sách về lưu trữ, bảo vệ dữ liệu giữa nhiều account  

🔹 Encryption & Key Management  

10. AWS KMS (Key Management Service)  
    - Mã hóa data at-rest ([EBS](../ExerciseAws.md#các-loại-ebs), RDS, S3, DynamoDB)  
    - Customer Managed Keys (CMKs), AWS Managed Keys  
    - Key policies & grants (fine-grained key access)  
    - Key rotation (tự động & thủ công)  
11. AWS Certificate Manager (ACM)  
    - Cấp phát & quản lý TLS/SSL certificates cho encryption in-transit  
12. AWS CloudHSM  
    - Hardware Security Module (FIPS 140-2 Level 3) cho key management nâng cao  

🔹 Compliance & Data Protection  

13. AWS Artifact  
    - Truy cập báo cáo compliance (ISO, SOC, PCI DSS)  
14. AWS Well-Architected Framework – Security Pillar  
    - Best practices cho bảo mật dữ liệu  
15. [AWS Trusted Advisor](../ExerciseAws.md#aws-trusted-advisor-là-gì)  
    - Gợi ý tối ưu hóa security liên quan đến data access  

🔹 Security Best Practices  
- Encrypt **data at-rest** với KMS ([EBS](../ExerciseAws.md#các-loại-ebs), S3, RDS, DynamoDB)  
- Encrypt **data in-transit** với TLS (ACM certs, HTTPS, VPN, Direct Connect + MACsec)  
- Quản lý vòng đời dữ liệu (retention, classification, deletion)  
- Backup & replication để đảm bảo RTO/RPO  
- Rotate encryption keys định kỳ, renew certificates trước khi hết hạn  

# `Domain 2: Design Resilient Architectures (26% of scored content)`

## Task Statement 2.1: Design scalable and loosely coupled architectures  

🔹 API Creation & Management  
1. [Amazon API Gateway](../ExerciseAws.md#amazon-api-gateway-là-gì)  
   - Tạo & quản lý REST API, WebSocket API  
   - Tích hợp [Lambda](../ExerciseAws.md#lambda-là-gì), DynamoDB, SQS, Kinesis  
   - Quản lý rate limiting, throttling, authentication (IAM, Cognito, Lambda Authorizer)  
2. [AWS AppSync](../ExerciseAws.md#aws-datasync-là-gì)  
   - GraphQL API, realtime data sync  
   - Thường dùng cho mobile/web app hiện đại  

🔹 Messaging & Loosely Coupled Services  

3. Amazon SQS (Simple Queue Service)  
   - Decoupling ứng dụng, xử lý async, at-least-once delivery  
   - Standard vs FIFO queues  
4. Amazon SNS (Simple Notification Service)  
   - Pub/Sub messaging (fan-out pattern)  
   - Push notifications, topic-based  
5. Amazon EventBridge (CloudWatch Events mới)  
   - Event-driven architecture (routing events giữa services và SaaS apps)  
6. [AWS Step Functions](../ExerciseAws.md#aws-step-functions-là-gì)  
   - Workflow orchestration cho microservices / Lambda functions  

🔹 Serverless & Microservices  

7. AWS [Lambda](../ExerciseAws.md#lambda-là-gì)  
   - Stateless compute, event-driven workloads  
   - Tích hợp API Gateway, S3, DynamoDB, Kinesis  
8. AWS Fargate  
   - Serverless containers (chạy ECS/EKS mà không quản lý EC2)  
9. Amazon ECS (Elastic Container Service)  
   - Orchestrate container workloads, hỗ trợ Fargate & EC2 launch type  
10. [Amazon EKS](../ExerciseAws.md#amazon-eks-là-gì) (Elastic Kubernetes Service)  
    - Managed Kubernetes cluster trên AWS  

🔹 Load Balancing & Scaling  

11. Elastic Load Balancing (ELB)  
    - Application Load Balancer (ALB): L7 routing, host/path-based routing  
    - Network Load Balancer (NLB): high-performance L4 traffic  
    - Gateway Load Balancer (GWLB): security appliances integration  
12. Auto Scaling (EC2 Auto Scaling, ECS/EKS/Lambda scaling)  
    - Horizontal scaling (thêm instance)  
    - Vertical scaling (tăng kích thước instance)  

🔹 Caching & Edge Acceleration  

13. Amazon CloudFront (CDN)  
    - Edge caching, giảm latency, bảo vệ bằng WAF & Shield  
14. [Amazon ElastiCache](../ExerciseAws.md#elasticache-là-gì) (Redis, Memcached)  
    - Session store, caching, pub/sub  
15. DynamoDB Accelerator (DAX)  
    - In-memory caching cho DynamoDB  

🔹 Storage Options  

16. Amazon S3 (Object storage)  
    - Durable, scalable, decoupled storage layer  
17. Amazon EFS (Elastic File System)  
    - File storage, NFS protocol, shared access  
18. Amazon FSx (FSx for Windows, FSx for Lustre, FSx for NetApp ONTAP)  
    - Specialized file systems  
19. Amazon [EBS](../ExerciseAws.md#các-loại-ebs) (Elastic Block Store)  
    - Block storage cho EC2, high-performance IO  

🔹 Databases & Read Scaling  

20. Amazon RDS Read Replicas  
    - Tăng throughput đọc, offload read queries khỏi primary  
21. Amazon Aurora (Aurora Replicas, Global Database)  
    - Low-latency reads, cross-region replication  

🔹 Migration & Modernization  

22. AWS Migration Services (ECS/EKS integration)  
    - Migrate legacy apps → containers  
    - Lift & shift vs refactor to microservices  

🔹 Design Patterns & Best Practices  
- **Microservices**: stateless workloads tốt hơn stateful (dễ scale, resilient)  
- **Loose coupling**: dùng queue/topic (SQS, SNS, EventBridge) thay vì tightly coupled API calls  
- **Event-driven**: [Lambda](../ExerciseAws.md#lambda-là-gì) + EventBridge/SQS/S3 → auto-trigger workflows  
- **Multi-tier**: Presentation (ALB/CloudFront) → App (ECS/EKS/[Lambda](../ExerciseAws.md#lambda-là-gì)) → Data (RDS/DynamoDB)  
- **Scaling strategy**: chọn đúng horizontal vs vertical scaling tùy workload  
- **Use serverless khi workload unpredictable**, containers khi cần portability & complex orchestration  

## Task Statement 2.2: Design highly available and/or fault-tolerant architectures  

🔹 AWS Global Infrastructure  

1. AWS Regions & Availability Zones (AZs)  
   - Multi-AZ deployment để tránh single point of failure  
   - Multi-Region cho disaster recovery & latency optimization  
2. [Amazon Route 53](../ExerciseAws.md#amazon-route-53-là-gì)  
   - DNS routing: latency-based, geolocation, failover, weighted  
   - Health checks để tự động chuyển hướng traffic khi failure  

🔹 Disaster Recovery (DR) Strategies  

3. [DR Patterns](../ExerciseAws.md#các-dr-strategies)  
   - Backup & Restore: chi phí thấp, RTO/RPO cao  
   - Pilot Light: giữ hạ tầng tối thiểu, bật nhanh khi cần  
   - Warm Standby: môi trường thu nhỏ chạy liên tục, scale khi cần  
   - Active-Active: Multi-Region, RTO/RPO gần bằng 0  
4. RTO (Recovery Time Objective) & RPO (Recovery Point Objective)  
   - Định nghĩa mục tiêu phục hồi để chọn chiến lược DR phù hợp  

🔹 High Availability & Fault Tolerance Services  

5. Elastic Load Balancing (ALB, NLB, GWLB)  
   - Phân phối traffic multi-AZ, health checks  
6. Amazon RDS Multi-AZ & Amazon Aurora  
   - Multi-AZ failover tự động  
   - Read replicas cho scaling và HA  
   - Amazon RDS Proxy giảm overhead connection & tăng resilience  
7. [Amazon S3](../ExerciseAws.md#amazon-s3-là-gì)  
   - 11 9s durability, cross-region replication (CRR)  
   - Lifecycle policies để kết hợp durability + cost optimization  
8. Amazon DynamoDB  
   - Multi-AZ architecture mặc định  
   - Global Tables cho multi-region HA  
9. Amazon EFS  
   - Multi-AZ file system, durability cao  
10. [Amazon ElastiCache](../ExerciseAws.md#elasticache-là-gì)  
    - Multi-AZ replication (Redis replication groups)  

🔹 Distributed Design Patterns  

11. Loose coupling với SQS, SNS, EventBridge  
12. Stateless workloads để dễ scale & failover  
13. Immutable infrastructure (CloudFormation, CDK, Terraform) → redeploy thay vì sửa trực tiếp  

🔹 Monitoring & Reliability Tools  

14. [Amazon CloudWatch](../ExerciseAws.md#cloudwatch-là-gì)  
    - Metrics, alarms, dashboards  
15. [AWS X-Ray](../ExerciseAws.md#aws-x-ray-là-gì)  
    - Distributed tracing cho ứng dụng microservices  
16. [AWS Config](../ExerciseAws.md#aws-config) + [CloudTrail](../ExerciseAws.md#aws-cloudtrail-là-gì)  
    - Theo dõi compliance & thay đổi cấu hình  
17. AWS Health Dashboard / Personal Health Dashboard  
    - Thông tin sự cố AWS ảnh hưởng đến workload  

🔹 Service Quotas & Throttling  

18. AWS Service Quotas  
    - Quản lý hạn mức dịch vụ, scale phù hợp cho standby workloads  
19. Throttling & Backoff  
    - Exponential backoff để tránh overload service  

🔹 Managed AI/ML Services (HA by default)  

20. Amazon [Comprehend](../ExerciseAws.md#amazon-comprehend-là-gì), Amazon Polly, Amazon Translate  
    - AWS-managed, tự động scale và HA, ít cần quản lý hạ tầng  

🔹 Design & Best Practices  

- Thiết kế multi-AZ hoặc multi-region để tránh SPOF (single point of failure)  
- Dùng **Route 53 failover + health checks** để redirect khi region/AZ lỗi  
- Áp dụng **immutable infrastructure** thay vì patch trực tiếp server  
- Backup dữ liệu định kỳ, replication cross-region để đảm bảo durability  
- Giám sát workload với CloudWatch + X-Ray để phát hiện failure sớm  
- Chọn DR strategy dựa trên yêu cầu RTO/RPO của business  


# `Domain 3: Design High-Performing Architectures (24% of scored content)`

## Task Statement 3.1: Determine high-performing and/or scalable storage solutions  

🔹 Storage Types & Use Cases  

1. Object Storage – Amazon S3  
   - Lưu trữ không cấu trúc, durable (11 9s)  
   - Dùng cho backup, big data, static website hosting  
   - Storage classes: Standard, IA, Intelligent-Tiering, Glacier, Glacier Deep Archive  
   - Scale virtually unlimited  

2. File Storage – Amazon EFS (Elastic File System)  
   - Shared file system, NFS protocol  
   - Scale automatically (petabyte scale)  
   - Use case: Content management, web serving, big data analytics  

3. Block Storage – Amazon [EBS](../ExerciseAws.md#các-loại-ebs) (Elastic Block Store)  
   - Persistent block storage cho EC2  
   - Loại volume: gp3 (general), io2/io2 Block Express (high IOPS), st1 (throughput optimized), sc1 (cold HDD)  
   - Dùng cho database workloads, latency-sensitive apps  

4. File Storage – Amazon FSx  
   - FSx for Windows: SMB file share cho Windows apps  
   - FSx for Lustre: High-performance file system cho HPC, ML, big data  
   - FSx for ONTAP/NetApp: Enterprise file workloads  

🔹 Hybrid Storage Solutions  

5. AWS Storage Gateway  
   - Hybrid cloud storage: file, volume, tape gateway  
   - Dùng cho backup, archiving, DR từ on-premises → AWS  

6. [AWS DataSync](../ExerciseAws.md#aws-datasync-là-gì)  
   - Tự động hóa chuyển dữ liệu on-premises ↔ AWS  
   - Use case: Migrate HPC workloads, backup  

7. AWS Snow Family (Snowcone, Snowball, Snowmobile)  
   - Edge computing & data transfer offline  
   - Hỗ trợ migration petabyte-scale  

🔹 Performance Considerations  

8. Amazon S3 Performance  
   - High request rates (tự động scale partitions)  
   - Multipart upload cho object >100MB  
   - S3 Transfer Acceleration để tăng tốc upload global  

9. Amazon [EBS](../ExerciseAws.md#các-loại-ebs) Performance  
   - io2/io2 Block Express cho millions IOPS, sub-ms latency  
   - Provisioned IOPS vs throughput-optimized volumes  
   - EBS-optimized EC2 instances cho high bandwidth  

10. Amazon EFS Performance Modes  
   - General Purpose: latency-sensitive workloads  
   - Max I/O: highly parallelized workloads (big data, media)  
   - Throughput modes: Bursting vs Provisioned  

11. FSx Performance  
   - FSx for Lustre: hỗ trợ hàng trăm GB/s throughput, millions IOPS  
   - FSx for Windows: integration với AD, enterprise workloads  

🔹 Design & Best Practices  

- Chọn storage phù hợp **workload type**:  
  - **Object** (S3) cho durability & unlimited scale  
  - **File** (EFS, FSx) cho shared access  
  - **Block** ([EBS](../ExerciseAws.md#các-loại-ebs)) cho low-latency, database apps  
- Tối ưu performance bằng **cấu hình volume type đúng** (gp3 vs io2 vs st1/sc1)  
- Scale tương lai bằng dịch vụ **serverless storage (S3, EFS)** – auto scale không giới hạn  
- Hybrid: Storage Gateway/DataSync/Snow cho môi trường on-premises  

## Task Statement 3.2: Design high-performing and elastic compute solutions  

🔹 AWS Compute Services & Use Cases  

1. [Amazon EC2](../ExerciseAws.md#amazon-ec2-là-gì)  
   - Chạy workload truyền thống, custom OS & app  
   - Instance families:  
     - General Purpose (t3, m6i)  
     - [Compute Optimized](../ExerciseAws.md#aws-compute-optimizer-là-gì) (c6i)  
     - Memory Optimized (r6i, x2idn)  
     - Storage Optimized (i3, i4, d2)  
     - Accelerated Computing (p4, g5, inf1)  
   - Spot, Reserved, Savings Plans cho tối ưu chi phí  
   - Placement groups: Cluster, Spread, Partition  

2. AWS [Lambda](../ExerciseAws.md#lambda-là-gì)  
   - Serverless, event-driven compute  
   - Stateless workloads, scale tự động theo request  
   - Configurable memory (128MB–10GB) → ảnh hưởng CPU & network  
   - Timeout tối đa 15 phút  

3. AWS Fargate  
   - Serverless containers, chạy trên ECS/EKS mà không cần quản lý EC2  
   - Dùng cho containerized microservices, batch jobs  

4. Amazon ECS (Elastic Container Service)  
   - Orchestrator cho container workloads  
   - Launch type: EC2 hoặc Fargate  

5. [Amazon EKS](../ExerciseAws.md#amazon-eks-là-gì) (Elastic Kubernetes Service)  
   - Managed Kubernetes service  
   - Thích hợp khi cần portability, multi-cloud strategy  

6. [AWS Batch](../ExerciseAws.md#aws-batch-là-gì)  
   - Chạy batch workloads ở scale lớn  
   - Managed scheduling & provisioning compute  

7. [Amazon EMR](../ExerciseAws.md#amazon-emr-elastic-mapreduce-là-gì) (Elastic MapReduce)  
   - Big data frameworks (Spark, Hadoop, Presto)  
   - Scale cluster compute cho analytics, ML  

🔹 Scalability & Elasticity  

8. [Amazon EC2](../ExerciseAws.md#amazon-ec2-là-gì) Auto Scaling  
   - Scale in/out EC2 instances dựa trên demand (CPU, network, custom CloudWatch metrics)  
   - Scaling policies: simple, step, target tracking  

9. AWS Auto Scaling (service-level)  
   - Unified scaling cho EC2, DynamoDB, Aurora, ECS tasks, AppStream  
   - Predictive scaling (machine learning-based)  

10. Application Load Balancer (ALB) + Auto Scaling  
    - Horizontal scaling, distribute workload across multiple AZs  

🔹 Distributed & Decoupled Workloads  

11. Queuing & Messaging  
    - Amazon SQS: async processing, decoupling  
    - Amazon SNS: publish/subscribe, fan-out pattern  
    - Amazon EventBridge: event routing, serverless event bus  

12. Distributed Computing Concepts  
    - Stateless design: scale dễ dàng hơn stateful workloads  
    - Loosely coupled components (SQS/SNS/EventBridge) để scale độc lập  
    - Edge computing: AWS Lambda@Edge, CloudFront Functions cho latency thấp  

🔹 Metrics & Scaling Triggers  

13. CloudWatch Metrics  
    - CPUUtilization, NetworkIn/Out, RequestCount, custom metrics  
14. Scaling Triggers  
    - Dynamic scaling: phản ứng theo load  
    - Predictive scaling: dự báo traffic (ML-based)  
    - Scheduled scaling: theo giờ/ngày cố định  

🔹 Best Practices & Patterns  

- Chọn đúng **compute type**:  
  - EC2 cho workload legacy, custom environment  
  - [Lambda](../ExerciseAws.md#lambda-là-gì) cho event-driven, unpredictable traffic  
  - ECS/EKS/Fargate cho containerized workloads  
  - Batch/EMR cho big data & batch jobs  
- **Right-sizing**: chọn đúng instance type & size (CPU, memory, GPU)  
- **Decouple workloads** → mỗi component scale độc lập (SQS, SNS, EventBridge)  
- **Stateless design** để tăng khả năng scale & resilience  
- **Use managed services ([Lambda](../ExerciseAws.md#lambda-là-gì), Fargate, EMR)** để giảm overhead quản trị  

## Task Statement 3.3: Determine high-performing database solutions  

🔹 Database Types & Services  

1. Amazon RDS (Relational Database Service)  
   - Managed relational DB (MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, Aurora)  
   - Multi-AZ deployments for HA  
   - Read replicas (within Region & cross-Region)  
   - Storage: GP2/GP3, Provisioned IOPS (io1/io2)  
   - Automated backups, snapshots  

2. [Amazon Aurora](../ExerciseAws.md#amazon-aurora-là-gì)  
   - MySQL- & PostgreSQL-compatible  
   - Distributed, fault-tolerant, auto-healing storage (6-way replication across 3 AZs)  
   - Serverless v2 → autoscaling capacity  
   - Aurora Global Database → <1s read latency cross-Region  
   - Aurora Read Replicas & Aurora Replica Auto Scaling  

3. Amazon DynamoDB (NoSQL, key-value & document)  
   - Fully managed, serverless, millisecond latency at scale  
   - On-demand vs Provisioned Capacity (with Auto Scaling)  
   - DynamoDB Accelerator (DAX) for in-memory cache  
   - Global Tables for multi-Region active-active replication  
   - Streams + [Lambda](../ExerciseAws.md#lambda-là-gì) for event-driven apps  

4. [Amazon ElastiCache](../ExerciseAws.md#elasticache-là-gì) (Redis, Memcached)  
   - In-memory caching service  
   - Use cases: session store, query caching, leaderboard  
   - Cluster mode enabled Redis → horizontal scalability  
   - Integration with RDS/DynamoDB for read-heavy workloads  

5. Amazon DocumentDB (MongoDB-compatible)  
   - Managed document database  
   - Use cases: JSON document workloads  

6. Amazon Neptune  
   - Graph database (property graph & RDF)  
   - Use cases: knowledge graphs, fraud detection, social networks  

7. Amazon Keyspaces (for Apache Cassandra)  
   - Serverless, scalable wide-column DB  
   - Use cases: IoT, time-series data  

8. Amazon Timestream  
   - Purpose-built time-series database  
   - Use cases: IoT telemetry, operational metrics  

🔹 Caching Strategies  

- **[Amazon ElastiCache](../ExerciseAws.md#elasticache-là-gì) (Redis/Memcached)**: giảm read latency, giảm load DB  
- **DynamoDB DAX**: in-memory cache cho DynamoDB, microsecond latency  
- **Aurora Query Cache**: built-in caching  
- **CloudFront caching at edge** cho content delivery  

🔹 Database Scaling & Replication  

- Vertical scaling: tăng instance class (CPU, RAM, IOPS)  
- Horizontal scaling: Read Replicas (Aurora, RDS, DynamoDB Global Tables)  
- Sharding (NoSQL, Aurora partitioning)  
- Cross-Region replication cho DR và global apps  

🔹 Database Connections & Proxies  

9. Amazon RDS Proxy  
   - Connection pooling cho RDS/Aurora  
   - Giảm overhead connection spikes  
   - Tăng availability khi DB failover  

10. Amazon ElastiCache for Redis as session state store  
   - Giúp web apps scale horizontally mà không bị “sticky sessions”  

🔹 Performance Optimization  

- Provisioned IOPS (RDS, Aurora) cho write-intensive workloads  
- Aurora Parallel Query → tăng tốc analytic queries  
- DynamoDB On-Demand cho unpredictable workloads  
- DynamoDB GSIs/LSIs cho flexible access patterns  
- Use **Aurora Serverless v2** hoặc DynamoDB On-Demand cho elastic scaling  

🔹 Best Practices & Design  

- Chọn DB type phù hợp:  
  - RDS/Aurora → transactional, relational workloads  
  - DynamoDB → high-scale, low-latency, flexible schema  
  - ElastiCache → caching layer cho read-heavy apps  
  - Neptune/DocumentDB/Timestream → specialized use cases  
- Tích hợp caching để giảm read load và tăng throughput  
- Thiết kế kiến trúc đa tầng: App → Cache → DB  
- Đảm bảo **HA/DR** với Multi-AZ, cross-Region, backups  

## Task Statement 3.4: Determine high-performing and/or scalable network architectures  

🔹 Edge Networking & Global Acceleration  

1. Amazon CloudFront (CDN)  
   - Caching nội dung tại Edge Locations (giảm latency, tăng performance)  
   - Hỗ trợ dynamic content, signed URLs/cookies (secure delivery)  
   - Tích hợp với AWS Shield, AWS WAF → tăng bảo mật  

2. AWS Global Accelerator  
   - Sử dụng AWS Global Network thay vì internet công cộng  
   - Cải thiện availability & performance bằng cách điều hướng traffic đến endpoint gần nhất (Anycast IP)  
   - Dùng cho apps global, latency-sensitive (gaming, SaaS, video streaming)  

3. [Amazon Route 53](../ExerciseAws.md#amazon-route-53-là-gì)  
   - DNS service → latency-based routing, geolocation routing  
   - Health checks & failover routing cho HA  

---

🔹 Network Architecture Design  

4. Amazon VPC (Virtual Private Cloud)  
   - Subnet tiers: Public subnet (ALB, NAT GW), Private subnet (EC2, RDS)  
   - Routing tables & NACLs để kiểm soát traffic  
   - Elastic IP, ENI (Elastic Network Interface) cho HA setup  

5. IP Addressing & CIDR Planning  
   - Sử dụng RFC1918 IP ranges (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16)  
   - Kế hoạch subnetting cho scale (dự phòng đủ IPs cho growth)  
   - VPC Peering vs Transit Gateway cho multi-VPC  

6. AWS Transit Gateway  
   - Hub-and-spoke model cho hàng trăm VPC & on-premises networks  
   - Scalable hơn VPC Peering (point-to-point)  

7. AWS PrivateLink  
   - Kết nối private với AWS services & SaaS providers mà không expose qua internet  
   - Sử dụng ENI trong VPC  

---

🔹 Load Balancing Concepts  

8. Elastic Load Balancing (ELB)  
   - Application Load Balancer (ALB) → HTTP/HTTPS, layer 7, path-based & host-based routing  
   - Network Load Balancer (NLB) → TCP/UDP, millions of requests per second, low latency  
   - Gateway Load Balancer (GWLB) → deploy & scale third-party appliances (firewall, IDS/IPS)  
   - Classic Load Balancer (legacy)  

👉 Chọn chiến lược:  
- **ALB** → web apps, microservices, container-based apps  
- **NLB** → latency-sensitive, gaming, financial apps  
- **GWLB** → centralized traffic inspection  

---

🔹 Network Connectivity Options  

9. AWS Site-to-Site VPN  
   - Encrypted tunnels over public internet → connect on-prem to AWS VPC  
   - Quick setup, less performance than Direct Connect  

10. AWS Direct Connect (DX)  
   - Dedicated physical link từ on-prem tới AWS  
   - Low latency, high throughput (1Gbps – 100Gbps)  
   - DX Gateway → connect nhiều VPC across Regions  

11. AWS VPN CloudHub  
   - Kết nối nhiều remote networks qua VPN trong 1 hub  

12. Hybrid Networking  
   - DX + VPN (backup/failover)  
   - Transit Gateway + DX cho hybrid global architecture  

---

🔹 Skills & Best Practices  

- Thiết kế **multi-tier VPC architecture**: Public (ALB) → Private (EC2/RDS) → Isolated (critical data)  
- Sử dụng **CloudFront & Global Accelerator** để giảm latency cho global users  
- Sử dụng **Transit Gateway/PrivateLink** thay vì nhiều point-to-point peering connections → scale tốt hơn  
- Chọn load balancing strategy đúng loại (ALB vs NLB vs GWLB)  
- Lên kế hoạch **IP addressing & routing** cho future growth  
- Đảm bảo **HA/DR** bằng multi-AZ & cross-Region network design  

## Task Statement 3.5: Determine high-performing data ingestion and transformation solutions  

🔹 Data Ingestion & Transfer Services  

1. [Amazon Kinesis](../ExerciseAws.md#amazon-kinesis-là-gì) (Streaming Data)  
   - **Kinesis Data Streams** → ingest real-time streaming data (IoT, logs, clickstream)  
   - **Kinesis Data Firehose** → tự động load vào S3, Redshift, OpenSearch → không cần quản lý infra  
   - **Kinesis Data Analytics** → real-time SQL queries trên streaming data  

2. [AWS Data Migration Services (DMS)](../ExerciseAws.md#aws-database-migration-service-dms-là-gì)  
   - Hỗ trợ homogeneous (Oracle → Oracle) & heterogeneous (Oracle → Aurora) migration  
   - Continuous replication (CDC – Change Data Capture)  

3. [AWS DataSync](../ExerciseAws.md#aws-datasync-là-gì)  
   - Chuyển dữ liệu on-prem → S3, EFS, FSx (petabyte scale, nhanh hơn rsync 10x)  
   - Hỗ trợ incremental, schedule transfer  

4. AWS Storage Gateway  
   - Hybrid cloud storage → on-prem apps dùng storage AWS (File Gateway, Volume Gateway, Tape Gateway)  
   - Tích hợp với S3 để lưu trữ lâu dài  

---

🔹 Data Transformation Services  

5. AWS Glue (ETL – Extract, Transform, Load)  
   - Serverless ETL, hỗ trợ Python (PySpark)  
   - Glue Data Catalog → metadata management cho data lake  
   - Tự động crawl schema từ S3, JDBC, Redshift  

6. [Amazon EMR](../ExerciseAws.md#amazon-emr-elastic-mapreduce-là-gì) (Elastic MapReduce)  
   - Chạy big data frameworks (Spark, Hadoop, Hive, Presto)  
   - Tối ưu cho batch processing & data transformation large scale  

7. AWS [Lambda](../ExerciseAws.md#lambda-là-gì)  
   - Event-driven data transformation (ví dụ trigger khi file upload S3 → chuyển CSV → Parquet)  

---

🔹 Data Analytics & Visualization  

8. Amazon Athena  
   - Query trực tiếp trên S3 bằng SQL (serverless, pay-per-query)  
   - Thường dùng với data lake + Glue Data Catalog  

9. AWS Lake Formation  
   - Xây dựng secure data lake (permissions, catalog, ingest pipeline)  
   - Fine-grained access control cho data sets  

10. Amazon QuickSight  
   - Visualization & BI service → dashboards, ML insights  
   - Trực tiếp connect S3, RDS, Redshift, Athena  

---

🔹 Security & Governance for Data Ingestion  

- Secure ingestion endpoints bằng **IAM policies, VPC Endpoints, PrivateLink**  
- Mã hóa dữ liệu in-transit (TLS/SSL) & at-rest (SSE-S3, KMS)  
- Sử dụng **IAM Roles + least privilege** cho data pipeline components  
- [CloudTrail](../ExerciseAws.md#aws-cloudtrail-là-gì) + CloudWatch Logs → giám sát access  

---

🔹 Key Patterns & Skills  

- **Batch ingestion**: DataSync, Storage Gateway, DMS (periodic loads)  
- **Streaming ingestion**: Kinesis (Data Streams, Firehose, Analytics), MSK (Kafka)  
- **Data lake building**: S3 + Lake Formation + Glue Catalog  
- **Transformation**: Glue (ETL), EMR (big data), Lambda (lightweight)  
- **Visualization**: Athena + QuickSight (self-service BI)  
- **Data format optimization**: CSV → Parquet/ORC → tăng query performance, giảm storage  

---

✅ **Tóm gọn Statement 3.5**:  
- Sử dụng **Kinesis/DMS/DataSync** cho ingestion (tùy batch vs streaming).  
- Dùng **Glue/EMR/Lambda** để transform dữ liệu.  
- Dùng **Athena + QuickSight + Lake Formation** cho analytics + visualization.  
- Bảo mật ingestion endpoints bằng **IAM, PrivateLink, encryption**.  
- Thiết kế pipeline tối ưu hiệu năng bằng cách **chọn đúng service + đúng data format (Parquet/ORC)**.  

---

# `Domain 4: Design Cost-Optimized Architectures (20% of scored content)`

## Task Statement 4.1: Design cost-optimized storage solutions  

🔹 AWS Storage Services & Use Cases  

1. **Amazon S3 (Object Storage)**  
   - Storage classes:  
     - **S3 Standard** → frequently accessed data  
     - **S3 Standard-IA, One Zone-IA** → infrequently accessed  
     - **S3 Glacier Instant Retrieval, Flexible Retrieval, Deep Archive** → archival  
   - **Lifecycle Policies** → tự động chuyển data giữa các tiers  
   - **Requester Pays** → người tải data trả phí thay vì owner  

2. **Amazon [EBS](../ExerciseAws.md#các-loại-ebs) (Block Storage)**  
   - SSD-backed (gp3, io1/io2) → high performance workloads  
   - HDD-backed (st1, sc1) → throughput optimized, cold HDD  
   - Snapshots (incremental, stored on S3) → backup/restore  
   - Optimize by right-sizing volume & IOPS  

3. **Amazon EFS (File Storage)**  
   - **Standard** & **Infrequent Access (IA)** tiers (lifecycle management)  
   - Auto scaling theo dung lượng → tránh over-provisioning  
   - Use case: multi-AZ shared storage for Linux workloads  

4. **Amazon FSx (Managed File Systems)**  
   - **FSx for Windows File Server** → Windows native apps  
   - **FSx for Lustre** → HPC, ML training, analytics  
   - Tích hợp với S3 để offload dữ liệu → giảm chi phí  

5. **Hybrid Storage Options**  
   - **AWS DataSync** → di chuyển dữ liệu nhanh, tối ưu bandwidth  
   - **AWS Storage Gateway** → on-prem apps truy cập cloud storage (File, Volume, Tape)  
   - **AWS Transfer Family** → hỗ trợ SFTP, FTPS, FTP transfer trực tiếp đến S3  

---

🔹 Cost Management Tools  

6. **AWS [Cost Explorer](../ExerciseAws.md#aws-cost-explorer-là-gì)** → trực quan hóa cost & usage  
7. **[AWS Budgets](../ExerciseAws.md#aws-budgets-là-gì)** → đặt budget alerts (chi phí, usage, RI/Savings Plans)  
8. **[AWS Cost & Usage Report (CUR)](../ExerciseAws.md#aws-cost--usage-reports-cost-là-gì)** → phân tích chi tiết billing  
9. **Cost Allocation Tags** → gắn tag để theo dõi chi phí theo project, team  
10. **AWS Organizations** → consolidated billing, sharing RIs/Savings Plans giữa accounts  

---

🔹 Backup & Archival  

- **[AWS Backup](../ExerciseAws.md#aws-backup-là-gì)** → centralized backup cho EBS, RDS, DynamoDB, EFS, FSx  
- **S3 Glacier / Deep Archive** → long-term retention với chi phí thấp  
- Cross-region replication (CRR) hoặc cross-AZ replication → resilience vs cost trade-off  

---

🔹 Optimization Techniques 

- **Right-sizing storage** → tránh over-provisioning dung lượng/IOPS  
- **Batch uploads vs individual uploads** → S3 multipart upload giúp giảm chi phí request  
- **S3 Lifecycle policies** → tự động chuyển data cũ sang Glacier/IA  
- **EBS snapshots + lifecycle policies** → xóa snapshot cũ, tiết kiệm storage  
- **EFS lifecycle management** → di chuyển file ít dùng sang IA tier  
- **Data transfer optimization** → dùng Direct Connect/VPN vs Internet (so sánh chi phí)  

---

🔹 Core Skills  

- Chọn **đúng storage tier** theo access pattern (hot → Standard, cold → Glacier)  
- Thiết kế **data lifecycle policy** để tối ưu chi phí dài hạn  
- Dùng **hybrid storage services** khi có on-premises workloads (Storage Gateway, DataSync)  
- Xác định **cách transfer data tiết kiệm nhất** (DataSync vs Snowball vs Transfer Family)  
- Sử dụng **backup/archival services** phù hợp ([AWS Backup](../ExerciseAws.md#aws-backup-là-gì) + Glacier)  
- Tận dụng **cost management tools** để kiểm soát & tối ưu hóa  

---

✅ **Tóm gọn Statement 4.1**:  
- Sử dụng **multi-tier storage (S3, [EBS](../ExerciseAws.md#các-loại-ebs), EFS, FSx)** kết hợp lifecycle management để tối ưu chi phí.  
- Dùng **Glacier/Deep Archive** cho long-term archival.  
- Chọn **đúng block/file/object storage** theo workload.  
- Dùng **DataSync/Storage Gateway** cho hybrid transfer.  
- Quản lý chi phí bằng **[Cost Explorer](../ExerciseAws.md#aws-cost-explorer-là-gì), Budgets, CUR, cost allocation tags**.  


## Task Statement 4.2: Design cost-optimized compute solutions  

🔹 AWS Cost Management & Purchasing Options  

1. **Cost Management Features**  
   - **Cost allocation tags** → phân bổ chi phí theo team, project  
   - **Multi-account billing (AWS Organizations)** → gộp billing, chia sẻ Savings Plans/RIs  

2. **Cost Management Tools**  
   - **[Cost Explorer](../ExerciseAws.md#aws-cost-explorer-là-gì)** → phân tích chi phí theo service/region  
   - **[AWS Budgets](../ExerciseAws.md#aws-budgets-là-gì)** → đặt cảnh báo cost/usage  
   - **AWS Cost & Usage Report (CUR)** → chi tiết chi phí cho phân tích nâng cao  

3. **Purchasing Options**  
   - **On-Demand Instances** → trả tiền theo giờ/giây, phù hợp workload ngắn hạn  
   - **Reserved Instances (RI)** → cam kết 1 hoặc 3 năm → giảm giá đến ~72%  
   - **Savings Plans** → linh hoạt hơn RI, giảm giá compute usage (EC2, [Lambda](../ExerciseAws.md#lambda-là-gì), Fargate)  
   - **Spot Instances** → giá rẻ (giảm đến 90%), nhưng có thể bị AWS thu hồi → phù hợp batch jobs, stateless workloads  
   - **Dedicated Hosts/Instances** → compliance hoặc license-based workloads  

---

🔹 Compute Services & Optimization  

4. **[Amazon EC2](../ExerciseAws.md#amazon-ec2-là-gì)**  
   - **Instance Families**:  
     - General Purpose (t3, m6i)  
     - [Compute Optimized](../ExerciseAws.md#aws-compute-optimizer-là-gì) (c6i)  
     - Memory Optimized (r6i)  
     - Storage Optimized (i3, d2)  
     - Accelerated Computing (p3, g4)  
   - **Instance Right-Sizing** → tránh over-provisioning  
   - **EC2 Auto Scaling** → scale in/out tự động  

5. **Containers**  
   - **Amazon ECS / EKS** → orchestration để tối ưu cluster utilization  
   - **AWS Fargate** → serverless containers, trả tiền theo vCPU & memory dùng thực tế  

6. **Serverless**  
   - **AWS [Lambda](../ExerciseAws.md#lambda-là-gì)** → trả tiền theo request & duration → tiết kiệm cho workloads event-driven  
   - **Step Functions** → orchestration workflow, giảm chi phí quản lý code phức tạp  

7. **Batch & Distributed Computing**  
   - **AWS Batch** → tối ưu compute resource allocation cho batch jobs  
   - **[Amazon EMR](../ExerciseAws.md#amazon-emr-elastic-mapreduce-là-gì)** → big data, Hadoop, Spark (auto scaling cluster để tiết kiệm cost)  
   - **Edge Processing** → AWS Snowball Edge, [Outposts](../ExerciseAws.md#aws-outposts-là-gì) → giảm chi phí bandwidth + latency  

---

🔹 Scaling & Load Balancing  

8. **Scaling Strategies**  
   - **Horizontal Scaling** → thêm nhiều instances (EC2 Auto Scaling Groups)  
   - **Vertical Scaling** → tăng size instance (giới hạn, ít flexible hơn)  
   - **EC2 Hibernation** → giữ state instance, tiết kiệm cost start/stop  
   - **Right-sizing workloads** → chọn instance size phù hợp (vCPU/memory)  

9. **Load Balancing Options**  
   - **Application Load Balancer (ALB)** → Layer 7, HTTP/HTTPS routing, microservices  
   - **Network Load Balancer (NLB)** → Layer 4, TCP/UDP, high performance, millions of requests  
   - **Gateway Load Balancer (GWLB)** → tích hợp với appliances (firewall, IDS/IPS)  

---

🔹 Core Skills  

- Chọn **instance family & size phù hợp** với workload (compute/memory/storage optimized).  
- Quyết định **scaling strategy** (horizontal vs vertical, auto scaling vs hibernation).  
- Dùng **Spot + On-Demand + RI/Savings Plans mix** để cân bằng cost và availability.  
- Dùng **containers (ECS/EKS/Fargate)** và **serverless (Lambda)** để giảm chi phí infra management.  
- Lựa chọn **load balancer phù hợp** (ALB vs NLB vs GWLB).  
- Áp dụng **cost management tools** để monitor và kiểm soát compute chi phí.  

---

✅ **Tóm gọn Statement 4.2**:  
- Tận dụng **RI/Savings Plans/Spot** để giảm chi phí EC2.  
- Sử dụng **serverless (Lambda, Fargate)** khi workload event-driven, unpredictable.  
- Chọn đúng **instance family, size, và scaling strategy** để tránh lãng phí.  
- Tích hợp **[Cost Explorer](../ExerciseAws.md#aws-cost-explorer-là-gì), Budgets, CUR** để tối ưu compute chi phí dài hạn.  


## Task Statement 4.3: Design cost-optimized database solutions  

🔹 AWS Cost Management 

1. **Cost Management Features**  
   - **Cost allocation tags** → gán chi phí DB theo project, team.  
   - **Multi-account billing (AWS Organizations)** → chia sẻ RI cho RDS, Aurora.  

2. **Cost Management Tools**  
   - **[Cost Explorer](../ExerciseAws.md#aws-cost-explorer-là-gì)** → phân tích DB usage (I/O, storage).  
   - **[AWS Budgets](../ExerciseAws.md#aws-budgets-là-gì)** → cảnh báo khi DB vượt cost định sẵn.  
   - **AWS Cost and Usage Report (CUR)** → tracking chi phí chi tiết.  

---

🔹 Database Services & Optimization  

3. **Database Types & Engines**  
   - **Amazon RDS (MySQL, PostgreSQL, Oracle, SQL Server, MariaDB)** → managed relational DB.  
   - **Amazon Aurora (MySQL/Postgres compatible)** → hiệu năng cao, auto-scaling storage.  
   - **Amazon DynamoDB** → NoSQL, serverless, pay-per-request (WCU/RCU).  
   - **Amazon DocumentDB (MongoDB compatible)** → document store.  
   - **Amazon Neptune** → graph DB.  
   - **Amazon Timestream** → time-series data.  
   - **Amazon Redshift** → columnar DB for analytics.  

4. **Database Capacity Planning**  
   - **Provisioned vs On-Demand** (Aurora Serverless, DynamoDB On-Demand).  
   - **Capacity Units (DynamoDB RCU/WCU)** → chỉ trả tiền theo throughput thực tế.  
   - **Right-sizing RDS instances** → chọn instance size phù hợp workload.  

5. **Database Connections & Proxies**  
   - **Amazon RDS Proxy** → connection pooling, giảm chi phí scaling DB.  
   - **Aurora Serverless v2** → tự động scale compute → cost-efficient cho variable workloads.  

---

🔹 Cost Optimization Techniques  

6. **Caching Strategies**  
   - **[Amazon ElastiCache](../ExerciseAws.md#elasticache-là-gì) (Redis/Memcached)** → giảm load DB, tiết kiệm chi phí read-heavy workloads.  
   - **DynamoDB DAX** → caching cho DynamoDB.  

7. **Data Retention & Backup**  
   - **Automated backups & snapshots** → chọn **snapshot frequency** hợp lý để tránh lưu trữ dư thừa.  
   - **Cross-Region Replication** → chỉ dùng khi cần DR, vì tăng chi phí.  
   - **Lifecycle Policies (S3 Glacier/Deep Archive)** → cho log & historical data.  

8. **Replication & Scaling**  
   - **Read Replicas (RDS/Aurora)** → offload reads, tránh scale vertical.  
   - **Aurora Global Database** → multi-Region read replicas cho low-latency (cân nhắc cost cao).  
   - **DynamoDB Auto Scaling / On-Demand** → tránh over-provisioning.  

9. **Migration & Engine Choice**  
   - **AWS DMS (Database Migration Service)** → migrate schema/data với downtime tối thiểu.  
   - **Homogeneous migrations** → MySQL → Aurora MySQL.  
   - **Heterogeneous migrations** → Oracle → Aurora PostgreSQL để giảm license cost.  

---

🔹 Core Skills  

- Thiết kế **backup & retention policies hợp lý** để tối ưu chi phí lưu trữ.  
- Chọn **database engine phù hợp** (MySQL, Postgres, Aurora, DynamoDB, Redshift, Timestream).  
- Quyết định **cost-effective DB service** (Aurora Serverless vs RDS vs DynamoDB).  
- Tích hợp **caching (ElastiCache, DAX)** để giảm chi phí compute I/O DB.  
- Xác định **database type** phù hợp (relational, non-relational, time-series, columnar).  
- Thực hiện **schema & data migration** để tận dụng chi phí thấp hơn (ví dụ: Oracle → Aurora).  

---

✅ **Tóm gọn Statement 4.3**:  
- Tận dụng **Aurora Serverless / DynamoDB On-Demand** cho workload unpredictable để tránh over-provision.  
- Dùng **caching (ElastiCache, DAX)** để giảm chi phí DB scaling.  
- Thiết kế **snapshot & retention policies hợp lý** để tối ưu lưu trữ backup.  
- Chọn **engine & DB type phù hợp** (Aurora, DynamoDB, Redshift, Timestream) thay vì overprovisioned RDS.  
- Sử dụng **DMS** để migrate sang **open-source engines** nhằm cắt giảm license cost.  

## Task Statement 4.4: Design cost-optimized network architectures  

🔹 AWS Cost Management  

1. **Cost Management Features**  
   - **Cost allocation tags** → gán chi phí network theo app/team.  
   - **Multi-account billing (AWS Organizations)** → chia sẻ chi phí kết nối Direct Connect, NAT, Transit Gateway.  

2. **Cost Management Tools**  
   - **AWS [Cost Explorer](../ExerciseAws.md#aws-cost-explorer-là-gì)** → phân tích chi phí network transfer (inter-Region, inter-AZ).  
   - **[AWS Budgets](../ExerciseAws.md#aws-budgets-là-gì)** → alert khi vượt chi phí egress/network.  
   - **AWS Cost and Usage Report (CUR)** → chi tiết usage của NAT Gateway, Direct Connect, Data Transfer.  

---

🔹 Networking Services & Concepts  

3. **Load Balancing**  
   - **Application Load Balancer (ALB)** → L7, cho HTTP/HTTPS, tiết kiệm khi routing app-level.  
   - **Network Load Balancer (NLB)** → L4, hiệu quả cho TCP/UDP traffic.  
   - **Gateway Load Balancer (GWLB)** → dành cho appliances (firewall, IDS).  

4. **NAT Gateways**  
   - **NAT Gateway**: fully managed, HA, nhưng chi phí cao (~$32/month + data).  
   - **NAT Instance**: EC2 custom NAT, rẻ hơn nhưng phải quản lý HA.  
   - **Cost Optimization Strategy**:  
     - Shared **centralized NAT Gateway** cho workload nhỏ.  
     - NAT per-AZ cho high availability (chi phí cao hơn).  

5. **Network Connectivity**  
   - **AWS Site-to-Site VPN** → chi phí thấp, tốt cho traffic nhỏ hoặc DR.  
   - **AWS Direct Connect (DX)** → predictable cost/throughput, tiết kiệm cho traffic lớn.  
   - **Hybrid**: DX + VPN failover (DX primary, VPN backup).  
   - **Public Internet**: rẻ nhất nhưng không secure/stable bằng VPN/DX.  

6. **Routing & Topology**  
   - **VPC Peering** → low cost, nhưng không scale cho nhiều VPC (mesh).  
   - **AWS Transit Gateway (TGW)** → scale tốt nhưng chi phí cao hơn.  
   - **VPC Endpoints (Gateway & Interface)** → giảm chi phí egress khi truy cập S3/DynamoDB từ VPC.  

7. **DNS & Edge Services**  
   - **[Amazon Route 53](../ExerciseAws.md#amazon-route-53-là-gì)** → managed DNS, latency-based routing, cost thấp.  
   - **Amazon CloudFront** (CDN) → giảm chi phí egress khi cache content gần user.  
   - **AWS Global Accelerator** → cải thiện performance, nhưng có cost riêng (cần cân nhắc).  

---

🔹 Cost Optimization Techniques  

8. **Data Transfer Optimization**  
   - **Intra-AZ traffic** → miễn phí.  
   - **Inter-AZ traffic** → tốn phí ($0.01/GB). Cân nhắc co-locating resources trong cùng AZ khi phù hợp.  
   - **Inter-Region transfer** → tốn phí cao hơn. Dùng **S3 Cross-Region Replication** hoặc **CloudFront** khi cần.  
   - **PrivateLink (Interface VPC Endpoint)** → giảm cost so với public traffic cho service-to-service.  

9. **CDN & Edge Caching**  
   - **CloudFront** → giảm egress từ Region.  
   - **Caching (Edge, API Gateway, ElastiCache)** → giảm network calls về backend.  

10. **Throttling & Rate Limiting**  
   - **API Gateway throttling** → tránh overuse dẫn đến chi phí tăng.  
   - **Load balancer target group deregistration delay tuning** → tránh giữ connection lâu không cần thiết.  

---

🔹 Core Skills  

- Cấu hình **NAT Gateway hợp lý** (centralized vs per-AZ).  
- Lựa chọn **network connection cost-effective** (VPN vs Direct Connect vs Internet).  
- Thiết kế **routing strategy** để giảm chi phí transfer (AZ-local, VPC Endpoints, avoid inter-Region egress).  
- Xác định **nhu cầu CDN/edge caching** để tối ưu egress cost.  
- Rà soát workload để phát hiện **overuse NAT, inter-AZ transfers, TGW overprovision**.  
- Áp dụng **throttling strategies** để tránh chi phí bất ngờ do burst traffic.  

---

✅ **Tóm gọn Statement 4.4**:  

- Dùng **VPC Endpoints (Gateway/Interface)** thay vì public traffic để giảm egress cost.  
- Chỉ dùng **Direct Connect** khi traffic lớn → cost/GB thấp hơn VPN.  
- **Centralize NAT Gateway** để tiết kiệm, nhưng cân bằng HA với per-AZ.  
- **CloudFront + Route 53 latency routing** để giảm egress & improve performance.  
- Giữ workload **intra-AZ khi có thể** → tránh phí inter-AZ.  
- Dùng **[Cost Explorer](../ExerciseAws.md#aws-cost-explorer-là-gì) + CUR** để tracking chi phí NAT, DX, inter-AZ transfer.  

