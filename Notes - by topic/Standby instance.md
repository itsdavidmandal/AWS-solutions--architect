# Standby Instance (AWS)

## What is a Standby Instance?

A **standby instance** is a **passive resource that remains idle or lightly used** and **takes over only when the primary instance fails**.

It is mainly used to achieve **high availability (HA)** and **fault tolerance**.

---

## Where “Standby Instance” Appears in AWS

AWS does **not** have a service literally named _“Standby Instance”_.  
The term is used **conceptually** in multiple AWS services.

### Common Places You’ll See It:

1. **RDS Multi-AZ**
    
2. **Auto Scaling Groups**
    
3. **Disaster Recovery architectures**
    
4. **Active-Passive setups**
    

---

## 1️⃣ Standby Instance in **RDS Multi-AZ** (VERY IMPORTANT)

### How it works

- AWS creates:
    
    - **Primary DB instance**
        
    - **Standby DB instance (in another AZ)**
        
- Standby:
    
    - **Not accessible**
        
    - **No read traffic**
        
    - **Automatically promoted on failure**
        

```
Primary DB (AZ-1)  --->  Standby DB (AZ-2)
        |                  |
     Writes             Sync Replication
```

### Key Facts (Exam Gold)

- Standby is **passive**
    
- Synchronous replication
    
- Automatic failover
    
- Same instance size as primary
    
- Used for **availability**, not scaling
    

---

### 🧠 Exam Trigger → RDS Standby

If the question says:

- _“Automatic failover”_
    
- _“High availability”_
    
- _“No read traffic from secondary”_
    

👉 **Answer: RDS Multi-AZ (Standby Instance)**

---

## 2️⃣ Standby Instance in **Auto Scaling Groups**

### Concept

- Instance exists but:
    
    - Not serving traffic
        
    - Not terminated during scale-in
        
- Used for **fast recovery**
    

### Use Case

- Keep a pre-warmed EC2 ready
    
- Quickly attach to Load Balancer on failure
    

---

## 3️⃣ Standby in **Disaster Recovery Models**

### Active-Passive DR

- Active: serving traffic
    
- Passive (Standby): idle, waiting
    

|DR Type|Standby Behavior|
|---|---|
|Backup & Restore|No standby|
|Pilot Light|Minimal standby|
|Warm Standby|Fully running standby|
|Multi-Site|No standby (active-active)|

---

## 4️⃣ Standby vs Read Replica (COMMON CONFUSION)

|Feature|Standby Instance|Read Replica|
|---|---|---|
|Purpose|Availability|Scaling|
|Accepts reads|❌ No|✅ Yes|
|Failover|Automatic|Manual|
|Replication|Synchronous|Asynchronous|
|Exam Keyword|HA|Performance|

---

## 🚨 Common Exam Traps

❌ _“Standby instance can be used for reads”_  
✔ Only **Read Replicas** can serve reads

❌ _“Standby improves performance”_  
✔ It improves **availability**, not performance

❌ _“Standby exists in same AZ”_  
✔ Always **different AZ**

---

## 🔥 HOW IT IS ASKED IN EXAMS

### ✅ Question:

> “Which setup provides automatic failover with no impact to application code?”

➡️ **RDS Multi-AZ (Standby Instance)**

---

### ✅ Question:

> “A passive resource that becomes active during failure”

➡️ **Standby Instance (Active-Passive)**

---

### ❌ Question:

> “Need to scale read traffic”

➡️ **Read Replica (NOT Standby)**

---

## One-Line Memory Rule 🧠

> **Standby = HA | Read Replica = Scaling**

---

## Final Summary

- Standby instance is **passive**
    
- Used for **high availability**
    
- Automatically promoted on failure
    
- Most commonly tested in **RDS Multi-AZ**
    

---

If you want next, I can:

- 🔁 Compare **Standby vs Read Replica vs Multi-Master**
    
- 🧠 Create **SAA-C03 MCQs**
    
- 📊 Draw **DR architecture diagrams**
    
- 🧪 Explain **RTO/RPO with standby**
    

