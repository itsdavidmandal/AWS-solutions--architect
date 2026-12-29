[Amazon RDS](../Notes%20-%20by%20topic/Amazon%20RDS.md)

Here are **20 AWS SAA-C03–level practice questions about Amazon RDS**.  
These questions cover **database architecture, availability, scaling, backups, and security**, which are heavily tested in the AWS Solutions Architect Associate exam.

---

# Amazon RDS – 20 Practice Questions (SAA-C03)

---

### 1. What is the primary purpose of Amazon RDS?

a) Hosting container clusters  
b) Providing managed relational database services  
c) Running distributed analytics workloads  
d) Managing DNS routing

**Correct Answer:**  
**b) Providing managed relational database services**

---

### 2. Which database engines are supported by Amazon RDS?

a) MySQL  
b) PostgreSQL  
c) Oracle  
d) All of the above

**Correct Answer:**  
**d) All of the above**

---

### 3. Which RDS feature provides automatic failover to a standby database instance?

a) Read replicas  
b) Multi-AZ deployment  
c) Snapshot backups  
d) Auto Scaling

**Correct Answer:**  
**b) Multi-AZ deployment**

---

### 4. What is the primary purpose of **RDS Read Replicas**?

a) Improve database write performance  
b) Improve read scalability  
c) Manage DNS routing  
d) Provide backup storage

**Correct Answer:**  
**b) Improve read scalability**

---

### 5. Which AWS service manages encryption keys for Amazon RDS?

a) AWS Key Management Service (KMS)  
b) AWS Shield  
c) AWS Config  
d) AWS Backup

**Correct Answer:**  
**a) AWS Key Management Service (KMS)**

---

### 6. Which storage type offers the highest performance for RDS workloads?

a) General Purpose SSD  
b) Provisioned IOPS SSD  
c) Magnetic storage  
d) Glacier storage

**Correct Answer:**  
**b) Provisioned IOPS SSD**

---

### 7. What is the maximum backup retention period for automated RDS backups?

a) 7 days  
b) 14 days  
c) 35 days  
d) 90 days

**Correct Answer:**  
**c) 35 days**

---

### 8. Which AWS service allows database backups to be stored automatically?

a) Amazon S3  
b) Amazon EFS  
c) Amazon Route 53  
d) AWS Shield

**Correct Answer:**  
**a) Amazon S3**

---

### 9. Which feature enables point-in-time recovery for Amazon RDS?

a) Automated backups  
b) Snapshots  
c) Multi-AZ replication  
d) Read replicas

**Correct Answer:**  
**a) Automated backups**

---

### 10. Which RDS deployment improves availability by synchronously replicating data to a standby instance?

a) Multi-AZ deployment  
b) Read replica  
c) Snapshot backup  
d) Auto scaling

**Correct Answer:**  
**a) Multi-AZ deployment**

---

### 11. Which service helps monitor RDS performance metrics?

a) Amazon CloudWatch  
b) AWS Backup  
c) AWS Config  
d) AWS Inspector

**Correct Answer:**  
**a) Amazon CloudWatch**

---

### 12. Which RDS feature automatically increases storage capacity when needed?

a) Storage Auto Scaling  
b) Snapshot replication  
c) DNS scaling  
d) Load balancing

**Correct Answer:**  
**a) Storage Auto Scaling**

---

### 13. Which networking feature isolates RDS instances within a private network?

a) Amazon VPC  
b) Amazon Route 53  
c) AWS Backup  
d) AWS Shield

**Correct Answer:**  
**a) Amazon VPC**

---

### 14. Which RDS security feature controls database access at the network level?

a) Security groups  
b) IAM roles  
c) DNS policies  
d) Route tables

**Correct Answer:**  
**a) Security groups**

---

### 15. Which service can provide identity-based authentication for RDS databases?

a) AWS IAM database authentication  
b) AWS Backup authentication  
c) AWS Shield authentication  
d) Route 53 authentication

**Correct Answer:**  
**a) AWS IAM database authentication**

---

### 16. Which database engine is designed specifically for AWS and provides improved performance compared to standard MySQL?

a) Amazon Aurora  
b) Amazon DynamoDB  
c) Amazon Redshift  
d) Amazon Neptune

**Correct Answer:**  
**a) Amazon Aurora**

---

### 17. Which architecture commonly includes Amazon RDS?

a) Web application → RDS database backend  
b) EC2 → Route 53 → WAF  
c) DynamoDB → CloudFront → Shield  
d) EFS → ECS → NAT Gateway

**Correct Answer:**  
**a) Web application → RDS database backend**

---

### 18. A company wants to offload read traffic from its primary database instance. Which feature should they use?

a) Read replicas  
b) Multi-AZ deployment  
c) Snapshots  
d) Storage Auto Scaling

**Correct Answer:**  
**a) Read replicas**

---

### 19. Which RDS feature allows manual backups that persist even after the database instance is deleted?

a) Snapshots  
b) Automated backups  
c) Read replicas  
d) Multi-AZ replication

**Correct Answer:**  
**a) Snapshots**

---

### 20. Which statement best describes Amazon RDS?

a) A fully managed relational database service supporting multiple database engines  
b) A distributed NoSQL database system  
c) A serverless analytics engine  
d) A DNS routing platform

**Correct Answer:**  
**a) A fully managed relational database service supporting multiple database engines**

---

✅ **Important SAA-C03 Exam Insight**

Database services are commonly compared in exam questions:

|Service|Best Use|
|---|---|
|**Amazon RDS**|Managed relational databases|
|**Amazon Aurora**|High-performance relational database|
|**Amazon DynamoDB**|NoSQL database|
|**Amazon Redshift**|Data warehouse analytics|

---

If you'd like, I can also give you something **extremely useful for the SAA-C03 exam**:

- **The AWS Database Decision Tree (RDS vs Aurora vs DynamoDB vs Redshift vs Neptune)**
    
- **40 tricky exam scenario questions about AWS databases**
    
- **A visual architecture guide for AWS database services**.
- 