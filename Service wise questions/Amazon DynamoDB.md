
[Amazon DynamoDB](../Notes%20-%20by%20topic/Amazon%20DynamoDB.md)

Here are **20 AWS SAA-C03–level questions on Amazon DynamoDB**, covering **NoSQL architecture, scalability, performance, security, and integrations**.

---

# Amazon DynamoDB – SAA-C03 Practice Questions

---

### 1. What type of database is Amazon DynamoDB?

A) Relational database  
B) Graph database  
C) NoSQL key-value and document database  
D) Time-series database

✅ **Correct Answer:** C  
**Explanation:** Amazon DynamoDB is a **fully managed NoSQL database service** that provides **key-value and document data models** with high scalability and performance.

---

### 2. What is the primary key requirement for every DynamoDB table?

A) Table name  
B) Partition key  
C) Sort key  
D) Global secondary index

✅ **Correct Answer:** B

---

### 3. What is the purpose of a **sort key** in DynamoDB?

A) To encrypt table data  
B) To enable sorting and querying of items with the same partition key  
C) To distribute data across regions  
D) To create backups

✅ **Correct Answer:** B

---

### 4. Which DynamoDB feature automatically distributes data across multiple partitions?

A) Horizontal scaling  
B) Automatic partitioning  
C) Sharding configuration  
D) Instance clustering

✅ **Correct Answer:** B

---

### 5. Which DynamoDB capacity mode automatically scales throughput based on demand?

A) Provisioned Capacity  
B) On-Demand Capacity  
C) Elastic Capacity  
D) Dynamic Capacity

✅ **Correct Answer:** B

---

### 6. Which DynamoDB feature captures item-level changes in a table?

A) DynamoDB Streams  
B) DynamoDB Triggers  
C) DynamoDB Events  
D) DynamoDB Logging

✅ **Correct Answer:** A

---

### 7. Which AWS service commonly processes events from DynamoDB Streams?

A) AWS Lambda  
B) Amazon Redshift  
C) AWS Glue  
D) AWS Batch

✅ **Correct Answer:** A

---

### 8. Which DynamoDB feature allows querying attributes other than the primary key?

A) Global Secondary Index (GSI)  
B) Table Replication  
C) DynamoDB Streams  
D) Table Partitions

✅ **Correct Answer:** A

---

### 9. Which type of index allows different partition and sort keys compared to the base table?

A) Local Secondary Index (LSI)  
B) Global Secondary Index (GSI)  
C) Composite Index  
D) Replication Index

✅ **Correct Answer:** B

---

### 10. Which DynamoDB feature improves read performance by caching frequently accessed data?

A) DynamoDB Accelerator (DAX)  
B) DynamoDB Streams  
C) DynamoDB Global Tables  
D) DynamoDB Backup

✅ **Correct Answer:** A

---

### 11. Which DynamoDB feature provides multi-region active-active replication?

A) DynamoDB Global Tables  
B) DynamoDB Streams  
C) DynamoDB Clusters  
D) DynamoDB Replication Service

✅ **Correct Answer:** A

---

### 12. Which AWS service records API calls related to DynamoDB operations?

A) AWS CloudTrail  
B) Amazon CloudWatch  
C) AWS Config  
D) AWS Glue

✅ **Correct Answer:** A

---

### 13. Which AWS service monitors DynamoDB performance metrics such as read/write throughput?

A) Amazon CloudWatch  
B) Amazon Athena  
C) AWS Glue  
D) AWS Batch

✅ **Correct Answer:** A

---

### 14. Which DynamoDB feature provides automatic backups of tables?

A) Point-in-Time Recovery (PITR)  
B) Lifecycle Policies  
C) Table Snapshots  
D) Backup Gateway

✅ **Correct Answer:** A

---

### 15. Which encryption method protects data stored in DynamoDB?

A) AWS KMS encryption  
B) AWS Shield encryption  
C) IAM encryption  
D) VPC encryption

✅ **Correct Answer:** A

---

### 16. Which DynamoDB feature automatically deletes items after a specified time?

A) Time To Live (TTL)  
B) Lifecycle Rules  
C) Expiration Policy  
D) Cleanup Scheduler

✅ **Correct Answer:** A

---

### 17. A company wants to build a serverless application using DynamoDB and Lambda. Which architecture best fits?

A) API Gateway → Lambda → DynamoDB  
B) EC2 → RDS → S3  
C) CloudFront → S3 → Athena  
D) Route 53 → EC2 → DynamoDB

✅ **Correct Answer:** A

---

### 18. Which DynamoDB operation retrieves a single item using the primary key?

A) GetItem  
B) Query  
C) Scan  
D) FetchItem

✅ **Correct Answer:** A

---

### 19. Which DynamoDB operation reads multiple items using a partition key and optional sort key?

A) Scan  
B) Query  
C) GetItem  
D) BatchFetch

✅ **Correct Answer:** B

---

### 20. Which architecture best demonstrates a scalable DynamoDB-based application?

A) Client → API Gateway → Lambda → DynamoDB → Streams → Analytics  
B) Client → EC2 → Route 53  
C) Client → S3 → Athena  
D) Client → RDS → Lambda

✅ **Correct Answer:** A

---

✅ These questions cover **important DynamoDB topics for SAA-C03**, including:

- NoSQL database architecture
    
- Partition keys and sort keys
    
- Global and local secondary indexes
    
- DynamoDB Streams and Lambda integration
    
- Performance optimization with DAX
    
- Global Tables for multi-region replication
    
- Backup and encryption
    

---

💡 **Very Important SAA-C03 Database Comparison**

|Service|Purpose|
|---|---|
|**Amazon DynamoDB**|Fully managed NoSQL key-value database|
|**Amazon RDS**|Managed relational database|
|**Amazon Aurora**|High-performance relational database|
|**Amazon Redshift**|Data warehouse|

---

If you'd like, I can also generate:

- **40 extremely difficult DynamoDB scenario questions (real SAA exam difficulty)**
    
- **A DynamoDB architecture cheat sheet used in AWS interviews**
    
- **The 25 most common DynamoDB traps in the SAA-C03 exam.**