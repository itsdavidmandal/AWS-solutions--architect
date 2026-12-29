# 🔄 AWS Data Pipeline

## What is AWS Data Pipeline?

**AWS Data Pipeline** is a **web service for orchestrating and automating data workflows**, enabling you to **move and transform data between AWS compute and storage services** on a scheduled basis.

> Think: **“Old-school AWS workflow scheduler for data movement.”**

---

## ⚠️ Important Context (VERY IMPORTANT FOR EXAM)

AWS Data Pipeline is considered **legacy**.

For most modern architectures, AWS recommends using:

- **AWS Glue**
    
- **AWS Step Functions**
    
- **Amazon EventBridge**
    
- **Managed Workflows for Apache Airflow (MWAA)**
    

If the exam question presents modern options, Data Pipeline is usually **NOT the best choice**.

---

# 🔹 What Data Pipeline Does

- Moves data between:
    
    - S3
        
    - RDS
        
    - DynamoDB
        
    - Redshift
        
    - EMR
        
- Supports:
    
    - Scheduling
        
    - Dependency tracking
        
    - Retry logic
        
    - Failure handling
        

---

# 🔹 Core Components

|Component|Purpose|
|---|---|
|**Pipeline Definition**|JSON-based workflow definition|
|**Activities**|Tasks (copy, transform, SQL query)|
|**Resources**|EC2 or EMR used to run tasks|
|**Schedule**|Cron-like scheduling|
|**Preconditions**|Run only if condition met|

---

# 🔹 Common Use Cases

- Periodic data copy between S3 and RDS
    
- ETL jobs before Glue existed
    
- Batch processing pipelines
    
- Scheduled SQL queries in Redshift
    

---

# 🔹 Architecture Example

```
S3 → Data Pipeline → EMR → Redshift
```

Or:

```
RDS → Data Pipeline → S3 backup
```

---

# 🧠 EXAM DECISION RULES

### Choose Data Pipeline When Question Says:

- “Scheduled data movement”
    
- “Legacy workflow”
    
- “Move data between AWS services”
    
- “Retry logic required”
    

👉 Only if modern services are NOT mentioned.

---

### Prefer Glue When:

- “ETL”
    
- “Schema discovery”
    
- “Data catalog”
    
- “Transform data”
    

---

### Prefer Step Functions When:

- “Serverless workflow orchestration”
    
- “Microservices workflow”
    
- “Event-driven processing”
    

---

### Prefer EventBridge When:

- “Event-triggered workflow”
    

---

# 🔥 Data Pipeline vs Glue vs Step Functions

|Feature|Data Pipeline|Glue|Step Functions|
|---|---|---|---|
|Purpose|Data workflow orchestration|ETL service|Workflow orchestration|
|Serverless|❌ Not fully|✅ Yes|✅ Yes|
|Modern service|❌ Legacy|✅ Yes|✅ Yes|
|Best for|Scheduled batch|Data transformation|Microservices flow|

---

# 🚨 Common Exam Traps

❌ Choosing Data Pipeline for new ETL solution  
✔ Choose **AWS Glue**

❌ Choosing Data Pipeline for microservice orchestration  
✔ Choose **Step Functions**

❌ Thinking Data Pipeline is real-time  
✔ It is batch/scheduled

---

# 🧠 One-Line Memory Trick

> **Old scheduled data workflows → Data Pipeline  
> Modern ETL → Glue  
> Modern workflows → Step Functions**

---

# Final SAA-C03 Summary

- Data Pipeline is a legacy workflow orchestration service
    
- Used for scheduled batch data movement
    
- Replaced in most cases by Glue or Step Functions
    
- Rarely correct if modern services are in answer options
    

---

If you want next, I can:

- 🔄 Compare Glue vs Data Pipeline vs Step Functions deeply
    
- 🧠 Create SAA-C03 workflow scenario questions
    
- 📊 Build a data orchestration decision tree
    
- Explain AWS Glue in exam-depth
    

Just tell me 👍