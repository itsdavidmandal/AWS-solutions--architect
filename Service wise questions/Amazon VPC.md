[Amazon VPC](../Notes%20-%20by%20topic/Amazon%20VPC.md)


Here are **20 AWS SAA-C03 level practice questions on Amazon VPC**, with the **correct answer shown after each question**. These questions cover **network architecture, routing, security, connectivity, and best practices**, which are **heavily tested in the SAA-C03 exam**.

---

# Amazon VPC — Practice Questions (SAA-C03)

---

### 1. What is the primary purpose of **Amazon VPC**?

a) To store application data  
b) To provide a logically isolated virtual network in AWS  
c) To monitor application logs  
d) To manage AWS billing

✅ **Answer:** b) To provide a logically isolated virtual network in AWS

---

### 2. Which component allows **instances in a public subnet to access the internet**?

a) NAT Gateway  
b) Internet Gateway  
c) Transit Gateway  
d) VPC Endpoint

✅ **Answer:** b) Internet Gateway

---

### 3. Which component allows **instances in a private subnet to access the internet without being directly exposed**?

a) Internet Gateway  
b) NAT Gateway  
c) VPC Peering  
d) Security Group

✅ **Answer:** b) NAT Gateway

---

### 4. Which Amazon VPC feature allows **private communication between VPCs**?

a) VPC Peering  
b) Internet Gateway  
c) NAT Gateway  
d) Route 53

✅ **Answer:** a) VPC Peering

---

### 5. Which AWS service connects **multiple VPCs and on-premises networks using a central hub**?

a) AWS Transit Gateway  
b) VPC Peering  
c) Internet Gateway  
d) NAT Gateway

✅ **Answer:** a) AWS Transit Gateway

---

### 6. Which VPC component controls **inbound and outbound traffic at the instance level**?

a) Security Groups  
b) Network ACLs  
c) Route Tables  
d) Internet Gateway

✅ **Answer:** a) Security Groups

---

### 7. Which VPC component acts as a **stateless firewall at the subnet level**?

a) Security Groups  
b) Network ACLs  
c) Internet Gateway  
d) NAT Gateway

✅ **Answer:** b) Network ACLs

---

### 8. Which VPC feature allows **private access to AWS services without using the internet**?

a) VPC Peering  
b) VPC Endpoint  
c) Internet Gateway  
d) NAT Gateway

✅ **Answer:** b) VPC Endpoint

---

### 9. Which VPC component determines **how network traffic is directed**?

a) Route Tables  
b) Security Groups  
c) Network ACLs  
d) Internet Gateway

✅ **Answer:** a) Route Tables

---

### 10. What is the **default number of subnets allowed per VPC (soft limit)**?

a) 50  
b) 100  
c) 200  
d) 500

✅ **Answer:** c) 200

---

### 11. Which AWS service records **VPC network traffic information for monitoring and troubleshooting**?

a) VPC Flow Logs  
b) AWS CloudTrail  
c) AWS Config  
d) Amazon CloudWatch

✅ **Answer:** a) VPC Flow Logs

---

### 12. Which VPC feature allows **secure connectivity between an on-premises network and AWS over the internet**?

a) Site-to-Site VPN  
b) AWS Direct Connect  
c) VPC Peering  
d) NAT Gateway

✅ **Answer:** a) Site-to-Site VPN

---

### 13. Which AWS service provides **dedicated private connectivity between an on-premises data center and AWS**?

a) AWS Direct Connect  
b) AWS Client VPN  
c) VPC Peering  
d) AWS Global Accelerator

✅ **Answer:** a) AWS Direct Connect

---

### 14. Which VPC feature allows **communication between EC2 instances within the same VPC without using the internet**?

a) Private IP addressing  
b) Internet Gateway  
c) NAT Gateway  
d) Route 53

✅ **Answer:** a) Private IP addressing

---

### 15. What is the **CIDR block size range** allowed for an Amazon VPC?

a) /8 to /32  
b) /16 to /28  
c) /12 to /28  
d) /10 to /30

✅ **Answer:** b) /16 to /28

---

### 16. Which VPC feature allows **communication between resources in different VPCs within the same AWS account**?

a) VPC Peering  
b) NAT Gateway  
c) Internet Gateway  
d) Route Tables

✅ **Answer:** a) VPC Peering

---

### 17. Which AWS service allows **private connectivity to Amazon S3 without using the internet**?

a) Gateway VPC Endpoint  
b) NAT Gateway  
c) Internet Gateway  
d) VPC Peering

✅ **Answer:** a) Gateway VPC Endpoint

---

### 18. Which VPC feature allows **traffic monitoring and analysis for security purposes**?

a) VPC Flow Logs  
b) CloudWatch Logs  
c) CloudTrail  
d) AWS Config

✅ **Answer:** a) VPC Flow Logs

---

### 19. Which VPC architecture is recommended for **high availability across multiple Availability Zones**?

a) Single subnet architecture  
b) Multi-AZ subnet architecture  
c) Single EC2 architecture  
d) Public-only architecture

✅ **Answer:** b) Multi-AZ subnet architecture

---

### 20. Which of the following best describes **Amazon VPC**?

a) A logically isolated network where AWS resources can be launched and managed securely  
b) A monitoring service for AWS infrastructure  
c) A storage service for application data  
d) A database service for analytics workloads

✅ **Answer:** a) A logically isolated network where AWS resources can be launched and managed securely

---

# Key Amazon VPC Concepts (SAA-C03)

|Component|Purpose|
|---|---|
|**Subnets**|Segment VPC into smaller networks|
|**Internet Gateway**|Enables internet access|
|**NAT Gateway**|Internet access for private subnets|
|**Security Groups**|Stateful firewall for instances|
|**Network ACLs**|Stateless firewall for subnets|
|**Route Tables**|Define traffic routing|
|**VPC Peering**|Connect VPCs|
|**VPC Endpoints**|Private access to AWS services|
|**Transit Gateway**|Connect multiple VPCs and networks|

---

# Important SAA-C03 Exam Scenarios

|Scenario|Correct Solution|
|---|---|
|Private instances need internet access|**NAT Gateway**|
|Public internet access for instances|**Internet Gateway**|
|Private access to S3 from VPC|**Gateway VPC Endpoint**|
|Connect multiple VPCs at scale|**Transit Gateway**|
|Secure connection from on-premises|**Site-to-Site VPN or Direct Connect**|

---

If you'd like, I can also generate:

- **40 very tricky Amazon VPC scenario questions** (this is the **#1 most tested service in SAA-C03**)
    
- **A full AWS networking comparison chart**
    
- **A complete VPC architecture cheat sheet** (almost guarantees correct networking answers in the exam).