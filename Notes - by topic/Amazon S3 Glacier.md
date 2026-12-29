# Amazon S3 Glacier (Amazon S3 Glacier Storage Classes)

---

# 1. What the Service Is

**Amazon S3 Glacier** is a **low-cost archival storage solution** designed for **long-term data retention and backup**.

It is part of the **Amazon S3 storage class family** and is optimized for:

- **Data that is rarely accessed**
    
- **Long-term archival**
    
- **Compliance storage**
    
- **Cost-efficient storage of massive datasets**
    

Today, AWS Glacier exists as **three S3 storage classes**:

|Storage Class|Description|
|---|---|
|**S3 Glacier Instant Retrieval**|Archival data with millisecond retrieval|
|**S3 Glacier Flexible Retrieval**|Low-cost archive with minutes–hours retrieval|
|**S3 Glacier Deep Archive**|Lowest-cost storage for long-term archive|

Example use case:

```text
Company stores financial records for 7 years
Access needed rarely
→ Store in S3 Glacier Deep Archive
```

---

# 2. The Problem the Service Solves

Organizations often need to store **massive amounts of historical data** for:

- Legal compliance
    
- Regulatory retention
    
- Backup and disaster recovery
    
- Historical analytics
    
- Media archives
    

However, storing this data in high-performance storage like **S3 Standard** is expensive.

Example cost issue:

```text
100 TB stored in S3 Standard = expensive
100 TB stored in Glacier = much cheaper
```

Problems Glacier solves:

|Problem|Solution|
|---|---|
|High storage cost|Glacier provides extremely low-cost storage|
|Large archival datasets|Designed for PB-scale archives|
|Compliance retention|Supports long-term retention policies|
|Cold data storage|Optimized for rarely accessed data|

---

# 3. Core Concepts and Components

## Glacier Storage Classes

AWS Glacier storage is accessed via **S3 storage classes**.

### 1. S3 Glacier Instant Retrieval

Characteristics:

|Feature|Value|
|---|---|
|Access latency|Milliseconds|
|Use case|Archive with occasional access|
|Cost|Cheaper than S3 Standard|

Example:

```text
Medical images archived but occasionally accessed
```

---

### 2. S3 Glacier Flexible Retrieval

Previously known as **Amazon Glacier**.

Retrieval speeds:

|Retrieval Type|Time|
|---|---|
|Expedited|1–5 minutes|
|Standard|3–5 hours|
|Bulk|5–12 hours|

Use case:

```text
Backup archives
```

---

### 3. S3 Glacier Deep Archive

The **cheapest storage option in AWS**.

Retrieval time:

|Retrieval Type|Time|
|---|---|
|Standard|12 hours|
|Bulk|48 hours|

Use case:

```text
Long-term legal archives
```

---

## Archives

In Glacier terminology, files are called **archives**.

Example:

```text
archive: financial_records_2018.zip
archive: medical_images.tar
```

---

## Vaults (Legacy Concept)

Older Glacier architecture used **vaults**.

Modern architecture uses:

```text
S3 Buckets + Glacier storage classes
```

Vaults are mostly **deprecated for new designs**.

---

## Retrieval Jobs

When retrieving Glacier data, a **retrieval job** is created.

Flow:

```text
Request retrieval
      │
      ▼
Glacier processes request
      │
      ▼
Data becomes available
```

---

# 4. How the Service Works (Architecture Explanation)

### Basic Architecture

```text
Application
      │
      ▼
Amazon S3 Bucket
      │
      ▼
Glacier Storage Class
      │
      ▼
Long-term archival storage
```

Data is stored in S3 but moved to **Glacier storage tiers**.

---

### Lifecycle Transition Architecture

Typical archive lifecycle:

```text
Day 0   → S3 Standard
Day 30  → S3 Standard-IA
Day 90  → S3 Glacier Flexible Retrieval
Day 365 → Glacier Deep Archive
```

This is controlled by **S3 Lifecycle Policies**.

---

### Retrieval Flow

```text
User requests file
        │
        ▼
Glacier retrieval job
        │
        ▼
Wait (minutes or hours)
        │
        ▼
File available in S3
```

---

# 5. Key Features and Capabilities

|Feature|Description|
|---|---|
|Extremely low cost|Cheapest AWS storage|
|Long-term archival|Designed for years of retention|
|Lifecycle integration|Automatic transition from S3|
|Flexible retrieval options|Choose speed vs cost|
|Durability|99.999999999% (11 nines)|
|Encryption|Supports S3 encryption|
|Compliance features|Object lock and retention|

---

# 6. Real Architecture Examples

---

## Example 1: Backup and Disaster Recovery

```text
Production Database
       │
       ▼
Daily Backup
       │
       ▼
Amazon S3
       │
Lifecycle rule
       ▼
S3 Glacier Flexible Retrieval
```

---

## Example 2: Compliance Archive

Financial institutions often require **7–10 years of data retention**.

```text
Financial Records
       │
       ▼
Amazon S3
       │
       ▼
Glacier Deep Archive
```

---

## Example 3: Media Archival

Film studios archive old content.

```text
Video Library
      │
      ▼
Amazon S3
      │
      ▼
Glacier Deep Archive
```

---

# 7. Service Comparisons

### S3 Standard vs Glacier

|Feature|S3 Standard|Glacier|
|---|---|---|
|Access latency|Milliseconds|Minutes to hours|
|Cost|Higher|Much cheaper|
|Use case|Active data|Archive storage|

---

### Glacier Flexible vs Deep Archive

|Feature|Glacier Flexible|Glacier Deep Archive|
|---|---|---|
|Retrieval time|Minutes–hours|12–48 hours|
|Cost|Low|Lowest|
|Use case|Backup archives|Long-term compliance|

---

### Glacier vs EBS Snapshots

|Feature|Glacier|EBS Snapshots|
|---|---|---|
|Storage type|Object archive|Block snapshot|
|Use case|File archives|EC2 disk backup|

---

# 8. Security Model

Glacier inherits security features from **Amazon S3**.

---

## IAM

Controls who can:

- Upload archives
    
- Retrieve archives
    
- Manage lifecycle rules
    

Example permissions:

```text
s3:GetObject
s3:RestoreObject
s3:PutLifecycleConfiguration
```

---

## Encryption

Supported encryption methods:

|Encryption Type|Description|
|---|---|
|SSE-S3|AWS-managed keys|
|SSE-KMS|KMS encryption|
|Client-side encryption|Encryption before upload|

---

## Object Lock

Supports **Write Once Read Many (WORM)**.

Used for:

- Legal compliance
    
- Financial record retention
    

---

## Access Policies

Security can be enforced using:

- Bucket policies
    
- IAM policies
    
- Block public access
    

---

# 9. Scaling and Performance Characteristics

Glacier offers **massive scalability**.

Capabilities:

|Feature|Description|
|---|---|
|Unlimited storage|Virtually unlimited capacity|
|Automatic scaling|No capacity planning|
|High durability|11 nines durability|
|Global accessibility|Accessible through S3 APIs|

However:

|Limitation|Explanation|
|---|---|
|Slow retrieval|Not suitable for frequent access|
|Retrieval cost|Charges apply when retrieving data|

---

# 10. When to Use the Service

Use Glacier when you need:

- Long-term backup
    
- Regulatory compliance storage
    
- Historical archives
    
- Media storage archives
    
- Disaster recovery archives
    

Typical workloads:

- Financial records
    
- Medical archives
    
- Security logs
    
- Backup snapshots
    

---

# 11. When NOT to Use the Service

Do NOT use Glacier when:

|Scenario|Better Service|
|---|---|
|Frequently accessed data|S3 Standard|
|Real-time application data|DynamoDB|
|Low-latency storage|EBS|
|Shared file system|EFS|

---

# 12. Exam Triggers (Important for AWS SAA Exam)

Look for phrases like:

- **Long-term archival**
    
- **Lowest-cost storage**
    
- **Data rarely accessed**
    
- **Archive for compliance**
    
- **Years of retention**
    

These indicate:

```text
Amazon S3 Glacier
```

---

# 13. Common Exam Scenarios

### Scenario 1

A company must **store compliance logs for 10 years** at the lowest cost.

Correct solution:

```text
S3 Glacier Deep Archive
```

---

### Scenario 2

A company stores **backup archives rarely accessed but sometimes retrieved quickly**.

Correct solution:

```text
S3 Glacier Flexible Retrieval
```

---

### Scenario 3

An organization archives **media files but occasionally retrieves them instantly**.

Correct solution:

```text
S3 Glacier Instant Retrieval
```

---

# 14. Common Exam Traps

|Trap|Why It’s Wrong|
|---|---|
|Choosing S3 Standard|Too expensive for long-term archive|
|Choosing EBS|Block storage, not archival|
|Choosing DynamoDB|Not for file storage|

---

# 15. Memory Trick

Think:

```text
Glacier = Frozen Data
```

Meaning:

```text
Stored for years, accessed rarely
```

Or:

```text
Cold storage = Glacier
```

---

# 16. Final Architect-Level Summary

Amazon S3 Glacier provides **ultra-low-cost storage for long-term archival data** while maintaining the **same durability and security guarantees as Amazon S3**.

It enables organizations to store massive amounts of rarely accessed data while minimizing storage costs.

In modern AWS architectures, Glacier is typically used with:

- **S3 Lifecycle Policies**
    
- **Backup solutions**
    
- **Compliance storage**
    

From a cloud architect perspective:

**Glacier is the optimal solution for cold storage workloads where cost efficiency is more important than immediate data access.**