# **1. What Is State Manager?**

**State Manager** is a **scalable configuration management service** within AWS Systems Manager.  
It ensures that your EC2 instances and managed nodes remain in a **desired state** that you define.

A **state** includes:

- OS version
    
- Installed patches
    
- Required software & utilities
    
- Security agents (e.g., antivirus)
    
- Specific configurations (ports open/closed, registry keys, services running)
    

**Goal:** Automatically keep all nodes compliant with predefined configuration standards.

---

# **2. Why Use State Manager? (Primary Reasons)**

## **1. Auto Scaling Compatibility**

- Automatically detects EC2 instances launched manually or through **Auto Scaling groups**.
    
- Newly launched instances automatically receive all required configuration.
    
- Ensures consistent environments even in dynamic scaling.
    

---

## **2. Compliance Reporting**

- Enforces standardized configuration across nodes.
    
- Provides unified compliance reporting for regulatory and operational standards.
    

---

## **3. Managing All Nodes**

- Can target **all managed nodes** in an account.
    
- Ensures no instance is left unpatched or misconfigured.