Let’s break down **Active Directory Connector in AWS** in a way that sticks for the exam 👇

---

# 🔌 What is Active Directory Connector?

**Active Directory Connector (AD Connector)** is a **proxy service** that allows AWS applications to use your **existing on-premises Active Directory**.

👉 It does **NOT create a directory**  
👉 It simply **forwards authentication requests**

---

# 🧠 How it works (simple flow)

1. User tries to log in to an AWS service (like WorkSpaces)
    
2. AD Connector receives the request
    
3. It forwards the request to your **on-prem AD**
    
4. On-prem AD authenticates the user
    
5. Access is granted
    

👉 So AWS is basically saying:

> “I’ll ask your company’s AD if this user is valid.”

---

# 🏗️ Key Characteristics

### ✅ What it DOES:

- Uses **existing on-prem AD**
    
- Acts as a **bridge/proxy**
    
- No need to replicate users to AWS
    
- Supports services like:
    
    - Amazon WorkSpaces
        
    - Amazon WorkDocs
        
    - Amazon WorkMail
        

---

### ❌ What it DOES NOT do:

- ❌ Does NOT store users
    
- ❌ Does NOT create a directory
    
- ❌ Does NOT support **trust relationships**
    
- ❌ Does NOT support advanced AD features (GPOs etc.)
    

---

# 🔥 When to use AD Connector?

Use it when:

- You already have an **on-prem Active Directory**
    
- You want AWS services to **authenticate using it**
    
- You **don’t want to manage a new directory in AWS**
    

---

# 🆚 Comparison (VERY IMPORTANT)

|Feature|AD Connector|Managed Microsoft AD|
|---|---|---|
|Stores users|❌ No|✅ Yes|
|Trust relationships|❌ No|✅ Yes|
|Full AD features|❌ No|✅ Yes|
|Acts as proxy|✅ Yes|❌ No|
|Use case|Existing AD only|Full cloud AD|

---

# 🧠 Exam Traps

### Trap 1:

> “Connect AWS to existing AD”

👉 Answer = **AD Connector** ✅

---

### Trap 2:

> “Need trust relationship / full AD features”

👉 Answer = **Managed Microsoft AD** ✅

---

### Trap 3:

> “Low cost AD in cloud”

👉 Answer = **Simple AD** ✅

---

# 🧩 Real-Life Analogy

- **AD Connector** = Security guard with a phone
    
- When someone comes in:
    
    - Guard calls your office → “Is this person allowed?”
        
    - Office confirms → entry granted
        

👉 Guard doesn’t store any employee data

---

# 🚀 One-Line Memory Trick

> **AD Connector = Pass-through authentication (no AD in AWS)**

---

If you want, I can give you a **quick MCQ cheat sheet for all Directory Services** — super helpful for SAA-C03.