
[Elastic Load Balancing (ELB)](../Notes%20-%20by%20topic/Elastic%20Load%20Balancing%20(ELB).md)

Here are **20 AWS SAA-C03 level questions** focused on **Elastic Load Balancing**.  
These questions cover **load balancer types, architecture, routing, scalability, and integrations** relevant for the **AWS SAA-C03 exam**.

---

# Elastic Load Balancing (ELB) — 20 Exam-Level Questions

### 1.

What is the primary purpose of Elastic Load Balancing?

A) Encrypt application data  
B) Automatically distribute incoming traffic across multiple targets  
C) Monitor application logs  
D) Store application data

✅ **Answer:** B  
**Explanation:** Elastic Load Balancing distributes traffic across multiple targets to improve **availability, scalability, and fault tolerance**.

---

### 2.

Which AWS load balancer operates at **Layer 7 (Application layer)**?

A) Application Load Balancer  
B) Network Load Balancer  
C) Gateway Load Balancer  
D) Classic Load Balancer

✅ **Answer:** A  
Layer 7 routing is handled by **Application Load Balancer**.

---

### 3.

Which AWS load balancer operates at **Layer 4 (Transport layer)**?

A) Application Load Balancer  
B) Network Load Balancer  
C) Gateway Load Balancer  
D) Classic Load Balancer

✅ **Answer:** B  
Transport layer load balancing is handled by **Network Load Balancer**.

---

### 4.

Which load balancer is designed for deploying and scaling **virtual network appliances**?

A) Application Load Balancer  
B) Network Load Balancer  
C) Gateway Load Balancer  
D) Classic Load Balancer

✅ **Answer:** C  
This is handled by **Gateway Load Balancer**.

---

### 5.

Which AWS load balancer type supports **path-based routing**?

A) Application Load Balancer  
B) Network Load Balancer  
C) Gateway Load Balancer  
D) Classic Load Balancer

✅ **Answer:** A

---

### 6.

Which AWS load balancer supports **static IP addresses**?

A) Application Load Balancer  
B) Network Load Balancer  
C) Classic Load Balancer  
D) Gateway Load Balancer

✅ **Answer:** B

---

### 7.

Which load balancer is recommended for **HTTP and HTTPS web applications**?

A) Network Load Balancer  
B) Application Load Balancer  
C) Classic Load Balancer  
D) Gateway Load Balancer

✅ **Answer:** B

---

### 8.

Which AWS feature ensures that traffic is sent only to healthy instances?

A) Health checks  
B) Target groups  
C) Auto Scaling  
D) Load distribution

✅ **Answer:** A

---

### 9.

Which AWS service allows Elastic Load Balancing to automatically scale backend instances?

A) Amazon EC2 Auto Scaling  
B) Amazon S3  
C) AWS Batch  
D) AWS Glue

✅ **Answer:** A

---

### 10.

Which AWS service is commonly used with ELB to enable HTTPS encryption?

A) AWS Certificate Manager  
B) AWS KMS  
C) AWS Secrets Manager  
D) AWS CloudTrail

✅ **Answer:** A  
HTTPS certificates are managed by **AWS Certificate Manager**.

---

### 11.

Which ELB component defines the backend targets receiving traffic?

A) Target group  
B) Route table  
C) Listener  
D) Security group

✅ **Answer:** A

---

### 12.

Which ELB feature allows routing traffic based on **hostnames or URL paths**?

A) Listener rules  
B) Health checks  
C) Target groups  
D) DNS records

✅ **Answer:** A

---

### 13.

Which AWS service distributes traffic globally and can work alongside ELB?

A) Amazon CloudFront  
B) Amazon SQS  
C) AWS Batch  
D) AWS DataSync

✅ **Answer:** A

---

### 14.

Which AWS feature ensures load balancer high availability?

A) Multi-AZ deployment  
B) Route tables  
C) IAM roles  
D) Security groups

✅ **Answer:** A

---

### 15.

Which AWS load balancer supports **WebSocket connections**?

A) Application Load Balancer  
B) Network Load Balancer  
C) Gateway Load Balancer  
D) Classic Load Balancer

✅ **Answer:** A

---

### 16.

Which AWS architecture scenario best fits Elastic Load Balancing?

A) Distributing traffic across multiple EC2 instances  
B) Encrypting S3 objects  
C) Monitoring CPU usage  
D) Managing IAM users

✅ **Answer:** A

---

### 17.

Which AWS feature allows ELB to integrate with containerized workloads?

A) Target groups with IP targets  
B) IAM federation  
C) Elastic IP addresses  
D) Security groups

✅ **Answer:** A

---

### 18.

Which AWS service allows logging of ELB access logs?

A) Amazon S3  
B) Amazon EC2  
C) AWS Lambda  
D) AWS Glue

✅ **Answer:** A

---

### 19.

Which ELB component listens for incoming requests on specific ports and protocols?

A) Listener  
B) Target group  
C) Health check  
D) Route table

✅ **Answer:** A

---

### 20.

Which statement best describes Elastic Load Balancing?

A) A service that distributes incoming application traffic across multiple targets  
B) A service that encrypts application data  
C) A service that stores application logs  
D) A service that manages DNS routing

✅ **Answer:** A

---

# Key SAA-C03 Concepts to Remember

### ELB Types

|Load Balancer|Layer|Use Case|
|---|---|---|
|Application Load Balancer|Layer 7|HTTP/HTTPS web apps|
|Network Load Balancer|Layer 4|High-performance TCP/UDP|
|Gateway Load Balancer|Layer 3|Network appliances|
|Classic Load Balancer|Legacy|Older architectures|

---

### ELB Core Components

|Component|Purpose|
|---|---|
|Listener|Accept incoming traffic|
|Target Group|Backend servers|
|Health Check|Monitor instance health|
|Rules|Routing logic|

---

### Common Integrations

|Service|Role|
|---|---|
|EC2 Auto Scaling|Scale backend instances|
|AWS Certificate Manager|HTTPS certificates|
|Amazon CloudWatch|Monitoring metrics|

---

✅ **Important SAA-C03 Exam Tip**

If a question says:

- **"distribute traffic across multiple EC2 instances"**
    
- **"high availability for web applications"**
    
- **"automatic load balancing across AZs"**
    

→ The answer is **Elastic Load Balancing (ELB)**.

---

If you'd like, I can also generate:

- **40 very tricky ELB scenario questions** (ALB vs NLB vs GWLB vs CloudFront vs Global Accelerator).
    
- A **visual AWS networking architecture cheat sheet** that makes **SAA-C03 networking questions much easier**.