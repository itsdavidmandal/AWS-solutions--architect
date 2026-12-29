In Amazon Web Services, **Savings Plans** are a pricing model to **reduce compute costs** in exchange for a **commitment** (1 or 3 years).

You commit to:  
👉 “I will spend $X/hour on compute”

AWS then gives you **discounted rates automatically**.

---

# 🔷 Types of Savings Plans (SAA-C03 Focus)

There are **2 main types** you MUST know:

---

# 1️⃣ Compute Savings Plan (MOST FLEXIBLE)

### 💡 What it covers:

- Amazon EC2 (any instance type, any region)
    
- AWS Lambda
    
- AWS Fargate
    

---

### ✅ Flexibility:

- Change **instance family** (t2 → m5 → c6g)
    
- Change **region**
    
- Change **OS** (Linux ↔ Windows)
    
- Move between EC2, Lambda, Fargate
    

---

### 📉 Discount:

- Up to ~66%
    

---

### 🧠 Use cases:

- Dynamic workloads
    
- Microservices / containers
    
- Startups scaling infra
    
- When you’re unsure about future architecture
    

---

### 🔥 Example:

Today:

- EC2 t3 in us-east-1
    

Tomorrow:

- Move to Fargate in ap-south-1
    

👉 Still covered by Compute Savings Plan

---

### 💡 Exam keywords:

- “flexibility”
    
- “multiple services”
    
- “changing workloads”
    
- “unknown future usage”
    

👉 Answer = **Compute Savings Plan**

---

# 2️⃣ EC2 Instance Savings Plan (LESS FLEXIBLE, MORE DISCOUNT)

### 💡 What it covers:

- Only Amazon EC2
    

---

### ⚠️ Restrictions:

You are locked into:

- **Instance family** (e.g., m5 only)
    
- **Region**
    

But you CAN change:

- Instance size (m5.large → m5.xlarge)
    
- OS (Linux ↔ Windows)
    

---

### 📉 Discount:

- Up to ~72% (higher than Compute SP)
    

---

### 🧠 Use cases:

- Stable, predictable workloads
    
- Long-running EC2 apps
    
- Databases / backend servers
    

---

### 🔥 Example:

- Always running m5 instances in ap-south-1  
    👉 Use EC2 Instance Savings Plan
    

---

### 💡 Exam keywords:

- “predictable workload”
    
- “steady usage”
    
- “EC2 only”
    
- “maximize savings”
    

👉 Answer = **EC2 Instance Savings Plan**

---

# ⚔️ Key Differences (VERY IMPORTANT)

|Feature|Compute Savings Plan|EC2 Instance Savings Plan|
|---|---|---|
|Flexibility|🔥 High|❌ Low|
|Services|EC2 + Lambda + Fargate|EC2 only|
|Region change|✅ Yes|❌ No|
|Instance family change|✅ Yes|❌ No|
|Discount|~66%|~72%|
|Best for|Changing workloads|Stable workloads|

---

# 🧠 How to Choose in Exam (FAST METHOD)

### 🔹 If question says:

- “flexibility”
    
- “multi-service”
    
- “future uncertain”
    

👉 ✅ **Compute Savings Plan**

---

### 🔹 If question says:

- “steady EC2 usage”
    
- “specific instance family”
    
- “maximize cost savings”
    

👉 ✅ **EC2 Instance Savings Plan**

---

# ⚠️ Common Confusion (VERY IMPORTANT)

### Savings Plans vs Reserved Instances

- Savings Plans → simpler, flexible pricing model
    
- Reserved Instances → older, more complex
    

👉 In exam:

- Prefer **Savings Plans** unless RI is explicitly better
    

---

# 🔥 Real Scenario

- Startup app scaling rapidly → Compute SP
    
- Banking system running same EC2 24/7 → EC2 Instance SP
    

---

If you want, I can give you **confusing SAA questions** where:

- Savings Plans vs Reserved Instances
    
- Compute SP vs EC2 SP  
    are intentionally mixed to trick you.