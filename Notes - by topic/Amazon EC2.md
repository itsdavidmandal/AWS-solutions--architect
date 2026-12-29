# Amazon Elastic Compute Cloud (Amazon EC2) — AWS SAA-C03 Detailed Study Notes

---

[EC2 instance types](../Rote%20learning%20stuff/EC2%20instance%20types.md)

[EC2 instance types](EC2%20instance%20types.md)

[Ports to remember](../Rote%20learning%20stuff/Ports%20to%20remember.md)
# 1. What the Service Is

**Amazon EC2 (Elastic Compute Cloud)** is a **web service that provides resizable virtual servers in the cloud**. It allows you to run applications on virtual machines without managing physical hardware.

These virtual machines are called **EC2 instances**.

EC2 provides:

- scalable compute capacity
    
- full control over operating systems
    
- flexible configuration of CPU, RAM, storage, and networking
    

Example architecture:

```text
Users → Load Balancer → EC2 Instances → Database
```

Example instance:

```text
EC2 Instance
- OS: Ubuntu
- CPU: 2 vCPU
- RAM: 4 GB
- Storage: EBS
```

EC2 is one of the **core foundational AWS services**.

---

# 2. The Problem the Service Solves

Before cloud computing, organizations had to purchase physical servers.

Problems included:

### Hardware Procurement Delays

Buying servers required:

- purchasing hardware
    
- shipping
    
- installation
    
- data center setup
    

This could take **weeks or months**.

---

### Over-Provisioning

Companies had to buy enough servers to handle peak traffic.

Example:

```text
Normal Load: 5 servers
Peak Load: 50 servers
```

Most servers remain unused most of the time.

---

### Infrastructure Management

Organizations must manage:

- hardware failures
    
- server maintenance
    
- operating system installation
    
- network configuration
    

---

Amazon EC2 solves these issues by providing **on-demand virtual servers that can be launched or terminated in minutes**.

---

# 3. Core Concepts and Components

---

## EC2 Instance

An **EC2 instance** is a virtual machine running in AWS.

Example:

```text
Instance ID: i-123456789
```

Instances can run different operating systems such as:

- Linux
    
- Windows
    
- Amazon Linux
    

---

## Amazon Machine Image (AMI)

An **AMI** is a template used to launch EC2 instances.

It contains:

- operating system
    
- software packages
    
- configuration settings
    

Example:

```text
AMI → Launch EC2 Instance
```

---

## Instance Types

EC2 instances come in different types optimized for different workloads.

|Category|Example|Purpose|
|---|---|---|
|General Purpose|t3, m5|balanced workloads|
|Compute Optimized|c5|CPU-heavy tasks|
|Memory Optimized|r5|in-memory databases|
|Storage Optimized|i3|high disk throughput|
|Accelerated Computing|p3, g4|GPU workloads|

---

## Elastic Block Store (EBS)

**EBS** provides persistent block storage for EC2 instances.

Example:

```text
EC2 Instance → EBS Volume
```

Data remains even if the instance stops.

---

## Security Groups

Security groups act as **virtual firewalls** controlling inbound and outbound traffic.

Example rule:

|Type|Port|Source|
|---|---|---|
|SSH|22|10.0.0.0/24|
|HTTP|80|0.0.0.0/0|

---

## Key Pairs

Used for secure SSH access to EC2 instances.

Example:

```text
Private Key → Login to Instance
```

---

# 4. How the Service Works (Architecture Explanation)

---

### EC2 Deployment Architecture

```text
User Request
     │
     ▼
Application Load Balancer
     │
     ▼
EC2 Auto Scaling Group
     │
     ▼
Multiple EC2 Instances
     │
     ▼
Database (RDS)
```

---

### Instance Launch Process

```text
AMI Selected
      │
      ▼
Choose Instance Type
      │
      ▼
Configure Networking
      │
      ▼
Attach Storage
      │
      ▼
Launch EC2 Instance
```

---

### High Availability Deployment

```text
Availability Zone A → EC2 Instance
Availability Zone B → EC2 Instance
Availability Zone C → EC2 Instance
```

This ensures fault tolerance.

---

# 5. Key Features and Capabilities

---

## Elastic Compute Capacity

Instances can be launched and terminated quickly.

---

## Multiple Instance Types

Supports many hardware configurations.

---

## Full OS Control

Users can install and manage their own software.

---

## Integration with AWS Services

EC2 integrates with:

- Elastic Load Balancer
    
- Auto Scaling
    
- CloudWatch
    
- IAM
    
- VPC
    

---

## Elastic IP Addresses

Provides static public IP addresses.

---

## Placement Groups

Allows optimized placement of instances for low latency or high availability.

---

# 6. Real Architecture Examples

---

## Example 1 — Web Application

```text
Users
 │
 ▼
CloudFront
 │
 ▼
Application Load Balancer
 │
 ▼
EC2 Instances
 │
 ▼
RDS Database
```

---

## Example 2 — Batch Processing System

```text
Job Queue
 │
 ▼
Auto Scaling Group
 │
 ▼
EC2 Workers
```

Workers scale based on job load.

---

## Example 3 — High Performance Computing

```text
Cluster of EC2 Instances
 │
 ▼
Parallel Computing
```

Used for scientific simulations.

---

# 7. Service Comparisons

---

## EC2 vs AWS Lambda

|Feature|EC2|Lambda|
|---|---|---|
|server management|required|none|
|runtime duration|unlimited|limited|
|scaling|manual/auto scaling|automatic|

---

## EC2 vs AWS Fargate

|Feature|EC2|Fargate|
|---|---|---|
|infrastructure control|full|none|
|container management|manual|managed|

---

## EC2 vs Elastic Beanstalk

|Feature|EC2|Elastic Beanstalk|
|---|---|---|
|abstraction level|low|higher|
|infrastructure management|manual|automated|

---

# 8. Security Model

---

## Security Groups

Control inbound and outbound traffic.

---

## IAM Roles

EC2 instances can assume IAM roles to access AWS services securely.

Example:

```text
EC2 → IAM Role → Access S3
```

---

## Encryption

Supports encryption:

- EBS volume encryption
    
- TLS communication
    

---

## Network Isolation

EC2 instances run inside **Amazon VPC**.

---

## Key Pair Authentication

Used for secure SSH access.

---

# 9. Scaling and Performance Characteristics

---

## Auto Scaling

EC2 instances can automatically scale based on demand.

---

## Load Balancing

Elastic Load Balancer distributes traffic across instances.

---

## High Performance

Supports high CPU, GPU, and memory configurations.

---

## Placement Groups

Optimize network performance between instances.

---

# 10. When to Use the Service

Use EC2 when:

- full control of the OS is required
    
- running traditional applications
    
- migrating on-prem workloads
    
- running custom software environments
    

Examples:

- web servers
    
- application servers
    
- batch processing systems
    
- legacy applications
    

---

# 11. When NOT to Use the Service

Do not use EC2 when:

|Scenario|Better Service|
|---|---|
|serverless applications|Lambda|
|container-only workloads|Fargate|
|managed PaaS deployments|Elastic Beanstalk|

---

# 12. Exam Triggers (Important for AWS SAA)

Key phrases indicating **Amazon EC2**:

- "virtual servers"
    
- "control over operating system"
    
- "custom software installation"
    
- "migrate existing applications"
    

---

# 13. Common Exam Scenarios

---

### Scenario 1

A company needs to **run a custom application requiring full OS control**.

Correct answer:

**Amazon EC2**

---

### Scenario 2

A legacy application must be migrated from on-premises servers to AWS with minimal changes.

Correct answer:

**EC2**

---

### Scenario 3

An application requires **long-running compute workloads**.

Correct answer:

**EC2 instances**

---

# 14. Common Exam Traps

---

### Trap 1 — Choosing Lambda

Lambda is for serverless short-lived workloads.

---

### Trap 2 — Choosing Fargate

Fargate is container-based, not general VM compute.

---

### Trap 3 — Using EC2 for simple serverless workloads

EC2 requires infrastructure management.

---

# 15. Memory Trick

Think:

```text
EC2 = Virtual Servers in AWS
```

or

```text
Elastic Compute = Scalable Virtual Machines
```

---

# 16. Final Architect-Level Summary

Amazon EC2 is the **core compute service in AWS**, providing scalable virtual machines that allow organizations to run applications with full operating system control.

It supports a wide variety of workloads, from traditional web servers to high-performance computing clusters, while integrating with AWS services for networking, security, and scaling.

From a cloud architect perspective, EC2 is the **most flexible compute service in AWS**, ideal for workloads requiring full control over infrastructure, custom software environments, and long-running compute processes.