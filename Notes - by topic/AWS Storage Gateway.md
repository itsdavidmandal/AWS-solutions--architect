# AWS Storage Gateway

---

# 1. What the Service Is

**AWS Storage Gateway** is a **hybrid cloud storage service** that connects **on-premises environments to AWS cloud storage**.

It provides **low-latency local access to data** while storing data securely and durably in AWS.

Organizations use Storage Gateway when they want to:

- Use **cloud storage without changing existing applications**
    
- Extend on-premise storage into the cloud
    
- Perform **backup, archiving, and disaster recovery**
    

The gateway runs as either:

- **Virtual appliance (VMware / Hyper-V / KVM)**
    
- **Hardware appliance**
    
- **AWS-hosted gateway**
    

It presents familiar storage interfaces like:

- **NFS**
    
- **SMB**
    
- **iSCSI**
    

But the data is actually stored in **Amazon S3 or Amazon Glacier**.

---

# 2. The Problem the Service Solves

Many enterprises still operate **on-premises infrastructure** but want to use the **AWS cloud for storage**.

Challenges include:

|Problem|Explanation|
|---|---|
|Legacy applications|Many apps require NFS/SMB/iSCSI storage|
|Limited on-prem storage|Expanding local storage is expensive|
|Backup complexity|Tape backups are slow and costly|
|Disaster recovery|Offsite backups are difficult|
|Hybrid environments|Need seamless integration with AWS|

AWS Storage Gateway solves this by:

- Providing **standard storage protocols**
    
- Automatically storing data in AWS
    
- Allowing **cloud-backed storage with local caching**
    

This enables **hybrid cloud architectures**.

---

# 3. Core Concepts and Components

### Storage Gateway Deployment

The gateway runs inside the customer environment.

```text
On-Premise Data Center
        │
    Storage Gateway
        │
      AWS Cloud
        │
   S3 / Glacier / EBS
```

---

### Storage Gateway Types

There are **three main types** of gateways.

|Gateway Type|Protocol|Backend Storage|Use Case|
|---|---|---|---|
|**File Gateway**|NFS / SMB|Amazon S3|File storage and backup|
|**Volume Gateway**|iSCSI|Amazon EBS snapshots|Block storage|
|**Tape Gateway**|iSCSI (VTL)|Amazon S3 / Glacier|Backup and archive|

---

### Local Cache

Storage Gateway maintains a **local cache**.

Purpose:

- Low latency access
    
- Faster reads
    
- Reduced cloud access
    

---

### Key Components

|Component|Purpose|
|---|---|
|Gateway VM|Software appliance|
|Local cache|Stores frequently accessed data|
|Upload buffer|Temporarily holds data before uploading|
|Cloud storage|S3, Glacier, or EBS snapshots|

---

# 4. How the Service Works (Architecture Explanation)

### File Gateway Example

```text
Application Server
      │
   NFS/SMB
      │
Storage Gateway
      │
 Local Cache
      │
 Amazon S3
```

Flow:

1. Application writes file to NFS share.
    
2. File stored in **local cache**.
    
3. Gateway uploads file to **Amazon S3**.
    
4. Frequently accessed files stay cached locally.
    

---

### Volume Gateway Flow

```text
Application
    │
iSCSI Volume
    │
Storage Gateway
    │
Local Disk Cache
    │
EBS Snapshots (S3)
```

Used for **block storage workloads**.

---

### Tape Gateway Flow

```text
Backup Software
     │
Virtual Tape Library (VTL)
     │
Storage Gateway
     │
Amazon S3
     │
Glacier (archival)
```

Used for **backup systems replacing physical tape libraries**.

---

# 5. Key Features and Capabilities

### 1. Hybrid Storage

Enables seamless **on-prem to AWS storage integration**.

---

### 2. Local Caching

Provides **low-latency access to frequently used data**.

---

### 3. Familiar Storage Protocols

Supports:

- NFS
    
- SMB
    
- iSCSI
    

Applications require **no modification**.

---

### 4. Automated Cloud Backup

Data automatically stored in AWS.

---

### 5. Disaster Recovery

Snapshots stored in AWS can be restored quickly.

---

### 6. Virtual Tape Library

Supports existing backup tools such as:

- Veeam
    
- Commvault
    
- NetBackup
    
- Backup Exec
    

---

### 7. Encryption

All data is encrypted:

- **in transit**
    
- **at rest**
    

---

# 6. Real Architecture Examples

---

## Example 1 — Hybrid Backup Solution

```text
On-Prem Servers
      │
Backup Software
      │
Tape Gateway
      │
Amazon S3
      │
Glacier Deep Archive
```

Use case:

Replacing **physical tape backups**.

Benefits:

- No tape hardware
    
- Highly durable backups
    

---

## Example 2 — File Storage Hybrid Cloud

```text
Corporate Office
      │
NFS File Server
      │
Storage Gateway (File Gateway)
      │
Amazon S3
```

Use case:

- Cloud-backed file storage.
    

---

## Example 3 — Disaster Recovery

```text
Production Data Center
        │
Volume Gateway
        │
EBS Snapshots (S3)
        │
AWS Recovery Environment
```

Used for **failover recovery**.

---

# 7. Service Comparisons

### Storage Gateway vs AWS DataSync

|Feature|Storage Gateway|DataSync|
|---|---|---|
|Purpose|Hybrid storage integration|Data migration|
|Operation|Continuous storage access|One-time or scheduled transfer|
|Protocol|NFS/SMB/iSCSI|NFS/SMB|
|Local cache|Yes|No|

Use:

- Storage Gateway → **hybrid storage**
    
- DataSync → **data transfer**
    

---

### Storage Gateway vs AWS Snowball

|Feature|Storage Gateway|Snowball|
|---|---|---|
|Data transfer|Continuous|Large offline transfer|
|Network dependency|Yes|No|
|Use case|Hybrid storage|Massive migration|

---

### File Gateway vs EFS vs S3

|Feature|File Gateway|EFS|S3|
|---|---|---|---|
|Location|Hybrid|AWS cloud|AWS cloud|
|Protocol|NFS/SMB|NFS|API|
|Storage type|Object-backed|File system|Object storage|

---

# 8. Security Model

### Encryption

Data encryption includes:

|Stage|Encryption|
|---|---|
|Data in transit|TLS|
|Data at rest|AWS KMS|
|Cloud storage|S3 encryption|

---

### IAM Integration

Controls:

- Gateway management
    
- Access permissions
    

---

### Access Control

File shares support:

- SMB authentication
    
- Active Directory integration
    

---

### Audit and Monitoring

Integrates with:

- **CloudWatch**
    
- **CloudTrail**
    

---

# 9. Scaling and Performance Characteristics

Storage Gateway scales based on:

|Factor|Impact|
|---|---|
|Cache size|Read performance|
|Network bandwidth|Upload speed|
|AWS storage|Virtually unlimited|

Important point:

- S3 provides **11 nines durability (99.999999999%)**
    

---

# 10. When to Use the Service

Use Storage Gateway when:

- Integrating **on-prem storage with AWS**
    
- Replacing **tape backups**
    
- Implementing **hybrid file storage**
    
- Performing **cloud backup**
    
- Creating **hybrid disaster recovery solutions**
    

---

# 11. When NOT to Use the Service

Do not use Storage Gateway when:

|Scenario|Better Service|
|---|---|
|Large dataset migration|AWS Snowball|
|Fast data transfer|AWS DataSync|
|Pure cloud workloads|Amazon S3|
|Cloud-native file storage|Amazon EFS|

---

# 12. Exam Triggers (Important for AWS SAA Exam)

Key phrases:

- "Hybrid cloud storage"
    
- "On-premises application needs cloud storage"
    
- "Backup to AWS"
    
- "Replace physical tape backups"
    
- "NFS or SMB interface to S3"
    
- "Virtual tape library"
    

These indicate **AWS Storage Gateway**.

---

# 13. Common Exam Scenarios

### Scenario 1

Requirement:

> On-premises application requires **NFS file storage** but data must be stored in **Amazon S3**.

Solution:

**File Gateway**

---

### Scenario 2

Requirement:

> Replace **physical tape backup system** with cloud storage.

Solution:

**Tape Gateway**

---

### Scenario 3

Requirement:

> On-prem application requires **block storage backed by AWS snapshots**.

Solution:

**Volume Gateway**

---

# 14. Common Exam Traps

### Trap 1

Confusing **Storage Gateway vs DataSync**

|Service|Role|
|---|---|
|Storage Gateway|Hybrid storage|
|DataSync|Migration|

---

### Trap 2

Confusing **File Gateway vs EFS**

EFS is **cloud-native file storage**.

File Gateway is **hybrid storage interface to S3**.

---

### Trap 3

Thinking Storage Gateway stores data locally.

It **only caches locally**, but data is stored in AWS.

---

# 15. Memory Trick

Think:

```text
Storage Gateway = Bridge between On-Prem Storage and AWS
```

Mnemonic:

**FVT**

- **F** → File Gateway
    
- **V** → Volume Gateway
    
- **T** → Tape Gateway
    

---

# 16. Final Architect-Level Summary

AWS Storage Gateway is a **hybrid cloud storage service** that allows organizations to integrate **on-premises infrastructure with AWS storage services**.

It enables applications to continue using familiar protocols such as **NFS, SMB, and iSCSI** while storing data in the AWS cloud.

From a cloud architecture perspective, Storage Gateway is used for:

- Hybrid storage integration
    
- Cloud backup solutions
    
- Disaster recovery
    
- Tape backup replacement
    
- Gradual cloud migration
    

It acts as a **bridge between legacy infrastructure and cloud storage**, making it a critical service for enterprises transitioning to AWS.

---

If you want, the **next extremely important SAA-C03 storage services** are:

1️⃣ **Amazon S3 (very heavily tested)**  
2️⃣ **Amazon EFS vs FSx vs EBS**  
3️⃣ **AWS DataSync**  
4️⃣ **AWS Snow Family**  
5️⃣ **AWS Backup**

These together make up **almost 35–40% of the storage questions in the exam**.