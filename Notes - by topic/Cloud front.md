
# 🌐 **Amazon CloudFront**

**Amazon CloudFront** is a **fully managed Content Delivery Network (CDN)** that securely delivers **static, dynamic, streaming, and interactive content** to users globally with **low latency and high transfer speeds**.

> Think: **“Global cache + edge network to deliver content faster”**.

---

## 🔹 Key Features

- **Global Edge Locations** → content is cached close to users
    
- **Supports HTTP/HTTPS** → secure content delivery
    
- **Dynamic & Static Content** → websites, APIs, videos, apps
    
- **Integration with AWS Services** → S3, EC2, Lambda@Edge, API Gateway, Media Services
    
- **Security Features**:
    
    - AWS Shield (DDoS protection)
        
    - AWS WAF (firewall rules)
        
    - HTTPS/TLS
        
    - Signed URLs & signed cookies
        
- **Caching & Performance**:
    
    - TTL (Time-to-Live) based caching
        
    - Origin failover
        
    - Compression (gzip/brotli)
        

---

# 🌐 **CloudFront Distribution**

A **CloudFront Distribution** is the **configuration that tells CloudFront where your content lives** (origin) and **how it should be delivered** to end users.

---

## 🔹 Types of Distributions

|Distribution Type|Use Case|
|---|---|
|**Web Distribution**|Websites, APIs, dynamic & static content over HTTP/HTTPS|
|**RTMP Distribution**|Streaming media using Adobe Flash (deprecated; legacy use)|

> Web Distribution is the one mostly used today.

---

## 🔹 Components of a Distribution

|Component|Role|
|---|---|
|**Origin**|Source of content (S3 bucket, EC2, ELB, API Gateway, custom origin)|
|**Cache Behavior**|Rules for path patterns, TTL, viewer protocol, allowed methods|
|**Edge Locations**|Global points of presence where content is cached|
|**Viewer Certificate**|HTTPS / TLS configuration for secure delivery|
|**Logging & Metrics**|CloudWatch, access logs, real-time metrics|

---

## 🔹 Key Concepts

- **Origin** → where CloudFront fetches original content
    
- **Edge Cache** → caches content for faster access
    
- **TTL** → time content remains cached at edge
    
- **Invalidation** → removes cached content before TTL expires
    
- **Lambda@Edge** → run code at edge locations for request/response modification
    

---

## 🔹 Use Cases

- Website content acceleration (HTML, CSS, JS, images)
    
- API acceleration and security
    
- Video streaming (VOD, live streaming)
    
- Software & game downloads
    
- DDoS protection + global availability
    

---

## 🔹 Security

- Encrypted traffic: HTTPS/TLS
    
- Signed URLs / Signed cookies → restrict access to private content
    
- Integration with **AWS WAF** → block malicious requests
    
- AWS Shield Standard → automatic DDoS protection
    

---

## 🔹 Exam Focus / Probable Question Scenarios

- **Scenario 1:** “Need global caching for a website to reduce latency” → **CloudFront**
    
- **Scenario 2:** “Protect S3 bucket content and serve it over HTTPS” → **CloudFront distribution in front of S3 with signed URLs**
    
- **Scenario 3:** “Run Lambda code to modify HTTP requests/responses at edge” → **Lambda@Edge with CloudFront**
    
- **Scenario 4:** “Need TTL-based caching and content invalidation” → **CloudFront distribution**
    
- **Scenario 5:** “Need DDoS protection for public-facing web content” → **CloudFront + AWS Shield + WAF**
    
- **Scenario 6:** “Serve API faster globally” → **CloudFront in front of API Gateway or ALB**
    

---

## 🔹 One-Line Summary

> **Amazon CloudFront is a global content delivery network that caches content at edge locations, and a CloudFront distribution defines the origins, caching rules, and security settings for content delivery.**

---

If you want, I can next **make a full “AWS CDN & Load Balancer Cheat Sheet”** including **CloudFront, ALB, NLB, CLB, Gateway LB** with **use cases and exam triggers**—very handy for SAA-C03.

Do you want me to do that?