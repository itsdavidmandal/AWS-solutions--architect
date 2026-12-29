[AWS Elastic Beanstalk](../Notes%20-%20by%20topic/AWS%20Elastic%20Beanstalk.md)

Here are **20 AWS SAA-C03–level practice questions about AWS Elastic Beanstalk**.  
These questions cover **PaaS concepts, deployment strategies, scaling, architecture, and integrations**, which are relevant for the AWS Solutions Architect Associate exam.

---

# AWS Elastic Beanstalk – 20 Practice Questions (SAA-C03)

---

### 1. What is the primary purpose of AWS Elastic Beanstalk?

a) Hosting relational databases  
b) Deploying and managing web applications without managing infrastructure  
c) Running distributed data warehouses  
d) Managing DNS routing

**Correct Answer:**  
**b) Deploying and managing web applications without managing infrastructure**

---

### 2. Which type of cloud service model does Elastic Beanstalk represent?

a) Infrastructure as a Service (IaaS)  
b) Platform as a Service (PaaS)  
c) Software as a Service (SaaS)  
d) Database as a Service (DBaaS)

**Correct Answer:**  
**b) Platform as a Service (PaaS)**

---

### 3. Which AWS services does Elastic Beanstalk automatically provision and manage?

a) Amazon EC2  
b) Elastic Load Balancing  
c) Auto Scaling  
d) All of the above

**Correct Answer:**  
**d) All of the above**

---

### 4. Which programming languages are supported by Elastic Beanstalk?

a) Java  
b) Python  
c) Node.js  
d) All of the above

**Correct Answer:**  
**d) All of the above**

---

### 5. What is an **Elastic Beanstalk environment**?

a) A database cluster  
b) A collection of AWS resources running an application version  
c) A DNS routing service  
d) A messaging queue

**Correct Answer:**  
**b) A collection of AWS resources running an application version**

---

### 6. Which environment type is used for scalable web applications in Elastic Beanstalk?

a) Worker environment  
b) Web server environment  
c) Database environment  
d) Batch environment

**Correct Answer:**  
**b) Web server environment**

---

### 7. Which environment type processes background tasks from a queue?

a) Worker environment  
b) Web server environment  
c) Database environment  
d) Static environment

**Correct Answer:**  
**a) Worker environment**

---

### 8. Which AWS service commonly provides message queues for worker environments?

a) Amazon SQS  
b) Amazon Route 53  
c) AWS Backup  
d) AWS Config

**Correct Answer:**  
**a) Amazon SQS**

---

### 9. Which deployment strategy replaces all instances at once in Elastic Beanstalk?

a) All-at-once deployment  
b) Rolling deployment  
c) Blue/Green deployment  
d) Immutable deployment

**Correct Answer:**  
**a) All-at-once deployment**

---

### 10. Which deployment strategy minimizes downtime by gradually replacing instances?

a) Rolling deployment  
b) All-at-once deployment  
c) Static deployment  
d) DNS deployment

**Correct Answer:**  
**a) Rolling deployment**

---

### 11. Which deployment strategy creates a new environment and switches traffic when ready?

a) Blue/Green deployment  
b) Rolling deployment  
c) Static deployment  
d) DNS deployment

**Correct Answer:**  
**a) Blue/Green deployment**

---

### 12. Which AWS service is commonly used to monitor Elastic Beanstalk applications?

a) Amazon CloudWatch  
b) AWS Backup  
c) AWS Config  
d) AWS Inspector

**Correct Answer:**  
**a) Amazon CloudWatch**

---

### 13. Which AWS service provides DNS routing for Elastic Beanstalk applications?

a) Amazon Route 53  
b) AWS Shield  
c) AWS WAF  
d) AWS Backup

**Correct Answer:**  
**a) Amazon Route 53**

---

### 14. Which AWS service manages access permissions for Elastic Beanstalk resources?

a) AWS IAM  
b) AWS Shield  
c) AWS Backup  
d) AWS Config

**Correct Answer:**  
**a) AWS IAM**

---

### 15. Which storage service can be used by Elastic Beanstalk applications to store files?

a) Amazon S3  
b) Amazon Route 53  
c) AWS Backup  
d) AWS Config

**Correct Answer:**  
**a) Amazon S3**

---

### 16. Which database service can be integrated with Elastic Beanstalk applications?

a) Amazon RDS  
b) Amazon DynamoDB  
c) Both RDS and DynamoDB  
d) Amazon Route 53

**Correct Answer:**  
**c) Both RDS and DynamoDB**

---

### 17. Which architecture commonly includes Elastic Beanstalk?

a) Elastic Beanstalk → EC2 → Auto Scaling → ELB  
b) EC2 → Route 53 → WAF  
c) DynamoDB → CloudFront → Shield  
d) EFS → ECS → NAT Gateway

**Correct Answer:**  
**a) Elastic Beanstalk → EC2 → Auto Scaling → ELB**

---

### 18. A developer wants to deploy a web application without managing servers. Which AWS service should they use?

a) AWS Elastic Beanstalk  
b) Amazon Route 53  
c) AWS Backup  
d) AWS Shield

**Correct Answer:**  
**a) AWS Elastic Beanstalk**

---

### 19. Which service stores application versions uploaded to Elastic Beanstalk?

a) Amazon S3  
b) Amazon Route 53  
c) AWS Backup  
d) AWS Config

**Correct Answer:**  
**a) Amazon S3**

---

### 20. Which statement best describes AWS Elastic Beanstalk?

a) A fully managed platform for deploying and scaling web applications  
b) A distributed relational database service  
c) A streaming analytics platform  
d) A DNS routing service

**Correct Answer:**  
**a) A fully managed platform for deploying and scaling web applications**

---

✅ **Important SAA-C03 Exam Insight**

Elastic Beanstalk is often compared with other compute options:

|Service|Best Use|
|---|---|
|**AWS Elastic Beanstalk**|PaaS for deploying applications|
|**Amazon EC2**|Full control over infrastructure|
|**AWS Lambda**|Serverless compute|
|**Amazon ECS / EKS**|Container orchestration|

---

If you'd like, I can also give you something **extremely useful for SAA-C03**:

- **The AWS Compute Services Decision Tree (EC2 vs Lambda vs ECS vs EKS vs Beanstalk)**
    
- **40 tricky exam scenario questions about compute services**
    
- **A visual architecture diagram of AWS compute platforms**.