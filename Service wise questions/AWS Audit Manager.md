[AWS Audit Manager](../Notes%20-%20by%20topic/AWS%20Audit%20Manager.md)

Here are **20 AWS SAA-C03 level questions** focused on **AWS Audit Manager**.  
These questions cover **compliance frameworks, audit evidence collection, integrations, and governance concepts** relevant to the SAA-C03 exam.

---

# AWS Audit Manager — 20 Exam-Level Questions

### 1.

What is the primary purpose of AWS Audit Manager?

A) To monitor application performance  
B) To continuously audit AWS usage for compliance with regulations and standards  
C) To encrypt AWS resources  
D) To manage IAM permissions

✅ **Answer:** B  
**Explanation:** AWS Audit Manager helps organizations **automate evidence collection and prepare for audits**.

---

### 2.

Which type of information does AWS Audit Manager automatically collect?

A) Application logs  
B) Evidence of AWS resource configuration and activity  
C) Database records  
D) Application code

✅ **Answer:** B

---

### 3.

Which AWS service provides logs that AWS Audit Manager uses as audit evidence?

A) Amazon EC2  
B) AWS CloudTrail  
C) Amazon S3  
D) AWS Lambda

✅ **Answer:** B  
**Explanation:** **AWS CloudTrail** records API activity used as evidence.

---

### 4.

What is an **assessment** in AWS Audit Manager?

A) A monitoring dashboard  
B) A framework-based evaluation of AWS resources for compliance  
C) A database audit log  
D) A security policy

✅ **Answer:** B

---

### 5.

Which component of AWS Audit Manager represents a **set of compliance rules**?

A) Assessment  
B) Control  
C) Framework  
D) Evidence

✅ **Answer:** C

---

### 6.

Which of the following are examples of frameworks supported by AWS Audit Manager?

A) PCI DSS  
B) HIPAA  
C) SOC 2  
D) All of the above

✅ **Answer:** D

---

### 7.

Which AWS service helps monitor configuration changes and is commonly used as an evidence source in Audit Manager?

A) AWS Config  
B) AWS Systems Manager  
C) AWS Artifact  
D) AWS Inspector

✅ **Answer:** A  
**Explanation:** **AWS Config** tracks resource configuration changes.

---

### 8.

What type of evidence does AWS Audit Manager collect automatically?

A) Network packets  
B) Configuration snapshots and API activity logs  
C) Source code repositories  
D) Virtual machine memory dumps

✅ **Answer:** B

---

### 9.

Which AWS service provides compliance reports but **does not automate evidence collection** like Audit Manager?

A) AWS Artifact  
B) AWS Config  
C) AWS Inspector  
D) AWS Shield

✅ **Answer:** A  
**Explanation:** **AWS Artifact** provides compliance reports and agreements.

---

### 10.

Which AWS Audit Manager component represents **individual compliance requirements**?

A) Control  
B) Assessment  
C) Evidence  
D) Framework

✅ **Answer:** A

---

### 11.

Which AWS service provides security findings that can be used as evidence in audits?

A) Amazon GuardDuty  
B) Amazon Inspector  
C) AWS Security Hub  
D) All of the above

✅ **Answer:** D

---

### 12.

Which feature of AWS Audit Manager helps reduce the manual effort involved in preparing audits?

A) Automated evidence collection  
B) IAM automation  
C) Automatic vulnerability scanning  
D) Automatic backups

✅ **Answer:** A

---

### 13.

Which AWS architecture scenario would benefit most from AWS Audit Manager?

A) Monitoring CPU utilization of EC2  
B) Preparing for regulatory compliance audits  
C) Scaling container workloads  
D) Deploying applications

✅ **Answer:** B

---

### 14.

Which AWS service aggregates security findings from multiple services and may provide evidence for Audit Manager?

A) AWS Security Hub  
B) AWS Systems Manager  
C) AWS Batch  
D) AWS Glue

✅ **Answer:** A

---

### 15.

Which of the following best describes **audit evidence** in AWS Audit Manager?

A) Data proving that controls are implemented and operating effectively  
B) Logs of EC2 performance  
C) Database transactions  
D) DNS query records

✅ **Answer:** A

---

### 16.

Which AWS service tracks configuration history and supports compliance auditing?

A) AWS Config  
B) AWS Lambda  
C) AWS Snowball  
D) Amazon RDS

✅ **Answer:** A

---

### 17.

Which AWS service provides **centralized security posture management** that can complement AWS Audit Manager?

A) AWS Security Hub  
B) Amazon CloudFront  
C) AWS Batch  
D) Amazon Kinesis

✅ **Answer:** A

---

### 18.

What type of organizations commonly use AWS Audit Manager?

A) Companies subject to regulatory compliance  
B) Gaming companies  
C) Media streaming services  
D) Social media platforms

✅ **Answer:** A

---

### 19.

Which AWS feature allows users to generate audit-ready reports from collected evidence?

A) Assessment reports  
B) Audit dashboards  
C) Compliance exports  
D) Security snapshots

✅ **Answer:** A

---

### 20.

Which statement best summarizes AWS Audit Manager?

A) A service that automates evidence collection and simplifies compliance audits  
B) A service that performs penetration testing  
C) A service that encrypts all AWS data  
D) A service that monitors network traffic

✅ **Answer:** A

---

# Key SAA-C03 Concepts to Remember

### Core Components

|Component|Description|
|---|---|
|Framework|Compliance standard (e.g., PCI DSS, HIPAA)|
|Control|Individual compliance requirement|
|Assessment|Evaluation against framework|
|Evidence|Data proving compliance|

---

### AWS Services Commonly Used with Audit Manager

|Service|Role|
|---|---|
|AWS CloudTrail|API activity logs|
|AWS Config|Resource configuration tracking|
|AWS Security Hub|Aggregates security findings|
|AWS Artifact|Compliance reports|

---

### Typical Use Cases

- Preparing **compliance audits**
    
- Demonstrating adherence to **regulatory frameworks**
    
- Automating **audit evidence collection**
    
- Maintaining **continuous compliance monitoring**
    

---

✅ **Important SAA-C03 Exam Tip**

If a question says:

- **"automate compliance audits"**
    
- **"collect audit evidence automatically"**
    
- **"generate audit-ready reports"**
    

→ The correct answer is **AWS Audit Manager**.

---

If you'd like, I can also give you:

- **30 very tricky AWS security & compliance scenario questions** (Audit Manager vs Artifact vs Config vs Security Hub vs CloudTrail).
    
- A **complete AWS security services comparison sheet** — one of the **highest-weight topics in SAA-C03**.