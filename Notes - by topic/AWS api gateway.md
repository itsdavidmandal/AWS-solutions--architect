
# 🌐 **Amazon API Gateway**

**Amazon API Gateway** is a **fully managed service** that allows you to **create, deploy, secure, and monitor APIs** at any scale. It acts as a **“front door”** for applications to access backend services like Lambda, EC2, or any web application.

> Think: **“API Gateway exposes your backend services via HTTP/HTTPS, WebSocket, or REST APIs with security, throttling, and monitoring built-in.”**

---

## 🔹 Key Features

- **Supports Multiple API Types**:
    
    - **REST APIs** → Standard web APIs
        
    - **HTTP APIs** → Low-latency, cost-effective APIs
        
    - **WebSocket APIs** → Real-time two-way communication
        
- **Serverless** → No infrastructure management
    
- **Security**:
    
    - IAM roles & policies
        
    - Lambda authorizers / Cognito user pools
        
    - API keys & usage plans
        
    - TLS encryption
        
- **Throttling & Quotas** → Protect backend from traffic spikes
    
- **Monitoring & Logging** → CloudWatch metrics & logs
    
- **Caching** → Reduce backend load
    

---

## 🔹 Components

|Component|Role|
|---|---|
|**API**|Collection of resources and methods exposed to clients|
|**Resource**|Path like `/users` or `/orders`|
|**Method**|HTTP method (GET, POST, PUT, DELETE)|
|**Integration**|Backend service: Lambda, HTTP endpoint, VPC link, or Mock|
|**Stage**|Deployment environment (dev, test, prod)|
|**Usage Plan**|Throttling, quotas, API key management|

---

## 🔹 Use Cases

- Expose **Lambda functions as REST APIs**
    
- Secure access to **EC2, ECS, or on-prem apps**
    
- **Real-time chat apps** → WebSocket APIs
    
- **Serverless microservices architecture**
    
- **Rate-limiting and API monetization**
    

---

## 🔹 Security & Best Practices

- Use **IAM, Cognito, or Lambda authorizers** for access control
    
- Enable **TLS** for HTTPS traffic
    
- Enable **CloudWatch logging and metrics** for monitoring
    
- Apply **throttling and quotas** to protect backends
    

---

## 🔹 Exam Focus / Probable Question Scenarios

- **Scenario 1:** “Expose Lambda as a REST API with authentication” → **API Gateway + Lambda**
    
- **Scenario 2:** “Low-latency, cost-efficient HTTP API” → **HTTP API**
    
- **Scenario 3:** “Real-time messaging between client & server” → **WebSocket API**
    
- **Scenario 4:** “Need throttling and rate limits on API calls” → **API Gateway usage plans**
    
- **Scenario 5:** “API backed by VPC resources” → **API Gateway + VPC Link**
    
- **Scenario 6:** “Monitor API calls and debug errors” → **CloudWatch metrics and logs**
    

---

## 🔹 One-Line Summary

> **Amazon API Gateway is a fully managed service that exposes backend services via REST, HTTP, or WebSocket APIs with built-in security, throttling, and monitoring.**

---

If you want, I can next **create a combined cheat sheet of API Gateway vs ALB vs CloudFront**, showing **when to use which service**—super handy for SAA-C03 exams.

Do you want me to make that?