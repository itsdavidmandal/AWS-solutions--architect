
[Amazon EC2 Auto Scaling](../Notes%20-%20by%20topic/Amazon%20EC2%20Auto%20Scaling.md)

Here are **20 AWS SAA-C03–level questions on Amazon EC2 Auto Scaling**, covering **Auto Scaling Groups, scaling policies, high availability, integrations, and best practices**.

---

# Amazon EC2 Auto Scaling – SAA-C03 Practice Questions

---

### 1. What is the primary purpose of Amazon EC2 Auto Scaling?

A) Encrypting EC2 data  
B) Automatically adjusting the number of EC2 instances based on demand  
C) Managing DNS routing  
D) Monitoring API calls

✅ **Correct Answer:** B  
**Explanation:** Amazon EC2 Auto Scaling automatically **adds or removes EC2 instances to maintain application performance and optimize costs**.

---

### 2. What is an **Auto Scaling Group (ASG)**?

A) A group of EC2 instances managed as a single scaling unit  
B) A cluster of load balancers  
C) A storage replication group  
D) A DNS routing group

✅ **Correct Answer:** A

---

### 3. Which AWS service distributes traffic across EC2 instances in an Auto Scaling Group?

A) Elastic Load Balancing (ELB)  
B) Amazon S3  
C) AWS Config  
D) Amazon Athena

✅ **Correct Answer:** A

---

### 4. Which AWS service provides metrics used to trigger scaling events?

A) Amazon CloudWatch  
B) AWS Config  
C) AWS Glue  
D) Amazon Redshift

✅ **Correct Answer:** A

---

### 5. Which parameter ensures the Auto Scaling Group never drops below a certain number of instances?

A) Minimum Capacity  
B) Desired Capacity  
C) Maximum Capacity  
D) Instance Threshold

✅ **Correct Answer:** A

---

### 6. Which parameter defines the preferred number of instances running in an Auto Scaling Group?

A) Desired Capacity  
B) Minimum Capacity  
C) Maximum Capacity  
D) Scaling Capacity

✅ **Correct Answer:** A

---

### 7. Which Auto Scaling policy maintains a target metric value (e.g., CPU utilization at 50%)?

A) Target Tracking Scaling Policy  
B) Step Scaling Policy  
C) Scheduled Scaling Policy  
D) Manual Scaling Policy

✅ **Correct Answer:** A

---

### 8. Which Auto Scaling policy adjusts capacity based on defined thresholds and scaling steps?

A) Step Scaling Policy  
B) Target Tracking Policy  
C) Scheduled Policy  
D) Predictive Policy

✅ **Correct Answer:** A

---

### 9. Which Auto Scaling policy allows scaling based on a predefined time schedule?

A) Scheduled Scaling  
B) Target Tracking Scaling  
C) Step Scaling  
D) Dynamic Scaling

✅ **Correct Answer:** A

---

### 10. Which Auto Scaling feature predicts future traffic patterns and scales capacity proactively?

A) Predictive Scaling  
B) Scheduled Scaling  
C) Step Scaling  
D) Reactive Scaling

✅ **Correct Answer:** A

---

### 11. Which Auto Scaling feature automatically replaces unhealthy EC2 instances?

A) Health Checks  
B) Lifecycle Hooks  
C) Auto Recovery  
D) Instance Monitoring

✅ **Correct Answer:** A

---

### 12. Which configuration defines instance parameters such as AMI, instance type, and security groups?

A) Launch Template  
B) Instance Profile  
C) Scaling Policy  
D) Deployment Template

✅ **Correct Answer:** A

---

### 13. Which AWS service records API calls related to Auto Scaling activities?

A) AWS CloudTrail  
B) Amazon CloudWatch  
C) AWS Config  
D) Amazon Athena

✅ **Correct Answer:** A

---

### 14. Which Auto Scaling feature allows running custom scripts when instances launch or terminate?

A) Lifecycle Hooks  
B) Scaling Policies  
C) Deployment Hooks  
D) Instance Policies

✅ **Correct Answer:** A

---

### 15. Which architecture ensures high availability when using EC2 Auto Scaling?

A) Auto Scaling Group across multiple Availability Zones  
B) Single EC2 instance in one AZ  
C) Static EC2 cluster  
D) Manual scaling configuration

✅ **Correct Answer:** A

---

### 16. Which AWS service stores Auto Scaling metrics and triggers alarms?

A) Amazon CloudWatch  
B) Amazon Athena  
C) AWS Glue  
D) Amazon Redshift

✅ **Correct Answer:** A

---

### 17. Which AWS service provides DNS routing to highly available Auto Scaling environments?

A) Amazon Route 53  
B) AWS Direct Connect  
C) AWS DataSync  
D) Amazon Athena

✅ **Correct Answer:** A

---

### 18. Which AWS service allows container-based workloads to scale automatically similar to EC2 Auto Scaling?

A) Amazon ECS Service Auto Scaling  
B) Amazon Redshift  
C) AWS Glue  
D) AWS Batch

✅ **Correct Answer:** A

---

### 19. Which scenario best fits EC2 Auto Scaling usage?

A) Web applications with variable traffic loads  
B) Static single-instance applications  
C) Offline analytics jobs  
D) DNS management

✅ **Correct Answer:** A

---

### 20. Which architecture best represents a highly scalable EC2 Auto Scaling deployment?

A) Client → Route 53 → ALB → Auto Scaling Group → EC2 Instances  
B) Client → EC2 → DynamoDB  
C) Client → Lambda → S3  
D) Client → API Gateway → RDS

✅ **Correct Answer:** A

---

✅ These questions cover **important EC2 Auto Scaling topics for SAA-C03**, including:

- Auto Scaling Groups (ASG)
    
- Launch templates
    
- Target tracking, step scaling, and scheduled scaling
    
- Predictive scaling
    
- High availability across Availability Zones
    
- Integration with CloudWatch and ELB
    

---

💡 **Very Important SAA-C03 Scaling Comparison**

|Service|Purpose|
|---|---|
|**EC2 Auto Scaling**|Automatically scale EC2 instances|
|**Application Auto Scaling**|Scale DynamoDB, ECS, Aurora|
|**AWS Auto Scaling**|Centralized scaling management|
|**Elastic Load Balancing**|Traffic distribution|

---

If you'd like, I can also generate:

- **80 extremely difficult AWS compute scenario questions (real SAA exam difficulty)**
    
- **A full AWS compute architecture cheat sheet**
    
- **The 35 most common scaling traps in SAA-C03 exams.**