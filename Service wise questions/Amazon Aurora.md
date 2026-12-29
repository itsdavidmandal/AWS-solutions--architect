
[Aurora](../Notes%20-%20by%20topic/Aurora.md)

[Amazon Aurora](../Notes%20-%20by%20topic/Amazon%20Aurora.md)

Here are **20 AWS SAA-C03–level practice questions about Amazon Aurora**.  
These questions cover **architecture, scaling, high availability, storage design, and Aurora-specific features**, which are very commonly tested in the AWS Solutions Architect Associate exam.

---

# Amazon Aurora – 20 Practice Questions (SAA-C03)

---

### 1. What is the primary purpose of Amazon Aurora?

a) NoSQL key-value database  
b) Fully managed relational database compatible with MySQL and PostgreSQL  
c) DNS routing system  
d) Object storage service

**Correct Answer:**  
**b) Fully managed relational database compatible with MySQL and PostgreSQL**

---

### 2. Amazon Aurora is part of which AWS database service family?

a) Amazon DynamoDB  
b) Amazon Redshift  
c) Amazon Relational Database Service  
d) Amazon Neptune

**Correct Answer:**  
**c) Amazon Relational Database Service**

---

### 3. How many copies of data does Aurora automatically store across Availability Zones?

a) 2 copies across 2 AZs  
b) 3 copies across 2 AZs  
c) 6 copies across 3 AZs  
d) 12 copies across 6 AZs

**Correct Answer:**  
**c) 6 copies across 3 AZs**

---

### 4. Which feature allows Aurora to automatically increase storage capacity?

a) Automatic storage scaling  
b) Snapshot scaling  
c) DNS scaling  
d) Route scaling

**Correct Answer:**  
**a) Automatic storage scaling**

---

### 5. What is the maximum storage size supported by Amazon Aurora?

a) 32 TB  
b) 64 TB  
c) 128 TB  
d) 256 TB

**Correct Answer:**  
**c) 128 TB**

---

### 6. Which Aurora feature improves read scalability?

a) Read replicas  
b) DNS replication  
c) Snapshot replication  
d) Route replication

**Correct Answer:**  
**a) Read replicas**

---

### 7. How many Aurora read replicas can be created for a cluster?

a) 5  
b) 10  
c) 15  
d) 20

**Correct Answer:**  
**c) 15**

---

### 8. Which feature enables automatic failover in an Aurora cluster?

a) Multi-AZ architecture  
b) DNS replication  
c) Snapshot recovery  
d) Route failover

**Correct Answer:**  
**a) Multi-AZ architecture**

---

### 9. Which Aurora endpoint is used for read operations?

a) Reader endpoint  
b) Cluster endpoint  
c) DNS endpoint  
d) Route endpoint

**Correct Answer:**  
**a) Reader endpoint**

---

### 10. Which Aurora endpoint is used for write operations?

a) Reader endpoint  
b) Cluster endpoint  
c) Route endpoint  
d) DNS endpoint

**Correct Answer:**  
**b) Cluster endpoint**

---

### 11. Which AWS service manages encryption keys used for Aurora data encryption?

a) AWS Key Management Service  
b) AWS Shield  
c) AWS Config  
d) AWS Backup

**Correct Answer:**  
**a) AWS Key Management Service**

---

### 12. Which AWS service monitors Aurora metrics such as CPU usage and connections?

a) Amazon CloudWatch  
b) AWS Backup  
c) AWS Inspector  
d) AWS Config

**Correct Answer:**  
**a) Amazon CloudWatch**

---

### 13. Which Aurora feature allows running the database without provisioning instances?

a) Aurora Serverless  
b) Aurora Snapshot  
c) Aurora DNS  
d) Aurora Storage

**Correct Answer:**  
**a) Aurora Serverless**

---

### 14. Which AWS service can trigger events when Aurora database events occur?

a) Amazon Simple Notification Service  
b) Amazon Route 53  
c) AWS Backup  
d) AWS Config

**Correct Answer:**  
**a) Amazon Simple Notification Service**

---

### 15. Which storage architecture is used by Amazon Aurora?

a) Shared distributed storage across multiple AZs  
b) Local storage only  
c) Snapshot-based storage  
d) DNS-based storage

**Correct Answer:**  
**a) Shared distributed storage across multiple AZs**

---

### 16. Which architecture commonly includes Amazon Aurora?

a) ELB → EC2 → Aurora  
b) Route 53 → DNS → WAF  
c) DynamoDB → CloudFront → Shield  
d) EFS → ECS → NAT Gateway

**Correct Answer:**  
**a) ELB → EC2 → Aurora**

---

### 17. Which scenario best demonstrates a use case for Amazon Aurora?

a) High-performance relational database workloads  
b) NoSQL key-value workloads  
c) DNS routing services  
d) Static website hosting

**Correct Answer:**  
**a) High-performance relational database workloads**

---

### 18. Which Aurora feature supports global disaster recovery?

a) Aurora Global Database  
b) DNS replication  
c) Snapshot routing  
d) Route replication

**Correct Answer:**  
**a) Aurora Global Database**

---

### 19. Which deployment model best describes Amazon Aurora?

a) Managed relational database with distributed storage  
b) Distributed NoSQL key-value store  
c) Serverless analytics engine  
d) DNS routing platform

**Correct Answer:**  
**a) Managed relational database with distributed storage**

---

### 20. Which statement best describes Amazon Aurora?

a) A high-performance, fully managed relational database compatible with MySQL and PostgreSQL  
b) A distributed relational database without replication  
c) A serverless analytics engine  
d) A DNS routing service

**Correct Answer:**  
**a) A high-performance, fully managed relational database compatible with MySQL and PostgreSQL**

---

✅ **Important SAA-C03 Exam Insight**

Database services are frequently compared:

|Service|Best Use|
|---|---|
|**Amazon Aurora**|High-performance relational database|
|**Amazon RDS**|Managed relational databases|
|**Amazon DynamoDB**|NoSQL key-value database|
|**Amazon Redshift**|Data warehouse analytics|

---

If you want, I can also generate **something extremely useful for your SAA-C03 preparation**:

- **The AWS Database Decision Tree (Aurora vs RDS vs DynamoDB vs Redshift vs Neptune)**
    
- **60 tricky database scenario questions similar to the real exam**
    
- **A visual AWS database architecture cheat sheet (very useful for exam revision)**.