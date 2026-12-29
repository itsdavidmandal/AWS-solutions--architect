Below is a **clear, step-by-step, exam-oriented explanation of Route 53 Active-Passive Failover configuration**, strictly aligned with **official AWS behavior** and optimized for **SAA-C03**.

---

# 🔁 **Route 53 Active–Passive Failover Configuration**

## 🔑 What Active–Passive Means (Exam Definition)

**Active–Passive failover** means:

- **One primary (active) resource** handles all traffic
    
- **One secondary (passive) resource** receives traffic **only if the primary fails**
    

> Think: **“Use primary until it fails, then switch to backup.”**

---

## 🧱 Components Required (EXAM MUST-KNOW)

|Component|Required?|Purpose|
|---|---|---|
|**Route 53 Hosted Zone**|✅|DNS records|
|**Health Check**|✅|Detect failure|
|**Failover Routing Policy**|✅|Enable active–passive|
|**Primary Record**|✅|Active endpoint|
|**Secondary Record**|✅|Passive endpoint|

---

## 🛠️ Step-by-Step Configuration

### 1️⃣ Create Health Checks

- Health check monitors:
    
    - HTTP / HTTPS / TCP endpoint
        
- Checks every **30s (or 10s with fast checks)**
    
- Marks endpoint **Unhealthy** if it fails
    

📌 **Exam Tip:**  
Health checks are mandatory for failover routing.

---

### 2️⃣ Create Primary Record (Active)

- Routing Policy: **Failover**
    
- Failover Type: **Primary**
    
- Attach health check
    
- Target:
    
    - ALB
        
    - EC2
        
    - CloudFront
        
    - S3 website
        
    - Any public endpoint
        

---

### 3️⃣ Create Secondary Record (Passive)

- Routing Policy: **Failover**
    
- Failover Type: **Secondary**
    
- **No health check required** (optional)
    
- Used only when primary is unhealthy
    

---

### 4️⃣ DNS Resolution Behavior

|Primary Health|Traffic Goes To|
|---|---|
|Healthy|Primary endpoint|
|Unhealthy|Secondary endpoint|

---

## 🧠 **Important Exam Behavior**

- Failover is **DNS-based**
    
- TTL affects how fast users switch
    
- Not instant (depends on DNS caching)
    

---

## 🧪 **Common Exam Scenarios**

### Scenario 1

> _Primary application in us-east-1, backup in us-west-2_

✅ **Route 53 Failover Routing**

---

### Scenario 2

> _Automatic DNS failover when ALB fails_

✅ **Health check + Failover routing**

---

### Scenario 3

> _Disaster recovery with minimal configuration_

✅ **Active-Passive using Route 53**

---

## 🚨 **Critical Exam Traps**

❌ “Failover is instant”  
✔ DNS caching causes delay

❌ “Secondary must have health check”  
✔ Only **primary must be checked**

❌ “Route 53 load balances traffic in failover”  
✔ It switches, not balances

---

## 📊 **Active-Passive vs Active-Active**

|Feature|Active-Passive|Active-Active|
|---|---|---|
|Traffic flow|One at a time|Both serve traffic|
|Cost|Lower|Higher|
|Failover speed|DNS-dependent|Faster|
|Exam keywords|DR, backup|Load balancing|

---

## 🧠 **Memory Trick (EXAM GOLD)**

> **Failover routing + health check = Active-Passive DR**

---

## ✅ **Final One-Line Summary**

> **Route 53 Active-Passive failover uses health checks and failover routing to redirect DNS traffic from a primary endpoint to a secondary endpoint during failure.**

---

If you want next, I can:

- 🔥 Draw a **visual failover flow**
    
- 🧪 Create **SAA-C03 failover-based questions**
    
- 🔁 Compare **Route 53 failover vs ALB health checks vs Global Accelerator**
    

Just say 👍