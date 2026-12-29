Here are **20 AWS SAA-C03–level practice questions about Amazon EventBridge**.  
These questions cover **event-driven architecture, integrations, rules, buses, and real-world AWS scenarios**, which are frequently tested in the AWS Solutions Architect Associate exam.

---

# Amazon EventBridge – 20 Practice Questions (SAA-C03)

---

### 1. What is the primary purpose of Amazon EventBridge?

a) Hosting relational databases  
b) Building event-driven architectures  
c) Managing DNS routing  
d) Running distributed data warehouses

**Correct Answer:**  
**b) Building event-driven architectures**

---

### 2. Which AWS service was the predecessor to Amazon EventBridge?

a) Amazon CloudWatch Events  
b) Amazon SNS  
c) Amazon SQS  
d) AWS Lambda

**Correct Answer:**  
**a) Amazon CloudWatch Events**

---

### 3. What is the main component in EventBridge that routes events to targets?

a) Event rule  
b) Event broker  
c) Event shard  
d) Event container

**Correct Answer:**  
**a) Event rule**

---

### 4. What is an **event bus** in EventBridge?

a) A storage service for events  
b) A router that receives and distributes events  
c) A monitoring tool  
d) A DNS routing system

**Correct Answer:**  
**b) A router that receives and distributes events**

---

### 5. Which of the following can be a target for EventBridge rules?

a) AWS Lambda  
b) Amazon SNS  
c) Amazon SQS  
d) All of the above

**Correct Answer:**  
**d) All of the above**

---

### 6. Which AWS service can trigger workflows automatically based on AWS service events?

a) Amazon EventBridge  
b) Amazon EFS  
c) AWS Route 53  
d) AWS Shield

**Correct Answer:**  
**a) Amazon EventBridge**

---

### 7. Which type of events can EventBridge process?

a) AWS service events  
b) Custom application events  
c) SaaS application events  
d) All of the above

**Correct Answer:**  
**d) All of the above**

---

### 8. A company wants to automatically trigger a Lambda function when an EC2 instance changes state. Which service should they use?

a) Amazon EventBridge  
b) Amazon Route 53  
c) AWS Backup  
d) AWS Config

**Correct Answer:**  
**a) Amazon EventBridge**

---

### 9. Which EventBridge feature allows filtering events based on specific conditions?

a) Event patterns  
b) DNS patterns  
c) IAM patterns  
d) VPC patterns

**Correct Answer:**  
**a) Event patterns**

---

### 10. Which EventBridge feature allows scheduling tasks similar to cron jobs?

a) Scheduled rules  
b) Auto scaling groups  
c) Snapshot schedules  
d) Route 53 health checks

**Correct Answer:**  
**a) Scheduled rules**

---

### 11. A company wants to integrate third-party SaaS services like Zendesk or Shopify into AWS workflows. Which service supports this integration?

a) Amazon EventBridge  
b) AWS Config  
c) AWS Inspector  
d) AWS Backup

**Correct Answer:**  
**a) Amazon EventBridge**

---

### 12. Which AWS service can orchestrate complex workflows triggered by EventBridge?

a) AWS Step Functions  
b) Amazon Route 53  
c) AWS WAF  
d) AWS Shield

**Correct Answer:**  
**a) AWS Step Functions**

---

### 13. Which AWS service can be used as a durable queue when events need to be stored temporarily?

a) Amazon SQS  
b) Amazon EFS  
c) AWS Backup  
d) AWS Shield

**Correct Answer:**  
**a) Amazon SQS**

---

### 14. Which EventBridge feature allows sending events to another AWS account?

a) Cross-account event buses  
b) NAT gateway routing  
c) DNS forwarding  
d) Elastic IP forwarding

**Correct Answer:**  
**a) Cross-account event buses**

---

### 15. Which service can monitor EventBridge metrics and trigger alarms?

a) Amazon CloudWatch  
b) AWS Trusted Advisor  
c) AWS Inspector  
d) AWS Backup

**Correct Answer:**  
**a) Amazon CloudWatch**

---

### 16. Which AWS service allows developers to publish custom events to EventBridge?

a) PutEvents API  
b) Route53 API  
c) CloudFront API  
d) EBS API

**Correct Answer:**  
**a) PutEvents API**

---

### 17. A company wants to decouple microservices using event-driven communication. Which service is most appropriate?

a) Amazon EventBridge  
b) Amazon Route 53  
c) Amazon EFS  
d) AWS Shield

**Correct Answer:**  
**a) Amazon EventBridge**

---

### 18. Which AWS service can store events for replay in event-driven architectures?

a) EventBridge Archive and Replay  
b) AWS Backup vault  
c) CloudTrail logs  
d) DynamoDB streams

**Correct Answer:**  
**a) EventBridge Archive and Replay**

---

### 19. Which architecture is commonly used for event-driven applications?

a) EventBridge → Lambda → DynamoDB  
b) EC2 → Route 53 → WAF  
c) EFS → ECS → NAT Gateway  
d) RDS → CloudFront → Shield

**Correct Answer:**  
**a) EventBridge → Lambda → DynamoDB**

---

### 20. Which statement best describes Amazon EventBridge?

a) A serverless event bus service for building event-driven applications  
b) A distributed relational database  
c) A DNS management platform  
d) A streaming video service

**Correct Answer:**  
**a) A serverless event bus service for building event-driven applications**

---

✅ **Important SAA-C03 Exam Insight**

EventBridge is often compared with messaging services:

|Service|Best Use|
|---|---|
|**Amazon EventBridge**|Event-driven architectures|
|**Amazon SNS**|Pub/Sub notifications|
|**Amazon SQS**|Message queue for decoupling|
|**AWS Step Functions**|Workflow orchestration|

---

If you want, I can also give you **something extremely useful for SAA-C03**:

- **The Event-Driven Architecture Decision Tree (EventBridge vs SNS vs SQS vs Kinesis)**
    
- **50 very tricky exam scenario questions about messaging and event services**
    
- **The 25 most common SAA-C03 architecture patterns tested in exams**.