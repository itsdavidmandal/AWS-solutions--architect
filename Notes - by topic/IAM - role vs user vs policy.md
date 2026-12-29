# 🔐 When to Use IAM User vs IAM Role vs IAM Policy

This is one of the **most tested IAM topics in SAA-C03**.

---

# 1️⃣ IAM User

## What is it?

An **IAM User** is an identity created inside AWS for a specific person or application.

It has:

- Username + password (console access)
    
- Access keys (programmatic access)
    

---

## When to Use IAM User

According to AWS best practices:

✅ Use IAM users when:

- You need long-term credentials
    
- A specific person needs direct AWS access
    
- The account is small and not integrated with an external IdP
    

---

## When NOT to Use IAM User (Exam Trap)

❌ For employees in large organizations  
❌ When federation is available  
❌ For EC2 / Lambda / services  
❌ For temporary access

👉 AWS recommends **federation or roles instead of IAM users**

---

## Exam Trigger

If the question says:

- “Developer needs console access”
    
- “Small startup, no directory service”
    

👉 IAM User

---

# 2️⃣ IAM Role

## What is it?

An **IAM Role** is an identity with permissions that is **assumed temporarily**.

It does NOT have permanent credentials.

---

## When to Use IAM Role (VERY IMPORTANT)

### ✅ For AWS Services

- EC2 accessing S3
    
- Lambda accessing DynamoDB
    
- ECS accessing SQS
    

👉 Use role attached to service

---

### ✅ For Federated Users

- Corporate AD login
    
- SAML authentication
    
- AWS Identity Center
    

---

### ✅ For Cross-Account Access

- Account A accessing Account B resources
    

---

### ✅ For Temporary Access

- STS AssumeRole
    
- Temporary elevated permissions
    

---

## Exam Triggers for IAM Role

- “Temporary credentials”
    
- “Avoid long-term credentials”
    
- “Service accessing another service”
    
- “Cross-account access”
    
- “Federated access”
    

👉 IAM Role

---

# 3️⃣ IAM Policy

## What is it?

An **IAM Policy** defines permissions (Allow / Deny).

It is attached to:

- IAM Users
    
- IAM Roles
    
- IAM Groups
    

---

## Types of Policies

|Type|Description|
|---|---|
|AWS Managed|Created by AWS|
|Customer Managed|Created by you|
|Inline Policy|Embedded directly into one identity|

---

## When to Use Which Policy?

### ✅ Managed Policy

- Reusable
    
- Centralized management
    
- Versioning
    
- Recommended best practice
    

---

### ✅ Inline Policy

- Unique, one-off permissions
    
- Strict 1-to-1 relationship
    
- Deleted with identity
    

---

# 🧠 MASTER DECISION TABLE (Exam Gold)

|Scenario|Use|
|---|---|
|EC2 needs S3 access|IAM Role|
|Corporate AD login|IAM Role (federation)|
|Cross-account access|IAM Role|
|Small team console access|IAM User|
|Temporary access|IAM Role|
|Reusable permission set|Managed Policy|
|Unique one-off permission|Inline Policy|

---

# 🔥 Most Common SAA-C03 Exam Questions

### Question Type 1

> “EC2 instance must access S3 securely.”

✔ IAM Role (NOT access keys)

---

### Question Type 2

> “Employees use corporate credentials to access AWS.”

✔ Federated access + IAM Role

---

### Question Type 3

> “Avoid long-term credentials.”

✔ IAM Role + STS

---

### Question Type 4

> “Multiple users need same permission.”

✔ Managed Policy

---

# 🚨 Common Exam Traps

❌ Give EC2 access keys manually  
✔ Use IAM Role

❌ Create IAM users for every employee  
✔ Use Federation + Roles

❌ Use inline policies everywhere  
✔ Use Managed policies for scalability

---

# 🧠 One-Line Memory Rule

> **User = Person  
> Role = Temporary Access / Service Access  
> Policy = Permission Document**

---

# Final SAA-C03 Summary

- IAM Users = permanent identities
    
- IAM Roles = temporary access & service permissions
    
- Policies = define permissions
    
- Best practice: minimize IAM users, prefer roles
    

---

If you want next, I can:

- 🔐 Explain IAM Permission Boundaries
    
- 🧠 Draw IAM Policy Evaluation Flow
    
- 🧪 Create IAM scenario-based exam questions
    
- 📊 Compare IAM vs SCP vs Resource Policy
    

Just tell me 👍