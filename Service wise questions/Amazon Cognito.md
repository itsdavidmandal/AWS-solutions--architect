[Amazon Cognito](../Notes%20-%20by%20topic/Amazon%20Cognito.md)

Here are **20 AWS SAA-C03–level questions on Amazon Cognito**, covering **authentication, identity federation, security, integrations, and best practices**.

---

# Amazon Cognito – SAA-C03 Practice Questions

---

### 1. What is the primary purpose of Amazon Cognito?

A) Managing DNS records  
B) Providing authentication, authorization, and user management for applications  
C) Hosting web applications  
D) Processing streaming data

✅ **Correct Answer:** B  
**Explanation:** Amazon Cognito provides **user sign-up, sign-in, and access control** for web and mobile applications.

---

### 2. Amazon Cognito consists of which two main components?

A) User Pools and Identity Pools  
B) Access Pools and Security Pools  
C) Authentication Pools and Token Pools  
D) Identity Stores and Policy Pools

✅ **Correct Answer:** A

---

### 3. What is the primary function of **Cognito User Pools**?

A) Provide temporary AWS credentials for accessing AWS services  
B) Manage user authentication and user directories  
C) Manage DNS records  
D) Provide caching for applications

✅ **Correct Answer:** B

---

### 4. What is the main purpose of **Cognito Identity Pools**?

A) Store user passwords  
B) Provide federated identities and temporary AWS credentials  
C) Manage database connections  
D) Run serverless applications

✅ **Correct Answer:** B

---

### 5. Which type of authentication providers can be used with Amazon Cognito? (Choose two)

A) Google  
B) Facebook  
C) Amazon Redshift  
D) Amazon S3

✅ **Correct Answers:** A, B

---

### 6. A company wants users to log in using their Google accounts. Which Cognito feature enables this?

A) Identity Federation  
B) IAM Policies  
C) API Gateway Authorization  
D) AWS WAF

✅ **Correct Answer:** A

---

### 7. Which tokens are issued by Cognito User Pools after successful authentication?

A) Access Token  
B) ID Token  
C) Refresh Token  
D) All of the above

✅ **Correct Answer:** D

---

### 8. Which AWS service commonly integrates with Cognito to secure APIs?

A) Amazon API Gateway  
B) Amazon SQS  
C) Amazon EBS  
D) AWS Batch

✅ **Correct Answer:** A

---

### 9. A company wants to authenticate mobile app users and allow them to upload files directly to Amazon S3. Which Cognito feature should be used?

A) Cognito User Pools  
B) Cognito Identity Pools  
C) AWS IAM Roles  
D) AWS Directory Service

✅ **Correct Answer:** B

---

### 10. Which feature allows Cognito to enforce security policies such as password strength and MFA?

A) User Pool Policies  
B) Identity Federation  
C) Token Policies  
D) Access Policies

✅ **Correct Answer:** A

---

### 11. Which feature enables Cognito to require users to provide an additional authentication factor?

A) Multi-Factor Authentication (MFA)  
B) Identity Federation  
C) API Authorization  
D) IAM Policies

✅ **Correct Answer:** A

---

### 12. Which AWS service can be triggered during user authentication events in Cognito?

A) AWS Lambda  
B) Amazon EC2  
C) AWS Batch  
D) Amazon EMR

✅ **Correct Answer:** A

---

### 13. What are **Lambda triggers** used for in Amazon Cognito?

A) Custom authentication flows and user verification processes  
B) DNS configuration  
C) Database replication  
D) Storage management

✅ **Correct Answer:** A

---

### 14. A company wants to allow users to sign up using email verification. Which Cognito feature supports this?

A) User Pool Verification Settings  
B) Identity Pool Permissions  
C) IAM Policies  
D) API Gateway Policies

✅ **Correct Answer:** A

---

### 15. Which AWS service is commonly used with Cognito to host web applications requiring authentication?

A) AWS Amplify  
B) Amazon EC2 Auto Scaling  
C) AWS Batch  
D) Amazon EMR

✅ **Correct Answer:** A

---

### 16. Which Cognito feature allows assigning IAM roles to authenticated users?

A) Identity Pools  
B) User Pools  
C) Security Groups  
D) Hosted Zones

✅ **Correct Answer:** A

---

### 17. A company wants to customize the UI for user login and sign-up pages while using Cognito authentication. Which feature should be used?

A) Cognito Hosted UI  
B) AWS IAM Console  
C) AWS CloudTrail UI  
D) Amazon CloudFront UI

✅ **Correct Answer:** A

---

### 18. Which AWS service can monitor authentication events and logs from Cognito?

A) Amazon CloudWatch  
B) AWS Trusted Advisor  
C) Amazon SQS  
D) AWS Batch

✅ **Correct Answer:** A

---

### 19. Which AWS service records API calls made to Cognito for auditing?

A) AWS CloudTrail  
B) AWS Config  
C) Amazon CloudWatch  
D) AWS Inspector

✅ **Correct Answer:** A

---

### 20. Which architecture best represents a typical Cognito authentication workflow?

A) Mobile App → Cognito User Pool → Token Issuance → API Gateway → Lambda Backend  
B) Mobile App → DynamoDB → API Gateway  
C) Mobile App → S3 → Lambda → EC2  
D) Mobile App → CloudFront → SQS

✅ **Correct Answer:** A

---

✅ These questions cover **key Cognito concepts for SAA-C03**, including:

- User Pools vs Identity Pools
    
- Identity federation (Google, Facebook, etc.)
    
- Tokens (ID, Access, Refresh)
    
- MFA and security policies
    
- Integration with API Gateway and Lambda
    
- IAM role access for AWS services
    
- Lambda triggers for custom authentication flows
    

---

💡 **Very Important SAA-C03 Exam Concept**

|Cognito Component|Purpose|
|---|---|
|**User Pools**|Authentication and user directory|
|**Identity Pools**|Provide temporary AWS credentials|
|**Federation**|Login via Google, Facebook, Apple, etc.|
|**Lambda Triggers**|Customize authentication workflows|

---

If you want, I can also give you:

- **25 very difficult Cognito scenario questions (real SAA-C03 difficulty)**
    
- **A comparison: Cognito vs IAM Identity Center vs IAM Users**
    
- **A visual authentication architecture used in the AWS exam.**