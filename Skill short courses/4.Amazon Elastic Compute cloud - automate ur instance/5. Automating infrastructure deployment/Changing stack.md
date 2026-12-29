Here are **well-organized, clean, exam-ready notes** based on the content you provided:

---

# **CloudFormation – Updating Existing Stacks (Well-Organized Notes)**

## **1. Purpose of Updating Stacks**

- CloudFormation allows modifying existing stacks **without recreating them**.
    
- Useful when you need to change configuration or update specific resources.
    
- Example: Updating the **AMI ID** of an EC2 instance inside a VPC stack → only the AMI ID changes; other resources stay untouched.
    

---

# **2. CloudFormation Update Behaviors**

When you submit an update, CloudFormation determines one of three behaviors:

### **a. Update with No Interruption**

- Resource is updated seamlessly.
    
- No downtime or disruption.
    

### **b. Update with Some Interruption**

- Resource experiences **temporary downtime** or reduced availability.
    
- Example: certain network configuration updates.
    

### **c. Replacement**

- CloudFormation **recreates** the resource.
    
- Process:
    
    1. New resource is created.
        
    2. Dependencies are updated to point to the new resource.
        
    3. Old resource is deleted **last**.
        
- Happens when properties requiring recreation are changed.
    

> The update behavior depends on the **resource type** and the **property** being modified.  
> Refer to the _AWS Resource and Property Types Reference_ for specifics.

---

# **3. Methods to Update CloudFormation Stacks**

CloudFormation provides two update approaches:

---

## **A. Direct Update**

- CloudFormation **immediately applies** changes.
    
- Best for **quick updates** where interruptions are acceptable.
    
- **Risk:** May cause downtime or unexpected disruptions.
    

---

## **B. Change Sets (Preferred for Production)**

Change sets allow you to **preview changes** before applying them.

### **Benefits:**

- Shows which resources will:
    
    - be updated
        
    - be interrupted
        
    - be replaced
        
    - be deleted
        
- Prevents accidental impact on critical resources.
    
- You can create **multiple change sets** before deciding to deploy.
    

### **How to Manage Change Sets:**

- Through:
    
    - CloudFormation Console
        
    - AWS CLI
        
    - CloudFormation API
        

### **When to Use:**

- For **risk-averse**, production, or mission-critical stacks.
    
- When you want safety, visibility, and approval before execution.
    

---

# **Summary**

- CloudFormation updates modify existing stacks without recreating everything.
    
- Update behaviors include **no interruption**, **some interruption**, or **replacement**.
    
- Update methods:
    
    - **Direct update** → fast but riskier.
        
    - **Change sets** → safer, preview-first approach.
        

---

If you'd like, I can also turn these notes into a **one-page cheat sheet**, **flashcards**, or **exam-ready bullet list**.