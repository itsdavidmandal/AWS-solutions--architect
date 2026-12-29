# Amazon Managed Service for Prometheus (AMP)

---

# 1. What the Service Is

**Amazon Managed Service for Prometheus (AMP)** is a **fully managed monitoring and metrics collection service compatible with Prometheus**.

It allows you to **collect, store, and analyze metrics from applications and infrastructure at scale** without managing Prometheus servers yourself.

Prometheus is a popular **open-source monitoring system** used widely in:

- Kubernetes environments
    
- Cloud-native applications
    
- Microservices architectures
    

AMP provides a **serverless Prometheus-compatible backend** that automatically scales to handle large volumes of metrics.

Example architecture:

```text
Application / Kubernetes
        │
        ▼
Prometheus Metrics (scraping)
        │
        ▼
Amazon Managed Service for Prometheus
        │
        ▼
Visualization via Grafana
```

AMP integrates directly with **Amazon Managed Grafana** for dashboards.

---

# 2. The Problem the Service Solves

Prometheus is widely used but running it yourself creates operational challenges.

Problems with self-managed Prometheus:

|Problem|Explanation|
|---|---|
|Scaling difficulty|Prometheus servers struggle with large workloads|
|High operational overhead|Must manage servers, storage, backups|
|Metrics storage limits|Large metrics datasets require special infrastructure|
|High availability complexity|Requires manual clustering|
|Maintenance burden|Monitoring infrastructure requires constant management|

Example scenario:

```text
Large Kubernetes cluster generating millions of metrics
Single Prometheus server becomes overloaded
```

Amazon Managed Service for Prometheus solves these issues by providing:

- **Fully managed Prometheus infrastructure**
    
- **Highly scalable metrics ingestion**
    
- **Long-term metrics storage**
    
- **Integration with AWS monitoring tools**
    

---

# 3. Core Concepts and Components

## Workspaces

A **workspace** is the primary container for metrics.

It stores:

- Prometheus metrics
    
- Time-series data
    

Example:

```text
Workspace: production-cluster-metrics
```

Applications push metrics into a workspace.

---

## Prometheus-Compatible APIs

AMP supports the **Prometheus HTTP API**.

This allows existing tools to work without modification.

Supported operations:

|Operation|Purpose|
|---|---|
|Remote Write|Send metrics|
|Query API|Retrieve metrics|
|Rules API|Define alert rules|

---

## Metrics

Metrics are **time-series data points** collected from applications.

Example metric:

```text
http_requests_total{service="api",status="200"} 1200
```

Components:

|Component|Meaning|
|---|---|
|Metric name|http_requests_total|
|Labels|service=api|
|Value|1200|
|Timestamp|Time of metric|

---

## Alerting Rules

AMP supports **Prometheus alerting rules**.

Example:

```text
Alert when CPU usage > 80%
```

These alerts can integrate with:

- Amazon SNS
    
- PagerDuty
    
- Alertmanager
    

---

## Integration with Amazon Managed Grafana

Grafana is used for:

- Metrics visualization
    
- Dashboard creation
    
- Monitoring insights
    

Example architecture:

```text
AMP → Grafana Dashboard
```

---

# 4. How the Service Works (Architecture Explanation)

### Metrics Collection Architecture

```text
Application / Containers
        │
        │ Metrics endpoint (/metrics)
        ▼
Prometheus Scraper
        │
        ▼
Remote Write
        │
        ▼
Amazon Managed Service for Prometheus
        │
        ▼
Metrics Storage
```

---

### Visualization Architecture

```text
Metrics stored in AMP
        │
        ▼
Amazon Managed Grafana
        │
        ▼
Dashboards
```

---

### Kubernetes Monitoring Example

```text
EKS Cluster
     │
     ▼
Prometheus Agents
     │
     ▼
Amazon Managed Service for Prometheus
     │
     ▼
Amazon Managed Grafana
```

This architecture is common for **cloud-native monitoring**.

---

# 5. Key Features and Capabilities

|Feature|Description|
|---|---|
|Fully managed Prometheus|No server management|
|High scalability|Handles millions of metrics|
|Prometheus API compatibility|Works with existing tools|
|Long-term metrics storage|Persistent time-series data|
|Integration with Grafana|Visualization dashboards|
|Secure metrics ingestion|IAM authentication|
|High availability|Managed by AWS|

---

# 6. Real Architecture Examples

---

## Example 1: Kubernetes Monitoring

```text
EKS Cluster
   │
   ▼
Prometheus Agent
   │
   ▼
Amazon Managed Service for Prometheus
   │
   ▼
Amazon Managed Grafana
```

Used for monitoring:

- Pods
    
- Nodes
    
- Container metrics
    

---

## Example 2: Microservices Monitoring

```text
Microservices
      │
      ▼
Prometheus Metrics
      │
      ▼
AMP
      │
      ▼
Grafana Dashboard
```

Used to monitor:

- API response times
    
- Error rates
    
- Service latency
    

---

## Example 3: Infrastructure Monitoring

```text
EC2 Instances
      │
      ▼
Node Exporter Metrics
      │
      ▼
AMP
```

Used for monitoring system metrics.

---

# 7. Service Comparisons

## AMP vs Amazon CloudWatch

|Feature|AMP|CloudWatch|
|---|---|---|
|Metrics type|Prometheus metrics|AWS native metrics|
|Use case|Kubernetes monitoring|AWS infrastructure monitoring|
|Query language|PromQL|CloudWatch metrics|

---

## AMP vs Self-Managed Prometheus

|Feature|AMP|Self-Managed Prometheus|
|---|---|---|
|Management|Fully managed|User-managed|
|Scalability|Automatic|Manual scaling|
|High availability|Built-in|Complex setup|

---

## AMP vs OpenSearch Monitoring

|Feature|AMP|OpenSearch|
|---|---|---|
|Data type|Metrics|Logs and analytics|
|Use case|Monitoring|Log analysis|

---

# 8. Security Model

AMP integrates with AWS security services.

---

## IAM Authentication

IAM controls:

- Who can push metrics
    
- Who can query metrics
    

Example permissions:

```text
aps:RemoteWrite
aps:QueryMetrics
```

---

## VPC Endpoints

AMP supports **private VPC endpoints**.

This ensures metrics ingestion stays within the AWS network.

---

## Encryption

Supported encryption:

|Type|Description|
|---|---|
|Data in transit|TLS encryption|
|Data at rest|AWS-managed encryption|

---

## Audit Logging

Integration with:

- CloudTrail
    
- CloudWatch Logs
    

---

# 9. Scaling and Performance Characteristics

Amazon Managed Service for Prometheus is built for **high-scale monitoring environments**.

Capabilities:

|Feature|Description|
|---|---|
|Millions of metrics per second|Large-scale ingestion|
|Automatic scaling|No capacity management|
|Highly available storage|Distributed infrastructure|

This makes it ideal for:

- Large Kubernetes clusters
    
- High-volume microservices environments
    

---

# 10. When to Use the Service

Use AMP when:

- Monitoring **Kubernetes environments**
    
- Collecting **Prometheus metrics**
    
- Running **microservices architectures**
    
- Handling **large-scale metrics ingestion**
    

Typical workloads:

- EKS monitoring
    
- Container performance metrics
    
- Distributed system monitoring
    

---

# 11. When NOT to Use the Service

Do NOT use AMP when:

|Scenario|Better Service|
|---|---|
|AWS infrastructure monitoring|CloudWatch|
|Log analytics|Amazon OpenSearch|
|Simple monitoring|CloudWatch Metrics|

---

# 12. Exam Triggers (Important for AWS SAA Exam)

Look for phrases like:

- **Prometheus-compatible monitoring**
    
- **Kubernetes metrics collection**
    
- **Prometheus metrics storage**
    
- **Cloud-native monitoring**
    

These strongly indicate:

```
Amazon Managed Service for Prometheus
```

---

# 13. Common Exam Scenarios

### Scenario 1

A company runs **Kubernetes workloads and needs Prometheus-compatible monitoring**.

Solution:

```
Amazon Managed Service for Prometheus
```

---

### Scenario 2

An organization wants to **store Prometheus metrics without managing Prometheus servers**.

Solution:

```
Amazon Managed Service for Prometheus
```

---

### Scenario 3

A DevOps team needs **metrics dashboards for Kubernetes workloads**.

Solution:

```
Amazon Managed Service for Prometheus + Amazon Managed Grafana
```

---

# 14. Common Exam Traps

|Trap|Why It’s Wrong|
|---|---|
|Choosing CloudWatch|CloudWatch uses different metrics model|
|Choosing OpenSearch|Used for log analytics|
|Choosing self-managed Prometheus|Requires operational overhead|

---

# 15. Memory Trick

Think:

```
Prometheus = Metrics Monitoring
AMP = Managed Prometheus
```

Or:

```
Kubernetes metrics → AMP
```

---

# 16. Final Architect-Level Summary

Amazon Managed Service for Prometheus provides a **fully managed, scalable backend for Prometheus metrics collection and storage**.

It enables organizations to monitor **cloud-native applications, containers, and Kubernetes clusters** without managing Prometheus infrastructure.

By integrating with **Amazon Managed Grafana**, AMP provides a powerful monitoring stack for modern microservices architectures.

From a cloud architect perspective:

**AMP enables large-scale, reliable monitoring of distributed applications using the Prometheus ecosystem while eliminating the operational burden of running Prometheus servers.**