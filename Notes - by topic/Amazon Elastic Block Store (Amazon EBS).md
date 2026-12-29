# Amazon Elastic Block Store (Amazon EBS)

---

# 1. What the Service Is

**Amazon Elastic Block Store (EBS)** is a **high-performance block storage service designed for use with Amazon EC2 instances**.

It provides **persistent storage volumes** that behave like traditional hard drives attached to servers.

EBS volumes can be attached to EC2 instances and used for:

- operating system storage
    
- databases
    
- applications
    
- file systems
    

In simple terms:

**EBS is the virtual hard drive for EC2 instances.**

Example:

```text
EC2 Instance
     │
Attached Storage
     │
Amazon EBS Volume
```

The storage remains intact **even if the EC2 instance stops**.

---

# 2. The Problem the Service Solves

EC2 instances require storage to run applications and operating systems.

However, traditional instance storage has limitations:

|Problem|Explanation|
|---|---|
|Data loss|Instance storage disappears when instance stops|
|Limited storage|Instance storage size tied to instance type|
|Performance constraints|Different workloads require different disk types|
|Backup difficulty|Hard to snapshot local disks|

Amazon EBS solves these problems by providing:

- persistent storage
    
- scalable disk volumes
    
- high-performance block storage
    
- snapshot-based backups
    

This enables **durable storage for EC2-based workloads**.

---

# 3. Core Concepts and Components

### EBS Volume

An **EBS volume** is a block storage device attached to an EC2 instance.

Example:

```text
EC2 Instance
   │
EBS Volume
   │
File System
```

Volumes can range from **1 GB to 64 TB**.

---

### Volume Types

AWS provides multiple volume types optimized for different workloads.

|Volume Type|Use Case|
|---|---|
|gp3 / gp2|General-purpose SSD|
|io1 / io2|High-performance databases|
|st1|Throughput optimized HDD|
|sc1|Cold HDD|

Example:

```text
Database workload → io2
General application → gp3
```

---

### Snapshots

**Snapshots** are backups of EBS volumes stored in **Amazon S3**.

Example:

```text
EBS Volume
     │
Create Snapshot
     │
Stored in S3
```

Snapshots allow:

- backup
    
- disaster recovery
    
- volume cloning
    

---

### Attachments

EBS volumes are attached to EC2 instances.

Example:

```text
EC2 Instance
   │
Volume attached as /dev/xvda
```

Volumes can be:

- detached
    
- attached to another instance
    

---

### Encryption

EBS supports encryption using **AWS KMS**.

Encrypted data includes:

- data at rest
    
- data in transit
    
- snapshots
    

---

# 4. How the Service Works (Architecture Explanation)

### Basic EBS Architecture

```text
Application
    │
Operating System
    │
File System
    │
Amazon EBS Volume
```

The OS interacts with the volume like a physical disk.

---

### EC2 + EBS Architecture

```text
EC2 Instance
     │
Amazon EBS Volume
     │
Data Storage
```

EBS volumes are attached to a single EC2 instance within the same Availability Zone.

---

### Snapshot Architecture

```text
EBS Volume
     │
Snapshot
     │
Amazon S3
     │
New EBS Volume
```

Snapshots can be used to create new volumes.

---

# 5. Key Features and Capabilities

### 1. Persistent Storage

Data remains available even if the EC2 instance stops.

---

### 2. High Performance

EBS supports high IOPS workloads such as databases.

Example:

```text
io2 volumes → up to 256,000 IOPS
```

---

### 3. Elastic Volume Resizing

Volumes can be resized without downtime.

Example:

```text
Increase storage
500 GB → 1 TB
```

---

### 4. Snapshots and Backup

EBS snapshots provide incremental backups.

---

### 5. Encryption

Supports encryption using **AWS KMS**.

---

### 6. Multi-Attach

Some volume types allow attachment to multiple EC2 instances.

---

# 6. Real Architecture Examples

---

## Example 1 — Database Storage

```text
EC2 Instance
     │
Amazon EBS (io2)
     │
Database Files
```

Purpose:

High-performance database storage.

---

## Example 2 — Application Server

```text
EC2 Instance
     │
Amazon EBS (gp3)
     │
Application Data
```

Purpose:

General application workloads.

---

## Example 3 — Backup and Recovery

```text
EBS Volume
      │
Snapshot
      │
Restore Volume
      │
Attach to New EC2 Instance
```

Purpose:

Disaster recovery.

---

# 7. Service Comparisons

### EBS vs S3

|Feature|EBS|S3|
|---|---|---|
|Storage type|Block storage|Object storage|
|Use case|EC2 disks|File storage|
|Attachment|Attached to EC2|Accessed via API|

---

### EBS vs EFS

|Feature|EBS|EFS|
|---|---|---|
|Storage type|Block storage|File storage|
|Attachment|Single EC2 instance|Multiple EC2 instances|
|Scaling|Manual|Automatic|

---

### EBS vs Instance Store

|Feature|EBS|Instance Store|
|---|---|---|
|Persistence|Persistent|Temporary|
|Backup|Snapshots supported|No backup|
|Performance|High|Very high|

---

# 8. Security Model

### Encryption

EBS supports encryption using **AWS KMS**.

Encrypted components:

- volumes
    
- snapshots
    
- data transfer
    

---

### IAM Integration

IAM controls:

- snapshot permissions
    
- volume management
    

---

### Access Control

EBS volumes can only be attached to instances in the same Availability Zone.

---

### Snapshot Security

Snapshots stored in S3 can be shared across accounts.

---

# 9. Scaling and Performance Characteristics

EBS is designed for **high-performance storage workloads**.

|Feature|Behavior|
|---|---|
|Volume size|Up to 64 TB|
|IOPS|Up to 256,000|
|Throughput|Up to 4 GB/s|

Performance varies by volume type.

---

# 10. When to Use the Service

Use Amazon EBS when you need:

- persistent storage for EC2
    
- high-performance databases
    
- operating system disks
    
- transactional workloads
    
- application data storage
    

Typical workloads:

- databases
    
- enterprise applications
    
- file systems
    
- boot volumes
    

---

# 11. When NOT to Use the Service

EBS should not be used when:

|Scenario|Better Service|
|---|---|
|Shared file system|Amazon EFS|
|Static file storage|Amazon S3|
|Temporary high-speed storage|Instance Store|

---

# 12. Exam Triggers (Important for AWS SAA Exam)

Key phrases:

- "persistent storage for EC2"
    
- "block storage volume"
    
- "high-performance disk for EC2"
    
- "snapshot backups of EC2 volumes"
    
- "attach storage to EC2 instance"
    

These strongly indicate **Amazon EBS**.

---

# 13. Common Exam Scenarios

### Scenario 1

Requirement:

> Attach persistent storage to an EC2 instance.

Solution:

**Amazon EBS**

---

### Scenario 2

Requirement:

> Create backups of EC2 storage volumes.

Solution:

**EBS Snapshots**

---

### Scenario 3

Requirement:

> Run a database requiring high IOPS.

Solution:

**EBS io2 volume**

---

# 14. Common Exam Traps

### Trap 1

Confusing **EBS vs S3**.

EBS is block storage attached to EC2.

S3 is object storage.

---

### Trap 2

Confusing **EBS vs EFS**.

EFS supports multiple instances.

EBS usually supports one instance.

---

### Trap 3

Using instance store for persistent data.

Instance store is **temporary storage**.

---

# 15. Memory Trick

Think:

```text
EBS = Elastic Block Storage (EC2 disk)
```

Mnemonic:

**EBS → EC2 hard drive.**

---

# 16. Final Architect-Level Summary

Amazon EBS is a **high-performance block storage system designed for EC2 workloads**, providing persistent and scalable storage volumes.

It enables applications to store data reliably with features such as:

- high IOPS performance
    
- snapshot backups
    
- encryption
    
- elastic resizing
    

From a cloud architect perspective, EBS is essential for **stateful EC2-based workloads**, including databases, enterprise applications, and operating system storage.

It is commonly used alongside services such as:

- **Amazon EC2**
    
- **Amazon S3 (for snapshots)**
    
- **AWS Backup**
    
- **Auto Scaling**
    

to build **highly reliable and scalable compute architectures on AWS**.