## 🖥️ EC2: Stop vs Terminate Instances (and related concepts)

In **Amazon EC2**, understanding the difference between **stop** and **terminate** is critical for both exams and real architecture decisions.

---

# 🛑 Stop vs ❌ Terminate

## 🔹 Stop Instance

👉 What happens:

- Instance is **shut down (powered off)**
    
- You are **not billed for compute**
    
- The instance can be **started again**
    

### Key Points:

- ✔ Instance ID remains the same
    
- ✔ Data on **EBS volumes persists**
    
- ✔ Private IP may change (unless configured)
    
- ❌ Public IP is lost (unless using Elastic IP)
    
- ✔ You can restart later
    

👉 Think of it as:

> “Pause the server, keep everything safe.”

---

## 🔻 Terminate Instance

👉 What happens:

- Instance is **permanently deleted**
    

### Key Points:

- ❌ Instance cannot be restarted
    
- ❌ Instance ID is gone forever
    
- ❌ Root EBS volume is deleted (by default)
    
- ❌ Public & private IPs are released
    
- ✔ Only retained if you explicitly configured EBS to persist
    

👉 Think of it as:

> “Delete the server completely.”

---

# ⚖️ Side-by-Side Comparison

|Feature|Stop|Terminate|
|---|---|---|
|State|Stopped|Deleted|
|Can restart|✅ Yes|❌ No|
|Billing (compute)|❌ No|❌ No|
|EBS data|✅ Preserved|❌ Deleted (by default)|
|Instance ID|Retained|Removed|
|IP address|Changes|Released|

---

# 💾 What Happens to Storage?

- **EBS-backed instances**:
    
    - Stop → volume remains
        
    - Terminate → volume usually deleted (unless “Delete on Termination” is disabled)
        
- **Instance store-backed instances**:
    
    - Data is lost on stop/terminate
        

---

# 🧠 Related Concepts You Should Know

## 1. Reboot Instance

- Instance restarts (like OS reboot)
    
- No IP change
    
- No data loss
    

---

## 2. Hibernate Instance

- Saves RAM state to disk
    
- Resumes faster than stop
    
- Useful for long-running applications
    

---

## 3. Elastic IP

- Static public IP
    
- Can be attached/detached across instances
    
- Prevents IP change on stop/start
    

---

## 🧪 Real-Life Example

👉 You have a development EC2 instance:

- End of day → **Stop instance**
    
- Project completed → **Terminate instance**
    

---

# 🎯 Exam Traps

### ❓ “Which action preserves data but stops billing?”

✅ Stop instance

### ❓ “Which action permanently deletes the instance?”

✅ Terminate instance

### ❓ “What happens to EBS volume on termination?”

👉 Depends on:

- Default: deleted
    
- Can be configured to persist
    

---

# 🔥 One-Line Summary

> Stopping an EC2 instance powers it off while preserving its data for later use, whereas terminating an instance permanently deletes it and its associated resources.

---

If you want, I can next give you:  
✅ A **visual lifecycle diagram of EC2 states**  
✅ Common **SAA exam trick questions on EC2 lifecycle**  
✅ Deep dive into **EBS delete-on-termination behavior**