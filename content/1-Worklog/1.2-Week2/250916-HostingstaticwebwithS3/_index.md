---
title: "Hosting static website with Amazon S3 "
weight: 3
chapter: false
pre: " <b> 1.2.3 </b> "
---
# INTRODUCTION

## Overview

Amazon S3 is a highly scalable (có khả năng mở rộng cao), secure, and durable object storage service, designed to deliver **11 nines (99.999999999%) durability** and serve millions of applications worldwide.

---

## Core Concepts

### Buckets

- **Definition:** Top-level containers for storing objects.
- **Key Details:**
    - Must have globally unique names.
    - Limited to 100 per AWS account (can request increase).
    - Exist in a specific AWS region.
    - Apply policies, permissions, and features like versioning or encryption.
- **Analogy:** Filing cabinet.

### Objects

- **Definition:** The actual data (files) stored inside buckets.
- **Key Details:**
    - Uniquely named *within* a bucket.
    - Size: 0 bytes to 5 TB.
    - Unlimited per bucket.
    - Contain data + metadata, with individual permissions.
- **Analogy:** Documents inside a filing cabinet.

**Relationship:**

A **bucket** is the container, and **objects** are the content.

---

## Key Features

- **Storage Classes:**
    - Standard, Intelligent-Tiering, Standard-IA, Glacier, Glacier Deep Archive.
- **Security & Compliance:**
    - Encryption at rest/in transit, IAM policies, ACLs, AWS CloudTrail.
    - Compliant with SOC, PCI, HIPAA, etc.
- **Management & Analytics:**
    - Versioning, Cross-Region Replication, Lifecycle rules, Storage Lens.
- **Performance & Availability:**
    - 99.99% availability SLA (Standard class).
    - High request throughput (3,500 write / 5,500 read per second per prefix).
    - Multipart upload, Transfer Acceleration.

---

## Common Use Cases

- Data lakes & analytics
- Backup & restore
- Content distribution & static website hosting
- Archiving & compliance
- Disaster recovery
- App data storage
- Media & entertainment content delivery

---

## Benefits

- **Scalability:** Virtually unlimited storage.
- **Durability:** 11 nines data protection.
- **Cost-effective:** Multiple pricing tiers, pay-as-you-go.
- **Security:** Strong encryption + fine-grained access control.
- **Integration:** Works seamlessly with other AWS services.
- **Global accessibility:** Accessible worldwide.

---

✅ **In short:** Amazon S3 provides a flexible, secure, and highly durable storage platform that can scale with any workload—whether for backups, analytics, content delivery, or long-term archiving.

---

Would you like me to create a **one-page infographic-style cheat sheet** out of this summary so it’s easier to study at a glance?

# PREPARE

### Create S3 Bucket

### Load Data

# ENABLE STATIC WEBSITE

### Enable static website hosting

Static website hosting allows you to host a website directly from an S3 bucket. Unlike dynamic websites that require server-side processing, static websites consist of fixed content (HTML, CSS, JavaScript, images) that is delivered directly to users’ browsers. S3 can serve these files efficiently and cost-effectively.

### Benefits of S3 Static Website Hosting

- **Cost-Effective**: Pay only for storage and data transfer
- **Scalable**: Automatically handles traffic spikes
- **Reliable**: Built on AWS’s robust infrastructure
- **Fast**: Content served from AWS edge locations
- **Simple**: No server management required

![image.png](image.png)

![image.png](image%201.png)

![image.png](image%202.png)

# CONFIGURE PUBLIC ACCESS BLOCK

![image.png](image%203.png)

![image.png](image%204.png)

# CONFIGURE PUBLIC OBJECTS

![image.png](image%205.png)

![image.png](image%206.png)

![image.png](image%207.png)

![image.png](image%208.png)

![image.png](image%209.png)

![image.png](image%2010.png)

![image.png](image%2011.png)

# TEST WEBSITE

# ACCELERATE STATIC WEBSITES WITH CLOUDFRONT

![image.png](image%2012.png)

# BUCKET VERSONING

# MOVE OBJECTS

# REPLICATION OBJECT MULTI REGION