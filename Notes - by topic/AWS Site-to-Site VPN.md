# AWS Site-to-Site VPN

---

# 1. What the Service Is

**AWS Site-to-Site VPN** is a **managed VPN service that securely connects an on-premises network (or another cloud network) to an Amazon VPC over the internet using encrypted tunnels**.

It uses **IPsec (Internet Protocol Security)** to create encrypted connections between:

- **On-premises data centers**
    
- **Branch offices**
    
- **Other cloud environments**
    

and **AWS VPC networks**.

The connection is established between:

- a **Customer Gateway (CGW)** — your on-premise VPN device
    
- a **Virtual Private Gateway (VGW)** or **Transit Gateway (TGW)** in AWS
    

Key idea:

**Site-to-Site VPN extends your private network into AWS securely.**

---

# 2. The Problem the Service Solves

Organizations migrating to AWS often operate **existing on-premise infrastructure**.

Common challenges:

|Problem|Explanation|
|---|---|
|Hybrid infrastructure|Applications run both on-prem and in cloud|
|Secure connectivity|Public internet traffic must be encrypted|
|Gradual migration|Systems cannot move to cloud instantly|
|Private resource access|On-prem systems need access to VPC resources|
|Disaster recovery|Backup environments in AWS|

AWS Site-to-Site VPN solves these problems by creating **secure encrypted tunnels over the internet between on-prem networks and AWS VPCs**.

This enables **hybrid cloud architectures**.

---

# 3. Core Concepts and Components

### Customer Gateway (CGW)

A **Customer Gateway** represents the **on-premise VPN device or firewall**.

Examples:

- Cisco routers
    
- Fortinet firewalls
    
- Palo Alto firewalls
    
- Software VPN appliances
    

---

### Virtual Private Gateway (VGW)

The **Virtual Private Gateway** is the AWS-side VPN endpoint attached to a VPC.

Architecture:

```text
On-Prem Router (Customer Gateway)
            │
      Internet
            │
Virtual Private Gateway (AWS)
            │
          VPC
```

---

### VPN Tunnels

Site-to-Site VPN automatically creates **two redundant tunnels**.

```text
Customer Gateway
      │
 ┌────┴─────┐
Tunnel 1  Tunnel 2
      │
Virtual Private Gateway
```

Purpose:

- High availability
    
- Failover support
    

---

### IPsec Encryption

Site-to-Site VPN uses **IPsec encryption** to protect traffic.

Security features include:

- encryption
    
- authentication
    
- integrity verification
    

---

### Routing Options

Site-to-Site VPN supports two routing modes.

|Routing Type|Description|
|---|---|
|Static routing|Manually defined routes|
|Dynamic routing|Uses BGP protocol|

Dynamic routing using **BGP** is preferred.

---

# 4. How the Service Works (Architecture Explanation)

### VPN Connection Architecture

```text
On-Prem Data Center
        │
Customer Gateway
        │
Encrypted VPN Tunnel
        │
Virtual Private Gateway
        │
Amazon VPC
        │
EC2 Instances
```

---

### Traffic Flow Example

1. On-prem application sends request to AWS resource.
    
2. Traffic goes through **customer gateway**.
    
3. Data is encrypted using **IPsec**.
    
4. Encrypted packets travel through the internet.
    
5. AWS **Virtual Private Gateway** decrypts packets.
    
6. Traffic enters **VPC resources**.
    

---

### High Availability

Two tunnels ensure failover.

```text
Primary Tunnel → Active
Secondary Tunnel → Standby
```

If primary tunnel fails, traffic switches automatically.

---

# 5. Key Features and Capabilities

### 1. Secure Encrypted Connectivity

All traffic is encrypted using **IPsec VPN**.

---

### 2. Hybrid Cloud Networking

Allows integration between:

- on-prem data centers
    
- AWS VPC environments
    

---

### 3. Automatic Failover

Two VPN tunnels ensure high availability.

---

### 4. Dynamic Routing (BGP)

Supports automatic route propagation.

---

### 5. Integration with Transit Gateway

Site-to-Site VPN can connect to **AWS Transit Gateway**.

This allows connectivity to **multiple VPCs**.

---

### 6. Quick Deployment

VPN connections can be established in minutes.

---

# 6. Real Architecture Examples

---

## Example 1 — Hybrid Cloud Architecture

```text
Corporate Data Center
        │
Customer Gateway
        │
Site-to-Site VPN
        │
Virtual Private Gateway
        │
Amazon VPC
        │
Application Servers
```

Purpose:

Hybrid workloads across cloud and on-prem.

---

## Example 2 — Disaster Recovery

```text
Primary Data Center
        │
Site-to-Site VPN
        │
AWS VPC
        │
Backup Infrastructure
```

AWS acts as **disaster recovery site**.

---

## Example 3 — Multi-VPC Connectivity

```text
On-Prem Network
       │
Customer Gateway
       │
VPN
       │
Transit Gateway
       │
Multiple VPCs
```

Allows one VPN to connect **many VPCs**.

---

# 7. Service Comparisons

### Site-to-Site VPN vs Client VPN

|Feature|Site-to-Site VPN|Client VPN|
|---|---|---|
|Connection type|Network-to-network|User-to-network|
|Users|Entire networks|Individual users|
|Use case|Hybrid infrastructure|Remote workforce|

---

### Site-to-Site VPN vs AWS Direct Connect

|Feature|Site-to-Site VPN|Direct Connect|
|---|---|---|
|Network|Public internet|Dedicated private link|
|Latency|Higher|Lower|
|Bandwidth|Limited|High|
|Cost|Lower|Higher|

Rule:

- **VPN → quick and inexpensive**
    
- **Direct Connect → high performance**
    

---

### VGW vs Transit Gateway

|Feature|VGW|Transit Gateway|
|---|---|---|
|VPC connections|Single VPC|Multiple VPCs|
|Scalability|Limited|High|
|Enterprise networks|Not ideal|Preferred|

---

# 8. Security Model

### Encryption

Site-to-Site VPN uses **IPsec encryption**.

Security guarantees:

- confidentiality
    
- integrity
    
- authentication
    

---

### Authentication

VPN endpoints authenticate using:

- pre-shared keys
    
- certificates
    

---

### IAM

IAM controls who can:

- create VPN connections
    
- modify VPN configurations
    

---

### Network Security

VPN integrates with:

- security groups
    
- network ACLs
    
- route tables
    

---

# 9. Scaling and Performance Characteristics

Site-to-Site VPN performance depends on:

|Factor|Impact|
|---|---|
|Internet bandwidth|Affects throughput|
|VPN device capacity|On-prem device limits|
|Encryption overhead|Reduces speed|

Typical throughput:

~ **1.25 Gbps per tunnel**

For higher bandwidth, AWS recommends **Direct Connect**.

---

# 10. When to Use the Service

Use Site-to-Site VPN when you need:

- hybrid cloud connectivity
    
- secure encrypted communication
    
- quick connection between on-prem and AWS
    
- disaster recovery connectivity
    
- branch office connectivity
    

Typical use cases:

- enterprise hybrid cloud
    
- migration to AWS
    
- secure network extension
    

---

# 11. When NOT to Use the Service

Do not use Site-to-Site VPN when:

|Scenario|Better Service|
|---|---|
|High bandwidth low latency connection|AWS Direct Connect|
|Remote employee access|AWS Client VPN|
|Private service access|AWS PrivateLink|

---

# 12. Exam Triggers (Important for AWS SAA Exam)

Key phrases:

- "connect on-premises data center to AWS"
    
- "hybrid cloud networking"
    
- "IPsec encrypted tunnel"
    
- "secure connection over internet"
    
- "VPN connection to VPC"
    

These strongly indicate **AWS Site-to-Site VPN**.

---

# 13. Common Exam Scenarios

### Scenario 1

Requirement:

> Company needs to connect its **on-premise network to AWS VPC securely over the internet**.

Solution:

**Site-to-Site VPN**

---

### Scenario 2

Requirement:

> Organization needs **quick hybrid connectivity while waiting for Direct Connect installation**.

Solution:

**Site-to-Site VPN**

---

### Scenario 3

Requirement:

> Branch office network must access AWS resources securely.

Solution:

**Site-to-Site VPN**

---

# 14. Common Exam Traps

### Trap 1

Choosing **Direct Connect instead of VPN**.

Direct Connect is used when **dedicated private network required**.

---

### Trap 2

Confusing **Client VPN vs Site-to-Site VPN**.

Client VPN is for **individual users**.

Site-to-Site VPN is for **entire networks**.

---

### Trap 3

Forgetting about **two VPN tunnels**.

AWS automatically creates **two tunnels for redundancy**.

---

# 15. Memory Trick

Think:

```text
Site-to-Site VPN = Office network to AWS network
```

Mnemonic:

**Network ↔ Network VPN**

---

# 16. Final Architect-Level Summary

AWS Site-to-Site VPN enables secure **network-to-network connectivity between on-premise infrastructure and AWS VPC environments** using encrypted IPsec tunnels over the public internet.

It is a key building block for **hybrid cloud architectures**, enabling organizations to extend their private networks into AWS securely.

From a cloud architect perspective, Site-to-Site VPN is used for:

- hybrid infrastructure connectivity
    
- secure branch office networking
    
- disaster recovery connections
    
- migration from on-premise systems to AWS
    

In enterprise architectures, Site-to-Site VPN is often combined with:

- **AWS Transit Gateway**
    
- **AWS Direct Connect**
    
- **VPC networking**
    

to build scalable and secure **hybrid cloud networking environments**.