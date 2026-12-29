
[AWS Transfer Family](../Notes%20-%20by%20topic/AWS%20Transfer%20Family.md)

Here are **20 AWS SAA-C03 level practice questions on AWS Transfer Family**, with the **correct answer shown after each question**. These questions focus on **secure file transfer, integrations, authentication, and architecture**, which are relevant to the **SAA-C03 exam**.

---

# AWS Transfer Family — Practice Questions (SAA-C03)

---

### 1. What is the primary purpose of **AWS Transfer Family**?

a) To migrate databases to AWS  
b) To provide managed file transfer services using standard protocols  
c) To monitor network traffic  
d) To deploy applications automatically

✅ **Answer:** b) To provide managed file transfer services using standard protocols

---

### 2. Which file transfer protocols are supported by AWS Transfer Family?

a) FTP only  
b) SFTP, FTPS, and FTP  
c) HTTP and HTTPS  
d) TCP and UDP

✅ **Answer:** b) SFTP, FTPS, and FTP

---

### 3. Which AWS storage services can AWS Transfer Family integrate with as backend storage?

a) Amazon S3 and Amazon EFS  
b) Amazon DynamoDB  
c) Amazon RDS  
d) Amazon Redshift

✅ **Answer:** a) Amazon S3 and Amazon EFS

---

### 4. Which protocol is most commonly used with AWS Transfer Family for secure file transfers?

a) FTP  
b) SFTP  
c) HTTP  
d) TCP

✅ **Answer:** b) SFTP

---

### 5. Which AWS feature allows users to authenticate to AWS Transfer Family using existing credentials?

a) IAM authentication  
b) Security groups  
c) CloudTrail authentication  
d) CloudWatch authentication

✅ **Answer:** a) IAM authentication

---

### 6. Which AWS service records API activity related to AWS Transfer Family?

a) AWS CloudTrail  
b) AWS Config  
c) AWS Inspector  
d) AWS GuardDuty

✅ **Answer:** a) AWS CloudTrail

---

### 7. Which AWS Transfer Family component provides the **endpoint that clients connect to for file transfers**?

a) Transfer server  
b) Transfer gateway  
c) Transfer node  
d) Transfer endpoint manager

✅ **Answer:** a) Transfer server

---

### 8. Which AWS Transfer Family feature allows integration with **existing identity providers for authentication**?

a) Custom identity providers  
b) IAM groups  
c) Security policies  
d) CloudWatch policies

✅ **Answer:** a) Custom identity providers

---

### 9. Which AWS Transfer Family backend storage option is best suited for **object storage workflows**?

a) Amazon S3  
b) Amazon EFS  
c) Amazon DynamoDB  
d) Amazon Redshift

✅ **Answer:** a) Amazon S3

---

### 10. Which AWS Transfer Family backend storage option is best suited for **file system workloads requiring POSIX permissions**?

a) Amazon S3  
b) Amazon EFS  
c) Amazon DynamoDB  
d) Amazon RDS

✅ **Answer:** b) Amazon EFS

---

### 11. Which AWS service provides **monitoring and logging for AWS Transfer Family activity**?

a) Amazon CloudWatch  
b) AWS Config  
c) AWS Inspector  
d) AWS Trusted Advisor

✅ **Answer:** a) Amazon CloudWatch

---

### 12. Which AWS Transfer Family feature helps enforce **secure communication between clients and servers**?

a) TLS encryption  
b) Security groups  
c) Network ACLs  
d) IAM policies

✅ **Answer:** a) TLS encryption

---

### 13. Which AWS Transfer Family capability allows organizations to **integrate with Active Directory or external authentication systems**?

a) Custom identity providers  
b) IAM user authentication  
c) Transfer roles  
d) Transfer policies

✅ **Answer:** a) Custom identity providers

---

### 14. Which AWS Transfer Family use case is most common?

a) Migrating databases  
b) Securely transferring files from partners to AWS storage  
c) Monitoring AWS infrastructure  
d) Running container workloads

✅ **Answer:** b) Securely transferring files from partners to AWS storage

---

### 15. Which AWS Transfer Family architecture allows users to upload files directly to Amazon S3 using SFTP?

a) SFTP server connected to S3 backend  
b) FTP gateway connected to EC2  
c) HTTP server connected to S3  
d) Lambda transfer pipeline

✅ **Answer:** a) SFTP server connected to S3 backend

---

### 16. Which AWS Transfer Family component maps users to specific storage locations?

a) User configuration and IAM roles  
b) Security groups  
c) Network ACLs  
d) CloudWatch logs

✅ **Answer:** a) User configuration and IAM roles

---

### 17. Which AWS Transfer Family feature allows customers to define **home directories for users**?

a) Logical directories  
b) Storage directories  
c) IAM directories  
d) Cloud directories

✅ **Answer:** a) Logical directories

---

### 18. A company wants to **replace an on-premises SFTP server with a fully managed AWS solution**. Which service should they use?

a) AWS Transfer Family  
b) AWS DataSync  
c) AWS Storage Gateway  
d) AWS AppFlow

✅ **Answer:** a) AWS Transfer Family

---

### 19. Which AWS Transfer Family capability helps organizations **automate processing of uploaded files**?

a) Integration with AWS Lambda and event-driven workflows  
b) IAM policy automation  
c) CloudTrail automation  
d) Security group automation

✅ **Answer:** a) Integration with AWS Lambda and event-driven workflows

---

### 20. Which of the following best describes **AWS Transfer Family**?

a) A fully managed service that enables secure file transfers using SFTP, FTPS, and FTP directly into AWS storage services  
b) A database migration tool  
c) A monitoring service for AWS infrastructure  
d) A storage service for archived data

✅ **Answer:** a) A fully managed service that enables secure file transfers using SFTP, FTPS, and FTP directly into AWS storage services

---

# Key AWS Transfer Family Concepts (SAA-C03)

|Concept|Explanation|
|---|---|
|**Protocols Supported**|SFTP, FTPS, FTP|
|**Backend Storage**|Amazon S3, Amazon EFS|
|**Authentication**|IAM, custom identity providers|
|**Transfer Server**|Endpoint for client connections|
|**Logical Directories**|Map user access to specific storage paths|
|**Monitoring**|Amazon CloudWatch|

---

✅ **Important SAA-C03 Exam Scenario**

Typical exam question:

> _A company wants to allow external partners to upload files securely to Amazon S3 using standard file transfer protocols._

Correct answer → **AWS Transfer Family (SFTP with S3 backend)**

---

If you'd like, I can also generate:

- **20 tricky data transfer scenario questions**  
    (Transfer Family vs DataSync vs Snowball vs Storage Gateway)
    
- **A full AWS data transfer services comparison table**
    
- **A cheat sheet for AWS migration & data transfer services** (very high exam weight).