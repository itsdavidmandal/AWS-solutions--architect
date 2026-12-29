
[Amazon Elastic Block Store (Amazon EBS)](../Notes%20-%20by%20topic/Amazon%20Elastic%20Block%20Store%20(Amazon%20EBS).md)

Here are **20 AWS SAA-C03 level questions** focused on **Amazon Elastic Block Store**.  
These questions cover **architecture, volume types, performance, snapshots, and best practices** relevant for the SAA-C03 exam.

---

# Amazon Elastic Block Store (Amazon EBS) — 20 Exam-Level Questions

### 1.

What type of storage does Amazon EBS provide?

A) Object storage  
B) Block storage  
C) File storage  
D) Archive storage

✅ **Answer:** B  
**Explanation:** Amazon EBS provides **persistent block-level storage** for EC2 instances.

---

### 2.

Which AWS compute service primarily uses Amazon EBS volumes?

A) Amazon S3  
B) AWS Lambda  
C) Amazon EC2  
D) AWS Batch

✅ **Answer:** C  
EBS volumes attach directly to **Amazon EC2** instances.

---

### 3.

What is the maximum size of a single Amazon EBS volume?

A) 2 TB  
B) 8 TB  
C) 16 TB  
D) 64 TB

✅ **Answer:** D

---

### 4.

Which EBS volume type is designed for **high-performance SSD storage for transactional workloads**?

A) gp3  
B) st1  
C) sc1  
D) Magnetic

✅ **Answer:** A

---

### 5.

Which EBS volume type provides **the highest performance and lowest latency for mission-critical applications**?

A) gp3  
B) io2  
C) st1  
D) sc1

✅ **Answer:** B  
**Explanation:** **io2 volumes** are designed for high-performance databases requiring high IOPS.

---

### 6.

Which EBS volume type is optimized for **large sequential workloads like big data or log processing**?

A) gp3  
B) io2  
C) st1  
D) sc1

✅ **Answer:** C

---

### 7.

Which EBS volume type is the **lowest-cost option for infrequently accessed workloads**?

A) gp3  
B) io2  
C) st1  
D) sc1

✅ **Answer:** D

---

### 8.

What is the main difference between **gp2 and gp3** EBS volumes?

A) gp3 allows independent configuration of IOPS and throughput  
B) gp2 supports higher durability  
C) gp2 supports encryption while gp3 does not  
D) gp3 is HDD-based

✅ **Answer:** A

---

### 9.

Which EBS feature allows you to create a **point-in-time backup of a volume**?

A) Replication  
B) Snapshot  
C) Archive  
D) Checkpoint

✅ **Answer:** B

---

### 10.

Where are EBS snapshots stored?

A) Amazon EC2  
B) Amazon S3  
C) Amazon EFS  
D) AWS Backup Vault

✅ **Answer:** B  
Snapshots are stored in **Amazon S3**.

---

### 11.

What is the primary benefit of EBS snapshots?

A) Lower storage costs  
B) Backup and disaster recovery  
C) Increased network bandwidth  
D) Improved CPU performance

✅ **Answer:** B

---

### 12.

Which EBS feature allows volumes to be automatically encrypted?

A) EBS Encryption with AWS KMS  
B) IAM Policies  
C) Security Groups  
D) Network ACLs

✅ **Answer:** A  
Encryption uses **AWS Key Management Service**.

---

### 13.

Which statement about Amazon EBS availability is correct?

A) EBS volumes are automatically replicated across regions  
B) EBS volumes are replicated within an Availability Zone  
C) EBS volumes are global resources  
D) EBS volumes replicate across multiple accounts

✅ **Answer:** B

---

### 14.

Can an Amazon EBS volume be attached to multiple EC2 instances simultaneously?

A) Yes, always  
B) No, except when using Multi-Attach with specific volume types  
C) Only for gp3 volumes  
D) Only for HDD volumes

✅ **Answer:** B

---

### 15.

Which EBS feature allows **multiple EC2 instances to access the same volume simultaneously**?

A) Multi-Attach  
B) Snapshot Sharing  
C) Volume Replication  
D) Elastic Volumes

✅ **Answer:** A

---

### 16.

What is the purpose of **Elastic Volumes** in Amazon EBS?

A) Automatically replicate volumes  
B) Modify volume size, IOPS, or type without downtime  
C) Automatically backup volumes  
D) Encrypt data automatically

✅ **Answer:** B

---

### 17.

Which AWS service helps automate backup of EBS volumes?

A) AWS Backup  
B) AWS Config  
C) AWS Inspector  
D) AWS Artifact

✅ **Answer:** A

---

### 18.

What happens to an EBS volume when the EC2 instance it is attached to is terminated?

A) The volume is always deleted  
B) It depends on the **Delete on Termination** setting  
C) It is automatically archived  
D) It is moved to S3

✅ **Answer:** B

---

### 19.

Which AWS architecture scenario would benefit most from Amazon EBS?

A) Shared file system across multiple servers  
B) Persistent storage for a database running on EC2  
C) Static website hosting  
D) Object storage for media files

✅ **Answer:** B

---

### 20.

Which AWS storage service is **most similar to traditional hard drives attached to servers**?

A) Amazon S3  
B) Amazon EFS  
C) Amazon EBS  
D) Amazon Glacier

✅ **Answer:** C

---

# Key SAA-C03 Concepts to Remember

### EBS Volume Types

|Volume Type|Storage Type|Use Case|
|---|---|---|
|gp3|SSD|General purpose workloads|
|io2|SSD|High-performance databases|
|st1|HDD|Big data / throughput workloads|
|sc1|HDD|Cold storage / infrequent access|

---

### EBS Key Features

- Persistent block storage
    
- Snapshots for backup
    
- Encryption using KMS
    
- Elastic resizing with Elastic Volumes
    
- High durability within an AZ
    

---

### EBS vs Other AWS Storage

|Feature|EBS|EFS|S3|
|---|---|---|---|
|Type|Block|File|Object|
|Mountable|EC2 only|Multiple instances|API access|
|Protocol|Block device|NFS|HTTP|
|Use Case|Databases|Shared file systems|Static storage|

---

✅ **Important SAA-C03 Exam Tip**

If a question says:

- **"persistent block storage for EC2"**
    
- **"attach a disk to EC2 instance"**
    
- **"database storage with high IOPS"**
    

→ The answer is **Amazon EBS**.

---

If you'd like, I can also generate:

- **40 extremely tricky AWS storage scenario questions (EBS vs EFS vs S3 vs FSx)** — these appear very frequently in the SAA-C03 exam.
    
- A **complete AWS storage decision tree used by Solutions Architects** that makes exam questions much easier.