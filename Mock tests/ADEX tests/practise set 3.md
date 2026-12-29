![](attachments/Pasted%20image%2020260321201501.png)


![](attachments/Pasted%20image%2020260321201515.png)


![](attachments/Pasted%20image%2020260321201526.png)

![](attachments/Pasted%20image%2020260321200609.png)


![](attachments/Pasted%20image%2020260321201216.png)


![](attachments/Pasted%20image%2020260321201257.png)


![](attachments/Pasted%20image%2020260321201328.png)


![](attachments/Pasted%20image%2020260321201349.png)

![](attachments/Pasted%20image%2020260321201408.png)

![](attachments/Pasted%20image%2020260321201717.png)


![](attachments/Pasted%20image%2020260321201707.png)

![](attachments/Pasted%20image%2020260321201809.png)


![](attachments/Pasted%20image%2020260321202930.png)

![](attachments/Pasted%20image%2020260321202945.png)


![](attachments/Pasted%20image%2020260321203648.png)


z![](attachments/Pasted%20image%2020260321203720.png)

![](attachments/Pasted%20image%2020260321203737.png)

![](attachments/Pasted%20image%2020260321203750.png)


![](attachments/Pasted%20image%2020260321203804.png)

![](attachments/Pasted%20image%2020260321204221.png)


![](attachments/Pasted%20image%2020260321204418.png)

![](attachments/Pasted%20image%2020260321204434.png)


![](attachments/Pasted%20image%2020260321204451.png)

![](attachments/Pasted%20image%2020260321204509.png)

![](attachments/Pasted%20image%2020260321204521.png)

![](attachments/Pasted%20image%2020260321204548.png)


Great — this is **exactly where people get confused** in AWS Organizations. Let’s clear it up properly.

---

## ✅ **1. What is a “Management Account”?**

- This is the **main AWS account that creates the Organization**
    
- Earlier called **Master Account**
    
- It is the **top-level controller**
    

### Key points:

- Creates the AWS Organization
    
- Applies **SCPs to other accounts**
    
- Manages billing, accounts, and policies
    
- **SCPs do NOT apply to this account**
    

> Think: **“Boss account”**

---

## ✅ **2. What is a “Member Account”?**

- Any AWS account **inside the Organization that is NOT the management account**
    

### Example:

- You create an org → that account = **Management Account**
    
- You add 3 more accounts → those = **Member Accounts**
    

> Think: **“Child accounts under the boss”**

---

## ✅ **3. What is “Root User in a Member Account”?**

Every AWS account (including member accounts) has a **root user**:

- Email + password login
    
- Full admin access (by default)
    

So:

> **Root user in member account = the highest-privileged user inside that child account**

---

## 🔥 **Now the IMPORTANT PART (Exam Gold)**

### Does SCP affect root?

|Account Type|Root User Affected by SCP?|
|---|---|
|**Management Account**|❌ NO|
|**Member Account**|✅ YES|

---

### 💡 Why?

- SCPs are designed to **control member accounts**
    
- The management account is the **one applying rules**, so it is **not restricted**
    

---

## 🎯 **Simple Analogy**

- **Management Account = Parent 👨‍💼**
    
- **Member Accounts = Children 👶**
    
- **SCP = House rules**
    

👉 Parent sets rules  
👉 Children must follow  
👉 Parent is NOT restricted by those rules

---

## 🚨 **Common Exam Trap**

> “Root user has full access so SCP won’t affect it”

❌ WRONG

✔ In **member accounts**, SCP **CAN block root**

---

## 🔑 Final Memory Rule

> **SCP affects EVERYTHING in member accounts (even root)**  
> **SCP affects NOTHING in the management account**

---

If you want, next I can give you a **tricky scenario-based question on SCP** (the exact type AWS uses to confuse people).



![](attachments/Pasted%20image%2020260321204652.png)


![](attachments/Pasted%20image%2020260321204812.png)


![](attachments/Pasted%20image%2020260321204753.png)

![](attachments/Pasted%20image%2020260321204829.png)

![](attachments/Pasted%20image%2020260321204856.png)

![](attachments/Pasted%20image%2020260321204909.png)

![](attachments/Pasted%20image%2020260321204934.png)


![](attachments/Pasted%20image%2020260321205028.png)

![](attachments/Pasted%20image%2020260321205038.png)

![](attachments/Pasted%20image%2020260321205121.png)


![](attachments/Pasted%20image%2020260321205158.png)


![](attachments/Pasted%20image%2020260321205318.png)

![](attachments/Pasted%20image%2020260321205300.png)

![](attachments/Pasted%20image%2020260321205337.png)

![](attachments/Pasted%20image%2020260321205354.png)

![](attachments/Pasted%20image%2020260321205409.png)

![](attachments/Pasted%20image%2020260321205426.png)





![](attachments/Pasted%20image%2020260323125419.png)


![](attachments/Pasted%20image%2020260323125518.png)


![](attachments/Pasted%20image%2020260323125530.png)


![](attachments/Pasted%20image%2020260323125735.png)

![](attachments/Pasted%20image%2020260323125712.png)


![](attachments/Pasted%20image%2020260323125719.png)


![](attachments/Pasted%20image%2020260323130610.png)

![](attachments/Pasted%20image%2020260323130617.png)

![](attachments/Pasted%20image%2020260323130631.png)


![](attachments/Pasted%20image%2020260323130652.png)


![](attachments/Pasted%20image%2020260323130759.png)


![](attachments/Pasted%20image%2020260323130812.png)


![](attachments/Pasted%20image%2020260323130822.png)


![](attachments/Pasted%20image%2020260323130844.png)


![](attachments/Pasted%20image%2020260323131055.png)

![](attachments/Pasted%20image%2020260323131104.png)


![](attachments/Pasted%20image%2020260323131113.png)

![](attachments/Pasted%20image%2020260323131218.png)


![](attachments/Pasted%20image%2020260323131231.png)


![](attachments/Pasted%20image%2020260323131241.png)


![](attachments/Pasted%20image%2020260323131358.png)


![](attachments/Pasted%20image%2020260323131845.png)


![](attachments/Pasted%20image%2020260323131856.png)


![](attachments/Pasted%20image%2020260323131922.png)

![](attachments/Pasted%20image%2020260323131948.png)


![](attachments/Pasted%20image%2020260323131956.png)

![](attachments/Pasted%20image%2020260323132018.png)


![](attachments/Pasted%20image%2020260323132055.png)


![](attachments/Pasted%20image%2020260323132107.png)


![](attachments/Pasted%20image%2020260323132149.png)


![](attachments/Pasted%20image%2020260323132158.png)

![](attachments/Pasted%20image%2020260323132212.png)


| Service     | Protocol | Best For                 |
| ----------- | -------- | ------------------------ |
| FSx Windows | SMB      | Windows + AD + NTFS      |
| EFS         | NFS      | Linux workloads          |
| FSx Lustre  | POSIX    | HPC workloads            |
| S3          | Object   | Storage, not file system |
|             |          |                          |
|             |          |                          |


![](attachments/Pasted%20image%2020260323132807.png)


![](attachments/Pasted%20image%2020260323132832.png)

![](attachments/Pasted%20image%2020260323132857.png)


![](attachments/Pasted%20image%2020260323132904.png)

![](attachments/Pasted%20image%2020260323133004.png)


![](attachments/Pasted%20image%2020260323132952.png)
Adds complexity

Cannot provide real-time shared file syste
![](attachments/Pasted%20image%2020260323133018.png)


![](attachments/Pasted%20image%2020260323133035.png)


| Component     | Purpose                                                |
| ------------- | ------------------------------------------------------ |
| ECS Fargate   | Run containers **without managing servers**            |
| Amazon EFS    | Shared, persistent storage for containers              |
| EBS           | Block storage → single instance, not ideal for Fargate |
| S3            | Object storage, not POSIX-compliant                    |
| Lambda / /tmp | Ephemeral storage, not persistent                      |
![](attachments/Pasted%20image%2020260323133157.png)


![](attachments/Pasted%20image%2020260323133243.png)


![](attachments/Pasted%20image%2020260323133308.png)

![](attachments/Pasted%20image%2020260323133327.png)


![](attachments/Pasted%20image%2020260323133351.png)


![](attachments/Pasted%20image%2020260323133433.png)


![](attachments/Pasted%20image%2020260323133453.png)


![](attachments/Pasted%20image%2020260323133520.png)


![](attachments/Pasted%20image%2020260323133548.png)![](attachments/Pasted%20image%2020260323133644.png)

![](attachments/Pasted%20image%2020260323133844.png)



![](attachments/Pasted%20image%2020260323133833.png)

![](attachments/Pasted%20image%2020260323133913.png)


![](attachments/Pasted%20image%2020260323133929.png)


![](attachments/Pasted%20image%2020260323134042.png)


![](attachments/Pasted%20image%2020260323134115.png)

![](attachments/Pasted%20image%2020260323134155.png)

![](attachments/Pasted%20image%2020260323134217.png)


![](attachments/Pasted%20image%2020260323134334.png)

![](attachments/Pasted%20image%2020260323134344.png)


![](attachments/Pasted%20image%2020260323134416.png)

![](attachments/Pasted%20image%2020260323135001.png)

![](attachments/Pasted%20image%2020260323135036.png)

| Component          | Purpose                                                |
| ------------------ | ------------------------------------------------------ |
| FIFO Queue `.fifo` | Enforces message ordering and exactly-once processing  |
| Throughput Limit   | 300 msgs/sec (default), 3,000 msgs/sec with batching   |
| Migration Strategy | Cannot convert; must delete and recreate queue as FIFO |


![](attachments/Pasted%20image%2020260323135106.png)

![](attachments/Pasted%20image%2020260323135128.png)

![](attachments/Pasted%20image%2020260323135155.png)

![](attachments/Pasted%20image%2020260323135216.png)

![](attachments/Pasted%20image%2020260323135243.png)

![](attachments/Pasted%20image%2020260403131822.png)


![](attachments/Pasted%20image%2020260403132444.png)

![](attachments/Pasted%20image%2020260403132431.png)

![](attachments/Pasted%20image%2020260403132502.png)


![](attachments/Pasted%20image%2020260403132524.png)


![](attachments/Pasted%20image%2020260403132524.png)![](attachments/Pasted%20image%2020260403132548.png)



![](attachments/Pasted%20image%2020260403132621.png)


![](attachments/Pasted%20image%2020260403132647.png)


![](attachments/Pasted%20image%2020260403132708.png)


![](attachments/Pasted%20image%2020260403132734.png)


![](attachments/Pasted%20image%2020260403132750.png)


![](attachments/Pasted%20image%2020260403132826.png)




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

