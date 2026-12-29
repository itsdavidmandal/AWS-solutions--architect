# AWS Application Migration Service (AWS MGN)

---

# 1. What the Service Is

**AWS Application Migration Service (AWS MGN)** is a **fully managed service that enables organizations to migrate entire applications from on-premises or other cloud environments to AWS with minimal downtime**.

It is designed for **lift-and-shift migrations**, meaning applications can be moved **without requiring major architectural changes**.

AWS MGN continuously replicates source servers into AWS and automatically converts them into AWS infrastructure.

Example:

```text
On-Premise Server
       │
       ▼
AWS Replication
       │
       ▼
Launch EC2 Instance in AWS
```

This enables companies to migrate:

- Physical servers
    
- Virtual machines
    
- Cloud instances
    

to **Amazon EC2 environments in AWS**.

---

# 2. The Problem the Service Solves

Organizations migrating to AWS face major challenges:

|Problem|Explanation|
|---|---|
|Application downtime|Migrations may disrupt business operations|
|Complex server conversion|Different infrastructure environments|
|Manual migration effort|Requires rebuilding servers|
|Risk of data loss|Improper migrations can corrupt systems|
|Infrastructure incompatibility|Different hypervisors and operating systems|

Example scenario:

```text
Company migrating 500 on-premise servers to AWS
Manual migration would take months
```

AWS Application Migration Service solves these issues by providing:

- **Automated server replication**
    
- **Minimal downtime cutover**
    
- **Automated EC2 conversion**
    
- **Continuous data synchronization**
    

---

# 3. Core Concepts and Components

## Source Servers

These are the **servers being migrated**.

Supported environments:

- Physical servers
    
- VMware
    
- Hyper-V
    
- Other cloud VMs
    

Example:

```text
On-Premise Linux Server
```

---

## Replication Agent

A **lightweight agent** installed on the source server.

Responsibilities:

- Captures block-level changes
    
- Sends data to AWS
    
- Maintains continuous replication
    

Example:

```text
Source Server
      │
Replication Agent
      │
      ▼
AWS Replication
```

---

## Replication Servers

These are temporary **AWS EC2 instances used to receive and process replicated data**.

They write replicated data into **Amazon EBS volumes**.

---

## Staging Area Subnet

A **temporary AWS environment** where replication occurs.

Architecture:

```text
VPC
 ├─ Staging Subnet
 │     └ Replication Servers
 └ Production Subnet
       └ Final EC2 Instances
```

---

## Launch Templates

Define how migrated servers will run in AWS.

Includes:

- Instance type
    
- Security groups
    
- Subnets
    
- Storage configuration
    

---

# 4. How the Service Works (Architecture Explanation)

### Migration Workflow

```text
Source Server
      │
      ▼
Replication Agent
      │
      ▼
AWS Replication Server
      │
      ▼
Amazon EBS Volumes
      │
      ▼
EC2 Instance Launch
```

---

### Detailed Migration Steps

1. Install replication agent on source server.
    
2. Data replication begins automatically.
    
3. AWS creates staging resources.
    
4. Continuous replication keeps AWS synchronized.
    
5. Test instances can be launched.
    
6. Final cutover occurs.
    
7. Production instance launched in AWS.
    

---

### Continuous Replication Architecture

```text
On-Premise Server
       │
       │ Block-level replication
       ▼
AWS Replication Server
       │
       ▼
EBS Volumes
       │
       ▼
EC2 Instance (when launched)
```

---

# 5. Key Features and Capabilities

|Feature|Description|
|---|---|
|Lift-and-shift migration|Move servers without redesign|
|Continuous replication|Data always synchronized|
|Minimal downtime|Cutover happens quickly|
|Automated conversion|Converts servers into EC2 instances|
|Migration testing|Launch test instances|
|Scalable migration|Supports thousands of servers|
|Cost-effective|Only pay for staging resources|

---

# 6. Real Architecture Examples

---

## Example 1: Data Center Migration

```text
On-Premise Data Center
      │
      ▼
AWS Application Migration Service
      │
      ▼
Amazon EC2 Instances
```

Used when companies migrate entire data centers.

---

## Example 2: VMware to AWS

```text
VMware VM
     │
     ▼
Replication Agent
     │
     ▼
AWS MGN
     │
     ▼
EC2 Instance
```

Allows VMware workloads to run on AWS.

---

## Example 3: Disaster Recovery Preparation

```text
Production Servers
       │
       ▼
Continuous Replication
       │
       ▼
AWS Environment Ready for Failover
```

---

# 7. Service Comparisons

## MGN vs AWS DMS

|Feature|Application Migration Service|Database Migration Service|
|---|---|---|
|Migration type|Entire servers|Databases|
|Use case|Lift-and-shift apps|DB migration|
|Replication type|Block-level|Database-level|

---

## MGN vs AWS DataSync

|Feature|MGN|DataSync|
|---|---|---|
|Data type|Full server|Files|
|Use case|Server migration|File transfer|

---

## MGN vs AWS Snowball

|Feature|MGN|Snowball|
|---|---|---|
|Migration method|Online replication|Offline transfer|
|Use case|Server migration|Large datasets|

---

# 8. Security Model

AWS MGN integrates with AWS security controls.

---

## IAM

IAM controls:

- Who can start migrations
    
- Who can launch servers
    
- Who can manage replication
    

Example permissions:

```text
mgn:CreateSourceServer
mgn:StartReplication
```

---

## Network Security

Replication traffic uses:

- HTTPS
    
- Secure network channels
    

Connectivity options:

|Option|Purpose|
|---|---|
|VPN|Secure connection to AWS|
|Direct Connect|Dedicated private network|

---

## Encryption

Encryption is supported:

|Encryption Type|Description|
|---|---|
|Data in transit|TLS encryption|
|Data at rest|EBS encryption via KMS|

---

## Access Logging

Migration activity can be monitored via:

- CloudWatch
    
- CloudTrail
    

---

# 9. Scaling and Performance Characteristics

AWS MGN is designed for **large-scale migrations**.

Capabilities:

|Feature|Description|
|---|---|
|Parallel migrations|Multiple servers simultaneously|
|Continuous replication|Near real-time synchronization|
|High scalability|Thousands of servers supported|
|Block-level replication|Efficient data transfer|

Migration performance depends on:

- Network bandwidth
    
- Disk change rate
    
- Server size
    

---

# 10. When to Use the Service

Use AWS Application Migration Service when:

- Migrating **entire servers to AWS**
    
- Performing **lift-and-shift migrations**
    
- Migrating **data centers to AWS**
    
- Moving **VMware workloads to AWS**
    

Typical use cases:

- Cloud adoption
    
- Data center exit
    
- Legacy application migration
    

---

# 11. When NOT to Use the Service

Do NOT use AWS MGN when:

|Scenario|Better Service|
|---|---|
|Database migration|AWS DMS|
|File system transfer|AWS DataSync|
|Large offline data migration|AWS Snowball|

---

# 12. Exam Triggers (Important for AWS SAA Exam)

Look for phrases like:

- **Lift-and-shift application migration**
    
- **Migrate servers to AWS**
    
- **Minimal downtime server migration**
    
- **Continuous server replication**
    

These strongly indicate:

```text
AWS Application Migration Service
```

---

# 13. Common Exam Scenarios

### Scenario 1

A company wants to **migrate 200 on-premise servers to AWS with minimal downtime**.

Solution:

```
AWS Application Migration Service
```

---

### Scenario 2

A company wants to **move VMware workloads to EC2 without modifying applications**.

Solution:

```
AWS Application Migration Service
```

---

### Scenario 3

An organization is performing a **data center migration to AWS**.

Solution:

```
AWS MGN
```

---

# 14. Common Exam Traps

|Trap|Why It’s Wrong|
|---|---|
|Choosing AWS DMS|DMS migrates databases only|
|Choosing DataSync|Used for files, not servers|
|Choosing Snowball|Used for offline bulk data|

---

# 15. Memory Trick

Think:

```
MGN = Move GeNeral servers
```

Or:

```
Application Migration = Server lift-and-shift
```

---

# 16. Final Architect-Level Summary

AWS Application Migration Service enables **large-scale lift-and-shift migrations of entire servers into AWS with minimal downtime**.

It works by **continuously replicating block-level data from source servers into AWS**, allowing organizations to launch EC2 instances that mirror their original systems.

From an architect’s perspective, AWS MGN is ideal for:

- Data center migrations
    
- Cloud adoption strategies
    
- Rapid lift-and-shift workloads
    

It allows organizations to move legacy workloads to AWS **quickly without redesigning applications**, enabling faster cloud transformation.