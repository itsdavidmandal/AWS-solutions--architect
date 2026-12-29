
[Amazon Elastic File System (Amazon EFS)](../Notes%20-%20by%20topic/Amazon%20Elastic%20File%20System%20(Amazon%20EFS).md)

Here are **20 AWS SAA-C03 level questions** focused on **Amazon Elastic File System**.  
These questions cover **architecture, performance modes, storage classes, networking, and best practices** relevant to the exam.

---

# Amazon Elastic File System (Amazon EFS) — 20 Exam-Level Questions

### 1.

What type of storage service is Amazon EFS?

A) Object storage  
B) Block storage  
C) Fully managed NFS file storage  
D) Archive storage

✅ **Answer:** C  
**Explanation:** Amazon EFS is a **fully managed, scalable file storage service** that supports the **NFS protocol**.

---

### 2.

Which protocol does Amazon EFS use to allow multiple EC2 instances to access the same file system?

A) SMB  
B) FTP  
C) NFS  
D) HTTP

✅ **Answer:** C

---

### 3.

Which type of workloads is Amazon EFS best suited for?

A) Relational databases  
B) Shared file storage across multiple compute instances  
C) Static website hosting  
D) Data warehouse analytics

✅ **Answer:** B

---

### 4.

Which AWS compute service commonly mounts Amazon EFS file systems?

A) AWS Lambda  
B) Amazon EC2  
C) Amazon S3  
D) Amazon Redshift

✅ **Answer:** B  
**Explanation:** EFS is typically mounted by **Amazon EC2** instances.

---

### 5.

Which EFS feature allows the file system to automatically scale storage capacity as files are added?

A) Auto Scaling Groups  
B) Elastic storage scaling  
C) Dynamic provisioning  
D) Storage replication

✅ **Answer:** B

---

### 6.

Which performance mode is optimized for latency-sensitive workloads such as web serving?

A) Max I/O  
B) General Purpose  
C) Provisioned Throughput  
D) Standard

✅ **Answer:** B

---

### 7.

Which performance mode is designed for **high levels of parallelism and throughput**?

A) General Purpose  
B) Max I/O  
C) Provisioned Mode  
D) Burst Mode

✅ **Answer:** B

---

### 8.

Which EFS throughput mode automatically adjusts throughput based on the amount of stored data?

A) Provisioned Throughput  
B) Elastic Throughput  
C) Bursting Throughput  
D) Static Throughput

✅ **Answer:** C

---

### 9.

Which AWS storage service is **block storage**, unlike Amazon EFS?

A) Amazon S3  
B) Amazon EBS  
C) Amazon Glacier  
D) AWS Storage Gateway

✅ **Answer:** B  
**Explanation:** **Amazon Elastic Block Store** provides block storage for EC2.

---

### 10.

Which EFS storage class provides **lower-cost storage for infrequently accessed files**?

A) EFS Standard  
B) EFS Archive  
C) EFS Infrequent Access (IA)  
D) EFS Cold Storage

✅ **Answer:** C

---

### 11.

Which feature automatically moves files between EFS storage classes based on access patterns?

A) Lifecycle Management  
B) Auto Tiering  
C) Storage Optimization  
D) Data Lifecycle Engine

✅ **Answer:** A

---

### 12.

Which network component must allow traffic for EC2 instances to mount an EFS file system?

A) Security Groups  
B) Route Tables  
C) Internet Gateway  
D) NAT Gateway

✅ **Answer:** A  
**Explanation:** Security groups must allow **NFS traffic on port 2049**.

---

### 13.

In which AWS infrastructure component does EFS create mount targets?

A) Availability Zones  
B) Regions  
C) Edge locations  
D) Local Zones

✅ **Answer:** A

---

### 14.

What is the main advantage of Amazon EFS compared to Amazon EBS?

A) Lower cost  
B) Shared file system accessible by multiple instances  
C) Faster disk speeds  
D) No networking required

✅ **Answer:** B

---

### 15.

Which AWS compute service can also mount Amazon EFS for serverless workloads?

A) AWS Lambda  
B) AWS Batch  
C) Amazon S3  
D) Amazon Redshift

✅ **Answer:** A

---

### 16.

Which EFS feature improves performance by caching metadata locally?

A) EFS Mount Helper  
B) EFS Access Points  
C) EFS Lifecycle Policy  
D) EFS Performance Mode

✅ **Answer:** A

---

### 17.

What type of availability architecture does Amazon EFS provide?

A) Single-AZ storage  
B) Multi-AZ distributed storage  
C) Region-wide storage replication  
D) Edge-based storage

✅ **Answer:** B

---

### 18.

Which feature allows applications to access EFS using different permissions and root directories?

A) EFS Access Points  
B) IAM Roles  
C) Storage Classes  
D) Mount Targets

✅ **Answer:** A

---

### 19.

Which AWS service can be used to **transfer on-premises file data into Amazon EFS**?

A) AWS DataSync  
B) AWS Snowball  
C) AWS Storage Gateway  
D) AWS Backup

✅ **Answer:** A  
**Explanation:** **AWS DataSync** is commonly used to migrate data into EFS.

---

### 20.

Which statement correctly describes Amazon EFS scalability?

A) Storage must be manually provisioned  
B) Storage scales automatically without limits  
C) Storage is limited to 16 TB  
D) Storage requires volume resizing

✅ **Answer:** B

---

# Key SAA-C03 Concepts to Remember

### Storage Comparison

|Feature|EFS|EBS|S3|
|---|---|---|---|
|Type|File|Block|Object|
|Protocol|NFS|Attached block|HTTP|
|Multi-instance access|Yes|No|Yes|
|Scaling|Automatic|Manual|Automatic|

---

### EFS Core Features

- Fully managed **NFS file system**
    
- **Multi-AZ high availability**
    
- **Elastic scaling**
    
- Lifecycle policies for **cost optimization**
    
- Supports **EC2, Lambda, and container workloads**
    

---

### Common Use Cases

- Shared application data
    
- Content management systems
    
- Web serving
    
- Machine learning workloads
    
- Container storage for Kubernetes
    

---

✅ **Important SAA-C03 Exam Tip**

If a question says:

- **"shared file system across multiple EC2 instances"**
    
- **"POSIX-compatible storage"**
    
- **"NFS file system on AWS"**
    

→ The answer is **Amazon EFS**.

---

If you want, I can also give you:

- **25 very tricky exam-level questions comparing EFS vs EBS vs S3 vs FSx** (this appears a lot in SAA-C03).
    
- A **complete AWS storage decision tree used by solutions architects** (very helpful for exam scenarios).