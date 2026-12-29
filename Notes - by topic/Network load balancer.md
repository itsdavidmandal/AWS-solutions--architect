
# 🌐 **AWS Network Load Balancer (NLB)**

**Network Load Balancer** is a **Layer 4 (transport layer) load balancer** that distributes **TCP, UDP, and TLS traffic** across targets, such as EC2 instances, containers, and IP addresses.

> Use NLB for **ultra-low latency, high-throughput, and TCP/UDP-based workloads**.

---

## 🔹 Key Features

- **Layer 4 Load Balancing** → TCP, UDP, TLS
    
- **High performance & low latency** → Handles millions of requests per second
    
- **Static IP per AZ** → Can assign Elastic IPs
    
- **TLS Termination** → Optional TLS offloading
    
- **Zonal isolation & fault tolerance** → Supports multi-AZ deployment
    
- **Health Checks** → Monitors target health at TCP/UDP level
    
- **Preserves source IP** → Targets can see client IP
    

---

## 🔹 Components

|Component|Role|
|---|---|
|**Load Balancer**|Entry point with DNS name or static IP|
|**Listener**|Port & protocol configuration (TCP/UDP/TLS)|
|**Target Group**|Group of EC2 instances, IP addresses, or Lambda functions|
|**Targets**|Actual endpoints receiving traffic|
|**Health Checks**|Ensures traffic is only sent to healthy targets|

---

## 🔹 Comparison with Other Load Balancers

|Feature|NLB|ALB|CLB|
|---|---|---|---|
|OSI Layer|4 (TCP/UDP)|7 (HTTP/HTTPS)|4/7 (basic)|
|Protocols|TCP, UDP, TLS|HTTP, HTTPS, WebSocket|HTTP, HTTPS, TCP|
|Target Types|IP, EC2, Lambda|EC2, IP, Lambda|EC2|
|Source IP|Preserved|Not preserved (by default)|Not preserved|
|High Throughput|Millions of TPS|Medium|Low|
|Static IP|✅|❌|❌|

---

## 🔹 Use Cases

- Gaming & real-time applications
    
- IoT / telemetry ingestion
    
- High-performance TCP/UDP services
    
- TLS passthrough or termination
    
- Multi-AZ fault-tolerant architectures
    

---

## 🔹 Security

- Security groups are applied to **targets**, not NLB itself
    
- TLS certificates managed via **AWS Certificate Manager (ACM)**
    
- Integration with **WAF** is only possible via ALB in front of NLB
    

---

## 🔹 Exam Focus / Probable Question Scenarios

- **Scenario 1:** “Low latency, high-throughput TCP/UDP application” → **NLB**
    
- **Scenario 2:** “Need to preserve client source IP” → **NLB**
    
- **Scenario 3:** “Elastic IP required for the load balancer” → **NLB**
    
- **Scenario 4:** “TLS termination at layer 4 for millions of connections” → **NLB**
    
- **Scenario 5:** “HTTP/HTTPS routing based on URL paths” → Not NLB (→ ALB)
    

---

## 🔹 One-Line Summary

> **AWS Network Load Balancer is a highly scalable, ultra-low-latency Layer 4 load balancer for TCP, UDP, and TLS traffic, preserving source IP and supporting static IPs per AZ.**

---

If you want, I can **also create a combined cheat sheet of all AWS Load Balancers** (ALB, NLB, CLB, Gateway LB) with **exam use cases**—very handy for SAA-C03.

Do you want me to make that next?