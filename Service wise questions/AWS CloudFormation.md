
[AWS cloud formation](../Notes%20-%20by%20topic/AWS%20cloud%20formation.md)

Here are **20 AWS SAA-C03–level questions on AWS CloudFormation**, covering **Infrastructure as Code (IaC), stacks, templates, automation, and best practices**.

---

# AWS CloudFormation – SAA-C03 Practice Questions

---

### 1. What is the primary purpose of AWS CloudFormation?

A) Monitoring application performance  
B) Automating infrastructure deployment using templates  
C) Managing DNS routing  
D) Encrypting data in S3

✅ **Correct Answer:** B  
**Explanation:** AWS CloudFormation allows you to **model and provision AWS infrastructure using code (Infrastructure as Code)**.

---

### 2. What format is used to define AWS CloudFormation templates?

A) YAML or JSON  
B) XML  
C) SQL  
D) Python

✅ **Correct Answer:** A

---

### 3. What is a **stack** in AWS CloudFormation?

A) A collection of AWS resources created and managed as a single unit  
B) A container cluster  
C) A database instance  
D) A DNS configuration

✅ **Correct Answer:** A

---

### 4. Which CloudFormation feature allows reusing infrastructure templates across multiple deployments?

A) Nested Stacks  
B) Stack Sets  
C) Template Reuse  
D) Infrastructure Modules

✅ **Correct Answer:** A

---

### 5. Which CloudFormation feature enables deploying stacks across multiple AWS accounts and regions?

A) Stack Sets  
B) Nested Stacks  
C) Stack Policies  
D) Stack Replication

✅ **Correct Answer:** A

---

### 6. Which CloudFormation component allows passing input values to templates during stack creation?

A) Parameters  
B) Conditions  
C) Outputs  
D) Metadata

✅ **Correct Answer:** A

---

### 7. Which CloudFormation component allows returning useful values from a stack after creation?

A) Outputs  
B) Parameters  
C) Resources  
D) Conditions

✅ **Correct Answer:** A

---

### 8. Which CloudFormation feature prevents accidental updates to critical resources?

A) Stack Policy  
B) IAM Policy  
C) Resource Policy  
D) Lifecycle Policy

✅ **Correct Answer:** A

---

### 9. Which AWS service records API calls related to CloudFormation operations?

A) AWS CloudTrail  
B) Amazon CloudWatch  
C) AWS Config  
D) AWS Glue

✅ **Correct Answer:** A

---

### 10. Which AWS service monitors CloudFormation stack events and metrics?

A) Amazon CloudWatch  
B) Amazon Athena  
C) AWS Batch  
D) AWS Glue

✅ **Correct Answer:** A

---

### 11. Which CloudFormation section defines the AWS resources to be created?

A) Resources  
B) Parameters  
C) Outputs  
D) Conditions

✅ **Correct Answer:** A

---

### 12. Which CloudFormation feature allows creating resources only if certain conditions are met?

A) Conditions  
B) Policies  
C) Parameters  
D) Metadata

✅ **Correct Answer:** A

---

### 13. Which CloudFormation capability allows embedding Lambda functions for custom resource logic?

A) Custom Resources  
B) Stack Extensions  
C) Template Modules  
D) Lambda Policies

✅ **Correct Answer:** A

---

### 14. Which AWS service integrates with CloudFormation to automate application deployments?

A) AWS CodePipeline  
B) Amazon Athena  
C) AWS Glue  
D) AWS Batch

✅ **Correct Answer:** A

---

### 15. What happens if a CloudFormation stack update fails?

A) Stack rollback occurs automatically  
B) The stack continues running partially  
C) Resources are manually deleted  
D) The stack is permanently locked

✅ **Correct Answer:** A

---

### 16. Which CloudFormation feature helps prevent deletion of critical resources during stack deletion?

A) Deletion Policies  
B) Lifecycle Policies  
C) Security Policies  
D) Access Policies

✅ **Correct Answer:** A

---

### 17. Which CloudFormation feature allows grouping infrastructure into reusable modules?

A) Nested Stacks  
B) Stack Sets  
C) Resource Groups  
D) Deployment Modules

✅ **Correct Answer:** A

---

### 18. Which architecture best represents automated infrastructure provisioning using CloudFormation?

A) CloudFormation Template → Stack Creation → AWS Resources Provisioned  
B) EC2 → DynamoDB → Route 53  
C) Lambda → S3 → CloudFront  
D) API Gateway → Lambda → Redshift

✅ **Correct Answer:** A

---

### 19. Which AWS service enforces configuration compliance for resources created through CloudFormation?

A) AWS Config  
B) Amazon Athena  
C) AWS Glue  
D) AWS Batch

✅ **Correct Answer:** A

---

### 20. Which scenario best fits AWS CloudFormation usage?

A) Automating deployment of complex infrastructure across multiple environments  
B) Monitoring CPU utilization in EC2 instances  
C) Running containerized applications  
D) Translating text across languages

✅ **Correct Answer:** A

---

✅ These questions cover **important CloudFormation topics for SAA-C03**, including:

- Infrastructure as Code (IaC)
    
- Stacks and templates
    
- Parameters and outputs
    
- Nested stacks and stack sets
    
- Automated deployments
    
- Rollback and deletion policies
    

---

💡 **Very Important SAA-C03 Infrastructure Automation Comparison**

|Service|Purpose|
|---|---|
|**AWS CloudFormation**|Infrastructure as Code deployment|
|**AWS CDK**|Define infrastructure using programming languages|
|**AWS Elastic Beanstalk**|Platform as a Service (PaaS) deployment|
|**AWS CodePipeline**|CI/CD automation|

---

If you'd like, I can also generate:

- **40 extremely difficult CloudFormation scenario questions (real SAA exam difficulty)**
    
- **A full Infrastructure-as-Code architecture cheat sheet**
    
- **The 20 most common CloudFormation traps in SAA-C03 exams.**