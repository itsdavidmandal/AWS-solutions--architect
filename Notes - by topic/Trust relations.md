Let’s break **trust relationships in AWS (Active Directory context)** in a simple, exam-focused way 👇

---

# 🔐 What is a Trust Relationship?

A **trust relationship** is a connection between **two Active Directory domains** that allows users in one domain to access resources in another.

👉 Think:

> “I trust your users, so they can access my resources.”

---

# 🧠 In AWS — Where does this apply?

Trust relationships are supported ONLY in:

✅ **AWS Directory Service for Microsoft Active Directory (AWS Managed Microsoft AD)**

---

# 🔄 Types of Trust Relationships

## 1. One-Way Trust

- Domain A trusts Domain B
    
- Users in B can access resources in A
    
- But NOT vice versa
    

👉 Example:

- AWS AD trusts on-prem AD
    
- On-prem users can log into AWS resources
    

---

## 2. Two-Way Trust

- Both domains trust each other
    
- Users in both domains can access each other’s resources
    

👉 Used in:

- Hybrid enterprise setups
    

---

# 🏗️ Common AWS Use Case (VERY IMPORTANT)

### Hybrid Architecture

- Company has:
    
    - On-prem **Active Directory**
        
    - AWS cloud workloads
        

### Setup:

- Create **AWS Managed Microsoft AD**
    
- Establish **trust with on-prem AD**
    

### Result:

- On-prem users can:
    
    - Log into AWS EC2 (Windows)
        
    - Access AWS apps (like SharePoint)
        

---

# ❌ What DOES NOT support trust?

|Service|Trust Support|Why|
|---|---|---|
|**Active Directory Connector**|❌ No|Just a proxy|
|**Simple AD**|❌ No|Lightweight (Samba-based)|
|**Amazon Cognito**|❌ No|Not AD-based|

---

# 🔥 Exam Keywords (SUPER IMPORTANT)

If you see:

- “**Trust relationship**”
    
- “**Hybrid AD (on-prem + AWS)**”
    
- “**Users from on-prem access AWS resources**”
    

👉 Answer = **AWS Managed Microsoft AD**

---

# 🧩 Real-Life Analogy

- Trust = “Cross-company employee access”
    
- Example:
    
    - Your company trusts a partner company
        
    - Their employees can enter your office (limited access)
        

---

# ⚠️ Common Trap

👉 Students often pick:

- **AD Connector** ❌  
    Because it “connects” to on-prem AD
    

BUT:

- It does NOT create trust
    
- It only forwards authentication
    

---

# 🚀 One-Line Memory Trick

> **Trust = Full AD → Managed Microsoft AD**

---

If you want, I can give you a **diagram-style explanation (with flow)** — that makes this topic stick instantly.