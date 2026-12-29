
[AWS Database Migration Service (AWS DMS)](../Notes%20-%20by%20topic/AWS%20Database%20Migration%20Service%20(AWS%20DMS).md)

Here are **20 AWS SAA-C03 level questions** focused on **AWS Database Migration Service**.  
These questions cover **database migration strategies, replication types, architecture components, and integrations** relevant for the **AWS SAA-C03 exam**.

---

# AWS Database Migration Service (AWS DMS) — 20 Exam-Level Questions

### 1.

What is the primary purpose of AWS Database Migration Service (DMS)?

A) Manage encryption keys  
B) Migrate databases to AWS with minimal downtime  
C) Monitor application logs  
D) Store large files

✅ **Answer:** B  
**Explanation:** AWS DMS helps migrate databases to AWS **quickly and securely with minimal downtime**.

---

### 2.

Which type of data replication does AWS DMS support?

A) Full load  
B) Change Data Capture (CDC)  
C) Full load + CDC  
D) Snapshot replication only

✅ **Answer:** C

---

### 3.

Which AWS service is often used alongside DMS to convert database schemas during migration?

A) AWS Schema Conversion Tool  
B) AWS DataSync  
C) AWS Glue  
D) AWS Batch

✅ **Answer:** A  
Schema conversion is performed using **AWS Schema Conversion Tool**.

---

### 4.

Which AWS service does DMS commonly migrate databases into?

A) Amazon RDS  
B) Amazon Aurora  
C) Amazon DynamoDB  
D) All of the above

✅ **Answer:** D

---

### 5.

Which DMS component performs the actual data migration process?

A) Replication instance  
B) Replication group  
C) Migration cluster  
D) Data processor

✅ **Answer:** A

---

### 6.

Which component defines the source and target databases in AWS DMS?

A) Endpoint  
B) Connection  
C) Route table  
D) Data pipeline

✅ **Answer:** A

---

### 7.

Which DMS component specifies how data should be migrated between endpoints?

A) Migration task  
B) Replication rule  
C) Data flow  
D) Migration session

✅ **Answer:** A

---

### 8.

Which AWS database service is commonly used as a **target database for cloud-native applications after migration**?

A) Amazon Aurora  
B) Amazon Redshift  
C) Amazon Neptune  
D) Amazon Kinesis

✅ **Answer:** A

---

### 9.

Which migration strategy does AWS DMS support?

A) Rehosting databases  
B) Continuous replication during migration  
C) Minimal downtime migration  
D) All of the above

✅ **Answer:** D

---

### 10.

Which AWS service is typically used to monitor AWS DMS performance metrics?

A) Amazon CloudWatch  
B) AWS Config  
C) AWS Artifact  
D) AWS Inspector

✅ **Answer:** A  
Monitoring is handled by **Amazon CloudWatch**.

---

### 11.

Which type of migration does DMS perform when existing data is copied first and then ongoing changes are replicated?

A) Snapshot migration  
B) Full load + CDC migration  
C) Batch migration  
D) Incremental migration

✅ **Answer:** B

---

### 12.

Which AWS service provides block-level server replication instead of database-level migration?

A) AWS Application Migration Service  
B) AWS DataSync  
C) AWS Snowball  
D) AWS Storage Gateway

✅ **Answer:** A  
Server-level migrations are handled by **AWS Application Migration Service**.

---

### 13.

Which DMS feature enables ongoing replication after the initial migration?

A) Change Data Capture (CDC)  
B) Snapshot replication  
C) Replication snapshots  
D) Incremental backup

✅ **Answer:** A

---

### 14.

Which AWS architecture scenario would require AWS DMS?

A) Migrating an on-premises Oracle database to Amazon RDS  
B) Deploying container workloads  
C) Encrypting data in S3  
D) Monitoring CPU usage

✅ **Answer:** A

---

### 15.

Which database types can AWS DMS migrate?

A) Relational databases  
B) NoSQL databases  
C) Data warehouses  
D) All of the above

✅ **Answer:** D

---

### 16.

Which AWS service can be used to migrate **large volumes of data offline** instead of using DMS?

A) AWS Snowball  
B) AWS Config  
C) AWS Batch  
D) AWS Systems Manager

✅ **Answer:** A

---

### 17.

Which DMS component stores connection details for databases?

A) Endpoint  
B) Replication instance  
C) Migration task  
D) Database connector

✅ **Answer:** A

---

### 18.

Which AWS service allows centralized tracking of migration progress across multiple tools including DMS?

A) AWS Migration Hub  
B) AWS Control Tower  
C) AWS Config  
D) AWS Artifact

✅ **Answer:** A

---

### 19.

Which DMS feature minimizes application downtime during database migration?

A) Continuous replication using CDC  
B) Snapshot replication  
C) Database cloning  
D) Static replication

✅ **Answer:** A

---

### 20.

Which statement best describes AWS Database Migration Service?

A) A managed service that migrates databases to AWS with minimal downtime and continuous replication support  
B) A service that encrypts AWS databases  
C) A service that monitors database performance  
D) A service that hosts relational databases

✅ **Answer:** A

---

# Key SAA-C03 Concepts to Remember

### AWS DMS Components

|Component|Purpose|
|---|---|
|Replication Instance|Performs migration|
|Endpoints|Source and target databases|
|Migration Task|Defines migration rules|

---

### Migration Workflow

Source Database  
↓  
Replication Instance  
↓  
AWS DMS  
↓  
Target Database

---

### Common Use Cases

- On-premises → AWS database migration
    
- Cross-database migrations (Oracle → Aurora, etc.)
    
- Continuous replication for minimal downtime
    
- Database modernization
    

---

### DMS vs Other Migration Services

|Service|Use Case|
|---|---|
|AWS DMS|Database migration|
|AWS Application Migration Service|Server migration|
|AWS DataSync|File system migration|
|AWS Snow Family|Offline data transfer|

---

✅ **Important SAA-C03 Exam Tip**

If a question says:

- **"migrate database with minimal downtime"**
    
- **"continuous replication during migration"**
    
- **"full load + CDC replication"**
    

→ The answer is **AWS Database Migration Service (DMS)**.

---

If you'd like, I can also generate:

- **40 extremely tricky migration scenario questions** (DMS vs MGN vs DataSync vs Snowball).
    
- A **complete AWS migration services decision tree** — very helpful for solving **SAA-C03 exam migration questions quickly**.