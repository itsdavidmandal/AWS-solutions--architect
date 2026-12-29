[AWS Glue](../Notes%20-%20by%20topic/AWS%20Glue.md)

Here are **20 AWS SAA-C03–level practice questions about AWS Glue**.  
These questions cover **architecture, ETL concepts, Glue components, performance optimization, and real-world scenarios** commonly tested in the exam.

---

# AWS Glue – 20 Practice Questions (SAA-C03)

---

### 1. What is the primary purpose of AWS Glue?

a) Hosting relational databases  
b) Performing serverless ETL (Extract, Transform, Load) operations  
c) Managing container orchestration  
d) Running distributed machine learning workloads

**Correct Answer:**  
**b) Performing serverless ETL (Extract, Transform, Load) operations**

---

### 2. Which component of AWS Glue automatically scans data sources and infers schema?

a) Glue Jobs  
b) Glue Crawlers  
c) Glue Workflows  
d) Glue Studio

**Correct Answer:**  
**b) Glue Crawlers**

---

### 3. Where does AWS Glue store metadata about datasets?

a) Amazon DynamoDB  
b) AWS Glue Data Catalog  
c) Amazon RDS  
d) Amazon CloudWatch

**Correct Answer:**  
**b) AWS Glue Data Catalog**

---

### 4. A company wants to transform raw data stored in Amazon S3 and load it into a data warehouse. Which service is best suited?

a) Amazon EC2  
b) AWS Glue  
c) Amazon Route 53  
d) AWS Shield

**Correct Answer:**  
**b) AWS Glue**

---

### 5. Which programming languages are supported for AWS Glue ETL jobs?

a) Python and Scala  
b) Java and Go  
c) C++ and Rust  
d) PHP and Ruby

**Correct Answer:**  
**a) Python and Scala**

---

### 6. Which distributed data processing framework does AWS Glue primarily use?

a) Apache Flink  
b) Apache Spark  
c) Apache Kafka  
d) Apache Cassandra

**Correct Answer:**  
**b) Apache Spark**

---

### 7. Which AWS analytics service commonly uses the Glue Data Catalog as its metadata store?

a) Amazon Athena  
b) Amazon Redshift Spectrum  
c) Amazon EMR  
d) All of the above

**Correct Answer:**  
**d) All of the above**

---

### 8. A company wants to run ETL jobs without managing servers. Which Glue feature enables this?

a) Serverless architecture  
b) Dedicated EC2 clusters  
c) Managed containers  
d) Kubernetes orchestration

**Correct Answer:**  
**a) Serverless architecture**

---

### 9. What is the purpose of **Glue Studio**?

a) Monitor logs  
b) Visual interface to create and manage ETL jobs  
c) Manage IAM permissions  
d) Deploy Lambda functions

**Correct Answer:**  
**b) Visual interface to create and manage ETL jobs**

---

### 10. Which storage service is most commonly used as the data source for Glue jobs?

a) Amazon S3  
b) Amazon EBS  
c) Amazon DynamoDB only  
d) Amazon Route 53

**Correct Answer:**  
**a) Amazon S3**

---

### 11. What does the **Extract** step in ETL refer to?

a) Transforming data into new formats  
b) Loading data into a warehouse  
c) Collecting data from various sources  
d) Encrypting data

**Correct Answer:**  
**c) Collecting data from various sources**

---

### 12. A company wants to analyze data stored in S3 using SQL queries without loading it into a database. Which service integrates with Glue to enable this?

a) Amazon Athena  
b) Amazon CloudFront  
c) AWS Shield  
d) Amazon Route 53

**Correct Answer:**  
**a) Amazon Athena**

---

### 13. Which feature allows AWS Glue to orchestrate multiple ETL jobs?

a) Glue Triggers  
b) Glue Workflows  
c) Glue Crawlers  
d) Glue Endpoints

**Correct Answer:**  
**b) Glue Workflows**

---

### 14. A company has data stored in multiple formats such as JSON, CSV, and Parquet. Which Glue feature helps discover schema automatically?

a) Glue Crawlers  
b) Glue Workflows  
c) Glue Jobs  
d) Glue Studio

**Correct Answer:**  
**a) Glue Crawlers**

---

### 15. Which service allows AWS Glue to securely access encrypted data stored in S3?

a) AWS KMS  
b) AWS WAF  
c) AWS Shield  
d) AWS Direct Connect

**Correct Answer:**  
**a) AWS KMS**

---

### 16. Which Glue component defines the logic for ETL operations?

a) Glue Job  
b) Glue Crawler  
c) Glue Endpoint  
d) Glue Dataset

**Correct Answer:**  
**a) Glue Job**

---

### 17. Which AWS service is often used as a destination for transformed data from Glue jobs?

a) Amazon Redshift  
b) Amazon S3  
c) Amazon RDS  
d) All of the above

**Correct Answer:**  
**d) All of the above**

---

### 18. A company wants to reduce costs and improve performance when querying transformed datasets. Which data format is recommended?

a) CSV  
b) TXT  
c) Parquet  
d) XML

**Correct Answer:**  
**c) Parquet**

---

### 19. Which AWS service can visualize analytics results from datasets prepared using Glue?

a) Amazon QuickSight  
b) AWS WAF  
c) Amazon Route 53  
d) AWS Shield

**Correct Answer:**  
**a) Amazon QuickSight**

---

### 20. Which statement best describes AWS Glue?

a) A serverless data integration and ETL service  
b) A relational database management system  
c) A container orchestration platform  
d) A DNS routing service

**Correct Answer:**  
**a) A serverless data integration and ETL service**

---

✅ **Important SAA-C03 Exam Insight**

Many exam questions test the difference between analytics services:

|Service|Primary Use|
|---|---|
|**AWS Glue**|Serverless ETL and data catalog|
|**Amazon Athena**|Serverless SQL queries on S3|
|**Amazon EMR**|Big data processing (Spark/Hadoop clusters)|
|**Amazon Redshift**|Data warehouse for analytics|

---

If you want, I can also give you a **very important SAA-C03 concept that appears frequently in exams**:

**“AWS Analytics Decision Tree”**  
(How to instantly choose between **Glue vs Athena vs EMR vs Redshift vs Kinesis** in exam questions).