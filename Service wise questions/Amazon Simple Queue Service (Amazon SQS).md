[Amazon Simple Queue Service (Amazon SQS)](../Notes%20-%20by%20topic/Amazon%20Simple%20Queue%20Service%20(Amazon%20SQS).md)

Here are **20 AWS SAA-C03–level practice questions about Amazon Simple Queue Service (Amazon SQS)**.  
These questions cover **queue types, message processing, architecture patterns, and integrations**, which are commonly tested in the AWS Solutions Architect Associate exam.

---

# Amazon SQS – 20 Practice Questions (SAA-C03)

---

### 1. What is the primary purpose of Amazon Simple Queue Service (Amazon SQS)?

a) Hosting relational databases  
b) Providing a fully managed message queue for decoupling applications  
c) Managing container orchestration  
d) Running analytics workloads

**Correct Answer:**  
**b) Providing a fully managed message queue for decoupling applications**

---

### 2. Which messaging pattern is primarily used by Amazon SQS?

a) Publish/Subscribe  
b) Request/Response  
c) Queue-based messaging  
d) Streaming pipeline

**Correct Answer:**  
**c) Queue-based messaging**

---

### 3. Which two types of queues does Amazon SQS provide?

a) Standard queues and FIFO queues  
b) Batch queues and streaming queues  
c) Active queues and passive queues  
d) Static queues and dynamic queues

**Correct Answer:**  
**a) Standard queues and FIFO queues**

---

### 4. Which SQS queue type provides **exactly-once message processing**?

a) Standard queue  
b) FIFO queue  
c) Priority queue  
d) Stream queue

**Correct Answer:**  
**b) FIFO queue**

---

### 5. Which SQS queue type provides **high throughput but at-least-once delivery**?

a) FIFO queue  
b) Standard queue  
c) Stream queue  
d) Static queue

**Correct Answer:**  
**b) Standard queue**

---

### 6. Which SQS feature prevents multiple consumers from processing the same message simultaneously?

a) Visibility timeout  
b) Message delay  
c) Queue policy  
d) Encryption policy

**Correct Answer:**  
**a) Visibility timeout**

---

### 7. What happens when the **visibility timeout expires** before a message is deleted?

a) The message is permanently deleted  
b) The message becomes visible again for processing  
c) The queue is locked  
d) The queue is deleted

**Correct Answer:**  
**b) The message becomes visible again for processing**

---

### 8. Which AWS service commonly processes messages from SQS queues using serverless functions?

a) AWS Lambda  
b) Amazon Route 53  
c) AWS Config  
d) AWS Backup

**Correct Answer:**  
**a) AWS Lambda**

---

### 9. Which feature allows messages to be stored temporarily when processing fails repeatedly?

a) Dead-letter queue (DLQ)  
b) Snapshot queue  
c) Priority queue  
d) Archive queue

**Correct Answer:**  
**a) Dead-letter queue (DLQ)**

---

### 10. Which service can send messages to an SQS queue?

a) AWS Lambda  
b) Amazon SNS  
c) Amazon EC2 applications  
d) All of the above

**Correct Answer:**  
**d) All of the above**

---

### 11. Which architecture pattern commonly uses SNS and SQS together?

a) Fan-out architecture  
b) Batch processing architecture  
c) DNS routing architecture  
d) Static hosting architecture

**Correct Answer:**  
**a) Fan-out architecture**

---

### 12. Which AWS service can monitor SQS queue metrics?

a) Amazon CloudWatch  
b) AWS Shield  
c) AWS Config  
d) AWS Backup

**Correct Answer:**  
**a) Amazon CloudWatch**

---

### 13. Which AWS service manages encryption keys for SQS messages?

a) AWS Key Management Service (KMS)  
b) AWS WAF  
c) AWS Shield  
d) AWS Config

**Correct Answer:**  
**a) AWS Key Management Service (KMS)**

---

### 14. Which feature allows delaying the delivery of messages to consumers?

a) Message delay  
b) Queue replication  
c) Visibility lock  
d) Load balancing

**Correct Answer:**  
**a) Message delay**

---

### 15. What is the maximum message retention period for Amazon SQS?

a) 1 day  
b) 7 days  
c) 14 days  
d) 30 days

**Correct Answer:**  
**c) 14 days**

---

### 16. Which architecture best demonstrates decoupling using SQS?

a) Web application → SQS → Worker instances  
b) EC2 → Route 53 → WAF  
c) DynamoDB → CloudFront → Shield  
d) EFS → ECS → NAT Gateway

**Correct Answer:**  
**a) Web application → SQS → Worker instances**

---

### 17. Which SQS feature ensures message ordering?

a) FIFO queue  
b) Standard queue  
c) Dead-letter queue  
d) Message delay

**Correct Answer:**  
**a) FIFO queue**

---

### 18. Which service is commonly used to distribute messages to multiple SQS queues?

a) Amazon SNS  
b) Amazon Route 53  
c) AWS Backup  
d) AWS Config

**Correct Answer:**  
**a) Amazon SNS**

---

### 19. A company wants to process background tasks asynchronously from a web application. Which service should they use?

a) Amazon SQS  
b) Amazon EFS  
c) Amazon Route 53  
d) AWS Shield

**Correct Answer:**  
**a) Amazon SQS**

---

### 20. Which statement best describes Amazon SQS?

a) A fully managed message queue for decoupling distributed applications  
b) A distributed relational database  
c) A serverless analytics engine  
d) A DNS routing service

**Correct Answer:**  
**a) A fully managed message queue for decoupling distributed applications**

---

✅ **Important SAA-C03 Exam Insight**

SQS questions usually test how it compares with other messaging services:

|Service|Best Use|
|---|---|
|**Amazon SQS**|Message queue for decoupling services|
|**Amazon SNS**|Pub/Sub notifications|
|**Amazon EventBridge**|Event-driven architecture|
|**Amazon MQ**|Managed message brokers|

---

If you want, I can also give you something **extremely useful for your SAA-C03 preparation**:

- **The AWS Messaging Decision Tree (SNS vs SQS vs EventBridge vs MQ vs Kinesis)**
    
- **50 tricky scenario questions for messaging services**
    
- **A visual guide to event-driven architectures in AWS**.
- 