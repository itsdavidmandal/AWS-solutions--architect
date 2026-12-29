# Amazon CloudFront — AWS SAA-C03 Detailed Study Notes

---

# 1. What the Service Is

**Amazon CloudFront** is AWS’s **Content Delivery Network (CDN)**.

A CDN is a globally distributed network of **edge locations** that cache and deliver content closer to users.

CloudFront accelerates delivery of:

- websites
    
- APIs
    
- video streams
    
- static files
    
- dynamic content
    

Instead of users requesting data directly from an origin server, they retrieve content from the **nearest edge location**, which significantly reduces latency.

CloudFront can cache content from multiple origins such as:

- **Amazon S3**
    
- **Application Load Balancer**
    
- **EC2**
    
- **API Gateway**
    
- **custom HTTP servers**
    

CloudFront operates on a **global network of hundreds of edge locations**.

---

# 2. The Problem the Service Solves

Without a CDN, users must retrieve content directly from the **origin server**, which may be located far away.

Example:

User in Tokyo requesting a website hosted in **US-East (Virginia)**.

Problems:

### High Latency

Distance increases network travel time.

Example:

```plaintext
User → Internet → US Server
```

Round-trip latency increases significantly.

---

### Server Overload

If thousands of users request the same content:

- origin server becomes overloaded
    
- bandwidth costs increase
    

---

### Slow Website Performance

Users expect fast loading times.

Slow performance can cause:

- higher bounce rates
    
- poor user experience
    

---

### Security Risks

Origin servers exposed directly to the internet are vulnerable to:

- DDoS attacks
    
- traffic spikes
    

---

CloudFront solves these problems by:

- caching content at edge locations
    
- reducing latency
    
- protecting origin infrastructure
    

---

# 3. Core Concepts and Components

---

## Edge Locations

**Edge locations** are geographically distributed data centers where CloudFront caches content.

Users are automatically routed to the **nearest edge location**.

Example:

```plaintext
User (London)
      │
      ▼
London Edge Location
      │
      ▼
Origin Server (if cache miss)
```

---

## Origin

The **origin** is the backend source of content.

Supported origins include:

|Origin Type|Example|
|---|---|
|Amazon S3|static website|
|ALB|web application|
|EC2|application server|
|API Gateway|REST APIs|
|Custom HTTP server|external origin|

---

## Distribution

A **CloudFront distribution** is the configuration defining how content is delivered.

There are two distribution types:

|Distribution Type|Purpose|
|---|---|
|Web distribution|Websites, APIs|
|RTMP distribution (legacy)|Video streaming|

---

## Cache Behavior

Cache behaviors define **how CloudFront handles requests**.

Includes rules such as:

- path patterns
    
- cache TTL
    
- allowed HTTP methods
    
- forwarding headers/cookies
    

Example:

```plaintext
/images/*
cache 24 hours
```

---

## Cache Hit vs Cache Miss

### Cache Hit

Content exists at edge location.

```plaintext
User → Edge → Response
```

Very fast.

---

### Cache Miss

Edge location does not have content.

```plaintext
User → Edge → Origin → Edge → User
```

Content is cached for future requests.

---

## TTL (Time To Live)

Defines how long content stays cached.

Example:

```plaintext
TTL = 3600 seconds
```

Content cached for **1 hour**.

---

# 4. How the Service Works (Architecture Explanation)

### CloudFront Request Flow

```plaintext
User Request
     │
DNS resolves CloudFront domain
     │
     ▼
Nearest Edge Location
     │
Cache Check
 ┌───────────────┐
 │ Cache Hit?    │
 └───────────────┘
   │        │
   │Yes     │No
   ▼        ▼
Return     Fetch from Origin
Content       │
              ▼
        Cache at Edge
              │
              ▼
          Return to User
```

---

### Example Architecture

```plaintext
User
 │
 ▼
CloudFront Edge Location
 │
 ▼
Application Load Balancer
 │
 ▼
EC2 Application Servers
 │
 ▼
RDS Database
```

CloudFront caches static content like:

- images
    
- CSS
    
- JavaScript
    

---

# 5. Key Features and Capabilities

---

## Global Edge Network

CloudFront uses **hundreds of edge locations worldwide**.

This reduces latency dramatically.

---

## Content Caching

CloudFront caches:

- images
    
- videos
    
- scripts
    
- API responses
    

---

## Dynamic Content Acceleration

CloudFront accelerates even **non-cached dynamic requests**.

Uses optimized network routes.

---

## Origin Shield

Provides an additional caching layer to reduce origin load.

---

## HTTPS Support

Supports secure connections using:

- TLS/SSL
    
- AWS Certificate Manager
    

---

## Custom Domain Support

You can use custom domains like:

```
cdn.example.com
```

---

## Real-Time Metrics

Integrated with:

- CloudWatch
    
- access logs
    

---

# 6. Real Architecture Examples

---

# Example 1 — Static Website Hosting

Architecture:

```plaintext
User
 │
 ▼
CloudFront
 │
 ▼
Amazon S3 Bucket
```

CloudFront caches static files:

- images
    
- HTML
    
- CSS
    

Benefits:

- faster delivery
    
- reduced S3 requests
    

---

# Example 2 — Web Application Acceleration

Architecture:

```plaintext
User
 │
 ▼
CloudFront
 │
 ▼
Application Load Balancer
 │
 ▼
EC2 Instances
```

CloudFront caches static content.

Dynamic requests go to ALB.

---

# Example 3 — API Acceleration

Architecture:

```plaintext
Users
 │
 ▼
CloudFront
 │
 ▼
API Gateway
 │
 ▼
Lambda Functions
```

Benefits:

- global API performance
    
- caching API responses
    

---

# 7. Service Comparisons

---

# CloudFront vs Global Accelerator

|Feature|CloudFront|Global Accelerator|
|---|---|---|
|Purpose|CDN caching|network acceleration|
|Content caching|Yes|No|
|Use case|websites|TCP/UDP apps|
|Protocol|HTTP/HTTPS|TCP/UDP|

---

# CloudFront vs S3 Direct Access

|Feature|CloudFront|Direct S3|
|---|---|---|
|Performance|Fast globally|Slower for distant users|
|Security|Can hide S3 origin|Public exposure|
|Cost|Lower bandwidth cost|Higher transfer cost|

---

# CloudFront vs ALB

|Feature|CloudFront|ALB|
|---|---|---|
|Global distribution|Yes|No|
|Caching|Yes|No|
|Layer|Edge CDN|Layer 7 load balancer|

---

# 8. Security Model

---

## HTTPS Encryption

CloudFront supports HTTPS using:

- AWS Certificate Manager
    
- custom certificates
    

---

## Origin Access Control (OAC) / OAI

Used to restrict direct access to S3.

Example:

```plaintext
Users → CloudFront → S3
```

S3 cannot be accessed directly.

---

## AWS Shield

CloudFront includes **AWS Shield Standard** for DDoS protection.

---

## AWS WAF Integration

CloudFront integrates with **AWS WAF** to protect applications from:

- SQL injection
    
- XSS attacks
    
- bots
    

---

## Signed URLs and Cookies

Used to control access to private content.

Example:

- paid video streaming
    
- premium downloads
    

---

# 9. Scaling and Performance Characteristics

---

## Global Scaling

CloudFront automatically scales globally.

Handles **millions of requests per second**.

---

## Edge Caching

Frequently requested content served from **edge caches**, reducing origin load.

---

## Network Optimization

CloudFront uses AWS backbone network to reduce latency.

---

## Request Coalescing

Multiple simultaneous requests for same object are consolidated.

---

# 10. When to Use the Service

Use CloudFront when:

- delivering static websites globally
    
- accelerating dynamic web apps
    
- streaming video
    
- protecting origin servers
    
- reducing latency worldwide
    

---

# 11. When NOT to Use the Service

Do not use CloudFront when:

|Scenario|Better Service|
|---|---|
|Private network connectivity|Direct Connect|
|Layer 7 load balancing|ALB|
|TCP acceleration|Global Accelerator|
|Internal services only|Internal ALB|

---

# 12. Exam Triggers (Important for AWS SAA)

Key phrases indicating **CloudFront**:

- "global content delivery"
    
- "low latency worldwide"
    
- "CDN"
    
- "edge caching"
    
- "static website acceleration"
    
- "protect origin servers"
    
- "reduce latency for global users"
    

---

# 13. Common Exam Scenarios

---

### Scenario 1

A company wants to deliver **static website content globally with low latency**.

Correct answer:

**CloudFront**

---

### Scenario 2

An application hosted in AWS needs to **serve images to global users quickly**.

Answer:

**CloudFront**

---

### Scenario 3

A company wants to **prevent direct access to S3 and allow access only through CDN**.

Answer:

**CloudFront + Origin Access Control**

---

# 14. Common Exam Traps

---

### Trap 1 — Choosing S3 Only

S3 alone cannot provide global caching.

Correct answer:

**S3 + CloudFront**

---

### Trap 2 — Choosing Global Accelerator

Global Accelerator does not cache content.

---

### Trap 3 — Choosing ALB

ALB distributes traffic but does not provide CDN caching.

---

# 15. Memory Trick

Remember:

```
CloudFront = Global CDN
```

or

```
Users → Edge → Origin
```

Think:

```
Cache content closer to users
```

---

# 16. Final Architect-Level Summary

Amazon CloudFront is AWS’s **global Content Delivery Network**, designed to **cache and deliver content from edge locations worldwide**, dramatically reducing latency and improving performance.

Key architectural strengths include:

- global edge network
    
- caching static and dynamic content
    
- integration with AWS security services
    
- origin protection
    
- scalable content delivery
    

From an architect perspective, CloudFront is essential for **global web applications**, ensuring **fast, secure, and scalable content delivery** while reducing load on origin infrastructure.

---

If you want, I can also explain the **very important exam comparison next:**

**Route 53 vs CloudFront vs Global Accelerator**

This appears **extremely frequently in SAA-C03 questions.**