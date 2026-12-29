[AWS Identity and Access Management (IAM)](../Notes%20-%20by%20topic/AWS%20Identity%20and%20Access%20Management%20(IAM).md)

Here are **20 AWS SAA-C03 level questions** focused on **AWS Identity and Access Management**.  
These questions cover **authentication, authorization, policies, roles, federation, and security best practices** relevant for the **AWS SAA-C03 exam**.

---

# AWS Identity and Access Management (IAM) — 20 Exam-Level Questions

### 1.

What is the primary purpose of AWS IAM?

A) Manage application deployments  
B) Control authentication and authorization for AWS resources  
C) Monitor application performance  
D) Encrypt AWS data

✅ **Answer:** B  
**Explanation:** AWS IAM enables **secure access control for AWS services and resources**.

---

### 2.

Which IAM component represents a person or application that interacts with AWS?

A) Role  
B) User  
C) Policy  
D) Permission

✅ **Answer:** B

---

### 3.

Which IAM feature allows temporary permissions to access AWS resources?

A) IAM Policies  
B) IAM Roles  
C) IAM Groups  
D) IAM Credentials

✅ **Answer:** B

---

### 4.

Which IAM entity is used to assign permissions to multiple users simultaneously?

A) IAM Group  
B) IAM Role  
C) IAM Policy  
D) IAM Resource

✅ **Answer:** A

---

### 5.

Which IAM policy type is attached directly to an IAM user, group, or role?

A) Resource-based policy  
B) Identity-based policy  
C) Access policy  
D) Security policy

✅ **Answer:** B

---

### 6.

Which IAM policy type is attached directly to a resource such as an S3 bucket?

A) Identity-based policy  
B) Resource-based policy  
C) Managed policy  
D) Inline policy

✅ **Answer:** B

---

### 7.

Which AWS service logs IAM API activity for auditing purposes?

A) Amazon CloudWatch  
B) AWS CloudTrail  
C) AWS Config  
D) AWS Security Hub

✅ **Answer:** B  
API calls are recorded by **AWS CloudTrail**.

---

### 8.

Which IAM best practice improves account security?

A) Use root account for daily tasks  
B) Enable multi-factor authentication (MFA)  
C) Use static credentials everywhere  
D) Disable IAM policies

✅ **Answer:** B

---

### 9.

Which AWS feature allows centralized user authentication for applications?

A) Amazon Cognito  
B) AWS Config  
C) AWS Artifact  
D) AWS Batch

✅ **Answer:** A  
User authentication for applications is handled by **Amazon Cognito**.

---

### 10.

Which IAM concept represents a set of permissions defining allowed or denied actions?

A) Policy  
B) Role  
C) Credential  
D) Session

✅ **Answer:** A

---

### 11.

Which IAM feature allows users to access multiple AWS accounts using a single identity?

A) IAM federation  
B) IAM replication  
C) IAM synchronization  
D) IAM consolidation

✅ **Answer:** A

---

### 12.

Which AWS service allows centralized identity management for multiple AWS accounts?

A) IAM Identity Center  
B) AWS Organizations  
C) AWS Config  
D) AWS Control Tower

✅ **Answer:** A  
This functionality is provided by **AWS IAM Identity Center**.

---

### 13.

Which IAM credential type is recommended for programmatic access?

A) Username and password  
B) Access keys  
C) Security tokens  
D) IAM policies

✅ **Answer:** B

---

### 14.

Which AWS architecture scenario requires IAM roles?

A) Allowing EC2 instances to access S3 without storing credentials  
B) Deploying applications to EC2  
C) Monitoring network traffic  
D) Managing DNS records

✅ **Answer:** A

---

### 15.

Which IAM feature enforces the **principle of least privilege**?

A) Granting all permissions to users  
B) Assigning minimal required permissions  
C) Using root account frequently  
D) Removing all policies

✅ **Answer:** B

---

### 16.

Which IAM credential type is used for temporary access?

A) Access keys  
B) Security tokens  
C) Passwords  
D) Key pairs

✅ **Answer:** B

---

### 17.

Which IAM component defines who can access a specific AWS resource?

A) Policy  
B) Credential  
C) Session  
D) Authentication token

✅ **Answer:** A

---

### 18.

Which AWS feature allows applications running on EC2 to assume roles securely?

A) Instance profile  
B) IAM federation  
C) Security group  
D) Access key

✅ **Answer:** A

---

### 19.

Which AWS service provides monitoring of IAM activities and access patterns?

A) AWS CloudTrail  
B) AWS Security Hub  
C) Amazon CloudWatch  
D) AWS Config

✅ **Answer:** A

---

### 20.

Which statement best describes AWS IAM?

A) A service that manages access to AWS resources using users, roles, and policies  
B) A service that encrypts AWS data  
C) A service that monitors application performance  
D) A service that manages storage resources

✅ **Answer:** A

---

# Key SAA-C03 Concepts to Remember

### IAM Core Components

|Component|Description|
|---|---|
|User|Represents a person or application|
|Group|Collection of users|
|Role|Temporary access permissions|
|Policy|Defines permissions|

---

### IAM Best Practices

- Enable **MFA** for root and users
    
- Use **IAM roles instead of access keys** when possible
    
- Apply **least privilege access**
    
- Rotate credentials regularly
    
- Use **IAM Identity Center for centralized authentication**
    

---

### IAM vs Other Identity Services

|Service|Purpose|
|---|---|
|IAM|Manage access to AWS resources|
|Amazon Cognito|Authentication for applications|
|IAM Identity Center|Single sign-on across accounts|

---

✅ **Important SAA-C03 Exam Tip**

If a question says:

- **"control access to AWS resources"**
    
- **"define permissions using policies"**
    
- **"temporary access using roles"**
    

→ The answer is **AWS IAM**.

---

If you'd like, I can also generate:

- **50 very tricky IAM scenario questions** (IAM vs Cognito vs IAM Identity Center vs Resource Policies).
    
- A **visual AWS authentication & authorization architecture cheat sheet** — extremely useful for solving **SAA-C03 exam security questions quickly**.