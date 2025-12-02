---
title: "Create Database on Amazon RDS"
weight: 5
chapter: false
pre: " <b> 1.2.5 </b> "
---

### INTRODUCTION

Amazon Relational Database Service (Amazon RDS) is a managed AWS service for deploying and managing relational databases. It's an Online Transaction Processing (OLTP) database best suited for structured, relational data.

**Key Features and Concepts:**

- **Managed Service:** AWS handles security, patching, backups, and software updates. You don't have root access to the underlying EC2 instance, with the exception of **Amazon RDS Custom**.
- **Supported Engines:** Amazon Aurora, MySQL, MariaDB, Oracle, SQL Server, and PostgreSQL.
- **DB Instance:** A cloud-based database environment with dedicated compute and storage. Accessed via a DNS endpoint.
- **High Availability:**
    - **Multi-AZ Deployments:** Creates a synchronous, standby replica in a different Availability Zone (AZ) for high durability and automatic failover in case of an issue. Snapshots and backups are taken from the standby instance to avoid I/O suspension on the primary.
    - **Read Replicas:** Asynchronous replicas for offloading read-heavy workloads and providing read-only DR. You can have up to 5 read replicas. They can be within the same region or cross-region.
- **Scalability:** You can scale compute and storage up. Scaling compute causes downtime, while scaling storage can happen with potential performance degradation. You cannot decrease allocated storage for a running instance.
- **Storage:** RDS uses EBS volumes. Options include General Purpose SSD, Provisioned IOPS SSD (for I/O-intensive workloads), and Magnetic (legacy).
- **Encryption:** You can encrypt RDS instances and snapshots at rest using AWS KMS. Encryption is transparent, and all related elements (backups, read replicas) are also encrypted. You must create a new encrypted instance from a snapshot to encrypt an existing unencrypted one. SSL encryption is also supported for data in transit.
- **DB Snapshots:** User-initiated backups stored on S3. Restoring from a snapshot creates a new DB instance with a new endpoint.
- **DB Subnet Groups:** A collection of subnets (ideally in at least two AZs) designated for your DB instances within a VPC.
- **Maintenance Windows:** Customer-defined 30-minute windows for automated patching and modifications.
- **Pricing:** Based on instance hours, storage, I/O requests, and data transfer. Backup storage is free up to the provisioned volume size. Multi-AZ deployments incur costs for the standby instance.
- **Migration:** AWS Database Migration Service (DMS) and Schema Conversion Tool (SCT) assist with migrating databases to RDS with minimal downtime.
- **Monitoring and Logging:** Integration with AWS services like CloudWatch, EventBridge, and CloudTrail for performance monitoring, event notifications, and API call logging.

**Use Cases, Alternatives, and Anti-Patterns:**

- **Use RDS for:** Traditional relational databases for OLTP, structured data, and existing applications requiring an RDBMS.
- **Alternatives:**
    - **Databases on EC2:** For full control over the database, unsupported engines (like IBM DB2 or SAP HANA), or when migration to a managed service is not feasible.
    - **DynamoDB:** For name/value pair data, high I/O needs, or unpredictable data structures.
    - **RedShift:** For massive-scale data warehousing (OLAP).
    - **Elasticache:** For fast, temporary, volatile data.
    - **S3:** For storing large binary objects (BLOBs) and static websites.
