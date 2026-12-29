[AWS Config](../Notes%20-%20by%20topic/AWS%20Config.md)

Here are **20 AWS SAA-C03–level questions on AWS Config**, covering **resource configuration monitoring, compliance auditing, architecture, integrations, and best practices**.

---

# AWS Config – SAA-C03 Practice Questions

---

### 1. What is the primary purpose of AWS Config?

A) Monitoring application performance  
B) Recording and evaluating configuration changes of AWS resources  
C) Encrypting data stored in S3  
D) Detecting DDoS attacks

✅ **Correct Answer:** B  
**Explanation:** AWS Config is a service that **tracks configuration changes to AWS resources and evaluates them against compliance rules**.

---

### 2. What type of information does AWS Config record?

A) Resource configuration history  
B) Resource relationships  
C) Configuration changes over time  
D) All of the above

✅ **Correct Answer:** D

---

### 3. Where does AWS Config store configuration snapshots and history?

A) Amazon S3  
B) Amazon DynamoDB  
C) Amazon EFS  
D) Amazon Aurora

✅ **Correct Answer:** A

---

### 4. Which AWS service records API calls related to AWS Config operations?

A) AWS CloudTrail  
B) Amazon CloudWatch  
C) AWS Inspector  
D) AWS Glue

✅ **Correct Answer:** A

---

### 5. Which AWS Config feature allows checking whether AWS resources comply with organizational policies?

A) Config Rules  
B) Lifecycle Policies  
C) Routing Policies  
D) IAM Policies

✅ **Correct Answer:** A

---

### 6. Which type of AWS Config rule is provided by AWS out of the box?

A) Managed Rules  
B) Custom Rules  
C) Compliance Rules  
D) Security Rules

✅ **Correct Answer:** A

---

### 7. Which AWS service is used to create **custom AWS Config rules**?

A) AWS Lambda  
B) Amazon Athena  
C) Amazon Redshift  
D) AWS Batch

✅ **Correct Answer:** A

---

### 8. Which AWS service can aggregate compliance findings from AWS Config and other security services?

A) AWS Security Hub  
B) Amazon S3  
C) AWS Glue  
D) Amazon Athena

✅ **Correct Answer:** A

---

### 9. Which AWS feature allows collecting configuration data from multiple AWS accounts?

A) AWS Config Aggregators  
B) AWS Organizations Rules  
C) AWS Config Policies  
D) Cross-Account Snapshots

✅ **Correct Answer:** A

---

### 10. A company wants to ensure that all S3 buckets have encryption enabled. Which AWS Config feature should they use?

A) Config Rule  
B) Lifecycle Policy  
C) Route Policy  
D) Network Policy

✅ **Correct Answer:** A

---

### 11. Which AWS service monitors AWS Config metrics and alerts?

A) Amazon CloudWatch  
B) AWS Batch  
C) Amazon Athena  
D) AWS Glue

✅ **Correct Answer:** A

---

### 12. What is a **configuration item** in AWS Config?

A) A record of the configuration state of a resource at a specific point in time  
B) A configuration file stored in S3  
C) A Lambda function configuration  
D) A network routing rule

✅ **Correct Answer:** A

---

### 13. Which AWS feature allows automated remediation of non-compliant resources detected by AWS Config?

A) AWS Systems Manager Automation  
B) Amazon Athena  
C) AWS Glue  
D) AWS Batch

✅ **Correct Answer:** A

---

### 14. Which AWS service helps enforce compliance policies across multiple accounts using AWS Config?

A) AWS Organizations  
B) AWS Shield  
C) Amazon GuardDuty  
D) AWS Inspector

✅ **Correct Answer:** A

---

### 15. Which AWS Config feature captures the relationships between resources?

A) Resource Relationship Mapping  
B) Resource Graph  
C) Configuration Snapshots  
D) Dependency Mapping

✅ **Correct Answer:** B

---

### 16. Which AWS service allows querying AWS Config data using SQL?

A) Amazon Athena  
B) Amazon DynamoDB  
C) Amazon Neptune  
D) Amazon Aurora

✅ **Correct Answer:** A

---

### 17. Which AWS Config feature periodically records the configuration of AWS resources?

A) Configuration Snapshots  
B) Lifecycle Policies  
C) Routing Policies  
D) Security Policies

✅ **Correct Answer:** A

---

### 18. A company wants to track changes to security group rules over time. Which service should they use?

A) AWS Config  
B) AWS Shield  
C) AWS Firewall Manager  
D) AWS Inspector

✅ **Correct Answer:** A

---

### 19. Which AWS service detects vulnerabilities, while AWS Config focuses on configuration compliance?

A) Amazon Inspector  
B) Amazon GuardDuty  
C) Amazon Macie  
D) AWS WAF

✅ **Correct Answer:** A

---

### 20. Which architecture best represents a compliance monitoring workflow using AWS Config?

A) AWS Resources → Config Recording → Config Rules → Compliance Evaluation → Remediation  
B) EC2 → DynamoDB → Route 53  
C) Lambda → S3 → CloudFront  
D) API Gateway → Lambda → Redshift

✅ **Correct Answer:** A

---

✅ These questions cover **important AWS Config topics for SAA-C03**, including:

- Configuration monitoring
    
- Compliance rules
    
- Configuration history and snapshots
    
- Resource relationship mapping
    
- Multi-account aggregation
    
- Integration with Lambda and Security Hub
    
- Automated remediation
    

---

💡 **Very Important SAA-C03 Security Comparison**

|Service|Purpose|
|---|---|
|**AWS Config**|Track resource configuration changes and compliance|
|**AWS CloudTrail**|Record API activity|
|**Amazon Inspector**|Vulnerability scanning|
|**Amazon GuardDuty**|Threat detection|
|**AWS Security Hub**|Centralized security dashboard|

---

If you'd like, I can also generate:

- **40 extremely difficult AWS security scenario questions (real SAA exam difficulty)**
    
- **A full AWS security architecture cheat sheet**
    
- **The 30 most common AWS security traps in the SAA-C03 exam.**