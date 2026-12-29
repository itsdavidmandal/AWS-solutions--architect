# Amazon API Gateway — AWS SAA-C03 Detailed Study Notes

---

# 1. What the Service Is

**Amazon API Gateway** is a **fully managed service that allows developers to create, publish, secure, monitor, and manage APIs at any scale**.

It acts as a **front door for applications** to expose backend services such as:

- AWS Lambda functions
    
- EC2 applications
    
- containers (ECS / EKS)
    
- HTTP services
    
- AWS Step Functions
    
- microservices
    

API Gateway handles many operational concerns automatically:

- authentication
    
- request routing
    
- rate limiting
    
- monitoring
    
- scaling
    
- caching
    

Example:

```text
User → API Gateway → Lambda → DynamoDB
```

It is commonly used in **serverless architectures**.

---

# 2. The Problem the Service Solves

Modern applications expose functionality through APIs.

Without an API management service, developers must build:

- request routing
    
- authentication
    
- rate limiting
    
- API monitoring
    
- security controls
    
- scaling infrastructure
    

This leads to multiple challenges.

---

### Infrastructure Management

Developers must deploy:

- load balancers
    
- API servers
    
- authentication systems
    
- scaling mechanisms
    

---

### Security Risks

APIs must be protected against:

- unauthorized access
    
- DDoS attacks
    
- abuse and throttling
    

---

### Scalability Issues

Handling large API traffic requires:

- load balancing
    
- distributed infrastructure
    
- traffic management
    

---

### Monitoring and Logging

Teams need visibility into:

- API usage
    
- error rates
    
- latency
    
- request patterns
    

---

Amazon API Gateway solves these problems by providing a **fully managed API layer that handles routing, security, and scaling automatically**.

---

# 3. Core Concepts and Components

---

# APIs

API Gateway allows creating APIs that expose backend services.

There are **three main API types**:

|API Type|Description|
|---|---|
|REST API|Full-featured API management|
|HTTP API|Lightweight, lower cost|
|WebSocket API|Real-time bidirectional communication|

---

# Resources

Resources represent **API paths**.

Example API:

```text
/users
/orders
/products
```

Each resource corresponds to a path in the API.

---

# Methods

Methods define **operations on resources**.

Examples:

|Method|Purpose|
|---|---|
|GET|retrieve data|
|POST|create data|
|PUT|update data|
|DELETE|remove data|

Example:

```text
GET /users
POST /orders
```

---

# Integration Types

API Gateway connects to backend services using integrations.

Common integrations:

|Integration|Backend|
|---|---|
|Lambda integration|AWS Lambda|
|HTTP integration|external services|
|AWS service integration|DynamoDB, S3, etc.|
|VPC link|private services|

---

# Stages

Stages represent **deployment environments**.

Examples:

```text
dev
test
prod
```

Each stage can have different configurations.

---

# API Endpoints

API Gateway provides different endpoint types.

|Endpoint Type|Use Case|
|---|---|
|Edge-optimized|global APIs using CloudFront|
|Regional|API used within a region|
|Private|APIs inside a VPC|

---

# 4. How the Service Works (Architecture Explanation)

---

### API Gateway Request Flow

```text
Client
   │
   ▼
API Gateway
   │
   ▼
Authorization / Throttling
   │
   ▼
Backend Integration
   │
   ├─ Lambda
   ├─ EC2
   ├─ ECS
   └─ AWS Service
   │
   ▼
Response Returned to Client
```

---

### Example Serverless Architecture

```text
User
 │
 ▼
API Gateway
 │
 ▼
Lambda Function
 │
 ▼
DynamoDB
```

API Gateway handles the entire API layer.

---

### WebSocket Architecture

```text
Client
 │
 ▼
WebSocket API Gateway
 │
 ▼
Lambda / Backend Service
 │
 ▼
Real-time Response
```

Used for chat apps and live dashboards.

---

# 5. Key Features and Capabilities

---

# Fully Managed API Hosting

No infrastructure management required.

API Gateway automatically handles:

- scaling
    
- availability
    
- routing
    

---

# Built-in Security

Supports multiple authentication methods:

- IAM authentication
    
- Cognito user pools
    
- Lambda authorizers
    
- API keys
    

---

# Rate Limiting and Throttling

Prevents API abuse.

Example:

```text
1000 requests per second
```

---

# API Caching

API responses can be cached to reduce backend load.

---

# Monitoring and Logging

Integrates with:

- CloudWatch
    
- X-Ray
    

Provides insights into API performance.

---

# Request and Response Transformation

API Gateway can transform requests and responses using **mapping templates**.

---

# 6. Real Architecture Examples

---

# Example 1 — Serverless API Backend

```text
Users
 │
 ▼
API Gateway
 │
 ▼
Lambda Functions
 │
 ▼
DynamoDB
```

Used for modern serverless applications.

---

# Example 2 — Microservices Architecture

```text
Clients
 │
 ▼
API Gateway
 │
 ├─ Service A (ECS)
 ├─ Service B (Lambda)
 └─ Service C (EC2)
```

API Gateway acts as a unified API entry point.

---

# Example 3 — Secure Internal API

```text
Application
 │
 ▼
Private API Gateway
 │
 ▼
VPC Services
```

Used for internal enterprise systems.

---

# 7. Service Comparisons

---

# API Gateway vs Application Load Balancer

|Feature|API Gateway|ALB|
|---|---|---|
|API management|Yes|No|
|Lambda integration|Yes|Yes|
|API throttling|Yes|No|
|Authentication|Yes|Limited|

---

# API Gateway vs AWS AppSync

|Feature|API Gateway|AppSync|
|---|---|---|
|API type|REST / HTTP|GraphQL|
|Use case|general APIs|GraphQL APIs|

---

# API Gateway vs AWS Lambda URLs

|Feature|API Gateway|Lambda URL|
|---|---|---|
|API management|Yes|No|
|Authentication|Yes|Limited|
|Monitoring|Yes|Limited|

---

# 8. Security Model

---

# IAM Authentication

Clients can authenticate using IAM credentials.

---

# Amazon Cognito Integration

Used for user authentication.

Example:

```text
Mobile App → Cognito → API Gateway
```

---

# Lambda Authorizers

Custom authentication logic can be implemented.

---

# API Keys

API keys help track and control usage.

---

# AWS WAF Integration

Protects APIs against:

- SQL injection
    
- DDoS attacks
    
- malicious traffic
    

---

# 9. Scaling and Performance Characteristics

---

# Automatic Scaling

API Gateway automatically scales to handle **millions of requests**.

---

# Global Performance

Edge-optimized APIs use **CloudFront for global distribution**.

---

# High Availability

Runs across multiple **Availability Zones**.

---

# Low Latency

Regional endpoints provide fast responses within regions.

---

# 10. When to Use the Service

Use API Gateway when:

- building serverless APIs
    
- exposing microservices through APIs
    
- securing backend services
    
- managing API traffic
    

Examples:

- mobile app backends
    
- SaaS APIs
    
- IoT APIs
    

---

# 11. When NOT to Use the Service

Do not use API Gateway when:

|Scenario|Better Service|
|---|---|
|simple load balancing|ALB|
|static content delivery|CloudFront|
|GraphQL APIs|AppSync|

---

# 12. Exam Triggers (Important for AWS SAA)

Key phrases indicating **API Gateway**:

- "create and manage APIs"
    
- "serverless API backend"
    
- "secure API endpoints"
    
- "throttling and rate limiting"
    
- "expose Lambda as REST API"
    

---

# 13. Common Exam Scenarios

---

### Scenario 1

A serverless application needs to **expose Lambda functions as REST APIs**.

Correct answer:

**API Gateway**

---

### Scenario 2

A mobile application requires a **secure API backend with authentication and throttling**.

Correct answer:

**API Gateway**

---

### Scenario 3

A microservices architecture needs **a unified API entry point**.

Correct answer:

**API Gateway**

---

# 14. Common Exam Traps

---

### Trap 1 — Choosing ALB

ALB provides load balancing but lacks API management features.

---

### Trap 2 — Choosing CloudFront

CloudFront delivers content but does not manage APIs.

---

### Trap 3 — Choosing Lambda URLs

Lambda URLs expose functions but lack full API management.

---

# 15. Memory Trick

Think:

```text
API Gateway = Front Door for APIs
```

or

```text
Client → API Gateway → Backend
```

---

# 16. Final Architect-Level Summary

Amazon API Gateway is a **fully managed API management service** that enables developers to **create, publish, secure, and monitor APIs at any scale**.

It acts as a centralized **entry point for backend services**, providing features such as:

- authentication
    
- traffic management
    
- throttling
    
- monitoring
    
- caching
    

From a cloud architect perspective, API Gateway is the **primary service for building scalable serverless APIs and microservice architectures**, making it a fundamental component of modern AWS application architectures.