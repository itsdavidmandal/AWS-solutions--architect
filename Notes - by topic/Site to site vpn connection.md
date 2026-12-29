
# 🔐 **AWS Site-to-Site VPN**

**AWS Site-to-Site VPN** is a **secure connection between your on-premises network (or branch office) and AWS VPC** over the **public Internet**, using **IPSec tunnels**.

> Think: **“Encrypted VPN over the Internet to connect your data center to AWS securely.”**

---

## 🔹 Key Features

- **IPSec VPN tunnels** → Encrypted communication
    
- **Redundancy** → Two tunnels per VPN connection for high availability
    
- **Integration** → Connects on-premises network to **AWS VPC** via **Virtual Private Gateway (VGW)**
    
- **Static or Dynamic Routing** → BGP support for automatic route propagation
    
- **Monitoring & Logging** → CloudWatch metrics for VPN status, tunnels, and traffic
    
- **Supports Multiple VPN Connections** → Multiple sites can connect to one VPC
    

---

## 🔹 Architecture Components

|Component|Role|
|---|---|
|**Customer Gateway (CGW)**|On-premises device or software VPN endpoint|
|**Virtual Private Gateway (VGW)**|AWS VPC VPN endpoint|
|**IPSec Tunnel**|Encrypted connection between CGW and VGW|
|**BGP / Static Routing**|Route traffic dynamically or manually|
|**CloudWatch Metrics**|Monitor VPN status, tunnel health, and traffic|

---

## 🔹 Use Cases

- Hybrid cloud architecture → extend on-premises network to AWS
    
- Disaster recovery → replicate data securely to AWS
    
- Secure access to AWS resources without public Internet exposure
    
- Multi-site connectivity → branch offices connect to AWS VPC
    

---

## 🔹 Security

- **Encryption** → AES-256 or AES-128 encryption for data in transit
    
- **Integrity checks** → SHA-1 or SHA-2 hashing for data integrity
    
- **Authentication** → Pre-shared keys for VPN tunnels
    
- **Redundancy** → Two tunnels per connection to ensure availability
    

---

## 🔹 Exam Focus / Probable Question Scenarios

- **Scenario 1:** “Connect on-premises network to AWS VPC securely over the Internet” → **Site-to-Site VPN**
    
- **Scenario 2:** “Need highly available VPN connection” → **Two IPSec tunnels per VPN connection**
    
- **Scenario 3:** “Use dynamic routing for automatic route propagation” → **BGP routing**
    
- **Scenario 4:** “Hybrid cloud DR solution” → **VPN to VPC + Direct Connect optional**
    
- **Scenario 5:** “Monitor VPN tunnel health and traffic” → **CloudWatch VPN metrics**
    

---

## 🔹 One-Line Summary

> **AWS Site-to-Site VPN provides secure, encrypted connectivity between on-premises networks and AWS VPCs over the public Internet, with redundancy and optional dynamic routing.**

---

If you want, I can next **create a combined cheat sheet for AWS hybrid connectivity services** (Site-to-Site VPN, Client VPN, Direct Connect, Transit Gateway VPN) with **exam triggers and scenarios**, which is extremely handy for SAA-C03.

Do you want me to make that?