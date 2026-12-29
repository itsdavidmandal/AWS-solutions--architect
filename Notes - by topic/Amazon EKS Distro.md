# Amazon EKS Distro (EKS-D) — AWS SAA-C03 Detailed Study Notes

---

# 1. What the Service Is

**Amazon EKS Distro (EKS-D)** is a **Kubernetes distribution maintained by AWS that provides the same Kubernetes components used in Amazon EKS**, but allows you to **run Kubernetes anywhere (on-premises, other clouds, or edge environments)**.

It is essentially the **open-source Kubernetes distribution used by Amazon EKS**, made available for customers to deploy themselves.

Key idea:

```text
Amazon EKS Distro = The Kubernetes components behind Amazon EKS
```

Example architecture:

```text
EKS Distro Kubernetes Cluster
        │
 ┌──────┼───────────────┐
 ▼      ▼               ▼
On-Prem Server   Edge Device   Other Cloud VM
```

EKS-D ensures **compatibility with Amazon EKS**.

---

# 2. The Problem the Service Solves

Organizations often need Kubernetes clusters outside AWS, such as:

- on-premises data centers
    
- edge computing environments
    
- multi-cloud deployments
    

However, self-managed Kubernetes clusters introduce challenges.

---

### Kubernetes Distribution Fragmentation

Many Kubernetes distributions exist:

- Kubernetes upstream
    
- Rancher
    
- OpenShift
    
- k3s
    
- others
    

Each has different configurations and components.

---

### Version Compatibility

Running Kubernetes clusters across environments can cause compatibility problems.

Example:

```text
On-Prem Kubernetes → version mismatch
AWS EKS → different configuration
```

---

### Operational Consistency

Companies want the **same Kubernetes environment everywhere**.

---

Amazon EKS Distro solves these problems by providing **the exact Kubernetes distribution used by Amazon EKS**, enabling consistent clusters across environments.

---

# 3. Core Concepts and Components

---

## Kubernetes Distribution

A **distribution** is a packaged version of Kubernetes with validated components.

EKS-D includes the same components used in Amazon EKS.

---

## Kubernetes Control Plane Components

EKS-D includes core Kubernetes control plane services.

|Component|Function|
|---|---|
|API Server|Kubernetes API access|
|Controller Manager|manages cluster state|
|Scheduler|assigns pods to nodes|

---

## Worker Node Components

Worker nodes run container workloads.

Components include:

|Component|Function|
|---|---|
|kubelet|node agent|
|container runtime|runs containers|
|kube-proxy|networking|

---

## Container Runtime

EKS-D supports standard container runtimes such as:

- containerd
    
- Docker (older versions)
    

---

## Kubernetes Add-ons

EKS-D includes common Kubernetes add-ons used in Amazon EKS.

Examples:

- CoreDNS
    
- kube-proxy
    
- networking plugins
    

---

# 4. How the Service Works (Architecture Explanation)

---

### EKS Distro Architecture

```text
Kubernetes Cluster (EKS Distro)
        │
 ┌──────┼───────────────┐
 ▼      ▼               ▼
Control Plane       Worker Nodes
```

The control plane manages cluster state.

Worker nodes run container workloads.

---

### Hybrid Kubernetes Environment

```text
AWS EKS Cluster
      │
      ▼
Consistent Kubernetes Platform
 ┌────┼────────────┐
 ▼    ▼            ▼
AWS   On-Prem      Edge
```

Using EKS-D ensures compatibility.

---

### Deployment Workflow

```text
Download EKS Distro
        │
        ▼
Install Kubernetes Components
        │
        ▼
Deploy Applications
```

---

# 5. Key Features and Capabilities

---

## Same Kubernetes as Amazon EKS

EKS-D uses **the exact Kubernetes versions and components used by EKS**.

---

## Open Source

EKS-D is **fully open source**.

Organizations can modify or customize it.

---

## Kubernetes Compatibility

Clusters created with EKS-D behave similarly to Amazon EKS clusters.

---

## Hybrid Deployment Support

EKS-D can run on:

- on-prem servers
    
- edge devices
    
- virtual machines
    
- other clouds
    

---

## Security Patches and Updates

AWS regularly provides **security updates and validated Kubernetes builds**.

---

# 6. Real Architecture Examples

---

## Example 1 — Hybrid Kubernetes Platform

```text
AWS EKS
     │
     ▼
EKS Distro
 ┌────┼─────────────┐
 ▼    ▼             ▼
On-Prem Server   Edge Device   Other Cloud
```

This ensures a consistent Kubernetes environment.

---

## Example 2 — Edge Processing

```text
IoT Devices
     │
     ▼
Edge Server
     │
     ▼
EKS Distro Kubernetes
```

Local containers process data near the device.

---

## Example 3 — Multi-Cloud Kubernetes

```text
Kubernetes Cluster
 ┌────┼─────────────┐
 ▼    ▼             ▼
AWS   Azure         On-Prem
```

EKS-D ensures Kubernetes compatibility.

---

# 7. Service Comparisons

---

## EKS Distro vs Amazon EKS

|Feature|EKS Distro|Amazon EKS|
|---|---|---|
|control plane|self-managed|AWS-managed|
|infrastructure|any environment|AWS|
|Kubernetes management|manual|managed|

---

## EKS Distro vs EKS Anywhere

|Feature|EKS Distro|EKS Anywhere|
|---|---|---|
|deployment|manual Kubernetes|automated cluster management|
|tooling|raw Kubernetes|cluster lifecycle tools|

---

## EKS Distro vs ECS

|Feature|EKS Distro|ECS|
|---|---|---|
|orchestration|Kubernetes|AWS-native|
|complexity|higher|simpler|

---

# 8. Security Model

---

## Kubernetes RBAC

Access control is managed using Kubernetes **Role-Based Access Control (RBAC)**.

---

## TLS Encryption

All Kubernetes API communications are encrypted using TLS.

---

## Container Isolation

Containers run in isolated runtime environments.

---

## Security Updates

AWS provides validated security patches for EKS-D.

---

# 9. Scaling and Performance Characteristics

---

## Horizontal Scaling

Add worker nodes to increase cluster capacity.

---

## Distributed Architecture

Clusters can run across multiple physical machines.

---

## Edge Performance

Containers can run close to users for low latency.

---

## Flexible Infrastructure

Works with many types of infrastructure platforms.

---

# 10. When to Use the Service

Use Amazon EKS Distro when:

- running Kubernetes outside AWS
    
- maintaining compatibility with Amazon EKS
    
- building hybrid or multi-cloud Kubernetes environments
    
- requiring an open-source Kubernetes distribution from AWS
    

Examples:

- enterprise hybrid cloud
    
- edge computing
    
- regulated industries with on-prem requirements
    

---

# 11. When NOT to Use the Service

Do not use EKS Distro when:

|Scenario|Better Service|
|---|---|
|managed Kubernetes in AWS|Amazon EKS|
|simple container orchestration|ECS|
|automated on-prem Kubernetes deployment|EKS Anywhere|

---

# 12. Exam Triggers (Important for AWS SAA)

Key phrases indicating **Amazon EKS Distro**:

- "open-source Kubernetes distribution from AWS"
    
- "run same Kubernetes as EKS outside AWS"
    
- "self-managed Kubernetes compatible with EKS"
    

---

# 13. Common Exam Scenarios

---

### Scenario 1

A company wants **the same Kubernetes distribution used by Amazon EKS but running on its own infrastructure**.

Correct answer:

**Amazon EKS Distro**

---

### Scenario 2

An organization needs **a self-managed Kubernetes cluster compatible with Amazon EKS**.

Correct answer:

**EKS Distro**

---

### Scenario 3

A team wants **AWS-supported Kubernetes distribution for hybrid environments**.

Correct answer:

**Amazon EKS Distro**

---

# 14. Common Exam Traps

---

### Trap 1 — Choosing Amazon EKS

EKS runs Kubernetes inside AWS.

---

### Trap 2 — Choosing EKS Anywhere

EKS Anywhere includes cluster lifecycle tools.

---

### Trap 3 — Choosing ECS

ECS uses a different orchestration system.

---

# 15. Memory Trick

Think:

```text
EKS Distro = The Kubernetes Behind EKS
```

Or:

```text
AWS Kubernetes Distribution
```

---

# 16. Final Architect-Level Summary

Amazon EKS Distro is an **open-source Kubernetes distribution maintained by AWS that provides the exact Kubernetes components used in Amazon EKS**, enabling organizations to run Kubernetes clusters outside AWS while maintaining compatibility with the EKS ecosystem.

From a cloud architect perspective, EKS Distro is ideal for **organizations that want full control over Kubernetes infrastructure while ensuring consistency with Amazon EKS across hybrid or multi-cloud environments**.