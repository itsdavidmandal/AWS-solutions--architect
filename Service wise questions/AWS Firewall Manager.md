
[AWS Firewall Manager](../Notes%20-%20by%20topic/AWS%20Firewall%20Manager.md)

Here are **20 AWS SAA-C03–level questions on AWS Firewall Manager**, covering **architecture, centralized security management, integrations, and best practices**.

---

# AWS Firewall Manager – SAA-C03 Practice Questions

---

### 1. What is the primary purpose of AWS Firewall Manager?

A) To create virtual firewalls inside EC2 instances  
B) To centrally configure and manage firewall rules across multiple AWS accounts and resources  
C) To encrypt network traffic between VPCs  
D) To monitor application logs

✅ **Correct Answer:** B  
**Explanation:** AWS Firewall Manager enables centralized management of firewall rules across **multiple AWS accounts and resources within an AWS Organization**.

---

### 2. Which AWS service must be enabled to use AWS Firewall Manager?

A) AWS Organizations  
B) AWS CloudFormation  
C) Amazon S3  
D) Amazon EC2 Auto Scaling

✅ **Correct Answer:** A

---

### 3. Which AWS service is most commonly managed by AWS Firewall Manager for web application protection?

A) AWS Shield  
B) AWS WAF  
C) AWS GuardDuty  
D) AWS Inspector

✅ **Correct Answer:** B

---

### 4. AWS Firewall Manager helps enforce security policies across which scope?

A) Single EC2 instance  
B) Multiple AWS accounts within an AWS Organization  
C) Only a single VPC  
D) Only a single region

✅ **Correct Answer:** B

---

### 5. Which AWS service provides DDoS protection and can be managed by AWS Firewall Manager?

A) AWS Shield  
B) AWS Config  
C) AWS Systems Manager  
D) AWS Glue

✅ **Correct Answer:** A

---

### 6. Which resource types can AWS Firewall Manager help protect? (Choose two)

A) Application Load Balancers  
B) Amazon CloudFront distributions  
C) Amazon DynamoDB tables  
D) Amazon S3 buckets

✅ **Correct Answers:** A, B

---

### 7. What is a **Firewall Manager policy**?

A) A DNS configuration  
B) A set of security rules applied across AWS accounts and resources  
C) A VPC route configuration  
D) A database security configuration

✅ **Correct Answer:** B

---

### 8. A company wants to automatically apply WAF rules to every new Application Load Balancer created in its AWS Organization. Which service should be used?

A) AWS Firewall Manager  
B) AWS Config  
C) Amazon Inspector  
D) AWS Systems Manager

✅ **Correct Answer:** A

---

### 9. Which AWS service allows Firewall Manager to automatically discover new resources that need protection?

A) AWS Config  
B) Amazon Athena  
C) AWS Batch  
D) Amazon SQS

✅ **Correct Answer:** A

---

### 10. Which type of protection can Firewall Manager enforce across multiple accounts for network traffic filtering at the VPC level?

A) AWS Network Firewall policies  
B) AWS Shield policies  
C) Route 53 policies  
D) API Gateway policies

✅ **Correct Answer:** A

---

### 11. A company wants centralized management of AWS WAF rules across dozens of AWS accounts. Which service should they use?

A) AWS Firewall Manager  
B) AWS CloudTrail  
C) Amazon GuardDuty  
D) AWS Systems Manager

✅ **Correct Answer:** A

---

### 12. Which AWS service can detect malicious activity and integrate with Firewall Manager policies?

A) Amazon GuardDuty  
B) AWS Glue  
C) Amazon Redshift  
D) Amazon Kinesis

✅ **Correct Answer:** A

---

### 13. Which type of AWS Shield can be centrally managed using Firewall Manager?

A) AWS Shield Standard  
B) AWS Shield Advanced  
C) AWS Shield Enterprise  
D) AWS Shield Premium

✅ **Correct Answer:** B

---

### 14. Which AWS resource is commonly protected using AWS WAF rules managed through Firewall Manager?

A) Amazon EC2 instances  
B) Amazon CloudFront distributions  
C) Amazon RDS databases  
D) Amazon EBS volumes

✅ **Correct Answer:** B

---

### 15. Which AWS service records API activity related to Firewall Manager for auditing purposes?

A) AWS CloudTrail  
B) Amazon CloudWatch  
C) AWS Trusted Advisor  
D) AWS Inspector

✅ **Correct Answer:** A

---

### 16. Which AWS service monitors Firewall Manager metrics and alerts?

A) Amazon CloudWatch  
B) AWS Config  
C) Amazon Athena  
D) AWS Batch

✅ **Correct Answer:** A

---

### 17. Which security feature allows Firewall Manager to enforce security policies automatically when new resources are created?

A) Automatic Policy Enforcement  
B) Dynamic Routing  
C) IAM Role Mapping  
D) DNS Failover

✅ **Correct Answer:** A

---

### 18. A company operates multiple AWS accounts and wants to ensure consistent firewall protection across all accounts. Which architecture should be implemented?

A) Individual WAF rules per account  
B) Centralized Firewall Manager policies using AWS Organizations  
C) Separate VPC firewalls in each account  
D) Manual firewall configuration

✅ **Correct Answer:** B

---

### 19. Which AWS service protects against network-level attacks such as SYN floods and UDP reflection attacks?

A) AWS Shield  
B) AWS GuardDuty  
C) AWS Inspector  
D) AWS Config

✅ **Correct Answer:** A

---

### 20. Which architecture best demonstrates a centralized security design using Firewall Manager?

A) Multiple accounts → Firewall Manager → WAF/Shield/Network Firewall policies → Protected resources  
B) EC2 → Route 53 → DynamoDB  
C) API Gateway → Lambda → S3  
D) CloudFront → SQS → EC2

✅ **Correct Answer:** A

---

✅ These questions cover **important Firewall Manager concepts for SAA-C03**, including:

- Centralized security policy management
    
- Integration with AWS WAF, Shield, and Network Firewall
    
- AWS Organizations requirements
    
- Multi-account governance
    
- Monitoring and auditing
    
- Automated policy enforcement
    

---

💡 **Very Important SAA-C03 Concept**

Many exam questions test the difference between these security services:

|Service|Purpose|
|---|---|
|**AWS WAF**|Protect web apps from malicious HTTP requests|
|**AWS Shield**|Protect against DDoS attacks|
|**AWS Network Firewall**|VPC-level traffic filtering|
|**AWS Firewall Manager**|Centralized firewall policy management across accounts|

---

If you want, I can also generate:

- **20 extremely difficult AWS security scenario questions (SAA exam style)**
    
- **A complete AWS security services comparison table (very important for SAA)**
    
- **The 15 most common AWS security architecture questions seen in the exam.**