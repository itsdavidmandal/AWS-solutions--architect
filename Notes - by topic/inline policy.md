# 🔐 IAM Inline Policy

## What is an Inline Policy?

An **inline policy** is an IAM policy that is **embedded directly into a single IAM identity** (user, group, or role).

> It has a **one-to-one relationship** with that identity.

If the identity is deleted → the inline policy is deleted automatically.

---

## Where Inline Policies Can Be Attached

Inline policies can be attached to:

- IAM User
    
- IAM Group
    
- IAM Role
    

But they **cannot be reused**.

---

## Key Characteristics (From AWS Docs)

|Feature|Inline Policy|
|---|---|
|Reusable|❌ No|
|Attached to|Single identity|
|Managed separately|❌ No|
|Deleted with identity|✅ Yes|
|Best for|Unique, one-off permissions|

---

## When to Use Inline Policies

According to AWS best practices:

Use inline policies when:

- You want a **strict one-to-one relationship**
    
- The policy should exist **only with that specific identity**
    
- The permissions are **unique and not reusable**
    

Example:

- A special admin role with unique permissions that should never be reused elsewhere.
    

---

# Inline Policy vs Managed Policy (VERY IMPORTANT FOR EXAM)

|Feature|Inline Policy|Managed Policy|
|---|---|---|
|Reusable|❌ No|✅ Yes|
|Central management|❌ No|✅ Yes|
|Versioning|❌ No|✅ Yes|
|Best practice|Limited use|Recommended|
|Deleted with identity|✅ Yes|❌ No|

---

## Types of Managed Policies (For Comparison)

1. **AWS Managed Policies** (created by AWS)
    
2. **Customer Managed Policies** (created by you)
    

Managed policies are recommended for:

- Scalability
    
- Reusability
    
- Easier auditing
    

---

# 🧠 Exam Triggers & Decision Rules

### Choose Inline Policy When:

- Question mentions:
    
    - “Policy specific to one role”
        
    - “Unique permissions”
        
    - “Tightly coupled to identity”
        
    - “Should be deleted automatically with user/role”
        

👉 **Answer: Inline Policy**

---

### Choose Managed Policy When:

- “Reuse policy across multiple roles”
    
- “Centralized policy management”
    
- “Versioning required”
    
- “Follow AWS best practices”
    

👉 **Answer: Customer Managed Policy**

---

# 🚨 Common Exam Traps

❌ “Inline policies are reusable”  
✔ They are NOT reusable.

❌ “Inline policies are recommended best practice”  
✔ AWS recommends **managed policies** instead.

❌ “Inline policies support versioning”  
✔ Only managed policies support versioning.

---

# Practical Example

### Inline Policy JSON Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::mybucket/*"
    }
  ]
}
```

If attached inline to a role:

- Only that role has it
    
- Cannot attach elsewhere
    
- Deleted if role is deleted
    

---

# One-Line Memory Trick 🧠

> **Inline = Inside identity (1-to-1)**  
> **Managed = Many identities (1-to-many)**

---

# Final SAA-C03 Summary

- Inline policies = tightly coupled permissions
    
- Managed policies = reusable and scalable
    
- Exam usually prefers **managed policies**
    
- Inline is used when permissions must be strictly bound to one identity
    

---

If you want next, I can:

- 🔐 Explain **IAM Permission Boundaries**
    
- 🧠 Compare **Inline vs Managed vs SCP**
    
- 🧪 Create IAM-based exam scenario questions
    
- 📊 Draw IAM policy evaluation flow
    

Just tell me 👍