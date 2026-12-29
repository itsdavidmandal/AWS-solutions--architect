
[Datasync](../Notes%20-%20by%20topic/Datasync.md)

[AWS DataSync](../Notes%20-%20by%20topic/AWS%20DataSync.md)

Here are **20 AWS SAA-C03 level practice questions on AWS DataSync**, with the **correct answer shown after each question**. These questions focus on **data transfer, migration, architecture, and integrations**, which are relevant to the **SAA-C03 exam**.

---

# AWS DataSync — Practice Questions (SAA-C03)

---

### 1. What is the primary purpose of **AWS DataSync**?

a) To monitor network traffic in AWS  
b) To automate and accelerate data transfers between storage systems and AWS services  
c) To store backup data  
d) To manage encryption keys

✅ **Answer:** b) To automate and accelerate data transfers between storage systems and AWS services

---

### 2. Which AWS services can AWS DataSync transfer data to?

a) Amazon S3, Amazon EFS, and Amazon FSx  
b) Amazon DynamoDB only  
c) Amazon EC2 only  
d) Amazon CloudFront only

✅ **Answer:** a) Amazon S3, Amazon EFS, and Amazon FSx

---

### 3. Which type of data transfer does AWS DataSync support?

a) Real-time database replication  
b) Batch and incremental file transfers  
c) Streaming analytics data  
d) API request routing

✅ **Answer:** b) Batch and incremental file transfers

---

### 4. What component must be installed on-premises to use AWS DataSync with local storage systems?

a) DataSync Agent  
b) DataSync Gateway  
c) DataSync Controller  
d) DataSync Node

✅ **Answer:** a) DataSync Agent

---

### 5. Which network protocols are supported by AWS DataSync for on-premises file systems?

a) HTTP and HTTPS  
b) NFS and SMB  
c) FTP and SFTP  
d) TCP and UDP

✅ **Answer:** b) NFS and SMB

---

### 6. Which AWS service can AWS DataSync transfer files to for **object storage**?

a) Amazon S3  
b) Amazon RDS  
c) Amazon DynamoDB  
d) Amazon Redshift

✅ **Answer:** a) Amazon S3

---

### 7. Which AWS service can be used to store file system data migrated by AWS DataSync?

a) Amazon EFS  
b) Amazon CloudFront  
c) AWS Lambda  
d) Amazon API Gateway

✅ **Answer:** a) Amazon EFS

---

### 8. Which feature allows AWS DataSync to **verify data integrity after transfer**?

a) Data hashing verification  
b) CloudWatch monitoring  
c) IAM validation  
d) Network validation

✅ **Answer:** a) Data hashing verification

---

### 9. Which AWS service monitors AWS DataSync tasks and provides metrics?

a) AWS CloudTrail  
b) Amazon CloudWatch  
c) AWS Config  
d) AWS Trusted Advisor

✅ **Answer:** b) Amazon CloudWatch

---

### 10. Which AWS service records API calls made by AWS DataSync for auditing?

a) AWS CloudTrail  
b) AWS CloudWatch  
c) AWS Inspector  
d) AWS Security Hub

✅ **Answer:** a) AWS CloudTrail

---

### 11. Which AWS DataSync capability helps reduce data transfer time compared to traditional methods?

a) Data compression and parallel transfer  
b) Instance scaling  
c) CloudFront acceleration  
d) Lambda processing

✅ **Answer:** a) Data compression and parallel transfer

---

### 12. A company wants to migrate **large amounts of on-premises data to Amazon S3** quickly and securely. Which service should they use?

a) AWS DataSync  
b) AWS Transfer Family  
c) Amazon CloudFront  
d) AWS AppFlow

✅ **Answer:** a) AWS DataSync

---

### 13. Which AWS service allows **physical data transfer using storage devices**, unlike DataSync?

a) AWS Snowball  
b) AWS DataSync  
c) AWS Transfer Family  
d) AWS Storage Gateway

✅ **Answer:** a) AWS Snowball

---

### 14. Which AWS DataSync feature allows **scheduled data transfers**?

a) Task scheduling  
b) Transfer rules  
c) Lifecycle scheduling  
d) Backup scheduling

✅ **Answer:** a) Task scheduling

---

### 15. Which AWS DataSync concept defines the **source and destination locations** for data transfers?

a) Data endpoints  
b) Data locations  
c) Data targets  
d) Data nodes

✅ **Answer:** b) Data locations

---

### 16. What is a **DataSync task**?

a) A scheduled data transfer operation between locations  
b) A monitoring tool  
c) A storage configuration  
d) A network policy

✅ **Answer:** a) A scheduled data transfer operation between locations

---

### 17. Which AWS DataSync capability helps organizations **reduce bandwidth usage during transfers**?

a) Data compression  
b) Auto-scaling  
c) Lifecycle policies  
d) Replication rules

✅ **Answer:** a) Data compression

---

### 18. Which AWS storage service is commonly used with AWS DataSync for **high-performance file systems**?

a) Amazon EFS  
b) Amazon DynamoDB  
c) Amazon Redshift  
d) Amazon CloudFront

✅ **Answer:** a) Amazon EFS

---

### 19. A company wants to migrate **petabytes of data quickly without installing agents**. Which service is more appropriate than AWS DataSync?

a) AWS Snowball  
b) AWS Transfer Family  
c) AWS AppFlow  
d) AWS Storage Gateway

✅ **Answer:** a) AWS Snowball

---

### 20. Which of the following best describes **AWS DataSync**?

a) A service for automating and accelerating data transfers between on-premises storage and AWS storage services  
b) A database migration tool  
c) A monitoring tool for AWS infrastructure  
d) A serverless compute service

✅ **Answer:** a) A service for automating and accelerating data transfers between on-premises storage and AWS storage services

---

# Key AWS DataSync Concepts (SAA-C03)

|Concept|Explanation|
|---|---|
|**DataSync Agent**|Installed on-premises to connect local storage|
|**Supported Protocols**|NFS and SMB|
|**Supported Destinations**|Amazon S3, Amazon EFS, Amazon FSx|
|**DataSync Task**|Defines transfer job|
|**Locations**|Source and destination storage endpoints|
|**Integrity Verification**|Automatic checksum validation|
|**Performance Optimization**|Compression and parallel transfers|

---

✅ **Important SAA-C03 Exam Concept**

Typical exam scenario:

> _A company needs to migrate large datasets from on-premises file servers to AWS storage quickly using the network._

Correct answer → **AWS DataSync**

But if the question says:

> _No network bandwidth available or extremely large dataset_

Correct answer → **AWS Snowball**

---

If you'd like, I can also generate:

- **20 tricky scenario-based questions on AWS migration services**
    
- **A comparison: DataSync vs Storage Gateway vs Snowball vs Transfer Family vs AppFlow**
    
- **A migration services cheat sheet for SAA-C03** (very high exam weight).