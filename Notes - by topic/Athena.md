

# 🎯 **Amazon Athena (SAA-C03)**

**Amazon Athena** is a **serverless, interactive query service** that lets you run **SQL queries directly on data in Amazon S3**.

No servers. No clusters. No provisioning.  
You pay **per query**.

💡 Think: **"SQL on S3"**

---

# ⭐ Key Concepts

### ✔ Serverless

No infrastructure to manage. AWS handles scaling automatically.

### ✔ Query S3 Data Using SQL

Athena uses **Presto/Trino** under the hood.  
You can query formats like:

- CSV
    
- JSON
    
- Parquet (best for performance)
    
- ORC
    
- Avro
    

### ✔ Pay Per Query

Cost = $5 per TB scanned  
(Which is why compression + columnar formats matter!)

### ✔ Fast

Queries can run in seconds depending on dataset structure.

### ✔ Supports S3 Data Lake

Athena is a core part of a **Lakehouse architecture**.

---

# 🔹 How Athena Works (Important!)

1. **Data stays in S3**
    
2. **Tables are defined using the Glue Data Catalog**
    
3. Athena uses **schema-on-read**:
    
    - Schema applied at query time (not stored data)
        
4. You run SQL queries from:
    
    - Athena console
        
    - JDBC/ODBC
        
    - BI tools (QuickSight)
        

---

# 🔥 Best Practices (Frequently Asked in Exam)

### 🔸 1. Use columnar formats (Parquet/ORC)

This reduces scanned data → reduces cost.

### 🔸 2. Partition your data

Partition by:

- Date
    
- Region
    
- User ID
    
- Event type
    

This improves performance dramatically.

### 🔸 3. Use Glue Crawler to automatically detect schema

Athena + Glue Crawler is a common exam combination.

### 🔸 4. Compress data (Gzip, Snappy)

Lower data scanned = lower cost.

### 🔸 5. Store query results in a dedicated S3 bucket

Athena writes output to S3 every time.

---

# 🔹 Use Cases (Know this!)

- Ad-hoc S3 data analysis
    
- Query logs (ALB logs, VPC Flow Logs, CloudFront logs)
    
- Data lake analytics
    
- BI dashboards via QuickSight
    
- Large-scale SQL analytics without a database
    
- ETL validation and exploration
    
- Joining data across multiple S3 folders/files
    

---

# 🔥 Common SAA-C03 Questions

### **1. “Need to run SQL queries on data in S3 without provisioning a database.”**

➡ **Use Amazon Athena**

---

### **2. “Which service is serverless, interactive, and uses SQL to query S3?”**

➡ **Athena**

---

### **3. “How to reduce Athena cost?”**

➡ Convert to **Parquet/ORC**, compress data, partition data, avoid scanning entire dataset.

---

### **4. “Which catalog does Athena use for table metadata?”**

➡ **AWS Glue Data Catalog**

---

### **5. “Query CloudTrail logs or ALB logs stored in S3”**

➡ **Athena is the optimal choice**

---

### **6. “Query data in S3 with schema-on-read”**

➡ **Athena**

---

# 🗂️ Athena vs Redshift Spectrum vs Glue ETL

|Feature|Athena|Redshift Spectrum|Glue ETL|
|---|---|---|---|
|Serverless|✔|✔|✖|
|Cost|Per TB scanned|Part of Redshift|Per job|
|Query Engine|Presto|Redshift engine|Spark|
|Use Case|Ad-hoc querying|Redshift + S3|ETL / transforms|
|Performance|Medium|High|N/A (ETL only)|

---

# 💡 Athena + Glue = Data Lake Core

Athena queries data  
Glue catalogs metadata  
S3 stores data

This trio shows up a lot in exam questions.

---
