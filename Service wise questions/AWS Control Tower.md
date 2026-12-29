
[Control Tower](../Notes%20-%20by%20topic/Control%20Tower.md)

Here are **20 AWS SAA-C03–level questions on AWS Control Tower**, covering **multi-account governance, landing zones, guardrails, integrations, and best practices**.

---

# AWS Control Tower – SAA-C03 Practice Questions

---

### 1. What is the primary purpose of AWS Control Tower?

A) Managing container clusters  
B) Setting up and governing secure multi-account AWS environments  
C) Hosting serverless applications  
D) Monitoring application logs

✅ **Correct Answer:** B  
**Explanation:** AWS Control Tower provides a **simple way to set up and govern a secure multi-account AWS environment based on AWS best practices**.

---

### 2. Which AWS service does AWS Control Tower use to manage multiple AWS accounts?

A) AWS Organizations  
B) Amazon Route 53  
C) AWS Direct Connect  
D) Amazon CloudFront

✅ **Correct Answer:** A

---

### 3. What is a **landing zone** in AWS Control Tower?

A) A region used for data storage  
B) A preconfigured multi-account AWS environment with security and governance controls  
C) A deployment environment for containers  
D) A DNS routing configuration

✅ **Correct Answer:** B

---

### 4. Which AWS feature in Control Tower enforces governance policies across accounts?

A) Guardrails  
B) Resource Policies  
C) Routing Policies  
D) Lifecycle Rules

✅ **Correct Answer:** A

---

### 5. Which type of guardrail prevents actions that violate governance policies?

A) Preventive Guardrail  
B) Detective Guardrail  
C) Monitoring Guardrail  
D) Security Guardrail

✅ **Correct Answer:** A

---

### 6. Which type of guardrail detects violations of governance policies?

A) Preventive Guardrail  
B) Detective Guardrail  
C) Reactive Guardrail  
D) Audit Guardrail

✅ **Correct Answer:** B

---

### 7. Which AWS service is used by Control Tower to implement detective guardrails?

A) AWS Config  
B) AWS WAF  
C) AWS Shield  
D) Amazon Athena

✅ **Correct Answer:** A

---

### 8. Which AWS service provides identity and access management across multiple accounts in AWS Control Tower?

A) AWS IAM Identity Center (AWS Single Sign-On)  
B) AWS Shield  
C) AWS Inspector  
D) Amazon Macie

✅ **Correct Answer:** A

---

### 9. Which AWS service records account activity across the Control Tower environment?

A) AWS CloudTrail  
B) AWS Batch  
C) AWS Glue  
D) Amazon Redshift

✅ **Correct Answer:** A

---

### 10. Which AWS service helps aggregate logs from multiple accounts in AWS Control Tower?

A) Amazon S3  
B) Amazon DynamoDB  
C) Amazon Aurora  
D) Amazon Neptune

✅ **Correct Answer:** A

---

### 11. What is the purpose of the **Account Factory** in AWS Control Tower?

A) Creating new AWS accounts with predefined configurations  
B) Deploying container applications  
C) Running serverless workflows  
D) Managing database clusters

✅ **Correct Answer:** A

---

### 12. Which AWS service helps automate account provisioning in Control Tower’s Account Factory?

A) AWS Service Catalog  
B) Amazon Athena  
C) AWS Glue  
D) AWS Batch

✅ **Correct Answer:** A

---

### 13. Which AWS service stores logs for auditing across Control Tower environments?

A) Amazon S3  
B) Amazon DynamoDB  
C) Amazon Aurora  
D) Amazon EFS

✅ **Correct Answer:** A

---

### 14. Which AWS Control Tower feature ensures centralized logging for compliance and auditing?

A) Log Archive Account  
B) Audit Account  
C) Security Account  
D) Backup Account

✅ **Correct Answer:** A

---

### 15. Which AWS Control Tower account is responsible for security monitoring and compliance checks?

A) Audit Account  
B) Log Archive Account  
C) Management Account  
D) Deployment Account

✅ **Correct Answer:** A

---

### 16. Which AWS service helps enforce security baselines in Control Tower environments?

A) AWS Organizations Service Control Policies (SCPs)  
B) AWS Glue Policies  
C) Amazon SQS Policies  
D) Route 53 Policies

✅ **Correct Answer:** A

---

### 17. Which architecture best represents AWS Control Tower governance?

A) Management Account → AWS Organizations → Guardrails → Multiple Member Accounts  
B) EC2 → DynamoDB → Route 53  
C) Lambda → S3 → CloudFront  
D) API Gateway → Lambda → Redshift

✅ **Correct Answer:** A

---

### 18. Which AWS service helps manage configuration compliance across Control Tower accounts?

A) AWS Config  
B) Amazon Athena  
C) AWS Glue  
D) AWS Batch

✅ **Correct Answer:** A

---

### 19. Which scenario best fits AWS Control Tower usage?

A) Managing a single EC2 instance  
B) Governing hundreds of AWS accounts in an enterprise environment  
C) Hosting container applications  
D) Running serverless workflows

✅ **Correct Answer:** B

---

### 20. Which AWS Control Tower feature allows centralized security and compliance monitoring?

A) Dashboard and Governance Reports  
B) Lifecycle Policies  
C) DNS Monitoring  
D) Storage Gateway

✅ **Correct Answer:** A

---

✅ These questions cover **important AWS Control Tower topics for SAA-C03**, including:

- Landing zones
    
- Guardrails (preventive vs detective)
    
- AWS Organizations integration
    
- Account Factory provisioning
    
- Centralized logging and auditing
    
- Governance and compliance management
    

---

💡 **Very Important SAA-C03 Multi-Account Governance Comparison**

|Service|Purpose|
|---|---|
|**AWS Control Tower**|Set up and govern multi-account environments|
|**AWS Organizations**|Manage multiple AWS accounts|
|**AWS Config**|Monitor resource compliance|
|**AWS CloudTrail**|Record API activity|
|**AWS IAM Identity Center**|Centralized authentication|

---

If you want, I can also generate:

- **40 extremely difficult AWS governance scenario questions (real SAA exam difficulty)**
    
- **A full AWS multi-account architecture cheat sheet**
    
- **The 25 most common Control Tower traps in the SAA-C03 exam.**