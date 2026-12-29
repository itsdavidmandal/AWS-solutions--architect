
---

## **1. Overview**

**AWS Config** is a **service that provides continuous monitoring and assessment of your AWS resource configurations**.

It allows you to:

- Record configuration changes over time
    
- Track resource relationships and dependencies
    
- Evaluate compliance against rules and policies
    
- Maintain an **audit trail** for operational and security governance
    

**Key Purpose:** Ensure that your AWS resources are compliant with **internal policies, best practices, or regulatory requirements**.

---

## **2. Core Components**

### **2.1 Config Recorder**

- Continuously records **configuration changes** and **resource relationships**.
    
- Tracks **supported AWS resource types**, e.g.:
    
    - EC2, VPC, Security Groups, IAM roles, RDS instances, S3 buckets, Lambda, etc.
        
- **Output**: Configuration snapshots stored in **S3** and optionally sent to **CloudWatch Events** for real-time monitoring.
    

### **2.2 Configuration Items (CIs)**

- Each record captured by Config is a **Configuration Item**.
    
- Contains:
    
    - Resource ID and type
        
    - Resource configuration details (settings)
        
    - Timestamps
        
    - Relationships with other resources
        
    - Change history
        
- **Example:** An EC2 instance CI might include:
    
    - Instance type
        
    - Security groups
        
    - Attached volumes
        
    - Tags
        
    - IAM role
        
    - State (running/stopped)
        

---

### **2.3 Config Rules**

- Evaluate whether your AWS resources comply with your defined policies.
    
- Two types:
    
    1. **AWS Managed Rules** – Pre-built rules for common compliance checks  
        Examples:
        
        - `s3-bucket-public-read-prohibited`
            
        - `ec2-instance-no-public-ip`
            
        - `iam-password-policy`
            
    2. **Custom Rules** – User-defined using Lambda functions
        
- **Evaluation modes:**
    
    - **Periodic:** Check resources at regular intervals
        
    - **Configuration Change:** Check whenever a relevant resource changes
        
- **Rule Results:** Compliant / Non-compliant / Insufficient data
    

---

### **2.4 Delivery Channels**

- Delivery Channel specifies **where to send the configuration history and snapshots**.
    
- Options:
    
    - **S3 bucket** → Store configuration snapshots for auditing
        
    - **SNS topic** → Receive notifications for configuration changes or rule violations
        

---

### **2.5 Aggregators**

- Aggregates AWS Config data across **multiple accounts and regions**.
    
- Enables centralized compliance and visibility for large organizations or multi-account setups.
    
- Use cases:
    
    - Governance at enterprise scale
        
    - Centralized auditing
        
    - Compliance dashboards across accounts
        

---

## **3. Features and Capabilities**

### **3.1 Resource Inventory**

- Maintains a **centralized inventory** of all supported AWS resources
    
- Tracks:
    
    - Resource configuration changes
        
    - Relationships and dependencies
        

---

### **3.2 Continuous Compliance Monitoring**

- Automatically checks whether resources comply with Config Rules
    
- Generates **non-compliance notifications** via SNS, CloudWatch Events, or Lambda triggers
    
- Supports **remediation actions** for certain rules:
    
    - E.g., auto-remediate unencrypted S3 buckets or security group misconfigurations
        

---

### **3.3 Change Management & Auditing**

- Keeps **configuration history** for every resource
    
- Supports **point-in-time snapshots** for auditing
    
- Helps meet regulatory requirements like **PCI DSS, HIPAA, GDPR**
    

---

### **3.4 Relationship Tracking**

- Tracks **resource dependencies**:
    
    - EC2 instances → VPC → Security Groups → IAM roles
        
    - Helps assess impact of configuration changes
        
- Supports **graph view** for visualization of resource relationships
    

---

### **3.5 Integration with Other Services**

- **CloudTrail:** Tracks API calls for resource changes
    
- **CloudWatch Events:** Trigger actions on configuration changes
    
- **Lambda:** Create custom compliance checks or automated remediation
    
- **Security Hub / AWS Audit Manager:** Integrates for governance and compliance reporting
    

---

## **4. Data Retention and Storage**

- Config stores:
    
    - **Configuration history**
        
    - **Configuration snapshots**
        
- Retention:
    
    - **Default:** Config stores all historical configuration items indefinitely in S3
        
    - Can use lifecycle policies to archive or delete old snapshots
        
- Helps maintain **audit trails** for years if needed
    

---

## **5. Use Cases**

1. **Compliance and Security**
    
    - Ensure IAM, S3, EC2, and other resources adhere to security policies
        
2. **Operational Governance**
    
    - Track changes to critical infrastructure
        
    - Ensure consistency across environments
        
3. **Change Management**
    
    - Understand which changes caused system issues
        
    - Correlate events with application or infrastructure failures
        
4. **Audit & Forensics**
    
    - Maintain historical configurations
        
    - Investigate incidents by checking past resource states
        
5. **Multi-account & Multi-region Visibility**
    
    - Aggregator enables enterprise-level oversight
        

---

## **6. Key Exam / Interview Points**

- **AWS Config** = continuous configuration tracking + compliance monitoring
    
- **Components:** Recorder, Configuration Items, Rules, Delivery Channel, Aggregator
    
- **Rules:** AWS Managed or Custom Lambda-based
    
- **Output Locations:** S3 bucket (snapshots/history), SNS topic (notifications)
    
- **Integration:** CloudTrail, CloudWatch Events, Lambda, Security Hub
    
- **Use Cases:** Compliance, auditing, governance, change management
    
- **Supports multi-account/multi-region visibility** using **aggregators**
    

---

### **7. Quick Summary Table**

|Feature|Purpose|
|---|---|
|Config Recorder|Continuously records resource configurations|
|Configuration Item|Snapshot of a resource at a point in time|
|Config Rules|Compliance checks against policies|
|Delivery Channel|Sends data to S3 & SNS|
|Aggregator|Centralizes data across accounts & regions|
|Resource Relationships|Tracks dependencies between resources|
|Historical Records|Store config snapshots for audit & analysis|

---

If you want, I can also make a **diagram showing AWS Config architecture** with **recorder → configuration items → rules → delivery → aggregator**, which is excellent for memorization and exam prep.

Do you want me to make that diagram?