
[Amazon Aurora Serverless](../Notes%20-%20by%20topic/Amazon%20Aurora%20Serverless.md)

Here are **20 AWS SAA-C03–level questions on Amazon Aurora Serverless**, covering **serverless databases, scaling, architecture, integrations, and best practices**.

---

# Amazon Aurora Serverless – SAA-C03 Practice Questions

---

### 1. What is Amazon Aurora Serverless?

A) A NoSQL database service  
B) An on-demand, auto-scaling relational database for applications with unpredictable workloads  
C) A fully managed data warehouse  
D) A serverless analytics service

✅ **Correct Answer:** B  
**Explanation:** Amazon Aurora Serverless is an **on-demand relational database configuration** that automatically starts, stops, and scales capacity based on application needs.

---

### 2. Which database engines are supported by Amazon Aurora Serverless?

A) MySQL-compatible Aurora  
B) PostgreSQL-compatible Aurora  
C) Both A and B  
D) Oracle

✅ **Correct Answer:** C

---

### 3. What is the primary benefit of Amazon Aurora Serverless compared to provisioned Aurora?

A) Lower latency  
B) Automatic scaling of compute capacity  
C) Higher storage capacity  
D) Dedicated hardware

✅ **Correct Answer:** B

---

### 4. What unit is used to measure compute capacity in Aurora Serverless?

A) Database Units  
B) Aurora Capacity Units (ACUs)  
C) Compute Instances  
D) Database Partitions

✅ **Correct Answer:** B

---

### 5. Which Aurora Serverless feature automatically pauses the database during periods of inactivity?

A) Auto Pause  
B) Auto Sleep  
C) Auto Scaling Pause  
D) Idle Shutdown

✅ **Correct Answer:** A

---

### 6. Which AWS service records API calls related to Aurora Serverless operations?

A) AWS CloudTrail  
B) Amazon CloudWatch  
C) AWS Config  
D) Amazon Athena

✅ **Correct Answer:** A

---

### 7. Which AWS service monitors Aurora Serverless performance metrics?

A) Amazon CloudWatch  
B) AWS Glue  
C) Amazon Athena  
D) AWS Batch

✅ **Correct Answer:** A

---

### 8. Which AWS service provides encryption for Aurora Serverless data at rest?

A) AWS Key Management Service (KMS)  
B) AWS Shield  
C) AWS WAF  
D) AWS Firewall Manager

✅ **Correct Answer:** A

---

### 9. Which AWS feature ensures high availability for Aurora Serverless databases?

A) Multi-AZ architecture  
B) Auto Scaling  
C) Elastic replication  
D) Database clustering

✅ **Correct Answer:** A

---

### 10. Which AWS service allows running SQL queries against Aurora Serverless without managing database connections?

A) Data API  
B) AWS Lambda API  
C) Aurora Gateway  
D) RDS Query API

✅ **Correct Answer:** A

---

### 11. Which AWS service can trigger database queries to Aurora Serverless in a serverless architecture?

A) AWS Lambda  
B) Amazon Redshift  
C) AWS Glue  
D) AWS Batch

✅ **Correct Answer:** A

---

### 12. Which Aurora Serverless version provides faster scaling and better performance improvements?

A) Aurora Serverless v1  
B) Aurora Serverless v2  
C) Aurora Serverless Pro  
D) Aurora Serverless Advanced

✅ **Correct Answer:** B

---

### 13. Which AWS service commonly integrates with Aurora Serverless for serverless APIs?

A) Amazon API Gateway  
B) Amazon Athena  
C) AWS Glue  
D) Amazon EMR

✅ **Correct Answer:** A

---

### 14. Which architecture best represents a serverless application using Aurora Serverless?

A) Client → API Gateway → Lambda → Aurora Serverless  
B) Client → EC2 → DynamoDB  
C) Client → Route 53 → S3  
D) Client → Lambda → CloudFront

✅ **Correct Answer:** A

---

### 15. Which Aurora feature automatically replicates data across multiple Availability Zones?

A) Distributed Storage Architecture  
B) Data Clustering  
C) Storage Gateway  
D) Backup Replication

✅ **Correct Answer:** A

---

### 16. Which AWS feature allows automated backups of Aurora Serverless databases?

A) Automated Backups  
B) Lifecycle Policies  
C) Snapshot Replication  
D) Backup Scheduling

✅ **Correct Answer:** A

---

### 17. Which AWS service allows analyzing Aurora Serverless data for analytics workloads?

A) Amazon Redshift  
B) AWS Glue  
C) Amazon Athena  
D) All of the above

✅ **Correct Answer:** D

---

### 18. Which scenario best fits Amazon Aurora Serverless usage?

A) Applications with unpredictable or intermittent database workloads  
B) Real-time analytics data warehouse  
C) High-frequency financial trading systems  
D) DNS routing services

✅ **Correct Answer:** A

---

### 19. Which AWS service provides centralized authentication for Aurora Serverless databases?

A) AWS IAM Database Authentication  
B) AWS Shield  
C) AWS Firewall Manager  
D) AWS Config

✅ **Correct Answer:** A

---

### 20. Which architecture best represents a scalable Aurora Serverless deployment?

A) Client → CloudFront → API Gateway → Lambda → Aurora Serverless → Multi-AZ Storage  
B) Client → EC2 → Route 53  
C) Client → DynamoDB → Lambda  
D) Client → S3 → Athena

✅ **Correct Answer:** A

---

✅ These questions cover **important Aurora Serverless topics for SAA-C03**, including:

- Serverless relational databases
    
- Aurora Capacity Units (ACUs)
    
- Auto scaling and auto pause
    
- Data API and Lambda integration
    
- Multi-AZ distributed storage
    
- Automated backups and encryption
    

---

💡 **Very Important SAA-C03 Database Comparison**

|Service|Purpose|
|---|---|
|**Amazon Aurora Serverless**|On-demand auto-scaling relational database|
|**Amazon Aurora (Provisioned)**|High-performance relational database|
|**Amazon DynamoDB**|Fully managed NoSQL database|
|**Amazon RDS**|Managed relational database|

---

If you want, I can also generate:

- **60 extremely difficult AWS database scenario questions (real SAA exam difficulty)**
    
- **A full AWS database architecture cheat sheet**
    
- **The 30 most common database traps in the SAA-C03 exam.**