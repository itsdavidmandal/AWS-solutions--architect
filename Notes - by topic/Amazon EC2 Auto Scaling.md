# Amazon EC2 Auto Scaling — AWS SAA-C03 Detailed Study Notes

---

# 1. What the Service Is

**Amazon EC2 Auto Scaling** is a service that **automatically adjusts the number of EC2 instances in a group based on demand** to maintain application performance and optimize costs.

It ensures that:

- enough instances run during high traffic
    
- fewer instances run during low traffic
    

Example architecture:

```text
Users
  │
  ▼
Application Load Balancer
  │
  ▼
Auto Scaling Group
 ├─ EC2 Instance
 ├─ EC2 Instance
 └─ EC2 Instance
```

If traffic increases:

```text
Auto Scaling → Launch New EC2 Instances
```

If traffic decreases:

```text
Auto Scaling → Terminate Extra Instances
```

This enables **automatic elasticity in compute infrastructure**.

---

# 2. The Problem the Service Solves

Applications often experience **fluctuating workloads**.

Examples:

- e-commerce sites during sales
    
- news websites during breaking news
    
- gaming platforms during peak hours
    

Without scaling:

```text
Low traffic → wasted servers
High traffic → system crashes
```

Problems include:

### Over-Provisioning

Companies run too many servers to prepare for peak load.

Example:

```text
Normal Load: 5 servers
Peak Load: 100 servers
```

Most of the time, 95 servers sit idle.

---

### Under-Provisioning

If not enough servers are running, the application becomes slow or unavailable.

---

### Manual Scaling

Manual scaling requires constant monitoring and intervention.

---

EC2 Auto Scaling solves these issues by automatically adjusting the number of instances.

---

# 3. Core Concepts and Components

---

## Auto Scaling Group (ASG)

An **Auto Scaling Group** is a logical group of EC2 instances managed by Auto Scaling.

Example configuration:

|Parameter|Example|
|---|---|
|Minimum instances|2|
|Desired capacity|4|
|Maximum instances|10|

Meaning:

```text
Always keep at least 2 instances
Normally run 4
Can scale up to 10
```

---

## Launch Template / Launch Configuration

Defines how instances are launched.

Includes:

- AMI
    
- instance type
    
- storage
    
- security groups
    
- key pair
    

Example:

```text
Launch Template → t3.medium + Amazon Linux + EBS
```

---

## Scaling Policies

Define when Auto Scaling should increase or decrease instances.

Types:

|Policy Type|Description|
|---|---|
|Target Tracking|maintain a specific metric value|
|Step Scaling|adjust capacity based on thresholds|
|Simple Scaling|basic scaling actions|

---

## Health Checks

Auto Scaling monitors instance health.

Sources:

- EC2 health checks
    
- Load Balancer health checks
    

If an instance fails:

```text
Terminate Instance → Launch Replacement
```

---

# 4. How the Service Works (Architecture Explanation)

---

### Auto Scaling Architecture

```text
Users
 │
 ▼
Load Balancer
 │
 ▼
Auto Scaling Group
 │
 ├─ EC2 Instance
 ├─ EC2 Instance
 └─ EC2 Instance
```

---

### Scaling Workflow

```text
High CPU Usage
      │
      ▼
CloudWatch Alarm
      │
      ▼
Auto Scaling Policy Triggered
      │
      ▼
Launch New Instances
```

---

### Scaling Down

```text
Low CPU Usage
      │
      ▼
CloudWatch Alarm
      │
      ▼
Auto Scaling
      │
      ▼
Terminate Instances
```

---

# 5. Key Features and Capabilities

---

## Automatic Scaling

Automatically increases or decreases instance count.

---

## Self-Healing Infrastructure

If an instance fails, Auto Scaling automatically replaces it.

---

## Integration with Load Balancers

Works with:

- Application Load Balancer
    
- Network Load Balancer
    

---

## Scheduled Scaling

Scale instances at specific times.

Example:

```text
Scale to 20 instances at 9 AM
```

---

## Dynamic Scaling

Scale based on metrics such as:

- CPU utilization
    
- request count
    
- network traffic
    

---

## Multi-AZ Deployment

Auto Scaling distributes instances across multiple Availability Zones.

---

# 6. Real Architecture Examples

---

## Example 1 — Web Application Scaling

```text
Users
 │
 ▼
Application Load Balancer
 │
 ▼
Auto Scaling Group
 │
 ├─ EC2
 ├─ EC2
 └─ EC2
```

Instances increase during traffic spikes.

---

## Example 2 — Batch Processing Workers

```text
Job Queue (SQS)
     │
     ▼
Auto Scaling Group
     │
     ▼
Worker Instances
```

Workers scale based on queue size.

---

## Example 3 — Scheduled Traffic Patterns

```text
Daytime → 10 instances
Nighttime → 2 instances
```

Scheduled scaling optimizes costs.

---

# 7. Service Comparisons

---

## EC2 Auto Scaling vs AWS Auto Scaling

|Feature|EC2 Auto Scaling|AWS Auto Scaling|
|---|---|---|
|resource type|EC2 only|multiple services|
|scaling control|instance-level|cross-service|

---

## Auto Scaling vs Lambda Scaling

|Feature|EC2 Auto Scaling|Lambda|
|---|---|---|
|scaling method|instance-based|function-based|
|infrastructure management|required|none|

---

## Auto Scaling vs Manual Scaling

|Feature|Auto Scaling|Manual|
|---|---|---|
|automation|Yes|No|
|reliability|high|lower|

---

# 8. Security Model

---

## IAM Integration

IAM roles control:

- scaling actions
    
- instance permissions
    

---

## VPC Security

Instances operate inside a VPC and use:

- security groups
    
- network ACLs
    

---

## Encryption

Supports encrypted EBS volumes.

---

## Instance Role Security

EC2 instances can access AWS services using IAM roles.

---

# 9. Scaling and Performance Characteristics

---

## Horizontal Scaling

Adds more instances to handle load.

---

## Rapid Scaling

New instances can launch within minutes.

---

## Fault Tolerance

Instances spread across multiple AZs.

---

## Elastic Capacity

Automatically adjusts to workload demand.

---

# 10. When to Use the Service

Use EC2 Auto Scaling when:

- application load fluctuates
    
- high availability is required
    
- scaling infrastructure automatically
    
- replacing failed instances automatically
    

Examples:

- web applications
    
- microservices
    
- batch processing workers
    

---

# 11. When NOT to Use the Service

Do not use Auto Scaling when:

|Scenario|Better Service|
|---|---|
|serverless workloads|Lambda|
|container workloads|ECS/Fargate|
|small static workloads|fixed EC2|

---

# 12. Exam Triggers (Important for AWS SAA)

Key phrases indicating **EC2 Auto Scaling**:

- "automatically adjust number of EC2 instances"
    
- "handle traffic spikes"
    
- "replace unhealthy instances"
    
- "maintain desired capacity"
    

---

# 13. Common Exam Scenarios

---

### Scenario 1

An application must **automatically scale EC2 instances during traffic spikes**.

Correct answer:

**EC2 Auto Scaling**

---

### Scenario 2

A system must **maintain a minimum number of EC2 instances even if instances fail**.

Correct answer:

**Auto Scaling Group**

---

### Scenario 3

An application must **scale based on CPU utilization metrics**.

Correct answer:

**Auto Scaling + CloudWatch**

---

# 14. Common Exam Traps

---

### Trap 1 — Using manual instance management

Auto Scaling should handle instance provisioning automatically.

---

### Trap 2 — Choosing Lambda for long-running workloads

Lambda is not suitable for long-running compute tasks.

---

### Trap 3 — Not using load balancers with Auto Scaling

Auto Scaling works best with load balancing.

---

# 15. Memory Trick

Think:

```text
Auto Scaling = Automatic EC2 Capacity Adjustment
```

or

```text
Traffic ↑ → Instances ↑
Traffic ↓ → Instances ↓
```

---

# 16. Final Architect-Level Summary

Amazon EC2 Auto Scaling is a **service that automatically adjusts EC2 compute capacity to match application demand**, ensuring high availability and cost efficiency.

It maintains application performance by dynamically launching or terminating instances based on defined policies and metrics.

From a cloud architect perspective, EC2 Auto Scaling is a **critical component for building resilient, scalable cloud architectures that adapt automatically to workload changes**.