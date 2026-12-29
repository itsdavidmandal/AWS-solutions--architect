
---

# Bastion Host (AWS)

## What is a Bastion Host?

A **Bastion Host** is a **special-purpose EC2 instance** used to **securely access private resources** (EC2, RDS, internal services) inside a VPC.

It acts as a **controlled entry point** for administrative access.

---

## Why Bastion Hosts Are Used

- Secure **SSH (Linux)** or **RDP (Windows)** access
    
- Prevent exposing private EC2 instances to the internet
    
- Enforce **least privilege access**
    
- Centralize auditing and logging
    

---

## Typical Architecture (VERY IMPORTANT)

```
Internet
   |
[Bastion Host]  -->  [Private EC2 / RDS]
(Public Subnet)      (Private Subnet)
```

### Key Placement Rules

- Bastion Host:
    
    - **Public Subnet**
        
    - Has **public IP / Elastic IP**
        
- Target EC2:
    
    - **Private Subnet**
        
    - No public IP
        

---

## Security Configuration (Exam Gold)

### Security Group Rules

**Bastion Host SG**

- Inbound:
    
    - SSH (22) or RDP (3389)
        
    - From **your IP only** (NOT 0.0.0.0/0 in exams)
        
- Outbound:
    
    - Allow access to private subnet
        

**Private EC2 SG**

- Inbound:
    
    - SSH/RDP **only from Bastion SG**
        
- No internet access
    

---

## Authentication Best Practices

- Use **SSH key pairs** (Linux)
    
- Use **IAM + Session Manager** (preferred modern approach)
    
- Avoid password-based logins
    

---

## Bastion Host vs AWS Systems Manager Session Manager (IMPORTANT)

|Feature|Bastion Host|Session Manager|
|---|---|---|
|Requires public IP|Yes|No|
|Requires inbound SSH|Yes|No|
|Auditing|Limited|Full (CloudTrail + logs)|
|Recommended by AWS|❌ Legacy|✅ Preferred|

👉 **AWS strongly recommends Session Manager over bastion hosts** for new architectures.

---

## High Availability (Rare but Exam-Relevant)

- Use **Auto Scaling Group**
    
- Place behind **Network Load Balancer**
    
- Use **Elastic IP mapping**
    
- Typically not required unless explicitly stated
    

---

## Logging & Monitoring

- Enable:
    
    - CloudWatch Logs
        
    - VPC Flow Logs
        
    - OS-level logging
        
- SSH session recording if required
    

---

## Cost Consideration

- Runs on EC2 → you pay for instance uptime
    
- Usually a **small instance (t3.micro)**
    

---

# 🔥 HOW BASTION HOST IS ASKED IN EXAMS

### ✅ If the question says:

**“Secure SSH access to EC2 instances in a private subnet”**  
➡️ **Bastion Host**

---

### ✅ If the question says:

**“Single entry point for administrators to access private resources”**  
➡️ **Bastion Host**

---

### ❌ If the question says:

**“No public IPs, no inbound ports, full audit logging”**  
➡️ **Session Manager (NOT Bastion Host)**

---

### ❌ If the question says:

**“Application access for users”**  
➡️ **Load Balancer / API Gateway (NOT Bastion)**

---

## Common Exam Traps 🚨

- ❌ Opening SSH from `0.0.0.0/0`
    
- ❌ Placing bastion host in a private subnet
    
- ❌ Confusing bastion host with NAT Gateway
    
- ❌ Using bastion host when Session Manager is clearly better
    

---

## One-Line Memory Trick 🧠

> **“Admin access → Bastion | No inbound ports → Session Manager”**

---

## SAA-C03 Exam Tip 🎯

AWS increasingly tests:

> “How can you access private EC2 instances **without exposing them to the internet**?”

Correct answer is often:  
➡️ **AWS Systems Manager Session Manager**,  
NOT a bastion host.

---

