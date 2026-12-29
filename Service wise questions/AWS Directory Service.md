
[AWS Directory Service](../Notes%20-%20by%20topic/AWS%20Directory%20Service.md)

Here are **20 AWS SAA-C03 level practice questions on AWS Directory Service**, with the **correct answer shown after each question**. These questions cover **identity management, Active Directory integration, authentication, and architecture**, which are relevant for the **SAA-C03 exam**.

---

# AWS Directory Service — Practice Questions (SAA-C03)

---

### 1. What is the primary purpose of **AWS Directory Service**?

a) To store application data  
b) To provide managed directory services for authentication and identity management  
c) To monitor network traffic  
d) To manage AWS billing

✅ **Answer:** b) To provide managed directory services for authentication and identity management

---

### 2. Which AWS Directory Service option provides **fully managed Microsoft Active Directory in AWS**?

a) Simple AD  
b) AWS Managed Microsoft AD  
c) AD Connector  
d) AWS IAM Directory

✅ **Answer:** b) AWS Managed Microsoft AD

---

### 3. Which AWS Directory Service option allows **AWS resources to use an existing on-premises Active Directory without storing directory data in AWS**?

a) Simple AD  
b) AWS Managed Microsoft AD  
c) AD Connector  
d) Amazon Cognito

✅ **Answer:** c) AD Connector

---

### 4. Which AWS Directory Service option is a **low-cost, basic directory compatible with Active Directory**?

a) AWS Managed Microsoft AD  
b) Simple AD  
c) AD Connector  
d) AWS IAM Identity Center

✅ **Answer:** b) Simple AD

---

### 5. Which AWS service provides **centralized user access and authentication across multiple AWS accounts**?

a) AWS IAM  
b) AWS IAM Identity Center  
c) AWS Directory Service  
d) AWS Config

✅ **Answer:** b) AWS IAM Identity Center

---

### 6. Which AWS Directory Service feature enables **single sign-on (SSO) for AWS applications**?

a) AWS IAM  
b) AWS Directory Service integration with IAM Identity Center  
c) AWS Config  
d) AWS CloudTrail

✅ **Answer:** b) AWS Directory Service integration with IAM Identity Center

---

### 7. Which AWS Directory Service option allows **running Active Directory-aware applications in AWS**?

a) AWS Managed Microsoft AD  
b) AD Connector  
c) Simple AD  
d) AWS IAM

✅ **Answer:** a) AWS Managed Microsoft AD

---

### 8. Which AWS service records **API activity related to AWS Directory Service**?

a) AWS CloudTrail  
b) AWS Config  
c) AWS GuardDuty  
d) AWS Inspector

✅ **Answer:** a) AWS CloudTrail

---

### 9. Which AWS Directory Service option acts as a **proxy to redirect authentication requests to an existing on-premises Active Directory**?

a) AWS Managed Microsoft AD  
b) AD Connector  
c) Simple AD  
d) Amazon Cognito

✅ **Answer:** b) AD Connector

---

### 10. Which AWS Directory Service feature allows **Windows EC2 instances to join an Active Directory domain**?

a) Domain Join  
b) Identity Federation  
c) Resource Authorization  
d) Access Control

✅ **Answer:** a) Domain Join

---

### 11. Which AWS Directory Service option is best suited for **large enterprise workloads requiring full Active Directory compatibility**?

a) Simple AD  
b) AD Connector  
c) AWS Managed Microsoft AD  
d) AWS IAM

✅ **Answer:** c) AWS Managed Microsoft AD

---

### 12. Which AWS Directory Service deployment ensures **high availability across multiple Availability Zones**?

a) Multi-AZ directory deployment  
b) Multi-region directory deployment  
c) Distributed directory deployment  
d) Cross-account directory deployment

✅ **Answer:** a) Multi-AZ directory deployment

---

### 13. Which AWS service integrates with AWS Directory Service to enable **authentication for Amazon WorkSpaces users**?

a) Amazon WorkSpaces  
b) AWS Config  
c) AWS Trusted Advisor  
d) AWS Inspector

✅ **Answer:** a) Amazon WorkSpaces

---

### 14. Which AWS Directory Service option allows users to **authenticate to AWS applications using Active Directory credentials**?

a) AWS Managed Microsoft AD  
b) AD Connector  
c) Simple AD  
d) All of the above

✅ **Answer:** d) All of the above

---

### 15. Which AWS Directory Service feature helps organizations **manage identity and access for Windows-based workloads**?

a) Directory integration  
b) IAM policies  
c) Security groups  
d) Network ACLs

✅ **Answer:** a) Directory integration

---

### 16. Which AWS service provides **managed directory services without requiring customers to manage domain controllers**?

a) AWS Directory Service  
b) AWS IAM  
c) AWS Config  
d) AWS Systems Manager

✅ **Answer:** a) AWS Directory Service

---

### 17. Which AWS Directory Service option is most suitable for **connecting AWS resources to an existing on-premises Active Directory environment**?

a) AWS Managed Microsoft AD  
b) Simple AD  
c) AD Connector  
d) AWS IAM

✅ **Answer:** c) AD Connector

---

### 18. Which AWS service allows organizations to **monitor directory-related events and logs**?

a) Amazon CloudWatch  
b) AWS Config  
c) AWS Inspector  
d) AWS Trusted Advisor

✅ **Answer:** a) Amazon CloudWatch

---

### 19. Which AWS Directory Service capability allows **federated authentication with SAML-based identity providers**?

a) Identity federation  
b) Directory authentication  
c) Access federation  
d) Identity authorization

✅ **Answer:** a) Identity federation

---

### 20. Which of the following best describes **AWS Directory Service**?

a) A managed service that enables applications and AWS resources to use Active Directory for authentication and authorization  
b) A database service for storing application data  
c) A monitoring service for AWS infrastructure  
d) A data migration service

✅ **Answer:** a) A managed service that enables applications and AWS resources to use Active Directory for authentication and authorization

---

# Key AWS Directory Service Concepts (SAA-C03)

|Directory Type|Use Case|
|---|---|
|**AWS Managed Microsoft AD**|Fully managed Microsoft Active Directory|
|**AD Connector**|Proxy to existing on-premises AD|
|**Simple AD**|Low-cost basic directory|

---

# Important SAA-C03 Exam Scenarios

|Scenario|Correct Solution|
|---|---|
|Use existing on-premises Active Directory|**AD Connector**|
|Fully managed Active Directory in AWS|**AWS Managed Microsoft AD**|
|Low-cost directory for small apps|**Simple AD**|
|SSO for AWS accounts|**IAM Identity Center**|

---

If you'd like, I can also generate:

- **20 extremely tricky identity & access questions** (IAM vs Directory Service vs Cognito vs IAM Identity Center)
    
- **A full AWS authentication services comparison table**
    
- **An IAM & identity architecture cheat sheet** (very high exam weight in SAA-C03).