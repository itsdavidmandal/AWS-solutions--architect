
[AWS Transit Gateway](../Notes%20-%20by%20topic/AWS%20Transit%20Gateway.md)

Here are **20 AWS SAA-C03 level practice questions on AWS Transit Gateway**, with the **correct answer shown after each question**. These questions focus on **network architecture, VPC connectivity, hybrid networking, and routing**, which are **very important topics in the SAA-C03 exam**.

---

# AWS Transit Gateway — Practice Questions (SAA-C03)

---

### 1. What is the primary purpose of **AWS Transit Gateway**?

a) To provide internet connectivity to EC2 instances  
b) To connect multiple VPCs and on-premises networks through a central hub  
c) To monitor network traffic in AWS  
d) To manage security groups

✅ **Answer:** b) To connect multiple VPCs and on-premises networks through a central hub

---

### 2. Which network architecture model does AWS Transit Gateway use?

a) Mesh network  
b) Hub-and-spoke model  
c) Ring network  
d) Star network

✅ **Answer:** b) Hub-and-spoke model

---

### 3. Which AWS networking service is commonly replaced by Transit Gateway in large architectures?

a) VPC Peering mesh architectures  
b) NAT Gateway  
c) Internet Gateway  
d) Route 53

✅ **Answer:** a) VPC Peering mesh architectures

---

### 4. Which AWS Transit Gateway feature allows connectivity to **on-premises networks**?

a) Transit Gateway VPN attachment  
b) NAT Gateway attachment  
c) Internet Gateway attachment  
d) Route 53 integration

✅ **Answer:** a) Transit Gateway VPN attachment

---

### 5. Which AWS service provides **dedicated private connectivity from on-premises networks to AWS Transit Gateway**?

a) AWS Direct Connect  
b) Amazon CloudFront  
c) AWS Global Accelerator  
d) AWS DataSync

✅ **Answer:** a) AWS Direct Connect

---

### 6. Which component connects a VPC to a Transit Gateway?

a) Transit Gateway attachment  
b) Route table association  
c) Internet Gateway  
d) NAT Gateway

✅ **Answer:** a) Transit Gateway attachment

---

### 7. Which AWS service records **API activity related to AWS Transit Gateway**?

a) AWS CloudTrail  
b) AWS Config  
c) AWS Inspector  
d) AWS GuardDuty

✅ **Answer:** a) AWS CloudTrail

---

### 8. Which AWS Transit Gateway feature allows **traffic routing control between connected networks**?

a) Transit Gateway route tables  
b) VPC route tables  
c) Security groups  
d) Network ACLs

✅ **Answer:** a) Transit Gateway route tables

---

### 9. Which AWS Transit Gateway capability enables **centralized connectivity for multiple VPCs across regions**?

a) Transit Gateway inter-region peering  
b) VPC peering  
c) NAT Gateway routing  
d) Direct Connect routing

✅ **Answer:** a) Transit Gateway inter-region peering

---

### 10. Which AWS Transit Gateway feature allows **segmentation of network traffic between different VPCs**?

a) Multiple Transit Gateway route tables  
b) Security groups  
c) Network ACLs  
d) Subnet segmentation

✅ **Answer:** a) Multiple Transit Gateway route tables

---

### 11. Which AWS networking service is best suited for **connecting two VPCs only**?

a) VPC Peering  
b) AWS Transit Gateway  
c) AWS Direct Connect  
d) AWS Global Accelerator

✅ **Answer:** a) VPC Peering

---

### 12. Which AWS Transit Gateway component defines **which VPC attachments can communicate with each other**?

a) Transit Gateway route tables  
b) VPC route tables  
c) Security groups  
d) Network ACLs

✅ **Answer:** a) Transit Gateway route tables

---

### 13. Which AWS service allows **monitoring Transit Gateway traffic metrics**?

a) Amazon CloudWatch  
b) AWS Config  
c) AWS Inspector  
d) AWS Trusted Advisor

✅ **Answer:** a) Amazon CloudWatch

---

### 14. Which AWS Transit Gateway feature enables **communication between Transit Gateways in different AWS Regions**?

a) Transit Gateway peering  
b) VPC peering  
c) Route table sharing  
d) Global routing

✅ **Answer:** a) Transit Gateway peering

---

### 15. Which AWS Transit Gateway use case is most common?

a) Connecting multiple VPCs and on-premises networks through a centralized network hub  
b) Delivering static web content globally  
c) Storing application data  
d) Managing encryption keys

✅ **Answer:** a) Connecting multiple VPCs and on-premises networks through a centralized network hub

---

### 16. Which AWS Transit Gateway feature supports **high availability across Availability Zones**?

a) Multi-AZ architecture  
b) Multi-region routing  
c) Multi-subnet routing  
d) Multi-VPC connectivity

✅ **Answer:** a) Multi-AZ architecture

---

### 17. Which AWS Transit Gateway capability simplifies **network management compared to multiple VPC peerings**?

a) Centralized routing management  
b) Distributed routing  
c) Network isolation  
d) Direct VPC connectivity

✅ **Answer:** a) Centralized routing management

---

### 18. A company has **dozens of VPCs that need to communicate with each other and with an on-premises data center**. Which service should they use?

a) AWS Transit Gateway  
b) VPC Peering  
c) AWS DataSync  
d) AWS Transfer Family

✅ **Answer:** a) AWS Transit Gateway

---

### 19. Which AWS Transit Gateway feature allows **traffic routing to specific attachments based on routing rules**?

a) Transit Gateway route tables  
b) Security groups  
c) Network ACLs  
d) VPC endpoints

✅ **Answer:** a) Transit Gateway route tables

---

### 20. Which of the following best describes **AWS Transit Gateway**?

a) A centralized networking service that connects multiple VPCs and on-premises networks using a hub-and-spoke architecture  
b) A monitoring service for AWS infrastructure  
c) A content delivery network  
d) A storage service for application backups

✅ **Answer:** a) A centralized networking service that connects multiple VPCs and on-premises networks using a hub-and-spoke architecture

---

# Key AWS Transit Gateway Concepts (SAA-C03)

|Concept|Explanation|
|---|---|
|**Hub-and-Spoke Architecture**|Centralized connectivity model|
|**Transit Gateway Attachments**|Connect VPCs, VPNs, or Direct Connect|
|**Route Tables**|Control traffic routing|
|**Inter-Region Peering**|Connect Transit Gateways across regions|
|**Centralized Network Management**|Simplifies multi-VPC architectures|

---

# Important SAA-C03 Exam Scenarios

|Scenario|Correct Solution|
|---|---|
|Connect many VPCs at scale|**AWS Transit Gateway**|
|Connect only two VPCs|**VPC Peering**|
|Dedicated on-premises connection|**AWS Direct Connect**|
|Secure internet-based connection from on-premises|**Site-to-Site VPN**|

---

If you'd like, I can also generate:

- **40 extremely tricky AWS networking scenario questions** (networking is ~30% of the SAA exam)
    
- **A complete AWS networking services comparison**
    
- **A full VPC + networking architecture cheat sheet** (which helps answer almost all networking questions in SAA-C03).
- 