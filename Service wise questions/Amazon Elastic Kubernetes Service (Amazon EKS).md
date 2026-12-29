[Amazon Elastic Kubernetes Service (Amazon EKS)](../Notes%20-%20by%20topic/Amazon%20Elastic%20Kubernetes%20Service%20(Amazon%20EKS).md)

Here are **20 AWS SAA-C03 level questions** focused on **Amazon Elastic Kubernetes Service**.  
These questions cover **Kubernetes architecture, container orchestration, scaling, networking, and integrations** relevant for the **AWS Certified Solutions Architect – Associate (SAA-C03)** exam.

---

# Amazon Elastic Kubernetes Service (Amazon EKS) — 20 Exam-Level Questions

### 1.

What is the primary purpose of Amazon EKS?

A) Manage relational databases  
B) Run and manage Kubernetes clusters on AWS  
C) Host serverless functions  
D) Provide object storage

✅ **Answer:** B  
**Explanation:** Amazon EKS is a **fully managed Kubernetes service that simplifies running containerized applications on AWS**.

---

### 2.

Which open-source container orchestration platform does Amazon EKS use?

A) Docker Swarm  
B) Apache Mesos  
C) Kubernetes  
D) Nomad

✅ **Answer:** C

---

### 3.

Which AWS service allows running containers without managing servers in EKS?

A) AWS Fargate  
B) Amazon EC2  
C) AWS Batch  
D) AWS Lambda

✅ **Answer:** A  
Serverless containers are supported through **AWS Fargate**.

---

### 4.

Which AWS compute option allows running worker nodes for EKS clusters?

A) Amazon EC2  
B) AWS Fargate  
C) Both EC2 and Fargate  
D) AWS Lambda

✅ **Answer:** C

---

### 5.

Which Kubernetes component is managed by AWS in Amazon EKS?

A) Worker nodes  
B) Control plane  
C) Containers  
D) Pods

✅ **Answer:** B

---

### 6.

Which Kubernetes object represents the smallest deployable unit in EKS?

A) Node  
B) Pod  
C) Cluster  
D) Service

✅ **Answer:** B

---

### 7.

Which AWS service provides container image storage for EKS workloads?

A) Amazon ECR  
B) Amazon S3  
C) Amazon EFS  
D) Amazon Redshift

✅ **Answer:** A  
Container images are stored in **Amazon Elastic Container Registry**.

---

### 8.

Which AWS service provides networking for EKS pods inside a VPC?

A) AWS VPC CNI plugin  
B) AWS Direct Connect  
C) AWS PrivateLink  
D) AWS Transit Gateway

✅ **Answer:** A

---

### 9.

Which AWS feature enables automatic scaling of EKS worker nodes?

A) EC2 Auto Scaling  
B) Route tables  
C) IAM roles  
D) Security groups

✅ **Answer:** A

---

### 10.

Which Kubernetes resource exposes a set of pods as a network service?

A) Service  
B) Deployment  
C) Namespace  
D) ReplicaSet

✅ **Answer:** A

---

### 11.

Which Kubernetes object manages the deployment and scaling of pods?

A) ReplicaSet  
B) Deployment  
C) Service  
D) Node

✅ **Answer:** B

---

### 12.

Which AWS service provides monitoring for Amazon EKS clusters?

A) Amazon CloudWatch  
B) AWS Artifact  
C) AWS Config  
D) AWS Control Tower

✅ **Answer:** A  
Metrics and logs are monitored using **Amazon CloudWatch**.

---

### 13.

Which AWS service can be used to authenticate users accessing EKS clusters?

A) AWS IAM  
B) AWS Config  
C) AWS Artifact  
D) AWS Shield

✅ **Answer:** A

---

### 14.

Which AWS architecture scenario best fits Amazon EKS?

A) Running containerized microservices  
B) Hosting static websites  
C) Managing DNS records  
D) Encrypting data

✅ **Answer:** A

---

### 15.

Which Kubernetes component represents a worker machine in an EKS cluster?

A) Node  
B) Pod  
C) Container  
D) Service

✅ **Answer:** A

---

### 16.

Which AWS service provides a managed container orchestration service that does NOT use Kubernetes?

A) Amazon ECS  
B) AWS Lambda  
C) AWS Glue  
D) AWS Batch

✅ **Answer:** A  
Alternative container orchestration is provided by **Amazon Elastic Container Service**.

---

### 17.

Which Kubernetes feature ensures application resilience by maintaining a specified number of running pods?

A) ReplicaSet  
B) Service  
C) Namespace  
D) Cluster

✅ **Answer:** A

---

### 18.

Which AWS service provides load balancing for applications running in EKS?

A) Elastic Load Balancing  
B) AWS CloudTrail  
C) AWS Config  
D) AWS Artifact

✅ **Answer:** A  
Load balancing is handled by **Elastic Load Balancing**.

---

### 19.

Which AWS storage service can be used as persistent storage for EKS workloads?

A) Amazon EBS  
B) Amazon EFS  
C) Amazon FSx  
D) All of the above

✅ **Answer:** D

---

### 20.

Which statement best describes Amazon EKS?

A) A managed Kubernetes service for running containerized applications on AWS  
B) A relational database service  
C) A network monitoring service  
D) A file storage service

✅ **Answer:** A

---

# Key SAA-C03 Concepts to Remember

### EKS Architecture

|Component|Role|
|---|---|
|Control Plane|Managed by AWS|
|Worker Nodes|Run containers|
|Pods|Smallest deployable unit|
|Services|Expose applications|

---

### EKS Integrations

|Service|Purpose|
|---|---|
|Amazon ECR|Container image storage|
|AWS Fargate|Serverless container compute|
|Amazon CloudWatch|Monitoring|
|Elastic Load Balancing|Traffic distribution|

---

### EKS vs ECS

|Feature|EKS|ECS|
|---|---|---|
|Orchestration|Kubernetes|AWS-native|
|Portability|High|Lower|
|Management|Kubernetes tools|AWS tools|

---

✅ **Important SAA-C03 Exam Tip**

If a question says:

- **"managed Kubernetes service"**
    
- **"deploy containerized workloads using Kubernetes"**
    
- **"run Kubernetes clusters on AWS"**
    

→ The answer is **Amazon EKS**.

---

If you'd like, I can also generate:

- **40 very tricky container architecture questions** (EKS vs ECS vs Fargate vs Lambda).
    
- A **complete AWS container services decision tree** used by Solutions Architects to solve **SAA-C03 container questions quickly**.