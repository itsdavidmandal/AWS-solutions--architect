
[AWS waf](../Notes%20-%20by%20topic/AWS%20waf.md)

Here are **20 AWS SAA-C03–level questions on AWS WAF**, covering **web security, rule configuration, architecture, integrations, and best practices**.

---

# AWS WAF – SAA-C03 Practice Questions

---

### 1. What is the primary purpose of AWS WAF?

A) Detecting malware in EC2 instances  
B) Protecting web applications from common web exploits  
C) Encrypting network traffic  
D) Monitoring API logs

✅ **Correct Answer:** B  
**Explanation:** AWS WAF (Web Application Firewall) helps protect web applications from common threats such as **SQL injection, cross-site scripting (XSS), and malicious bots**.

---

### 2. Which AWS services can AWS WAF be directly associated with? (Choose two)

A) Amazon CloudFront  
B) Application Load Balancer (ALB)  
C) Amazon DynamoDB  
D) Amazon EBS

✅ **Correct Answers:** A, B

---

### 3. Which AWS service allows centralized management of AWS WAF rules across multiple AWS accounts?

A) AWS Firewall Manager  
B) AWS Config  
C) AWS GuardDuty  
D) AWS Systems Manager

✅ **Correct Answer:** A

---

### 4. What is the main component used in AWS WAF to inspect incoming web requests?

A) Security Groups  
B) Web ACL  
C) IAM Policies  
D) Route Tables

✅ **Correct Answer:** B

---

### 5. What does a **Web ACL (Access Control List)** do in AWS WAF?

A) Defines rules to allow, block, or count web requests  
B) Encrypts web traffic  
C) Routes requests to EC2 instances  
D) Monitors DNS queries

✅ **Correct Answer:** A

---

### 6. Which type of attack can AWS WAF help mitigate?

A) SQL Injection  
B) Cross-Site Scripting (XSS)  
C) HTTP Flood Attacks  
D) All of the above

✅ **Correct Answer:** D

---

### 7. Which AWS service provides protection against large-scale DDoS attacks and works with AWS WAF?

A) AWS Shield  
B) Amazon Inspector  
C) AWS Config  
D) AWS Glue

✅ **Correct Answer:** A

---

### 8. What is a **rule** in AWS WAF?

A) A DNS configuration  
B) A condition used to inspect web requests  
C) A VPC routing entry  
D) A Lambda trigger

✅ **Correct Answer:** B

---

### 9. Which AWS WAF feature allows grouping multiple rules together for reuse?

A) Rule Group  
B) Web ACL  
C) Policy Set  
D) Rule Template

✅ **Correct Answer:** A

---

### 10. Which AWS WAF feature allows monitoring traffic without blocking it?

A) Count Mode  
B) Block Mode  
C) Allow Mode  
D) Inspect Mode

✅ **Correct Answer:** A

---

### 11. Which AWS WAF feature protects applications from abusive IP addresses?

A) IP Match Conditions  
B) Route Tables  
C) Security Groups  
D) IAM Policies

✅ **Correct Answer:** A

---

### 12. Which AWS WAF capability helps block traffic from specific countries?

A) Geographic Match Conditions  
B) DNS Filtering  
C) Network Firewall Rules  
D) IAM Authorization

✅ **Correct Answer:** A

---

### 13. Which AWS service allows analyzing AWS WAF logs using SQL queries?

A) Amazon Athena  
B) Amazon Redshift  
C) AWS Glue  
D) Amazon EMR

✅ **Correct Answer:** A

---

### 14. Which AWS service stores AWS WAF logs for analysis?

A) Amazon S3  
B) Amazon DynamoDB  
C) Amazon Aurora  
D) Amazon Neptune

✅ **Correct Answer:** A

---

### 15. A company wants to block requests containing malicious patterns in HTTP headers. Which AWS WAF feature should be used?

A) String Match Condition  
B) Security Group Rule  
C) IAM Policy  
D) VPC Route Rule

✅ **Correct Answer:** A

---

### 16. Which AWS service monitors metrics related to AWS WAF activity?

A) Amazon CloudWatch  
B) AWS Systems Manager  
C) AWS Inspector  
D) Amazon Redshift

✅ **Correct Answer:** A

---

### 17. Which AWS service records API calls related to AWS WAF for auditing?

A) AWS CloudTrail  
B) Amazon Athena  
C) AWS Config  
D) AWS Glue

✅ **Correct Answer:** A

---

### 18. Which AWS WAF feature protects applications from automated bots?

A) AWS WAF Bot Control  
B) AWS Shield Standard  
C) AWS Firewall Manager  
D) AWS GuardDuty

✅ **Correct Answer:** A

---

### 19. A company wants to limit the number of requests from a single IP address. Which AWS WAF feature should be used?

A) Rate-Based Rules  
B) Security Groups  
C) Network ACLs  
D) IAM Policies

✅ **Correct Answer:** A

---

### 20. Which architecture best represents a typical AWS WAF deployment?

A) User → CloudFront / ALB → WAF Web ACL → Backend Application  
B) User → Route 53 → DynamoDB  
C) User → EC2 → S3  
D) User → SQS → Lambda

✅ **Correct Answer:** A

---

✅ These questions cover **important AWS WAF topics for SAA-C03**, including:

- Web ACLs and rules
    
- Rate limiting and IP blocking
    
- SQL injection and XSS protection
    
- Integration with CloudFront and ALB
    
- Logging and monitoring
    
- Bot protection and geographic filtering
    

---

💡 **Very Important SAA-C03 Security Comparison**

|Service|Purpose|
|---|---|
|**AWS WAF**|Protect web applications from HTTP exploits|
|**AWS Shield**|Protect against DDoS attacks|
|**AWS Firewall Manager**|Centralized firewall policy management|
|**AWS Network Firewall**|VPC-level traffic filtering|

---

If you'd like, I can also generate:

- **30 extremely difficult AWS security scenario questions (SAA exam level)**
    
- **A full AWS security architecture cheat sheet**
    
- **The 20 most common AWS security exam traps for SAA-C03.**