
[Amazon Managed Service for Prometheus](../Notes%20-%20by%20topic/Amazon%20Managed%20Service%20for%20Prometheus.md)

Here are **20 AWS SAA-C03 level questions** focused on **Amazon Managed Service for Prometheus**.  
These questions cover **monitoring architecture, integrations, metrics collection, and observability best practices**.

---

# Amazon Managed Service for Prometheus — 20 Exam-Level Questions

### 1.

What is the primary purpose of Amazon Managed Service for Prometheus?

A) To store application logs  
B) To provide a fully managed, scalable Prometheus-compatible monitoring service  
C) To manage container orchestration  
D) To perform distributed tracing

✅ **Answer:** B  
**Explanation:** Amazon Managed Service for Prometheus (AMP) is a **fully managed Prometheus-compatible monitoring system** used to collect and analyze metrics.

---

### 2.

Amazon Managed Service for Prometheus is commonly used to monitor workloads running on which AWS service?

A) Amazon S3  
B) Amazon EKS  
C) AWS Lambda  
D) Amazon CloudFront

✅ **Answer:** B  
**Explanation:** AMP is widely used with **Kubernetes clusters such as Amazon EKS** to monitor containerized workloads.

---

### 3.

Which query language is used by Amazon Managed Service for Prometheus?

A) SQL  
B) PromQL  
C) GraphQL  
D) KQL

✅ **Answer:** B  
**Explanation:** Prometheus uses **PromQL (Prometheus Query Language)** to query metrics.

---

### 4.

Which AWS service is commonly used with Amazon Managed Service for Prometheus to visualize metrics?

A) Amazon QuickSight  
B) Amazon Managed Grafana  
C) AWS CloudTrail  
D) AWS Athena

✅ **Answer:** B  
**Explanation:** AMP integrates with **Amazon Managed Grafana** for dashboards and visualization.

---

### 5.

Which component is responsible for collecting metrics from applications in a Prometheus environment?

A) Exporters  
B) Load Balancers  
C) Gateways  
D) Controllers

✅ **Answer:** A

---

### 6.

What is the name of the storage container used in Amazon Managed Service for Prometheus?

A) Workspace  
B) Namespace  
C) Bucket  
D) Cluster

✅ **Answer:** A  
**Explanation:** AMP stores metrics in **Prometheus workspaces**.

---

### 7.

Which protocol is used to ingest metrics into Amazon Managed Service for Prometheus?

A) REST API  
B) Remote Write API  
C) GraphQL API  
D) WebSocket API

✅ **Answer:** B  
**Explanation:** Prometheus pushes metrics using the **Remote Write API**.

---

### 8.

Which AWS authentication method is used when sending metrics to Amazon Managed Service for Prometheus?

A) IAM authentication  
B) SSH authentication  
C) Kerberos authentication  
D) LDAP authentication

✅ **Answer:** A

---

### 9.

Which AWS service provides centralized monitoring across AWS resources but is **not Prometheus-based**?

A) AWS CloudWatch  
B) AWS X-Ray  
C) AWS Config  
D) AWS Trusted Advisor

✅ **Answer:** A  
**Explanation:** **Amazon CloudWatch** is AWS’s native monitoring service.

---

### 10.

Which type of metrics does Prometheus primarily collect?

A) Event-based metrics  
B) Time-series metrics  
C) Transaction logs  
D) Binary metrics

✅ **Answer:** B

---

### 11.

Which feature allows Prometheus to automatically detect targets to monitor in Kubernetes environments?

A) Auto Scaling  
B) Service Discovery  
C) Load Balancing  
D) Metric Streaming

✅ **Answer:** B

---

### 12.

Which AWS feature enables secure access to Amazon Managed Service for Prometheus endpoints without traversing the public internet?

A) Internet Gateway  
B) AWS PrivateLink  
C) NAT Gateway  
D) Elastic IP

✅ **Answer:** B

---

### 13.

What is the main advantage of using Amazon Managed Service for Prometheus instead of self-hosted Prometheus?

A) Reduced operational overhead  
B) Automatic scaling and managed storage  
C) Built-in high availability  
D) All of the above

✅ **Answer:** D

---

### 14.

Which of the following is commonly used to send Kubernetes metrics to AMP?

A) AWS CLI  
B) Prometheus server with remote write enabled  
C) AWS Lambda  
D) AWS DataSync

✅ **Answer:** B

---

### 15.

Which AWS service provides **distributed tracing**, often used alongside Prometheus monitoring?

A) AWS X-Ray  
B) AWS CloudTrail  
C) AWS Inspector  
D) AWS GuardDuty

✅ **Answer:** A

---

### 16.

Which Prometheus component exposes metrics from systems such as databases or operating systems?

A) Exporter  
B) Collector  
C) Listener  
D) Monitor

✅ **Answer:** A

---

### 17.

Which AWS architecture scenario would most benefit from Amazon Managed Service for Prometheus?

A) Monitoring containerized microservices running in Kubernetes  
B) Static website hosting on S3  
C) IAM policy auditing  
D) DNS routing

✅ **Answer:** A

---

### 18.

What type of data model does Prometheus use for storing metrics?

A) Graph-based model  
B) Time-series database model  
C) Relational database model  
D) Document-based model

✅ **Answer:** B

---

### 19.

Which AWS service is designed to provide **long-term metric storage and visualization for Prometheus workloads**?

A) Amazon Managed Grafana  
B) Amazon Managed Service for Prometheus  
C) AWS CloudWatch Logs  
D) AWS Athena

✅ **Answer:** B

---

### 20.

Which of the following best describes a **Prometheus metric label**?

A) Metadata that provides dimensions for metrics  
B) A type of log file  
C) A security tag for metrics  
D) A storage partition

✅ **Answer:** A

---

# Key SAA-C03 Concepts to Remember

### Prometheus Monitoring Architecture

|Component|Purpose|
|---|---|
|Prometheus Server|Collects and stores metrics|
|Exporters|Expose metrics from applications|
|Remote Write|Sends metrics to AMP|
|PromQL|Query language|
|Grafana|Visualization dashboards|

---

### AWS Observability Stack

|Tool|Purpose|
|---|---|
|Amazon Managed Service for Prometheus|Metrics monitoring|
|Amazon Managed Grafana|Visualization|
|Amazon CloudWatch|AWS resource monitoring|
|AWS X-Ray|Distributed tracing|

---

✅ **Common SAA-C03 Exam Trap**

Prometheus **collects metrics**, not logs.  
Logs → **CloudWatch Logs**

---

If you'd like, I can also give you:

- **15 very difficult scenario-based questions on Prometheus and Grafana** (similar to real SAA exam questions)
    
- A **clear comparison of CloudWatch vs Prometheus vs X-Ray vs Grafana** (very commonly tested in the exam)
    
- A **visual AWS observability architecture** that makes these services easy to remember.