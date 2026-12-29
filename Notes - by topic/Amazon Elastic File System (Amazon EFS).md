# Amazon Elastic File System (Amazon EFS)

---

# 1. What the Service Is

**Amazon Elastic File System (Amazon EFS)** is a **fully managed, scalable network file storage service for use with AWS compute services such as EC2, ECS, EKS, and Lambda**.

It provides **shared file storage** that can be accessed simultaneously by **multiple compute instances**.

EFS uses the **Network File System (NFS) protocol**, allowing Linux-based applications to mount the file system just like a local directory.

In simple terms:

**EFS is a shared network file system for AWS compute resources.**

Example architecture:

```text
EC2 Instance 1
        │
EC2 Instance 2
        │
EC2 Instance 3
        │
Amazon EFS (shared storage)
```

All instances access the same file system.

---

# 2. The Problem the Service Solves

Traditional block storage (like EBS) has limitations in distributed environments.

Common problems include:

|Problem|Explanation|
|---|---|
|Single-instance storage|EBS typically attaches to one EC2 instance|
|Shared file access|Applications require shared file systems|
|Scaling storage|Manual scaling of storage systems|
|File system management|Managing NAS infrastructure is complex|

Amazon EFS solves these issues by providing:

- **shared file storage**
    
- **automatic scaling**
    
- **managed file system infrastructure**
    

This allows applications to **share data across multiple compute instances simultaneously**.

---

# 3. Core Concepts and Components

### File System

An **EFS file system** is the main storage resource.

Example:

```text
EFS File System: /mnt/shared-data
```

This file system can store:

- application files
    
- media files
    
- shared datasets
    

---

### Mount Targets

**Mount targets** allow EC2 instances to connect to the EFS file system within a VPC.

Each **Availability Zone (AZ)** requires its own mount target.

Example:

```text
EFS File System
   │
Mount Target (AZ1)
Mount Target (AZ2)
Mount Target (AZ3)
```

---

### NFS Protocol

EFS uses the **NFSv4 protocol**.

Applications mount EFS like a normal directory:

```bash
sudo mount -t nfs4 fs-12345.efs.us-east-1.amazonaws.com:/ /mnt/efs
```

---

### Performance Modes

EFS supports two performance modes.

|Mode|Use Case|
|---|---|
|General Purpose|Low-latency workloads|
|Max I/O|High-throughput workloads|

---

### Throughput Modes

EFS supports multiple throughput modes.

|Mode|Description|
|---|---|
|Bursting|Default mode|
|Provisioned|Guaranteed throughput|
|Elastic|Automatically adjusts throughput|

---

# 4. How the Service Works (Architecture Explanation)

### EFS Architecture

```text
Multiple EC2 Instances
        │
        │
Amazon EFS
        │
Distributed Storage Across AZs
```

EFS stores data redundantly across multiple Availability Zones.

---

### Mount Workflow

```text
EC2 Instance
      │
Mount NFS File System
      │
EFS Mount Target
      │
EFS Storage
```

---

### Distributed Application Example

```text
Web Server 1
      │
Web Server 2
      │
Web Server 3
      │
Shared File Storage (EFS)
```

This enables **horizontal scaling of applications**.

---

# 5. Key Features and Capabilities

### 1. Shared File Storage

Multiple EC2 instances can access the same file system simultaneously.

---

### 2. Automatic Scaling

EFS automatically scales storage from **GBs to petabytes**.

No manual capacity provisioning required.

---

### 3. High Availability

Data is stored across **multiple Availability Zones**.

---

### 4. Fully Managed

AWS manages:

- storage infrastructure
    
- scaling
    
- patching
    

---

### 5. Elastic Throughput

Throughput adjusts automatically based on workload.

---

### 6. Integration with AWS Compute Services

EFS integrates with:

- Amazon EC2
    
- Amazon ECS
    
- Amazon EKS
    
- AWS Lambda
    

---

# 6. Real Architecture Examples

---

## Example 1 — Shared Web Content

```text
Load Balancer
     │
EC2 Instances
     │
Amazon EFS
     │
Shared website files
```

Purpose:

Multiple web servers serve the same content.

---

## Example 2 — Container Storage

```text
EKS Cluster
     │
Containers
     │
Amazon EFS
     │
Persistent shared storage
```

Purpose:

Shared persistent storage for containers.

---

## Example 3 — Big Data Analytics

```text
Analytics Cluster
       │
Multiple EC2 nodes
       │
Amazon EFS
       │
Shared dataset storage
```

Purpose:

Distributed processing of shared data.

---

# 7. Service Comparisons

### EFS vs EBS

|Feature|EFS|EBS|
|---|---|---|
|Storage type|File storage|Block storage|
|Access|Multiple instances|Usually single instance|
|Scaling|Automatic|Manual|

---

### EFS vs S3

|Feature|EFS|S3|
|---|---|---|
|Storage type|File system|Object storage|
|Access|NFS mount|API access|
|Use case|Shared file systems|Static storage|

---

### EFS vs FSx

|Feature|EFS|FSx|
|---|---|---|
|Protocol|NFS|Multiple protocols|
|Use case|Linux file systems|Specialized workloads|

---

# 8. Security Model

### VPC Integration

EFS runs inside an **Amazon VPC**.

Access is controlled using:

- security groups
    
- network configuration
    

---

### Encryption

EFS supports encryption:

|Type|Supported|
|---|---|
|Encryption at rest|Yes (KMS)|
|Encryption in transit|Yes|

---

### Access Control

Access can be restricted using:

- POSIX file permissions
    
- IAM policies
    

---

### Identity Integration

EFS supports **IAM authorization for NFS clients**.

---

# 9. Scaling and Performance Characteristics

EFS automatically scales.

|Feature|Behavior|
|---|---|
|Storage capacity|Automatic|
|Throughput|Elastic|
|Availability|Multi-AZ|

EFS supports **thousands of concurrent connections**.

---

# 10. When to Use the Service

Use Amazon EFS when you need:

- shared file storage
    
- distributed applications
    
- container persistent storage
    
- scalable file systems
    
- Linux-based file sharing
    

Typical workloads include:

- web servers
    
- container platforms
    
- analytics pipelines
    
- media workflows
    

---

# 11. When NOT to Use the Service

EFS should not be used when:

|Scenario|Better Service|
|---|---|
|High-performance database disks|Amazon EBS|
|Object storage|Amazon S3|
|Windows file system|Amazon FSx|

---

# 12. Exam Triggers (Important for AWS SAA Exam)

Key phrases:

- "shared file system"
    
- "multiple EC2 instances access same storage"
    
- "NFS-based storage"
    
- "scalable file storage"
    
- "distributed application storage"
    

These indicate **Amazon EFS**.

---

# 13. Common Exam Scenarios

### Scenario 1

Requirement:

> Multiple EC2 instances must access the same file storage.

Solution:

**Amazon EFS**

---

### Scenario 2

Requirement:

> A container platform needs shared persistent storage.

Solution:

**Amazon EFS**

---

### Scenario 3

Requirement:

> Build a distributed application with shared file access.

Solution:

**Amazon EFS**

---

# 14. Common Exam Traps

### Trap 1

Confusing **EFS vs EBS**.

EBS → single instance block storage.  
EFS → shared file storage.

---

### Trap 2

Using EFS for object storage.

Object storage belongs in **Amazon S3**.

---

### Trap 3

Using EFS for Windows workloads.

Windows file systems should use **Amazon FSx for Windows**.

---

# 15. Memory Trick

Think:

```text
EFS = Elastic File Share
```

Mnemonic:

**EFS → shared file system for EC2.**

---

# 16. Final Architect-Level Summary

Amazon EFS is a **highly available, scalable network file system designed for shared access across AWS compute services**.

It provides a **fully managed NFS-based storage solution** that automatically scales and supports concurrent access from thousands of clients.

From a cloud architect perspective, EFS is ideal for **distributed applications and shared storage workloads**, particularly when multiple compute resources need simultaneous access to the same files.

It commonly integrates with:

- **Amazon EC2**
    
- **Amazon ECS**
    
- **Amazon EKS**
    
- **AWS Lambda**
    

to build **scalable, shared-storage architectures in AWS environments**.