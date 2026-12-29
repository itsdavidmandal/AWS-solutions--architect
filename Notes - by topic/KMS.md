
# 🔐 **AWS Key Management Service (KMS)**

**AWS KMS** is a **fully managed service** that enables you to **create, manage, rotate, and control cryptographic keys** used to **encrypt data across AWS services**.

> Think: **“Central service that creates and protects encryption keys for AWS.”**

---

## 🔹 What KMS Actually Does

- Creates and manages **Customer Managed Keys (CMKs)** _(now called **KMS keys**)_
    
- Performs **encryption, decryption, signing, and verification**
    
- Integrates natively with AWS services (S3, EBS, RDS, Lambda, etc.)
    
- Provides **centralized access control and auditing**
    

---

## 🔹 Types of KMS Keys

|Key Type|Description|Exam Hint|
|---|---|---|
|**AWS-managed key**|Created and managed by AWS|Least control|
|**Customer-managed key**|Created & managed by you|Most exam scenarios|
|**AWS-owned key**|Used internally by AWS|Not visible|
|**Multi-Region key**|Replicated across regions|DR & global apps|

---

## 🔹 Key Features

- **Envelope encryption**
    
- **Automatic key rotation** (customer-managed keys)
    
- **IAM + Key policies**
    
- **CloudTrail logging**
    
- **HSM-backed security**
    
- **FIPS 140-2 compliance**
    

---

## 🔹 Envelope Encryption (Very Important for Exam)

1. KMS uses a **master key** to encrypt a **data key**
    
2. Data key encrypts your actual data
    
3. Encrypted data key is stored alongside encrypted data
    

👉 Improves performance & security

---

## 🔹 Use Cases

- Encrypt S3 buckets
    
- Encrypt EBS volumes
    
- Encrypt RDS/Aurora databases
    
- Secure Lambda environment variables
    
- Encrypt secrets & credentials
    

---

## 🔹 Security & Access Control

- **Key policies** (mandatory)
    
- **IAM policies**
    
- Grants for temporary permissions
    
- Automatic audit logs via CloudTrail
    

---

## 🧠 **Exam Triggers & Decision Rules**

### Choose **KMS** when you see:

- _“Encrypt data at rest”_
    
- _“Manage encryption keys”_
    
- _“Control access to encryption keys”_
    
- _“Audit encryption usage”_
    
- _“Customer-managed keys”_
    

👉 **Answer:** **AWS KMS**

---

### Do NOT choose KMS when:

- _“Store secrets”_ → AWS Secrets Manager
    
- _“TLS certificates”_ → ACM
    
- _“User passwords”_ → Cognito
    
- _“Hardware-only control”_ → CloudHSM
    

---

## 🔥 Common Exam Traps

❌ “IAM policy alone controls KMS access”  
✔ **Key policy is mandatory**

❌ “KMS stores your data”  
✔ KMS stores **keys only**

❌ “KMS encrypts large files directly”  
✔ KMS encrypts **data keys**, not large data

---

## 📊 Comparison Table

|Service|Purpose|
|---|---|
|KMS|Key management & encryption|
|Secrets Manager|Store secrets|
|Parameter Store|Config & secrets|
|CloudHSM|Dedicated HSM control|
|ACM|SSL/TLS certificates|

---

## 🧠 One-Line Memory Trick

> **Keys → KMS | Secrets → Secrets Manager | Certificates → ACM**

---

## ✅ Final Summary

> **AWS KMS is a fully managed encryption key service that enables secure, auditable encryption across AWS services using customer-managed or AWS-managed keys.**

---

If you want next, I can:

- 🧪 Create **SAA-C03 exam-style KMS questions**
    
- 🔐 Explain **KMS vs CloudHSM vs Secrets Manager**
    
- 🧠 Build a **security services decision cheat sheet**
    

Just say 👍