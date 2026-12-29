# 🔐 AWS STS (Security Token Service)

## What is AWS STS?

**AWS Security Token Service (STS)** is a service that allows you to request **temporary, limited-privilege credentials** to access AWS resources.

> Think: **“Temporary credentials generator for secure access.”**

---

## 🔹 What STS Actually Does

STS issues:

- **Access Key ID**
    
- **Secret Access Key**
    
- **Session Token**
    

These credentials:

- Are **temporary**
    
- Expire automatically
    
- Follow the permissions of the assumed role
    

---

# 🔹 Why Use STS?

According to AWS best practices:

- Avoid long-term credentials
    
- Use temporary credentials
    
- Support federation
    
- Enable cross-account access
    

---

# 🔹 Common STS APIs (Very Important for Exam)

|API|Purpose|
|---|---|
|`AssumeRole`|Assume an IAM role|
|`AssumeRoleWithSAML`|SAML federation|
|`AssumeRoleWithWebIdentity`|OIDC federation|
|`GetSessionToken`|Temporary credentials for IAM user|
|`GetFederationToken`|Federated user access|

---

# 🔹 How STS Works (Core Flow)

```
User / Service
      |
      v
  AWS STS
      |
      v
Temporary Credentials
      |
      v
Access AWS Resources
```

---

# 🔹 Key Use Cases

### 1️⃣ Cross-Account Access

Account A assumes role in Account B.

👉 Uses `AssumeRole`

---

### 2️⃣ Federated Access

Users log in via:

- SAML (AD, Okta)
    
- OIDC (Google, Facebook)
    

👉 Uses `AssumeRoleWithSAML` or `AssumeRoleWithWebIdentity`

---

### 3️⃣ Temporary Elevated Access

Grant short-term admin access.

👉 Use STS AssumeRole

---

### 4️⃣ AWS Services Accessing Resources

EC2, Lambda assume roles automatically via STS.

---

# 🔹 STS Credential Duration

- Default: 1 hour
    
- Can extend (depending on role settings)
    
- Automatically expires
    

---

# 🔹 STS vs IAM Role (IMPORTANT DISTINCTION)

|Feature|IAM Role|STS|
|---|---|---|
|Defines permissions|✅ Yes|❌ No|
|Issues temporary credentials|❌ No|✅ Yes|
|Required for federation|Yes|Yes|
|Used together|Always|Always|

👉 Role defines permissions  
👉 STS provides temporary credentials

---

# 🧠 EXAM TRIGGERS & DECISION RULES

### Choose STS When Question Says:

- “Temporary credentials”
    
- “Cross-account access”
    
- “Assume role”
    
- “Federated access”
    
- “Short-term access”
    

👉 Answer: AWS STS

---

### Do NOT Choose STS When:

- “Permanent IAM user”
    
- “Simple S3 bucket policy”
    
- “Encryption keys”
    
- “Network access”
    

---

# 🔥 Common Exam Scenarios

### Scenario 1

> Developer in Account A needs access to resources in Account B

✔ AssumeRole via STS

---

### Scenario 2

> Company uses Active Directory login

✔ STS with SAML federation

---

### Scenario 3

> EC2 instance needs temporary credentials

✔ Instance Role + STS

---

# 🚨 Common Exam Traps

❌ “STS stores user identities”  
✔ It only issues credentials.

❌ “STS replaces IAM roles”  
✔ It works with roles.

❌ “STS is for encryption”  
✔ That’s KMS.

---

# 🧠 One-Line Memory Trick

> **Role defines permissions, STS gives temporary credentials**

---

# Final SAA-C03 Summary

- STS = Temporary credential service
    
- Used for federation & cross-account
    
- Always used with IAM roles
    
- Improves security by avoiding long-term keys
    

---

If you want next, I can:

- 🔐 Explain STS + Role + Trust Policy together
    
- 🧠 Create IAM identity flow diagrams
    
- 🧪 Make SAA-C03 identity scenario questions
    
- 📊 Compare STS vs Identity Center vs Cognito
    

Just tell me 👍