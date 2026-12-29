# AWS Lambda — AWS SAA-C03 Detailed Study Notes

---

# 1. What the Service Is

**AWS Lambda** is a **serverless compute service that allows you to run code without provisioning or managing servers**.

You simply upload your code, and Lambda automatically:

- executes it
    
- scales it
    
- manages infrastructure
    
- handles availability
    

Lambda executes code **in response to events**.

Example events include:

- HTTP requests (API Gateway)
    
- file uploads (S3)
    
- database changes (DynamoDB Streams)
    
- messages (SQS, SNS)
    
- scheduled events (EventBridge)
    

Example architecture:

```text
User → API Gateway → Lambda → DynamoDB
```

Lambda is one of the **core services used in serverless architectures**.

---

# 2. The Problem the Service Solves

Traditional compute infrastructure requires:

- provisioning servers
    
- configuring operating systems
    
- managing scaling
    
- patching software
    
- maintaining high availability
    

This introduces operational overhead.

---

### Server Management Complexity

Developers must manage:

- EC2 instances
    
- scaling policies
    
- OS patches
    
- load balancers
    

---

### Idle Resource Costs

Servers run continuously even when not processing requests.

Example:

```text
EC2 running 24/7 for occasional workloads
```

This wastes resources.

---

### Scaling Challenges

Handling traffic spikes requires manual scaling configuration.

Example:

```text
Traffic spike → insufficient server capacity
```

---

Lambda solves these problems by providing **event-driven, fully managed compute**.

Key benefits:

- no server management
    
- automatic scaling
    
- pay only for execution time
    

---

# 3. Core Concepts and Components

---

# Lambda Function

A **Lambda function** is the unit of execution.

It contains:

- code
    
- runtime
    
- configuration
    

Example function:

```python
def handler(event, context):
    return "Hello from Lambda"
```

---

# Event

Lambda functions are triggered by **events**.

Examples:

|Event Source|Example|
|---|---|
|S3|file uploaded|
|API Gateway|HTTP request|
|DynamoDB|table update|
|EventBridge|scheduled task|

---

# Runtime

Lambda supports multiple programming languages.

Examples:

|Runtime|Language|
|---|---|
|Python|python3.11|
|Node.js|nodejs18|
|Java|OpenJDK|
|Go|Go runtime|

---

# Execution Environment

Lambda runs code in a **temporary execution environment**.

Environment includes:

- memory allocation
    
- CPU resources
    
- temporary storage
    

Each invocation runs in an isolated environment.

---

# Lambda Layers

Lambda layers allow sharing common libraries across multiple functions.

Example:

```text
Shared dependencies layer
```

---

# Concurrency

Lambda supports running **multiple executions simultaneously**.

Example:

```text
1000 concurrent requests → 1000 Lambda executions
```

---

# 4. How the Service Works (Architecture Explanation)

---

### Lambda Execution Flow

```text
Event Source
      │
      ▼
Lambda Service
      │
      ▼
Execution Environment
      │
      ▼
Function Code Runs
      │
      ▼
Response Returned
```

---

### Serverless API Architecture

```text
Client
 │
 ▼
API Gateway
 │
 ▼
Lambda Function
 │
 ▼
Database (DynamoDB)
```

---

### Event Processing Architecture

```text
S3 Upload
   │
   ▼
Lambda Trigger
   │
   ▼
Image Processing
   │
   ▼
Store Result in S3
```

---

# 5. Key Features and Capabilities

---

# Serverless Compute

No infrastructure to manage.

AWS handles:

- scaling
    
- provisioning
    
- maintenance
    

---

# Automatic Scaling

Lambda automatically scales based on incoming requests.

Example:

```text
1 request → 1 execution
1000 requests → 1000 executions
```

---

# Pay-per-Use Pricing

Lambda charges based on:

- number of requests
    
- execution duration
    
- memory allocated
    

---

# Event-Driven Execution

Lambda integrates with many AWS services.

Common triggers:

- S3
    
- DynamoDB
    
- SNS
    
- SQS
    
- EventBridge
    

---

# Stateless Execution

Lambda functions are stateless.

Each invocation runs independently.

---

# Short Execution Duration

Maximum execution time:

```text
15 minutes
```

---

# 6. Real Architecture Examples

---

# Example 1 — Serverless Web Backend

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

Used for scalable APIs.

---

# Example 2 — Image Processing Pipeline

```text
User Upload Image
       │
       ▼
Amazon S3
       │
       ▼
Lambda Trigger
       │
       ▼
Resize Image
       │
       ▼
Save Processed Image
```

Common serverless pattern.

---

# Example 3 — Scheduled Tasks

```text
EventBridge (cron job)
       │
       ▼
Lambda
       │
       ▼
Data Processing
```

Used for automated jobs.

---

# 7. Service Comparisons

---

# Lambda vs EC2

|Feature|Lambda|EC2|
|---|---|---|
|Server management|None|Required|
|Scaling|Automatic|Manual|
|Billing|per execution|per hour/second|
|Long-running workloads|No|Yes|

---

# Lambda vs ECS

|Feature|Lambda|ECS|
|---|---|---|
|Serverless|Yes|Optional|
|Container workloads|No|Yes|
|Execution duration|short|long-running|

---

# Lambda vs AWS Batch

|Feature|Lambda|AWS Batch|
|---|---|---|
|Short tasks|Yes|Yes|
|Large batch jobs|No|Yes|
|Compute management|automatic|managed cluster|

---

# 8. Security Model

---

# IAM Roles

Lambda functions use **IAM roles** to access AWS services.

Example:

```text
Lambda → DynamoDB access via IAM role
```

---

# VPC Integration

Lambda functions can run inside a **VPC**.

Used to access:

- RDS
    
- internal services
    

---

# Encryption

Lambda supports encryption:

- environment variables encrypted with KMS
    
- TLS encryption in transit
    

---

# Monitoring

Lambda integrates with:

- CloudWatch logs
    
- X-Ray tracing
    

---

# 9. Scaling and Performance Characteristics

---

# Automatic Horizontal Scaling

Lambda can scale to **thousands of concurrent executions**.

---

# Cold Starts

When Lambda starts a new execution environment, it may experience a **cold start delay**.

Cold starts are more noticeable for:

- Java
    
- VPC-enabled Lambdas
    

---

# Concurrency Limits

Default account concurrency limit:

```text
1000 concurrent executions
```

This can be increased.

---

# Provisioned Concurrency

Allows pre-warmed execution environments.

Reduces cold start latency.

---

# 10. When to Use the Service

Use Lambda when:

- building serverless applications
    
- handling event-driven workloads
    
- executing short tasks
    
- building APIs
    

Examples:

- serverless APIs
    
- event processing
    
- automation tasks
    
- microservices
    

---

# 11. When NOT to Use the Service

Do not use Lambda when:

|Scenario|Better Service|
|---|---|
|long-running tasks|EC2|
|container workloads|ECS / EKS|
|batch processing|AWS Batch|

---

# 12. Exam Triggers (Important for AWS SAA)

Key phrases indicating **Lambda**:

- "run code without managing servers"
    
- "event-driven compute"
    
- "serverless architecture"
    
- "automatic scaling compute service"
    

---

# 13. Common Exam Scenarios

---

### Scenario 1

An application needs to **process files uploaded to S3 automatically**.

Correct answer:

**Lambda triggered by S3 events**

---

### Scenario 2

A mobile backend requires **serverless API logic**.

Correct answer:

**Lambda + API Gateway**

---

### Scenario 3

An application must **process messages from SQS asynchronously**.

Correct answer:

**Lambda triggered by SQS**

---

# 14. Common Exam Traps

---

### Trap 1 — Choosing EC2

EC2 requires server management.

Lambda is better for event-driven workloads.

---

### Trap 2 — Choosing ECS

ECS is for container workloads.

Lambda runs individual functions.

---

### Trap 3 — Using Lambda for Long Jobs

Lambda has a **15-minute execution limit**.

Long jobs should use EC2 or Batch.

---

# 15. Memory Trick

Think:

```text
Lambda = Run Code Without Servers
```

or

```text
Event → Lambda → Action
```

---

# 16. Final Architect-Level Summary

AWS Lambda is a **fully managed serverless compute service that executes code in response to events without requiring server management**.

It enables architects to build **highly scalable, event-driven applications** while minimizing operational overhead.

Lambda integrates deeply with AWS services and automatically handles **scaling, availability, and infrastructure management**, making it a foundational component of **modern serverless and microservices architectures**.