
[Amazon CloudFront](../Notes%20-%20by%20topic/Amazon%20CloudFront.md)

Here are **20 AWS SAA-C03 level practice questions on Amazon CloudFront**, with the **correct answer shown after each question**. These questions cover **CDN architecture, caching, security, and performance optimization**, which are **frequently tested in the SAA-C03 exam**.

---

# Amazon CloudFront — Practice Questions (SAA-C03)

---

### 1. What is the primary purpose of **Amazon CloudFront**?

a) To store application data  
b) To deliver content globally with low latency using a CDN  
c) To manage DNS routing  
d) To run serverless applications

✅ **Answer:** b) To deliver content globally with low latency using a CDN

---

### 2. Which AWS infrastructure does CloudFront use to deliver content closer to users?

a) Availability Zones  
b) Edge locations  
c) Regions  
d) VPC endpoints

✅ **Answer:** b) Edge locations

---

### 3. Which type of content is most commonly delivered using CloudFront?

a) Static and dynamic web content  
b) Database queries  
c) Application logs  
d) IAM policies

✅ **Answer:** a) Static and dynamic web content

---

### 4. Which AWS service is most commonly used as the **origin for CloudFront distributions**?

a) Amazon S3  
b) Amazon DynamoDB  
c) Amazon Redshift  
d) Amazon RDS

✅ **Answer:** a) Amazon S3

---

### 5. Which AWS service can also act as an **origin for CloudFront**?

a) Application Load Balancer  
b) AWS Lambda  
c) AWS Config  
d) AWS CloudTrail

✅ **Answer:** a) Application Load Balancer

---

### 6. What is the **default behavior of CloudFront caching**?

a) It caches all content indefinitely  
b) It caches content based on cache-control headers  
c) It does not cache content  
d) It caches only static files

✅ **Answer:** b) It caches content based on cache-control headers

---

### 7. Which CloudFront feature allows **running code at edge locations for request processing**?

a) Lambda@Edge  
b) Edge Compute  
c) CloudFront Functions  
d) Both A and C

✅ **Answer:** d) Both A and C

---

### 8. Which AWS service records **API activity related to CloudFront**?

a) AWS CloudTrail  
b) AWS Config  
c) AWS GuardDuty  
d) AWS Inspector

✅ **Answer:** a) AWS CloudTrail

---

### 9. Which CloudFront feature allows **restricting access to S3 content so that users must use CloudFront**?

a) Origin Access Control (OAC) or Origin Access Identity (OAI)  
b) Security groups  
c) Network ACLs  
d) Route tables

✅ **Answer:** a) Origin Access Control (OAC) or Origin Access Identity (OAI)

---

### 10. Which CloudFront capability helps **reduce latency for global users**?

a) Content caching at edge locations  
b) Route tables  
c) Security groups  
d) Multi-AZ deployment

✅ **Answer:** a) Content caching at edge locations

---

### 11. Which AWS service integrates with CloudFront to **protect applications from web attacks**?

a) AWS WAF  
b) AWS Config  
c) AWS Trusted Advisor  
d) AWS Systems Manager

✅ **Answer:** a) AWS WAF

---

### 12. Which CloudFront feature allows **custom domain names for distributions**?

a) Alternate domain names (CNAMEs)  
b) DNS records  
c) Route table entries  
d) Network aliases

✅ **Answer:** a) Alternate domain names (CNAMEs)

---

### 13. Which AWS service is commonly used with CloudFront to **manage DNS routing for custom domains**?

a) Amazon Route 53  
b) AWS Global Accelerator  
c) AWS DataSync  
d) AWS Transfer Family

✅ **Answer:** a) Amazon Route 53

---

### 14. Which CloudFront feature allows **HTTPS encryption for content delivery**?

a) SSL/TLS certificates via AWS Certificate Manager  
b) Security groups  
c) Network ACLs  
d) IAM roles

✅ **Answer:** a) SSL/TLS certificates via AWS Certificate Manager

---

### 15. Which CloudFront feature allows **automatic content compression to improve performance**?

a) Gzip and Brotli compression  
b) TLS encryption  
c) Lambda@Edge  
d) HTTP caching

✅ **Answer:** a) Gzip and Brotli compression

---

### 16. Which CloudFront feature allows **different caching rules for different URL paths**?

a) Cache behaviors  
b) Route tables  
c) Endpoint rules  
d) Security policies

✅ **Answer:** a) Cache behaviors

---

### 17. Which CloudFront capability allows **restricting content delivery by geographic location**?

a) Geo restriction  
b) Regional routing  
c) Location-based access control  
d) Edge routing

✅ **Answer:** a) Geo restriction

---

### 18. Which CloudFront feature allows **invalidating cached content before expiration**?

a) Cache invalidation  
b) Cache purge  
c) Cache refresh  
d) Cache update

✅ **Answer:** a) Cache invalidation

---

### 19. A company wants to **deliver static website content globally with low latency and caching**. Which service should they use?

a) Amazon CloudFront  
b) AWS DataSync  
c) AWS Transfer Family  
d) AWS Systems Manager

✅ **Answer:** a) Amazon CloudFront

---

### 20. Which of the following best describes **Amazon CloudFront**?

a) A global content delivery network that caches and distributes content through edge locations  
b) A storage service for application backups  
c) A monitoring service for AWS infrastructure  
d) A networking service for connecting VPCs

✅ **Answer:** a) A global content delivery network that caches and distributes content through edge locations

---

# Key Amazon CloudFront Concepts (SAA-C03)

|Concept|Explanation|
|---|---|
|**Edge Locations**|Global caching servers|
|**Origins**|Source of content (S3, ALB, EC2)|
|**Cache Behaviors**|Define caching rules|
|**Lambda@Edge / CloudFront Functions**|Run code at edge|
|**Origin Access Identity/Control**|Restrict direct S3 access|
|**Geo Restriction**|Block specific countries|

---

# Important SAA-C03 Exam Scenarios

|Scenario|Correct Solution|
|---|---|
|Global CDN for static content|**Amazon CloudFront**|
|DNS-based traffic routing|**Route 53**|
|Improve global application performance at network layer|**AWS Global Accelerator**|
|Protect CloudFront apps from web attacks|**AWS WAF**|

---

If you'd like, I can also generate:

- **40 extremely tricky CloudFront scenario questions** (CloudFront is heavily tested)
    
- **A comparison:** CloudFront vs Global Accelerator vs Route 53 vs ALB
    
- **A full AWS networking & CDN architecture cheat sheet** (very useful for SAA-C03).