[Amazon GuardDuty](../Notes%20-%20by%20topic/Amazon%20GuardDuty.md)

Here are **20 AWS SAA-C03 level questions** focused on **Amazon GuardDuty**.  
These questions cover **threat detection, security monitoring, integrations, and best practices** relevant for the SAA-C03 exam.

---

# Amazon GuardDuty — 20 Exam-Level Questions

### 1.

What is the primary purpose of Amazon GuardDuty?

A) Encrypt AWS data  
B) Provide intelligent threat detection for AWS workloads  
C) Manage IAM permissions  
D) Monitor application logs

✅ **Answer:** B  
**Explanation:** Amazon GuardDuty is a **threat detection service** that continuously monitors AWS environments for malicious activity.

---

### 2.

Which types of logs does Amazon GuardDuty analyze to detect threats?

A) Amazon VPC Flow Logs  
B) DNS logs  
C) AWS CloudTrail logs  
D) All of the above

✅ **Answer:** D

---

### 3.

Which AWS service records API activity that GuardDuty analyzes for suspicious behavior?

A) Amazon S3  
B) AWS CloudTrail  
C) AWS Lambda  
D) Amazon DynamoDB

✅ **Answer:** B  
GuardDuty analyzes **AWS CloudTrail** logs for anomalies.

---

### 4.

What type of security threat can Amazon GuardDuty detect?

A) Cryptocurrency mining activity on EC2 instances  
B) Unauthorized API calls  
C) Communication with known malicious IP addresses  
D) All of the above

✅ **Answer:** D

---

### 5.

Which AWS service can aggregate security findings from GuardDuty and other security services?

A) AWS Security Hub  
B) AWS Artifact  
C) AWS Config  
D) AWS Systems Manager

✅ **Answer:** A  
GuardDuty findings can be centralized in **AWS Security Hub**.

---

### 6.

Which AWS service provides configuration compliance checks but does NOT detect threats like GuardDuty?

A) AWS Config  
B) AWS CloudTrail  
C) AWS Shield  
D) AWS WAF

✅ **Answer:** A

---

### 7.

How does Amazon GuardDuty deploy threat detection across an AWS account?

A) Requires installing agents on EC2 instances  
B) Automatically analyzes logs without requiring agents  
C) Requires installing monitoring software  
D) Requires manual log uploads

✅ **Answer:** B

---

### 8.

Which AWS service protects against **DDoS attacks**, complementing GuardDuty's threat detection?

A) AWS Shield  
B) AWS Config  
C) AWS Inspector  
D) AWS Artifact

✅ **Answer:** A  
**AWS Shield** protects against distributed denial-of-service attacks.

---

### 9.

Which GuardDuty feature identifies malicious activity originating from EC2 instances?

A) Instance Monitoring  
B) Threat Intelligence Monitoring  
C) Malware Detection  
D) Network Traffic Analysis

✅ **Answer:** D

---

### 10.

What is a **GuardDuty finding**?

A) A compliance violation  
B) A detected potential security threat  
C) A performance metric  
D) A network configuration

✅ **Answer:** B

---

### 11.

Which AWS service can automatically trigger responses to GuardDuty findings?

A) Amazon EventBridge  
B) Amazon S3  
C) AWS Config  
D) Amazon Athena

✅ **Answer:** A  
GuardDuty integrates with **Amazon EventBridge**.

---

### 12.

Which AWS service can be used to automatically remediate GuardDuty findings using serverless functions?

A) AWS Lambda  
B) AWS Glue  
C) AWS Batch  
D) AWS DataSync

✅ **Answer:** A

---

### 13.

Which GuardDuty capability helps detect compromised IAM credentials?

A) API anomaly detection  
B) VPC monitoring  
C) Instance monitoring  
D) Network load balancing

✅ **Answer:** A

---

### 14.

Which AWS service can analyze EC2 instances for vulnerabilities, complementing GuardDuty?

A) Amazon Inspector  
B) AWS Artifact  
C) AWS Systems Manager  
D) AWS Config

✅ **Answer:** A  
**Amazon Inspector** detects vulnerabilities.

---

### 15.

Which GuardDuty feature allows organizations to centrally manage threat detection across multiple accounts?

A) AWS Organizations integration  
B) AWS Control Tower integration  
C) AWS Config integration  
D) AWS Artifact integration

✅ **Answer:** A

---

### 16.

Which AWS log source provides network traffic data used by GuardDuty?

A) Amazon S3 Access Logs  
B) VPC Flow Logs  
C) CloudWatch Logs  
D) Application Load Balancer Logs

✅ **Answer:** B

---

### 17.

Which of the following statements about GuardDuty deployment is correct?

A) Requires installing agents on each EC2 instance  
B) Automatically enabled for all AWS accounts  
C) Requires manual log uploads  
D) Uses AWS native log sources for threat detection

✅ **Answer:** D

---

### 18.

Which AWS architecture scenario would benefit most from GuardDuty?

A) Detecting compromised AWS credentials or unusual API calls  
B) Managing IAM policies  
C) Deploying containerized applications  
D) Storing large files

✅ **Answer:** A

---

### 19.

Which AWS service helps visualize and analyze GuardDuty findings across an organization?

A) AWS Security Hub  
B) AWS Systems Manager  
C) AWS CloudFormation  
D) AWS Control Tower

✅ **Answer:** A

---

### 20.

Which statement best describes Amazon GuardDuty?

A) A managed threat detection service that continuously monitors AWS accounts for malicious activity  
B) A service that encrypts AWS data  
C) A service that manages firewall rules  
D) A service that provides identity management

✅ **Answer:** A

---

# Key SAA-C03 Concepts to Remember

### GuardDuty Data Sources

|Data Source|Purpose|
|---|---|
|AWS CloudTrail|API activity monitoring|
|VPC Flow Logs|Network traffic analysis|
|DNS Logs|Suspicious domain detection|

---

### GuardDuty Security Ecosystem

|Service|Role|
|---|---|
|Amazon GuardDuty|Threat detection|
|AWS Security Hub|Centralized security findings|
|Amazon Inspector|Vulnerability scanning|
|AWS Shield|DDoS protection|

---

### Typical Threats GuardDuty Detects

- Compromised IAM credentials
    
- Cryptocurrency mining
    
- Communication with malicious IP addresses
    
- Unauthorized API calls
    
- Port scanning activity
    

---

✅ **Important SAA-C03 Exam Tip**

If the question says:

- **"intelligent threat detection"**
    
- **"analyze CloudTrail, DNS, and VPC Flow Logs"**
    
- **"detect malicious activity in AWS accounts"**
    

→ The answer is **Amazon GuardDuty**.

---

If you'd like, I can also generate:

- **30 extremely tricky AWS security scenario questions** (GuardDuty vs Inspector vs Security Hub vs Config vs Shield).
    
- A **complete AWS security services decision tree** — very useful for **SAA-C03 exam questions**.