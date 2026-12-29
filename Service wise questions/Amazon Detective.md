
[Amazon Detective](../Notes%20-%20by%20topic/Amazon%20Detective.md)

Here are **20 AWS SAA-C03–level questions on Amazon Detective**, covering **security investigation, integrations, architecture, and best practices**.

---

# Amazon Detective – SAA-C03 Practice Questions

---

### 1. What is the primary purpose of Amazon Detective?

A) To block malicious traffic  
B) To analyze and investigate security findings and suspicious activities  
C) To scan EC2 instances for vulnerabilities  
D) To encrypt data in S3

✅ **Correct Answer:** B  
**Explanation:** Amazon Detective helps security teams **investigate and analyze potential security issues using machine learning, graph analysis, and aggregated log data**.

---

### 2. Which AWS services provide the primary data sources for Amazon Detective? (Choose two)

A) AWS CloudTrail  
B) Amazon VPC Flow Logs  
C) Amazon RDS Logs  
D) AWS Glue Logs

✅ **Correct Answers:** A, B

---

### 3. Which AWS service commonly integrates with Amazon Detective to investigate security findings?

A) Amazon GuardDuty  
B) AWS CloudFormation  
C) Amazon SQS  
D) AWS Batch

✅ **Correct Answer:** A

---

### 4. What type of analysis model does Amazon Detective use to investigate relationships between resources and activities?

A) Relational Database Model  
B) Graph-Based Analysis  
C) Columnar Data Model  
D) Object Storage Model

✅ **Correct Answer:** B

---

### 5. Which type of AWS activity can Amazon Detective help investigate?

A) Suspicious API calls  
B) Unauthorized network traffic  
C) Abnormal user behavior  
D) All of the above

✅ **Correct Answer:** D

---

### 6. Which AWS service generates findings that can be analyzed in Amazon Detective?

A) Amazon GuardDuty  
B) AWS Config  
C) AWS Systems Manager  
D) Amazon EMR

✅ **Correct Answer:** A

---

### 7. What is the main benefit of Amazon Detective compared to manual log analysis?

A) It automatically organizes and visualizes security data  
B) It blocks malicious IP addresses  
C) It encrypts network traffic  
D) It manages IAM policies

✅ **Correct Answer:** A

---

### 8. Which AWS service records API activity used by Amazon Detective for investigation?

A) AWS CloudTrail  
B) Amazon S3  
C) AWS Glue  
D) Amazon RDS

✅ **Correct Answer:** A

---

### 9. Which AWS logging service provides network-level traffic information used by Amazon Detective?

A) Amazon VPC Flow Logs  
B) Amazon CloudFront Logs  
C) Amazon S3 Access Logs  
D) AWS Config Logs

✅ **Correct Answer:** A

---

### 10. What type of entities can Amazon Detective analyze in its investigation graphs?

A) AWS accounts  
B) IAM users and roles  
C) EC2 instances  
D) All of the above

✅ **Correct Answer:** D

---

### 11. Which feature allows Amazon Detective to identify suspicious patterns in large volumes of security data?

A) Machine Learning Analysis  
B) Manual Log Parsing  
C) Batch Processing  
D) DNS Resolution

✅ **Correct Answer:** A

---

### 12. A security team wants to understand how an attacker moved laterally within their AWS environment. Which service can help visualize relationships between resources?

A) Amazon Detective  
B) AWS Config  
C) AWS Systems Manager  
D) AWS Glue

✅ **Correct Answer:** A

---

### 13. Which AWS service is primarily responsible for detecting threats, while Amazon Detective focuses on investigating them?

A) AWS GuardDuty  
B) AWS WAF  
C) AWS Shield  
D) AWS Firewall Manager

✅ **Correct Answer:** A

---

### 14. Which AWS service monitors infrastructure configuration changes but is different from Amazon Detective?

A) AWS Config  
B) Amazon Inspector  
C) AWS CloudTrail  
D) AWS X-Ray

✅ **Correct Answer:** A

---

### 15. Which AWS service can store long-term log data used in security investigations alongside Amazon Detective?

A) Amazon S3  
B) Amazon DynamoDB  
C) Amazon Aurora  
D) Amazon EFS

✅ **Correct Answer:** A

---

### 16. Which AWS service monitors API usage patterns and integrates with Amazon Detective for investigations?

A) AWS CloudTrail  
B) AWS Batch  
C) Amazon Athena  
D) AWS Glue

✅ **Correct Answer:** A

---

### 17. Which feature allows Amazon Detective to display the timeline of suspicious activities?

A) Behavior Graph Timeline  
B) DNS Graph Mapping  
C) Network Routing Timeline  
D) Lambda Event Viewer

✅ **Correct Answer:** A

---

### 18. A company detects suspicious EC2 instance activity using Amazon GuardDuty. Which service should be used next to investigate the relationships between involved resources?

A) Amazon Detective  
B) AWS Shield  
C) AWS Config  
D) AWS Firewall Manager

✅ **Correct Answer:** A

---

### 19. Which AWS service can monitor metrics related to Detective usage and operations?

A) Amazon CloudWatch  
B) AWS Batch  
C) AWS Glue  
D) Amazon EMR

✅ **Correct Answer:** A

---

### 20. Which architecture best represents a security investigation workflow involving Amazon Detective?

A) GuardDuty → Detective → Investigation Visualization → Security Response  
B) S3 → Lambda → DynamoDB  
C) EC2 → CloudFront → Route 53  
D) RDS → Glue → Athena

✅ **Correct Answer:** A

---

✅ These questions cover **important SAA-C03 concepts related to Amazon Detective**, including:

- Security investigations
    
- Integration with GuardDuty
    
- CloudTrail and VPC Flow Logs analysis
    
- Graph-based threat investigation
    
- Behavioral analysis and machine learning
    
- Security incident investigation workflows
    

---

💡 **Very Important SAA-C03 Security Concept**

Many exam questions test the difference between these services:

|Service|Purpose|
|---|---|
|**GuardDuty**|Detect threats using ML and threat intelligence|
|**Detective**|Investigate and analyze security findings|
|**Inspector**|Vulnerability scanning for EC2 and containers|
|**Security Hub**|Centralized security findings dashboard|

---

If you want, I can also give you:

- **25 extremely difficult AWS security scenario questions (real SAA exam difficulty)**
    
- **A full AWS security services comparison cheat sheet**
    
- **The top 20 AWS security exam traps for SAA-C03.**