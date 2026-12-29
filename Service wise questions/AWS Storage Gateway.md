
[Storage gateway](../Notes%20-%20by%20topic/Storage%20gateway.md)

[AWS Storage Gateway](../Notes%20-%20by%20topic/AWS%20Storage%20Gateway.md)

Here are **20 AWS SAA-C03–level questions on AWS Storage Gateway**, covering **hybrid cloud storage, gateway types, architecture, and best practices**.

---

# AWS Storage Gateway – SAA-C03 Practice Questions

---

### 1. What is the primary purpose of AWS Storage Gateway?

A) Hosting container workloads  
B) Providing hybrid cloud storage integration between on-premises environments and AWS  
C) Running serverless applications  
D) Managing DNS records

✅ **Correct Answer:** B  
**Explanation:** AWS Storage Gateway connects **on-premises environments with AWS cloud storage services**, enabling hybrid storage architectures.

---

### 2. Which AWS service is primarily used as the backend storage for AWS Storage Gateway?

A) Amazon S3  
B) Amazon DynamoDB  
C) Amazon Aurora  
D) Amazon Neptune

✅ **Correct Answer:** A

---

### 3. Which AWS Storage Gateway type provides NFS or SMB access to data stored in Amazon S3?

A) Tape Gateway  
B) File Gateway  
C) Volume Gateway  
D) Block Gateway

✅ **Correct Answer:** B

---

### 4. Which AWS Storage Gateway type is designed to replace physical tape libraries?

A) File Gateway  
B) Tape Gateway  
C) Volume Gateway  
D) Cache Gateway

✅ **Correct Answer:** B

---

### 5. Which AWS Storage Gateway type provides block storage backed by Amazon S3?

A) File Gateway  
B) Tape Gateway  
C) Volume Gateway  
D) Database Gateway

✅ **Correct Answer:** C

---

### 6. Which protocol is commonly used with AWS Storage Gateway File Gateway?

A) NFS  
B) SMB  
C) Both NFS and SMB  
D) FTP

✅ **Correct Answer:** C

---

### 7. In **Volume Gateway Cached mode**, where is the primary data stored?

A) On-premises storage  
B) Amazon S3  
C) Amazon EBS  
D) Amazon DynamoDB

✅ **Correct Answer:** B

---

### 8. In **Volume Gateway Stored mode**, where is the primary data stored?

A) Amazon S3  
B) On-premises storage  
C) Amazon Glacier  
D) Amazon EFS

✅ **Correct Answer:** B

---

### 9. Which AWS Storage Gateway type integrates with backup software using the iSCSI protocol?

A) File Gateway  
B) Tape Gateway  
C) Volume Gateway  
D) DataSync Gateway

✅ **Correct Answer:** B

---

### 10. Which AWS storage class is commonly used for long-term archive storage with Tape Gateway?

A) Amazon S3 Standard  
B) Amazon S3 Standard-IA  
C) Amazon S3 Glacier  
D) Amazon EFS

✅ **Correct Answer:** C

---

### 11. Which AWS service allows monitoring Storage Gateway metrics and performance?

A) Amazon CloudWatch  
B) AWS Config  
C) Amazon Athena  
D) AWS Batch

✅ **Correct Answer:** A

---

### 12. Which AWS service records API activity related to Storage Gateway?

A) AWS CloudTrail  
B) AWS Systems Manager  
C) AWS Glue  
D) Amazon Redshift

✅ **Correct Answer:** A

---

### 13. A company wants to migrate on-premises file shares to AWS while maintaining NFS access. Which Storage Gateway should they use?

A) Tape Gateway  
B) File Gateway  
C) Volume Gateway  
D) Object Gateway

✅ **Correct Answer:** B

---

### 14. Which AWS service can be used to move large datasets into AWS before using Storage Gateway?

A) AWS Snowball  
B) AWS Lambda  
C) AWS Batch  
D) Amazon SQS

✅ **Correct Answer:** A

---

### 15. Which AWS service allows lifecycle management of objects stored in S3 through Storage Gateway?

A) S3 Lifecycle Policies  
B) S3 Replication Rules  
C) AWS Config Rules  
D) Route 53 Policies

✅ **Correct Answer:** A

---

### 16. Which security feature encrypts data stored by AWS Storage Gateway?

A) AWS Key Management Service (KMS)  
B) AWS Shield  
C) AWS Firewall Manager  
D) AWS WAF

✅ **Correct Answer:** A

---

### 17. Which deployment model is supported for AWS Storage Gateway?

A) Hardware appliance only  
B) Virtual machine or hardware appliance  
C) Container deployment only  
D) Serverless deployment

✅ **Correct Answer:** B

---

### 18. Which scenario best fits AWS Storage Gateway usage?

A) Migrating relational databases to AWS  
B) Providing hybrid cloud file storage between on-premises systems and AWS  
C) Running Kubernetes clusters  
D) Hosting web APIs

✅ **Correct Answer:** B

---

### 19. Which AWS service stores the data uploaded through Storage Gateway File Gateway?

A) Amazon S3  
B) Amazon DynamoDB  
C) Amazon EFS  
D) Amazon Aurora

✅ **Correct Answer:** A

---

### 20. Which architecture best represents a hybrid storage setup using AWS Storage Gateway?

A) On-premises server → Storage Gateway → Amazon S3 → Lifecycle to Glacier  
B) On-premises server → EC2 → DynamoDB  
C) On-premises server → Route 53 → SQS  
D) On-premises server → Lambda → RDS

✅ **Correct Answer:** A

---

✅ These questions cover **important AWS Storage Gateway topics for SAA-C03**, including:

- Hybrid cloud storage architectures
    
- File Gateway, Volume Gateway, Tape Gateway
    
- Cached vs Stored volume modes
    
- S3 integration and lifecycle policies
    
- Monitoring and logging
    
- Security and encryption
    

---

💡 **Very Important SAA-C03 Hybrid Storage Comparison**

|Service|Purpose|
|---|---|
|**AWS Storage Gateway**|Hybrid storage integration|
|**AWS DataSync**|Online data transfer between on-prem and AWS|
|**AWS Snowball**|Offline data migration|
|**AWS Transfer Family**|Managed SFTP/FTPS/FTP file transfer|

---

If you'd like, I can also give you:

- **30 extremely difficult hybrid storage architecture questions (SAA exam level)**
    
- **A full AWS storage services comparison cheat sheet**
    
- **The top 25 AWS storage exam traps for SAA-C03.**