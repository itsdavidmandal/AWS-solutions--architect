
[Route 53](../Notes%20-%20by%20topic/Route%2053.md)

Here are **20 AWS SAA-C03–level questions on Amazon Route 53**, covering **DNS concepts, routing policies, health checks, failover architectures, and best practices**.

---

# Amazon Route 53 – SAA-C03 Practice Questions

---

### 1. What is the primary function of Amazon Route 53?

A) Hosting web applications  
B) Providing DNS resolution and domain registration services  
C) Managing VPC networking  
D) Storing application logs

✅ **Correct Answer:** B  
**Explanation:** Amazon Route 53 is a **highly available and scalable DNS web service** that routes user requests to infrastructure running in AWS or outside AWS.

---

### 2. Which Route 53 routing policy distributes traffic evenly across multiple resources?

A) Latency-based routing  
B) Weighted routing  
C) Simple routing  
D) Failover routing

✅ **Correct Answer:** C

---

### 3. Which routing policy allows traffic distribution based on assigned weights?

A) Weighted routing  
B) Geolocation routing  
C) Latency routing  
D) Multivalue routing

✅ **Correct Answer:** A

---

### 4. A company wants to route users to the AWS region with the lowest network latency. Which routing policy should be used?

A) Weighted routing  
B) Failover routing  
C) Latency-based routing  
D) Geolocation routing

✅ **Correct Answer:** C

---

### 5. Which Route 53 feature monitors endpoint health and redirects traffic if a resource becomes unavailable?

A) Routing policies  
B) Health checks  
C) DNS failover  
D) All of the above

✅ **Correct Answer:** D

---

### 6. Which routing policy routes traffic based on the geographic location of the user?

A) Latency routing  
B) Geolocation routing  
C) Weighted routing  
D) Failover routing

✅ **Correct Answer:** B

---

### 7. Which routing policy is designed to return multiple healthy endpoints to the client?

A) Simple routing  
B) Multivalue answer routing  
C) Failover routing  
D) Latency routing

✅ **Correct Answer:** B

---

### 8. A company wants a primary server to handle requests and a secondary server only if the primary fails. Which routing policy should be used?

A) Simple routing  
B) Latency routing  
C) Failover routing  
D) Weighted routing

✅ **Correct Answer:** C

---

### 9. Which Route 53 record type maps a domain name to an IPv4 address?

A) AAAA  
B) A  
C) CNAME  
D) TXT

✅ **Correct Answer:** B

---

### 10. Which DNS record type maps a domain name to an IPv6 address?

A) AAAA  
B) A  
C) MX  
D) NS

✅ **Correct Answer:** A

---

### 11. Which Route 53 record type maps one domain name to another domain name?

A) TXT  
B) MX  
C) CNAME  
D) PTR

✅ **Correct Answer:** C

---

### 12. Which Route 53 feature allows mapping a domain to AWS resources such as ELB or CloudFront without using an IP address?

A) CNAME Record  
B) Alias Record  
C) NS Record  
D) TXT Record

✅ **Correct Answer:** B  
**Explanation:** Alias records allow Route 53 to point to AWS services like **ELB, CloudFront, S3 websites, and API Gateway**.

---

### 13. Which AWS service commonly integrates with Route 53 to distribute web traffic globally with caching?

A) Amazon CloudFront  
B) AWS Lambda  
C) Amazon DynamoDB  
D) AWS Glue

✅ **Correct Answer:** A

---

### 14. Which feature allows Route 53 to automatically stop routing traffic to unhealthy endpoints?

A) Health Checks  
B) Traffic Flow  
C) Route Tables  
D) Edge Locations

✅ **Correct Answer:** A

---

### 15. Which routing policy allows different routing logic combinations using a visual editor?

A) Traffic Flow  
B) Simple Routing  
C) Failover Routing  
D) Weighted Routing

✅ **Correct Answer:** A

---

### 16. Which AWS feature ensures Route 53 is globally distributed and highly available?

A) AWS Global Infrastructure with multiple DNS servers  
B) Route Tables  
C) AWS Direct Connect  
D) VPC Peering

✅ **Correct Answer:** A

---

### 17. Which Route 53 feature allows registering and managing domain names?

A) Domain Registration  
B) Hosted Zones  
C) Traffic Policies  
D) DNS Firewall

✅ **Correct Answer:** A

---

### 18. What is a **hosted zone** in Amazon Route 53?

A) A container for DNS records for a specific domain  
B) A compute environment  
C) A VPC configuration  
D) A security policy

✅ **Correct Answer:** A

---

### 19. Which Route 53 routing policy allows directing traffic based on the continent or country of the user?

A) Geolocation routing  
B) Latency routing  
C) Weighted routing  
D) Failover routing

✅ **Correct Answer:** A

---

### 20. Which architecture best demonstrates high availability using Route 53?

A) Route 53 → Single EC2 instance  
B) Route 53 → ELB → Auto Scaling EC2 instances  
C) Route 53 → DynamoDB only  
D) Route 53 → SQS → SNS

✅ **Correct Answer:** B

---

✅ These questions cover **important Route 53 SAA-C03 topics**, including:

- DNS record types
    
- Hosted zones
    
- Routing policies (simple, weighted, latency, geolocation, failover)
    
- Health checks
    
- Alias records
    
- Integration with CloudFront and ELB
    
- High availability architectures
    

---

💡 **Very Important SAA-C03 Exam Trap**

Many questions test the difference between these routing policies:

|Routing Policy|When to Use|
|---|---|
|Simple|Single resource|
|Weighted|Split traffic percentages|
|Latency|Route to lowest latency region|
|Geolocation|Route based on user location|
|Failover|Active-passive DR|
|Multivalue|Return multiple healthy endpoints|

---

If you want, I can also give you:

- **20 extremely difficult Route 53 scenario questions (real exam difficulty)**
    
- **A complete DNS record cheat sheet for AWS exams**
    
- **The 12 most common Route 53 exam traps** (very important for SAA-C03).