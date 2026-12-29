In AWS, **ENI** stands for **Elastic Network Interface**.

---

### 🔹 What is an ENI?

An **Elastic Network Interface (ENI)** is basically a **virtual network card** that you can attach to an EC2 instance inside a VPC.

Think of it like this:

> Your EC2 instance = computer  
> ENI = network adapter (like Ethernet/Wi-Fi card)

---

### 🔹 Key Features of ENIs

1. **Private IP Address**
    
    - Each ENI has a primary private IP
        
    - Can also have multiple secondary IPs
        
2. **Elastic IP (Optional)**
    
    - You can associate a public Elastic IP to it
        
3. **MAC Address**
    
    - Each ENI has a unique MAC address
        
4. **Security Groups**
    
    - You can assign different security groups per ENI
        
5. **Attach/Detach Capability**
    
    - You can detach an ENI from one instance and attach it to another (same AZ)
        

---

### 🔹 Why ENIs are Useful

#### ✅ 1. Failover / High Availability

You can move an ENI from a failed instance to another instance quickly.

#### ✅ 2. Multiple Network Interfaces

An EC2 instance can have multiple ENIs:

- One for public traffic
    
- One for private/internal traffic
    

#### ✅ 3. Traffic Segmentation

Different ENIs = different security groups = better control.

---

### 🔹 Example

Let’s say:

- You have an app server
    
- You attach:
    
    - **ENI-1** → Public traffic (web users)
        
    - **ENI-2** → Private traffic (database communication)
        

---

### 🔹 Important Exam Points (AWS SAA-C03 🔥)

- ENI is **bound to an Availability Zone**
    
- Can be **moved between instances** (within same AZ)
    
- Supports **multiple IP addresses**
    
- Used in **network failover scenarios**
    

---

### 🔹 Quick Memory Trick

> ENI = **Portable network identity for EC2**

---

If you want, I can give you **real exam-style questions on ENIs** or compare it with things like **NAT Gateway / Load Balancer networking** 👍




 

Standee ko check garaune 
Certificate check garaune 
Tv ra standee ko aspect ratio k hoo 

Voucher wala 
Winners post edit 

gift order garne 

Lights ko lagi kura garne 

Verify that message garnu bhayo 

Collab ko lagi mail garne 

College mail : 
- Funding for project 
- 