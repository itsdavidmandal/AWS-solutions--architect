
[AWS Auto Scaling](../Notes%20-%20by%20topic/AWS%20Auto%20Scaling.md)

Here are **20 AWS SAA-C03–level questions on AWS Auto Scaling**, covering **scaling strategies, architecture, integrations, and best practices**.

---

# AWS Auto Scaling – SAA-C03 Practice Questions

---

### 1. What is the primary purpose of AWS Auto Scaling?

A) Encrypting data in S3  
B) Automatically adjusting compute capacity based on demand  
C) Managing DNS routing  
D) Monitoring API activity

✅ **Correct Answer:** B  
**Explanation:** AWS Auto Scaling automatically **adds or removes compute resources** such as EC2 instances to maintain application availability and optimize cost.

---

### 2. Which AWS service is most commonly used with Auto Scaling for distributing traffic?

A) Elastic Load Balancing (ELB)  
B) Amazon Route 53  
C) Amazon SQS  
D) AWS Glue

✅ **Correct Answer:** A

---

### 3. What is an **Auto Scaling Group (ASG)**?

A) A collection of EC2 instances managed as a logical group  
B) A network configuration rule  
C) A DNS routing policy  
D) A storage cluster

✅ **Correct Answer:** A

---

### 4. Which Auto Scaling feature automatically replaces unhealthy EC2 instances?

A) Instance Health Checks  
B) Lifecycle Hooks  
C) Elastic Scaling Policies  
D) Resource Monitoring

✅ **Correct Answer:** A

---

### 5. Which AWS service provides the metrics used by Auto Scaling policies?

A) Amazon CloudWatch  
B) AWS Config  
C) Amazon Athena  
D) AWS Glue

✅ **Correct Answer:** A

---

### 6. Which Auto Scaling policy type adjusts capacity based on predefined thresholds?

A) Target Tracking Scaling  
B) Step Scaling  
C) Scheduled Scaling  
D) Dynamic Scaling

✅ **Correct Answer:** B

---

### 7. Which scaling policy maintains a specific metric target (for example, CPU utilization at 50%)?

A) Target Tracking Scaling  
B) Scheduled Scaling  
C) Step Scaling  
D) Manual Scaling

✅ **Correct Answer:** A

---

### 8. Which Auto Scaling policy allows scaling based on a predefined schedule?

A) Scheduled Scaling  
B) Target Tracking  
C) Step Scaling  
D) Predictive Scaling

✅ **Correct Answer:** A

---

### 9. Which AWS feature predicts future traffic patterns and scales resources proactively?

A) Predictive Scaling  
B) Scheduled Scaling  
C) Step Scaling  
D) Reactive Scaling

✅ **Correct Answer:** A

---

### 10. Which Auto Scaling configuration defines instance settings such as AMI, instance type, and security groups?

A) Launch Template  
B) Launch Configuration  
C) Instance Profile  
D) Deployment Template

✅ **Correct Answer:** A

---

### 11. Which parameter ensures a minimum number of instances always run in an Auto Scaling Group?

A) Minimum Capacity  
B) Desired Capacity  
C) Maximum Capacity  
D) Instance Threshold

✅ **Correct Answer:** A

---

### 12. Which parameter represents the preferred number of instances running in an Auto Scaling Group?

A) Desired Capacity  
B) Minimum Capacity  
C) Maximum Capacity  
D) Scaling Threshold

✅ **Correct Answer:** A

---

### 13. Which AWS service records API calls related to Auto Scaling activities?

A) AWS CloudTrail  
B) Amazon CloudWatch  
C) AWS Config  
D) Amazon Athena

✅ **Correct Answer:** A

---

### 14. Which Auto Scaling feature allows custom actions to run when instances are launched or terminated?

A) Lifecycle Hooks  
B) Scaling Policies  
C) Instance Monitoring  
D) Deployment Policies

✅ **Correct Answer:** A

---

### 15. Which architecture best ensures high availability using Auto Scaling?

A) Auto Scaling Group across multiple Availability Zones  
B) Single EC2 instance in one AZ  
C) EC2 instance with manual scaling  
D) Static EC2 infrastructure

✅ **Correct Answer:** A

---

### 16. Which AWS service stores Auto Scaling logs and metrics?

A) Amazon CloudWatch  
B) AWS Glue  
C) Amazon Redshift  
D) AWS Batch

✅ **Correct Answer:** A

---

### 17. Which AWS service provides DNS-based routing that works with Auto Scaling for highly available applications?

A) Amazon Route 53  
B) AWS Direct Connect  
C) AWS DataSync  
D) AWS Glue

✅ **Correct Answer:** A

---

### 18. Which AWS service allows container workloads to automatically scale similar to EC2 Auto Scaling?

A) Amazon ECS Service Auto Scaling  
B) Amazon Redshift  
C) Amazon Athena  
D) AWS Batch

✅ **Correct Answer:** A

---

### 19. Which AWS feature allows Auto Scaling Groups to automatically scale down unused instances to reduce costs?

A) Dynamic Scaling Policies  
B) Lifecycle Policies  
C) Storage Optimization  
D) Route Policies

✅ **Correct Answer:** A

---

### 20. Which architecture best represents an Auto Scaling deployment for a web application?

A) Client → Route 53 → ALB → Auto Scaling Group → EC2 Instances  
B) Client → EC2 → DynamoDB  
C) Client → Lambda → S3  
D) Client → SQS → EC2

✅ **Correct Answer:** A

---

✅ These questions cover **important AWS Auto Scaling topics for SAA-C03**, including:

- Auto Scaling Groups (ASG)
    
- Target tracking, step scaling, and scheduled scaling
    
- Launch templates
    
- Health checks and instance replacement
    
- Integration with CloudWatch and ELB
    
- High availability across Availability Zones
    

---

💡 **Very Important SAA-C03 Scaling Comparison**

|Service|Purpose|
|---|---|
|**EC2 Auto Scaling**|Automatically scale EC2 instances|
|**Application Auto Scaling**|Scale services like DynamoDB, ECS|
|**AWS Auto Scaling (service)**|Centralized scaling management|
|**Elastic Load Balancing**|Distribute traffic across instances|

---

If you want, I can also generate:

- **40 extremely difficult Auto Scaling scenario questions (real SAA exam difficulty)**
    
- **A full AWS scaling architecture cheat sheet**
    
- **The 25 most common Auto Scaling traps in the SAA-C03 exam.**

