[Amazon MQ](../Notes%20-%20by%20topic/Amazon%20MQ.md)

Here are **20 AWS SAA-C03–level practice questions about Amazon MQ**.  
These questions cover **message brokers, messaging protocols, integrations, and migration scenarios**, which are relevant for the AWS Solutions Architect Associate exam.

---

# Amazon MQ – 20 Practice Questions (SAA-C03)

---

### 1. What is the primary purpose of Amazon MQ?

a) Running relational databases  
b) Hosting managed message brokers  
c) Managing container orchestration  
d) Running machine learning models

**Correct Answer:**  
**b) Hosting managed message brokers**

---

### 2. Which open-source message brokers are supported by Amazon MQ?

a) ActiveMQ  
b) RabbitMQ  
c) Both ActiveMQ and RabbitMQ  
d) Apache Kafka

**Correct Answer:**  
**c) Both ActiveMQ and RabbitMQ**

---

### 3. What is a common use case for Amazon MQ?

a) Hosting static websites  
b) Migrating existing message broker applications to AWS  
c) DNS routing  
d) Serverless ETL processing

**Correct Answer:**  
**b) Migrating existing message broker applications to AWS**

---

### 4. Which messaging protocols are supported by Amazon MQ with ActiveMQ?

a) AMQP  
b) MQTT  
c) STOMP  
d) All of the above

**Correct Answer:**  
**d) All of the above**

---

### 5. Which type of architecture commonly uses message brokers like Amazon MQ?

a) Monolithic architecture  
b) Microservices architecture  
c) DNS routing architecture  
d) Batch processing architecture

**Correct Answer:**  
**b) Microservices architecture**

---

### 6. Which AWS service is commonly used as an alternative to Amazon MQ for fully managed messaging?

a) Amazon SQS  
b) Amazon Route 53  
c) AWS Backup  
d) AWS Shield

**Correct Answer:**  
**a) Amazon SQS**

---

### 7. Which scenario best fits Amazon MQ?

a) Building a new serverless messaging system  
b) Migrating an existing ActiveMQ application to AWS  
c) Running SQL analytics queries  
d) Managing DNS traffic

**Correct Answer:**  
**b) Migrating an existing ActiveMQ application to AWS**

---

### 8. Which AWS service can monitor Amazon MQ metrics and performance?

a) Amazon CloudWatch  
b) AWS Config  
c) AWS Backup  
d) AWS Inspector

**Correct Answer:**  
**a) Amazon CloudWatch**

---

### 9. Which feature of Amazon MQ improves availability?

a) Multi-AZ deployment  
b) Elastic IP  
c) CloudFront caching  
d) Route 53 failover

**Correct Answer:**  
**a) Multi-AZ deployment**

---

### 10. Which AWS service manages encryption keys used for Amazon MQ data at rest?

a) AWS KMS  
b) AWS WAF  
c) AWS Shield  
d) AWS Config

**Correct Answer:**  
**a) AWS KMS**

---

### 11. Which networking configuration allows Amazon MQ brokers to operate securely within a private network?

a) VPC deployment  
b) Elastic IP  
c) NAT gateway  
d) Route 53 routing

**Correct Answer:**  
**a) VPC deployment**

---

### 12. Which AWS service can trigger serverless processing of messages consumed from Amazon MQ?

a) AWS Lambda  
b) Amazon Route 53  
c) AWS Backup  
d) AWS Config

**Correct Answer:**  
**a) AWS Lambda**

---

### 13. Which type of messaging pattern is commonly used with message brokers like Amazon MQ?

a) Publish/Subscribe  
b) Point-to-point messaging  
c) Event streaming  
d) Both A and B

**Correct Answer:**  
**d) Both A and B**

---

### 14. Which AWS messaging service is designed specifically for event-driven architectures instead of traditional message brokers?

a) Amazon EventBridge  
b) Amazon MQ  
c) Amazon Route 53  
d) AWS Backup

**Correct Answer:**  
**a) Amazon EventBridge**

---

### 15. A company has an existing RabbitMQ application running on-premises. They want to migrate it to AWS without changing the application code. Which service should they use?

a) Amazon MQ  
b) Amazon SQS  
c) Amazon SNS  
d) Amazon DynamoDB

**Correct Answer:**  
**a) Amazon MQ**

---

### 16. Which AWS service is commonly used as a lightweight queueing service compared to Amazon MQ?

a) Amazon SQS  
b) Amazon EFS  
c) Amazon Route 53  
d) AWS Shield

**Correct Answer:**  
**a) Amazon SQS**

---

### 17. Which statement best describes Amazon MQ?

a) A managed message broker service  
b) A distributed relational database  
c) A serverless analytics engine  
d) A DNS management service

**Correct Answer:**  
**a) A managed message broker service**

---

### 18. Which architecture might include Amazon MQ?

a) Microservices communicating through message queues  
b) Static website hosting  
c) DNS load balancing  
d) Batch ETL pipelines

**Correct Answer:**  
**a) Microservices communicating through message queues**

---

### 19. Which security feature protects communication with Amazon MQ brokers?

a) TLS encryption  
b) DNS encryption  
c) NAT routing  
d) Snapshot replication

**Correct Answer:**  
**a) TLS encryption**

---

### 20. Which statement best describes when to use Amazon MQ?

a) When migrating existing messaging systems using standard protocols  
b) When building serverless analytics pipelines  
c) When running relational databases  
d) When performing real-time search analytics

**Correct Answer:**  
**a) When migrating existing messaging systems using standard protocols**

---

✅ **Important SAA-C03 Exam Insight**

Many exam questions test the difference between **AWS messaging services**:

|Service|Best Use|
|---|---|
|**Amazon MQ**|Managed ActiveMQ/RabbitMQ brokers|
|**Amazon SQS**|Simple message queue|
|**Amazon SNS**|Pub/Sub notifications|
|**Amazon EventBridge**|Event-driven architectures|

---

If you're preparing seriously for **SAA-C03**, I can also give you:

- **A Messaging Services Decision Tree (MQ vs SQS vs SNS vs EventBridge vs Kinesis)**
    
- **50 very tricky exam scenario questions from messaging and integration services**
    
- **The top 30 architecture patterns tested in the SAA-C03 exam**.