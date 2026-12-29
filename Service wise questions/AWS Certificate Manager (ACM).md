
[AWS Certificate Manager (ACM)](../Notes%20-%20by%20topic/AWS%20Certificate%20Manager%20(ACM).md)

Here are **20 AWS SAA-C03 level questions** focused on **AWS Certificate Manager**.  
These questions cover **TLS certificates, integrations, security best practices, and architecture scenarios** relevant for the SAA-C03 exam.

---

# AWS Certificate Manager (ACM) — 20 Exam-Level Questions

### 1.

What is the primary purpose of AWS Certificate Manager?

A) To manage encryption keys for databases  
B) To provision, manage, and deploy SSL/TLS certificates for AWS services  
C) To encrypt S3 buckets  
D) To manage IAM credentials

✅ **Answer:** B  
**Explanation:** AWS Certificate Manager simplifies provisioning and management of **SSL/TLS certificates** used for secure communication.

---

### 2.

Which protocol is primarily secured using certificates from AWS Certificate Manager?

A) FTP  
B) TLS/SSL  
C) SSH  
D) SNMP

✅ **Answer:** B

---

### 3.

Which AWS service commonly uses certificates from AWS Certificate Manager to secure HTTPS traffic?

A) Amazon CloudFront  
B) Amazon EC2  
C) Amazon DynamoDB  
D) Amazon Athena

✅ **Answer:** A  
Certificates from ACM are often used with **Amazon CloudFront**.

---

### 4.

Which AWS service is commonly used with ACM to terminate HTTPS connections for applications?

A) Elastic Load Balancing  
B) AWS Glue  
C) AWS DataSync  
D) AWS Batch

✅ **Answer:** A

---

### 5.

Which load balancer type supports AWS Certificate Manager certificates?

A) Application Load Balancer  
B) Network Load Balancer  
C) Classic Load Balancer  
D) All of the above

✅ **Answer:** D

---

### 6.

What is the major advantage of using AWS Certificate Manager instead of manually managing certificates?

A) Lower network latency  
B) Automatic certificate renewal  
C) Reduced EC2 costs  
D) Automatic scaling of servers

✅ **Answer:** B

---

### 7.

Which validation methods are supported when requesting a public certificate in ACM?

A) DNS validation  
B) Email validation  
C) Both DNS and email validation  
D) IAM validation

✅ **Answer:** C

---

### 8.

Where are ACM certificates stored?

A) Amazon S3  
B) AWS Certificate Manager service  
C) Amazon EBS  
D) AWS Secrets Manager

✅ **Answer:** B

---

### 9.

Which AWS service distributes HTTPS content globally using ACM certificates?

A) Amazon CloudFront  
B) Amazon EC2  
C) AWS Lambda  
D) AWS Batch

✅ **Answer:** A

---

### 10.

Which AWS feature allows private TLS certificates to be issued for internal applications?

A) AWS Private CA  
B) AWS KMS  
C) AWS IAM  
D) AWS Config

✅ **Answer:** A  
This feature is provided by **AWS Private Certificate Authority**.

---

### 11.

Which AWS service is commonly used with ACM to secure APIs?

A) Amazon API Gateway  
B) AWS DataSync  
C) Amazon Athena  
D) AWS Glue

✅ **Answer:** A

---

### 12.

Which AWS service is responsible for managing encryption keys used in other services but is different from ACM?

A) AWS Key Management Service  
B) AWS Secrets Manager  
C) AWS CloudTrail  
D) AWS Config

✅ **Answer:** A  
Encryption keys are managed by **AWS Key Management Service**.

---

### 13.

Which type of certificate can ACM issue directly?

A) Public TLS certificates  
B) Private certificates through Private CA  
C) Imported certificates  
D) All of the above

✅ **Answer:** D

---

### 14.

What happens when an ACM certificate expires?

A) AWS automatically deletes the certificate  
B) AWS automatically renews eligible certificates  
C) Applications stop working permanently  
D) IAM policies are removed

✅ **Answer:** B

---

### 15.

Which AWS architecture scenario would benefit most from AWS Certificate Manager?

A) Encrypting API traffic using HTTPS  
B) Monitoring application logs  
C) Managing EC2 instance permissions  
D) Deploying container workloads

✅ **Answer:** A

---

### 16.

Which AWS service must be used if you want to export a private certificate issued by ACM Private CA?

A) AWS Private CA  
B) AWS Config  
C) AWS Systems Manager  
D) AWS Artifact

✅ **Answer:** A

---

### 17.

Which AWS resource must be associated with an ACM certificate to enable HTTPS traffic for web applications?

A) Load balancer or CloudFront distribution  
B) VPC route table  
C) IAM role  
D) Security group

✅ **Answer:** A

---

### 18.

Which AWS region limitation applies to ACM certificates used with CloudFront?

A) Certificates must be created in us-east-1  
B) Certificates must be global  
C) Certificates must be created in each region  
D) Certificates must be stored in S3

✅ **Answer:** A

---

### 19.

Which security benefit does ACM provide?

A) Automated certificate lifecycle management  
B) Reduced IAM permissions  
C) Automatic firewall configuration  
D) Automatic vulnerability scanning

✅ **Answer:** A

---

### 20.

Which statement best describes AWS Certificate Manager?

A) A managed service that provisions and automatically renews SSL/TLS certificates for AWS services  
B) A service that stores application secrets  
C) A service that encrypts database records  
D) A service that monitors network traffic

✅ **Answer:** A

---

# Key SAA-C03 Concepts to Remember

### Common ACM Integrations

|Service|Purpose|
|---|---|
|Elastic Load Balancing|HTTPS termination|
|Amazon CloudFront|Secure CDN delivery|
|Amazon API Gateway|Secure APIs|
|AWS Elastic Beanstalk|Secure web apps|

---

### ACM Certificate Types

|Certificate Type|Description|
|---|---|
|Public Certificates|Free TLS certificates issued by ACM|
|Private Certificates|Issued via AWS Private CA|
|Imported Certificates|Upload your own certificate|

---

### Validation Methods

|Method|Description|
|---|---|
|DNS Validation|Preferred method for automation|
|Email Validation|Requires manual email approval|

---

✅ **Important SAA-C03 Exam Tip**

If a question says:

- **"automatically provision and renew SSL/TLS certificates"**
    
- **"secure HTTPS endpoints on ELB or CloudFront"**
    
- **"certificate management without manual renewal"**
    

→ The answer is **AWS Certificate Manager (ACM)**.

---

If you'd like, I can also generate:

- **25 very tricky AWS security scenario questions** (ACM vs KMS vs Secrets Manager vs Private CA).
    
- A **complete AWS encryption & certificate services comparison chart**, which appears frequently in the **SAA-C03 exam**.