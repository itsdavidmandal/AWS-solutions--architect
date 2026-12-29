
# 🗂️ **AWS Directory Services**

AWS offers **managed directory services** to integrate AWS resources with **enterprise identity systems**. The key types are:

1. **AWS Directory Service (Simple AD / AD Connector)**
    
2. **AWS Directory Service for Microsoft Active Directory (Managed Microsoft AD)**
    

---

## 🔹 **1. AWS Directory Service (Simple AD / AD Connector)**

**Purpose:** Provides a **lightweight directory or proxy** to existing on-premises AD for AWS applications.

- **Simple AD**
    
    - Standalone directory powered by **Samba 4**
        
    - Supports basic **Active Directory-compatible features**
        
    - Used for small workloads, AWS apps integration
        
    - Limited scalability (up to 500,000 objects)
        
- **AD Connector**
    
    - **Proxy** to your existing on-premises Active Directory
        
    - No user accounts stored in AWS
        
    - Allows seamless access to AWS resources using **existing credentials**
        
    - Useful for organizations that **don’t want a separate directory in AWS**
        

**Use Cases:**

- Simple AD: Small apps, dev/test environments
    
- AD Connector: Integrate AWS SSO or EC2 login with corporate AD
    

**Exam Triggers / Scenarios:**

- “Lightweight AWS directory without on-premises integration” → **Simple AD**
    
- “Use corporate AD credentials for AWS apps without storing accounts in AWS” → **AD Connector**
    

---

## 🔹 **2. AWS Directory Service for Microsoft Active Directory (Managed Microsoft AD)**

**Purpose:** Fully **managed Microsoft AD** hosted in AWS with **full AD features**.

- Supports **trust relationships** with on-premises AD
    
- Fully compatible with Windows workloads (EC2, RDS for SQL Server, SharePoint)
    
- Multi-AZ, high-availability deployment
    
- Domain join, group policies, organizational units (OUs) supported
    
- Automated **patching, backups, monitoring**
    

**Use Cases:**

- Enterprises running **Windows workloads** in AWS
    
- Applications requiring **full AD features** (group policies, Kerberos, LDAP)
    
- Multi-account AWS environments with centralized identity
    

**Exam Triggers / Scenarios:**

- “Managed, highly available Microsoft AD in AWS for Windows workloads” → **Managed Microsoft AD**
    
- “Set up AD trusts between on-premises and AWS” → **Managed Microsoft AD**
    

---

## 🔹 **Comparison Table**

|Feature|Simple AD / AD Connector|Managed Microsoft AD|
|---|---|---|
|Type|Samba-based / Proxy|Full Microsoft AD|
|User Storage|Simple AD stores users; AD Connector does not|Stores users in AWS|
|AD Features|Limited|Full (GPO, Kerberos, OUs, trusts)|
|On-Prem Integration|AD Connector only|Trusts supported|
|High Availability|Multi-AZ optional|Multi-AZ default|
|Use Case|Small workloads, dev/test, simple authentication|Enterprise Windows workloads, complex AD features, multi-account environments|
|Cost|Low|Higher (managed service)|

---

## 🔹 One-Line Summary

> **Simple AD/AD Connector provides lightweight or proxy directories for AWS apps, while Managed Microsoft AD offers a full-featured, highly available Microsoft AD in AWS for enterprise workloads.**

---

If you want, I can next **create a full “AWS Identity Services Cheat Sheet”** including **IAM, SSO, Cognito, KMS, Directory Services**, with **exam triggers and scenarios**, which is extremely useful for SAA-C03.

Do you want me to make that?