
[Amazon Inspector](../Notes%20-%20by%20topic/Amazon%20Inspector.md)

Here are **20 AWS SAA-C03–level questions on Amazon Inspector**, covering **security scanning, vulnerability assessment, integrations, and best practices**.

---

# Amazon Inspector – SAA-C03 Practice Questions

---

### 1. What is the primary purpose of Amazon Inspector?

A) Monitoring application logs  
B) Assessing vulnerabilities and security exposures in AWS workloads  
C) Managing DNS records  
D) Encrypting data stored in S3

✅ **Correct Answer:** B  
**Explanation:** Amazon Inspector is a **vulnerability management service** that continuously scans AWS workloads for software vulnerabilities and unintended network exposure.

---

### 2. Which AWS resource types can Amazon Inspector scan? (Choose two)

A) Amazon EC2 instances  
B) Container images in Amazon ECR  
C) Amazon S3 buckets  
D) Amazon DynamoDB tables

✅ **Correct Answers:** A, B

---

### 3. What type of vulnerabilities does Amazon Inspector detect in EC2 instances?

A) Network exposure issues  
B) Software vulnerabilities  
C) Missing patches  
D) All of the above

✅ **Correct Answer:** D

---

### 4. Which AWS service provides vulnerability intelligence that Amazon Inspector uses to identify security issues?

A) AWS Security Hub  
B) Common Vulnerabilities and Exposures (CVE) database  
C) Amazon GuardDuty  
D) AWS Config

✅ **Correct Answer:** B

---

### 5. Which AWS service can aggregate findings from Amazon Inspector and other security services?

A) AWS Security Hub  
B) AWS CloudTrail  
C) AWS Config  
D) Amazon Athena

✅ **Correct Answer:** A

---

### 6. Which AWS service records API calls made to Amazon Inspector for auditing?

A) AWS CloudTrail  
B) Amazon CloudWatch  
C) AWS Systems Manager  
D) AWS Batch

✅ **Correct Answer:** A

---

### 7. How does Amazon Inspector identify software vulnerabilities in EC2 instances?

A) By scanning installed software packages and comparing them to known CVEs  
B) By scanning network ports only  
C) By monitoring CPU utilization  
D) By scanning application logs

✅ **Correct Answer:** A

---

### 8. Which AWS service must be enabled to allow Amazon Inspector to scan EC2 instances?

A) AWS Systems Manager (SSM) Agent  
B) AWS CloudFormation  
C) AWS Elastic Beanstalk  
D) Amazon CloudFront

✅ **Correct Answer:** A

---

### 9. Which Amazon Inspector feature continuously scans container images for vulnerabilities?

A) Container Image Scanning  
B) Network Exposure Detection  
C) Instance Profiling  
D) Security Graph Analysis

✅ **Correct Answer:** A

---

### 10. Which AWS service stores container images that Amazon Inspector can scan?

A) Amazon ECR  
B) Amazon ECS  
C) Amazon S3  
D) AWS Batch

✅ **Correct Answer:** A

---

### 11. Which type of finding might Amazon Inspector generate for EC2 instances?

A) Unpatched operating system vulnerability  
B) Open security group allowing internet access  
C) Vulnerable software library  
D) All of the above

✅ **Correct Answer:** D

---

### 12. Which AWS service allows automated remediation of vulnerabilities detected by Amazon Inspector?

A) AWS Systems Manager  
B) Amazon Redshift  
C) AWS Glue  
D) Amazon EMR

✅ **Correct Answer:** A

---

### 13. A company wants to receive alerts when Amazon Inspector identifies critical vulnerabilities. Which AWS service should be used?

A) Amazon CloudWatch  
B) Amazon SNS  
C) AWS Lambda  
D) Amazon SQS

✅ **Correct Answer:** B

---

### 14. Which AWS service helps visualize and prioritize security findings across multiple accounts including Amazon Inspector findings?

A) AWS Security Hub  
B) AWS Firewall Manager  
C) Amazon Detective  
D) AWS Shield

✅ **Correct Answer:** A

---

### 15. What type of scanning does Amazon Inspector perform by default in its modern version?

A) Continuous scanning  
B) Manual scanning only  
C) Weekly scanning  
D) Monthly scanning

✅ **Correct Answer:** A

---

### 16. Which AWS service can store Inspector findings for long-term analysis?

A) Amazon S3  
B) Amazon DynamoDB  
C) Amazon Aurora  
D) Amazon Neptune

✅ **Correct Answer:** A

---

### 17. Which AWS service can detect suspicious activity, while Amazon Inspector focuses on vulnerability assessment?

A) Amazon GuardDuty  
B) AWS Config  
C) AWS CloudTrail  
D) AWS WAF

✅ **Correct Answer:** A

---

### 18. A company wants to automatically patch vulnerabilities discovered by Amazon Inspector. Which AWS service should they use?

A) AWS Systems Manager Patch Manager  
B) Amazon RDS  
C) AWS Batch  
D) AWS Glue

✅ **Correct Answer:** A

---

### 19. Which AWS resource metadata does Amazon Inspector analyze to detect unintended network exposure?

A) Security Groups and Network Configuration  
B) S3 Lifecycle Rules  
C) IAM Password Policies  
D) DynamoDB Indexes

✅ **Correct Answer:** A

---

### 20. Which architecture best represents a vulnerability management workflow using Amazon Inspector?

A) EC2 / ECR → Inspector Scan → Findings → Security Hub → Remediation via Systems Manager  
B) EC2 → DynamoDB → Route 53  
C) API Gateway → Lambda → S3  
D) CloudFront → SNS → EC2

✅ **Correct Answer:** A

---

✅ These questions cover **important SAA-C03 topics related to Amazon Inspector**, including:

- EC2 vulnerability scanning
    
- Container image scanning for ECR
    
- CVE vulnerability detection
    
- Continuous security scanning
    
- Integration with Security Hub and Systems Manager
    
- Network exposure detection
    

---

💡 **Very Important SAA-C03 Security Comparison**

|Service|Purpose|
|---|---|
|**Amazon Inspector**|Vulnerability scanning for EC2 and containers|
|**Amazon GuardDuty**|Threat detection using ML|
|**Amazon Detective**|Investigating security findings|
|**AWS Security Hub**|Central security dashboard|
|**AWS Config**|Resource configuration compliance|

---

If you want, I can also give you:

- **30 extremely difficult AWS security questions (SAA exam style)**
    
- **A full AWS security services architecture cheat sheet**
    
- **The top 25 AWS security traps that appear in SAA-C03 exams.**