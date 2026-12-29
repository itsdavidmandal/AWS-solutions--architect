In Amazon API Gateway, **Usage Plans** are used to **control and manage how clients consume your APIs**.

Think of it like:  
👉 “Who can use my API, how much can they use, and how fast?”

---

# 🔷 What is an API Usage Plan?

A **Usage Plan** defines:

- **Who** can access your API (via API keys)
    
- **How much** they can use (quota)
    
- **How fast** they can send requests (throttling)
    

---

# 🔑 Core Components

## 1️⃣ API Keys

- Unique key assigned to a client/user
    
- Used to **track usage**
    

👉 Example:

- Free users → one API key
    
- Paid users → another API key
    

---

## 2️⃣ Throttling (Rate Limits)

Controls **request speed**

### Includes:

- **Rate limit** → requests per second
    
- **Burst limit** → temporary spike allowed
    

---

### 🔥 Example:

- Rate = 100 req/sec
    
- Burst = 200
    

👉 Client can spike to 200 briefly but averages at 100

---

## 3️⃣ Quotas

Controls **total usage over time**

### Includes:

- Requests per:
    
    - Day
        
    - Week
        
    - Month
        

---

### 🔥 Example:

- 10,000 requests/month  
    👉 After that → API calls are blocked 🚫
    

---

# 🧠 How it Works (Flow)

1. Client sends request with **API key**
    
2. API Gateway checks:
    
    - Is key valid?
        
    - Within rate limits?
        
    - Within quota?
        
3. If yes → request allowed
    
4. If no → **throttled or rejected**
    

---

# 🔥 Real-World Use Cases

### ✅ Freemium model

- Free tier → low quota + low rate
    
- Paid tier → higher limits
    

---

### ✅ Protect backend systems

- Prevent overload (DDoS-like spikes)
    

---

### ✅ Multi-tenant APIs

- Track usage per customer
    

---

# ⚠️ Important Exam Points

### ❗ Usage Plans require API keys

👉 No API key → no usage plan enforcement

---

### ❗ Not for authentication

- API keys ≠ security mechanism
    
- Use:
    
    - AWS IAM
        
    - Amazon Cognito
        

---

### ❗ Soft limits

- Throttling is **best effort**, not guaranteed hard enforcement
    

---

# ⚔️ Usage Plan vs Throttling vs Security

|Feature|Purpose|
|---|---|
|Usage Plan|Manage usage per client|
|Throttling|Control traffic rate|
|IAM/Cognito|Authentication & authorization|

---

# 🔥 Exam Traps

### ❌ “Secure API access”

👉 Don’t choose Usage Plan  
👉 Choose IAM / Cognito

---

### ❌ “Limit API usage per customer”

👉 ✅ Usage Plan

---

### ❌ “Prevent backend overload”

👉 ✅ Throttling (inside usage plan)

---

# 🧠 Quick Memory Trick

- **API Key** → Who
    
- **Throttle** → How fast
    
- **Quota** → How much
    

---

If you want, I can give you **real SAA scenario questions** where:

- Usage Plans vs WAF vs Cognito  
    get mixed up (very common confusion in exam).