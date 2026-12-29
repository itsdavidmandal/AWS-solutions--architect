
[AWS Shield](../Notes%20-%20by%20topic/AWS%20Shield.md)

Here are **20 AWS SAA-C03–level questions on AWS Shield**, covering **DDoS protection, architecture, integrations, and best practices**.

---

# AWS Shield – SAA-C03 Practice Questions

---

### 1. What is the primary purpose of AWS Shield?

A) Protecting web applications from SQL injection  
B) Protecting AWS resources from Distributed Denial of Service (DDoS) attacks  
C) Monitoring API activity  
D) Encrypting network traffic

✅ **Correct Answer:** B  
**Explanation:** AWS Shield is a managed service that protects applications against **Distributed Denial of Service (DDoS) attacks**.

---

### 2. Which AWS Shield version is automatically enabled for all AWS customers at no additional cost?

A) AWS Shield Standard  
B) AWS Shield Advanced  
C) AWS Shield Enterprise  
D) AWS Shield Premium

✅ **Correct Answer:** A

---

### 3. Which AWS Shield version provides advanced DDoS protection with enhanced monitoring and mitigation?

A) AWS Shield Basic  
B) AWS Shield Standard  
C) AWS Shield Advanced  
D) AWS Shield Premium

✅ **Correct Answer:** C

---

### 4. Which AWS services are automatically protected by AWS Shield Standard? (Choose two)

A) Amazon CloudFront  
B) Amazon Route 53  
C) Amazon DynamoDB  
D) Amazon EBS

✅ **Correct Answers:** A, B

---

### 5. Which AWS service commonly works with AWS Shield to protect web applications from application-layer attacks?

A) AWS WAF  
B) Amazon Inspector  
C) AWS Config  
D) Amazon Redshift

✅ **Correct Answer:** A

---

### 6. Which type of attacks does AWS Shield primarily protect against?

A) SQL Injection  
B) Cross-Site Scripting  
C) Distributed Denial of Service (DDoS)  
D) Malware infection

✅ **Correct Answer:** C

---

### 7. Which AWS Shield feature provides cost protection during DDoS attacks?

A) DDoS Cost Protection  
B) Auto Scaling Recovery  
C) Security Cost Monitoring  
D) Network Billing Shield

✅ **Correct Answer:** A

---

### 8. Which AWS service allows centralized management of AWS Shield protections across multiple accounts?

A) AWS Firewall Manager  
B) AWS Config  
C) AWS Systems Manager  
D) AWS Glue

✅ **Correct Answer:** A

---

### 9. Which AWS resource types can be protected using AWS Shield Advanced? (Choose two)

A) Application Load Balancer  
B) CloudFront Distribution  
C) Amazon DynamoDB  
D) Amazon EFS

✅ **Correct Answers:** A, B

---

### 10. Which AWS service provides detailed monitoring and metrics related to AWS Shield protection?

A) Amazon CloudWatch  
B) AWS Inspector  
C) Amazon Athena  
D) AWS Glue

✅ **Correct Answer:** A

---

### 11. Which AWS service records API calls related to AWS Shield activity?

A) AWS CloudTrail  
B) Amazon CloudWatch  
C) AWS Config  
D) AWS Systems Manager

✅ **Correct Answer:** A

---

### 12. What type of attack targets application-layer HTTP requests and can be mitigated using AWS WAF together with AWS Shield?

A) Layer 7 attacks  
B) Layer 3 attacks  
C) DNS poisoning  
D) Network routing attacks

✅ **Correct Answer:** A

---

### 13. Which AWS service distributes traffic globally and provides additional protection when combined with AWS Shield?

A) Amazon CloudFront  
B) Amazon S3  
C) Amazon DynamoDB  
D) AWS Glue

✅ **Correct Answer:** A

---

### 14. Which AWS feature allows AWS Shield Advanced customers to receive assistance from AWS experts during DDoS attacks?

A) AWS DDoS Response Team (DRT)  
B) AWS Incident Response Service  
C) AWS Security Operations Team  
D) AWS Shield Support Team

✅ **Correct Answer:** A

---

### 15. Which attack type involves overwhelming a system with excessive traffic from multiple sources?

A) DDoS attack  
B) Malware attack  
C) Phishing attack  
D) SQL injection attack

✅ **Correct Answer:** A

---

### 16. Which AWS architecture best protects a web application from DDoS attacks?

A) Client → CloudFront → AWS WAF → ALB → Application Servers  
B) Client → Route 53 → DynamoDB  
C) Client → EC2 → EBS  
D) Client → Lambda → S3

✅ **Correct Answer:** A

---

### 17. Which AWS service helps analyze suspicious network activity that might indicate a DDoS attack?

A) Amazon GuardDuty  
B) AWS Config  
C) Amazon Athena  
D) AWS Glue

✅ **Correct Answer:** A

---

### 18. Which AWS Shield protection layer defends against network and transport layer attacks?

A) Layer 3 and Layer 4  
B) Layer 5  
C) Layer 6  
D) Layer 7

✅ **Correct Answer:** A

---

### 19. Which AWS feature automatically scales infrastructure to help mitigate DDoS attacks?

A) Auto Scaling  
B) Lifecycle Policies  
C) Snapshot Replication  
D) Data Replication

✅ **Correct Answer:** A

---

### 20. Which architecture best demonstrates AWS Shield integration in a highly available system?

A) Route 53 → CloudFront → WAF → ALB → Auto Scaling EC2 → Shield Protection  
B) EC2 → DynamoDB → SQS  
C) Route 53 → RDS → Lambda  
D) CloudFront → S3 → DynamoDB

✅ **Correct Answer:** A

---

✅ These questions cover **important AWS Shield topics for SAA-C03**, including:

- DDoS protection
    
- Shield Standard vs Shield Advanced
    
- Integration with CloudFront and WAF
    
- Centralized management using Firewall Manager
    
- Monitoring and logging
    
- Network and application layer attack protection
    

---

💡 **Very Important SAA-C03 Security Comparison**

|Service|Purpose|
|---|---|
|**AWS Shield**|Protect against DDoS attacks|
|**AWS WAF**|Protect web applications from HTTP exploits|
|**AWS Firewall Manager**|Centralized firewall policy management|
|**Amazon GuardDuty**|Threat detection|

---

If you want, I can also generate:

- **30 extremely difficult AWS security scenario questions (SAA exam level)**
    
- **A full AWS security architecture cheat sheet**
    
- **The 25 most common AWS security traps in SAA-C03 exams.**