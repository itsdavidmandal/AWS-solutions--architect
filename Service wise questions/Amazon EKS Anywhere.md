
[Amazon EKS Anywhere](../Notes%20-%20by%20topic/Amazon%20EKS%20Anywhere.md)

Here are **20 AWS SAA-C03–level practice questions about Amazon EKS Anywhere**.  
These questions cover **hybrid Kubernetes deployments, container orchestration, infrastructure integration, and AWS hybrid services**, which are relevant concepts for the AWS Solutions Architect Associate exam.

---

# Amazon EKS Anywhere – 20 Practice Questions (SAA-C03)

---

### 1. What is the primary purpose of Amazon EKS Anywhere?

a) Running serverless workloads  
b) Running Kubernetes clusters on-premises using Amazon EKS tools  
c) Managing DNS routing  
d) Hosting relational databases

**Correct Answer:**  
**b) Running Kubernetes clusters on-premises using Amazon EKS tools**

---

### 2. Which orchestration platform is used by Amazon EKS Anywhere?

a) Docker Swarm  
b) Kubernetes  
c) Apache Mesos  
d) Nomad

**Correct Answer:**  
**b) Kubernetes**

---

### 3. Amazon EKS Anywhere allows Kubernetes clusters to run where?

a) Only in AWS Regions  
b) On-premises infrastructure and edge locations  
c) Only in Local Zones  
d) Only in Wavelength Zones

**Correct Answer:**  
**b) On-premises infrastructure and edge locations**

---

### 4. What is the key benefit of using Amazon EKS Anywhere?

a) Fully managed Kubernetes service  
b) Ability to run EKS-compatible clusters outside AWS  
c) Automatic DNS routing  
d) Serverless container execution

**Correct Answer:**  
**b) Ability to run EKS-compatible clusters outside AWS**

---

### 5. Which AWS service provides the fully managed Kubernetes control plane in the cloud?

a) Amazon ECS  
b) Amazon EKS  
c) AWS Lambda  
d) Amazon Route 53

**Correct Answer:**  
**b) Amazon EKS**

---

### 6. Which infrastructure platform is commonly used to run Amazon EKS Anywhere clusters?

a) VMware vSphere  
b) Bare metal servers  
c) Cloud environments  
d) All of the above

**Correct Answer:**  
**d) All of the above**

---

### 7. Which AWS service stores container images used by EKS Anywhere workloads?

a) Amazon Elastic Container Registry (ECR)  
b) Amazon Route 53  
c) AWS Backup  
d) AWS Shield

**Correct Answer:**  
**a) Amazon Elastic Container Registry (ECR)**

---

### 8. Which Kubernetes component schedules containers onto nodes?

a) kube-scheduler  
b) kube-proxy  
c) kube-controller  
d) kube-agent

**Correct Answer:**  
**a) kube-scheduler**

---

### 9. Which networking plugin is commonly used for container networking in Kubernetes?

a) Container Network Interface (CNI)  
b) DNS plugin  
c) NAT plugin  
d) Route plugin

**Correct Answer:**  
**a) Container Network Interface (CNI)**

---

### 10. Which AWS service helps monitor Kubernetes clusters running in hybrid environments?

a) Amazon CloudWatch  
b) AWS Backup  
c) AWS Config  
d) AWS Inspector

**Correct Answer:**  
**a) Amazon CloudWatch**

---

### 11. Which AWS service manages identity and access permissions for EKS clusters?

a) AWS IAM  
b) AWS WAF  
c) AWS Shield  
d) AWS Backup

**Correct Answer:**  
**a) AWS IAM**

---

### 12. Which deployment model best describes Amazon EKS Anywhere?

a) Hybrid cloud container orchestration  
b) Static web hosting  
c) DNS routing platform  
d) Messaging service

**Correct Answer:**  
**a) Hybrid cloud container orchestration**

---

### 13. Which feature allows Kubernetes workloads to run consistently across on-premises and AWS environments?

a) Kubernetes compatibility with Amazon EKS  
b) DNS routing  
c) Snapshot replication  
d) Load balancing

**Correct Answer:**  
**a) Kubernetes compatibility with Amazon EKS**

---

### 14. Which AWS service can run containers without managing servers?

a) AWS Fargate  
b) Amazon Route 53  
c) AWS Backup  
d) AWS Shield

**Correct Answer:**  
**a) AWS Fargate**

---

### 15. Which AWS service provides container orchestration without Kubernetes?

a) Amazon ECS  
b) Amazon Route 53  
c) AWS Backup  
d) AWS Config

**Correct Answer:**  
**a) Amazon ECS**

---

### 16. A company wants to run Kubernetes clusters on-premises while maintaining compatibility with Amazon EKS. Which service should they use?

a) Amazon EKS Anywhere  
b) Amazon ECS  
c) AWS Lambda  
d) Amazon Route 53

**Correct Answer:**  
**a) Amazon EKS Anywhere**

---

### 17. Which service is used to manage Kubernetes clusters created using EKS Anywhere?

a) eksctl CLI  
b) Route 53 CLI  
c) CloudFront CLI  
d) IAM CLI

**Correct Answer:**  
**a) eksctl CLI**

---

### 18. Which architecture commonly includes Amazon EKS Anywhere?

a) On-prem Kubernetes cluster → EKS Anywhere → AWS cloud services  
b) EC2 → Route 53 → WAF  
c) DynamoDB → CloudFront → Shield  
d) EFS → ECS → NAT Gateway

**Correct Answer:**  
**a) On-prem Kubernetes cluster → EKS Anywhere → AWS cloud services**

---

### 19. Which type of workloads typically run on Kubernetes clusters like EKS Anywhere?

a) Microservices applications  
b) Web applications  
c) Containerized workloads  
d) All of the above

**Correct Answer:**  
**d) All of the above**

---

### 20. Which statement best describes Amazon EKS Anywhere?

a) A deployment option that allows Kubernetes clusters to run on-premises with Amazon EKS compatibility  
b) A distributed relational database service  
c) A serverless analytics platform  
d) A DNS routing platform

**Correct Answer:**  
**a) A deployment option that allows Kubernetes clusters to run on-premises with Amazon EKS compatibility**

---

✅ **Important SAA-C03 Exam Insight**

Container services and hybrid Kubernetes options are often compared:

|Service|Best Use|
|---|---|
|**Amazon ECS**|AWS-native container orchestration|
|**Amazon EKS**|Managed Kubernetes|
|**Amazon EKS Anywhere**|Run EKS-compatible Kubernetes clusters on-premises|
|**Amazon EKS Distro**|AWS-maintained Kubernetes distribution|
|**AWS Fargate**|Serverless container compute|

---

If you want, I can also give you something **extremely useful for the SAA-C03 exam**:

- **The AWS Containers Decision Tree (ECS vs EKS vs Fargate vs EKS Anywhere vs EKS Distro)**
    
- **30 tricky exam scenario questions about container services**
    
- **A visual architecture guide for AWS container platforms**.