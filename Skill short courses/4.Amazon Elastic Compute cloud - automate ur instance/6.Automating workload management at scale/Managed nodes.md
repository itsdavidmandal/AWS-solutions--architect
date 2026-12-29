## **1.1 What is a Managed Node?**

A **managed node** is any machine that is configured for use with AWS Systems Manager and has the **SSM Agent** installed and running.

[SSM agents](SSM%20agents.md)

Managed nodes can include:

- EC2 instances
    
- On-premises servers
    
- Virtual machines (VMs)
    
- Edge devices
    

Systems Manager interacts with them through the SSM Agent.

---

Systems Manager **does not** automatically have permission to act on your instances.

You must grant permissions using:

## **3.1 Instance Profile (Instance-level)**

Attach **IAM role** to individual instances.  
Useful for selective control.

## **3.2 Account-Level Permissions (Recommended)**

Use the **Default Host Management Configuration**.

### **Benefits:**

- Automatically manages all EC2 instances using **IMDSv2**
    
- No need to manually attach instance profiles on each instance
    
- Improves consistency and reduces errors
    

This is the **recommended** approach if your use case allows it.