
[Amazon QLDB (Quantum Ledger Database)](../Notes%20-%20by%20topic/Amazon%20QLDB%20(Quantum%20Ledger%20Database).md)

Here are **20 AWS SAA-C03 level questions** focused on **Amazon Quantum Ledger Database**.  
These questions cover **ledger concepts, immutability, cryptographic verification, architecture, and use cases** relevant to the exam.

---

# Amazon Quantum Ledger Database (QLDB) — 20 Exam-Level Questions

### 1.

What is the primary purpose of Amazon QLDB?

A) To manage containerized workloads  
B) To provide a fully managed ledger database with an immutable transaction log  
C) To perform distributed analytics  
D) To store large unstructured data

✅ **Answer:** B  
**Explanation:** Amazon QLDB is a **fully managed ledger database** that provides a **cryptographically verifiable transaction log**.

---

### 2.

What key property ensures that data stored in Amazon QLDB cannot be altered or deleted?

A) Encryption at rest  
B) Append-only journal  
C) IAM authentication  
D) Multi-AZ replication

✅ **Answer:** B  
**Explanation:** QLDB maintains an **append-only journal** that records every change permanently.

---

### 3.

Which AWS service is commonly compared with Amazon QLDB because both provide ledger capabilities?

A) Amazon Aurora  
B) Amazon DynamoDB  
C) Amazon Managed Blockchain  
D) Amazon Neptune

✅ **Answer:** C  
**Explanation:** **Amazon Managed Blockchain** supports decentralized ledger networks, while QLDB is centralized.

---

### 4.

Which feature allows Amazon QLDB to verify that the data has not been modified?

A) Data hashing and cryptographic verification  
B) Multi-region replication  
C) Load balancing  
D) Snapshot backups

✅ **Answer:** A

---

### 5.

What query language does Amazon QLDB use?

A) SQL  
B) PartiQL  
C) GraphQL  
D) PromQL

✅ **Answer:** B  
**Explanation:** QLDB uses **PartiQL**, a SQL-compatible query language.

---

### 6.

Which type of database model does Amazon QLDB use?

A) Graph database  
B) Ledger database  
C) Relational database  
D) Key-value database

✅ **Answer:** B

---

### 7.

Which QLDB component stores the **complete history of all changes made to the data**?

A) Ledger  
B) Journal  
C) Table  
D) Index

✅ **Answer:** B

---

### 8.

What is the primary benefit of using Amazon QLDB over traditional databases?

A) Faster queries  
B) Automatic scaling  
C) Immutable and cryptographically verifiable transaction history  
D) Lower storage costs

✅ **Answer:** C

---

### 9.

Which AWS architecture scenario is best suited for Amazon QLDB?

A) E-commerce product catalog  
B) Financial transaction ledger requiring auditability  
C) Video streaming platform  
D) Static website hosting

✅ **Answer:** B

---

### 10.

Which QLDB feature allows users to review historical versions of records?

A) Time travel queries  
B) Revision history  
C) Data snapshots  
D) Record tracing

✅ **Answer:** B

---

### 11.

In Amazon QLDB, what is a **ledger**?

A) A container for storing transaction history and tables  
B) A query interface  
C) A monitoring service  
D) A backup repository

✅ **Answer:** A

---

### 12.

What type of consistency model does Amazon QLDB provide?

A) Eventual consistency  
B) Strong consistency  
C) Weak consistency  
D) Probabilistic consistency

✅ **Answer:** B

---

### 13.

Which AWS service is commonly used to monitor QLDB performance metrics?

A) AWS CloudWatch  
B) AWS Inspector  
C) AWS GuardDuty  
D) AWS Trusted Advisor

✅ **Answer:** A  
**Explanation:** **Amazon CloudWatch** monitors QLDB metrics.

---

### 14.

Which of the following describes the **journal in Amazon QLDB**?

A) A storage bucket for files  
B) A sequential log of all changes to data  
C) A backup snapshot system  
D) A monitoring log

✅ **Answer:** B

---

### 15.

Which scenario would require **cryptographic verification of historical data integrity**, making QLDB appropriate?

A) Social media messaging system  
B) Financial audit trail  
C) Image storage service  
D) Video streaming application

✅ **Answer:** B

---

### 16.

Which AWS service allows organizations to build **multi-party decentralized ledgers**, unlike QLDB?

A) Amazon Managed Blockchain  
B) Amazon DynamoDB  
C) Amazon Aurora  
D) Amazon Redshift

✅ **Answer:** A

---

### 17.

Which Amazon QLDB feature ensures that historical records can always be reconstructed?

A) Immutable journal storage  
B) Automatic backups  
C) Auto Scaling groups  
D) Elastic block storage

✅ **Answer:** A

---

### 18.

Which programming interface allows applications to interact with Amazon QLDB?

A) AWS SDK  
B) AWS CLI only  
C) SQL client only  
D) Lambda runtime only

✅ **Answer:** A

---

### 19.

Which statement correctly describes **QLDB vs blockchain**?

A) QLDB is decentralized while blockchain is centralized  
B) QLDB is centralized while blockchain is decentralized  
C) Both are decentralized  
D) Both require mining nodes

✅ **Answer:** B

---

### 20.

Which security feature protects Amazon QLDB data?

A) IAM-based access control  
B) Encryption at rest and in transit  
C) Network isolation through VPC endpoints  
D) All of the above

✅ **Answer:** D

---

# Key SAA-C03 Concepts to Remember

### Core Components of Amazon QLDB

|Component|Purpose|
|---|---|
|Ledger|Top-level container for data|
|Journal|Immutable append-only transaction log|
|Tables|Store current state of data|
|Indexes|Improve query performance|

---

### QLDB vs Blockchain

|Feature|QLDB|Blockchain|
|---|---|---|
|Control|Centralized|Decentralized|
|Consensus|Not required|Required|
|Performance|Higher|Lower due to consensus|
|Use Case|Internal audit ledger|Multi-party trust networks|

---

### Typical Use Cases

- Financial transaction records
    
- Supply chain tracking
    
- Compliance and audit logs
    
- Insurance claims history
    
- Government record systems
    

---

✅ **Important SAA-C03 Exam Tip**

If the question says:

- **"cryptographically verifiable ledger"**
    
- **"immutable history"**
    
- **"audit trail with centralized trust"**
    

→ The answer is usually **Amazon QLDB**.

If it says:

- **"multiple organizations"**
    
- **"decentralized trust"**
    
- **"blockchain network"**
    

→ The answer is **Amazon Managed Blockchain**.

---

If you'd like, I can also give you:

- **15 very tricky SAA-C03 scenario questions on QLDB vs DynamoDB vs Blockchain**
    
- A **clear comparison of DynamoDB vs QLDB vs Aurora vs Blockchain** (this appears often in the exam)
    
- A **visual AWS database decision tree used by solutions architects**.