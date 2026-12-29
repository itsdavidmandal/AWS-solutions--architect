[Amazon Managed Streaming for Apache Kafka (Amazon MSK)](../Notes%20-%20by%20topic/Amazon%20Managed%20Streaming%20for%20Apache%20Kafka%20(Amazon%20MSK).md)

Here are **20 AWS SAA-C03–level practice questions about Amazon Managed Streaming for Apache Kafka (Amazon MSK)**.  
These include **architecture, use cases, integrations, and best practices**, similar to questions seen in the certification exam.

---

# Amazon MSK – 20 Practice Questions (SAA-C03)

---

### 1. What is the primary purpose of Amazon Managed Streaming for Apache Kafka (Amazon MSK)?

a) Hosting relational databases  
b) Running managed Apache Kafka clusters for streaming data  
c) Running serverless ETL pipelines  
d) Managing DNS routing

**Correct Answer:**  
**b) Running managed Apache Kafka clusters for streaming data**

---

### 2. What type of workloads is Amazon MSK primarily designed for?

a) Batch data processing  
b) Real-time streaming data pipelines  
c) DNS management  
d) Static web hosting

**Correct Answer:**  
**b) Real-time streaming data pipelines**

---

### 3. Which open-source technology powers Amazon MSK?

a) Apache Spark  
b) Apache Kafka  
c) Apache Hadoop  
d) Apache Flink

**Correct Answer:**  
**b) Apache Kafka**

---

### 4. Which component in Kafka represents a stream of records grouped by category?

a) Topic  
b) Broker  
c) Partition  
d) Consumer

**Correct Answer:**  
**a) Topic**

---

### 5. In a Kafka architecture, what is a **broker**?

a) A producer of data  
b) A server that stores and manages Kafka data  
c) A monitoring service  
d) A security component

**Correct Answer:**  
**b) A server that stores and manages Kafka data**

---

### 6. Which AWS service can be used to process data streams from Amazon MSK using serverless functions?

a) AWS Lambda  
b) Amazon EC2  
c) AWS Glue  
d) AWS DataSync

**Correct Answer:**  
**a) AWS Lambda**

---

### 7. Which feature of Amazon MSK improves fault tolerance?

a) Multi-AZ deployment of brokers  
b) Elastic IP addresses  
c) CloudFront caching  
d) Route 53 routing policies

**Correct Answer:**  
**a) Multi-AZ deployment of brokers**

---

### 8. A company needs to process millions of IoT sensor events in real time with an open-source streaming platform. Which AWS service should they use?

a) Amazon MSK  
b) Amazon RDS  
c) Amazon CloudFront  
d) AWS WAF

**Correct Answer:**  
**a) Amazon MSK**

---

### 9. Which service can be used to store streaming data processed from MSK?

a) Amazon S3  
b) Amazon DynamoDB  
c) Amazon Redshift  
d) All of the above

**Correct Answer:**  
**d) All of the above**

---

### 10. Which service is commonly used for analytics on streaming data coming from Kafka topics?

a) Amazon EMR  
b) AWS Lambda  
c) Amazon OpenSearch Service  
d) All of the above

**Correct Answer:**  
**d) All of the above**

---

### 11. What is the purpose of **partitions** in Kafka?

a) Increase storage capacity  
b) Enable parallel processing and scalability  
c) Provide encryption  
d) Control IAM permissions

**Correct Answer:**  
**b) Enable parallel processing and scalability**

---

### 12. Which component sends data into Kafka topics?

a) Producer  
b) Consumer  
c) Broker  
d) Coordinator

**Correct Answer:**  
**a) Producer**

---

### 13. Which component reads and processes data from Kafka topics?

a) Producer  
b) Consumer  
c) Broker  
d) Controller

**Correct Answer:**  
**b) Consumer**

---

### 14. Which AWS feature helps secure data in transit for Amazon MSK clusters?

a) TLS encryption  
b) Route 53 routing policies  
c) EC2 key pairs  
d) Elastic IP

**Correct Answer:**  
**a) TLS encryption**

---

### 15. Which AWS service can be used to monitor MSK cluster performance?

a) Amazon CloudWatch  
b) AWS Config  
c) AWS Backup  
d) AWS Inspector

**Correct Answer:**  
**a) Amazon CloudWatch**

---

### 16. Which MSK deployment type removes the need to manage Kafka brokers and clusters?

a) MSK Serverless  
b) MSK Standard  
c) MSK EC2 mode  
d) MSK Container mode

**Correct Answer:**  
**a) MSK Serverless**

---

### 17. A company wants to build a log ingestion pipeline using Kafka but does not want to manage infrastructure. Which service should they choose?

a) Amazon MSK  
b) Amazon SQS  
c) Amazon SNS  
d) AWS Data Pipeline

**Correct Answer:**  
**a) Amazon MSK**

---

### 18. Which of the following best describes Amazon MSK?

a) A managed Apache Kafka streaming service  
b) A distributed SQL database  
c) A DNS management system  
d) A batch data warehouse

**Correct Answer:**  
**a) A managed Apache Kafka streaming service**

---

### 19. Which service can deliver Kafka streaming data directly to Amazon S3 with minimal operational effort?

a) Kinesis Data Firehose  
b) AWS Lambda  
c) Amazon EC2  
d) Amazon RDS

**Correct Answer:**  
**a) Kinesis Data Firehose**

---

### 20. A company wants to build an event-driven microservices architecture using Kafka topics. Which AWS service provides a managed Kafka platform?

a) Amazon MSK  
b) Amazon EFS  
c) Amazon Route 53  
d) AWS Shield

**Correct Answer:**  
**a) Amazon MSK**

---

✅ **Important SAA-C03 Exam Insight**

Questions often test the difference between **AWS streaming services**:

|Service|Best Use|
|---|---|
|**Amazon Kinesis**|Native AWS streaming ingestion|
|**Amazon MSK**|Managed Apache Kafka clusters|
|**Amazon SQS**|Message queue for decoupling services|
|**Amazon SNS**|Pub/Sub notifications|

---

If you're preparing seriously for **SAA-C03**, I can also give you:

- **30 extremely tricky exam-style questions comparing Kinesis vs MSK vs SQS vs SNS** (very common exam trap).
    
- **A visual architecture diagram of the AWS streaming ecosystem.**
    
- **A 1-page “AWS Analytics Services Decision Tree”** that helps answer exam questions in **under 10 seconds**.