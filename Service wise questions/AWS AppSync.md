[Appsync](../Notes%20-%20by%20topic/Appsync.md)

Here are **20 AWS SAA-C03–level practice questions about AWS AppSync**.  
These questions cover **GraphQL APIs, real-time applications, integrations, and security**, which are relevant concepts for the AWS Solutions Architect Associate exam.

---

# AWS AppSync – 20 Practice Questions (SAA-C03)

---

### 1. What is the primary purpose of AWS AppSync?

a) Hosting relational databases  
b) Creating managed GraphQL APIs for applications  
c) Running distributed data warehouses  
d) Managing DNS routing

**Correct Answer:**  
**b) Creating managed GraphQL APIs for applications**

---

### 2. Which API technology is used by AWS AppSync?

a) REST  
b) SOAP  
c) GraphQL  
d) gRPC

**Correct Answer:**  
**c) GraphQL**

---

### 3. Which AWS services can act as data sources for AppSync?

a) Amazon DynamoDB  
b) AWS Lambda  
c) Amazon RDS  
d) All of the above

**Correct Answer:**  
**d) All of the above**

---

### 4. What is the primary benefit of using GraphQL in AppSync?

a) Fixed response format  
b) Clients can request exactly the data they need  
c) Faster DNS resolution  
d) Automatic EC2 scaling

**Correct Answer:**  
**b) Clients can request exactly the data they need**

---

### 5. Which AppSync feature enables real-time updates to clients?

a) GraphQL subscriptions  
b) IAM policies  
c) CloudFront caching  
d) Route 53 failover

**Correct Answer:**  
**a) GraphQL subscriptions**

---

### 6. Which AWS authentication method is supported by AppSync?

a) AWS IAM  
b) Amazon Cognito  
c) API keys  
d) All of the above

**Correct Answer:**  
**d) All of the above**

---

### 7. A company wants to build a mobile application that synchronizes data in real time across devices. Which service is best suited?

a) AWS AppSync  
b) Amazon Route 53  
c) AWS Shield  
d) Amazon EFS

**Correct Answer:**  
**a) AWS AppSync**

---

### 8. Which AppSync feature helps manage the mapping between GraphQL requests and backend services?

a) Resolvers  
b) Load balancers  
c) Route tables  
d) Snapshots

**Correct Answer:**  
**a) Resolvers**

---

### 9. Which AWS service is commonly used as a database backend for AppSync?

a) Amazon DynamoDB  
b) Amazon Route 53  
c) AWS WAF  
d) Amazon CloudFront

**Correct Answer:**  
**a) Amazon DynamoDB**

---

### 10. Which AWS service can be used to implement custom business logic in AppSync?

a) AWS Lambda  
b) AWS Config  
c) AWS Backup  
d) AWS Shield

**Correct Answer:**  
**a) AWS Lambda**

---

### 11. Which type of applications commonly use AWS AppSync?

a) Real-time collaborative apps  
b) Mobile apps  
c) Web applications  
d) All of the above

**Correct Answer:**  
**d) All of the above**

---

### 12. Which service can provide user authentication for AppSync APIs?

a) Amazon Cognito  
b) AWS CloudTrail  
c) AWS Config  
d) AWS Inspector

**Correct Answer:**  
**a) Amazon Cognito**

---

### 13. Which feature enables offline data synchronization for mobile apps using AppSync?

a) DataStore  
b) IAM policies  
c) Elastic IP  
d) Route 53 routing

**Correct Answer:**  
**a) DataStore**

---

### 14. A company wants to reduce the number of API requests required by mobile clients. Which technology should they use?

a) GraphQL with AppSync  
b) REST APIs with EC2  
c) SOAP APIs  
d) FTP APIs

**Correct Answer:**  
**a) GraphQL with AppSync**

---

### 15. Which AWS service can be used to monitor AppSync API activity?

a) Amazon CloudWatch  
b) AWS Shield  
c) AWS Config  
d) AWS Backup

**Correct Answer:**  
**a) Amazon CloudWatch**

---

### 16. Which security feature allows restricting access to specific GraphQL operations?

a) Authorization rules  
b) DNS routing policies  
c) Elastic load balancing  
d) NAT gateways

**Correct Answer:**  
**a) Authorization rules**

---

### 17. Which service can store large media files referenced by AppSync APIs?

a) Amazon S3  
b) Amazon Route 53  
c) AWS Config  
d) AWS Backup

**Correct Answer:**  
**a) Amazon S3**

---

### 18. A developer wants to automatically update users when new messages arrive in a chat application. Which AppSync feature should be used?

a) GraphQL subscriptions  
b) CloudFront caching  
c) Route 53 failover  
d) Snapshot replication

**Correct Answer:**  
**a) GraphQL subscriptions**

---

### 19. Which architecture is commonly used with AppSync for serverless applications?

a) AppSync → Lambda → DynamoDB  
b) EC2 → Route 53 → WAF  
c) RDS → CloudFront → Shield  
d) EFS → ECS → NAT Gateway

**Correct Answer:**  
**a) AppSync → Lambda → DynamoDB**

---

### 20. Which statement best describes AWS AppSync?

a) A managed GraphQL service for building scalable APIs  
b) A distributed relational database  
c) A DNS management service  
d) A streaming data ingestion platform

**Correct Answer:**  
**a) A managed GraphQL service for building scalable APIs**

---

✅ **Important SAA-C03 Exam Insight**

AppSync questions usually test how it integrates with **serverless architectures**:

|Service|Role|
|---|---|
|**AWS AppSync**|GraphQL API layer|
|**Amazon Cognito**|User authentication|
|**AWS Lambda**|Backend business logic|
|**Amazon DynamoDB**|Data storage|

---

If you want, I can also give you **something extremely helpful for SAA-C03**:

- **A complete AWS Serverless Architecture Cheat Sheet** (Lambda, AppSync, API Gateway, DynamoDB)
    
- **40 scenario-based questions for serverless architectures**
    
- **A visual diagram of the AWS serverless stack used in the exam.**

Here are **20 AWS SAA-C03 level questions** focused on **AWS AppSync**.  
These questions cover **GraphQL APIs, real-time data, integrations, security, and architecture scenarios** relevant for the SAA-C03 exam.

---

# AWS AppSync — 20 Exam-Level Questions

### 1.

What is the primary purpose of AWS AppSync?

A) To deploy containerized applications  
B) To build scalable GraphQL APIs with real-time data synchronization  
C) To manage database replication  
D) To provide network load balancing

✅ **Answer:** B  
**Explanation:** AWS AppSync is a managed service that allows developers to create **GraphQL APIs** that interact with multiple data sources.

---

### 2.

Which API technology does AWS AppSync primarily support?

A) REST  
B) GraphQL  
C) SOAP  
D) gRPC

✅ **Answer:** B

---

### 3.

Which AWS service is commonly used as a data source for AppSync APIs?

A) Amazon DynamoDB  
B) Amazon S3  
C) Amazon RDS  
D) All of the above

✅ **Answer:** D

---

### 4.

Which feature allows AWS AppSync to update clients in real time when data changes?

A) GraphQL subscriptions  
B) Lambda triggers  
C) SNS notifications  
D) SQS polling

✅ **Answer:** A

---

### 5.

Which AWS compute service can be used as a resolver backend for AppSync?

A) AWS Lambda  
B) AWS Batch  
C) Amazon EC2  
D) AWS Glue

✅ **Answer:** A

---

### 6.

What is a **resolver** in AWS AppSync?

A) A database replication engine  
B) A function that connects GraphQL queries to data sources  
C) A network routing service  
D) A monitoring service

✅ **Answer:** B

---

### 7.

Which AWS database service integrates tightly with AppSync for serverless applications?

A) Amazon DynamoDB  
B) Amazon Aurora  
C) Amazon Redshift  
D) Amazon Neptune

✅ **Answer:** A  
**Explanation:** **Amazon DynamoDB** is commonly used with AppSync.

---

### 8.

Which AWS authentication methods are supported by AppSync?

A) AWS IAM  
B) Amazon Cognito User Pools  
C) API Keys  
D) All of the above

✅ **Answer:** D

---

### 9.

Which AWS service is commonly used with AppSync to manage user authentication?

A) Amazon Cognito  
B) AWS Config  
C) AWS Artifact  
D) AWS Glue

✅ **Answer:** A  
Authentication is often handled using **Amazon Cognito**.

---

### 10.

Which AWS service is used to cache GraphQL responses in AppSync to improve performance?

A) Amazon ElastiCache  
B) AppSync caching layer  
C) AWS CloudFront  
D) Amazon SQS

✅ **Answer:** B

---

### 11.

Which AppSync feature allows offline mobile applications to synchronize data when connectivity is restored?

A) Offline data synchronization  
B) Cloud replication  
C) Snapshot recovery  
D) API gateway integration

✅ **Answer:** A

---

### 12.

Which AWS service provides monitoring for AppSync APIs?

A) Amazon CloudWatch  
B) AWS Artifact  
C) AWS Inspector  
D) AWS Control Tower

✅ **Answer:** A  
Monitoring is provided by **Amazon CloudWatch**.

---

### 13.

Which AWS service is typically used alongside AppSync for serverless backend logic?

A) AWS Lambda  
B) Amazon EC2  
C) AWS Batch  
D) AWS Snowball

✅ **Answer:** A

---

### 14.

Which feature allows AppSync to aggregate multiple backend services into a single GraphQL API?

A) API federation  
B) Data source integration  
C) Lambda orchestration  
D) Network routing

✅ **Answer:** B

---

### 15.

Which scenario is best suited for AWS AppSync?

A) Building a mobile application with real-time data updates  
B) Hosting static websites  
C) Managing VPC routing  
D) Performing database backups

✅ **Answer:** A

---

### 16.

Which AWS service is commonly used with AppSync for serverless web applications?

A) AWS Amplify  
B) AWS Batch  
C) AWS OpsWorks  
D) AWS Control Tower

✅ **Answer:** A  
AppSync integrates with **AWS Amplify**.

---

### 17.

Which AWS service can send events to AppSync clients via real-time subscriptions?

A) Amazon EventBridge  
B) Amazon S3  
C) AWS Config  
D) AWS DataSync

✅ **Answer:** A

---

### 18.

What type of API response format does AppSync use?

A) XML  
B) JSON  
C) CSV  
D) Binary

✅ **Answer:** B

---

### 19.

Which advantage does AppSync provide compared to traditional REST APIs?

A) Allows clients to request only the data they need  
B) Eliminates the need for authentication  
C) Automatically encrypts all data  
D) Removes the need for databases

✅ **Answer:** A

---

### 20.

Which statement best describes AWS AppSync?

A) A managed service for building GraphQL APIs with real-time data and offline support  
B) A database service for analytics  
C) A service for deploying containers  
D) A service for monitoring cloud resources

✅ **Answer:** A

---

# Key SAA-C03 Concepts to Remember

### Core Components

|Component|Purpose|
|---|---|
|GraphQL API|Query interface|
|Resolver|Connects API to data sources|
|Data Sources|DynamoDB, Lambda, RDS, HTTP|
|Subscriptions|Real-time updates|

---

### Common AppSync Architecture

Client (Web/Mobile)  
↓  
AppSync GraphQL API  
↓  
Resolvers  
↓  
Data Sources (DynamoDB, Lambda, RDS, S3)

---

### Typical Use Cases

- Mobile applications with real-time updates
    
- Collaborative applications
    
- Chat applications
    
- Serverless APIs
    
- Data aggregation APIs
    

---

✅ **Important SAA-C03 Exam Tip**

If a question says:

- **"GraphQL API"**
    
- **"real-time data synchronization"**
    
- **"mobile apps with offline data support"**
    

→ The answer is **AWS AppSync**.

---

If you'd like, I can also generate:

- **30 very tricky serverless architecture questions** (AppSync vs API Gateway vs Lambda vs EventBridge).
    
- A **complete AWS API services comparison** — a **very common SAA-C03 exam topic**.