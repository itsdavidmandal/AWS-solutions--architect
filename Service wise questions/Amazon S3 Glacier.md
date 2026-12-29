
[Amazon S3 Glacier](../Notes%20-%20by%20topic/Amazon%20S3%20Glacier.md)

Here are **20 AWS SAA-C03–level questions on Amazon S3 Glacier**, covering **archive storage, retrieval options, lifecycle policies, architecture, and best practices**.

---

# Amazon S3 Glacier – SAA-C03 Practice Questions

---

### 1. What is the primary purpose of Amazon S3 Glacier?

A) High-performance computing workloads  
B) Long-term, low-cost archival storage  
C) Hosting web applications  
D) Real-time analytics

✅ **Correct Answer:** B  
**Explanation:** Amazon S3 Glacier is designed for **secure, durable, and extremely low-cost storage for long-term data archiving and backup**.

---

### 2. Which Amazon S3 storage classes are designed specifically for archive storage? (Choose two)

A) S3 Glacier Instant Retrieval  
B) S3 Glacier Flexible Retrieval  
C) S3 Glacier Deep Archive  
D) S3 Standard

✅ **Correct Answers:** B, C

---

### 3. Which S3 Glacier storage class provides the lowest storage cost for long-term archival?

A) S3 Glacier Instant Retrieval  
B) S3 Glacier Flexible Retrieval  
C) S3 Glacier Deep Archive  
D) S3 Standard-IA

✅ **Correct Answer:** C

---

### 4. Which retrieval option allows access to archived data within minutes in S3 Glacier Flexible Retrieval?

A) Bulk Retrieval  
B) Standard Retrieval  
C) Expedited Retrieval  
D) Instant Retrieval

✅ **Correct Answer:** C

---

### 5. Which retrieval tier in S3 Glacier Flexible Retrieval is the most cost-effective but slowest?

A) Expedited Retrieval  
B) Standard Retrieval  
C) Bulk Retrieval  
D) Instant Retrieval

✅ **Correct Answer:** C

---

### 6. What is the typical retrieval time for **S3 Glacier Deep Archive**?

A) Seconds  
B) Minutes  
C) Hours  
D) Seconds to minutes

✅ **Correct Answer:** C  
**Explanation:** Glacier Deep Archive retrieval usually takes **12–48 hours depending on the retrieval tier**.

---

### 7. Which AWS feature automatically transitions objects from S3 Standard to Glacier storage?

A) S3 Lifecycle Policies  
B) S3 Replication  
C) S3 Versioning  
D) S3 Access Points

✅ **Correct Answer:** A

---

### 8. Which AWS service can be used to query archived data stored in S3 Glacier without restoring the entire dataset?

A) Amazon Athena  
B) Amazon Redshift  
C) AWS Glue  
D) Amazon Neptune

✅ **Correct Answer:** A

---

### 9. Which AWS feature ensures that archived data in Glacier remains durable?

A) 11 nines (99.999999999%) durability  
B) RAID replication  
C) Dedicated storage servers  
D) Backup snapshots

✅ **Correct Answer:** A

---

### 10. Which AWS service records API calls made to S3 Glacier?

A) AWS CloudTrail  
B) Amazon CloudWatch  
C) AWS Config  
D) AWS Inspector

✅ **Correct Answer:** A

---

### 11. Which AWS service monitors metrics related to S3 Glacier usage?

A) Amazon CloudWatch  
B) AWS Glue  
C) Amazon Athena  
D) AWS Batch

✅ **Correct Answer:** A

---

### 12. A company needs to archive compliance data for **7–10 years** at the lowest cost. Which storage class should they use?

A) S3 Standard  
B) S3 Standard-IA  
C) S3 Glacier Flexible Retrieval  
D) S3 Glacier Deep Archive

✅ **Correct Answer:** D

---

### 13. Which AWS feature ensures that archived data cannot be deleted or modified during a retention period?

A) S3 Object Lock  
B) S3 Replication  
C) S3 Versioning  
D) S3 Lifecycle

✅ **Correct Answer:** A

---

### 14. Which encryption option is available for data stored in S3 Glacier?

A) SSE-S3  
B) SSE-KMS  
C) Client-side encryption  
D) All of the above

✅ **Correct Answer:** D

---

### 15. Which S3 Glacier storage class allows immediate access to archived data without retrieval delay?

A) S3 Glacier Instant Retrieval  
B) S3 Glacier Flexible Retrieval  
C) S3 Glacier Deep Archive  
D) S3 Standard-IA

✅ **Correct Answer:** A

---

### 16. Which architecture best represents an automated archive workflow?

A) Application → S3 Standard → Lifecycle Policy → S3 Glacier Deep Archive  
B) Application → DynamoDB → Lambda  
C) Application → EC2 → Route 53  
D) Application → RDS → SQS

✅ **Correct Answer:** A

---

### 17. Which AWS service allows managing retention policies and legal hold requirements for archived data?

A) S3 Object Lock  
B) AWS Config  
C) AWS Firewall Manager  
D) AWS Shield

✅ **Correct Answer:** A

---

### 18. Which use case best fits Amazon S3 Glacier?

A) Real-time video streaming  
B) Backup and disaster recovery archives  
C) Running container workloads  
D) High-frequency transaction storage

✅ **Correct Answer:** B

---

### 19. Which AWS feature allows replication of archived objects across AWS Regions?

A) Cross-Region Replication (CRR)  
B) VPC Peering  
C) Direct Connect  
D) Route Tables

✅ **Correct Answer:** A

---

### 20. A company needs fast access to archived medical records within seconds while still maintaining low-cost archival storage. Which storage class should they use?

A) S3 Glacier Deep Archive  
B) S3 Glacier Flexible Retrieval  
C) S3 Glacier Instant Retrieval  
D) S3 Standard

✅ **Correct Answer:** C

---

✅ These questions cover **important SAA-C03 topics related to S3 Glacier**, including:

- Archive storage classes
    
- Retrieval tiers (expedited, standard, bulk)
    
- Lifecycle policies
    
- Compliance and retention (Object Lock)
    
- Durability and encryption
    
- Cost optimization strategies
    

---

💡 **Very Important SAA-C03 Storage Comparison**

|Storage Class|Retrieval Time|Use Case|
|---|---|---|
|**S3 Glacier Instant Retrieval**|Milliseconds|Rare access but fast retrieval|
|**S3 Glacier Flexible Retrieval**|Minutes to hours|Backup archives|
|**S3 Glacier Deep Archive**|12–48 hours|Long-term compliance archives|

---

If you'd like, I can also generate:

- **40 extremely difficult S3 exam questions (SAA exam difficulty)**
    
- **A complete S3 storage classes cheat sheet**
    
- **The 20 most common S3 traps in the AWS SAA-C03 exam.**