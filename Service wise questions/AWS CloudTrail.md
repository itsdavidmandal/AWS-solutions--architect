
[AWS CloudTrail](../Notes%20-%20by%20topic/AWS%20CloudTrail.md)

Here are **20 AWS SAA-C03–level questions on AWS CloudTrail**, covering **logging, auditing, compliance, integrations, and best practices**.

---

# AWS CloudTrail – SAA-C03 Practice Questions

---

### 1. What is the primary purpose of AWS CloudTrail?

A) Monitoring application performance  
B) Recording API calls and user activity in AWS accounts  
C) Protecting against DDoS attacks  
D) Encrypting data stored in S3

✅ **Correct Answer:** B  
**Explanation:** AWS CloudTrail records **API activity and user actions** across AWS services for auditing, governance, and troubleshooting.

---

### 2. Which type of events does AWS CloudTrail primarily record?

A) API activity events  
B) Database transactions  
C) CPU utilization metrics  
D) DNS routing events

✅ **Correct Answer:** A

---

### 3. Where are CloudTrail logs typically stored?

A) Amazon S3  
B) Amazon DynamoDB  
C) Amazon EFS  
D) Amazon Aurora

✅ **Correct Answer:** A

---

### 4. Which AWS service can be used to analyze CloudTrail logs using SQL queries?

A) Amazon Athena  
B) AWS Glue  
C) Amazon Redshift  
D) Amazon EMR

✅ **Correct Answer:** A

---

### 5. Which CloudTrail feature allows capturing activity across all AWS Regions in an account?

A) Multi-Region Trail  
B) Cross-Region Logging  
C) Global Logging  
D) Universal Trail

✅ **Correct Answer:** A

---

### 6. Which CloudTrail feature captures API calls made through the AWS Management Console, SDKs, CLI, and other AWS services?

A) Management Events  
B) Data Events  
C) Insight Events  
D) Audit Events

✅ **Correct Answer:** A

---

### 7. Which CloudTrail event type records activity related to S3 object-level operations?

A) Management Events  
B) Data Events  
C) Network Events  
D) Security Events

✅ **Correct Answer:** B

---

### 8. Which CloudTrail feature detects unusual activity patterns such as spikes in API calls?

A) CloudTrail Insights  
B) CloudTrail Analyzer  
C) CloudTrail Security Monitor  
D) CloudTrail Behavior Detection

✅ **Correct Answer:** A

---

### 9. Which AWS service monitors CloudTrail metrics and can trigger alerts?

A) Amazon CloudWatch  
B) AWS Glue  
C) Amazon Athena  
D) AWS Batch

✅ **Correct Answer:** A

---

### 10. Which AWS service aggregates security findings including CloudTrail logs?

A) AWS Security Hub  
B) Amazon Redshift  
C) AWS Config  
D) Amazon Neptune

✅ **Correct Answer:** A

---

### 11. Which AWS service can trigger automated actions based on CloudTrail events?

A) AWS Lambda  
B) Amazon DynamoDB  
C) AWS Glue  
D) Amazon EMR

✅ **Correct Answer:** A

---

### 12. Which AWS feature ensures CloudTrail logs are encrypted when stored in S3?

A) AWS KMS Encryption  
B) AWS Shield  
C) AWS Firewall Manager  
D) AWS WAF

✅ **Correct Answer:** A

---

### 13. Which AWS service can evaluate resource compliance based on CloudTrail logs?

A) AWS Config  
B) Amazon Athena  
C) AWS Batch  
D) Amazon Redshift

✅ **Correct Answer:** A

---

### 14. Which CloudTrail feature allows event logging for specific resources like Lambda or S3 objects?

A) Data Events  
B) Insight Events  
C) Security Events  
D) Access Events

✅ **Correct Answer:** A

---

### 15. Which AWS feature ensures CloudTrail logs cannot be deleted or modified?

A) S3 Object Lock  
B) S3 Versioning  
C) IAM Policies  
D) Security Groups

✅ **Correct Answer:** A

---

### 16. Which AWS service helps centralize logs from multiple AWS accounts including CloudTrail logs?

A) AWS Organizations  
B) Amazon Athena  
C) AWS Glue  
D) Amazon EMR

✅ **Correct Answer:** A

---

### 17. Which AWS feature allows near real-time processing of CloudTrail events?

A) CloudTrail Event Delivery to CloudWatch Logs  
B) S3 Lifecycle Policies  
C) S3 Replication  
D) Route Tables

✅ **Correct Answer:** A

---

### 18. Which scenario best fits the use of AWS CloudTrail?

A) Detecting unusual API activity in an AWS account  
B) Running containerized applications  
C) Hosting a website  
D) Storing application logs

✅ **Correct Answer:** A

---

### 19. Which AWS service detects threats, while CloudTrail focuses on logging activity?

A) Amazon GuardDuty  
B) Amazon Athena  
C) AWS Glue  
D) Amazon Redshift

✅ **Correct Answer:** A

---

### 20. Which architecture best represents an auditing workflow using AWS CloudTrail?

A) AWS Resources → CloudTrail Logs → S3 Storage → Athena Query / Security Analysis  
B) EC2 → DynamoDB → Route 53  
C) Lambda → S3 → CloudFront  
D) API Gateway → Lambda → Redshift

✅ **Correct Answer:** A

---

✅ These questions cover **important AWS CloudTrail topics for SAA-C03**, including:

- API activity logging
    
- Management events vs data events
    
- Multi-region trails
    
- Log storage and analysis
    
- Security monitoring and auditing
    
- Integration with CloudWatch, Athena, and Lambda
    

---

💡 **Very Important SAA-C03 Logging Comparison**

|Service|Purpose|
|---|---|
|**AWS CloudTrail**|Record API calls and user activity|
|**Amazon CloudWatch**|Monitor metrics and logs|
|**AWS Config**|Track configuration changes|
|**Amazon GuardDuty**|Detect threats|

---

If you'd like, I can also generate:

- **50 extremely difficult AWS monitoring & logging questions (real SAA exam difficulty)**
    
- **A complete AWS logging architecture cheat sheet**
    
- **The 30 most common AWS monitoring traps in the SAA-C03 exam.**