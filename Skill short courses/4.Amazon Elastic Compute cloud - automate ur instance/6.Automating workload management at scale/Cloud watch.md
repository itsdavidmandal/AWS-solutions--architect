
---

## **1. Overview**

AWS CloudWatch is a **monitoring and observability service** for AWS resources and applications running on AWS or on-premises.  
It collects **metrics, logs, and events** in real-time to provide **visibility into system performance, resource utilization, and operational health**.

**Key Capabilities:**

- Monitoring metrics for AWS services and custom applications
    
- Collecting and analyzing logs
    
- Triggering alarms and automated actions
    
- Visualizing operational data in dashboards
    
- Observability for hybrid and multi-cloud environments
    

---

## **2. CloudWatch Elements**

CloudWatch consists of several core elements:

### **2.1 Metrics**

- **Definition:** A time-ordered set of data points representing system behavior.
    
- **Types:**
    
    - **AWS provided metrics:** CPU utilization, memory, disk I/O, network I/O
        
    - **Custom metrics:** Defined by users to monitor specific application behavior
        
- Metrics are **collected at regular intervals** (default: 1-minute for standard, 1-second for high-resolution metrics)
    

### **2.2 Dimensions**

- **Definition:** Name/value pairs that **categorize metrics**.
    
- **Purpose:** Helps you filter and aggregate metrics meaningfully.
    
- **Example:**
    
    - Metric: CPUUtilization
        
    - Dimension: InstanceId = i-0123456789abcdef
        

### **2.3 Dashboards**

- **Definition:** Customizable **visual representations** of metrics.
    
- **Features:**
    
    - Can display multiple widgets: line graphs, stacked graphs, numbers, and text
        
    - Can include metrics from multiple accounts and regions
        
    - Supports custom layout and interactive filtering
        

### **2.4 Alarms**

- **Definition:** Trigger automated actions when metrics cross a **threshold**.
    
- **Actions Supported:**
    
    - Send notifications via SNS
        
    - Auto-scale EC2 instances
        
    - Stop, terminate, reboot instances
        
    - Trigger Lambda functions
        
- **Alarm States:**
    
    - OK: Metric is within threshold
        
    - ALARM: Metric exceeds threshold
        
    - INSUFFICIENT_DATA: Not enough data points
        

---

## **3. Observability with CloudWatch**

CloudWatch provides **full-stack observability** across applications, infrastructure, and services.

### **Key Components for Observability:**

1. **Metrics** – quantitative measures of system performance
    
2. **Logs** – text-based records of application and OS activity
    
3. **Events** – notifications of system changes or scheduled tasks
    
4. **Traces (via X-Ray integration)** – detailed request flows for applications
    

**Use Cases:**

- Detect and diagnose performance bottlenecks
    
- Identify errors in applications
    
- Monitor resource utilization and optimize costs
    
- Support compliance and security audits
    

---

## **4. Data Collection and Retention**

### **4.1 Data Collection**

- **AWS default metrics**: Collected automatically at 1-minute intervals (standard)
    
- **Custom metrics**: Collected via CloudWatch API or CloudWatch Agent
    
- **High-resolution metrics**: Collected at 1-second intervals for real-time monitoring
    

### **4.2 Data Retention**

|Metric Type|Data Retention|
|---|---|
|**1-minute metrics**|15 days|
|**5-minute metrics**|63 days|
|**1-hour metrics**|455 days|

- Retention ensures historical analysis for trends, capacity planning, and compliance reporting.
    

---

## **5. Metrics Provided by the CloudWatch Agent**

The **CloudWatch Agent** collects **detailed OS and application metrics** from EC2 or on-premises servers.

### **5.1 Operating System Metrics**

- CPU:
    
    - Utilization per core or aggregate
        
- Memory:
    
    - Used, free, cached memory
        
- Disk:
    
    - Read/write operations
        
    - Disk space utilization
        
    - Disk inodes
        
- Network:
    
    - Bytes sent/received
        
    - Packet errors
        

### **5.2 Application & Custom Metrics**

- Logs from:
    
    - Web servers (Apache, Nginx)
        
    - Databases (MySQL, PostgreSQL)
        
    - Custom scripts or business applications
        
- Can define **custom namespace metrics** for application-specific KPIs
    

### **5.3 Integration**

- Works with **CloudWatch Logs**, **Events**, and **Dashboards**
    
- Enables **real-time observability** and actionable alarms
    

---

## **6. Summary / Quick Reference**

|Element|Purpose|
|---|---|
|Metrics|Quantitative system or application data points|
|Dimensions|Categorize metrics using name/value pairs|
|Dashboards|Visualize metrics and logs in one view|
|Alarms|Trigger automated actions based on thresholds|
|Observability|Full-stack monitoring using metrics, logs, events, traces|
|Data Retention|1-min → 15d, 5-min → 63d, 1-hr → 455d|
|CloudWatch Agent Metrics|OS (CPU, memory, disk, network) + Custom application metrics|

---

**Exam/Interview Tips:**

- CloudWatch = monitoring + observability + automation
    
- Default metrics = AWS service metrics; custom metrics via Agent or API
    
- Dashboards and alarms are **key to real-time monitoring and incident response**
    
- High-resolution metrics allow 1-second granularity monitoring
    
- CloudWatch Agent is needed for **memory and disk metrics**, not available by default
    

---

![](attachments/Pasted%20image%2020251130235107.png)

![](attachments/Pasted%20image%2020251130235139.png)
