
[AWS Site-to-Site VPN](../Notes%20-%20by%20topic/AWS%20Site-to-Site%20VPN.md)

Here are **20 AWS SAA-C03 level questions** focused on **AWS Site-to-Site VPN**.  
These questions cover **hybrid networking, VPN architecture, redundancy, routing, and best practices** relevant to the SAA-C03 exam.

---

# AWS Site-to-Site VPN — 20 Exam-Level Questions

### 1.

What is the primary purpose of AWS Site-to-Site VPN?

A) To connect two VPCs in the same region  
B) To securely connect an on-premises network to an AWS VPC over the internet  
C) To encrypt S3 data  
D) To provide load balancing for applications

✅ **Answer:** B  
**Explanation:** AWS Site-to-Site VPN establishes a **secure IPsec tunnel between an on-premises network and AWS**.

---

### 2.

Which protocol is used by AWS Site-to-Site VPN for secure communication?

A) TLS  
B) SSH  
C) IPsec  
D) HTTP

✅ **Answer:** C

---

### 3.

Which AWS component represents the AWS side of the VPN connection attached to a VPC?

A) Internet Gateway  
B) Virtual Private Gateway  
C) NAT Gateway  
D) Transit Gateway

✅ **Answer:** B

---

### 4.

Which device is required on the **on-premises side** of an AWS Site-to-Site VPN?

A) Customer Gateway device  
B) NAT Gateway  
C) Elastic Network Interface  
D) Internet Gateway

✅ **Answer:** A

---

### 5.

Which AWS networking component represents the **on-premises VPN device** in AWS configuration?

A) Virtual Private Gateway  
B) Customer Gateway  
C) Transit Gateway  
D) Network Load Balancer

✅ **Answer:** B

---

### 6.

Which feature provides **redundancy in AWS Site-to-Site VPN connections**?

A) Multiple VPN tunnels  
B) Multiple NAT gateways  
C) Route table replication  
D) DNS failover

✅ **Answer:** A  
Each Site-to-Site VPN connection includes **two tunnels for high availability**.

---

### 7.

Which AWS service provides a **dedicated private network connection** that can be used alongside Site-to-Site VPN?

A) AWS Direct Connect  
B) AWS Global Accelerator  
C) AWS PrivateLink  
D) AWS DataSync

✅ **Answer:** A  
**AWS Direct Connect** can provide a private connection.

---

### 8.

Which routing protocol can be used with AWS Site-to-Site VPN for dynamic routing?

A) BGP  
B) OSPF  
C) RIP  
D) EIGRP

✅ **Answer:** A

---

### 9.

Which routing configuration must be used if BGP is not supported by the customer gateway?

A) Static routing  
B) Elastic routing  
C) Dynamic routing  
D) Hybrid routing

✅ **Answer:** A

---

### 10.

Which AWS networking service allows multiple VPCs and on-premises networks to connect through a single hub?

A) VPC Peering  
B) AWS Transit Gateway  
C) NAT Gateway  
D) Internet Gateway

✅ **Answer:** B  
**AWS Transit Gateway** can integrate with Site-to-Site VPN.

---

### 11.

Which encryption standard is typically used in AWS Site-to-Site VPN tunnels?

A) AES  
B) DES  
C) RSA  
D) MD5

✅ **Answer:** A

---

### 12.

Which AWS feature allows **high availability VPN connectivity across multiple regions**?

A) VPN CloudHub  
B) Route tables  
C) Elastic IP  
D) Network ACLs

✅ **Answer:** A

---

### 13.

Which AWS service allows centralized monitoring of VPN connections?

A) Amazon CloudWatch  
B) AWS Artifact  
C) AWS Systems Manager  
D) AWS Config

✅ **Answer:** A  
Monitoring is done via **Amazon CloudWatch**.

---

### 14.

Which AWS architecture scenario best fits AWS Site-to-Site VPN?

A) Secure connection between an on-premises data center and AWS VPC  
B) Connecting mobile devices to AWS  
C) Hosting static websites  
D) Managing DNS records

✅ **Answer:** A

---

### 15.

Which AWS service provides **client-based VPN connectivity for individual users** instead of network-level VPN?

A) AWS Client VPN  
B) AWS Direct Connect  
C) AWS PrivateLink  
D) AWS Transit Gateway

✅ **Answer:** A  
This functionality is provided by **AWS Client VPN**.

---

### 16.

Which AWS component must be attached to a VPC to enable Site-to-Site VPN connectivity?

A) Virtual Private Gateway  
B) Internet Gateway  
C) NAT Gateway  
D) Elastic Network Interface

✅ **Answer:** A

---

### 17.

Which statement correctly describes traffic flow in AWS Site-to-Site VPN?

A) Traffic travels through the public internet but is encrypted  
B) Traffic travels through AWS edge locations only  
C) Traffic bypasses the internet entirely  
D) Traffic uses private fiber connections

✅ **Answer:** A

---

### 18.

Which AWS architecture approach provides the **lowest latency hybrid connectivity** compared to Site-to-Site VPN?

A) AWS Direct Connect  
B) AWS Global Accelerator  
C) AWS PrivateLink  
D) VPC Peering

✅ **Answer:** A

---

### 19.

Which AWS feature allows multiple branch offices to connect to AWS through a central VPN hub?

A) VPN CloudHub  
B) Elastic IP  
C) Security Groups  
D) Network ACLs

✅ **Answer:** A

---

### 20.

Which statement best summarizes AWS Site-to-Site VPN?

A) A managed IPsec VPN service connecting on-premises networks to AWS VPCs  
B) A service that connects VPCs internally  
C) A load balancing service  
D) A DNS routing service

✅ **Answer:** A

---

# Key SAA-C03 Concepts to Remember

### Site-to-Site VPN Components

|Component|Purpose|
|---|---|
|Customer Gateway|On-premises VPN device|
|Virtual Private Gateway|AWS side of VPN|
|VPN Tunnel|Encrypted connection|

---

### Hybrid Connectivity Options

|Service|Connectivity Type|
|---|---|
|Site-to-Site VPN|Encrypted internet VPN|
|Direct Connect|Dedicated private connection|
|Client VPN|Individual user VPN|
|Transit Gateway|Central network hub|

---

### Typical Use Cases

- Hybrid cloud connectivity
    
- Disaster recovery environments
    
- Secure branch office connections
    
- Extending corporate networks to AWS
    

---

✅ **Important SAA-C03 Exam Tip**

If a question says:

- **"connect on-premises network to AWS securely over the internet"**
    
- **"IPsec VPN tunnel between data center and AWS"**
    
- **"customer gateway and virtual private gateway"**
    

→ The answer is **AWS Site-to-Site VPN**.

---

If you'd like, I can also give you:

- **40 very tricky AWS networking scenario questions** (Site-to-Site VPN vs Direct Connect vs Transit Gateway vs PrivateLink).
    
- A **visual hybrid networking architecture cheat sheet** used by AWS Solutions Architects for the **SAA-C03 exam**.