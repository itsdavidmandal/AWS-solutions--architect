# AWS systems manager

AWS Systems Manager (SSM) is a **centralized operations hub** for managing AWS infrastructure.  
It helps automate common IT tasks and gives unified visibility into operational data across:

- AWS resources
    
- Multi-cloud environments (e.g., Azure, GCP)
    
- On-premises/hybrid systems

- Automate repetitive tasks
    
- Centralize operational data
    
- Manage resources at scale
    
- Improve security and compliance
    
- Reduce operational overhead


Systems Manager gives a **single console** to view and act on your operational data.

### **What You Can See:**

- Events and API calls
    
- Parameter changes
    
- Alarms and alerts
    
- Inventory and installed software
    
- Patch status and compliance
    
- Resource health
    

### **What You Can Do:**

- Automate updates
    
- Execute commands
    
- Apply patches
    
- Run scripts
    
- Remediate issues
    
- Enforce configuration policies

![](attachments/Pasted%20image%2020251130225859.png)

[Managed nodes](Managed%20nodes.md)

[SSM agents](SSM%20agents.md)

[SSM documents](SSM%20documents.md)



# Automating inventory and patching 

### **What is Inventory?**

Inventory is a capability of **AWS Systems Manager (SSM)** that provides **visibility** into your compute environment across:

- Amazon EC2 instances
    
- On-premises servers
    
- Virtual machines
    
- Multi-account & multi-region setups
    

It collects **metadata** from your managed instances and stores the information in an **Amazon S3 bucket**, where you can analyze it using built-in tools or external tools.


Inventory data is sent to:

### **1. Amazon S3**

- Acts as the long-term storage for collected data
    
- Can be queried using Athena or external tools like SIEM systems
    

### **2. Systems Manager Inventory Console / Resource Data Sync**

You can configure a **Resource Data Sync** to synchronize all Inventory data across:

- Multiple AWS accounts
    
- Multiple regions
    
- Into one centralized S3 bucket
    

This is extremely useful for organizations managing **large fleets**.

![](attachments/Pasted%20image%2020251130234554.png)

![](attachments/Pasted%20image%2020251130234624.png)

![](attachments/Pasted%20image%2020251130234647.png)




# Observability and monitoring at scale 

[Cloud watch](Cloud%20watch.md)

# Security at scale 

**AWS Secrets Manager helps store, manage, and rotate important configuration data, such as credentials, passwords, and license keys.**

|   |   |
|---|---|
|**Parameter Store**|**Secrets Manager**|
|Uses AWS KMS for encryption|Uses AWS KMS for encryption|
|Stores values as a key-value pair|Stores values as a key-value pair|
|Interacts with CloudFormation to store secrets|Interacts with CloudFormation to store secrets|
|Stores **encrypted or unencrypted data**|Stores **only encrypted data**|
|**Does not rotate secrets**|**Rotates secret automatically**|
|**Has no random password generation**|**Offers random password generation**|
|**Comes at no additional cost**|**Provides a free 30-day trial** and then incurs a cost per secret, per month|

![](attachments/Pasted%20image%2020251130235255.png)

![](attachments/Pasted%20image%2020251130235323.png)

[AWS config](AWS%20config.md)

