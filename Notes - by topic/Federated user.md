# 🔐 Federated User (AWS)

## What is a Federated User?

A **federated user** is a user who **authenticates using an external identity provider (IdP)** instead of IAM users stored in AWS.

They do **NOT have permanent IAM credentials**.

Instead, they:

1. Authenticate with an external identity system
    
2. Assume an IAM role
    
3. Receive **temporary credentials** via AWS STS
    

---

## Authentication Flow (Very Important)

```
User → External IdP → AWS STS → IAM Role → Temporary Credentials → Access AWS
```

---

## Key Components

|Component|Role|
|---|---|
|Identity Provider (IdP)|External system (AD, Okta, Azure AD, etc.)|
|AWS STS|Issues temporary credentials|
|IAM Role|Defines permissions|
|Trust Policy|Allows federated users to assume role|

---

## Federation Methods Supported by AWS

1. **SAML 2.0**
    
    - Enterprise identity providers
        
    - Active Directory
        
    - Okta, Azure AD
        
2. **OpenID Connect (OIDC)**
    
    - Web/mobile apps
        
    - Cognito
        
    - Social logins (Google, Facebook)
        
3. **AWS IAM Identity Center (formerly AWS SSO)**
    

---

# Why Use Federated Users?

- No need to create IAM users for every employee
    
- Centralized identity management
    
- Temporary credentials (more secure)
    
- Easier auditing and compliance
    
- Follows AWS security best practice
    

---

# Key Characteristics

|Feature|Federated User|
|---|---|
|Permanent IAM user|❌ No|
|Temporary credentials|✅ Yes|
|Uses IAM roles|✅ Yes|
|Uses STS|✅ Yes|
|Recommended by AWS|✅ Yes|

---

# Federated User vs IAM User (EXAM FAVORITE)

| Feature                | Federated User | IAM User    |
| ---------------------- | -------------- | ----------- |
| Credential type        | Temporary      | Long-term   |
| Identity stored in AWS | ❌ No           | ✅ Yes       |
| Enterprise login       | ✅ Yes          | ❌ No        |
| Best practice          | Preferred      | Limited use |
|                        |                |             |

---

# 🧠 Exam Triggers & Decision Rules

### Choose Federated User When Question Says:

- “Use corporate credentials”
    
- “Active Directory integration”
    
- “Avoid long-term IAM credentials”
    
- “Temporary security credentials”
    
- “Single Sign-On (SSO)”
    
- “SAML authentication”
    

👉 **Answer: Federated access using IAM roles + STS**

---

### Do NOT Choose Federated User When:

- “Programmatic access using access keys”
    
- “Standalone AWS account user”
    
- “Root user scenario”
    

---

# Common Exam Scenarios

### Scenario 1

> Employees must log in using corporate AD to access AWS

✅ **Federated access (SAML + IAM Role)**

---

### Scenario 2

> Mobile app users log in using Google account

✅ **OIDC federation (Cognito + IAM role)**

---

### Scenario 3

> Avoid storing credentials in AWS

✅ **Federated user with STS**

---

# Common Exam Traps 🚨

❌ “Create IAM users for every employee”  
✔ Use **Federation + Roles**

❌ “Federated users get permanent credentials”  
✔ They receive **temporary credentials only**

❌ “Federated users directly attach policies”  
✔ They assume a role which has policies

---

# One-Line Memory Trick 🧠

> **Federated = External identity + Temporary credentials + IAM Role**

---

# Final SAA-C03 Summary

- Federated users authenticate externally
    
- Use STS for temporary credentials
    
- Access AWS by assuming IAM roles
    
- More secure and scalable than IAM users
    

---

If you want next, I can:

- 🔐 Compare **Federated User vs IAM Role vs IAM Identity Center**
    
- 🧠 Explain **STS AssumeRole flow in detail**
    
- 🧪 Create IAM identity exam-style questions
    
- 📊 Draw authentication architecture diagrams
    

Just tell me 👍