
[Amazon Elastic Container Registry (Amazon ECR)](../Notes%20-%20by%20topic/Amazon%20Elastic%20Container%20Registry%20(Amazon%20ECR).md)

Here are **20 AWS SAA-C03 level questions** focused on **Amazon Elastic Container Registry**.  
These questions cover **container image storage, integrations with container services, security, and architecture concepts** relevant for the **AWS Certified Solutions Architect – Associate (SAA-C03)** exam.

---

# Amazon Elastic Container Registry (Amazon ECR) — 20 Exam-Level Questions

### 1.

What is the primary purpose of Amazon ECR?

A) Run containers in production  
B) Store and manage container images  
C) Orchestrate container workloads  
D) Monitor container performance

✅ **Answer:** B  
**Explanation:** Amazon ECR is a **fully managed Docker container image registry**.

---

### 2.

Which open-source container platform does Amazon ECR primarily support?

A) Kubernetes only  
B) Docker images  
C) Virtual machines  
D) Lambda packages

✅ **Answer:** B

---

### 3.

Which AWS service commonly retrieves container images from Amazon ECR to run containers?

A) Amazon ECS  
B) Amazon EKS  
C) AWS Fargate  
D) All of the above

✅ **Answer:** D  
Container orchestration is handled by **Amazon Elastic Container Service**, **Amazon Elastic Kubernetes Service**, and **AWS Fargate**.

---

### 4.

Which ECR component stores container images?

A) Repository  
B) Registry  
C) Container group  
D) Storage bucket

✅ **Answer:** A

---

### 5.

Which authentication method is used to push or pull images from ECR?

A) IAM authentication  
B) SSH authentication  
C) LDAP authentication  
D) Kerberos authentication

✅ **Answer:** A

---

### 6.

Which AWS feature automatically scans container images in ECR for vulnerabilities?

A) Image scanning  
B) Security scanning  
C) Container inspection  
D) Code analysis

✅ **Answer:** A

---

### 7.

Which AWS service can scan container images stored in ECR for vulnerabilities?

A) Amazon Inspector  
B) AWS Config  
C) AWS Artifact  
D) AWS Systems Manager

✅ **Answer:** A  
Security scanning is handled by **Amazon Inspector**.

---

### 8.

Which ECR feature helps remove unused container images automatically?

A) Lifecycle policies  
B) Snapshot policies  
C) Version control  
D) Replication groups

✅ **Answer:** A

---

### 9.

Which ECR feature allows replicating container images across AWS regions?

A) Cross-region replication  
B) Cluster replication  
C) Snapshot replication  
D) Storage replication

✅ **Answer:** A

---

### 10.

Which AWS service provides monitoring metrics for ECR repositories?

A) Amazon CloudWatch  
B) AWS Config  
C) AWS Artifact  
D) AWS Batch

✅ **Answer:** A  
Metrics are monitored using **Amazon CloudWatch**.

---

### 11.

Which container orchestration service uses ECR images for running Kubernetes workloads?

A) Amazon EKS  
B) AWS Lambda  
C) AWS Glue  
D) AWS Snowball

✅ **Answer:** A

---

### 12.

Which AWS feature allows secure private access to ECR without using the public internet?

A) AWS PrivateLink  
B) AWS Direct Connect  
C) VPC Peering  
D) Transit Gateway

✅ **Answer:** A

---

### 13.

Which command-line tool is commonly used to push container images to ECR?

A) Docker CLI  
B) AWS CLI only  
C) kubectl  
D) Terraform CLI

✅ **Answer:** A

---

### 14.

Which AWS architecture scenario requires Amazon ECR?

A) Storing container images for microservices applications  
B) Storing large binary files  
C) Hosting relational databases  
D) Monitoring network traffic

✅ **Answer:** A

---

### 15.

Which ECR repository type allows public sharing of container images?

A) Public repository  
B) Shared repository  
C) Open repository  
D) Global repository

✅ **Answer:** A

---

### 16.

Which AWS service provides a public container registry similar to Docker Hub?

A) Amazon ECR Public  
B) AWS Artifact  
C) AWS Batch  
D) AWS DataSync

✅ **Answer:** A

---

### 17.

Which AWS feature ensures encryption of container images stored in ECR?

A) AWS KMS encryption  
B) IAM encryption  
C) TLS-only encryption  
D) Network encryption

✅ **Answer:** A  
Encryption uses **AWS Key Management Service**.

---

### 18.

Which AWS architecture pattern commonly uses ECR?

A) Microservices architecture  
B) Monolithic architecture  
C) Static website architecture  
D) DNS architecture

✅ **Answer:** A

---

### 19.

Which container registry concept groups container images by application?

A) Repository  
B) Registry  
C) Image tag  
D) Container group

✅ **Answer:** A

---

### 20.

Which statement best describes Amazon ECR?

A) A fully managed container image registry that integrates with AWS container services  
B) A container orchestration service  
C) A monitoring service for containers  
D) A database service

✅ **Answer:** A

---

# Key SAA-C03 Concepts to Remember

### ECR Core Components

|Component|Description|
|---|---|
|Registry|Storage location for repositories|
|Repository|Stores container images|
|Image|Container snapshot|
|Tag|Version identifier|

---

### ECR Integrations

|Service|Role|
|---|---|
|Amazon ECS|Container orchestration|
|Amazon EKS|Kubernetes orchestration|
|AWS Fargate|Serverless container runtime|

---

### ECR Security Features

- IAM-based authentication
    
- Encryption using AWS KMS
    
- Vulnerability scanning
    
- Lifecycle policies
    

---

✅ **Important SAA-C03 Exam Tip**

If a question says:

- **"store Docker container images"**
    
- **"private container registry in AWS"**
    
- **"push/pull container images for ECS or EKS"**
    

→ The answer is **Amazon ECR**.

---

If you'd like, I can also generate:

- **40 very tricky container exam questions** (ECR vs ECS vs EKS vs Fargate vs Docker).
    
- A **complete AWS container architecture cheat sheet** that makes **SAA-C03 container questions much easier**.