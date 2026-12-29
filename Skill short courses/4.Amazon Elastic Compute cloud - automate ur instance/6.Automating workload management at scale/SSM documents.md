SSM Documents define **actions** for Systems Manager.  
They specify:

- What to execute
    
- Which parameters to use
    
- Step-by-step instructions
    

Documents are written in **JSON** or **YAML**.

---

## **5.2 Types of SSM Documents**

### **a. Command Documents**

Used by:

- **Run Command**
    
- **State Manager**
    

Used for tasks like:

- Installing applications
    
- Running scripts
    
- Updating configurations

### **b. Automation Runbooks**

Used by:

- **Systems Manager Automation**
    

Runbooks can:

- Reboot resources
    
- Trigger Lambda functions
    
- Take snapshots
    
- Update AMIs
    
- Remediate issues automatically