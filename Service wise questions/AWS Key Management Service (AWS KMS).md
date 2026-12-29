
[AWS Key Management Service (AWS KMS)](../Notes%20-%20by%20topic/AWS%20Key%20Management%20Service%20(AWS%20KMS).md)

Here are **20 AWS SAA-C03 level questions** focused on **AWS Key Management Service**.  
These questions cover **encryption concepts, key types, integrations, and security architecture scenarios** relevant for the **AWS SAA-C03 exam**.

---

# AWS Key Management Service (AWS KMS) — 20 Exam-Level Questions

### 1.

What is the primary purpose of AWS Key Management Service (KMS)?

A) Store application secrets  
B) Create and manage cryptographic keys used to encrypt AWS data  
C) Monitor application performance  
D) Manage IAM users

✅ **Answer:** B  
**Explanation:** AWS KMS is used to **create, manage, and control encryption keys used by AWS services and applications**.

---

### 2.

What type of encryption does AWS KMS primarily support?

A) Symmetric encryption  
B) Asymmetric encryption  
C) Both symmetric and asymmetric encryption  
D) Hash-based encryption

✅ **Answer:** C

---

### 3.

Which AWS storage service commonly uses KMS for **server-side encryption**?

A) Amazon S3  
B) Amazon EC2  
C) Amazon Route 53  
D) Amazon CloudFront

✅ **Answer:** A  
Encryption for objects can be enabled using **Amazon S3** with KMS-managed keys.

---

### 4.

Which KMS key type is automatically created and managed by AWS for specific services?

A) Customer managed key (CMK)  
B) AWS managed key  
C) Imported key  
D) External key

✅ **Answer:** B

---

### 5.

Which KMS key type provides the **most control over permissions and rotation**?

A) AWS managed key  
B) Customer managed key  
C) Imported key  
D) Shared key

✅ **Answer:** B

---

### 6.

Which AWS service allows storing secrets but may use KMS for encryption?

A) AWS Secrets Manager  
B) Amazon Athena  
C) AWS DataSync  
D) AWS Batch

✅ **Answer:** A  
Secrets stored in **AWS Secrets Manager** are encrypted using KMS.

---

### 7.

Which KMS feature allows encryption keys to be rotated automatically every year?

A) Automatic key rotation  
B) Key replication  
C) Key replication groups  
D) Snapshot rotation

✅ **Answer:** A

---

### 8.

Which AWS service logs KMS API calls for auditing purposes?

A) AWS CloudTrail  
B) AWS Config  
C) AWS Inspector  
D) AWS Systems Manager

✅ **Answer:** A  
API calls are recorded by **AWS CloudTrail**.

---

### 9.

Which AWS service provides hardware security modules used by KMS internally?

A) AWS CloudHSM  
B) AWS Snowball  
C) AWS Storage Gateway  
D) AWS DataSync

✅ **Answer:** A  
KMS relies on **AWS CloudHSM** technology.

---

### 10.

What is an **envelope encryption** process in AWS KMS?

A) Encrypting data using multiple AWS services  
B) Encrypting data keys with a master key  
C) Encrypting IAM credentials  
D) Encrypting network traffic

✅ **Answer:** B

---

### 11.

Which AWS services integrate with KMS for encryption?

A) Amazon S3  
B) Amazon EBS  
C) Amazon RDS  
D) All of the above

✅ **Answer:** D

---

### 12.

Which AWS feature allows you to bring your own encryption keys into KMS?

A) BYOK (Bring Your Own Key)  
B) External key replication  
C) Key federation  
D) Key migration

✅ **Answer:** A

---

### 13.

Which AWS service provides block storage encryption using KMS keys?

A) Amazon EBS  
B) Amazon DynamoDB  
C) Amazon Athena  
D) AWS Glue

✅ **Answer:** A

---

### 14.

Which KMS key policy determines who can use or manage the key?

A) IAM policy  
B) Key policy  
C) Resource policy  
D) Access policy

✅ **Answer:** B

---

### 15.

Which AWS service uses KMS to encrypt database storage?

A) Amazon RDS  
B) Amazon EC2  
C) AWS Lambda  
D) Amazon Route 53

✅ **Answer:** A

---

### 16.

Which AWS architecture scenario requires AWS KMS?

A) Encrypting data stored in S3 buckets  
B) Deploying containerized applications  
C) Managing DNS records  
D) Monitoring CPU utilization

✅ **Answer:** A

---

### 17.

Which AWS feature allows KMS keys to be used across multiple AWS accounts?

A) Key sharing via IAM policies  
B) Cross-account access  
C) Resource sharing groups  
D) Account federation

✅ **Answer:** B

---

### 18.

Which AWS service uses KMS to encrypt environment variables?

A) AWS Lambda  
B) Amazon Athena  
C) AWS Glue  
D) AWS Snowball

✅ **Answer:** A

---

### 19.

Which AWS KMS concept represents the root encryption key used to encrypt data keys?

A) Customer master key  
B) Data key  
C) Root key  
D) Secret key

✅ **Answer:** A

---

### 20.

Which statement best describes AWS KMS?

A) A managed service that creates and manages encryption keys used by AWS services and applications  
B) A service that scans for vulnerabilities  
C) A service that monitors network traffic  
D) A service that manages DNS

✅ **Answer:** A

---

# Key SAA-C03 Concepts to Remember

### KMS Key Types

|Key Type|Managed By|Control|
|---|---|---|
|AWS Managed Key|AWS|Limited|
|Customer Managed Key|Customer|Full control|
|Imported Key|Customer|External key management|

---

### AWS Services That Use KMS

|Service|Encryption Use|
|---|---|
|Amazon S3|Object encryption|
|Amazon EBS|Volume encryption|
|Amazon RDS|Database encryption|
|AWS Lambda|Environment variable encryption|

---

### KMS Security Features

- Envelope encryption
    
- Automatic key rotation
    
- Fine-grained IAM access control
    
- Integration with many AWS services
    

---

✅ **Important SAA-C03 Exam Tip**

If a question says:

- **"manage encryption keys"**
    
- **"server-side encryption using customer-managed keys"**
    
- **"centralized key management service"**
    

→ The answer is **AWS KMS**.

---

If you'd like, I can also generate:

- **50 very tricky AWS encryption scenario questions** (KMS vs Secrets Manager vs CloudHSM vs ACM).
    
- A **complete AWS encryption services comparison chart** — a **very common SAA-C03 exam topic**.