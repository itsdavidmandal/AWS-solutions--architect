
**AWS Glue DataBrew** is a **visual, no-code data preparation tool** that helps clean, normalize, and transform data **without writing code**.

Think of it like:  
**Excel + Big Data + Automation + Glue ETL**, with a visual interface.

---

# ⭐ What DataBrew Is Used For

- Cleaning messy data
    
- Removing duplicates
    
- Normalizing formats
    
- Masking PII
    
- Converting column types
    
- Combining datasets
    
- Preparing data for:
    
    - ML
        
    - Analytics
        
    - Reporting
        
    - Data warehouses (Redshift, Athena, Snowflake)
        
    - Data lakes (S3)
        

---

# 🔹 Key Features (Important for SAA-C03)

## **1️⃣ No-code data preparation**

Over **250+ built-in transformations**:

- Remove nulls
    
- Format dates
    
- Extract from strings
    
- Fuzzy matching
    
- Regex extraction
    
- Encode categorical data
    
- Hashing/masking sensitive fields
    

---

## **2️⃣ Visual Profile of Data**

DataBrew can automatically profile your dataset to show:

- Missing values
    
- Outliers
    
- Column distributions
    
- Data types
    
- Correlations
    

Useful for **data quality assessment**.

---

## **3️⃣ Jobs for automation**

You can create:

- **Recipe jobs** → Apply transformations (recipes)
    
- **Profile jobs** → Analyze data structure & quality
    

Runs on a schedule.

---

## **4️⃣ Integrates with AWS Analytics Stack**

📌 Data sources you can connect to:

- **S3**
    
- **Glue Data Catalog**
    
- **Redshift**
    
- **RDS** (MySQL, PostgreSQL)
    
- **JDBC sources**
    

📌 Data destinations:

- **S3**
    
- Glue Catalog tables
    
- Redshift
    

---

## **5️⃣ Built for data analysts**

Unlike Glue ETL (Spark-based for developers), **DataBrew is for analysts or business users**.

---

# 🧠 When to Use DataBrew (Exam Scenarios)

### **Use DataBrew when:**

✔ You need **visual/no-code data cleaning**  
✔ Analysts (not engineers) need to transform data  
✔ You need fast, ad-hoc cleanup or repeated transformation  
✔ You must prepare data for ML or analytics  
✔ You need to standardize messy CSV/JSON/Parquet data

### **Do NOT use DataBrew when:**

❌ You need large-scale ETL pipelines with Spark → **Use AWS Glue ETL**  
❌ You require real-time streaming transformations → use **Kinesis Data Analytics / Lambda**  
❌ You need code-based ETL with Python/Scala → **Glue ETL Jobs**

---

# 🔥 Common SAA-C03 Exam Questions

### **1. “A data analyst needs to clean a dataset without coding.”**

➡ **Use AWS Glue DataBrew.**

---

### **2. “You need to identify missing values, duplicates, and outliers in a dataset visually.”**

➡ **DataBrew profile jobs.**

---

### **3. “Need to apply 250+ data transformations visually and schedule the job.”**

➡ **DataBrew recipe job.**

---

### **4. “You need to clean S3 data for ML.”**

➡ **DataBrew** (ML workflows heavily use DataBrew).

---

# 🗂️ DataBrew vs Glue ETL vs Athena (Comparison Table)

|Feature|DataBrew|Glue ETL|Athena|
|---|---|---|---|
|Code required|❌ No|✔ Python/Scala|❌ SQL|
|Purpose|Visual data cleaning|Big ETL pipelines|Query data in S3|
|Engines|Internal|Spark|Presto|
|Users|Analysts|Data engineers|SQL analysts|
|Output|S3, Glue Catalog|S3, Redshift|Queries only|

---

