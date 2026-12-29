[Amazon Simple Notification Service (Amazon SNS)](../Notes%20-%20by%20topic/Amazon%20Simple%20Notification%20Service%20(Amazon%20SNS).md)

Here are **20 AWS SAA-C03–level practice questions about Amazon Simple Notification Service (Amazon SNS)**.  
These questions focus on **pub/sub messaging, fan-out architectures, integrations, and best practices**, which are commonly tested in the AWS Solutions Architect Associate exam.

---

# Amazon SNS – 20 Practice Questions (SAA-C03)

---

### 1. What is the primary purpose of Amazon Simple Notification Service (Amazon SNS)?

a) Running relational databases  
b) Sending notifications using a publish/subscribe messaging model  
c) Running distributed analytics workloads  
d) Managing container clusters

**Correct Answer:**  
**b) Sending notifications using a publish/subscribe messaging model**

---

### 2. What is the core component of SNS that receives and distributes messages?

a) Topic  
b) Queue  
c) Broker  
d) Channel

**Correct Answer:**  
**a) Topic**

---

### 3. Which communication pattern does Amazon SNS use?

a) Point-to-point messaging  
b) Publish/Subscribe (Pub/Sub)  
c) Request/Response  
d) Streaming pipeline

**Correct Answer:**  
**b) Publish/Subscribe (Pub/Sub)**

---

### 4. Which endpoints can subscribe to an SNS topic?

a) AWS Lambda  
b) Amazon SQS  
c) HTTP/HTTPS endpoints  
d) All of the above

**Correct Answer:**  
**d) All of the above**

---

### 5. Which AWS service is commonly used with SNS for message queueing in a fan-out architecture?

a) Amazon SQS  
b) Amazon Route 53  
c) AWS Backup  
d) AWS Inspector

**Correct Answer:**  
**a) Amazon SQS**

---

### 6. What is a **fan-out architecture** in SNS?

a) Sending one message to multiple subscribers simultaneously  
b) Sending multiple messages to a single subscriber  
c) Streaming messages continuously  
d) Caching messages for faster retrieval

**Correct Answer:**  
**a) Sending one message to multiple subscribers simultaneously**

---

### 7. Which of the following protocols are supported by SNS subscriptions?

a) Email  
b) SMS  
c) HTTP/HTTPS  
d) All of the above

**Correct Answer:**  
**d) All of the above**

---

### 8. A company wants to send alerts to administrators when a CloudWatch alarm triggers. Which service should they use?

a) Amazon SNS  
b) Amazon EFS  
c) AWS Shield  
d) AWS Route 53

**Correct Answer:**  
**a) Amazon SNS**

---

### 9. Which service can trigger serverless functions when a message is published to SNS?

a) AWS Lambda  
b) Amazon EC2  
c) AWS Glue  
d) Amazon RDS

**Correct Answer:**  
**a) AWS Lambda**

---

### 10. Which feature allows SNS to send messages to mobile devices?

a) Mobile push notifications  
b) DNS push  
c) Snapshot messaging  
d) Elastic messaging

**Correct Answer:**  
**a) Mobile push notifications**

---

### 11. Which AWS service manages encryption keys used by SNS?

a) AWS Key Management Service (KMS)  
b) AWS WAF  
c) AWS Shield  
d) AWS Backup

**Correct Answer:**  
**a) AWS Key Management Service (KMS)**

---

### 12. Which feature of SNS allows filtering messages so subscribers receive only relevant notifications?

a) Message filtering policies  
b) DNS filtering  
c) IAM filtering  
d) Route filtering

**Correct Answer:**  
**a) Message filtering policies**

---

### 13. Which AWS service can be used to monitor SNS metrics?

a) Amazon CloudWatch  
b) AWS Config  
c) AWS Backup  
d) AWS Inspector

**Correct Answer:**  
**a) Amazon CloudWatch**

---

### 14. Which AWS architecture pattern commonly uses SNS and SQS together?

a) Fan-out messaging architecture  
b) Batch processing architecture  
c) DNS routing architecture  
d) Static hosting architecture

**Correct Answer:**  
**a) Fan-out messaging architecture**

---

### 15. Which type of messaging is best suited for SNS?

a) Broadcast notifications to multiple services  
b) Long-term message storage  
c) File system operations  
d) Database transactions

**Correct Answer:**  
**a) Broadcast notifications to multiple services**

---

### 16. Which AWS service can publish messages to SNS topics?

a) Amazon S3  
b) AWS Lambda  
c) Amazon CloudWatch  
d) All of the above

**Correct Answer:**  
**d) All of the above**

---

### 17. Which service ensures durable message storage when used with SNS in fan-out architectures?

a) Amazon SQS  
b) Amazon EFS  
c) AWS Backup  
d) Amazon Route 53

**Correct Answer:**  
**a) Amazon SQS**

---

### 18. A company wants to notify thousands of users when a new product is launched. Which service should they use?

a) Amazon SNS  
b) Amazon RDS  
c) AWS Glue  
d) Amazon DynamoDB

**Correct Answer:**  
**a) Amazon SNS**

---

### 19. Which architecture is commonly used for real-time notifications?

a) SNS → SQS → Lambda  
b) EC2 → Route 53 → WAF  
c) DynamoDB → CloudFront → Shield  
d) EFS → ECS → NAT Gateway

**Correct Answer:**  
**a) SNS → SQS → Lambda**

---

### 20. Which statement best describes Amazon SNS?

a) A fully managed publish/subscribe messaging service  
b) A relational database platform  
c) A distributed search engine  
d) A DNS routing service

**Correct Answer:**  
**a) A fully managed publish/subscribe messaging service**

---

✅ **Important SAA-C03 Exam Insight**

SNS is often compared with other messaging services:

|Service|Best Use|
|---|---|
|**Amazon SNS**|Pub/Sub notifications|
|**Amazon SQS**|Message queue (decoupling services)|
|**Amazon EventBridge**|Event-driven architectures|
|**Amazon MQ**|Managed message brokers|

---

If you'd like, I can also give you **something extremely useful for SAA-C03**:

- **The AWS Messaging Services Decision Tree (SNS vs SQS vs EventBridge vs MQ vs Kinesis)**
    
- **50 tricky scenario-based exam questions for messaging services**
    
- **A visual architecture guide for AWS event-driven systems**.