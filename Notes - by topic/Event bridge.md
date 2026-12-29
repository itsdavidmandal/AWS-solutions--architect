

# 🚌 **Amazon EventBridge**

**Amazon EventBridge** is a **serverless event bus service** that enables **event-driven architectures** by routing events from **AWS services, custom applications, and SaaS partners** to targets like Lambda, Step Functions, SQS, and SNS.

> Think: **“If something happens → automatically trigger something else.”**

---

## 🔹 What EventBridge Does

- Captures **events** from:
    
    - AWS services (EC2, S3, RDS, etc.)
        
    - Custom applications
        
    - SaaS providers (Zendesk, Shopify, etc.)
        
- **Filters events** using rules
    
- **Routes events** to targets automatically
    
- Enables **loosely coupled architectures**
    

---

## 🔹 Core Components

|Component|Purpose|
|---|---|
|**Event Bus**|Receives events (default, custom, partner)|
|**Event**|JSON message describing a state change|
|**Rule**|Filters events based on pattern|
|**Target**|AWS service that processes the event|

---

## 🔹 Types of Event Buses

|Bus Type|Use Case|
|---|---|
|**Default Event Bus**|AWS service events|
|**Custom Event Bus**|Application-generated events|
|**Partner Event Bus**|SaaS integrations|

---

## 🔹 Key Features

- **Fully serverless**
    
- Near real-time event delivery
    
- Schema Registry for event structure
    
- Built-in retry & DLQ support
    
- Cross-account event routing
    
- Native AWS service integrations
    

---

## 🔹 Use Cases

- Reacting to AWS resource changes
    
- Application decoupling
    
- Microservices communication
    
- Automation workflows
    
- SaaS-to-AWS integration
    

---

## 🔹 Security

- IAM policies for event access
    
- Resource-based policies for cross-account events
    
- Encryption in transit
    
- Works inside VPC (via targets)
    

---

## 🧠 **Exam Triggers & Decision Rules**

### Choose **EventBridge** when you see:

- _“Event-driven architecture”_
    
- _“React to AWS service changes”_
    
- _“Trigger Lambda on EC2/S3 events”_
    
- _“Decouple microservices”_
    
- _“SaaS integration”_
    

👉 **Answer:** **Amazon EventBridge**

---

### EventBridge vs Similar Services (Exam Favorite)

|Scenario|Correct Service|
|---|---|
|AWS service events|EventBridge|
|App-to-app messaging|SQS|
|Pub/Sub notifications|SNS|
|Workflow orchestration|Step Functions|
|Log analysis|OpenSearch|

---

## 🔥 Common Exam Traps

❌ “Use EventBridge for high-throughput queue processing”  
✔ Use **SQS**

❌ “Use EventBridge for workflow state management”  
✔ Use **Step Functions**

❌ “EventBridge stores messages long-term”  
✔ It routes events, not store them

---

## 📊 Comparison Table

|Feature|EventBridge|SNS|SQS|
|---|---|---|---|
|Pattern matching|✅ Yes|❌ No|❌ No|
|Event filtering|Advanced|Basic|❌|
|Fan-out|✅ Yes|✅ Yes|❌|
|Message storage|❌|❌|✅|
|Event-driven apps|✅ Best|Partial|❌|

---

## 🧠 One-Line Memory Trick

> **If something happens → EventBridge**

---

## ✅ Final Summary

> **Amazon EventBridge is a serverless event bus that enables event-driven architectures by routing events from AWS services, applications, and SaaS partners to downstream targets.**

---

