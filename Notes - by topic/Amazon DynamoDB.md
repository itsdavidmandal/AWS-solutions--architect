# Amazon DynamoDB — AWS SAA-C03 Detailed Study Notes

---

# 1. What the Service Is

**Amazon DynamoDB** is a **fully managed, serverless NoSQL database service** designed for applications that require **single-digit millisecond latency and massive scalability**.

It is a **key-value and document database**.

DynamoDB automatically handles:

- scaling
    
- replication
    
- hardware management
    
- patching
    
- backups
    

It is used for **high-performance applications that require extremely fast read and write operations**.

Example item:

```json
{
  "UserID": "12345",
  "Name": "David",
  "Email": "david@example.com"
}
```

Example architecture:

```text
Mobile App → API → Lambda → DynamoDB
```

---

# 2. The Problem the Service Solves

Traditional relational databases struggle with modern high-scale applications.

Problems include:

---

### Limited Horizontal Scaling

Relational databases scale primarily **vertically**.

Example:

```text
Add more CPU
Add more RAM
```

Eventually this becomes expensive and limited.

---

### High Traffic Applications

Applications such as:

- gaming
    
- social media
    
- e-commerce
    

require **millions of requests per second**.

Traditional databases cannot handle such workloads easily.

---

### Operational Overhead

Database administrators must manage:

- replication
    
- failover
    
- scaling
    
- patching
    

---

DynamoDB solves these problems by providing:

- **fully managed NoSQL database**
    
- **automatic scaling**
    
- **high availability across AZs**
    
- **extremely fast performance**
    

---

# 3. Core Concepts and Components

---

# Tables

A DynamoDB **table** stores data.

Each table contains:

- items
    
- attributes
    

Example:

```text
Users Table
```

---

# Items

An **item** represents a row in the table.

Example item:

```json
{
  "UserID": "123",
  "Name": "Alice",
  "Age": 30
}
```

---

# Attributes

Attributes are fields within an item.

Example:

```text
UserID
Name
Age
Email
```

---

# Primary Keys

Each DynamoDB table must have a **primary key**.

Two types exist.

---

### Partition Key

Single attribute used to uniquely identify items.

Example:

```text
UserID
```

---

### Composite Key

Two attributes:

|Key|Purpose|
|---|---|
|Partition Key|determines storage partition|
|Sort Key|allows sorting of items|

Example:

```text
UserID (Partition Key)
OrderDate (Sort Key)
```

---

# Secondary Indexes

Indexes allow querying data using attributes other than the primary key.

Two types exist.

---

### Global Secondary Index (GSI)

Allows different partition and sort keys.

Example:

```text
Email → lookup user
```

---

### Local Secondary Index (LSI)

Uses same partition key but different sort key.

Example:

```text
UserID + OrderAmount
```

---

# DynamoDB Streams

Streams capture **real-time data changes** in tables.

Example events:

- item created
    
- item updated
    
- item deleted
    

Used for event-driven architectures.

Example:

```text
DynamoDB → Stream → Lambda
```

---

# 4. How the Service Works (Architecture Explanation)

---

### DynamoDB Architecture

```text
Application
     │
     ▼
DynamoDB API
     │
     ▼
DynamoDB Partition Layer
     │
     ▼
Distributed Storage Across AZs
```

DynamoDB automatically partitions data based on partition keys.

---

### Request Flow

```text
Client Request
      │
      ▼
DynamoDB API
      │
      ▼
Partition Key Hashing
      │
      ▼
Storage Node
      │
      ▼
Response Returned
```

---

### Event Processing Example

```text
DynamoDB Table
      │
      ▼
DynamoDB Streams
      │
      ▼
Lambda Function
```

Used for event-driven processing.

---

# 5. Key Features and Capabilities

---

# Fully Managed

AWS manages:

- infrastructure
    
- replication
    
- scaling
    
- failover
    

---

# Massive Scalability

DynamoDB can scale to:

```text
Millions of requests per second
```

---

# Single-Digit Millisecond Latency

Read and write operations typically complete in **single-digit milliseconds**.

---

# Built-in High Availability

Data is automatically replicated across **multiple Availability Zones**.

---

# Flexible Data Model

Supports:

- key-value data
    
- document-style data
    

---

# Global Tables

DynamoDB Global Tables provide **multi-region replication**.

Example:

```text
US Region ↔ EU Region
```

Used for global applications.

---

# 6. Real Architecture Examples

---

# Example 1 — Serverless Application Backend

```text
Users
 │
 ▼
API Gateway
 │
 ▼
Lambda
 │
 ▼
DynamoDB
```

Common serverless architecture.

---

# Example 2 — Gaming Leaderboard

```text
Players
 │
 ▼
Game Server
 │
 ▼
DynamoDB
```

Handles millions of requests.

---

# Example 3 — IoT Data Storage

```text
IoT Devices
      │
      ▼
AWS IoT Core
      │
      ▼
DynamoDB
```

Stores telemetry data.

---

# 7. Service Comparisons

---

# DynamoDB vs RDS

|Feature|DynamoDB|RDS|
|---|---|---|
|Database type|NoSQL|Relational|
|Query language|API-based|SQL|
|Scaling|automatic horizontal|limited|

---

# DynamoDB vs Aurora

|Feature|DynamoDB|Aurora|
|---|---|---|
|Database type|NoSQL|Relational|
|Query support|limited|SQL|
|scalability|massive|high but structured|

---

# DynamoDB vs ElastiCache

|Feature|DynamoDB|ElastiCache|
|---|---|---|
|persistence|Yes|optional|
|database|Yes|caching layer|
|durability|High|lower|

---

# 8. Security Model

---

# IAM Integration

Access to DynamoDB is controlled using IAM policies.

Example:

```text
Allow ReadItem
Allow WriteItem
```

---

# Encryption

DynamoDB supports encryption:

- at rest using AWS KMS
    
- in transit using TLS
    

---

# VPC Endpoints

DynamoDB can be accessed privately using **VPC endpoints**.

---

# Fine-Grained Access Control

Access can be restricted to specific attributes or items.

---

# 9. Scaling and Performance Characteristics

---

# Automatic Partitioning

DynamoDB automatically distributes data across partitions.

---

# Provisioned vs On-Demand Capacity

Two capacity modes exist.

|Mode|Description|
|---|---|
|Provisioned|predefined throughput|
|On-Demand|automatic scaling|

---

# Read Consistency

Two read types:

|Type|Description|
|---|---|
|Eventually Consistent|faster|
|Strongly Consistent|guaranteed latest data|

---

# Global Tables

Multi-region active-active replication.

---

# 10. When to Use the Service

Use DynamoDB when:

- building serverless applications
    
- requiring extremely high throughput
    
- needing low latency database access
    
- building global applications
    

Examples:

- gaming platforms
    
- IoT applications
    
- social media apps
    
- mobile backends
    

---

# 11. When NOT to Use the Service

Do not use DynamoDB when:

|Scenario|Better Service|
|---|---|
|complex relational queries|Aurora|
|large analytical workloads|Redshift|
|complex joins|relational databases|

---

# 12. Exam Triggers (Important for AWS SAA)

Key phrases indicating **DynamoDB**:

- "NoSQL database"
    
- "single-digit millisecond latency"
    
- "massive scalability"
    
- "serverless database"
    

---

# 13. Common Exam Scenarios

---

### Scenario 1

A gaming platform needs **a database capable of handling millions of requests per second with low latency**.

Correct answer:

**DynamoDB**

---

### Scenario 2

A serverless application built with **Lambda requires a highly scalable backend database**.

Correct answer:

**DynamoDB**

---

### Scenario 3

An application requires **multi-region active-active database replication**.

Correct answer:

**DynamoDB Global Tables**

---

# 14. Common Exam Traps

---

### Trap 1 — Choosing RDS

RDS may struggle with extremely high scale workloads.

---

### Trap 2 — Choosing Aurora

Aurora is relational and better for SQL workloads.

---

### Trap 3 — Using DynamoDB for analytics

DynamoDB is not designed for heavy analytical queries.

---

# 15. Memory Trick

Think:

```text
DynamoDB = Serverless NoSQL Database
```

or

```text
Massive Scale + Millisecond Latency
```

---

# 16. Final Architect-Level Summary

Amazon DynamoDB is a **fully managed, serverless NoSQL database designed for massive scale and low-latency applications**.

Its architecture distributes data across multiple partitions and Availability Zones, enabling **automatic scaling and extremely high throughput** without operational management.

From a cloud architect perspective, DynamoDB is the **best choice for high-performance, event-driven, and serverless applications that require fast key-value access and global scalability**.