
[AWS Direct Connect](../Notes%20-%20by%20topic/AWS%20Direct%20Connect.md)

Here are **20 AWS SAA-C03 level questions** focused on **AWS Direct Connect**.  
These questions cover **network architecture, hybrid connectivity, redundancy, routing, and best practices**.

---

# AWS Direct Connect — 20 Exam-Level Questions

### 1.

What is the primary purpose of AWS Direct Connect?

A) To connect VPCs across regions  
B) To establish a dedicated private network connection between on-premises infrastructure and AWS  
C) To encrypt internet traffic between clients and AWS  
D) To create private IP addressing within AWS

✅ **Answer:** B  
**Explanation:** AWS Direct Connect provides a **dedicated network connection** from on-premises data centers to AWS, bypassing the public internet.

---

### 2.

Which of the following is a key benefit of AWS Direct Connect compared to using a Site-to-Site VPN?

A) Automatic encryption of all traffic  
B) Lower latency and more consistent network performance  
C) No configuration required  
D) Free connectivity

✅ **Answer:** B

---

### 3.

Which protocol is used by AWS Direct Connect for routing traffic between AWS and on-premises networks?

A) OSPF  
B) BGP  
C) RIP  
D) EIGRP

✅ **Answer:** B  
**Explanation:** Direct Connect uses **Border Gateway Protocol (BGP)** to exchange routing information.

---

### 4.

Which component allows multiple connections to share a single AWS Direct Connect connection?

A) Subnets  
B) Virtual Interfaces (VIFs)  
C) NAT Gateways  
D) Transit Gateways

✅ **Answer:** B

---

### 5.

Which of the following types of **Virtual Interfaces (VIFs)** are supported by AWS Direct Connect?

A) Private VIF, Public VIF, Transit VIF  
B) Public VIF, Security VIF, Hybrid VIF  
C) Private VIF, Gateway VIF, Hybrid VIF  
D) Internet VIF, Private VIF, Gateway VIF

✅ **Answer:** A

---

### 6.

Which type of Direct Connect Virtual Interface allows access to **Amazon S3 and DynamoDB public endpoints**?

A) Private VIF  
B) Public VIF  
C) Transit VIF  
D) Gateway VIF

✅ **Answer:** B

---

### 7.

Which Virtual Interface type is used to connect on-premises networks to **multiple VPCs through AWS Transit Gateway**?

A) Public VIF  
B) Private VIF  
C) Transit VIF  
D) Direct VIF

✅ **Answer:** C

---

### 8.

Which of the following bandwidth options are available for dedicated AWS Direct Connect connections?

A) 1 Mbps, 10 Mbps, 100 Mbps  
B) 50 Mbps, 500 Mbps, 5 Gbps  
C) 1 Gbps, 10 Gbps, 100 Gbps  
D) 5 Mbps, 50 Mbps, 500 Mbps

✅ **Answer:** C

---

### 9.

A company requires **redundant connectivity** between its data center and AWS. What is the recommended architecture?

A) Single Direct Connect connection  
B) Two Direct Connect connections in the same location  
C) Two Direct Connect connections in different locations  
D) Direct Connect with no backup

✅ **Answer:** C  
**Explanation:** Best practice is to **deploy connections in different Direct Connect locations** for high availability.

---

### 10.

Which AWS service allows multiple VPCs to connect through a **single Direct Connect connection**?

A) NAT Gateway  
B) Transit Gateway  
C) Internet Gateway  
D) Network Load Balancer

✅ **Answer:** B

---

### 11.

Which Direct Connect feature allows organizations to **logically partition a physical connection**?

A) VLAN  
B) Subnet  
C) VPC Peering  
D) NAT

✅ **Answer:** A  
**Explanation:** Direct Connect uses **802.1Q VLAN tagging** to create virtual interfaces.

---

### 12.

What is the maximum number of **Private VIFs per Direct Connect connection**?

A) 10  
B) 25  
C) 50  
D) 100

✅ **Answer:** C

---

### 13.

Which AWS service allows organizations to **share a Direct Connect connection across multiple AWS accounts**?

A) AWS Resource Access Manager (RAM)  
B) AWS Organizations only  
C) AWS Control Tower  
D) AWS Config

✅ **Answer:** A

---

### 14.

Which connectivity option provides a **backup to Direct Connect in case of failure**?

A) NAT Gateway  
B) AWS Site-to-Site VPN  
C) AWS Global Accelerator  
D) VPC Peering

✅ **Answer:** B

---

### 15.

Which Direct Connect model allows customers to obtain connectivity through a **partner provider instead of a dedicated physical connection**?

A) Hosted Connection  
B) Public Connection  
C) Dedicated Connection  
D) Managed Connection

✅ **Answer:** A

---

### 16.

What is the minimum bandwidth for **Direct Connect hosted connections**?

A) 1 Mbps  
B) 50 Mbps  
C) 100 Mbps  
D) 500 Mbps

✅ **Answer:** B

---

### 17.

Which gateway type allows a **Direct Connect connection to access multiple VPCs across multiple regions**?

A) Internet Gateway  
B) Virtual Private Gateway  
C) Direct Connect Gateway  
D) Transit Gateway

✅ **Answer:** C

---

### 18.

Which encryption method is used by default in AWS Direct Connect?

A) TLS  
B) IPsec  
C) None (traffic is not encrypted by default)  
D) SSL

✅ **Answer:** C  
**Explanation:** Direct Connect provides **private connectivity but not encryption** by default. Encryption requires **VPN or application-layer encryption**.

---

### 19.

A company wants to connect its on-premises network to AWS using Direct Connect while maintaining encryption. What should they implement?

A) Direct Connect + Site-to-Site VPN  
B) Direct Connect + NAT Gateway  
C) Direct Connect + Internet Gateway  
D) Direct Connect + CloudFront

✅ **Answer:** A

---

### 20.

Which AWS service helps customers locate **Direct Connect connection facilities globally**?

A) AWS Global Infrastructure Map  
B) AWS Network Manager  
C) AWS Direct Connect Locations  
D) AWS Availability Zone Map

✅ **Answer:** C

---

✅ **Key SAA-C03 Concepts to Remember**

**Direct Connect Basics**

|Concept|Description|
|---|---|
|Dedicated Connection|Physical network connection to AWS|
|Hosted Connection|Provided through AWS partner|
|Private VIF|Access to VPC resources|
|Public VIF|Access to AWS public services|
|Transit VIF|Access to Transit Gateway|

---

**High Availability Best Practices**

- Use **multiple Direct Connect connections**
    
- Use **multiple Direct Connect locations**
    
- Implement **Direct Connect + VPN failover**
    

---

**Exam Trap**

Direct Connect **≠ encrypted connection**  
Encryption requires **VPN over Direct Connect**.

---

✅ If you want, I can also give you:

- **15 extremely tricky SAA-C03 scenario questions on Direct Connect** (the type AWS loves in the exam)
    
- A **visual architecture explanation of Direct Connect vs VPN vs Transit Gateway**
    
- A **hybrid networking cheat sheet (VPC + DX + TGW + VPN)** that makes the exam much easier.