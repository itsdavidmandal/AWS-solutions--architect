
# 🌍 **Route 53 vs Global Accelerator vs CloudFront**

## 🔑 One-Line Core Idea

|Service|Core Purpose|
|---|---|
|**Route 53**|DNS-based routing|
|**Global Accelerator**|Network-level traffic acceleration|
|**CloudFront**|Content delivery & edge caching|

---

## 1️⃣ **Amazon Route 53**

### What it does

- **DNS service**
    
- Routes users to endpoints based on policies
    
- No caching of content
    
- Works **before** traffic reaches AWS infrastructure
    

### How it routes traffic

- DNS response determines **which endpoint the client connects to**
    
- Client IP changes per DNS lookup
    

### Exam Keywords

- _DNS_
    
- _Routing policy_
    
- _Failover_
    
- _Latency-based routing_
    
- _Health checks_
    

---

## 2️⃣ **AWS Global Accelerator**

### What it does

- **Improves performance of TCP/UDP traffic**
    
- Uses **AWS global edge network**
    
- Provides **two static anycast IP addresses**
    
- Traffic enters AWS at nearest edge location
    

### How it routes traffic

- Client connects to **same static IP**
    
- AWS routes traffic to optimal AWS endpoint
    

### Exam Keywords

- _Static IP_
    
- _TCP / UDP_
    
- _Global users_
    
- _Non-HTTP traffic_
    
- _Low latency & fast failover_
    

---

## 3️⃣ **Amazon CloudFront**

### What it does

- **CDN (Content Delivery Network)**
    
- Caches content at **edge locations**
    
- Optimized for **HTTP/HTTPS**
    

### How it routes traffic

- Delivers cached content from nearest edge
    
- Requests go to origin only if cache miss
    

### Exam Keywords

- _Static content_
    
- _Dynamic web acceleration_
    
- _Edge caching_
    
- _HTTP/HTTPS_
    
- _Reduce load on origin_
    

---

## 🧠 **Exam Decision Matrix (VERY IMPORTANT)**

|Question Mentions…|Correct Service|
|---|---|
|DNS routing|Route 53|
|Health-based failover|Route 53|
|Static IP required|Global Accelerator|
|TCP/UDP traffic|Global Accelerator|
|Gaming / VoIP|Global Accelerator|
|HTTP content caching|CloudFront|
|Static website acceleration|CloudFront|
|Reduce origin load|CloudFront|
|API acceleration|CloudFront or GA (depends)|

---

## 🔥 **Most Common Exam Scenarios**

### Scenario 1

> _Users worldwide experience high latency accessing a static website_

✅ **CloudFront**

---

### Scenario 2

> _Need DNS-level failover between regions_

✅ **Route 53**

---

### Scenario 3

> _Global application needs fixed IP addresses and fast failover_

✅ **Global Accelerator**

---

### Scenario 4

> _Gaming application using UDP_

✅ **Global Accelerator**

---

### Scenario 5

> _Blue/green deployment with traffic split_

✅ **Route 53 (Weighted Routing)**

---

## 🚨 **Critical Exam Traps**

❌ “Use Route 53 for caching content”  
✔ Route 53 does **NOT** cache content

---

❌ “Use CloudFront for TCP/UDP traffic”  
✔ CloudFront is **HTTP/HTTPS only**

---

❌ “Use Global Accelerator for DNS routing”  
✔ Global Accelerator is **not DNS**

---

## 📊 **Side-by-Side Comparison Table**

|Feature|Route 53|Global Accelerator|CloudFront|
|---|---|---|---|
|Layer|DNS|Network (L4)|Application (L7)|
|Protocols|DNS|TCP / UDP|HTTP / HTTPS|
|Caching|❌ No|❌ No|✅ Yes|
|Static IP|❌ No|✅ Yes|❌ No|
|Health checks|✅ Yes|✅ Yes|Origin based|
|Use case|Routing|Acceleration|Content delivery|

---

## 🧠 **Memory Trick (EXAM GOLD)**

> **DNS → Route 53  
> Static IP & TCP → Global Accelerator  
> HTTP + Cache → CloudFront**

---

## ✅ **Final Exam Summary**

|If the exam asks…|Pick|
|---|---|
|Where should traffic go?|Route 53|
|How to get there fastest (TCP/UDP)?|Global Accelerator|
|Serve content faster at the edge?|CloudFront|

---

If you want next, I can:

- 🔥 Create **10 brutal SAA-C03 exam questions** only from these 3
    
- 🧠 Draw a **decision flowchart**
    
- 📌 Explain **CloudFront vs ALB vs API Gateway**
    

Just tell me 👍