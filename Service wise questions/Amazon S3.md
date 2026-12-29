
[Amazon S3](../Notes%20-%20by%20topic/Amazon%20S3.md)

Here are **20 AWS SAA-C03 level practice questions on Amazon S3**, with the **correct answer after each question**. These include **architecture, storage classes, security, durability, and real exam-style scenarios**.

---

# Amazon S3 — Practice Questions (SAA-C03)

---

### 1. What is the primary purpose of **Amazon S3**?

a) Block storage for EC2 instances  
b) Object storage for scalable data storage  
c) File storage for shared access  
d) Database storage

✅ **Answer:** b) Object storage for scalable data storage

---

### 2. What is the **maximum size of a single object** that can be stored in Amazon S3?

a) 500 GB  
b) 1 TB  
c) 5 TB  
d) Unlimited

✅ **Answer:** c) 5 TB

---

### 3. Which Amazon S3 storage class is designed for **frequently accessed data with low latency and high throughput**?

a) S3 Glacier Flexible Retrieval  
b) S3 Standard  
c) S3 One Zone-IA  
d) S3 Glacier Deep Archive

✅ **Answer:** b) S3 Standard

---

### 4. Which storage class is the **lowest-cost storage option in Amazon S3**?

a) S3 Standard  
b) S3 Glacier Flexible Retrieval  
c) S3 Intelligent-Tiering  
d) S3 Glacier Deep Archive

✅ **Answer:** d) S3 Glacier Deep Archive

---

### 5. What level of **data durability** does Amazon S3 provide?

a) 99.9%  
b) 99.99%  
c) 99.999999999% (11 nines)  
d) 100%

✅ **Answer:** c) 99.999999999% (11 nines)

---

### 6. Which Amazon S3 feature allows **automatic transition of objects between storage classes**?

a) Versioning  
b) Lifecycle policies  
c) Replication rules  
d) Access policies

✅ **Answer:** b) Lifecycle policies

---

### 7. A company wants to **automatically move objects to cheaper storage if they are not accessed for months**. Which feature should they use?

a) Replication rules  
b) Lifecycle policies  
c) Bucket policies  
d) Access logs

✅ **Answer:** b) Lifecycle policies

---

### 8. Which Amazon S3 storage class **automatically moves objects between access tiers based on usage patterns**?

a) S3 Intelligent-Tiering  
b) S3 Standard-IA  
c) S3 Glacier Flexible Retrieval  
d) S3 One Zone-IA

✅ **Answer:** a) S3 Intelligent-Tiering

---

### 9. Which feature protects Amazon S3 objects from **accidental deletion or overwriting**?

a) Encryption  
b) Versioning  
c) Replication  
d) Lifecycle policy

✅ **Answer:** b) Versioning

---

### 10. Which Amazon S3 feature allows **replication of objects to another AWS region automatically**?

a) S3 Transfer Acceleration  
b) Cross-Region Replication (CRR)  
c) S3 Lifecycle  
d) S3 Batch Operations

✅ **Answer:** b) Cross-Region Replication (CRR)

---

### 11. Which type of encryption is **managed entirely by AWS without user control of keys**?

a) SSE-S3  
b) SSE-KMS  
c) SSE-C  
d) Client-side encryption

✅ **Answer:** a) SSE-S3

---

### 12. Which encryption option allows users to **control encryption keys through AWS KMS**?

a) SSE-S3  
b) SSE-KMS  
c) SSE-C  
d) Client-side encryption

✅ **Answer:** b) SSE-KMS

---

### 13. A company wants to **serve static websites directly from Amazon S3**. Which S3 feature supports this?

a) S3 Static Website Hosting  
b) S3 Transfer Acceleration  
c) S3 Object Lock  
d) S3 Batch Operations

✅ **Answer:** a) S3 Static Website Hosting

---

### 14. What is the **maximum number of buckets** that can be created by default in an AWS account?

a) 50  
b) 100  
c) 500  
d) Unlimited

✅ **Answer:** b) 100

---

### 15. Which feature allows **temporary access to private S3 objects without making them public**?

a) Bucket policy  
b) Presigned URLs  
c) IAM roles  
d) S3 Access Logs

✅ **Answer:** b) Presigned URLs

---

### 16. Which S3 storage class stores data in **only a single Availability Zone**?

a) S3 Standard  
b) S3 Standard-IA  
c) S3 One Zone-IA  
d) S3 Glacier Deep Archive

✅ **Answer:** c) S3 One Zone-IA

---

### 17. A company wants to **minimize latency when uploading files from geographically distant clients**. Which S3 feature should they use?

a) S3 Replication  
b) S3 Transfer Acceleration  
c) S3 Lifecycle  
d) S3 Batch Operations

✅ **Answer:** b) S3 Transfer Acceleration

---

### 18. Which Amazon S3 feature helps enforce **WORM (Write Once Read Many)** compliance?

a) Versioning  
b) Object Lock  
c) Lifecycle policy  
d) Replication

✅ **Answer:** b) Object Lock

---

### 19. A company wants to **monitor access requests to an S3 bucket for auditing purposes**. Which feature should they enable?

a) S3 Access Logs  
b) AWS X-Ray  
c) AWS Inspector  
d) AWS Trusted Advisor

✅ **Answer:** a) S3 Access Logs

---

### 20. Which architecture allows **private access to S3 from a VPC without using the internet**?

a) Internet Gateway  
b) NAT Gateway  
c) VPC Endpoint (Gateway Endpoint for S3)  
d) Elastic IP

✅ **Answer:** c) VPC Endpoint (Gateway Endpoint for S3)

---

✅ Since **Amazon S3 is one of the most tested services in SAA-C03**, the exam often focuses on:

- **Storage classes (Standard vs IA vs Glacier)**
    
- **Durability vs availability**
    
- **Lifecycle policies**
    
- **Encryption (SSE-S3 vs SSE-KMS vs SSE-C)**
    
- **Replication (CRR vs SRR)**
    
- **Security (bucket policies, IAM, presigned URLs)**
    
- **Versioning & Object Lock**
    
- **VPC endpoints**
    
- **Static website hosting**
    

---

If you want, I can also generate a **very important SAA-C03 cheat sheet for Amazon S3** including:

- **All S3 storage classes comparison (exam favorite)**
    
- **All encryption types**
    
- **All replication types**
    
- **Common exam traps**
    

It will make **S3 questions almost guaranteed points in the exam.**