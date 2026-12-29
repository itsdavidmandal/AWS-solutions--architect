
[AWS Lambda](../Notes%20-%20by%20topic/AWS%20Lambda.md)

Here are **20 AWS SAA-C03–level questions on AWS Lambda**, covering **serverless architecture, event-driven processing, integrations, security, and best practices**.

---

# AWS Lambda – SAA-C03 Practice Questions

---

### 1. What is AWS Lambda?

A) A container orchestration service  
B) A serverless compute service that runs code in response to events  
C) A database service  
D) A load balancing service

✅ **Correct Answer:** B  
**Explanation:** AWS Lambda is a **serverless compute service** that automatically runs code in response to events and manages the underlying infrastructure.

---

### 2. Which of the following best describes AWS Lambda's pricing model?

A) Pay per EC2 instance hour  
B) Pay for requests and execution duration  
C) Fixed monthly subscription  
D) Pay per storage volume

✅ **Correct Answer:** B

---

### 3. What is the maximum execution time for a single AWS Lambda invocation?

A) 5 minutes  
B) 10 minutes  
C) 15 minutes  
D) 30 minutes

✅ **Correct Answer:** C  
**Explanation:** AWS Lambda has a **maximum execution time of 15 minutes**.

---

### 4. Which AWS services commonly trigger Lambda functions? (Choose two)

A) Amazon S3  
B) Amazon DynamoDB Streams  
C) Amazon EBS  
D) AWS Direct Connect

✅ **Correct Answers:** A, B

---

### 5. Which AWS service is commonly used to expose Lambda functions as REST APIs?

A) Amazon API Gateway  
B) Amazon Route 53  
C) AWS Direct Connect  
D) Amazon Athena

✅ **Correct Answer:** A

---

### 6. What is an **event source** in AWS Lambda?

A) A server that runs the function  
B) An AWS service or application that triggers the Lambda function  
C) A database connection  
D) A VPC configuration

✅ **Correct Answer:** B

---

### 7. Which AWS service stores Lambda function logs by default?

A) Amazon CloudWatch Logs  
B) Amazon S3  
C) AWS CloudTrail  
D) Amazon DynamoDB

✅ **Correct Answer:** A

---

### 8. Which AWS service records API calls made to Lambda for auditing?

A) AWS CloudTrail  
B) AWS Config  
C) Amazon Athena  
D) AWS Glue

✅ **Correct Answer:** A

---

### 9. Which programming languages are supported by AWS Lambda? (Choose two)

A) Python  
B) Node.js  
C) Oracle PL/SQL  
D) Microsoft Access

✅ **Correct Answers:** A, B

---

### 10. What is the purpose of a **Lambda execution role**?

A) Allow Lambda to access AWS services  
B) Provide DNS routing  
C) Store application logs  
D) Monitor performance metrics

✅ **Correct Answer:** A

---

### 11. Which AWS feature allows running Lambda functions inside a private VPC?

A) VPC Configuration  
B) Lambda Gateway  
C) Elastic Networking  
D) Security Gateway

✅ **Correct Answer:** A

---

### 12. Which AWS service can orchestrate multiple Lambda functions in workflows?

A) AWS Step Functions  
B) Amazon SQS  
C) AWS Batch  
D) AWS Glue

✅ **Correct Answer:** A

---

### 13. Which AWS service allows asynchronous message processing for Lambda triggers?

A) Amazon SQS  
B) Amazon Redshift  
C) AWS Batch  
D) Amazon EMR

✅ **Correct Answer:** A

---

### 14. Which Lambda feature improves performance by keeping execution environments warm?

A) Provisioned Concurrency  
B) Lambda Scaling Policy  
C) Instance Caching  
D) Execution Pools

✅ **Correct Answer:** A

---

### 15. Which AWS service allows storing Lambda deployment packages or layers?

A) Amazon S3  
B) Amazon DynamoDB  
C) Amazon EFS  
D) Amazon Aurora

✅ **Correct Answer:** A

---

### 16. Which feature allows sharing common libraries across multiple Lambda functions?

A) Lambda Layers  
B) Lambda Extensions  
C) Lambda Modules  
D) Lambda Clusters

✅ **Correct Answer:** A

---

### 17. A company wants to process images automatically when uploaded to S3. Which architecture should be used?

A) S3 Event → Lambda → Image Processing  
B) S3 → EC2 → DynamoDB  
C) S3 → Route 53 → CloudFront  
D) S3 → RDS → Lambda

✅ **Correct Answer:** A

---

### 18. Which AWS service helps analyze Lambda performance and traces?

A) AWS X-Ray  
B) AWS Config  
C) AWS Inspector  
D) AWS Glue

✅ **Correct Answer:** A

---

### 19. Which AWS service can store persistent files accessible by Lambda functions?

A) Amazon EFS  
B) Amazon EBS  
C) Amazon Neptune  
D) Amazon Redshift

✅ **Correct Answer:** A

---

### 20. Which architecture best represents a serverless web application using Lambda?

A) Client → API Gateway → Lambda → DynamoDB  
B) Client → EC2 → EBS  
C) Client → S3 → RDS  
D) Client → Route 53 → EC2

✅ **Correct Answer:** A

---

✅ These questions cover **important AWS Lambda topics for SAA-C03**, including:

- Event-driven architecture
    
- Lambda triggers
    
- Serverless APIs with API Gateway
    
- Lambda execution roles and IAM
    
- VPC integration
    
- Logging and monitoring
    
- Performance optimization (Provisioned Concurrency)
    

---

💡 **Very Important SAA-C03 Serverless Comparison**

|Service|Purpose|
|---|---|
|**AWS Lambda**|Serverless compute for event-driven workloads|
|**API Gateway**|Expose APIs and trigger Lambda|
|**Step Functions**|Orchestrate serverless workflows|
|**EventBridge**|Event routing for serverless architectures|

---

If you'd like, I can also give you:

- **40 extremely difficult Lambda scenario questions (real SAA exam level)**
    
- **A full serverless architecture cheat sheet for the exam**
    
- **The 25 most common Lambda traps in SAA-C03 questions.**