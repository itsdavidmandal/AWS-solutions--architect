
[AWS Organizations](../Notes%20-%20by%20topic/AWS%20Organizations.md)

Here are **20 AWS SAA-C03 level practice questions on AWS Organizations**, with the **correct answer shown after each question**. These questions cover **account management, policies, governance, and billing**, which are commonly tested in the **SAA-C03 exam**.

---

# AWS Organizations — Practice Questions (SAA-C03)

---

### 1. What is the primary purpose of **AWS Organizations**?

a) To monitor AWS application performance  
b) To centrally manage multiple AWS accounts  
c) To deploy applications automatically  
d) To analyze AWS billing reports

✅ **Answer:** b) To centrally manage multiple AWS accounts

---

### 2. Which AWS Organizations feature allows consolidated billing across multiple AWS accounts?

a) Central billing manager  
b) Consolidated billing  
c) AWS Cost Explorer integration  
d) Billing policies

✅ **Answer:** b) Consolidated billing

---

### 3. What is the **master account** (now called the management account) in AWS Organizations?

a) The account that manages billing and policies for all member accounts  
b) The account used to deploy EC2 instances  
c) The account with the highest compute capacity  
d) The account that stores backups

✅ **Answer:** a) The account that manages billing and policies for all member accounts

---

### 4. Which AWS Organizations component allows grouping of accounts for policy management?

a) Resource groups  
b) Organizational Units (OUs)  
c) Account clusters  
d) Account policies

✅ **Answer:** b) Organizational Units (OUs)

---

### 5. What type of policy is used in AWS Organizations to restrict what AWS services and actions accounts can use?

a) IAM policies  
b) Service Control Policies (SCPs)  
c) Resource policies  
d) Bucket policies

✅ **Answer:** b) Service Control Policies (SCPs)

---

### 6. What is the main purpose of **Service Control Policies (SCPs)**?

a) To grant permissions to IAM users  
b) To restrict permissions across accounts in an organization  
c) To manage encryption keys  
d) To monitor account activity

✅ **Answer:** b) To restrict permissions across accounts in an organization

---

### 7. Which AWS service allows sharing resources across accounts in AWS Organizations?

a) AWS Resource Access Manager (RAM)  
b) AWS Config  
c) AWS Inspector  
d) AWS Trusted Advisor

✅ **Answer:** a) AWS Resource Access Manager (RAM)

---

### 8. Which AWS service integrates with AWS Organizations to enforce governance policies across accounts?

a) AWS Control Tower  
b) AWS Lambda  
c) AWS DataSync  
d) AWS Batch

✅ **Answer:** a) AWS Control Tower

---

### 9. What happens if an action is allowed by an IAM policy but denied by an SCP?

a) The action is allowed  
b) The action is denied  
c) The action requires MFA  
d) The action requires administrator approval

✅ **Answer:** b) The action is denied

---

### 10. Which AWS Organizations feature allows a company to **combine usage from multiple accounts to receive volume discounts**?

a) Centralized monitoring  
b) Consolidated billing  
c) Cross-account replication  
d) Shared resource billing

✅ **Answer:** b) Consolidated billing

---

### 11. Which AWS service records API activity across all accounts in an AWS Organization?

a) AWS CloudTrail  
b) AWS CloudWatch  
c) AWS Inspector  
d) AWS Trusted Advisor

✅ **Answer:** a) AWS CloudTrail

---

### 12. A company wants to prevent developers from creating resources outside specific AWS Regions. Which feature should they use?

a) IAM policies  
b) Service Control Policies (SCPs)  
c) Security groups  
d) AWS Config rules

✅ **Answer:** b) Service Control Policies (SCPs)

---

### 13. Which AWS Organizations concept represents a **hierarchical grouping of AWS accounts**?

a) Portfolio  
b) Organizational Unit (OU)  
c) Resource group  
d) Account cluster

✅ **Answer:** b) Organizational Unit (OU)

---

### 14. Which AWS Organizations capability allows the management account to **automatically create new accounts**?

a) Account provisioning  
b) AWS Organizations account creation  
c) Automated account generation  
d) Account lifecycle management

✅ **Answer:** b) AWS Organizations account creation

---

### 15. Which AWS service helps enforce security guardrails using AWS Organizations?

a) AWS Control Tower  
b) AWS Inspector  
c) AWS DataSync  
d) AWS Batch

✅ **Answer:** a) AWS Control Tower

---

### 16. Which AWS Organizations feature allows centralized policy management across multiple accounts?

a) Service Control Policies (SCPs)  
b) IAM policies  
c) Resource policies  
d) Security policies

✅ **Answer:** a) Service Control Policies (SCPs)

---

### 17. A company wants to share an Amazon VPC subnet with another account in the same organization. Which AWS feature supports this?

a) VPC sharing via AWS Resource Access Manager (RAM)  
b) VPC replication  
c) VPC peering  
d) Transit Gateway

✅ **Answer:** a) VPC sharing via AWS Resource Access Manager (RAM)

---

### 18. Which AWS Organizations feature helps manage policies across multiple accounts efficiently?

a) Organizational Units  
b) IAM groups  
c) Resource groups  
d) Security groups

✅ **Answer:** a) Organizational Units

---

### 19. Which AWS Organizations capability helps enforce **security and compliance policies across all accounts**?

a) Service Control Policies (SCPs)  
b) IAM roles  
c) Security groups  
d) Network ACLs

✅ **Answer:** a) Service Control Policies (SCPs)

---

### 20. Which of the following best describes **AWS Organizations**?

a) A service that deploys applications across AWS regions  
b) A service for centralized management, governance, and billing of multiple AWS accounts  
c) A monitoring tool for AWS infrastructure  
d) A storage service for enterprise backups

✅ **Answer:** b) A service for centralized management, governance, and billing of multiple AWS accounts

---

# Key AWS Organizations Concepts (SAA-C03)

|Concept|Explanation|
|---|---|
|**Management Account**|The primary account that controls the organization|
|**Member Accounts**|Accounts managed under the organization|
|**Organizational Units (OUs)**|Logical grouping of accounts|
|**Service Control Policies (SCPs)**|Restrict permissions across accounts|
|**Consolidated Billing**|Combined billing across accounts|
|**AWS Resource Access Manager (RAM)**|Share resources across accounts|
|**Integration with Control Tower**|Governance and guardrails|

---

✅ **Important SAA-C03 Exam Scenario**

Typical exam question:

> _A company has multiple AWS accounts and wants to centrally restrict certain services while allowing developers to manage their own resources._

Correct solution → **AWS Organizations + Service Control Policies (SCPs)**

---

If you'd like, I can also generate:

- **20 extremely tricky scenario-based AWS Organizations questions (real exam difficulty)**
    
- **A comparison: Organizations vs Control Tower vs Service Catalog vs IAM**
    
- **A cheat sheet for AWS multi-account architecture (very high SAA-C03 exam value)**.