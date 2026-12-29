[Amazon Kinesis](../Notes%20-%20by%20topic/Amazon%20Kinesis.md)

Here are **20 AWS SAA-C03–level practice questions about Amazon Kinesis**.  
These include **conceptual knowledge, architecture, real-world scenarios, and best practices**, similar to what appears in the certification exam.

---

# Amazon Kinesis – 20 Practice Questions (SAA-C03)

---

### 1. What is the primary purpose of Amazon Kinesis?

a) Hosting relational databases  
b) Real-time data streaming and processing  
c) Managing container orchestration  
d) DNS routing

**Correct Answer:**  
**b) Real-time data streaming and processing**

---

### 2. Which component of Amazon Kinesis is used for ingesting and processing real-time data streams?

a) Kinesis Data Streams  
b) Kinesis Data Warehouse  
c) Kinesis Compute Engine  
d) Kinesis Load Balancer

**Correct Answer:**  
**a) Kinesis Data Streams**

---

### 3. Which Kinesis service allows streaming data to be automatically loaded into Amazon S3, Redshift, or OpenSearch?

a) Kinesis Data Streams  
b) Kinesis Data Firehose  
c) Kinesis Data Analytics  
d) Kinesis Video Streams

**Correct Answer:**  
**b) Kinesis Data Firehose**

---

### 4. Which Kinesis component enables real-time SQL-based analytics on streaming data?

a) Kinesis Data Streams  
b) Kinesis Data Firehose  
c) Kinesis Data Analytics  
d) Kinesis Studio

**Correct Answer:**  
**c) Kinesis Data Analytics**

---

### 5. Which service allows streaming video data to AWS for analytics or machine learning?

a) Kinesis Video Streams  
b) Kinesis Data Streams  
c) Amazon SQS  
d) Amazon SNS

**Correct Answer:**  
**a) Kinesis Video Streams**

---

### 6. What is a **Shard** in Kinesis Data Streams?

a) A compute instance  
b) A unit of throughput capacity in a stream  
c) A database partition  
d) A security component

**Correct Answer:**  
**b) A unit of throughput capacity in a stream**

---

### 7. What is the maximum default retention period for records in Kinesis Data Streams?

a) 1 hour  
b) 24 hours  
c) 7 days  
d) 30 days

**Correct Answer:**  
**c) 7 days**

---

### 8. Which AWS service is commonly used to process Kinesis Data Streams records with serverless functions?

a) AWS Lambda  
b) Amazon EC2  
c) AWS Glue  
d) AWS Batch

**Correct Answer:**  
**a) AWS Lambda**

---

### 9. A company collects clickstream data from millions of users in real time. Which service is the most appropriate for ingesting the data?

a) Amazon SQS  
b) Amazon Kinesis Data Streams  
c) Amazon RDS  
d) AWS DataSync

**Correct Answer:**  
**b) Amazon Kinesis Data Streams**

---

### 10. Which Kinesis feature automatically scales data delivery to destinations without managing infrastructure?

a) Kinesis Data Firehose  
b) Kinesis Data Streams  
c) Kinesis Data Analytics  
d) Kinesis Shard Manager

**Correct Answer:**  
**a) Kinesis Data Firehose**

---

### 11. A company wants to process IoT sensor data in real time using SQL queries. Which service should they use?

a) Amazon Athena  
b) Kinesis Data Analytics  
c) Amazon Redshift  
d) AWS Glue

**Correct Answer:**  
**b) Kinesis Data Analytics**

---

### 12. Which service can act as a consumer of Kinesis Data Streams to perform custom processing?

a) AWS Lambda  
b) Amazon EC2 applications  
c) Apache Spark on EMR  
d) All of the above

**Correct Answer:**  
**d) All of the above**

---

### 13. Which AWS service is commonly used as a destination for data delivered through Kinesis Data Firehose?

a) Amazon S3  
b) Amazon Redshift  
c) Amazon OpenSearch Service  
d) All of the above

**Correct Answer:**  
**d) All of the above**

---

### 14. A company wants to stream application logs to Amazon S3 with minimal management overhead. Which service should they use?

a) Kinesis Data Streams  
b) Kinesis Data Firehose  
c) AWS Data Pipeline  
d) Amazon SQS

**Correct Answer:**  
**b) Kinesis Data Firehose**

---

### 15. Which Kinesis component allows applications to replay streaming data for reprocessing?

a) Data retention in Kinesis Data Streams  
b) Data Firehose buffer  
c) Lambda retry logic  
d) CloudWatch logs

**Correct Answer:**  
**a) Data retention in Kinesis Data Streams**

---

### 16. Which feature enables scaling of Kinesis streams by increasing throughput capacity?

a) Adding shards  
b) Increasing EC2 instances  
c) Increasing S3 storage  
d) Increasing Lambda memory

**Correct Answer:**  
**a) Adding shards**

---

### 17. A company wants to analyze streaming financial transactions and detect fraud in real time. Which architecture is most appropriate?

a) Amazon S3 + Athena  
b) Kinesis Data Streams + Lambda  
c) Amazon RDS + EC2  
d) Amazon EFS + ECS

**Correct Answer:**  
**b) Kinesis Data Streams + Lambda**

---

### 18. Which service monitors Kinesis performance metrics and triggers alarms?

a) Amazon CloudWatch  
b) AWS Config  
c) AWS Trusted Advisor  
d) AWS Inspector

**Correct Answer:**  
**a) Amazon CloudWatch**

---

### 19. Which of the following best describes Amazon Kinesis?

a) A relational database service  
b) A distributed system for real-time data streaming  
c) A batch data processing system  
d) A DNS management platform

**Correct Answer:**  
**b) A distributed system for real-time data streaming**

---

### 20. Which architecture is commonly used for real-time analytics pipelines?

a) Kinesis → Lambda → S3 → Athena  
b) RDS → Route53 → WAF  
c) EC2 → EBS → ELB  
d) CloudFront → Route53 → Shield

**Correct Answer:**  
**a) Kinesis → Lambda → S3 → Athena**

---

✅ **Important SAA-C03 Exam Insight**

Many exam questions test the difference between **streaming vs batch analytics services**:

|Service|Best For|
|---|---|
|**Amazon Kinesis**|Real-time streaming data ingestion|
|**Amazon EMR**|Large-scale batch big-data processing|
|**AWS Glue**|Serverless ETL|
|**Amazon Athena**|Serverless SQL queries on S3|

---

If you'd like, I can also give you **something extremely useful for the SAA-C03 exam**:

- **15 tricky scenario questions comparing Kinesis vs SQS vs SNS vs MSK** (a _very common exam trap_)
    
- **A visual architecture diagram of the Kinesis ecosystem**
    
- **A high-yield “AWS Streaming Services Cheat Sheet.”**


