

Both **CloudWatch** and **CloudTrail** are AWS monitoring and logging services, but they **serve different purposes**.

---

## 🔹 **AWS CloudWatch**

**Purpose:** Monitor **operational health and performance metrics** of AWS resources and applications in **real-time**.

**Key Features:**

- Collects **metrics** from AWS resources (EC2, RDS, Lambda, etc.)
    
- Logs collection and analysis (**CloudWatch Logs**)
    
- Real-time **alerts and alarms** (CPU, memory, latency, errors)
    
- Custom metrics from applications
    
- Integration with **SNS**, **Lambda**, or **EC2 actions**
    
- Dashboards for monitoring key metrics
    

**Use Cases:**

- Monitor EC2 CPU utilization → trigger scaling
    
- Track Lambda invocation errors
    
- Monitor application logs
    
- Set alarms for unusual metrics
    
- Operational dashboards for real-time insight
    

**Exam Focus / Probable Scenarios:**

- “Alert when EC2 CPU exceeds 80%” → **CloudWatch Alarm**
    
- “Monitor application logs for errors” → **CloudWatch Logs**
    
- “Visualize metrics over time” → **CloudWatch Dashboard**
    

---

## 🔹 **AWS CloudTrail**

**Purpose:** Record **all API activity and management events** in your AWS account for **audit and compliance** purposes.

**Key Features:**

- Tracks **all API calls** (management & data events)
    
- Logs stored in **S3**, optionally sent to **CloudWatch Logs**
    
- Provides **who did what, when, and from where**
    
- Supports **insight events** for unusual API activity
    
- Useful for compliance audits (PCI DSS, HIPAA, GDPR)
    

**Use Cases:**

- Audit IAM changes (user creation, policy changes)
    
- Detect unauthorized API calls
    
- Investigate security incidents
    
- Maintain historical record of AWS account activity
    

**Exam Focus / Probable Scenarios:**

- “Audit which user deleted an S3 bucket” → **CloudTrail**
    
- “Track API calls for compliance or forensic analysis” → **CloudTrail**
    
- “Record management & data events” → **CloudTrail**
    
- “Detect unusual account activity” → **CloudTrail Insights**
    

---

## 🔹 **Key Differences**

|Feature|CloudWatch|CloudTrail|
|---|---|---|
|**Purpose**|Performance & operational monitoring|Audit & compliance (API logging)|
|**Data Type**|Metrics & logs|API calls & events|
|**Real-time Alerts**|✅|Limited (via CloudWatch integration)|
|**Long-term Storage**|Optional (logs)|✅ (S3, immutable)|
|**Use Case**|“Monitor resource health”|“Audit API activity”|
|**Integration**|Alarms, dashboards, Lambda|S3, CloudWatch Logs, Athena for analysis|

---

## 🔹 One-Line Summary

> **CloudWatch monitors metrics and logs in real-time for operational health, while CloudTrail records API activity for auditing and compliance.**

---

If you want, I can **create a combined cheat sheet for all AWS monitoring and logging services** (CloudWatch, CloudTrail, Config, GuardDuty, X-Ray) with **exam triggers and scenarios**—which is very handy for SAA-C03.

Do you want me to make that next?