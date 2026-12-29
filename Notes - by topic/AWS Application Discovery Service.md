# AWS Application Discovery Service

---

# 1. What the Service Is

**AWS Application Discovery Service** is a **migration planning tool that collects information about on-premises data centers to help organizations migrate applications to AWS**.

It gathers detailed data about:

- servers
    
- applications
    
- dependencies
    
- network traffic
    
- resource utilization
    

This information helps organizations understand their existing infrastructure and plan cloud migration strategies.

In simple terms:

**Application Discovery Service scans and analyzes on-premise environments to prepare them for AWS migration.**

Example workflow:

```text
On-Premises Data Center
        │
Application Discovery Service
        │
Infrastructure Analysis
        │
Migration Planning
        │
Move workloads to AWS
```

---

# 2. The Problem the Service Solves

When organizations migrate to AWS, they often face major challenges due to limited visibility into their existing infrastructure.

Common problems include:

|Problem|Explanation|
|---|---|
|Unknown dependencies|Applications communicate with many unknown systems|
|Infrastructure complexity|Hundreds or thousands of servers|
|Migration risk|Migrating systems without understanding relationships|
|Poor migration planning|Lack of accurate infrastructure data|
|Resource estimation|Hard to determine required cloud resources|

AWS Application Discovery Service solves these problems by:

- automatically discovering infrastructure components
    
- mapping application dependencies
    
- collecting performance metrics
    

This helps create **accurate migration strategies**.

---

# 3. Core Concepts and Components

### Discovery Agents

Discovery agents are small software components installed on servers to collect detailed data.

They gather:

- CPU usage
    
- memory utilization
    
- disk usage
    
- network traffic
    
- application dependencies
    

Example:

```text
Server
   │
Discovery Agent
   │
Collected Metrics
```

---

### Agentless Discovery

For environments where installing agents is not possible, AWS provides **agentless discovery**.

Agentless discovery uses:

- VMware integration
    

It collects infrastructure metadata without installing software on servers.

---

### Data Collection

The service collects multiple types of data.

|Data Type|Purpose|
|---|---|
|Server configuration|CPU, RAM, OS|
|Performance metrics|Resource utilization|
|Network connections|Dependency mapping|
|Application metadata|Application identification|

---

### Migration Hub Integration

Discovery data is displayed in **AWS Migration Hub**, which provides a central dashboard for migration tracking.

Example:

```text
Discovery Service
       │
Migration Hub
       │
Migration Planning Dashboard
```

---

# 4. How the Service Works (Architecture Explanation)

### Discovery Workflow

```text
On-Prem Servers
       │
Discovery Agent / Agentless
       │
Data Collection
       │
AWS Application Discovery Service
       │
AWS Migration Hub
       │
Migration Planning
```

Steps:

1. Install discovery agents or configure agentless discovery.
    
2. Agents collect infrastructure metrics.
    
3. Data is sent securely to AWS.
    
4. Migration Hub analyzes infrastructure.
    
5. Migration plan is developed.
    

---

### Dependency Mapping

```text
Application Server
       │
Database Server
       │
File Server
```

Discovery Service identifies these dependencies, ensuring applications are migrated together.

---

### Migration Planning Example

```text
On-Prem Workload
        │
Discovery Analysis
        │
Migration Strategy
        │
Move to EC2 / RDS / Containers
```

---

# 5. Key Features and Capabilities

### 1. Infrastructure Discovery

Automatically identifies servers and applications in the data center.

---

### 2. Dependency Mapping

Shows how applications interact with each other.

This helps prevent migration failures.

---

### 3. Performance Metrics Collection

Collects historical performance data such as:

- CPU usage
    
- memory usage
    
- disk activity
    

---

### 4. Migration Planning

Helps estimate required AWS resources.

---

### 5. Migration Hub Integration

Data is centralized within **AWS Migration Hub**.

---

### 6. Secure Data Transfer

Discovery data is transmitted securely to AWS.

---

# 6. Real Architecture Examples

---

## Example 1 — Data Center Assessment

```text
On-Prem Servers
      │
Discovery Agent
      │
Application Discovery Service
      │
Migration Hub
```

Purpose:

Analyze infrastructure before migration.

---

## Example 2 — Dependency Mapping

```text
Web Server
     │
Application Server
     │
Database Server
```

Discovery Service identifies dependencies for safe migration.

---

## Example 3 — Migration Resource Planning

```text
On-Prem Server
      │
CPU: 16 cores
RAM: 64 GB
      │
Discovery Analysis
      │
Recommended EC2 Instance
```

Purpose:

Select proper cloud instance types.

---

# 7. Service Comparisons

### Application Discovery Service vs AWS Migration Hub

|Feature|Discovery Service|Migration Hub|
|---|---|---|
|Purpose|Data collection|Migration dashboard|
|Function|Infrastructure discovery|Migration tracking|

---

### Application Discovery Service vs AWS Application Migration Service (MGN)

|Feature|Discovery Service|MGN|
|---|---|---|
|Purpose|Migration planning|Migration execution|
|Focus|Infrastructure analysis|Server replication|

---

### Application Discovery Service vs AWS DMS

|Feature|Discovery Service|AWS DMS|
|---|---|---|
|Purpose|Discover applications|Database migration|

---

# 8. Security Model

### Secure Data Transmission

Discovery data is encrypted when sent to AWS.

---

### IAM Integration

IAM controls:

- access to discovery data
    
- permissions for migration planning
    

---

### Agent Security

Discovery agents operate with limited privileges and collect infrastructure metadata only.

---

### VPC Integration

Communication between agents and AWS is secured.

---

# 9. Scaling and Performance Characteristics

Application Discovery Service is designed for **large enterprise data centers**.

|Feature|Behavior|
|---|---|
|Server discovery|Thousands of servers|
|Data collection|Continuous|
|Migration scale|Enterprise-scale environments|

---

# 10. When to Use the Service

Use Application Discovery Service when you need:

- data center infrastructure discovery
    
- migration planning
    
- dependency mapping
    
- server performance analysis
    

Typical use cases:

- enterprise cloud migration
    
- infrastructure audits
    
- migration resource planning
    

---

# 11. When NOT to Use the Service

Application Discovery Service should not be used when:

|Scenario|Better Service|
|---|---|
|Database migration|AWS DMS|
|Server migration|AWS Application Migration Service|
|Migration tracking|AWS Migration Hub|

---

# 12. Exam Triggers (Important for AWS SAA Exam)

Key phrases:

- "discover on-premises infrastructure"
    
- "map application dependencies"
    
- "plan migration to AWS"
    
- "analyze server performance before migration"
    
- "data center discovery"
    

These strongly indicate **AWS Application Discovery Service**.

---

# 13. Common Exam Scenarios

### Scenario 1

Requirement:

> Organization wants to analyze its **on-premises data center before migrating to AWS**.

Solution:

**AWS Application Discovery Service**

---

### Scenario 2

Requirement:

> Identify application dependencies across multiple servers before migration.

Solution:

**Application Discovery Service**

---

### Scenario 3

Requirement:

> Collect performance metrics from on-prem servers to determine AWS resource requirements.

Solution:

**Application Discovery Service**

---

# 14. Common Exam Traps

### Trap 1

Confusing **Application Discovery Service vs Migration Hub**.

Discovery Service collects data.

Migration Hub displays migration progress.

---

### Trap 2

Confusing **Discovery Service vs AWS Application Migration Service (MGN)**.

Discovery Service analyzes infrastructure.

MGN performs actual server migration.

---

### Trap 3

Using Discovery Service for database migration.

Database migration uses **AWS DMS**.

---

# 15. Memory Trick

Think:

```
Discovery Service = Discover your data center before migrating
```

Mnemonic:

**ADS → Analyze Data center Systems.**

---

# 16. Final Architect-Level Summary

AWS Application Discovery Service is a **migration planning tool that helps organizations analyze their on-premises infrastructure before moving to AWS**.

It collects data about:

- servers
    
- applications
    
- dependencies
    
- resource utilization
    

This information helps architects design efficient migration strategies and determine the appropriate AWS services for each workload.

From a cloud architect perspective, Application Discovery Service is a key component of **AWS migration frameworks**, often used alongside:

- **AWS Migration Hub**
    
- **AWS Application Migration Service**
    
- **AWS Database Migration Service**
    

to enable **large-scale enterprise cloud migrations**.