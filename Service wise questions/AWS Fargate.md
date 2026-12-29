
[Fargate](../Notes%20-%20by%20topic/Fargate.md)

Here are **20 AWS SAA-C03–level questions on AWS Fargate**, covering **architecture, container orchestration, integrations, security, and best practices**.

---

# AWS Fargate – SAA-C03 Practice Questions

---

### 1. What is AWS Fargate?

A) A container orchestration service  
B) A serverless compute engine for containers  
C) A container registry service  
D) A Kubernetes cluster management tool

✅ **Correct Answer:** B  
**Explanation:** AWS Fargate is a **serverless compute engine for containers** that allows you to run containers without managing servers.

---

### 2. AWS Fargate can be used with which container orchestration services? (Choose two)

A) Amazon ECS  
B) Amazon EKS  
C) Amazon EC2  
D) AWS Lambda

✅ **Correct Answers:** A, B

---

### 3. What is a key benefit of using AWS Fargate?

A) You must manage EC2 instances  
B) You only pay for the compute resources used by containers  
C) You need to manage container clusters manually  
D) You must configure physical servers

✅ **Correct Answer:** B

---

### 4. Which AWS service is commonly used to store container images for Fargate workloads?

A) Amazon ECR  
B) Amazon S3  
C) Amazon DynamoDB  
D) Amazon EFS

✅ **Correct Answer:** A

---

### 5. Which networking mode is used by AWS Fargate tasks?

A) Bridge  
B) Host  
C) awsvpc  
D) Overlay

✅ **Correct Answer:** C

---

### 6. What is the smallest deployment unit in an ECS Fargate architecture?

A) Container Instance  
B) Task  
C) Cluster  
D) Service

✅ **Correct Answer:** B

---

### 7. Which component defines container configurations such as CPU, memory, and container image for Fargate tasks?

A) Task Definition  
B) Service Definition  
C) Cluster Configuration  
D) Container Template

✅ **Correct Answer:** A

---

### 8. Which AWS service can automatically scale Fargate tasks based on demand?

A) ECS Service Auto Scaling  
B) AWS Batch  
C) Amazon Athena  
D) AWS Glue

✅ **Correct Answer:** A

---

### 9. Which AWS service can distribute traffic across multiple Fargate tasks?

A) Elastic Load Balancing  
B) Amazon Route 53  
C) AWS Direct Connect  
D) AWS Glue

✅ **Correct Answer:** A

---

### 10. Which type of load balancer is commonly used with Fargate services?

A) Application Load Balancer (ALB)  
B) Gateway Load Balancer  
C) Network Firewall  
D) Route Tables

✅ **Correct Answer:** A

---

### 11. Which AWS service allows monitoring of Fargate container logs?

A) Amazon CloudWatch Logs  
B) AWS Config  
C) AWS Inspector  
D) AWS Glue

✅ **Correct Answer:** A

---

### 12. Which AWS service records API calls related to Fargate operations?

A) AWS CloudTrail  
B) Amazon CloudWatch  
C) AWS Config  
D) AWS Inspector

✅ **Correct Answer:** A

---

### 13. Which AWS service allows storing persistent data for containers running on Fargate?

A) Amazon EFS  
B) Amazon EBS  
C) Amazon Redshift  
D) Amazon Neptune

✅ **Correct Answer:** A

---

### 14. A company wants to run containers without managing infrastructure. Which AWS compute option should they choose?

A) Amazon EC2  
B) AWS Fargate  
C) AWS Batch  
D) AWS Elastic Beanstalk

✅ **Correct Answer:** B

---

### 15. Which AWS service helps secure container image vulnerabilities before deployment in Fargate?

A) Amazon Inspector  
B) AWS Shield  
C) AWS WAF  
D) Amazon Macie

✅ **Correct Answer:** A

---

### 16. Which AWS service can provide secret management for containers running in Fargate?

A) AWS Secrets Manager  
B) AWS Config  
C) AWS Batch  
D) Amazon Athena

✅ **Correct Answer:** A

---

### 17. A company wants to deploy containers using Kubernetes without managing worker nodes. Which solution should be used?

A) Amazon EKS with Fargate  
B) Amazon EC2 with Docker  
C) AWS Batch  
D) Amazon EMR

✅ **Correct Answer:** A

---

### 18. Which security feature isolates each Fargate task with its own networking stack?

A) awsvpc networking mode  
B) Security groups  
C) IAM policies  
D) Route tables

✅ **Correct Answer:** A

---

### 19. Which pricing model does AWS Fargate use?

A) Pay per EC2 instance  
B) Pay for vCPU and memory resources consumed  
C) Reserved capacity only  
D) Fixed monthly fee

✅ **Correct Answer:** B

---

### 20. Which architecture best represents a typical Fargate-based application deployment?

A) Client → ALB → ECS Service → Fargate Tasks → Database  
B) Client → Route 53 → DynamoDB  
C) Client → EC2 → SQS  
D) Client → Lambda → Redshift

✅ **Correct Answer:** A

---

✅ These questions cover **important AWS Fargate topics for SAA-C03**, including:

- Serverless container compute
    
- ECS and EKS integrations
    
- Task definitions and services
    
- Load balancing and scaling
    
- Container security and image scanning
    
- Logging and monitoring
    
- Networking with awsvpc mode
    

---

💡 **Very Important SAA-C03 Container Comparison**

|Service|Purpose|
|---|---|
|**AWS Fargate**|Serverless compute for containers|
|**Amazon ECS**|Container orchestration service|
|**Amazon EKS**|Managed Kubernetes service|
|**Amazon ECR**|Container image registry|

---

If you want, I can also give you:

- **30 extremely difficult container architecture questions (SAA exam level)**
    
- **A full comparison: ECS vs EKS vs Fargate vs Lambda**
    
- **The 15 most common container exam traps in SAA-C03.**