# Amazon EKS Anywhere — AWS SAA-C03 Detailed Study Notes

---

# 1. What the Service Is

**Amazon EKS Anywhere** is a deployment option of **Amazon Elastic Kubernetes Service (EKS)** that allows you to **run Kubernetes clusters on your own infrastructure (on-premises servers, VMs, or edge locations)** while maintaining compatibility with **Amazon EKS in AWS**.

In simple terms:

- Kubernetes runs **outside AWS**
    
- The cluster is managed **locally**
    
- The tooling and configuration remain **EKS-compatible**
    

Example architecture:

```text
AWS Tools & APIs
       │
       ▼
EKS Anywhere Cluster
       │
 ┌─────┼─────────────┐
 ▼     ▼             ▼
On-Prem Servers   Edge Devices   Private Data Center
```

EKS Anywhere allows organizations to **use Kubernetes consistently across cloud and on-premises environments**.

---

# 2. The Problem the Service Solves

Many enterprises operate **hybrid or multi-cloud infrastructures**.

Examples include:

- on-prem data centers
    
- private cloud environments
    
- edge computing locations
    
- regulatory environments requiring local data processing
    

Running Kubernetes in multiple environments can cause problems.

---

### Inconsistent Kubernetes Environments

Example:

```text
AWS → Amazon EKS
On-Prem → Self-managed Kubernetes
```

Different environments require different management tools.

---

### Operational Complexity

Teams must manage:

- Kubernetes installation
    
- cluster lifecycle
    
- upgrades
    
- networking
    
- security
    

---

### Hybrid Cloud Deployment Needs

Certain workloads must remain on-prem because of:

- regulatory requirements
    
- data residency
    
- low-latency processing
    
- hardware dependencies
    

---

EKS Anywhere solves these issues by enabling **consistent Kubernetes clusters across AWS and on-premises environments**.

---

# 3. Core Concepts and Components

---

## Kubernetes Cluster

An **EKS Anywhere cluster** is a standard Kubernetes cluster that runs on local infrastructure.

Example components:

```text
Cluster
 ├─ Control Plane Nodes
 └─ Worker Nodes
```

---

## Control Plane

The control plane manages the Kubernetes cluster.

Responsibilities include:

- scheduling containers
    
- managing cluster state
    
- controlling workloads
    

Example:

```text
API Server
Scheduler
Controller Manager
```

---

## Worker Nodes

Worker nodes run container workloads.

Example:

```text
Worker Node
 ├─ Docker / container runtime
 └─ Kubernetes kubelet
```

---

## Cluster API

EKS Anywhere uses **Cluster API** to manage cluster lifecycle.

It allows:

- cluster provisioning
    
- upgrades
    
- scaling
    

---

## Infrastructure Providers

EKS Anywhere can run on different infrastructure types.

Examples:

|Infrastructure|Example|
|---|---|
|VMware vSphere|enterprise virtualization|
|Bare metal|physical servers|
|Nutanix|private cloud|
|AWS Snow|edge environments|

---

## EKS Connector (Optional)

Clusters can connect to AWS using **EKS Connector**.

This allows viewing cluster status in the AWS console.

---

# 4. How the Service Works (Architecture Explanation)

---

### EKS Anywhere Deployment Architecture

```text
Local Infrastructure
      │
      ▼
EKS Anywhere Cluster
      │
 ┌────┼─────────────┐
 ▼    ▼             ▼
Worker Nodes   Control Plane   Networking
```

Containers run locally but follow Kubernetes standards.

---

### Hybrid Kubernetes Architecture

```text
Amazon EKS (Cloud)
        │
        ▼
Hybrid Kubernetes Environment
        │
 ┌──────┼─────────────┐
 ▼      ▼             ▼
AWS     On-Prem      Edge
```

Applications can run across multiple environments.

---

### Deployment Workflow

```text
Install EKS Anywhere CLI
       │
       ▼
Provision Kubernetes Cluster
       │
       ▼
Deploy Container Applications
```

---

# 5. Key Features and Capabilities

---

## Kubernetes Consistency

EKS Anywhere provides the same Kubernetes distribution as Amazon EKS.

---

## Hybrid Cloud Support

Applications can run across:

- AWS cloud
    
- on-prem data centers
    
- edge environments
    

---

## Open Source Compatibility

Uses standard Kubernetes tooling.

Example tools:

- kubectl
    
- Helm
    
- Kubernetes APIs
    

---

## Cluster Lifecycle Management

Provides tools for:

- cluster upgrades
    
- scaling
    
- configuration management
    

---

## Edge Computing Support

Supports Kubernetes deployments at edge locations.

---

## Integration with AWS Tools

Optional integrations include:

- Amazon ECR
    
- CloudWatch
    
- IAM
    

---

# 6. Real Architecture Examples

---

## Example 1 — Hybrid Kubernetes Platform

```text
Amazon EKS
      │
      ▼
Hybrid Deployment
 ┌────┼────────────┐
 ▼    ▼            ▼
AWS   On-Prem      Edge
```

Applications run across environments.

---

## Example 2 — Edge Processing System

```text
Edge Devices
     │
     ▼
EKS Anywhere
     │
     ▼
Local Data Processing
```

Used for low-latency workloads.

---

## Example 3 — Regulatory Compliance Architecture

```text
On-Prem Kubernetes
       │
       ▼
Sensitive Data Processing
```

Data stays within the local environment.

---

# 7. Service Comparisons

---

## EKS Anywhere vs Amazon EKS

|Feature|EKS Anywhere|Amazon EKS|
|---|---|---|
|cluster location|on-prem / edge|AWS cloud|
|control plane|local|AWS-managed|
|infrastructure|customer-managed|AWS-managed|

---

## EKS Anywhere vs ECS Anywhere

|Feature|EKS Anywhere|ECS Anywhere|
|---|---|---|
|orchestration|Kubernetes|ECS|
|complexity|higher|simpler|
|ecosystem|Kubernetes ecosystem|AWS container ecosystem|

---

## EKS Anywhere vs AWS Outposts

|Feature|EKS Anywhere|Outposts|
|---|---|---|
|hardware|customer-owned|AWS-managed hardware|
|deployment|Kubernetes cluster|full AWS infrastructure|

---

# 8. Security Model

---

## IAM Integration

Optional integration with AWS IAM for identity management.

---

## Kubernetes RBAC

Role-Based Access Control controls cluster permissions.

Example:

```text
Admin Role
Developer Role
Viewer Role
```

---

## Network Security

Security can be implemented using:

- Kubernetes network policies
    
- firewall rules
    
- private networking
    

---

## Encryption

Supports:

- TLS for API communication
    
- encrypted storage
    

---

# 9. Scaling and Performance Characteristics

---

## Horizontal Scaling

Add worker nodes to increase compute capacity.

---

## Distributed Workloads

Workloads can run across multiple physical machines.

---

## Edge Performance

Processing data locally reduces latency.

---

## Flexible Infrastructure

Clusters can run on various hardware configurations.

---

# 10. When to Use the Service

Use Amazon EKS Anywhere when:

- running Kubernetes on-prem
    
- building hybrid Kubernetes architectures
    
- deploying Kubernetes workloads at the edge
    
- maintaining Kubernetes consistency across environments
    

Examples:

- financial systems with data residency rules
    
- edge analytics platforms
    
- hybrid container platforms
    

---

# 11. When NOT to Use the Service

Do not use EKS Anywhere when:

|Scenario|Better Service|
|---|---|
|Kubernetes only in AWS|Amazon EKS|
|simple container orchestration|ECS|
|serverless containers|Fargate|

---

# 12. Exam Triggers (Important for AWS SAA)

Key phrases indicating **Amazon EKS Anywhere**:

- "run Kubernetes clusters on-premises"
    
- "Kubernetes outside AWS"
    
- "hybrid Kubernetes environment"
    

---

# 13. Common Exam Scenarios

---

### Scenario 1

A company wants to **run Kubernetes clusters in its on-premises data center while maintaining compatibility with Amazon EKS**.

Correct answer:

**Amazon EKS Anywhere**

---

### Scenario 2

An organization wants **Kubernetes-based container orchestration at edge locations**.

Correct answer:

**EKS Anywhere**

---

### Scenario 3

A company requires **hybrid Kubernetes infrastructure across cloud and on-prem environments**.

Correct answer:

**Amazon EKS Anywhere**

---

# 14. Common Exam Traps

---

### Trap 1 — Choosing Amazon EKS

Amazon EKS runs Kubernetes clusters inside AWS.

---

### Trap 2 — Choosing ECS Anywhere

ECS Anywhere uses ECS orchestration, not Kubernetes.

---

### Trap 3 — Choosing Outposts

Outposts provides AWS-managed hardware, not Kubernetes cluster management.

---

# 15. Memory Trick

Think:

```text
EKS Anywhere = Kubernetes Anywhere
```

or

```text
Kubernetes Outside AWS
```

---

# 16. Final Architect-Level Summary

Amazon EKS Anywhere extends **Amazon EKS Kubernetes capabilities to on-premises infrastructure and edge environments**, enabling organizations to run Kubernetes clusters outside AWS while maintaining compatibility with the EKS ecosystem.

It enables **consistent container orchestration across hybrid environments**, allowing organizations to deploy Kubernetes workloads across cloud, on-premises, and edge locations using a unified management approach.

From a cloud architect perspective, EKS Anywhere is ideal for **hybrid Kubernetes architectures where workloads must run outside AWS but maintain compatibility with the Amazon EKS ecosystem**.