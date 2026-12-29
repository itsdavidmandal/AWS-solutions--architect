
[AWS Application Migration Service](../Notes%20-%20by%20topic/AWS%20Application%20Migration%20Service.md)

Here are **20 AWS SAA-C03 level questions** focused on **AWS Application Migration Service**.  
These questions cover **migration architecture, replication, disaster recovery concepts, and hybrid cloud migration scenarios**.

---

# AWS Application Migration Service (MGN) — 20 Exam-Level Questions

### 1.

What is the primary purpose of AWS Application Migration Service?

A) To migrate databases between AWS services  
B) To lift and shift applications from on-premises environments to AWS  
C) To replicate S3 data across regions  
D) To monitor application performance

✅ **Answer:** B  
**Explanation:** AWS Application Migration Service (MGN) simplifies **lift-and-shift migrations** by replicating servers into AWS.

---

### 2.

Which migration strategy does AWS Application Migration Service primarily support?

A) Replatforming  
B) Refactoring  
C) Lift-and-shift (rehost)  
D) Repurchasing

✅ **Answer:** C

---

### 3.

Which AWS service was replaced by AWS Application Migration Service?

A) AWS Database Migration Service  
B) CloudEndure Migration  
C) AWS DataSync  
D) AWS Storage Gateway

✅ **Answer:** B  
**Explanation:** AWS MGN evolved from **CloudEndure Migration**.

---

### 4.

What component must be installed on source servers to enable replication in AWS Application Migration Service?

A) Migration Agent  
B) Replication Agent  
C) Monitoring Agent  
D) Transfer Agent

✅ **Answer:** B

---

### 5.

What type of replication does AWS Application Migration Service use?

A) File-level replication  
B) Continuous block-level replication  
C) Snapshot replication  
D) Database replication

✅ **Answer:** B

---

### 6.

Where is replicated data stored during migration using AWS Application Migration Service?

A) Amazon S3  
B) Amazon EBS staging area  
C) Amazon DynamoDB  
D) Amazon Glacier

✅ **Answer:** B

---

### 7.

Which AWS resource is created when launching migrated servers with AWS Application Migration Service?

A) Amazon EC2 instances  
B) AWS Lambda functions  
C) Amazon ECS tasks  
D) Amazon RDS instances

✅ **Answer:** A  
**Explanation:** Migrated servers are launched as **Amazon EC2** instances.

---

### 8.

Which migration phase allows testing the migrated servers without affecting production workloads?

A) Staging phase  
B) Test launch phase  
C) Replication phase  
D) Cutover phase

✅ **Answer:** B

---

### 9.

What happens during the **cutover phase** in AWS Application Migration Service?

A) Data replication stops  
B) Production workloads are switched to AWS  
C) The source server is deleted  
D) Monitoring begins

✅ **Answer:** B

---

### 10.

Which AWS migration strategy involves **moving applications without modifying their architecture**?

A) Rehost  
B) Replatform  
C) Refactor  
D) Replace

✅ **Answer:** A

---

### 11.

Which AWS service helps organizations track migration progress across multiple applications?

A) AWS Migration Hub  
B) AWS Systems Manager  
C) AWS Config  
D) AWS Control Tower

✅ **Answer:** A  
**Explanation:** **AWS Migration Hub** provides centralized migration tracking.

---

### 12.

Which of the following operating systems are supported by AWS Application Migration Service?

A) Linux  
B) Windows  
C) Both Linux and Windows  
D) Only Linux

✅ **Answer:** C

---

### 13.

What is the purpose of the **staging area** in AWS Application Migration Service?

A) Temporary compute environment for replication  
B) Storage for logs  
C) Monitoring system  
D) Backup system

✅ **Answer:** A

---

### 14.

Which AWS service is commonly used alongside Application Migration Service to migrate databases?

A) AWS DataSync  
B) AWS Database Migration Service  
C) AWS Snowball  
D) AWS Glue

✅ **Answer:** B  
**Explanation:** **AWS Database Migration Service** is used for database migration.

---

### 15.

Which type of workloads can AWS Application Migration Service migrate?

A) Physical servers  
B) Virtual machines  
C) Cloud servers  
D) All of the above

✅ **Answer:** D

---

### 16.

Which AWS service provides recommendations for migration readiness?

A) AWS Application Discovery Service  
B) AWS CloudTrail  
C) AWS GuardDuty  
D) AWS CloudFormation

✅ **Answer:** A

---

### 17.

What is a major benefit of AWS Application Migration Service?

A) Zero downtime migrations  
B) Continuous replication minimizes data loss  
C) Automatic database schema conversion  
D) Built-in container orchestration

✅ **Answer:** B

---

### 18.

Which AWS feature allows organizations to automate server configuration after migration?

A) AWS Systems Manager Automation  
B) AWS Lambda  
C) AWS Config  
D) AWS Artifact

✅ **Answer:** A

---

### 19.

What is the role of **replication servers** in AWS Application Migration Service?

A) Encrypt migrated data  
B) Process replicated data from source servers  
C) Monitor server health  
D) Manage IAM policies

✅ **Answer:** B

---

### 20.

Which migration scenario is ideal for AWS Application Migration Service?

A) Migrating an entire on-premises data center to AWS with minimal changes  
B) Rewriting applications for serverless architecture  
C) Migrating container workloads to Kubernetes  
D) Migrating static websites

✅ **Answer:** A

---

# Key SAA-C03 Concepts to Remember

### Migration Workflow

|Phase|Description|
|---|---|
|Replication|Source server continuously replicated|
|Test Launch|Migration tested in AWS|
|Cutover|Production traffic moved to AWS|

---

### Common Migration Services in AWS

|Service|Purpose|
|---|---|
|AWS Application Migration Service|Lift-and-shift server migration|
|AWS Database Migration Service|Database migration|
|AWS DataSync|File system migration|
|AWS Snow Family|Large-scale offline data transfer|

---

### Typical Use Cases

- Data center migration to AWS
    
- Disaster recovery migration
    
- VMware to AWS migration
    
- Legacy application migration
    

---

✅ **Important SAA-C03 Exam Tip**

If the question says:

- **"lift and shift migration"**
    
- **"replicate servers continuously"**
    
- **"migrate entire applications with minimal changes"**
    

→ The correct service is **AWS Application Migration Service**.

---

If you'd like, I can also give you:

- **25 scenario-based migration questions (very similar to the real SAA exam)**
    
- A **complete AWS migration services comparison chart** (MGN vs DMS vs DataSync vs Snowball vs Storage Gateway)
    
- A **visual AWS migration architecture cheat sheet** that makes this topic extremely easy to remember.