# AWS IAM Identity Center (AWS Single Sign-On)

---

# 1. What the Service Is

**AWS IAM Identity Center (formerly AWS Single Sign-On)** is a service that enables **centralized identity management and Single Sign-On (SSO) access to multiple AWS accounts and applications**.

It allows users to **log in once and access multiple AWS accounts and cloud applications without separate credentials**.

IAM Identity Center integrates with:

- **AWS Organizations**
    
- **External Identity Providers (IdPs)** like:
    
    - Microsoft Active Directory
        
    - Okta
        
    - Azure AD
        
    - Ping Identity
        

Users authenticate **once** and then access multiple AWS resources through a **centralized user portal**.

Example:

```
User logs into IAM Identity Center
        ↓
Access portal
        ↓
Choose AWS account
        ↓
Access console without logging in again
```

This eliminates the need for managing IAM users in every AWS account.

---

# 2. The Problem the Service Solves

In organizations with **many AWS accounts**, managing identities becomes difficult.

Without IAM Identity Center:

|Problem|Explanation|
|---|---|
|Multiple IAM users|Users must exist in every AWS account|
|Password management|Each account requires separate login|
|Access control complexity|Hard to maintain permissions across accounts|
|Poor security practices|Credential sharing often occurs|
|Difficult onboarding/offboarding|Must create/delete users in every account|

Example:

```
Company has 30 AWS accounts
100 employees need access
```

Without IAM Identity Center:

```
100 × 30 = 3000 IAM users
```

With IAM Identity Center:

```
100 centralized identities
```

This dramatically simplifies identity management.

---

# 3. Core Concepts and Components

## Identity Source

Defines **where users authenticate from**.

Supported identity sources:

|Identity Source|Description|
|---|---|
|IAM Identity Center directory|Built-in user store|
|AWS Managed Microsoft AD|Active Directory integration|
|External Identity Provider|Okta, Azure AD, Ping|
|SAML 2.0 identity providers|Federated authentication|

---

## User Portal

A **central web portal** where users:

- Sign in
    
- See assigned AWS accounts
    
- Access applications
    

Example:

```
portal.sso.aws.amazon.com
```

Users log in once and choose resources.

---

## Permission Sets

A **Permission Set** is a template that defines **what permissions a user receives in an AWS account**.

Permission sets are translated into **IAM roles inside each AWS account**.

Example:

```
Permission Set: ReadOnlyAccess
Attached Policy: AWSReadOnlyAccess
```

When assigned to an account:

```
IAM Role created automatically
```

---

## Account Assignments

Defines:

```
User or Group → AWS Account → Permission Set
```

Example:

|User|Account|Role|
|---|---|---|
|Alice|Dev Account|Developer|
|Bob|Prod Account|ReadOnly|

---

## Application Access

IAM Identity Center can also provide access to **SaaS applications**.

Examples:

- Salesforce
    
- Slack
    
- Office365
    
- ServiceNow
    

---

# 4. How the Service Works (Architecture Explanation)

### Typical Enterprise Architecture

```
                     AWS Organization
                          │
                IAM Identity Center
                          │
        ┌─────────────────┼─────────────────┐
        │                 │                 │
     Dev Account      Test Account      Prod Account
        │                 │                 │
    IAM Role          IAM Role          IAM Role
     (Auto)            (Auto)            (Auto)
        │
        │
       User logs in once
        │
     SSO Portal
        │
   Access AWS accounts
```

---

### Authentication Flow

1. User opens **SSO portal**
    
2. User authenticates via:
    
    - Identity Center directory
        
    - Active Directory
        
    - External IdP
        
3. Identity Center issues a **temporary credential session**
    
4. User selects AWS account
    
5. Identity Center assumes the **IAM role created by permission set**
    

Flow:

```
User Login
    ↓
Identity Provider Authentication
    ↓
SSO Portal Access
    ↓
Select AWS Account
    ↓
Assume IAM Role
    ↓
Access AWS Console
```

---

# 5. Key Features and Capabilities

|Feature|Description|
|---|---|
|Single Sign-On|One login for multiple AWS accounts|
|Centralized access management|Manage users from one location|
|Integration with AWS Organizations|Automatically manage access to all accounts|
|Permission sets|Role templates for accounts|
|External identity providers|Supports SAML federation|
|Application SSO|Access SaaS applications|
|Automatic role provisioning|Creates IAM roles automatically|
|CLI and SDK access|Developers can use SSO for CLI authentication|

---

# 6. Real Architecture Examples

---

## Example 1: Enterprise Multi-Account Access

```
Employees
   │
   │ Login
   ↓
IAM Identity Center
   │
   │ Assign permission sets
   ↓
AWS Organization
   │
 ┌─┴───────────────┐
Dev Account    Prod Account
```

Developers get access to Dev only.

---

## Example 2: Developer CLI Access

Developers authenticate with SSO:

```
aws configure sso
```

Authentication flow:

```
Developer login
        ↓
SSO authentication
        ↓
Temporary credentials issued
        ↓
CLI access granted
```

---

## Example 3: SaaS Application Access

```
User Login
     ↓
IAM Identity Center
     ↓
SAML Authentication
     ↓
Access Salesforce / Slack / etc
```

---

# 7. Service Comparisons

|Service|Purpose|Key Difference|
|---|---|---|
|IAM Identity Center|Centralized SSO for AWS accounts|Best for multi-account identity management|
|IAM Users|Individual user accounts|Used for single account environments|
|IAM Roles|Temporary permissions|Used internally by Identity Center|
|AWS Cognito|User authentication for applications|Used for customer identities|
|AWS Directory Service|Managed Active Directory|Provides AD infrastructure|

---

### IAM Identity Center vs IAM Users

|Feature|IAM Identity Center|IAM Users|
|---|---|---|
|Multi-account access|Yes|No|
|SSO capability|Yes|No|
|External IdP integration|Yes|Limited|
|Central management|Yes|No|
|Recommended by AWS|Yes|No|

AWS best practice:

```
Avoid IAM users for workforce access
Use IAM Identity Center
```

---

# 8. Security Model

IAM Identity Center integrates with AWS security mechanisms.

---

### IAM Roles

Permission sets create **IAM roles automatically**.

```
Permission Set → IAM Role → Temporary Credentials
```

---

### Temporary Credentials

Users receive **temporary STS credentials**, not permanent access keys.

Benefits:

- Reduced risk
    
- Automatic expiration
    

---

### MFA Support

Identity Center supports **multi-factor authentication**.

---

### External Identity Provider Integration

Example:

```
Azure AD
    ↓
SAML Federation
    ↓
IAM Identity Center
```

---

### AWS Organizations Integration

Identity Center automatically discovers **new AWS accounts**.

---

# 9. Scaling and Performance Characteristics

IAM Identity Center is designed for **enterprise-scale environments**.

Supports:

- Thousands of users
    
- Thousands of accounts
    

Performance features:

|Capability|Description|
|---|---|
|High availability|Managed AWS service|
|Automatic scaling|Handles large organizations|
|Regional deployment|Hosted in specific region|

---

# 10. When to Use the Service

Use IAM Identity Center when:

- Your organization uses **multiple AWS accounts**
    
- You want **Single Sign-On**
    
- You want **centralized user management**
    
- You want to integrate **corporate identity providers**
    
- You want to eliminate **IAM users**
    

Typical environments:

- Enterprises
    
- Large startups
    
- Organizations using AWS Organizations
    

---

# 11. When NOT to Use the Service

Do NOT use IAM Identity Center when:

|Scenario|Better Service|
|---|---|
|Application user authentication|Amazon Cognito|
|Machine-to-machine access|IAM roles|
|Single AWS account|IAM users|
|Service-to-service access|IAM roles|

Identity Center is for **human workforce identities**.

---

# 12. Exam Triggers (Important for AWS SAA Exam)

Watch for phrases like:

- **"Single Sign-On across multiple AWS accounts"**
    
- **"Centralized identity management"**
    
- **"Integration with AWS Organizations"**
    
- **"Employees need access to multiple AWS accounts"**
    
- **"Use corporate identity provider"**
    

These strongly indicate:

```
AWS IAM Identity Center
```

---

# 13. Common Exam Scenarios

---

### Scenario 1

A company has **50 AWS accounts** and employees need centralized login.

Solution:

```
AWS IAM Identity Center
```

---

### Scenario 2

Developers need to access **multiple AWS accounts using a single login**.

Solution:

```
IAM Identity Center
```

---

### Scenario 3

Company wants to integrate **Active Directory authentication with AWS accounts**.

Solution:

```
IAM Identity Center
```

---

# 14. Common Exam Traps

|Trap|Why It’s Wrong|
|---|---|
|IAM Users|Poor scalability for multi-account environments|
|Cognito|Used for application users, not employees|
|AWS Directory Service|Provides directory but not SSO management|
|IAM Roles|Provide permissions but not authentication|

---

# 15. Memory Trick

Think:

```
SSO = One login → Many AWS accounts
```

Or:

```
Identity Center = Workforce Login Manager
```

---

# 16. Final Architect-Level Summary

AWS IAM Identity Center provides **centralized authentication and authorization for AWS environments**, enabling organizations to manage access to **multiple AWS accounts and applications from a single identity system**.

It eliminates the need for managing IAM users in individual accounts and instead uses:

- **Permission sets**
    
- **Temporary IAM roles**
    
- **Central identity sources**
    

In enterprise AWS architectures, IAM Identity Center is typically deployed with:

- **AWS Organizations**
    
- **Centralized identity providers**
    
- **Multi-account security models**
    

From a cloud architect perspective:

**IAM Identity Center is the foundation for secure, scalable workforce access management across multi-account AWS environments.**