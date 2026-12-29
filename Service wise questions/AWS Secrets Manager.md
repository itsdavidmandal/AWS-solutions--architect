
[AWS Secrets Manager](../Notes%20-%20by%20topic/AWS%20Secrets%20Manager.md)

Here are **20 AWS SAA-C03–level questions on AWS Secrets Manager**, covering **secret storage, rotation, integrations, security, and best practices**.

---

# AWS Secrets Manager – SAA-C03 Practice Questions

---

### 1. What is the primary purpose of AWS Secrets Manager?

A) Encrypting files stored in S3  
B) Securely storing and managing secrets such as passwords, API keys, and database credentials  
C) Monitoring application performance  
D) Managing IAM users

✅ **Correct Answer:** B  
**Explanation:** AWS Secrets Manager securely stores and manages **sensitive information such as database credentials, API keys, and tokens**, and allows automatic rotation.

---

### 2. Which AWS service provides encryption for secrets stored in AWS Secrets Manager?

A) AWS Key Management Service (KMS)  
B) AWS Shield  
C) AWS WAF  
D) Amazon GuardDuty

✅ **Correct Answer:** A

---

### 3. What is a key feature of AWS Secrets Manager that improves security for database credentials?

A) Automatic secret rotation  
B) Automatic DNS routing  
C) Auto Scaling integration  
D) Database replication

✅ **Correct Answer:** A

---

### 4. Which AWS service is commonly used with Secrets Manager to rotate database credentials automatically?

A) AWS Lambda  
B) Amazon SQS  
C) AWS Batch  
D) Amazon Athena

✅ **Correct Answer:** A

---

### 5. Which AWS service can retrieve secrets securely at runtime for applications?

A) AWS SDK  
B) Amazon Athena  
C) AWS Glue  
D) AWS Batch

✅ **Correct Answer:** A

---

### 6. Which AWS service can record API calls related to AWS Secrets Manager?

A) AWS CloudTrail  
B) Amazon CloudWatch  
C) AWS Config  
D) Amazon Inspector

✅ **Correct Answer:** A

---

### 7. Which AWS service monitors metrics and usage of AWS Secrets Manager?

A) Amazon CloudWatch  
B) Amazon Athena  
C) AWS Glue  
D) AWS Batch

✅ **Correct Answer:** A

---

### 8. Which AWS resource types commonly store credentials managed by Secrets Manager? (Choose two)

A) Amazon RDS databases  
B) Amazon Redshift clusters  
C) Amazon EBS volumes  
D) Amazon CloudFront distributions

✅ **Correct Answers:** A, B

---

### 9. Which authentication method allows applications to retrieve secrets without embedding credentials in code?

A) IAM Roles  
B) Security Groups  
C) Route Tables  
D) Network ACLs

✅ **Correct Answer:** A

---

### 10. Which AWS service can store configuration parameters but **does not support automatic secret rotation**, unlike Secrets Manager?

A) AWS Systems Manager Parameter Store  
B) Amazon S3  
C) Amazon DynamoDB  
D) AWS Config

✅ **Correct Answer:** A

---

### 11. Which feature allows Secrets Manager to maintain multiple versions of a secret?

A) Secret Versioning  
B) Lifecycle Management  
C) Resource Replication  
D) Key Rotation

✅ **Correct Answer:** A

---

### 12. Which AWS service helps restrict which users or applications can access secrets?

A) AWS Identity and Access Management (IAM)  
B) Amazon Route 53  
C) AWS Direct Connect  
D) Amazon Athena

✅ **Correct Answer:** A

---

### 13. Which AWS feature ensures that secrets remain encrypted both in transit and at rest?

A) TLS encryption and KMS encryption  
B) VPC routing  
C) IAM policies  
D) Security groups

✅ **Correct Answer:** A

---

### 14. A company wants to automatically rotate database credentials every 30 days. Which AWS service should they use?

A) AWS Secrets Manager  
B) AWS Config  
C) AWS Glue  
D) AWS Batch

✅ **Correct Answer:** A

---

### 15. Which AWS feature allows secrets to be shared securely between multiple AWS accounts?

A) Resource-based policies  
B) Route tables  
C) Lifecycle rules  
D) DNS policies

✅ **Correct Answer:** A

---

### 16. Which AWS service can be used to trigger workflows when secrets are rotated?

A) AWS Lambda  
B) Amazon DynamoDB  
C) AWS Glue  
D) Amazon Redshift

✅ **Correct Answer:** A

---

### 17. Which AWS service can retrieve secrets during container startup in ECS or EKS environments?

A) AWS Secrets Manager integration with IAM roles  
B) AWS Direct Connect  
C) AWS Config  
D) AWS Firewall Manager

✅ **Correct Answer:** A

---

### 18. Which architecture best represents a secure database credential management workflow?

A) Application → Secrets Manager → Retrieve Credentials → Connect to Database  
B) Application → Hardcoded Password → Database  
C) Application → S3 → DynamoDB  
D) Application → Route 53 → Database

✅ **Correct Answer:** A

---

### 19. Which AWS service can aggregate security findings related to Secrets Manager usage?

A) AWS Security Hub  
B) Amazon Athena  
C) AWS Batch  
D) AWS Glue

✅ **Correct Answer:** A

---

### 20. Which scenario best fits AWS Secrets Manager usage?

A) Storing large binary files  
B) Managing sensitive credentials and rotating them automatically  
C) Hosting web applications  
D) Running container workloads

✅ **Correct Answer:** B

---

✅ These questions cover **important AWS Secrets Manager topics for SAA-C03**, including:

- Secret storage and encryption
    
- Automatic secret rotation
    
- Integration with Lambda and IAM
    
- Secure credential retrieval
    
- Comparison with Parameter Store
    
- Monitoring and auditing
    

---

💡 **Very Important SAA-C03 Exam Comparison**

|Service|Purpose|
|---|---|
|**AWS Secrets Manager**|Secure storage and automatic rotation of secrets|
|**SSM Parameter Store**|Store configuration parameters and secrets (basic rotation)|
|**AWS KMS**|Encryption key management|
|**IAM**|Access control|

---

If you want, I can also generate:

- **30 extremely difficult AWS security scenario questions (real SAA exam level)**
    
- **A full AWS security architecture cheat sheet**
    
- **The top 25 AWS security traps in the SAA-C03 exam.**