
[AWS Service Catalog](../Notes%20-%20by%20topic/AWS%20Service%20Catalog.md)

Here are **20 AWS SAA-C03 level practice questions on AWS Service Catalog**, with the **correct answer shown after each question**. These questions cover **governance, product portfolios, access control, and integration**, which are key concepts tested in the **SAA-C03 exam**.

---

# AWS Service Catalog — Practice Questions (SAA-C03)

---

### 1. What is the primary purpose of **AWS Service Catalog**?

a) To manage AWS billing reports  
b) To allow organizations to create and manage approved IT services for users  
c) To deploy EC2 instances automatically  
d) To monitor AWS infrastructure performance

✅ **Answer:** b) To allow organizations to create and manage approved IT services for users

---

### 2. What is a **product** in AWS Service Catalog?

a) A collection of IAM policies  
b) A deployable cloud resource or application template  
c) A billing report  
d) A backup configuration

✅ **Answer:** b) A deployable cloud resource or application template

---

### 3. Which AWS technology is typically used to define products in AWS Service Catalog?

a) AWS CloudFormation templates  
b) AWS Lambda functions  
c) AWS Elastic Beanstalk  
d) AWS CodeDeploy

✅ **Answer:** a) AWS CloudFormation templates

---

### 4. What is a **portfolio** in AWS Service Catalog?

a) A set of CloudWatch metrics  
b) A collection of products offered to users  
c) A group of AWS accounts  
d) A set of IAM users

✅ **Answer:** b) A collection of products offered to users

---

### 5. Which AWS Service Catalog component allows administrators to control which users can access specific products?

a) IAM policies  
b) Portfolio access control  
c) Security groups  
d) CloudFormation rules

✅ **Answer:** b) Portfolio access control

---

### 6. Which AWS service is most commonly integrated with AWS Service Catalog to enforce governance across multiple AWS accounts?

a) AWS Organizations  
b) AWS Trusted Advisor  
c) AWS Inspector  
d) AWS DataSync

✅ **Answer:** a) AWS Organizations

---

### 7. Which AWS Service Catalog concept refers to a **specific version of a product**?

a) Product instance  
b) Product version  
c) Provisioning artifact  
d) Deployment artifact

✅ **Answer:** c) Provisioning artifact

---

### 8. What is the **provisioned product** in AWS Service Catalog?

a) A product that has been deployed by a user  
b) A product that is available in a portfolio  
c) A product under development  
d) A deleted product

✅ **Answer:** a) A product that has been deployed by a user

---

### 9. Which AWS Service Catalog feature allows administrators to **limit the resources that can be provisioned**?

a) Launch constraints  
b) IAM user roles  
c) CloudWatch alarms  
d) Security groups

✅ **Answer:** a) Launch constraints

---

### 10. Which type of constraint allows AWS Service Catalog to **launch products using a specific IAM role**?

a) Launch constraint  
b) Resource constraint  
c) Template constraint  
d) Notification constraint

✅ **Answer:** a) Launch constraint

---

### 11. Which AWS Service Catalog feature allows administrators to **control parameter values used during product deployment**?

a) Notification constraints  
b) Template constraints  
c) Launch constraints  
d) Access constraints

✅ **Answer:** b) Template constraints

---

### 12. Which AWS service records API calls related to AWS Service Catalog for auditing?

a) AWS CloudTrail  
b) AWS Config  
c) AWS CloudWatch  
d) AWS Trusted Advisor

✅ **Answer:** a) AWS CloudTrail

---

### 13. A company wants developers to deploy only **pre-approved infrastructure templates**. Which AWS service is the best solution?

a) AWS CloudFormation  
b) AWS Service Catalog  
c) AWS Systems Manager  
d) AWS Elastic Beanstalk

✅ **Answer:** b) AWS Service Catalog

---

### 14. Which AWS Service Catalog constraint allows administrators to **receive notifications about product events**?

a) Launch constraint  
b) Notification constraint  
c) Template constraint  
d) Resource constraint

✅ **Answer:** b) Notification constraint

---

### 15. Which AWS Service Catalog component allows administrators to **define rules about allowed parameters** in a CloudFormation template?

a) Template constraint  
b) Launch constraint  
c) IAM constraint  
d) Security constraint

✅ **Answer:** a) Template constraint

---

### 16. A company wants to manage approved AWS resources across multiple departments while maintaining governance. Which AWS service is most appropriate?

a) AWS Service Catalog  
b) AWS CodePipeline  
c) AWS Lambda  
d) AWS DataSync

✅ **Answer:** a) AWS Service Catalog

---

### 17. Which AWS Service Catalog concept represents the **actual deployed instance of a product**?

a) Portfolio  
b) Provisioned product  
c) Provisioning artifact  
d) Deployment product

✅ **Answer:** b) Provisioned product

---

### 18. Which AWS feature allows AWS Service Catalog to share portfolios across multiple AWS accounts?

a) AWS Resource Access Manager (RAM)  
b) AWS Config  
c) AWS IAM  
d) AWS CloudTrail

✅ **Answer:** a) AWS Resource Access Manager (RAM)

---

### 19. A company wants to ensure developers cannot modify infrastructure templates when deploying resources. Which feature supports this?

a) IAM policy restrictions  
b) Service Catalog template constraints  
c) CloudWatch policies  
d) Security groups

✅ **Answer:** b) Service Catalog template constraints

---

### 20. Which of the following best describes the **main benefit of AWS Service Catalog**?

a) Monitoring resource performance  
b) Centralized governance and controlled deployment of AWS resources  
c) Managing application logs  
d) Automating database backups

✅ **Answer:** b) Centralized governance and controlled deployment of AWS resources

---

# Key AWS Service Catalog Concepts (SAA-C03)

|Concept|Explanation|
|---|---|
|**Portfolio**|Collection of products available to users|
|**Product**|Cloud resource or application template|
|**Provisioning Artifact**|Version of a product|
|**Provisioned Product**|Deployed product instance|
|**Launch Constraint**|Specifies IAM role used for deployment|
|**Template Constraint**|Limits parameters in CloudFormation template|
|**Notification Constraint**|Sends notifications about product events|

---

✅ **Important Exam Concept**

AWS Service Catalog is commonly tested with:

- **AWS Organizations**
    
- **CloudFormation**
    
- **IAM roles**
    
- **Governance of infrastructure**
    
- **Controlled resource provisioning**
    

Typical exam scenario:

> _“Developers must deploy infrastructure but only using approved templates.”_  
> Answer → **AWS Service Catalog**

---

If you'd like, I can also generate:

- **20 very tricky scenario-based AWS Service Catalog questions (real exam difficulty)**
    
- **A comparison: Service Catalog vs CloudFormation vs Control Tower vs Organizations**
    
- **A cheat sheet of all AWS governance services (very high SAA-C03 exam value)**.