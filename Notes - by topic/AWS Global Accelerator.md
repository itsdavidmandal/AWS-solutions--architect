# AWS Global Accelerator — AWS SAA-C03 Detailed Study Notes

---

# 1. What the Service Is

**AWS Global Accelerator** is a **networking service that improves the availability, performance, and reliability of applications with global users by routing traffic through the AWS global network infrastructure**.

It provides **two static anycast IP addresses** that act as entry points to your application. Traffic from users around the world is routed to the **nearest AWS edge location** and then travels across the **AWS global backbone network** to the optimal regional endpoint.

Supported endpoints include:

- Application Load Balancer (ALB)
    
- Network Load Balancer (NLB)
    
- EC2 instances
    
- Elastic IPs
    

Example architecture:

```text
Users Worldwide
        │
        ▼
AWS Global Edge Location
        │
        ▼
AWS Global Accelerator
        │
        ▼
Regional Endpoints
(ALB / EC2)
```

This improves **latency, failover speed, and application availability**.

---

# 2. The Problem the Service Solves

Applications with global users face networking challenges.

---

### Internet Latency

Normally traffic travels across the **public internet**, which may:

- take inefficient routes
    
- suffer from congestion
    
- have unpredictable latency
    

Example:

```text
User (India) → Internet → US Server
```

This can cause slow performance.

---

### Slow Failover

If a region becomes unavailable, DNS-based failover systems may take **minutes** to redirect traffic.

DNS caching delays recovery.

---

### Performance Variability

Network paths across the internet change constantly.

Users may experience inconsistent performance.

---

AWS Global Accelerator solves these problems by:

- using AWS’s private global network
    
- optimizing routing paths
    
- providing fast regional failover
    

---

# 3. Core Concepts and Components

---

## Accelerator

An **accelerator** is the main configuration object.

It provides:

- two static anycast IP addresses
    
- global entry points for traffic
    

Example:

```text
203.0.113.1
203.0.113.2
```

Clients use these IPs to access your application.

---

## Listeners

Listeners define **which protocols and ports are accepted**.

Example:

|Protocol|Port|
|---|---|
|TCP|80|
|TCP|443|
|UDP|53|

---

## Endpoint Groups

Endpoint groups represent **regional deployments of your application**.

Example:

|Region|Endpoint|
|---|---|
|us-east-1|ALB|
|eu-west-1|ALB|

Each group can have:

- traffic weights
    
- health checks
    

---

## Endpoints

Endpoints are the **actual backend resources**.

Examples:

- Application Load Balancer
    
- Network Load Balancer
    
- EC2 instance
    
- Elastic IP
    

---

# 4. How the Service Works (Architecture Explanation)

---

### Global Accelerator Traffic Flow

```text
User Request
      │
      ▼
Nearest AWS Edge Location
      │
      ▼
AWS Global Accelerator
      │
      ▼
AWS Global Backbone Network
      │
      ▼
Regional Endpoint
(ALB / EC2)
```

Traffic quickly enters the AWS network and travels through optimized routes.

---

### Multi-Region Architecture

```text
Global Users
     │
     ▼
AWS Global Accelerator
     │
 ┌───┴──────────┐
 ▼              ▼
Region A       Region B
(ALB)          (ALB)
```

If Region A fails:

```text
Traffic automatically shifts to Region B
```

Failover occurs **in seconds**.

---

# 5. Key Features and Capabilities

---

## Static Anycast IP Addresses

Global Accelerator provides **two static IP addresses**.

Advantages:

- stable endpoints
    
- no DNS changes required
    
- easier firewall rules
    

---

## Improved Network Performance

Traffic travels through the **AWS global backbone network** instead of the public internet.

Benefits:

- lower latency
    
- fewer hops
    
- consistent performance
    

---

## Automatic Failover

Global Accelerator continuously monitors endpoint health.

If an endpoint fails:

```text
Traffic automatically routed to healthy endpoint
```

Failover occurs rapidly.

---

## Traffic Distribution

Traffic can be distributed between regions using **weights**.

Example:

```text
Region A → 80%
Region B → 20%
```

---

## Health Checks

Global Accelerator continuously checks endpoint health.

Unhealthy endpoints are automatically removed from routing.

---

# 6. Real Architecture Examples

---

## Example 1 — Multi-Region Web Application

```text
Users Worldwide
       │
       ▼
AWS Global Accelerator
       │
 ┌─────┴─────┐
 ▼           ▼
ALB (US)   ALB (EU)
```

Improves performance for global users.

---

## Example 2 — Disaster Recovery Architecture

```text
Primary Region
       │
       ▼
Global Accelerator
       │
       ▼
Secondary Region
```

If primary fails, traffic shifts automatically.

---

## Example 3 — Gaming Application

```text
Players
   │
   ▼
Global Accelerator
   │
   ▼
Regional Game Servers
```

Provides consistent latency.

---

# 7. Service Comparisons

---

## Global Accelerator vs CloudFront

|Feature|Global Accelerator|CloudFront|
|---|---|---|
|Purpose|network acceleration|content delivery|
|Caching|No|Yes|
|Static IPs|Yes|No|
|Protocols|TCP/UDP|HTTP/HTTPS|

---

## Global Accelerator vs Route 53

|Feature|Global Accelerator|Route 53|
|---|---|---|
|Routing method|network-level|DNS-level|
|Failover speed|seconds|minutes|
|Static IPs|Yes|No|

---

## Global Accelerator vs ALB

|Feature|Global Accelerator|ALB|
|---|---|---|
|Global traffic routing|Yes|No|
|Layer|network layer|application layer|
|Global entry point|Yes|No|

---

# 8. Security Model

---

## AWS Shield Integration

Global Accelerator automatically includes **AWS Shield Standard** protection against DDoS attacks.

---

## Security Groups

Security groups protect backend resources.

---

## Network Isolation

Traffic flows through AWS infrastructure, reducing exposure to the public internet.

---

## IAM Access Control

IAM policies control who can:

- create accelerators
    
- modify routing
    

---

# 9. Scaling and Performance Characteristics

---

## Global Scalability

Global Accelerator automatically scales to handle **millions of requests**.

---

## Low Latency

Traffic enters the AWS backbone quickly through the nearest edge location.

---

## High Availability

Traffic automatically reroutes to healthy endpoints.

---

## Fast Failover

Failover occurs in **seconds**, faster than DNS-based systems.

---

# 10. When to Use the Service

Use Global Accelerator when:

- applications have global users
    
- low latency is required
    
- fast regional failover is needed
    
- static IP endpoints are required
    

Examples:

- global web applications
    
- gaming platforms
    
- financial trading systems
    
- real-time communication platforms
    

---

# 11. When NOT to Use the Service

Do not use Global Accelerator when:

|Scenario|Better Service|
|---|---|
|content caching|CloudFront|
|static website hosting|CloudFront + S3|
|DNS routing only|Route 53|

---

# 12. Exam Triggers (Important for AWS SAA)

Key phrases indicating **Global Accelerator**:

- "improve global application performance"
    
- "static IP addresses for global application"
    
- "fast failover between regions"
    
- "route traffic through AWS global network"
    

---

# 13. Common Exam Scenarios

---

### Scenario 1

A global application needs **low latency access and improved network performance for worldwide users**.

Correct answer:

**AWS Global Accelerator**

---

### Scenario 2

A company wants **static IP addresses for a multi-region application**.

Correct answer:

**Global Accelerator**

---

### Scenario 3

An application requires **fast failover between AWS regions**.

Correct answer:

**AWS Global Accelerator**

---

# 14. Common Exam Traps

---

### Trap 1 — Choosing CloudFront

CloudFront improves **content delivery**, not general TCP/UDP traffic.

---

### Trap 2 — Choosing Route 53

Route 53 failover relies on **DNS propagation**, which can be slower.

---

### Trap 3 — Using ALB Only

ALB does not provide **global traffic acceleration**.

---

# 15. Memory Trick

Think:

```text
Global Accelerator = Global Network Fast Lane
```

or

```text
Users → AWS Edge → AWS Backbone → Application
```

---

# 16. Final Architect-Level Summary

AWS Global Accelerator is a **networking service that improves global application performance and availability by routing traffic through the AWS global backbone network**.

It provides:

- static anycast IP addresses
    
- fast regional failover
    
- optimized routing
    
- improved latency for global users
    

From a cloud architect perspective, Global Accelerator is ideal for **global applications requiring consistent low latency, static IP endpoints, and rapid failover across regions**, especially when applications rely on **TCP or UDP traffic rather than HTTP-based content delivery**.