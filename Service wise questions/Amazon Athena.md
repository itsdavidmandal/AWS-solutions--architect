[Athena](../Notes%20-%20by%20topic/Athena.md)


# Amazon Athena – 20 Practice Questions (SAA-C03)

---

### 1. What is Amazon Athena primarily used for?

a) Running relational databases  
b) Querying data stored in Amazon S3 using SQL  
c) Processing streaming data  
d) Hosting NoSQL databases

**Correct Answer:**  
**b) Querying data stored in Amazon S3 using SQL**

---

### 2. Which architecture component does Amazon Athena rely on to store the data it queries?

a) Amazon RDS  
b) Amazon DynamoDB  
c) Amazon S3  
d) Amazon EFS

**Correct Answer:**  
**c) Amazon S3**

---

### 3. Which query engine does Amazon Athena use under the hood?

a) Apache Spark  
b) Apache Hive  
c) Presto (Trino)  
d) Apache Flink

**Correct Answer:**  
**c) Presto (Trino)**

---

### 4. A company stores large log files in Amazon S3 and wants to analyze them without provisioning infrastructure. Which service should they use?

a) Amazon Redshift  
b) Amazon Athena  
c) Amazon EMR  
d) AWS Glue

**Correct Answer:**  
**b) Amazon Athena**

---

### 5. How does Amazon Athena charge customers?

a) Based on number of queries executed  
b) Based on compute hours used  
c) Based on amount of data scanned per query  
d) Based on number of users

**Correct Answer:**  
**c) Based on amount of data scanned per query**

---

### 6. Which AWS service is commonly used with Athena to create and manage the metadata catalog?

a) AWS Glue Data Catalog  
b) AWS Config  
c) AWS Lake Formation  
d) Amazon RDS

**Correct Answer:**  
**a) AWS Glue Data Catalog**

---

### 7. A solutions architect wants to reduce Athena query costs when analyzing large datasets stored in S3. What is the BEST approach?

a) Increase query concurrency  
b) Compress and partition the data  
c) Use larger EC2 instances  
d) Increase Athena memory allocation

**Correct Answer:**  
**b) Compress and partition the data**

---

### 8. Which data formats help improve query performance and reduce costs in Athena?

a) JSON and CSV  
b) TXT and XML  
c) Parquet and ORC  
d) HTML and YAML

**Correct Answer:**  
**c) Parquet and ORC**

---

### 9. A company stores application logs in Amazon S3 and wants to query them using SQL without managing infrastructure. Which architecture best fits this requirement?

a) Amazon EC2 + MySQL  
b) Amazon Athena + S3  
c) Amazon DynamoDB + Lambda  
d) Amazon RDS + CloudWatch

**Correct Answer:**  
**b) Amazon Athena + S3**

---

### 10. What AWS service can automatically crawl data in S3 and generate Athena tables?

a) AWS Glue Crawler  
b) AWS DataSync  
c) AWS DMS  
d) AWS Config

**Correct Answer:**  
**a) AWS Glue Crawler**

---

### 11. Which statement about Amazon Athena is TRUE?

a) It requires provisioning EC2 instances  
b) It is a serverless interactive query service  
c) It stores data internally  
d) It requires manual scaling

**Correct Answer:**  
**b) It is a serverless interactive query service**

---

### 12. A company wants to secure Athena query results stored in Amazon S3. Which option should they use?

a) IAM roles only  
b) Enable encryption using AWS KMS  
c) Use EC2 security groups  
d) Use VPC peering

**Correct Answer:**  
**b) Enable encryption using AWS KMS**

---

### 13. Which service can visualize Athena query results for dashboards?

a) Amazon CloudWatch  
b) Amazon QuickSight  
c) AWS Config  
d) AWS Inspector

**Correct Answer:**  
**b) Amazon QuickSight**

---

### 14. A company wants to restrict which S3 data users can query using Athena. Which service provides centralized access control for this?

a) AWS Lake Formation  
b) AWS IAM Access Analyzer  
c) AWS WAF  
d) AWS Systems Manager

**Correct Answer:**  
**a) AWS Lake Formation**

---

### 15. Which of the following file organizations improves Athena query performance?

a) Single large file  
b) Random file structure  
c) Partitioned datasets  
d) Multiple duplicate files

**Correct Answer:**  
**c) Partitioned datasets**

---

### 16. A company frequently runs the same Athena query. What feature helps improve performance?

a) Query result reuse  
b) Auto scaling groups  
c) EC2 caching  
d) DynamoDB Accelerator

**Correct Answer:**  
**a) Query result reuse**

---

### 17. Which AWS service allows Athena to query data directly in other AWS services like CloudTrail or VPC Flow Logs?

a) Athena Federated Query  
b) AWS Lambda Extensions  
c) AWS Systems Manager  
d) AWS Backup

**Correct Answer:**  
**a) Athena Federated Query**

---

### 18. Which authentication mechanism controls access to Athena?

a) IAM policies and roles  
b) EC2 key pairs  
c) Security groups  
d) NACLs

**Correct Answer:**  
**a) IAM policies and roles**

---

### 19. A company wants to analyze CloudTrail logs stored in S3 quickly without loading them into a database. What is the MOST efficient solution?

a) Amazon Athena  
b) Amazon RDS  
c) Amazon EC2 with MySQL  
d) Amazon Aurora

**Correct Answer:**  
**a) Amazon Athena**

---

### 20. Which statement best describes Amazon Athena?

a) A fully managed relational database  
b) A serverless SQL query service for S3 data  
c) A NoSQL database service  
d) A data warehouse service

**Correct Answer:**  
**b) A serverless SQL query service for S3 data**

---

If you'd like, I can also give you:

- **20 harder exam-level scenario questions for Athena (very similar to the real SAA-C03 exam)**
    
- **Athena cheat sheet for SAA-C03 (high-yield facts)**
    
- **Athena vs Redshift vs EMR vs Glue comparison** (very common exam trap).