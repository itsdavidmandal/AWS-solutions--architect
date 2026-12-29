[Amazon EMR](../Notes%20-%20by%20topic/Amazon%20EMR.md)

Here are **20 AWS SAA-C03 level practice questions about Amazon EMR (Elastic MapReduce)**.  
These questions include **architecture, best practices, cost optimization, and real-world scenarios**, similar to what appears on the exam.

---

# Amazon EMR – 20 Practice Questions (SAA-C03)

---

### 1. What is the primary purpose of Amazon EMR?

a) Hosting relational databases  
b) Running big data processing frameworks such as Hadoop and Spark  
c) Managing container orchestration  
d) Providing serverless compute

**Correct Answer:**  
**b) Running big data processing frameworks such as Hadoop and Spark**

---

### 2. Which big data frameworks are commonly supported by Amazon EMR?

a) Apache Hadoop  
b) Apache Spark  
c) Apache Hive  
d) All of the above

**Correct Answer:**  
**d) All of the above**

---

### 3. What is the default distributed storage system used within EMR clusters?

a) Amazon EBS  
b) Hadoop Distributed File System (HDFS)  
c) Amazon DynamoDB  
d) Amazon Aurora

**Correct Answer:**  
**b) Hadoop Distributed File System (HDFS)**

---

### 4. A company wants to run large-scale data processing jobs without managing the underlying Hadoop infrastructure. Which service should they use?

a) Amazon EMR  
b) AWS Lambda  
c) Amazon RDS  
d) AWS Step Functions

**Correct Answer:**  
**a) Amazon EMR**

---

### 5. Which AWS service is commonly used with EMR to store persistent datasets?

a) Amazon S3  
b) Amazon Route 53  
c) AWS WAF  
d) Amazon SNS

**Correct Answer:**  
**a) Amazon S3**

---

### 6. What is the role of the **Master Node** in an EMR cluster?

a) Store backup data  
b) Manage cluster coordination and job scheduling  
c) Provide network routing  
d) Run Lambda functions

**Correct Answer:**  
**b) Manage cluster coordination and job scheduling**

---

### 7. Which node type in EMR performs the actual data processing tasks?

a) Core nodes and task nodes  
b) Master node only  
c) Storage nodes  
d) Network nodes

**Correct Answer:**  
**a) Core nodes and task nodes**

---

### 8. Which EMR node type stores data in HDFS?

a) Task node  
b) Core node  
c) Master node  
d) Edge node

**Correct Answer:**  
**b) Core node**

---

### 9. Which node type performs computation but does **not store data**?

a) Master node  
b) Core node  
c) Task node  
d) Gateway node

**Correct Answer:**  
**c) Task node**

---

### 10. A company wants to minimize costs for EMR workloads that are fault-tolerant. Which pricing option is best?

a) On-Demand Instances  
b) Reserved Instances  
c) Spot Instances  
d) Dedicated Hosts

**Correct Answer:**  
**c) Spot Instances**

---

### 11. Which EMR deployment option allows you to run Spark jobs without managing clusters?

a) EMR on EC2  
b) EMR on EKS  
c) EMR Serverless  
d) EMR Studio

**Correct Answer:**  
**c) EMR Serverless**

---

### 12. Which service allows users to interactively develop and run EMR workloads in a notebook environment?

a) Amazon SageMaker Studio  
b) EMR Studio  
c) AWS CloudShell  
d) AWS CodeBuild

**Correct Answer:**  
**b) EMR Studio**

---

### 13. Which storage option is recommended for long-term data storage when using EMR?

a) HDFS only  
b) Amazon S3  
c) Instance store  
d) Amazon EBS snapshots only

**Correct Answer:**  
**b) Amazon S3**

---

### 14. A company wants to query large datasets stored in S3 using SQL without provisioning servers. Which service should they use instead of EMR?

a) AWS Glue  
b) Amazon Athena  
c) Amazon EC2  
d) Amazon EFS

**Correct Answer:**  
**b) Amazon Athena**

---

### 15. What is a key benefit of using EMR over managing your own Hadoop cluster?

a) Unlimited storage  
b) Automatic cluster provisioning and scaling  
c) Free compute resources  
d) No networking required

**Correct Answer:**  
**b) Automatic cluster provisioning and scaling**

---

### 16. Which AWS feature allows EMR clusters to scale compute capacity dynamically?

a) Auto Scaling  
b) Route 53 health checks  
c) Elastic Load Balancing  
d) CloudFront distribution

**Correct Answer:**  
**a) Auto Scaling**

---

### 17. Which service is commonly used to orchestrate workflows that include EMR jobs?

a) AWS Step Functions  
b) AWS Shield  
c) AWS Inspector  
d) AWS Config

**Correct Answer:**  
**a) AWS Step Functions**

---

### 18. A data analytics company processes petabytes of clickstream data daily. Which AWS service is most appropriate for large-scale distributed processing?

a) Amazon EMR  
b) Amazon RDS  
c) Amazon ElastiCache  
d) Amazon CloudFront

**Correct Answer:**  
**a) Amazon EMR**

---

### 19. Which AWS service can be used to secure EMR data stored in S3?

a) AWS KMS encryption  
b) AWS WAF  
c) AWS Shield  
d) Amazon Route 53

**Correct Answer:**  
**a) AWS KMS encryption**

---

### 20. Which statement best describes Amazon EMR?

a) A serverless SQL query engine  
b) A distributed big-data processing platform using Hadoop ecosystem tools  
c) A relational database engine  
d) A DNS management service

**Correct Answer:**  
**b) A distributed big-data processing platform using Hadoop ecosystem tools**

---

✅ **SAA-C03 Exam Tip**

Many exam questions test your ability to **choose between EMR and other analytics services**:

|Service|Best For|
|---|---|
|**Amazon EMR**|Large-scale big data processing (Spark, Hadoop)|
|**Amazon Athena**|Serverless SQL queries on S3|
|**AWS Glue**|Serverless ETL|
|**Amazon Redshift**|Data warehouse analytics|

---

If you'd like, I can also give you **something extremely useful for the SAA-C03 exam**:

- **15 very tricky scenario questions comparing EMR vs Glue vs Athena vs Redshift** (these show up _a lot_ in the exam).