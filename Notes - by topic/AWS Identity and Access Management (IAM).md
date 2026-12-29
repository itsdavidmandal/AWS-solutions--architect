# AWS Identity and Access Management (IAM)

---

# 1. What the Service Is

**AWS Identity and Access Management (IAM)** is the **core AWS service for controlling access to AWS resources**.

IAM allows you to:

- **Create identities** (users, groups, roles)
    
- **Define permissions** (policies)
    
- **Control who can access what resources**
    
- **Secure AWS infrastructure**
    

IAM is used to enforce the **principle of least privilege**, meaning users only receive the permissions they actually need.

Example:

```text
Developer → Can deploy Lambda
DB Admin → Can manage RDS
Security Team → Can audit logs
```

IAM is a **global service** (not tied to a specific AWS region).

---

# 2. The Problem the Service Solves

In cloud environments, multiple users, services, and applications need access to resources.

Without IAM:

|Problem|Explanation|
|---|---|
|No access control|Anyone could modify infrastructure|
|Credential sharing|Multiple people using the same credentials|
|Security risk|Unauthorized access possible|
|No accountability|Cannot track who performed actions|

Example problem:

```text
Without IAM:
Anyone with root credentials can modify everything
```

IAM solves this by providing:

- Identity management
    
- Access control policies
    
- Authentication and authorization mechanisms
    
- Fine-grained permissions
    

---

# 3. Core Concepts and Components

## IAM Users

An **IAM user** represents a person or application that needs access to AWS.

Each user can have:

- Console login credentials
    
- Access keys (for CLI/API)
    

Example:

```text
User: david
Permissions: S3 read access
```

---

## IAM Groups

Groups allow you to **assign permissions to multiple users at once**.

Example:

```text
Group: Developers
Permissions:
- Lambda access
- S3 access
```

Members inherit the group's permissions.

---

## IAM Roles

An **IAM role** provides **temporary permissions** that can be assumed by:

- AWS services
    
- Applications
    
- Users
    
- External identities
    

Example:

```text
EC2 Instance → Assume role → Access S3 bucket
```

Roles use **temporary security credentials**.

---

## IAM Policies

Policies define **what actions are allowed or denied**.

They are written in **JSON format**.

Example policy:

```json
{
 "Effect": "Allow",
 "Action": "s3:GetObject",
 "Resource": "arn:aws:s3:::my-bucket/*"
}
```

Policies specify:

|Component|Meaning|
|---|---|
|Effect|Allow or Deny|
|Action|What operation|
|Resource|Which resource|

---

## Access Keys

Access keys allow **programmatic access to AWS APIs**.

They consist of:

```text
Access Key ID
Secret Access Key
```

Used with:

- AWS CLI
    
- SDKs
    
- Applications
    

---

# 4. How the Service Works (Architecture Explanation)

IAM performs **authentication and authorization**.

### Authentication

Verify identity:

```text
User → Login → IAM verifies identity
```

---

### Authorization

Determine what actions are allowed.

Example flow:

```text
User request → IAM checks policy → Allow or Deny
```

---

### Authorization Architecture

```text
User / Service
      │
      ▼
AWS IAM
      │
      ▼
Policy evaluation
      │
      ▼
Allow / Deny request
```

IAM evaluates:

1. Identity policies
    
2. Resource policies
    
3. Explicit denies
    
4. Allow rules
    

---

# 5. Key Features and Capabilities

|Feature|Description|
|---|---|
|Fine-grained permissions|Control specific actions|
|Identity management|Users, groups, roles|
|Temporary credentials|Role-based access|
|Policy-based control|JSON policy language|
|MFA support|Multi-factor authentication|
|Federation support|Integrate external identity providers|
|Global service|Applies across all regions|

---

# 6. Real Architecture Examples

---

## Example 1: Developer Access Control

```text
Developers Group
      │
      ▼
IAM Policy
      │
      ▼
Access to:
- Lambda
- DynamoDB
```

Users inherit permissions through the group.

---

## Example 2: EC2 Access to S3

Instead of storing credentials on EC2:

```text
EC2 Instance
      │
      ▼
IAM Role
      │
      ▼
Access S3 Bucket
```

This is a **best practice**.

---

## Example 3: Cross-Account Access

```text
Account A
     │
     ▼
IAM Role
     │
     ▼
Assumed by
     │
Account B
```

Used for **secure cross-account access**.

---

# 7. Service Comparisons

### IAM vs IAM Identity Center

|Feature|IAM|IAM Identity Center|
|---|---|---|
|Purpose|Resource access control|Workforce SSO|
|User management|Individual users|Centralized login|
|Multi-account management|Manual|Automated|

Use IAM Identity Center for **enterprise SSO across accounts**.

---

### IAM vs AWS Cognito

|Feature|IAM|Cognito|
|---|---|---|
|Users|Internal workforce|Application users|
|Use case|AWS infrastructure access|App authentication|

---

### IAM Users vs Roles

|Feature|IAM Users|IAM Roles|
|---|---|---|
|Credentials|Permanent|Temporary|
|Use case|Human users|Applications/services|

Best practice:

```text
Prefer roles over long-term credentials
```

---

# 8. Security Model

IAM is the **core security control layer of AWS**.

---

## Principle of Least Privilege

Users receive **minimum permissions required**.

Example:

```text
Allow: s3:GetObject
Deny: s3:DeleteObject
```

---

## Multi-Factor Authentication (MFA)

Adds extra authentication factor.

Example:

```text
Password + OTP
```

Recommended for:

- Root user
    
- Admin users
    

---

## Password Policies

IAM supports password policies:

- Minimum length
    
- Complexity requirements
    
- Password rotation
    

---

## Access Analyzer

Detects unintended resource access.

Example:

```text
S3 bucket accidentally public
```

---

## CloudTrail Integration

Every IAM action is logged.

Example:

```text
CreateUser
DeletePolicy
AssumeRole
```

---

# 9. Scaling and Performance Characteristics

IAM supports **very large environments**.

Capabilities:

|Feature|Description|
|---|---|
|Global infrastructure|IAM works across regions|
|High availability|AWS-managed|
|Policy evaluation|Highly optimized|

IAM scales for:

- Thousands of users
    
- Thousands of roles
    
- Large enterprise environments
    

---

# 10. When to Use the Service

Use IAM for:

- Controlling access to AWS resources
    
- Managing users and permissions
    
- Granting service permissions
    
- Secure API access
    
- Cross-account resource access
    

Typical workloads:

- Infrastructure access
    
- Application access to AWS services
    
- Automation systems
    

---

# 11. When NOT to Use the Service

Do NOT use IAM when:

|Scenario|Better Service|
|---|---|
|Application user authentication|Amazon Cognito|
|Multi-account workforce SSO|IAM Identity Center|
|Secret storage|Secrets Manager|

---

# 12. Exam Triggers (Important for AWS SAA Exam)

Look for phrases like:

- **Control access to AWS resources**
    
- **Grant permissions**
    
- **Least privilege**
    
- **User authentication**
    
- **Role-based access**
    

These indicate:

```text
AWS IAM
```

---

# 13. Common Exam Scenarios

### Scenario 1

An EC2 instance must **access S3 securely without storing credentials**.

Solution:

```text
IAM Role attached to EC2
```

---

### Scenario 2

A developer needs **read-only access to S3 buckets**.

Solution:

```text
IAM Policy with s3:GetObject
```

---

### Scenario 3

Two AWS accounts must **share resources securely**.

Solution:

```text
Cross-account IAM Role
```

---

# 14. Common Exam Traps

|Trap|Why It’s Wrong|
|---|---|
|Using root user|Root should never be used for daily tasks|
|Storing credentials in EC2|Use IAM roles instead|
|Overly permissive policies|Violates least privilege|

---

# 15. Memory Trick

Think:

```text
IAM = Identity + Access Manager
```

Or:

```text
IAM controls WHO can do WHAT in AWS
```

---

# 16. Final Architect-Level Summary

AWS IAM is the **foundation of AWS security**, responsible for managing identities and enforcing access control across the entire AWS environment.

It enables architects to:

- Implement least privilege access
    
- Secure AWS infrastructure
    
- Manage human and machine identities
    
- Enforce strong authentication policies
    

IAM integrates with nearly every AWS service and is essential for **secure, scalable cloud architectures**.

From a cloud architect perspective:

**IAM acts as the central control plane for authentication and authorization across AWS resources, ensuring secure and controlled access to cloud infrastructure.**