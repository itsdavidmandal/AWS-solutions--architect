# AWS Transit Gateway — AWS SAA-C03 Detailed Study Notes

---

# 1. What the Service Is

**AWS Transit Gateway (TGW)** is a **centralized network hub that connects multiple VPCs and on-premises networks together**.

Instead of creating many **individual VPC peering connections**, Transit Gateway allows you to build a **hub-and-spoke network architecture**.

It simplifies networking across large AWS environments.

Example architecture:

```text
        On-Prem Data Center
               │
               │ VPN / Direct Connect
               ▼
          Transit Gateway
          /     |      \
        VPC1   VPC2    VPC3
```

Transit Gateway acts like a **cloud router** connecting multiple networks.

---

# 2. The Problem the Service Solves

Large AWS environments often have **many VPCs across multiple accounts**.

Connecting them directly using VPC peering becomes complex.

---

### VPC Peering Complexity

VPC peering connections grow rapidly.

Example with 5 VPCs:

```text
VPC1 ↔ VPC2
VPC1 ↔ VPC3
VPC1 ↔ VPC4
VPC2 ↔ VPC3
VPC2 ↔ VPC4
VPC3 ↔ VPC4
```

This creates a **mesh network problem**.

As VPC count grows, the number of connections increases dramatically.

---

### Route Management Challenges

Each peering connection requires manual route updates.

Managing routing becomes complicated.

---

### No Transitive Routing

VPC peering does **not support transitive routing**.

Example:

```text
VPC1 ↔ VPC2
VPC2 ↔ VPC3
```

VPC1 cannot communicate with VPC3 through VPC2.

---

### Hybrid Networking Complexity

Enterprises often connect AWS to:

- on-premises data centers
    
- branch offices
    
- multiple VPC environments
    

Managing these connections individually is inefficient.

---

AWS Transit Gateway solves these problems by providing a **central routing hub for all networks**.

---

# 3. Core Concepts and Components

---

## Transit Gateway

The **Transit Gateway** is the central network hub.

It manages routing between:

- VPCs
    
- VPN connections
    
- Direct Connect gateways
    

---

## Attachments

Networks connect to the Transit Gateway using **attachments**.

Types of attachments:

|Attachment Type|Purpose|
|---|---|
|VPC Attachment|Connect a VPC|
|VPN Attachment|Connect on-prem via VPN|
|Direct Connect Attachment|Connect private network via Direct Connect|
|Peering Attachment|Connect another Transit Gateway|

Example:

```text
VPC → TGW Attachment → Transit Gateway
```

---

## Transit Gateway Route Tables

Transit Gateway uses **route tables to control traffic flow**.

Example routes:

```text
10.0.0.0/16 → VPC1
10.1.0.0/16 → VPC2
```

Multiple route tables allow **network segmentation**.

---

## Propagation

Propagation allows **routes from attachments to automatically appear in route tables**.

Example:

```text
VPC CIDR automatically added to TGW routing table
```

---

## Association

Attachments must be **associated with a Transit Gateway route table**.

This determines how traffic flows between networks.

---

# 4. How the Service Works (Architecture Explanation)

---

### Transit Gateway Hub Architecture

```text
             On-Prem
                │
                │ VPN / DX
                ▼
         AWS Transit Gateway
        /        |        \
      VPC1     VPC2      VPC3
```

Each VPC attaches to the Transit Gateway.

Traffic flows through the TGW.

---

### Traffic Flow Example

```text
EC2 in VPC1
     │
     ▼
VPC1 Route Table
     │
     ▼
Transit Gateway
     │
     ▼
VPC2 Attachment
     │
     ▼
EC2 in VPC2
```

The TGW routes traffic between VPCs.

---

### Hybrid Cloud Architecture

```text
Corporate Network
       │
       ▼
Site-to-Site VPN
       │
       ▼
Transit Gateway
       │
   ┌───┴────┐
  VPC1    VPC2
```

This provides centralized connectivity.

---

# 5. Key Features and Capabilities

---

## Hub-and-Spoke Networking

Transit Gateway replaces complex mesh networking.

Example:

```text
Multiple VPCs → Single Hub
```

---

## Transitive Routing

Unlike VPC peering, Transit Gateway supports **transitive routing**.

Example:

```text
VPC1 → TGW → VPC2 → TGW → VPC3
```

---

## Multi-Account Support

Transit Gateway can connect VPCs across **multiple AWS accounts**.

---

## Integration with Direct Connect

Supports **private connectivity from on-premises networks**.

---

## High Scalability

Transit Gateway supports **thousands of VPC attachments**.

---

## Network Segmentation

Multiple route tables allow:

- network isolation
    
- security segmentation
    

---

# 6. Real Architecture Examples

---

## Example 1 — Enterprise Multi-VPC Architecture

```text
             Transit Gateway
            /      |       \
         VPC-A   VPC-B   VPC-C
```

Used in large enterprise AWS environments.

---

## Example 2 — Hybrid Cloud Network

```text
On-Prem Data Center
       │
       ▼
Direct Connect
       │
       ▼
Transit Gateway
       │
     VPCs
```

Connects corporate infrastructure to AWS.

---

## Example 3 — Multi-Account Networking

```text
Account A → VPC-A
Account B → VPC-B
Account C → VPC-C
       │
       ▼
Transit Gateway
```

Allows centralized networking across accounts.

---

# 7. Service Comparisons

---

## Transit Gateway vs VPC Peering

|Feature|Transit Gateway|VPC Peering|
|---|---|---|
|Architecture|Hub-and-spoke|Mesh|
|Transitive routing|Yes|No|
|Scalability|Very high|Limited|
|Route management|Centralized|Distributed|

---

## Transit Gateway vs AWS PrivateLink

|Feature|Transit Gateway|PrivateLink|
|---|---|---|
|Network connectivity|Full network|Service access|
|Routing|Yes|No|
|Use case|VPC-to-VPC networking|access to specific service|

---

## Transit Gateway vs VPN Gateway

|Feature|Transit Gateway|VPN Gateway|
|---|---|---|
|Connect multiple VPCs|Yes|No|
|Hybrid networking|Yes|Yes|
|Scalability|Higher|Limited|

---

# 8. Security Model

---

## VPC Isolation

Each VPC maintains isolation unless routes allow communication.

---

## Security Groups

Traffic inside VPCs is controlled by security groups.

---

## Network ACLs

Additional layer of network control.

---

## Route Table Segmentation

Transit Gateway route tables allow network segmentation.

Example:

```text
Dev VPC cannot access Production VPC
```

---

## IAM Controls

IAM policies control:

- creation of attachments
    
- route table modifications
    

---

# 9. Scaling and Performance Characteristics

---

## Massive Scalability

Transit Gateway supports:

```text
5000+ VPC attachments
```

---

## High Bandwidth

Each VPC attachment supports **tens of Gbps throughput**.

---

## High Availability

Transit Gateway is deployed across multiple **Availability Zones**.

---

## Automatic Scaling

AWS manages scaling internally.

---

# 10. When to Use the Service

Use Transit Gateway when:

- connecting multiple VPCs
    
- building hub-and-spoke networks
    
- connecting AWS to on-premises networks
    
- managing large enterprise networks
    

Examples:

- multi-account environments
    
- hybrid cloud networking
    
- enterprise cloud infrastructure
    

---

# 11. When NOT to Use the Service

Do not use Transit Gateway when:

|Scenario|Better Service|
|---|---|
|connecting two VPCs only|VPC Peering|
|exposing a service privately|PrivateLink|
|single VPC network|no TGW needed|

---

# 12. Exam Triggers (Important for AWS SAA)

Key phrases indicating **Transit Gateway**:

- "connect multiple VPCs"
    
- "hub-and-spoke network architecture"
    
- "centralized VPC connectivity"
    
- "transitive routing between VPCs"
    
- "connect AWS VPCs with on-premises networks"
    

---

# 13. Common Exam Scenarios

---

### Scenario 1

A company has **20 VPCs across multiple AWS accounts that need to communicate with each other**.

Correct answer:

**AWS Transit Gateway**

---

### Scenario 2

An enterprise wants a **central networking hub connecting VPCs and on-premises networks**.

Correct answer:

**Transit Gateway**

---

### Scenario 3

An architecture needs **transitive routing between VPCs**.

Correct answer:

**Transit Gateway**

---

# 14. Common Exam Traps

---

### Trap 1 — Choosing VPC Peering

Peering does not support **transitive routing** and becomes complex at scale.

---

### Trap 2 — Choosing PrivateLink

PrivateLink connects to a **specific service**, not entire VPC networks.

---

### Trap 3 — Using VPN for VPC-to-VPC

VPN is slower and unnecessary inside AWS.

---

# 15. Memory Trick

Think:

```text
Transit Gateway = Cloud Router for VPCs
```

or

```text
Many VPCs → One Network Hub
```

---

# 16. Final Architect-Level Summary

AWS Transit Gateway is a **highly scalable centralized networking hub that simplifies connectivity between multiple VPCs and on-premises networks**.

By enabling **hub-and-spoke architectures with transitive routing**, it eliminates the complexity of large-scale VPC peering meshes and provides a clean, scalable network topology.

From a cloud architect perspective, Transit Gateway is the **preferred solution for enterprise networking in AWS**, particularly for **multi-account environments, hybrid cloud architectures, and large-scale VPC connectivity**.