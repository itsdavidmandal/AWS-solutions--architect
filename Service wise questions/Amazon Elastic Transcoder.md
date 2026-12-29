[Amazon Elastic Transcoder](../Notes%20-%20by%20topic/Amazon%20Elastic%20Transcoder.md)

Here are **20 AWS SAA-C03–level questions on Amazon Elastic Transcoder**, covering **architecture, use cases, pipelines, presets, security, and integrations**.

---

# Amazon Elastic Transcoder – SAA-C03 Practice Questions

---

### 1. What is the primary function of Amazon Elastic Transcoder?

A) Hosting live video streams  
B) Converting media files from one format to another  
C) Distributing content globally  
D) Storing video files

✅ **Correct Answer:** B  
**Explanation:** Amazon Elastic Transcoder converts media files (audio/video) into formats that are compatible with different devices.

---

### 2. Which AWS service is typically used as the input storage location for Amazon Elastic Transcoder jobs?

A) Amazon EFS  
B) Amazon S3  
C) Amazon RDS  
D) Amazon DynamoDB

✅ **Correct Answer:** B

---

### 3. Where does Amazon Elastic Transcoder store the transcoded output files?

A) Amazon EC2  
B) Amazon S3  
C) Amazon Glacier  
D) Amazon EBS

✅ **Correct Answer:** B

---

### 4. What is a **pipeline** in Amazon Elastic Transcoder?

A) A workflow for deploying Lambda functions  
B) A configuration that specifies input/output buckets and processing settings  
C) A video streaming endpoint  
D) A database connection

✅ **Correct Answer:** B

---

### 5. Which component defines the encoding settings used when transcoding media files?

A) Pipeline  
B) Preset  
C) Job Template  
D) Media Package

✅ **Correct Answer:** B

---

### 6. What is the purpose of **presets** in Elastic Transcoder?

A) To store encryption keys  
B) To define output format settings like bitrate, resolution, and codec  
C) To control S3 permissions  
D) To schedule transcoding jobs

✅ **Correct Answer:** B

---

### 7. A company wants to transcode uploaded videos automatically when they are placed in an S3 bucket. Which service can trigger the transcoding process?

A) AWS Lambda  
B) Amazon Redshift  
C) Amazon EMR  
D) AWS Batch

✅ **Correct Answer:** A

---

### 8. Which AWS service can be used to distribute the transcoded video files globally with low latency?

A) Amazon CloudFront  
B) Amazon Route 53  
C) AWS Direct Connect  
D) Amazon VPC

✅ **Correct Answer:** A

---

### 9. Which encryption method can Elastic Transcoder use to protect media files stored in Amazon S3?

A) SSE-S3  
B) SSE-KMS  
C) Client-side encryption  
D) All of the above

✅ **Correct Answer:** D

---

### 10. What is a **job** in Amazon Elastic Transcoder?

A) A request to transcode a media file  
B) A Lambda function execution  
C) A storage operation  
D) A monitoring alert

✅ **Correct Answer:** A

---

### 11. Which feature allows Elastic Transcoder to generate multiple output formats from a single input file?

A) Multiple Presets per Job  
B) Multiple Pipelines  
C) Multi-Region Processing  
D) Dynamic Streaming

✅ **Correct Answer:** A

---

### 12. Which AWS service can monitor Elastic Transcoder metrics such as job errors and processing time?

A) Amazon CloudWatch  
B) AWS Config  
C) AWS Inspector  
D) AWS X-Ray

✅ **Correct Answer:** A

---

### 13. Which AWS service can record API activity related to Elastic Transcoder for auditing purposes?

A) AWS CloudTrail  
B) AWS Config  
C) Amazon CloudWatch  
D) AWS Trusted Advisor

✅ **Correct Answer:** A

---

### 14. A company wants to restrict access to the transcoded output videos stored in S3. Which feature should be used?

A) IAM policies or S3 bucket policies  
B) AWS WAF  
C) AWS Shield  
D) AWS Firewall Manager

✅ **Correct Answer:** A

---

### 15. Which device types commonly require different transcoded formats?

A) Smartphones  
B) Tablets  
C) Smart TVs  
D) All of the above

✅ **Correct Answer:** D

---

### 16. Which of the following best describes a common architecture for video processing using Elastic Transcoder?

A) User uploads video → S3 → Elastic Transcoder → S3 output → CloudFront delivery  
B) User uploads video → EC2 → DynamoDB → CloudFront  
C) User uploads video → Lambda → RDS  
D) User uploads video → EFS → Route 53

✅ **Correct Answer:** A

---

### 17. Which feature allows Elastic Transcoder to insert watermarks into output videos?

A) Presets  
B) Pipeline Settings  
C) Watermark Configuration  
D) Media Templates

✅ **Correct Answer:** C

---

### 18. Which AWS service can be used to automate workflows involving Elastic Transcoder jobs?

A) AWS Step Functions  
B) AWS Batch  
C) AWS Glue  
D) Amazon Aurora

✅ **Correct Answer:** A

---

### 19. A company wants to send notifications when transcoding jobs complete successfully or fail. Which service should be used?

A) Amazon SNS  
B) Amazon SQS  
C) Amazon MQ  
D) AWS AppSync

✅ **Correct Answer:** A

---

### 20. Which statement about Amazon Elastic Transcoder is TRUE?

A) It requires managing EC2 instances  
B) It is a fully managed media transcoding service  
C) It only supports audio files  
D) It cannot integrate with other AWS services

✅ **Correct Answer:** B

---

✅ These questions cover **important Elastic Transcoder topics for SAA-C03**, including:

- Pipelines
    
- Presets
    
- Jobs
    
- Media processing architecture
    
- S3 integration
    
- Automation with Lambda
    
- Security and encryption
    
- Monitoring and notifications
    

---

💡 **Important exam tip:**  
For the **SAA-C03 exam**, AWS often prefers **AWS Elemental MediaConvert** instead of Elastic Transcoder for modern media processing architectures.

---

If you want, I can also generate:

- **20 harder scenario-based questions on media services (Elastic Transcoder + MediaConvert)**
    
- **A comparison table: Elastic Transcoder vs MediaConvert vs MediaLive vs MediaPackage (very important for SAA)**
    
- **A cheat sheet of all AWS media services used in the exam.**