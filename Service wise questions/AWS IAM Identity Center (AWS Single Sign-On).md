
[AWS IAM Identity Center (AWS Single Sign-On)](../Notes%20-%20by%20topic/AWS%20IAM%20Identity%20Center%20(AWS%20Single%20Sign-On).md)

Here are **20 AWS SAA-C03 level questions** focused on **AWS IAM Identity Center**.  
These questions cover **single sign-on (SSO), identity federation, multi-account access, and integrations with AWS Organizations** relevant for the **AWS SAA-C03 exam**.

---

# AWS IAM Identity Center (AWS Single Sign-On) — 20 Exam-Level Questions

### 1.

What is the primary purpose of AWS IAM Identity Center?

A) Manage encryption keys  
B) Provide centralized authentication and single sign-on for multiple AWS accounts and applications  
C) Monitor network traffic  
D) Deploy containerized applications

✅ **Answer:** B  
**Explanation:** IAM Identity Center enables **centralized user authentication and access management across multiple AWS accounts and applications**.

---

### 2.

Which AWS service integrates directly with IAM Identity Center to manage multi-account access?

A) AWS Organizations  
B) AWS Config  
C) AWS CloudTrail  
D) AWS Systems Manager

✅ **Answer:** A  
Integration with **AWS Organizations** enables centralized account management.

---

### 3.

Which authentication method does IAM Identity Center provide for accessing multiple AWS accounts?

A) Federation-based login  
B) Access key authentication  
C) Static credentials  
D) Direct root login

✅ **Answer:** A

---

### 4.

Which type of applications can IAM Identity Center integrate with?

A) AWS applications  
B) SaaS applications  
C) Custom SAML-enabled applications  
D) All of the above

✅ **Answer:** D

---

### 5.

Which identity provider protocol does IAM Identity Center commonly support for federation?

A) OAuth  
B) SAML 2.0  
C) FTP  
D) SNMP

✅ **Answer:** B

---

### 6.

Which AWS service provides identity management for applications and mobile users, unlike IAM Identity Center?

A) Amazon Cognito  
B) AWS CloudTrail  
C) AWS Config  
D) AWS Artifact

✅ **Answer:** A  
Application authentication is handled by **Amazon Cognito**.

---

### 7.

Which IAM Identity Center feature allows centralized management of permissions across AWS accounts?

A) Permission sets  
B) IAM groups  
C) Access policies  
D) Security tokens

✅ **Answer:** A

---

### 8.

Which AWS component represents a collection of permissions assigned to users through IAM Identity Center?

A) Permission set  
B) Access group  
C) Identity group  
D) Resource policy

✅ **Answer:** A

---

### 9.

Which external identity providers can integrate with IAM Identity Center?

A) Microsoft Active Directory  
B) Okta  
C) Azure AD  
D) All of the above

✅ **Answer:** D

---

### 10.

Which AWS directory service can be integrated with IAM Identity Center?

A) AWS Managed Microsoft AD  
B) AWS Simple AD  
C) AD Connector  
D) All of the above

✅ **Answer:** D

---

### 11.

Which authentication benefit does IAM Identity Center provide for users?

A) Multiple passwords per account  
B) Single login across multiple AWS accounts  
C) Permanent credentials  
D) Static access keys

✅ **Answer:** B

---

### 12.

Which AWS architecture scenario requires IAM Identity Center?

A) Managing user access across dozens of AWS accounts  
B) Hosting static websites  
C) Encrypting S3 buckets  
D) Monitoring CPU usage

✅ **Answer:** A

---

### 13.

Which AWS feature allows assigning users to multiple AWS accounts using IAM Identity Center?

A) Account assignments  
B) Access roles  
C) Resource groups  
D) Federation groups

✅ **Answer:** A

---

### 14.

Which AWS service records login events performed through IAM Identity Center?

A) AWS CloudTrail  
B) AWS Config  
C) AWS Inspector  
D) AWS Artifact

✅ **Answer:** A  
Authentication activity is logged by **AWS CloudTrail**.

---

### 15.

Which AWS service can be used alongside IAM Identity Center for **multi-account governance**?

A) AWS Control Tower  
B) AWS Batch  
C) AWS Glue  
D) AWS DataSync

✅ **Answer:** A  
Multi-account governance is often handled by **AWS Control Tower**.

---

### 16.

Which IAM Identity Center feature allows grouping users for easier permission assignment?

A) Identity store groups  
B) Permission sets  
C) Resource policies  
D) Access keys

✅ **Answer:** A

---

### 17.

Which AWS feature allows users to access AWS Management Console and CLI using IAM Identity Center?

A) Federated access  
B) Static credentials  
C) IAM policies  
D) Access tokens

✅ **Answer:** A

---

### 18.

Which AWS service is responsible for managing access to AWS resources using users, groups, and roles?

A) AWS IAM  
B) AWS Security Hub  
C) AWS GuardDuty  
D) AWS Config

✅ **Answer:** A  
Access control is provided by **AWS Identity and Access Management**.

---

### 19.

Which benefit does IAM Identity Center provide for large organizations?

A) Centralized identity management  
B) Simplified access to multiple AWS accounts  
C) Integration with enterprise identity providers  
D) All of the above

✅ **Answer:** D

---

### 20.

Which statement best describes AWS IAM Identity Center?

A) A centralized service providing single sign-on access to multiple AWS accounts and applications  
B) A service that encrypts AWS data  
C) A service that monitors network traffic  
D) A service that manages database replication

✅ **Answer:** A

---

# Key SAA-C03 Concepts to Remember

### IAM Identity Center Core Components

|Component|Purpose|
|---|---|
|Identity Store|User and group management|
|Permission Sets|Define access permissions|
|Account Assignments|Grant access to AWS accounts|
|SSO Portal|Single login interface|

---

### IAM Identity Center Integrations

|Service|Role|
|---|---|
|AWS Organizations|Multi-account access management|
|AWS IAM|Underlying access control|
|AWS Directory Service|Active Directory integration|

---

### Typical Use Cases

- Multi-account AWS environments
    
- Enterprise identity federation
    
- Centralized access management
    
- Single sign-on for AWS and SaaS applications
    

---

✅ **Important SAA-C03 Exam Tip**

If a question says:

- **"single sign-on across multiple AWS accounts"**
    
- **"centralized identity management with enterprise identity provider"**
    
- **"access AWS accounts through a unified login portal"**
    

→ The answer is **AWS IAM Identity Center**.

---

If you'd like, I can also generate:

- **40 very tricky AWS identity scenario questions** (IAM vs Cognito vs IAM Identity Center vs Directory Service).
    
- A **visual AWS authentication architecture cheat sheet** — extremely useful for solving **SAA-C03 security questions quickly**.