# Amazon Elastic Kubernetes Service (Amazon EKS)

---

# 1. What the Service Is

**Amazon Elastic Kubernetes Service (Amazon EKS)** is a **fully managed Kubernetes service** that allows you to **run Kubernetes clusters on AWS without managing the Kubernetes control plane yourself**.

Kubernetes is an open-source **container orchestration platform** used to deploy, scale, and manage containerized applications.

EKS manages the **Kubernetes control plane**, while users manage or configure the **worker nodes (compute layer)**.

Typical architecture:

```text
Users
  │
  ▼
Application
  │
  ▼
Kubernetes Cluster
  │
 ├── Control Plane (Managed by AWS)
 └── Worker Nodes (EC2 / Fargate)
```

This allows organizations to run **containerized workloads reliably and at scale**.

---

# 2. The Problem the Service Solves

Running Kubernetes manually is complex.

Challenges with self-managed Kubernetes:

|Problem|Explanation|
|---|---|
|Control plane management|Requires managing etcd, API servers|
|Cluster upgrades|Complex version upgrades|
|High availability setup|Requires multi-node control planes|
|Security management|Certificate and authentication management|
|Operational overhead|Monitoring and maintaining clusters|

Example scenario:

```text
Company running Kubernetes cluster manually
Must maintain master nodes, networking, upgrades
```

Amazon EKS solves this by providing:

- **Managed Kubernetes control plane**
    
- **Automatic high availability**
    
- **Integrated AWS networking and security**
    
- **Simplified cluster operations**
    

---

# 3. Core Concepts and Components

## Kubernetes Control Plane

The control plane manages the Kubernetes cluster.

Components include:

|Component|Function|
|---|---|
|API Server|Handles API requests|
|Scheduler|Assigns workloads to nodes|
|Controller Manager|Maintains cluster state|
|etcd|Stores cluster data|

In EKS:

```text
Control Plane → Managed by AWS
```

AWS automatically handles:

- Patching
    
- Scaling
    
- Availability
    

---

## Worker Nodes

Worker nodes run the containerized applications.

They contain:

- Container runtime
    
- Kubernetes kubelet
    
- Application pods
    

Worker nodes can run on:

|Compute Type|Description|
|---|---|
|Amazon EC2|Traditional worker nodes|
|AWS Fargate|Serverless container compute|

---

## Pods

Pods are the **smallest deployable unit in Kubernetes**.

A pod contains:

- One or more containers
    
- Shared networking
    
- Shared storage
    

Example:

```text
Pod
 ├─ Web container
 └─ Logging container
```

---

## Services

Services expose applications running inside Kubernetes.

Types:

|Service Type|Purpose|
|---|---|
|ClusterIP|Internal communication|
|NodePort|External access via node port|
|LoadBalancer|Exposed through AWS ELB|

---

## Deployments

Deployments manage application replicas.

Example:

```text
Deployment
 ├─ Pod 1
 ├─ Pod 2
 └─ Pod 3
```

Used for scaling and rolling updates.

---

# 4. How the Service Works (Architecture Explanation)

### EKS Cluster Architecture

```text
                Amazon EKS
                     │
       ┌─────────────┴─────────────┐
       │ Kubernetes Control Plane  │
       │ (Managed by AWS)          │
       └─────────────┬─────────────┘
                     │
                     ▼
                Worker Nodes
                     │
              ┌──────┴──────┐
              │             │
            Pod           Pod
```

---

### Application Deployment Flow

```text
Developer
      │
      ▼
kubectl command
      │
      ▼
EKS API Server
      │
      ▼
Scheduler
      │
      ▼
Worker Node
      │
      ▼
Pod running container
```

---

### Networking Architecture

```text
Internet
    │
    ▼
Application Load Balancer
    │
    ▼
EKS Service
    │
    ▼
Pods in Worker Nodes
```

---

# 5. Key Features and Capabilities

|Feature|Description|
|---|---|
|Managed Kubernetes|AWS manages control plane|
|Highly available clusters|Multi-AZ control plane|
|Auto scaling|Scale nodes automatically|
|Container orchestration|Manage container workloads|
|Integration with AWS services|IAM, VPC, ELB|
|Fargate support|Serverless containers|
|Kubernetes compatibility|Standard Kubernetes APIs|

---

# 6. Real Architecture Examples

---

## Example 1: Microservices Platform

```text
Users
   │
   ▼
Application Load Balancer
   │
   ▼
Amazon EKS Cluster
   │
 ┌─┴───────────┐
Service A    Service B
Pods         Pods
```

Used for **microservices architectures**.

---

## Example 2: CI/CD Deployment Pipeline

```text
Code Commit
     │
     ▼
CI/CD Pipeline
     │
     ▼
Docker Image
     │
     ▼
Deploy to Amazon EKS
```

Used for automated application deployment.

---

## Example 3: Machine Learning Platform

```text
ML Training Jobs
       │
       ▼
EKS Cluster
       │
       ▼
GPU Worker Nodes
```

Used for scalable compute workloads.

---

# 7. Service Comparisons

## EKS vs ECS

|Feature|EKS|ECS|
|---|---|---|
|Orchestration|Kubernetes|AWS-native|
|Learning curve|Higher|Simpler|
|Portability|Multi-cloud compatible|AWS-specific|
|Use case|Kubernetes workloads|AWS container workloads|

---

## EKS vs Self-Managed Kubernetes

|Feature|EKS|Self-Managed|
|---|---|---|
|Control plane|Managed|Manual|
|High availability|Built-in|Complex|
|Cluster upgrades|Managed|Manual|

---

## EKS vs Fargate-only Containers

|Feature|EKS|Fargate|
|---|---|---|
|Cluster management|Yes|No cluster|
|Container orchestration|Kubernetes|Task-based|

---

# 8. Security Model

EKS integrates with AWS security services.

---

## IAM Integration

IAM controls cluster access.

Example:

```text
IAM Role → Kubernetes API permissions
```

---

## IAM Roles for Service Accounts (IRSA)

Allows Kubernetes pods to access AWS services securely.

Example:

```text
Pod → IAM Role → Access S3
```

---

## VPC Networking

EKS runs inside **Amazon VPC**.

Security controls include:

- Security groups
    
- Network policies
    
- Private subnets
    

---

## Encryption

Encryption types:

|Type|Description|
|---|---|
|Encryption at rest|etcd encryption|
|Encryption in transit|TLS|

---

# 9. Scaling and Performance Characteristics

Amazon EKS is designed for **large-scale container orchestration**.

Capabilities:

|Feature|Description|
|---|---|
|Cluster autoscaling|Automatically adjusts nodes|
|Pod autoscaling|Horizontal Pod Autoscaler|
|Multi-AZ clusters|High availability|
|High container density|Efficient resource usage|

EKS can run **thousands of nodes and pods**.

---

# 10. When to Use the Service

Use Amazon EKS when:

- Running **Kubernetes workloads**
    
- Managing **microservices architectures**
    
- Deploying **containerized applications**
    
- Building **cloud-native platforms**
    

Typical workloads:

- Microservices
    
- DevOps pipelines
    
- Machine learning infrastructure
    
- API platforms
    

---

# 11. When NOT to Use the Service

Do NOT use EKS when:

|Scenario|Better Service|
|---|---|
|Simple container workloads|Amazon ECS|
|Serverless containers|AWS Fargate|
|Traditional applications|EC2|

---

# 12. Exam Triggers (Important for AWS SAA Exam)

Look for phrases like:

- **Managed Kubernetes**
    
- **Run Kubernetes clusters on AWS**
    
- **Container orchestration using Kubernetes**
    
- **Kubernetes API compatibility**
    

These strongly indicate:

```text
Amazon EKS
```

---

# 13. Common Exam Scenarios

### Scenario 1

A company wants to **run Kubernetes workloads on AWS without managing the control plane**.

Solution:

```
Amazon EKS
```

---

### Scenario 2

A DevOps team wants to deploy **microservices using Kubernetes containers**.

Solution:

```
Amazon EKS
```

---

### Scenario 3

An application requires **portable Kubernetes workloads that can run across multiple environments**.

Solution:

```
Amazon EKS
```

---

# 14. Common Exam Traps

|Trap|Why It’s Wrong|
|---|---|
|Choosing ECS|ECS is not Kubernetes|
|Choosing EC2|EC2 does not provide orchestration|
|Choosing Fargate alone|Fargate is compute, not orchestration|

---

# 15. Memory Trick

Think:

```
EKS = Elastic Kubernetes Service
```

Or:

```
Kubernetes on AWS = EKS
```

---

# 16. Final Architect-Level Summary

Amazon EKS is a **fully managed Kubernetes platform that allows organizations to run containerized applications using the Kubernetes ecosystem while offloading control plane management to AWS**.

It enables:

- Scalable container orchestration
    
- Microservices architectures
    
- Cloud-native application platforms
    

Architecturally, EKS separates **managed control plane infrastructure from customer-managed worker nodes**, allowing organizations to scale workloads efficiently.

From a cloud architect perspective:

**Amazon EKS provides enterprise-grade Kubernetes orchestration on AWS, enabling portable, scalable container platforms while reducing operational complexity.**