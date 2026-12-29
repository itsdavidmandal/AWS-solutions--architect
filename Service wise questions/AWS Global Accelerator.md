[Global accelerator](../Notes%20-%20by%20topic/Global%20accelerator.md)



Here are **20 AWS SAA-C03 level practice questions on AWS Global Accelerator**, with the **correct answer shown after each question**. These questions focus on **network optimization, global routing, high availability, and architecture**, which are important concepts for the **SAA-C03 exam**.

---

# AWS Global Accelerator — Practice Questions (SAA-C03)

---

### 1. What is the primary purpose of **AWS Global Accelerator**?

a) To store global data replicas  
b) To improve application availability and performance using the AWS global network  
c) To manage DNS records  
d) To encrypt internet traffic

✅ **Answer:** b) To improve application availability and performance using the AWS global network

---

### 2. AWS Global Accelerator provides users with how many **static anycast IP addresses**?

a) One  
b) Two  
c) Four  
d) Eight

✅ **Answer:** b) Two

---

### 3. Which AWS network infrastructure does Global Accelerator use to route traffic?

a) Public internet routing  
b) AWS global edge network  
c) Local VPC routing  
d) Private subnets

✅ **Answer:** b) AWS global edge network

---

### 4. Which AWS service is primarily used for **DNS-based routing**, unlike Global Accelerator?

a) Amazon Route 53  
b) Amazon CloudFront  
c) AWS Direct Connect  
d) AWS Transit Gateway

✅ **Answer:** a) Amazon Route 53

---

### 5. AWS Global Accelerator operates at which **network layer**?

a) Layer 3 (Network layer)  
b) Layer 4 (Transport layer)  
c) Layer 7 (Application layer)  
d) Layer 2 (Data link layer)

✅ **Answer:** b) Layer 4 (Transport layer)

---

### 6. Which AWS resources can be used as **endpoints for Global Accelerator**?

a) Application Load Balancers  
b) Network Load Balancers  
c) EC2 instances  
d) All of the above

✅ **Answer:** d) All of the above

---

### 7. Which AWS service is best suited for **content caching and CDN functionality**?

a) AWS Global Accelerator  
b) Amazon CloudFront  
c) Amazon Route 53  
d) AWS Direct Connect

✅ **Answer:** b) Amazon CloudFront

---

### 8. Which AWS Global Accelerator feature allows traffic to automatically fail over to healthy endpoints?

a) Health checks  
b) Traffic routing policies  
c) Endpoint groups  
d) Load balancer rules

✅ **Answer:** a) Health checks

---

### 9. Which AWS service records API activity related to AWS Global Accelerator?

a) AWS CloudTrail  
b) AWS Config  
c) AWS GuardDuty  
d) AWS Inspector

✅ **Answer:** a) AWS CloudTrail

---

### 10. Which AWS Global Accelerator component groups endpoints within a specific region?

a) Endpoint group  
b) Accelerator group  
c) Routing group  
d) Region group

✅ **Answer:** a) Endpoint group

---

### 11. Which AWS Global Accelerator feature improves **latency for users worldwide**?

a) Global edge routing  
b) DNS caching  
c) Traffic replication  
d) Network peering

✅ **Answer:** a) Global edge routing

---

### 12. Which AWS Global Accelerator capability allows **traffic distribution across multiple AWS Regions**?

a) Multi-region traffic routing  
b) Regional acceleration  
c) Global endpoint routing  
d) Region-based load balancing

✅ **Answer:** a) Multi-region traffic routing

---

### 13. Which AWS networking component defines **the application endpoint receiving traffic from Global Accelerator**?

a) Endpoint  
b) Target network  
c) Route group  
d) Access gateway

✅ **Answer:** a) Endpoint

---

### 14. Which AWS Global Accelerator feature ensures **traffic is routed only to healthy endpoints**?

a) Health checks  
b) Security groups  
c) Network ACLs  
d) IAM policies

✅ **Answer:** a) Health checks

---

### 15. A company wants to provide **low-latency access to applications hosted in multiple AWS Regions**. Which service should they use?

a) AWS Global Accelerator  
b) Amazon CloudFront  
c) AWS DataSync  
d) AWS Transfer Family

✅ **Answer:** a) AWS Global Accelerator

---

### 16. Which AWS Global Accelerator component represents **the entry point for traffic into the AWS global network**?

a) Accelerator  
b) Endpoint group  
c) Target endpoint  
d) Routing policy

✅ **Answer:** a) Accelerator

---

### 17. Which AWS Global Accelerator feature allows **weighted traffic distribution between endpoints**?

a) Traffic dial  
b) Traffic weights  
c) Endpoint priority  
d) Routing weight configuration

✅ **Answer:** b) Traffic weights

---

### 18. Which AWS Global Accelerator use case is most common?

a) Content delivery caching  
b) Improving global application availability and failover  
c) Migrating databases  
d) Monitoring AWS infrastructure

✅ **Answer:** b) Improving global application availability and failover

---

### 19. Which AWS networking service connects multiple VPCs together, unlike Global Accelerator?

a) AWS Transit Gateway  
b) Amazon Route 53  
c) Amazon CloudFront  
d) AWS Global Accelerator

✅ **Answer:** a) AWS Transit Gateway

---

### 20. Which of the following best describes **AWS Global Accelerator**?

a) A networking service that improves global application performance and availability using the AWS global network  
b) A monitoring service for AWS networking  
c) A content delivery network  
d) A database replication service

✅ **Answer:** a) A networking service that improves global application performance and availability using the AWS global network

---

# Key AWS Global Accelerator Concepts (SAA-C03)

|Concept|Explanation|
|---|---|
|**Layer 4 Service**|Works at TCP/UDP level|
|**Static Anycast IPs**|Two global static IP addresses|
|**Endpoint Groups**|Group endpoints by AWS region|
|**Health Checks**|Automatically reroute traffic on failure|
|**Traffic Weights**|Control traffic distribution|
|**Global Edge Network**|Uses AWS backbone network|

---

# Important SAA-C03 Exam Scenarios

|Scenario|Correct Service|
|---|---|
|Improve global application latency|**AWS Global Accelerator**|
|CDN for caching static content|**Amazon CloudFront**|
|DNS-based traffic routing|**Amazon Route 53**|
|Connect multiple VPC networks|**AWS Transit Gateway**|

---

If you'd like, I can also generate:

- **20 extremely tricky networking scenario questions (real SAA-C03 difficulty)**
    
- **A full comparison:**  
    Global Accelerator vs CloudFront vs Route 53 vs ALB
    
- **A complete AWS networking architecture cheat sheet** (very high exam value).