
# AWS Storage Gateway

## What is AWS Storage Gateway?

AWS Storage Gateway is a **hybrid cloud storage service** that connects **on-premises environments** with **AWS cloud storage**.  
It allows on-prem applications to seamlessly use **AWS storage (S3, Glacier, EBS snapshots)** using **standard storage protocols**.

👉 Designed mainly for **hybrid architectures**.

---

## Types of AWS Storage Gateway (VERY IMPORTANT FOR EXAMS)

AWS Storage Gateway has **4 gateway types**:

---

### 1️⃣ **S3 File Gateway**

**Use case:** Store files in Amazon S3 using file protocols

**Key Points:**

- Presents **NFS or SMB** interface
    
- Files are stored as **objects in S3**
    
- Supports:
    
    - S3 Standard
        
    - S3 Intelligent-Tiering
        
    - S3 Glacier (via lifecycle policies)
        
- Metadata stored locally, data stored in S3
    

**Common Uses:**

- File shares
    
- Content repositories
    
- Backup and archiving
    
- Lift-and-shift file storage to S3
    

---

### 2️⃣ **FSx File Gateway**

**Use case:** On-prem access to Amazon FSx

**Key Points:**

- Connects on-premises apps to:
    
    - **Amazon FSx for Windows File Server**
        
- Uses **SMB protocol**
    
- Fully supports Windows features:
    
    - NTFS
        
    - Active Directory
        
    - ACLs
        

**Common Uses:**

- Windows workloads
    
- Legacy applications needing SMB
    
- Hybrid Windows file systems
    

---

### 3️⃣ **Volume Gateway**

**Use case:** Block storage backed by AWS

There are **two modes**:

#### a) Cached Volumes

- Primary data stored in **S3**
    
- Frequently accessed data cached locally
    
- Snapshots stored as **EBS snapshots**
    
- Cost-effective
    

#### b) Stored Volumes

- Primary data stored **on-prem**
    
- Asynchronous backups to AWS
    
- Used when **low-latency local access is critical**
    

**Protocols:**

- iSCSI (block storage)
    

---

### 4️⃣ **Tape Gateway**

**Use case:** Replace physical tape libraries

**Key Points:**

- Virtual Tape Library (VTL)
    
- Integrates with existing backup software
    
- Tapes stored in:
    
    - S3 Glacier
        
    - S3 Glacier Deep Archive
        

**Common Uses:**

- Backup & long-term archival
    
- Compliance and regulatory requirements
    

---

## Architecture Summary (Exam Favorite)

|Gateway Type|Protocol|Backing Storage|
|---|---|---|
|S3 File Gateway|NFS / SMB|Amazon S3|
|FSx File Gateway|SMB|Amazon FSx|
|Volume Gateway|iSCSI|Amazon S3 + EBS snapshots|
|Tape Gateway|iSCSI|S3 Glacier / Deep Archive|

---

## Deployment Options

- VMware ESXi
    
- Microsoft Hyper-V
    
- KVM
    
- Amazon EC2
    
- Hardware appliance
    

---

## Security

- IAM roles
    
- Data encrypted:
    
    - In transit (TLS)
        
    - At rest (KMS)
        
- Supports Active Directory (SMB gateways)
    

---

## Monitoring

- Amazon CloudWatch
    
- Gateway metrics
    
- Alerts on performance and health
    

---

# 🔥 HOW THIS COMES IN AWS EXAMS (VERY IMPORTANT)

### ✅ If the question says:

**“On-premises application needs to store files directly in S3 using NFS/SMB”**  
➡️ **S3 File Gateway**

---

### ✅ If the question says:

**“Windows applications need SMB access to cloud file storage with AD support”**  
➡️ **FSx File Gateway**

---

### ✅ If the question says:

**“Low-latency block storage with cloud backup using iSCSI”**  
➡️ **Volume Gateway**

---

### ✅ If the question says:

**“Replace physical tape backup system with AWS storage”**  
➡️ **Tape Gateway**

---

### ✅ Keywords that hint Storage Gateway:

- Hybrid storage
    
- On-premises + AWS
    
- iSCSI
    
- NFS / SMB
    
- Backup to AWS
    
- Tape replacement
    
- Legacy applications
    

---

## Common Traps in Exams 🚨

- ❌ Choosing **EFS** when the requirement is **on-prem**
    
- ❌ Choosing **DataSync** when continuous access is required (DataSync is for migration)
    
- ❌ Confusing **FSx File Gateway** with **S3 File Gateway**
    

---

## One-Line Memory Trick 🧠

> **“File → S3 / FSx | Block → Volume | Backup → Tape”**

---

If you want, next I can:

- Compare **Storage Gateway vs DataSync**
    
- Give **real SAA-C03 sample MCQs**
    
- Create a **1-page revision cheat sheet**
    
- Map this topic to **AWS Well-Architected Framework**
    

Just tell me 👍