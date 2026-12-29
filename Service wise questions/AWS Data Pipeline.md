[AWS Data Pipeline](../Notes%20-%20by%20topic/AWS%20Data%20Pipeline.md)

Here are **20 SAA-C03 level practice questions about AWS Data Pipeline**, covering architecture, use cases, features, and best practices.

---

# AWS Data Pipeline – 20 Practice Questions (SAA-C03)

---

### 1. What is the primary purpose of AWS Data Pipeline?

a) Real-time data streaming  
b) Automating the movement and transformation of data between AWS services  
c) Hosting relational databases  
d) Managing serverless workflows

**Correct Answer:**  
**b) Automating the movement and transformation of data between AWS services**

---

### 2. Which of the following services can AWS Data Pipeline commonly move data between?

a) Amazon S3  
b) Amazon RDS  
c) Amazon DynamoDB  
d) All of the above

**Correct Answer:**  
**d) All of the above**

---

### 3. Which compute service is typically used by AWS Data Pipeline to process tasks?

a) Amazon EC2  
b) AWS Lambda  
c) Amazon ECS  
d) AWS Fargate

**Correct Answer:**  
**a) Amazon EC2**

---

### 4. What type of workflows can AWS Data Pipeline automate?

a) Batch data processing workflows  
b) Continuous streaming analytics  
c) Web application hosting  
d) DNS management

**Correct Answer:**  
**a) Batch data processing workflows**

---

### 5. A company wants to move data nightly from Amazon RDS to Amazon S3 for analytics. Which AWS service can automate this scheduled process?

a) AWS Data Pipeline  
b) Amazon Kinesis  
c) AWS WAF  
d) Amazon CloudFront

**Correct Answer:**  
**a) AWS Data Pipeline**

---

### 6. Which AWS service has largely replaced AWS Data Pipeline for many modern data workflows?

a) AWS Step Functions  
b) AWS Glue  
c) Amazon SQS  
d) Amazon SNS

**Correct Answer:**  
**b) AWS Glue**

_(Important exam concept: Data Pipeline is older; Glue is often preferred for ETL.)_

---

### 7. Which component of AWS Data Pipeline defines the data to be processed?

a) Activity  
b) Resource  
c) Data Node  
d) Schedule

**Correct Answer:**  
**c) Data Node**

---

### 8. In AWS Data Pipeline, what does an **Activity** represent?

a) The data source  
b) The compute instance  
c) The work performed on data  
d) The IAM role

**Correct Answer:**  
**c) The work performed on data**

---

### 9. What is the role of **Resources** in AWS Data Pipeline?

a) Store metadata  
b) Execute activities using compute resources  
c) Manage security policies  
d) Monitor logs

**Correct Answer:**  
**b) Execute activities using compute resources**

---

### 10. Which feature of AWS Data Pipeline improves reliability when tasks fail?

a) Automatic retries and failure notifications  
b) DNS failover  
c) VPC peering  
d) IAM access control

**Correct Answer:**  
**a) Automatic retries and failure notifications**

---

### 11. Which AWS service can be used to receive notifications when a Data Pipeline task fails?

a) Amazon SNS  
b) Amazon SQS  
c) AWS CloudTrail  
d) AWS Config

**Correct Answer:**  
**a) Amazon SNS**

---

### 12. A company needs to run a daily ETL job to transform S3 data before storing it in Amazon Redshift. Which AWS service can orchestrate this pipeline?

a) AWS Data Pipeline  
b) Amazon CloudFront  
c) AWS Shield  
d) Amazon Route 53

**Correct Answer:**  
**a) AWS Data Pipeline**

---

### 13. Which of the following is TRUE about AWS Data Pipeline?

a) It is fully serverless  
b) It requires defining pipeline objects like activities and data nodes  
c) It only works with Amazon S3  
d) It does not support scheduling

**Correct Answer:**  
**b) It requires defining pipeline objects like activities and data nodes**

---

### 14. Which AWS service allows monitoring of AWS Data Pipeline execution logs?

a) Amazon CloudWatch  
b) AWS Config  
c) AWS IAM  
d) AWS Trusted Advisor

**Correct Answer:**  
**a) Amazon CloudWatch**

---

### 15. A company wants to ensure that pipeline jobs only run when data is available. Which feature helps accomplish this?

a) Precondition checks  
b) IAM roles  
c) Elastic Load Balancing  
d) Auto Scaling

**Correct Answer:**  
**a) Precondition checks**

---

### 16. What type of data processing workload is AWS Data Pipeline best suited for?

a) Real-time event processing  
b) Batch data workflows  
c) Container orchestration  
d) API management

**Correct Answer:**  
**b) Batch data workflows**

---

### 17. Which of the following best describes AWS Data Pipeline scheduling capabilities?

a) Only manual execution  
b) Cron-like scheduling and dependencies  
c) Real-time streaming triggers only  
d) Automatic scaling of EC2 instances

**Correct Answer:**  
**b) Cron-like scheduling and dependencies**

---

### 18. A company needs to copy data regularly from DynamoDB to S3 for backup and analytics. Which AWS service could orchestrate this process?

a) AWS Data Pipeline  
b) AWS Shield  
c) AWS WAF  
d) Amazon Route 53

**Correct Answer:**  
**a) AWS Data Pipeline**

---

### 19. Which of the following best describes AWS Data Pipeline?

a) A managed ETL orchestration service  
b) A relational database service  
c) A distributed caching service  
d) A streaming analytics platform

**Correct Answer:**  
**a) A managed ETL orchestration service**

---

### 20. A solutions architect wants to build modern serverless ETL pipelines instead of using AWS Data Pipeline. Which service is MOST recommended?

a) AWS Glue  
b) Amazon EC2  
c) AWS Batch  
d) Amazon Route 53

**Correct Answer:**  
**a) AWS Glue**

---

✅ **Important SAA-C03 Exam Insight**

Examiners often test your ability to **distinguish AWS Data Pipeline from modern alternatives**:

|Service|Purpose|
|---|---|
|**AWS Data Pipeline**|Scheduled batch data movement and transformation|
|**AWS Glue**|Serverless ETL and data catalog|
|**AWS Step Functions**|Workflow orchestration|
|**Amazon Kinesis**|Real-time streaming data|

---

If you'd like, I can also give you:

- **15 extremely tricky SAA-C03 scenario questions about Data Engineering services (Glue vs Data Pipeline vs Step Functions vs Kinesis)**
    
- **A visual architecture diagram of AWS Data Pipeline**
    
- **A high-yield “AWS Analytics Services Cheat Sheet” for the exam** (very useful for SAA-C03).