

# 🗄️ **AWS Storage Gateway – Gateway Types**

**AWS Storage Gateway** is a **hybrid cloud storage service** that connects **on-premises environments** with **AWS storage services**.

> Think: **“On-prem apps → local access → data stored in AWS.”**

---

## 1️⃣ **Volume Gateway**

### What it is

Presents **block storage volumes** to on-premises applications using **iSCSI**, while storing data in AWS.

### Modes

- **Cached Volumes**
    
    - Frequently accessed data → on-prem
        
    - Full dataset → Amazon S3 (backed by EBS snapshots)
        
- **Stored Volumes**
    
    - Full dataset → on-prem
        
    - Backups/snapshots → Amazon S3
        

### Backend Storage

- **Amazon S3** (primary)
    
- **EBS snapshots** for backups
    

### Use Cases

- Lift-and-shift legacy apps
    
- Low-latency local access with cloud durability
    
- Backup and disaster recovery
    

### Exam Triggers

- _“Block storage”_
    
- _“iSCSI volumes”_
    
- _“On-premises applications need low latency”_
    
- _“Snapshots in AWS”_
    

👉 **Answer:** Volume Gateway

---

## 2️⃣ **Tape Gateway**

### What it is

Replaces **physical tape libraries** with **virtual tapes** stored in AWS.

### Backend Storage

- **Amazon S3** → active virtual tapes
    
- **Amazon S3 Glacier / Glacier Deep Archive** → archived tapes
    

### Key Features

- Works with existing **backup software**
    
- No changes to backup workflows
    
- Extremely cost-effective for long-term backups
    

### Use Cases

- Tape backup modernization
    
- Long-term archival
    
- Compliance and retention
    

### Exam Triggers

- _“Replace physical tape backup”_
    
- _“Virtual tape library (VTL)”_
    
- _“Archival storage”_
    

👉 **Answer:** Tape Gateway

---

## 3️⃣ **Amazon S3 File Gateway**

### What it is

Provides a **file interface (NFS / SMB)** for on-prem applications while storing files as **objects in Amazon S3**.

### Backend Storage

- **Amazon S3**
    

### Key Features

- Files become S3 objects
    
- Supports S3 lifecycle policies
    
- File metadata stored locally for low latency
    

### Use Cases

- File shares backed by S3
    
- Content repositories
    
- Data lakes ingestion
    

### Exam Triggers

- _“File storage backed by S3”_
    
- _“NFS or SMB access”_
    
- _“Objects in S3”_
    

👉 **Answer:** S3 File Gateway

---

## 4️⃣ **Amazon FSx File Gateway**

### What it is

Provides **native Windows file access (SMB)** to **Amazon FSx for Windows File Server**.

### Backend Storage

- **Amazon FSx for Windows File Server**
    

### Key Features

- Full **Windows file system features**
    
- Active Directory integration
    
- NTFS permissions
    

### Use Cases

- Windows applications
    
- User home directories
    
- Corporate file shares
    

### Exam Triggers

- _“Windows file system”_
    
- _“Active Directory integration”_
    
- _“SMB with FSx”_
    

👉 **Answer:** FSx File Gateway

---

# 🧠 **Quick Exam Decision Guide**

|Requirement in Question|Correct Choice|
|---|---|
|Block storage / iSCSI|Volume Gateway|
|Tape backup replacement|Tape Gateway|
|Files stored as S3 objects|S3 File Gateway|
|Windows file shares / AD|FSx File Gateway|

---

# 📊 **Comparison Table**

|Feature|Volume Gateway|Tape Gateway|S3 File Gateway|FSx File Gateway|
|---|---|---|---|---|
|Interface|Block (iSCSI)|Virtual Tape|File (NFS/SMB)|File (SMB)|
|Backend Storage|S3 + EBS snapshots|S3 + Glacier|S3|FSx for Windows|
|Use Case|App storage & backups|Tape replacement|File shares on S3|Windows file systems|
|OS Focus|Any|Backup systems|Linux & Windows|Windows only|
|Exam Keywords|iSCSI, snapshots|VTL, tape|Objects, S3|AD, NTFS|

---

# 🧠 **One-Line Memory Trick**

> **Block → Volume | Tape → Tape | Files → S3 File | Windows Files → FSx File**

---

If you want, next I can:

- 🔥 Create a **“Storage Services Mega Cheat Sheet”** (EBS, EFS, S3, FSx, Storage Gateway)
    
- 🧪 Give **10 SAA-C03 exam-style questions** only on Storage Gateway
    
- 🧩 Build a **decision flowchart** for AWS storage questions
    

Just tell me 👍