
[AWS api gateway](../Notes%20-%20by%20topic/AWS%20api%20gateway.md)

Here are **20 AWS SAA-C03 level questions on Amazon API Gateway**.  
They include **architecture, security, integrations, caching, throttling, and best practices**, similar to the exam style.

---

# Amazon API Gateway – SAA-C03 Practice Questions

---

### 1. What is the primary purpose of Amazon API Gateway?

A) To host static websites  
B) To create, publish, maintain, monitor, and secure APIs at any scale  
C) To manage EC2 networking  
D) To run container workloads

✅ **Correct Answer:** B  
**Explanation:** API Gateway is a fully managed service that allows developers to create, publish, maintain, monitor, and secure APIs.

---

### 2. Which API Gateway endpoint type is optimized for APIs accessed from within a VPC using AWS PrivateLink?

A) Edge-optimized API  
B) Regional API  
C) Private API  
D) Public API

✅ **Correct Answer:** C

---

### 3. Which API Gateway endpoint type uses CloudFront automatically to improve global performance?

A) Private  
B) Regional  
C) Edge-Optimized  
D) Internal

✅ **Correct Answer:** C

---

### 4. A company wants to protect its API from excessive requests by limiting the number of requests a user can send per second. Which API Gateway feature should be used?

A) Request Validation  
B) Throttling  
C) Usage Plans  
D) Caching

✅ **Correct Answer:** B  
**Explanation:** Throttling controls request rate and burst limits to prevent abuse.

---

### 5. Which API Gateway feature allows you to associate API keys with specific request limits?

A) Stage Variables  
B) Usage Plans  
C) Lambda Authorizers  
D) Resource Policies

✅ **Correct Answer:** B

---

### 6. Which integration type allows API Gateway to invoke AWS services directly without using Lambda?

A) AWS Integration  
B) Lambda Proxy Integration  
C) HTTP Integration  
D) Mock Integration

✅ **Correct Answer:** A

---

### 7. A company wants API Gateway to forward the entire request to Lambda with minimal transformation. Which integration should be used?

A) Lambda Proxy Integration  
B) Lambda Custom Integration  
C) HTTP Integration  
D) AWS Service Integration

✅ **Correct Answer:** A

---

### 8. Which API Gateway feature improves performance by storing responses temporarily?

A) Request Validation  
B) Throttling  
C) API Caching  
D) Stage Variables

✅ **Correct Answer:** C

---

### 9. Where is API Gateway caching configured?

A) API Level  
B) Stage Level  
C) Resource Level  
D) Integration Level

✅ **Correct Answer:** B

---

### 10. Which authentication method allows API Gateway to use IAM policies to authorize requests?

A) Lambda Authorizer  
B) IAM Authorization  
C) Cognito User Pools  
D) Resource Policies

✅ **Correct Answer:** B

---

### 11. Which service can be integrated with API Gateway to provide user authentication using tokens?

A) Amazon Cognito  
B) AWS Shield  
C) AWS WAF  
D) AWS Directory Service

✅ **Correct Answer:** A

---

### 12. Which API Gateway feature allows defining request and response transformations?

A) Mapping Templates  
B) Stage Variables  
C) Integration Responses  
D) Method Responses

✅ **Correct Answer:** A

---

### 13. A company wants to allow only specific IP addresses to access its API. Which feature should be used?

A) API Keys  
B) Resource Policies  
C) Usage Plans  
D) Stage Variables

✅ **Correct Answer:** B

---

### 14. Which feature allows different backend endpoints for different environments such as dev, test, and production?

A) Stage Variables  
B) Usage Plans  
C) Request Validation  
D) Throttling

✅ **Correct Answer:** A

---

### 15. A company wants to create a simple API response without invoking any backend service. Which integration type should be used?

A) AWS Integration  
B) HTTP Integration  
C) Mock Integration  
D) Lambda Proxy Integration

✅ **Correct Answer:** C

---

### 16. Which AWS service is commonly used with API Gateway to build serverless REST APIs?

A) Amazon EC2  
B) AWS Lambda  
C) Amazon ECS  
D) Amazon EMR

✅ **Correct Answer:** B

---

### 17. Which AWS service provides distributed protection against DDoS attacks for APIs exposed through API Gateway?

A) AWS WAF  
B) AWS Shield  
C) AWS Firewall Manager  
D) AWS GuardDuty

✅ **Correct Answer:** B

---

### 18. A company wants to monitor API Gateway metrics such as latency and request count. Which service provides this capability?

A) AWS CloudTrail  
B) Amazon CloudWatch  
C) AWS Config  
D) AWS Trusted Advisor

✅ **Correct Answer:** B

---

### 19. Which API Gateway deployment concept allows different versions of an API to run simultaneously?

A) Stages  
B) Deployments  
C) Versions  
D) Resources

✅ **Correct Answer:** A

---

### 20. A company wants to log all API requests for auditing purposes. Which AWS service should be used with API Gateway?

A) AWS CloudTrail  
B) Amazon CloudWatch Logs  
C) AWS Config  
D) AWS Audit Manager

✅ **Correct Answer:** B

---

✅ These questions cover key **SAA-C03 exam areas for API Gateway**, including:

- API types & endpoints
    
- Security (IAM, Cognito, resource policies)
    
- Throttling & usage plans
    
- Integrations (Lambda, AWS services, HTTP)
    
- Caching
    
- Monitoring & logging
    
- Deployment stages
    

---

If you'd like, I can also give you:

- **20 harder scenario-based API Gateway questions (real SAA-C03 difficulty)**
    
- **A visual architecture cheat sheet for API Gateway**
    
- **The 10 most common API Gateway exam traps** (very useful for SAA-C03).