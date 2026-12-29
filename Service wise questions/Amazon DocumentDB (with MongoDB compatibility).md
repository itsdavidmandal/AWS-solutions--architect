
[Amazon DocumentDB (with MongoDB compatibility)](../Notes%20-%20by%20topic/Amazon%20DocumentDB%20(with%20MongoDB%20compatibility).md)

Here are **20 AWS SAA-C03 level questions** focused on **Amazon DocumentDB**.  
These questions cover **document databases, MongoDB compatibility, architecture, scaling, and integrations** relevant to the **AWS Certified Solutions Architect – Associate (SAA-C03)** exam.

---

# Amazon DocumentDB (with MongoDB compatibility) — 20 Exam-Level Questions

### 1.

What is the primary purpose of Amazon DocumentDB?

A) Provide relational database services  
B) Provide a MongoDB-compatible document database  
C) Store large binary objects  
D) Provide graph database functionality

✅ **Answer:** B  
**Explanation:** Amazon DocumentDB is a **fully managed document database compatible with MongoDB APIs**.

---

### 2.

What type of database model does Amazon DocumentDB use?

A) Relational model  
B) Graph model  
C) Document database model  
D) Column-family model

✅ **Answer:** C

---

### 3.

Which query format is used to retrieve data from Amazon DocumentDB?

A) SQL queries  
B) MongoDB queries  
C) Cassandra queries  
D) Graph queries

✅ **Answer:** B

---

### 4.

Which AWS database service is fully compatible with **MySQL and PostgreSQL**, unlike DocumentDB?

A) Amazon Aurora  
B) Amazon DynamoDB  
C) Amazon Neptune  
D) Amazon Keyspaces

✅ **Answer:** A  
Relational workloads are handled by **Amazon Aurora**.

---

### 5.

Which AWS storage architecture does Amazon DocumentDB use?

A) Local instance storage  
B) Shared distributed storage across multiple AZs  
C) S3-based storage  
D) EBS-attached storage

✅ **Answer:** B

---

### 6.

Which AWS feature ensures **high availability for Amazon DocumentDB clusters**?

A) Multi-AZ storage replication  
B) Route tables  
C) Elastic IP  
D) IAM roles

✅ **Answer:** A

---

### 7.

Which AWS service is commonly used to migrate MongoDB databases to Amazon DocumentDB?

A) AWS Database Migration Service  
B) AWS DataSync  
C) AWS Snowball  
D) AWS Glue

✅ **Answer:** A  
Database migrations are performed using **AWS Database Migration Service**.

---

### 8.

Which AWS service can monitor performance metrics of Amazon DocumentDB?

A) Amazon CloudWatch  
B) AWS Artifact  
C) AWS Config  
D) AWS Systems Manager

✅ **Answer:** A

---

### 9.

What is the maximum storage capacity supported by an Amazon DocumentDB cluster?

A) 16 TB  
B) 64 TB  
C) 128 TB  
D) 256 TB

✅ **Answer:** C

---

### 10.

Which Amazon DocumentDB component manages client connections and coordinates queries?

A) Primary instance  
B) Replica instance  
C) Cluster endpoint  
D) Query engine

✅ **Answer:** C

---

### 11.

Which Amazon DocumentDB feature improves read performance by distributing read queries?

A) Read replicas  
B) Query caching  
C) Cluster scaling  
D) Data replication

✅ **Answer:** A

---

### 12.

Which AWS service is responsible for encrypting Amazon DocumentDB data at rest?

A) AWS KMS  
B) AWS IAM  
C) AWS Config  
D) AWS CloudTrail

✅ **Answer:** A  
Encryption is handled using **AWS Key Management Service**.

---

### 13.

Which AWS architecture scenario is best suited for Amazon DocumentDB?

A) Applications requiring flexible JSON document storage  
B) High-frequency financial transactions  
C) Data warehousing queries  
D) DNS record storage

✅ **Answer:** A

---

### 14.

Which Amazon DocumentDB feature allows scaling read workloads without affecting the primary instance?

A) Read replicas  
B) Query replication  
C) Storage scaling  
D) Snapshot replication

✅ **Answer:** A

---

### 15.

Which AWS service provides backup functionality for Amazon DocumentDB?

A) Automated snapshots  
B) AWS Backup  
C) Amazon S3 replication  
D) EBS snapshots

✅ **Answer:** A

---

### 16.

Which Amazon DocumentDB component stores the actual data?

A) Distributed storage layer  
B) Compute nodes  
C) Cluster endpoint  
D) Query engine

✅ **Answer:** A

---

### 17.

Which AWS database service supports graph queries using Gremlin and SPARQL instead of JSON documents?

A) Amazon Neptune  
B) Amazon DynamoDB  
C) Amazon Aurora  
D) Amazon Redshift

✅ **Answer:** A  
Graph workloads are handled by **Amazon Neptune**.

---

### 18.

Which Amazon DocumentDB feature allows point-in-time recovery?

A) Continuous backups  
B) Snapshot replication  
C) Data partitioning  
D) Elastic scaling

✅ **Answer:** A

---

### 19.

Which AWS networking feature allows secure access to Amazon DocumentDB clusters?

A) Amazon VPC  
B) Amazon Route 53  
C) AWS Global Accelerator  
D) AWS DataSync

✅ **Answer:** A

---

### 20.

Which statement best describes Amazon DocumentDB?

A) A fully managed MongoDB-compatible document database service designed for scalable applications  
B) A relational database service  
C) A graph database service  
D) A data warehouse service

✅ **Answer:** A

---

# Key SAA-C03 Concepts to Remember

### DocumentDB Architecture

|Component|Role|
|---|---|
|Cluster endpoint|Handles database connections|
|Primary instance|Handles write operations|
|Read replicas|Scale read queries|
|Distributed storage|Shared storage across AZs|

---

### DocumentDB Key Features

- MongoDB-compatible APIs
    
- Automatic scaling of storage
    
- High availability across multiple AZs
    
- Automated backups and snapshots
    
- Read replicas for scaling queries
    

---

### DocumentDB vs Other AWS Databases

|Service|Type|Use Case|
|---|---|---|
|Amazon DocumentDB|Document database|JSON / MongoDB workloads|
|Amazon DynamoDB|Key-value / document|Serverless NoSQL|
|Amazon Aurora|Relational database|OLTP applications|
|Amazon Neptune|Graph database|Relationship queries|

---

✅ **Important SAA-C03 Exam Tip**

If a question says:

- **“MongoDB compatible database”**
    
- **“JSON document storage”**
    
- **“fully managed MongoDB on AWS”**
    

→ The answer is **Amazon DocumentDB**.

---

If you'd like, I can also generate:

- **50 very tricky AWS database exam questions** (DocumentDB vs DynamoDB vs Aurora vs Keyspaces vs Neptune).
    
- A **visual AWS database selection decision tree** used by Solutions Architects — extremely helpful for **SAA-C03 exam scenarios**.