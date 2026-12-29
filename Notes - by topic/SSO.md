
# 🔐 **AWS Single Sign-On (SSO)**

**AWS Single Sign-On (SSO)** is a **cloud-based service** that enables you to **centrally manage SSO access to multiple AWS accounts and business applications**.

> Think: **“One login to access all your AWS accounts and SaaS apps with centralized permissions.”**

---

## 🔹 Key Features

- **Centralized access management** for multiple AWS accounts
    
- **Integrated with AWS Organizations** → automatic account provisioning
    
- **Supports SAML 2.0 / OIDC** for third-party applications
    
- **Pre-integrated apps** → Salesforce, Office 365, Box, etc.
    
- **User portal** → One place to access all assigned accounts and apps
    
- **Permission sets** → Define fine-grained permissions for AWS accounts
    
- **Audit & Monitoring** → Tracks user activity and access events
    

---

## 🔹 Components

|Component|Role|
|---|---|
|**AWS SSO Console**|Central place to configure users, groups, accounts, and apps|
|**Permission Sets**|Collections of IAM policies applied to users/groups|
|**Identity Source**|Internal AWS SSO directory or external identity provider (IdP) like AD or Okta|
|**AWS Accounts**|Accounts to which SSO provides access|
|**User Portal**|Web interface for users to access assigned apps and accounts|

---

## 🔹 Use Cases

- Multi-account access management in AWS Organizations
    
- Single login for SaaS apps and AWS accounts
    
- Role-based access control with centralized permissions
    
- Audit who accessed what and when
    
- Simplify credential management for large teams
    

---

## 🔹 Security

- Integrates with **IAM** for temporary credentials per session
    
- Supports **MFA** via the identity provider
    
- Centralized logging via **CloudTrail**
    
- Reduces the need for long-lived IAM user credentials
    

---

## 🔹 Exam Focus / Probable Question Scenarios

- **Scenario 1:** “Provide employees single login to multiple AWS accounts” → **AWS SSO**
    
- **Scenario 2:** “Grant temporary permissions to a user in multiple accounts” → **Permission sets in AWS SSO**
    
- **Scenario 3:** “Integrate AWS access with corporate AD or Okta” → **AWS SSO with external IdP**
    
- **Scenario 4:** “Audit user access to AWS accounts” → **AWS SSO + CloudTrail**
    
- **Scenario 5:** “Simplify credential management and reduce long-lived IAM users” → **AWS SSO**
    

---

## 🔹 One-Line Summary

> **AWS SSO is a cloud-based service that provides centralized, single sign-on access to multiple AWS accounts and business applications with fine-grained permissions and auditing.**

---

