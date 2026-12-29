# Elastic Load Balancing (ELB)

---

# 1. What the Service Is

**Elastic Load Balancing (ELB)** is a **managed AWS service that automatically distributes incoming traffic across multiple compute resources** such as:

- **Amazon EC2 instances**
    
- **Containers (ECS / EKS)**
    
- **Lambda functions**
    
- **IP addresses**
    

Its purpose is to **improve availability, scalability, and fault tolerance** by preventing any single server from becoming overwhelmed.

Example concept:

```text
User Traffic
     │
     ▼
Elastic Load Balancer
     │
 ┌───┴───────────┐
 │               │
EC2 Instance  EC2 Instance
```

ELB ensures that **traffic is balanced across healthy targets**.

AWS provides **four types of load balancers**.

---

# 2. The Problem the Service Solves

Applications often receive unpredictable traffic.

Without load balancing:

|Problem|Explanation|
|---|---|
|Single server overload|One server receives all requests|
|Poor availability|Server failure brings down the application|
|Manual scaling|Difficult to distribute traffic|
|Uneven resource utilization|Some servers idle while others overloaded|

Example problem:

```text
10,000 users → Single EC2 instance
→ Server crash
```

Elastic Load Balancing solves this by:

- Distributing traffic across servers
    
- Detecting unhealthy instances
    
- Automatically rerouting traffic
    
- Supporting automatic scaling
    

---

# 3. Core Concepts and Components

## Load Balancer

The **load balancer** receives incoming requests and distributes them to targets.

Example:

```text
Internet → ELB → EC2 instances
```

---

## Target Groups

Targets are the resources that receive traffic.

Supported targets:

|Target Type|Example|
|---|---|
|EC2 Instances|Web servers|
|Containers|ECS / EKS services|
|Lambda|Serverless backend|
|IP Addresses|On-premise services|

Targets are organized into **target groups**.

---

## Listeners

A **listener** checks for incoming connections using specific protocols and ports.

Example:

```text
Listener:
Protocol: HTTPS
Port: 443
```

---

## Health Checks

ELB continuously checks the health of targets.

Example:

```text
GET /health
```

If a target fails:

```text
Target marked unhealthy → Traffic stopped
```

---

## Availability Zone Integration

Load balancers distribute traffic across **multiple Availability Zones (AZs)**.

Architecture:

```text
Internet
   │
   ▼
ELB
   │
 ┌─┴─────────┐
AZ1         AZ2
EC2         EC2
```

---

# 4. How the Service Works (Architecture Explanation)

### Basic Load Balancing Flow

```text
User Request
     │
     ▼
Elastic Load Balancer
     │
     ▼
Target Group
     │
 ┌───┴─────────┐
EC2 A        EC2 B
```

Steps:

1. Client sends request.
    
2. Load balancer receives request.
    
3. ELB chooses healthy target.
    
4. Request forwarded.
    
5. Response returned to client.
    

---

### Health Check Flow

```text
ELB
 │
 ├── Check instance A → Healthy
 └── Check instance B → Unhealthy
```

Traffic only goes to healthy targets.

---

# 5. Key Features and Capabilities

|Feature|Description|
|---|---|
|Automatic traffic distribution|Distributes load across instances|
|High availability|Multi-AZ support|
|Health checks|Removes unhealthy targets|
|SSL/TLS termination|Offloads encryption|
|Integration with Auto Scaling|Dynamically adjusts infrastructure|
|Path-based routing|Route requests based on URL|
|Host-based routing|Route based on domain name|
|Sticky sessions|Route users to same server|

---

# 6. Real Architecture Examples

---

## Example 1: Web Application

```text
Users
  │
  ▼
Application Load Balancer
  │
 ┌─┴─────────┐
EC2        EC2
```

ALB distributes HTTP traffic.

---

## Example 2: Microservices Architecture

```text
User
 │
 ▼
Application Load Balancer
 │
 ├── /api → Service A
 └── /auth → Service B
```

ALB supports **path-based routing**.

---

## Example 3: High-Traffic Website

```text
Internet
   │
   ▼
ALB
   │
   ▼
Auto Scaling Group
   │
 ┌─┴─────────┐
EC2        EC2
```

Traffic increases → Auto Scaling launches new instances.

---

# 7. Service Comparisons

## Types of Elastic Load Balancers

|Type|Layer|Use Case|
|---|---|---|
|Application Load Balancer (ALB)|Layer 7|HTTP/HTTPS web apps|
|Network Load Balancer (NLB)|Layer 4|Ultra-high performance TCP/UDP|
|Gateway Load Balancer (GWLB)|Layer 3|Security appliances|
|Classic Load Balancer (CLB)|Layer 4/7|Legacy workloads|

---

## ALB vs NLB

|Feature|ALB|NLB|
|---|---|---|
|Protocol|HTTP/HTTPS|TCP/UDP|
|Layer|7|4|
|Use case|Web applications|Low latency services|
|Advanced routing|Yes|No|

---

## ELB vs Route 53

|Feature|ELB|Route 53|
|---|---|---|
|Purpose|Traffic distribution|DNS routing|
|Routing type|Instance-level|DNS-level|

---

# 8. Security Model

ELB integrates with AWS security mechanisms.

---

## Security Groups

Control incoming traffic.

Example:

```text
Allow:
Port 443
Source: Internet
```

---

## TLS/SSL Termination

ELB can handle encryption.

Example flow:

```text
Client → HTTPS → ELB → HTTP → EC2
```

This reduces compute load on servers.

---

## AWS WAF Integration

ELB integrates with **AWS Web Application Firewall**.

Example protection:

- SQL injection
    
- XSS attacks
    

---

## IAM

IAM controls:

- Who can create load balancers
    
- Who can modify listeners
    

---

# 9. Scaling and Performance Characteristics

ELB automatically scales to handle traffic.

Capabilities:

|Feature|Description|
|---|---|
|Automatic scaling|Handles traffic spikes|
|Millions of requests|Designed for internet-scale workloads|
|Multi-AZ redundancy|Fault-tolerant|
|Low latency routing|Efficient traffic distribution|

NLB is optimized for **extreme performance**.

Example:

```text
Millions of requests per second
```

---

# 10. When to Use the Service

Use ELB when:

- You need **high availability**
    
- You want to **distribute traffic across servers**
    
- Your application must **scale automatically**
    
- You want **fault tolerance**
    

Typical workloads:

- Web applications
    
- Microservices architectures
    
- High-traffic APIs
    
- Containerized applications
    

---

# 11. When NOT to Use the Service

Do NOT use ELB when:

|Scenario|Better Service|
|---|---|
|Global DNS routing|Route 53|
|Content caching|CloudFront|
|Simple static website|S3 static hosting|

---

# 12. Exam Triggers (Important for AWS SAA Exam)

Look for phrases like:

- **Distribute traffic across multiple instances**
    
- **High availability web application**
    
- **Remove unhealthy servers**
    
- **Auto Scaling integration**
    
- **Load balancing HTTP traffic**
    

These indicate:

```text
Elastic Load Balancing
```

---

# 13. Common Exam Scenarios

### Scenario 1

A web application must **distribute traffic across multiple EC2 instances**.

Solution:

**Application Load Balancer**

---

### Scenario 2

A gaming platform requires **ultra-low latency TCP load balancing**.

Solution:

**Network Load Balancer**

---

### Scenario 3

A security team wants to **insert firewall appliances transparently into traffic flow**.

Solution:

**Gateway Load Balancer**

---

# 14. Common Exam Traps

|Trap|Why It’s Wrong|
|---|---|
|Using Route 53 instead of ELB|Route 53 is DNS routing|
|Using single EC2 instance|No high availability|
|Using Classic Load Balancer|Legacy service|

---

# 15. Memory Trick

Think:

```text
ELB = Evenly Load Balance
```

Or:

```text
ELB spreads traffic across servers
```

---

# 16. Final Architect-Level Summary

Elastic Load Balancing is a **core AWS service for distributing application traffic across multiple compute resources**, ensuring high availability, fault tolerance, and scalability.

AWS provides multiple load balancer types optimized for different layers of the networking stack.

In modern AWS architectures, ELB is commonly used with:

- **Auto Scaling Groups**
    
- **EC2**
    
- **ECS / EKS containers**
    
- **Lambda**
    

From an architect perspective:

**ELB ensures that applications remain resilient and scalable by distributing traffic intelligently across healthy compute resources.**