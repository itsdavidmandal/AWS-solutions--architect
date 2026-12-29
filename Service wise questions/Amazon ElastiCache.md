
[Elasticache](../Notes%20-%20by%20topic/Elasticache.md)

[Amazon ElastiCache](../Notes%20-%20by%20topic/Amazon%20ElastiCache.md)

Here are **20 AWS SAA-C03–level questions on Amazon ElastiCache**, covering **in-memory caching, architecture, performance optimization, security, and integrations**.

---

# Amazon ElastiCache – SAA-C03 Practice Questions

---

### 1. What is the primary purpose of Amazon ElastiCache?

A) Running relational databases  
B) Providing in-memory caching to improve application performance  
C) Hosting web applications  
D) Managing DNS routing

✅ **Correct Answer:** B  
**Explanation:** Amazon ElastiCache is an **in-memory data store and cache** used to reduce database load and improve application performance.

---

### 2. Which caching engines are supported by Amazon ElastiCache?

A) Redis  
B) Memcached  
C) Both A and B  
D) Cassandra

✅ **Correct Answer:** C

---

### 3. Which ElastiCache engine supports **data persistence and replication**?

A) Redis  
B) Memcached  
C) Both Redis and Memcached  
D) DynamoDB

✅ **Correct Answer:** A

---

### 4. Which ElastiCache engine supports **multi-threaded architecture and horizontal scaling** without replication?

A) Redis  
B) Memcached  
C) DynamoDB  
D) MongoDB

✅ **Correct Answer:** B

---

### 5. What is the main advantage of using ElastiCache in an application architecture?

A) Increased database latency  
B) Reduced database load and faster response times  
C) Automatic schema migration  
D) Built-in analytics

✅ **Correct Answer:** B

---

### 6. Which AWS service records API calls related to ElastiCache operations?

A) AWS CloudTrail  
B) Amazon CloudWatch  
C) AWS Config  
D) Amazon Athena

✅ **Correct Answer:** A

---

### 7. Which AWS service monitors performance metrics such as CPU usage and cache hits in ElastiCache?

A) Amazon CloudWatch  
B) AWS Glue  
C) Amazon Athena  
D) AWS Batch

✅ **Correct Answer:** A

---

### 8. Which ElastiCache feature allows Redis clusters to automatically replicate data across multiple nodes?

A) Redis Replication Groups  
B) Cache Clustering  
C) Distributed Cache Pools  
D) Multi-Cache Mode

✅ **Correct Answer:** A

---

### 9. Which ElastiCache feature provides **automatic failover** for Redis clusters?

A) Multi-AZ with Auto Failover  
B) Auto Scaling  
C) Backup Replication  
D) Lifecycle Policies

✅ **Correct Answer:** A

---

### 10. Which AWS security feature restricts network access to ElastiCache clusters?

A) Security Groups  
B) Route Tables  
C) IAM Roles  
D) DNS Policies

✅ **Correct Answer:** A

---

### 11. Which ElastiCache feature automatically distributes data across multiple Redis nodes?

A) Redis Cluster Mode  
B) Redis Replication  
C) Redis Snapshot  
D) Redis Sharding

✅ **Correct Answer:** A

---

### 12. Which feature allows automatic backups of Redis data in ElastiCache?

A) Snapshots  
B) Lifecycle Policies  
C) Data Replication  
D) Auto Backup

✅ **Correct Answer:** A

---

### 13. Which AWS service can store frequently accessed session data for web applications?

A) Amazon ElastiCache  
B) Amazon S3  
C) Amazon Redshift  
D) Amazon Aurora

✅ **Correct Answer:** A

---

### 14. Which ElastiCache feature allows scaling Redis clusters horizontally?

A) Sharding using Cluster Mode  
B) Vertical Scaling  
C) Multi-AZ Replication  
D) Load Balancing

✅ **Correct Answer:** A

---

### 15. Which AWS service can use ElastiCache to reduce database query load?

A) Amazon RDS  
B) Amazon DynamoDB  
C) Both A and B  
D) AWS Glue

✅ **Correct Answer:** C

---

### 16. Which ElastiCache engine supports **pub/sub messaging capabilities**?

A) Redis  
B) Memcached  
C) DynamoDB  
D) Aurora

✅ **Correct Answer:** A

---

### 17. Which architecture best demonstrates a caching strategy using ElastiCache?

A) Client → Application → ElastiCache → Database  
B) Client → EC2 → Route 53  
C) Client → Lambda → S3  
D) Client → DynamoDB → API Gateway

✅ **Correct Answer:** A

---

### 18. Which scenario best fits using Amazon ElastiCache?

A) Caching frequently accessed product catalog data  
B) Storing large archival backups  
C) Hosting relational databases  
D) Running container workloads

✅ **Correct Answer:** A

---

### 19. Which AWS service provides encryption for ElastiCache data at rest?

A) AWS KMS  
B) AWS Shield  
C) AWS Firewall Manager  
D) AWS Config

✅ **Correct Answer:** A

---

### 20. Which architecture best represents a highly scalable caching layer using ElastiCache?

A) Client → CloudFront → Application → ElastiCache → Database  
B) Client → EC2 → DynamoDB  
C) Client → S3 → Athena  
D) Client → Lambda → Route 53

✅ **Correct Answer:** A

---

✅ These questions cover **important ElastiCache topics for SAA-C03**, including:

- Redis vs Memcached
    
- In-memory caching architecture
    
- Redis replication and clustering
    
- Multi-AZ failover
    
- Security and encryption
    
- Application performance optimization
    

---

💡 **Very Important SAA-C03 Caching Comparison**

|Service|Purpose|
|---|---|
|**Amazon ElastiCache**|In-memory caching for applications|
|**DynamoDB DAX**|DynamoDB in-memory cache|
|**Amazon CloudFront**|CDN edge caching|
|**Amazon S3**|Object storage|

---

If you want, I can also generate:

- **60 extremely difficult AWS database + caching scenario questions (real SAA exam difficulty)**
    
- **A full AWS caching architecture cheat sheet**
    
- **The 25 most common ElastiCache traps in SAA-C03 exams.**