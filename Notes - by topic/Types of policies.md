Here’s a **complete, exam-focused overview of AWS policy types** in Amazon Web Services, along with **examples for each** 👇

---

# 🔐 Types of Policies in AWS

## 1. **Identity-based Policies**

These are attached to **IAM identities** (users, groups, roles) and define what they can do.

### 🔹 Types:

- Managed Policies
    
    - AWS Managed
        
    - Customer Managed
        
- Inline Policies
    

---

### ✅ Example (Identity-based policy)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::my-bucket"
    }
  ]
}
```

---

### 📌 AWS Managed Policy Example

- `AmazonS3ReadOnlyAccess`
    
- Predefined by AWS, cannot be modified
    

---

### 📌 Customer Managed Policy Example

- Custom policy created by you and reusable across identities
    

---

### 📌 Inline Policy Example

- Directly embedded into a specific IAM user/role
    
- Not reusable
    

---

## 2. **Resource-based Policies**

Attached directly to AWS resources and define **who can access that resource**.

### 🔹 Common services:

- S3
    
- SQS
    
- SNS
    
- Lambda
    
- KMS
    

---

### ✅ Example (S3 Bucket Policy)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-bucket/*"
    }
  ]
}
```

---

### 📌 Example (Lambda Resource Policy)

Allows S3 to invoke a Lambda:

```json
{
  "Effect": "Allow",
  "Principal": {
    "Service": "s3.amazonaws.com"
  },
  "Action": "lambda:InvokeFunction",
  "Resource": "arn:aws:lambda:region:account-id:function:my-function"
}
```

---

## 3. **Permissions Boundaries**

Used to **limit the maximum permissions** an IAM user or role can have.

👉 Acts as a “ceiling” for permissions.

---

### ✅ Example

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ec2:*",
      "Resource": "*"
    }
  ]
}
```

✔ Even if another policy allows more, permissions cannot exceed this boundary.

---

## 4. **Service Control Policies (SCPs)**

Used in **AWS Organizations** to control permissions across accounts.

👉 SCPs apply at **account / OU level**, not directly to users.

---

### ✅ Example SCP

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": "ec2:TerminateInstances",
      "Resource": "*"
    }
  ]
}
```

✔ Prevents all accounts under the org from terminating EC2 instances.

---

## 5. **Session Policies**

Passed when creating a session (e.g., assuming a role).

👉 Further restrict permissions for that session only.

---

### ✅ Example (STS AssumeRole session policy)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "*"
    }
  ]
}
```

✔ Applies only during that temporary session.

---

## 6. **IAM Role Trust Policies**

Define **who can assume a role**.

👉 This is NOT permission to perform actions — only trust.

---

### ✅ Example (Trust Policy)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

✔ Allows EC2 to assume the role.

---

# 🧠 Quick Summary Table

|Policy Type|Where Applied|Purpose|
|---|---|---|
|Identity-based|IAM users, groups, roles|Define permissions for identities|
|Resource-based|S3, Lambda, SQS, etc.|Define who can access the resource|
|Permissions Boundary|IAM users/roles|Set maximum permission limit|
|SCP|AWS Organizations|Control permissions across accounts|
|Session Policy|STS sessions|Temporary permission restriction|
|Trust Policy|IAM roles|Define who can assume a role|

---

# 🎯 Exam Tips (Very Important)

- Identity-based + Resource-based policies together determine access
    
- SCP **does NOT grant permissions**, only limits them
    
- Permissions must satisfy:
    
    - Identity policy
        
    - Resource policy (if applicable)
        
    - SCP
        
    - Permissions boundary (if present)
        
- Trust policy ≠ permission policy
    
- Explicit **Deny always overrides Allow**
    

---

If you want, I can give you **real AWS SAA-C03 tricky questions** on policies (these are high-frequency exam topics and often confusing).