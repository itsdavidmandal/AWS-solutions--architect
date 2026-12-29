# 🛡️ AWS WAF (Web Application Firewall)

## What is AWS WAF?

**AWS WAF** is a **web application firewall** that helps protect web applications from common web exploits and bots that could affect availability, compromise security, or consume excessive resources.

> Think: **“Layer 7 (HTTP/HTTPS) firewall for your web apps.”**

---

# 🔹 What AWS WAF Protects Against

WAF helps protect against:

- SQL Injection (SQLi)
    
- Cross-Site Scripting (XSS)
    
- Malicious bots
    
- IP reputation threats
    
- HTTP flood attacks (basic L7 DDoS mitigation)
    
- Custom malicious patterns
    

---

# 🔹 Where AWS WAF Can Be Attached (VERY IMPORTANT)

AWS WAF can be associated with:

|Service|Supported?|
|---|---|
|CloudFront|✅ Yes|
|Application Load Balancer (ALB)|✅ Yes|
|API Gateway|✅ Yes|
|AppSync|✅ Yes|
|Network Load Balancer|❌ No|
|EC2 directly|❌ No|

👉 **Exam Tip:** WAF works at Layer 7 (HTTP/HTTPS only).

---

# 🔹 Core Components

|Component|Purpose|
|---|---|
|**Web ACL**|Main container for rules|
|**Rule**|Defines what traffic to allow/block|
|**Rule Group**|Collection of rules|
|**Managed Rule Group**|AWS-managed threat protection rules|

---

# 🔹 How AWS WAF Works

```
Client → CloudFront / ALB / API Gateway → WAF → Application
```

Traffic is evaluated against rules:

- Allow
    
- Block
    
- Count
    

---

# 🔹 Types of Rules

- IP match rules
    
- Geo match rules
    
- String match rules
    
- Regex match rules
    
- Rate-based rules
    
- Managed rule groups (AWS & Marketplace)
    

---

# 🔹 Rate-Based Rules (Exam Important)

Used to:

- Block IPs making too many requests
    
- Prevent HTTP flood attacks
    

---

# 🔹 WAF vs AWS Shield (VERY IMPORTANT)

|Feature|AWS WAF|AWS Shield|
|---|---|---|
|Layer|L7 (HTTP/HTTPS)|L3/L4 (DDoS)|
|Protects against|SQLi, XSS|Network DDoS|
|Custom rules|✅ Yes|❌ No|
|Included free|❌|Shield Standard|

👉 WAF = Application layer protection  
👉 Shield = Network layer DDoS protection

---

# 🔹 WAF vs Security Groups

|Feature|WAF|Security Group|
|---|---|---|
|Layer|7|4|
|HTTP inspection|✅ Yes|❌ No|
|Block SQLi/XSS|✅ Yes|❌ No|
|Works on|CloudFront/ALB/API|EC2|

---

# 🧠 EXAM TRIGGERS & DECISION RULES

### Choose AWS WAF When Question Says:

- “Protect against SQL injection”
    
- “Block malicious IP addresses”
    
- “Prevent XSS attacks”
    
- “HTTP flood mitigation”
    
- “Geo-based blocking”
    
- “Application-layer filtering”
    

👉 **Answer: AWS WAF**

---

### Choose Shield When:

- “DDoS attack”
    
- “Network layer attack”
    
- “SYN flood”
    
- “Volumetric attack”
    

---

### Do NOT Choose WAF When:

- “Block port 22” → Security Group
    
- “Encrypt data” → KMS
    
- “Internal network firewall” → NACL / SG
    

---

# 🔥 Common Exam Scenarios

### Scenario 1

> Website vulnerable to SQL injection attacks.

✔ AWS WAF

---

### Scenario 2

> Protect API Gateway from malicious HTTP requests.

✔ AWS WAF

---

### Scenario 3

> Prevent massive DDoS network flood attack.

✔ AWS Shield

---

### Scenario 4

> Restrict SSH access to EC2.

❌ Not WAF → Security Group

---

# 🚨 Common Exam Traps

❌ Choosing Security Group for SQL injection  
✔ Only WAF can inspect HTTP payloads

❌ Using WAF for TCP-level filtering  
✔ WAF only works at HTTP/HTTPS layer

❌ Forgetting that WAF attaches to CloudFront/ALB

---

# 🔹 WAF + CloudFront (Common Pattern)

For global apps:

- CloudFront at edge
    
- WAF attached to CloudFront
    
- Protect before traffic reaches ALB
    

---

# 🧠 One-Line Memory Trick

> **HTTP attack → WAF  
> Network DDoS → Shield  
> Port filtering → Security Group**

---

# Final SAA-C03 Summary

- WAF = Layer 7 firewall
    
- Protects web apps from common exploits
    
- Attached to CloudFront, ALB, API Gateway
    
- Often tested alongside Shield
    
- Key topic in web security architecture questions
    

---

If you want next, I can:

- 🔄 Compare WAF vs Shield vs Firewall Manager
    
- 🧠 Create SAA-C03 security scenario questions
    
- 📊 Build a full AWS security services decision tree
    
- Explain AWS Network Firewall
    

Just tell me 👍