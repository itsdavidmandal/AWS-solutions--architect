# AWS Directory Service

---

# 1. What the Service Is

**AWS Directory Service** is a **managed service that allows AWS resources to use Microsoft Active Directory (AD)** or directory-based identity systems.

It enables **centralized authentication, authorization, and directory management** for users, applications, and AWS resources.

Directory Service allows organizations to:

- Manage users and groups
    
- Authenticate users
    
- Join EC2 instances to domains
    
- Enable Single Sign-On (SSO)
    
- Integrate AWS with on-premise Active Directory
    

In simple terms:

**AWS Directory Service brings enterprise directory services (like Microsoft Active Directory) into AWS.**

---

# 2. The Problem the Service Solves

Many organizations already use **Microsoft Active Directory** to manage:

- employees
    
- computers
    
- authentication
    
- permissions
    

Problems arise when moving workloads to the cloud:

|Problem|Explanation|
|---|---|
|Authentication fragmentation|Users must manage separate credentials|
|Application integration|Enterprise apps rely on Active Directory|
|Identity management|Hard to manage users across environments|
|Hybrid infrastructure|Need unified identity between on-prem and cloud|
|Directory infrastructure complexity|Running domain controllers is complex|

AWS Directory Service solves these by:

- providing managed directory services
    
- integrating AWS with existing Active Directory environments
    
- enabling centralized authentication across cloud and on-premise systems
    

---

# 3. Core Concepts and Components

### Directory

A directory is a **central database of users, groups, and resources**.

It stores:

- user accounts
    
- passwords
    
- group memberships
    
- policies
    

Example:

```text
User: john.doe
Group: developers
Permissions: access to EC2 instances
```

---

### Directory Service Types

AWS Directory Service offers **multiple directory options**.

|Directory Type|Description|
|---|---|
|**AWS Managed Microsoft AD**|Fully managed Microsoft Active Directory|
|**Simple AD**|Lightweight Active Directory-compatible directory|
|**AD Connector**|Proxy to on-premises Active Directory|

---

### Domain

A **domain** is a logical grouping of users, computers, and resources.

Example:

```text
corp.example.com
```

All users and machines authenticate against the domain.

---

### Domain Controllers

Domain controllers are servers that handle:

- authentication
    
- user management
    
- policy enforcement
    

AWS Directory Service manages domain controllers automatically.

---

# 4. How the Service Works (Architecture Explanation)

### AWS Managed Microsoft AD Architecture

```text
VPC
│
├── Subnet (AZ1)
│      └ Domain Controller
│
├── Subnet (AZ2)
│      └ Domain Controller
```

AWS automatically deploys domain controllers across **multiple Availability Zones** for high availability.

---

### Authentication Flow

Example authentication process:

```text
User login
    │
Application requests authentication
    │
Directory Service verifies credentials
    │
Access granted or denied
```

---

### Hybrid Active Directory Integration

Organizations can connect **on-prem AD with AWS AD**.

Architecture:

```text
On-Prem AD
     │
VPN / Direct Connect
     │
AWS Directory Service
     │
AWS Applications
```

This allows users to use **existing credentials in AWS**.

---

# 5. Key Features and Capabilities

### 1. Managed Active Directory

AWS manages:

- domain controllers
    
- replication
    
- backups
    
- patching
    

---

### 2. Domain Join for EC2

EC2 instances can automatically join an Active Directory domain.

Example:

```text
EC2 instance → joined to domain → managed with group policies
```

---

### 3. Single Sign-On (SSO)

Users can authenticate once and access multiple AWS applications.

---

### 4. Integration with AWS Services

Directory Service integrates with:

- Amazon WorkSpaces
    
- Amazon WorkDocs
    
- Amazon WorkMail
    
- AWS IAM Identity Center
    
- Amazon EC2
    

---

### 5. Group Policy Support

Supports **Group Policy Objects (GPO)** used in enterprise Windows environments.

---

### 6. Hybrid Identity

Supports integration with:

- on-prem Active Directory
    
- hybrid cloud environments
    

---

# 6. Real Architecture Examples

---

## Example 1 — Enterprise Authentication

```text
Employees
   │
AWS Directory Service
   │
AWS Applications
```

Purpose:

Centralized authentication.

---

## Example 2 — Hybrid Active Directory

```text
On-Prem AD
     │
Site-to-Site VPN
     │
AWS Managed AD
     │
EC2 instances
```

Use case:

Extend corporate directory into AWS.

---

## Example 3 — WorkSpaces Authentication

```text
Users
   │
Directory Service
   │
Amazon WorkSpaces
```

Employees log in using **corporate credentials**.

---

# 7. Service Comparisons

### AWS Managed Microsoft AD vs Simple AD vs AD Connector

|Feature|Managed Microsoft AD|Simple AD|AD Connector|
|---|---|---|---|
|Real Microsoft AD|Yes|No|Uses on-prem AD|
|AWS hosted|Yes|Yes|No|
|Enterprise features|Full|Limited|Depends on on-prem|
|Best use case|Enterprise AD|Small apps|Hybrid identity|

---

### Directory Service vs IAM

|Feature|Directory Service|IAM|
|---|---|---|
|Purpose|User authentication|AWS resource permissions|
|User types|Employees|AWS accounts/users|
|Authentication|AD-based|IAM credentials|

Directory Service manages **user identities**, IAM manages **AWS permissions**.

---

### Directory Service vs IAM Identity Center

|Feature|Directory Service|IAM Identity Center|
|---|---|---|
|Identity source|Active Directory|Multiple identity providers|
|SSO|Limited|Advanced|
|Use case|Enterprise AD integration|Centralized AWS login|

---

# 8. Security Model

### Authentication

Directory Service supports:

- Kerberos
    
- LDAP
    
- NTLM
    

These are standard enterprise authentication protocols.

---

### Network Security

Directory Service runs inside **Amazon VPC**.

Security includes:

- security groups
    
- subnet isolation
    
- VPC networking
    

---

### Encryption

Directory Service supports encryption for:

- authentication traffic
    
- directory replication
    

---

### IAM Integration

IAM controls who can:

- create directories
    
- manage directories
    
- configure directory settings
    

---

# 9. Scaling and Performance Characteristics

Directory Service is designed for **enterprise-scale identity management**.

|Feature|Behavior|
|---|---|
|Scaling|Managed by AWS|
|High availability|Multi-AZ domain controllers|
|User capacity|Thousands of users|
|Replication|Automatic|

AWS manages infrastructure scaling.

---

# 10. When to Use the Service

Use AWS Directory Service when you need:

- Active Directory in AWS
    
- enterprise authentication
    
- domain-joined EC2 instances
    
- hybrid identity with on-prem AD
    
- Windows-based enterprise workloads
    

Typical workloads:

- enterprise applications
    
- virtual desktops
    
- Windows infrastructure
    

---

# 11. When NOT to Use the Service

Directory Service should not be used when:

|Scenario|Better Service|
|---|---|
|Manage AWS resource permissions|IAM|
|Simple application login|Amazon Cognito|
|SSO for SaaS applications|IAM Identity Center|

---

# 12. Exam Triggers (Important for AWS SAA Exam)

Key phrases:

- "Active Directory in AWS"
    
- "Domain join EC2 instances"
    
- "Enterprise authentication"
    
- "Integrate with on-prem Active Directory"
    
- "Kerberos authentication"
    

These indicate **AWS Directory Service**.

---

# 13. Common Exam Scenarios

### Scenario 1

Requirement:

> EC2 Windows servers must join a **corporate Active Directory domain**.

Solution:

**AWS Directory Service**

---

### Scenario 2

Requirement:

> Extend on-premise Active Directory to AWS.

Solution:

**AD Connector or AWS Managed AD**

---

### Scenario 3

Requirement:

> Central authentication for Amazon WorkSpaces.

Solution:

**AWS Directory Service**

---

# 14. Common Exam Traps

### Trap 1

Confusing **IAM vs Directory Service**.

IAM controls **AWS permissions**.

Directory Service manages **user authentication**.

---

### Trap 2

Confusing **Directory Service vs Cognito**.

Cognito is used for **application users**, not corporate identities.

---

### Trap 3

Using Managed AD when **AD Connector is enough**.

AD Connector simply connects to existing AD.

---

# 15. Memory Trick

Think:

```text
Directory Service = Active Directory in AWS
```

Mnemonic:

**DS = Directory System for enterprise authentication.**

---

# 16. Final Architect-Level Summary

AWS Directory Service enables organizations to run **enterprise identity systems such as Microsoft Active Directory in AWS**.

It provides a managed environment for:

- user authentication
    
- domain management
    
- hybrid identity integration
    

From a cloud architecture perspective, Directory Service is critical when migrating **enterprise Windows environments to AWS**, allowing seamless integration between on-premises identity systems and cloud resources.

It plays a central role in architectures involving:

- Windows workloads
    
- enterprise authentication
    
- hybrid cloud infrastructure
    

Directory Service allows organizations to maintain **consistent identity management across both cloud and on-premise environments**.

---

If you'd like, the **next extremely important identity services for SAA-C03** are:

- **AWS IAM Identity Center**
    
- **Amazon Cognito**
    
- **IAM Roles vs Users vs Policies**
    
- **AWS STS**
    
- **Federated Access in AWS**
    

These identity topics appear **very frequently in AWS exam questions**.