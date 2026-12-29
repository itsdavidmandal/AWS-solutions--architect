In Amazon Web Services, **VPC Endpoints** let your resources access AWS services **privately (without internet, NAT Gateway, or IGW)**.

There are **2 types you must know for SAA-C03**:

---

# 🔷 1️⃣ Gateway Endpoint

### 💡 What it is:

A **gateway** that you attach to a **route table** in your VPC.

---

### 📦 Supports ONLY:

- Amazon S3
    
- Amazon DynamoDB
    

---

### ⚙️ How it works:

- You add a route like:
    

```
S3 → gateway endpoint
```

- Traffic stays inside AWS network
    

---

### ✅ Key features:

- **Free** (no hourly cost)
    
- Uses **route tables**
    
- No ENI (no private IP)
    

---

### 🧠 Use cases:

- Private access to S3 from EC2
    
- Avoid NAT Gateway cost 💸
    
- Secure data access (no internet)
    

---

### 🔥 Example:

EC2 in private subnet needs to access S3  
👉 Use **Gateway Endpoint**

---

### 💡 Exam keywords:

- “S3 or DynamoDB access”
    
- “cost-effective”
    
- “no internet access”
    

👉 Answer = **Gateway Endpoint**

---

# 🔷 2️⃣ Interface Endpoint (AWS PrivateLink)

### 💡 What it is:

Uses **Elastic Network Interfaces (ENIs)** with **private IPs** inside your subnet.

---

### 📦 Supports:

- MOST AWS services:
    
    - Amazon EC2 API
        
    - Amazon SNS
        
    - AWS Secrets Manager
        
    - and many more…
        

---

### ⚙️ How it works:

- Creates an **ENI in your subnet**
    
- Assigns a **private IP**
    
- Traffic goes through that ENI
    

---

### ✅ Key features:

- Works with **many AWS services**
    
- Supports **private DNS**
    
- More secure & granular control
    

---

### ❌ Downsides:

- **Costs money** (hourly + data processing)
    
- Slightly more complex
    

---

### 🧠 Use cases:

- Access AWS services privately (other than S3/DynamoDB)
    
- Private API communication
    
- SaaS integrations via PrivateLink
    

---

### 🔥 Example:

EC2 needs to access Secrets Manager privately  
👉 Use **Interface Endpoint**

---

### 💡 Exam keywords:

- “private access to AWS service”
    
- “not S3/DynamoDB”
    
- “PrivateLink”
    
- “ENI / private IP”
    

👉 Answer = **Interface Endpoint**

---

# ⚔️ Gateway vs Interface (VERY IMPORTANT)

|Feature|Gateway Endpoint|Interface Endpoint|
|---|---|---|
|Services|S3, DynamoDB only|Most AWS services|
|Cost|✅ Free|❌ Paid|
|Uses ENI|❌ No|✅ Yes|
|Uses Route Table|✅ Yes|❌ No|
|Private IP|❌ No|✅ Yes|
|Setup|Simple|Slightly complex|

---

# 🧠 How to Answer in Exam (FAST)

### 🔹 If service = S3 or DynamoDB

👉 ✅ Gateway Endpoint (default choice)

---

### 🔹 If ANY other service

👉 ✅ Interface Endpoint

---

### 🔹 If cost optimization mentioned

👉 ✅ Gateway Endpoint (because free)

---

# ⚠️ Common Exam Traps

### ❌ Choosing Interface for S3

- Wrong → use Gateway Endpoint
    

---

### ❌ Thinking Gateway works for all services

- Wrong → only S3 & DynamoDB
    

---

### ❌ Forgetting cost

- Interface endpoints cost money
    

---

# 🔥 Real Scenario

- Private EC2 → S3 → Gateway Endpoint
    
- Private EC2 → Secrets Manager → Interface Endpoint
    

---

If you want, I can give you **a full VPC architecture diagram** showing:

- NAT Gateway vs VPC Endpoint
    
- When to use which (very common exam confusion).