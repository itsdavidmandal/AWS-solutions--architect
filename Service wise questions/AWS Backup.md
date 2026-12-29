
[AWS Backup](../Notes%20-%20by%20topic/AWS%20Backup.md)

Here are **20 AWS SAA-C03 level practice questions on AWS Backup**, with the **correct answer shown after each question**. The questions cover **architecture, policies, supported services, compliance, and best practices**, which are commonly tested in the **SAA-C03 exam**.

---

# AWS Backup — Practice Questions (SAA-C03)

---

### 1. What is the primary purpose of **AWS Backup**?

a) To monitor application performance  
b) To centralize and automate backups across AWS services  
c) To store long-term archived data  
d) To manage encryption keys

✅ **Answer:** b) To centralize and automate backups across AWS services

---

### 2. Which AWS service allows centralized backup management across multiple AWS accounts?

a) AWS Organizations  
b) AWS Control Tower  
c) AWS Backup cross-account management  
d) AWS Resource Access Manager

✅ **Answer:** c) AWS Backup cross-account management

---

### 3. Which AWS Backup feature allows automated scheduling of backups?

a) Backup policies  
b) Backup plans  
c) Backup lifecycle rules  
d) Backup vault configuration

✅ **Answer:** b) Backup plans

---

### 4. What component of AWS Backup defines **when backups occur and how long they are retained**?

a) Backup vault  
b) Backup plan  
c) Backup resource  
d) Recovery point

✅ **Answer:** b) Backup plan

---

### 5. Which AWS Backup component stores the actual backup copies?

a) Backup vault  
b) Backup resource  
c) Backup rule  
d) Backup policy

✅ **Answer:** a) Backup vault

---

### 6. A company wants to ensure backups cannot be deleted before a defined retention period. Which AWS Backup feature supports this?

a) Backup lifecycle policy  
b) Backup Vault Lock  
c) Backup encryption  
d) Backup cross-region replication

✅ **Answer:** b) Backup Vault Lock

---

### 7. Which AWS Backup concept refers to the **specific point-in-time copy of a resource**?

a) Backup vault  
b) Backup job  
c) Recovery point  
d) Backup resource

✅ **Answer:** c) Recovery point

---

### 8. Which AWS service allows automatic backup of Amazon RDS databases using AWS Backup?

a) AWS DataSync  
b) AWS Backup integration  
c) AWS Storage Gateway  
d) AWS Migration Hub

✅ **Answer:** b) AWS Backup integration

---

### 9. Which AWS Backup feature enables copying backups to another AWS Region for disaster recovery?

a) Cross-account backup  
b) Cross-region backup copy  
c) Multi-AZ replication  
d) Backup snapshot transfer

✅ **Answer:** b) Cross-region backup copy

---

### 10. Which AWS Backup feature helps organizations enforce backup policies across multiple accounts?

a) AWS Organizations backup policies  
b) IAM backup roles  
c) AWS Config rules  
d) Backup lifecycle policies

✅ **Answer:** a) AWS Organizations backup policies

---

### 11. Which AWS service records API calls made to AWS Backup for auditing purposes?

a) AWS CloudTrail  
b) AWS CloudWatch  
c) AWS Config  
d) AWS Trusted Advisor

✅ **Answer:** a) AWS CloudTrail

---

### 12. A company wants to automatically back up all new EBS volumes in an account. What is the best solution?

a) Create manual snapshots for each volume  
b) Use tag-based backup selection in AWS Backup  
c) Enable AWS Config rules  
d) Use AWS Data Lifecycle Manager

✅ **Answer:** b) Use tag-based backup selection in AWS Backup

---

### 13. Which AWS Backup feature ensures that backups are encrypted at rest?

a) Backup encryption via KMS  
b) Backup lifecycle policy  
c) Backup vault configuration  
d) Backup compliance rule

✅ **Answer:** a) Backup encryption via KMS

---

### 14. Which AWS Backup capability helps organizations meet compliance requirements such as **WORM retention policies**?

a) Backup Vault Lock  
b) Backup lifecycle rules  
c) Backup tagging  
d) Backup resource assignment

✅ **Answer:** a) Backup Vault Lock

---

### 15. Which AWS Backup feature enables backups across multiple AWS Regions for disaster recovery?

a) Cross-region backup copy  
b) Backup replication policy  
c) Backup lifecycle rule  
d) Multi-region storage

✅ **Answer:** a) Cross-region backup copy

---

### 16. Which AWS Backup concept represents the resource being backed up (e.g., an EBS volume)?

a) Backup vault  
b) Backup resource  
c) Backup job  
d) Recovery point

✅ **Answer:** b) Backup resource

---

### 17. Which AWS service allows administrators to monitor backup job status and failures?

a) Amazon CloudWatch  
b) AWS Inspector  
c) AWS Trusted Advisor  
d) AWS Systems Manager

✅ **Answer:** a) Amazon CloudWatch

---

### 18. A company wants to restore data from a backup created by AWS Backup. What is the process called?

a) Backup replication  
b) Data recovery  
c) Restore operation  
d) Recovery job

✅ **Answer:** c) Restore operation

---

### 19. Which AWS Backup feature helps organizations automatically apply backup plans to resources based on tags?

a) Tag-based resource assignment  
b) Backup lifecycle policies  
c) Backup replication rules  
d) Backup vault lock

✅ **Answer:** a) Tag-based resource assignment

---

### 20. Which of the following AWS services is **NOT commonly backed up using AWS Backup**?

a) Amazon EBS  
b) Amazon RDS  
c) Amazon DynamoDB  
d) Amazon CloudFront

✅ **Answer:** d) Amazon CloudFront

---

✅ **Key AWS Backup Concepts Often Tested in SAA-C03**

- **Backup Plan** → Defines backup schedule and retention
    
- **Backup Vault** → Storage location for backups
    
- **Recovery Point** → Actual backup copy
    
- **Backup Vault Lock** → WORM compliance
    
- **Tag-based backup** → Automatically protect new resources
    
- **Cross-region backup copy** → Disaster recovery
    
- **AWS Organizations integration** → Centralized governance
    
- **Encryption via AWS KMS**
    

---

If you'd like, I can also create:

- **20 very hard scenario-based AWS Backup questions (real exam difficulty)**
    
- **A full comparison: AWS Backup vs EBS Snapshots vs RDS backups vs AWS Data Lifecycle Manager**
    
- **A one-page SAA-C03 cheat sheet for AWS Backup** (very useful for quick revision).