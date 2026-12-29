# AWS Config — AWS SAA-C03 Detailed Study Notes

---

# 1. What the Service Is

**AWS Config** is a **governance, compliance, and configuration monitoring service** that continuously records and evaluates the **configuration state of AWS resources**.

It tracks:

- configuration changes
    
- resource relationships
    
- compliance with rules
    

AWS Config allows architects and security teams to **audit infrastructure changes, enforce policies, and detect configuration drift**.

Key capability:

```text
Record → Evaluate → Alert
```

It answers questions like:

- Who changed this security group?
    
- When was encryption disabled on an S3 bucket?
    
- Are all EBS volumes encrypted?
    
- Which EC2 instances are non-compliant?
    

AWS Config stores the configuration history and enables **compliance auditing**.

---

# 2. The Problem the Service Solves

In cloud environments, infrastructure changes happen constantly.

Example:

- EC2 instances launched
    
- security groups modified
    
- IAM policies updated
    
- S3 buckets created
    

Without monitoring, organizations face problems.

---

### Lack of Visibility

Administrators may not know:

- what changed
    
- who made the change
    
- when it happened
    

---

### Compliance Violations

Organizations must follow compliance frameworks:

- SOC2
    
- PCI-DSS
    
- HIPAA
    

Manual checks are difficult and error-prone.

---

### Configuration Drift

Infrastructure might drift from its approved configuration.

Example:

```text
S3 bucket originally private → accidentally made public
```

---

### Security Risks

Misconfigurations can cause:

- data leaks
    
- open ports
    
- exposed resources
    

---

AWS Config solves this by:

- continuously tracking resource configurations
    
- evaluating compliance rules
    
- recording configuration history
    

---

# 3. Core Concepts and Components

---

## Configuration Items (CI)

A **Configuration Item** represents the configuration state of a resource at a specific time.

Example for an EC2 instance:

```text
Instance type
Security groups
IAM role
EBS volumes
Tags
```

Each change generates a new configuration item.

---

## Configuration Recorder

The **configuration recorder** monitors AWS resources and records their configurations.

It tracks:

- supported AWS resource types
    
- configuration changes
    

Recorded data is stored in:

- S3
    
- AWS Config database
    

---

## Configuration History

AWS Config stores the **historical configurations** of resources.

Example:

```text
Security Group
Change #1 → Port 22 open
Change #2 → Port 22 closed
Change #3 → Port 22 reopened
```

This allows tracking the full history.

---

## Config Rules

Rules evaluate whether resources comply with defined policies.

Example rules:

|Rule|Purpose|
|---|---|
|s3-bucket-public-read-prohibited|Prevent public S3 buckets|
|encrypted-volumes|Ensure EBS encryption|
|restricted-ssh|Prevent open SSH access|

Rules can be:

- AWS-managed
    
- custom Lambda-based rules
    

---

## Compliance Status

Resources can have states:

|Status|Meaning|
|---|---|
|COMPLIANT|Resource meets rule requirements|
|NON_COMPLIANT|Violates policy|
|NOT_APPLICABLE|Rule does not apply|

---

## Remediation Actions

AWS Config can automatically fix violations using:

- **AWS Systems Manager Automation**
    
- Lambda
    

Example:

```text
S3 bucket public → automatically make private
```

---

# 4. How the Service Works (Architecture Explanation)

---

### AWS Config Monitoring Flow

```
AWS Resources
(EC2, S3, IAM, etc.)
        │
        ▼
Configuration Recorder
        │
        ▼
Configuration Items
Stored in AWS Config
        │
        ▼
Config Rules Evaluation
        │
        ▼
Compliance Results
        │
        ▼
CloudWatch / SNS Alerts
```

---

### Storage Architecture

```
AWS Resources
      │
      ▼
AWS Config
      │
      ▼
S3 Bucket (configuration history)
      │
      ▼
SNS Notifications
```

---

# 5. Key Features and Capabilities

---

## Continuous Configuration Monitoring

Tracks resource configuration changes automatically.

---

## Configuration History

Provides a timeline of resource changes.

Example:

```text
EC2 instance launched → modified → terminated
```

---

## Compliance Evaluation

Rules ensure infrastructure meets policies.

---

## Drift Detection

Detects when infrastructure deviates from expected configuration.

---

## Automated Remediation

Automatically fix non-compliant resources.

---

## Resource Relationship Mapping

Shows dependencies between resources.

Example:

```text
EC2 → Security Group → VPC
```

---

## Multi-Account Monitoring

Using **AWS Organizations**, Config can monitor multiple accounts.

---

# 6. Real Architecture Examples

---

## Example 1 — Security Compliance Monitoring

Architecture:

```
AWS Resources
      │
      ▼
AWS Config
      │
      ▼
Compliance Rules
      │
      ▼
SNS Alert
      │
      ▼
Security Team
```

Detects:

- open security groups
    
- unencrypted storage
    

---

## Example 2 — Automated Remediation

```
S3 Bucket Created
      │
      ▼
AWS Config Rule
(Check Public Access)
      │
      ▼
Violation Detected
      │
      ▼
Lambda Remediation
      │
      ▼
Bucket Access Disabled
```

---

## Example 3 — Audit Trail

```
Resource Change
      │
      ▼
AWS Config History
      │
      ▼
Audit Report
```

Used during compliance audits.

---

# 7. Service Comparisons

---

## AWS Config vs CloudTrail

|Feature|AWS Config|CloudTrail|
|---|---|---|
|Tracks configuration changes|Yes|No|
|Tracks API calls|No|Yes|
|Compliance monitoring|Yes|No|
|Configuration history|Yes|Limited|

---

## AWS Config vs CloudWatch

|Feature|AWS Config|CloudWatch|
|---|---|---|
|Infrastructure configuration|Yes|No|
|Metrics monitoring|No|Yes|
|Compliance rules|Yes|No|

---

## AWS Config vs Security Hub

|Feature|AWS Config|Security Hub|
|---|---|---|
|Configuration monitoring|Yes|Limited|
|Security posture aggregation|No|Yes|
|Compliance rules|Yes|Yes|

---

# 8. Security Model

---

## IAM Access Control

IAM policies control access to:

- Config rules
    
- configuration data
    
- remediation actions
    

---

## Encryption

Data stored in:

- S3
    
- AWS Config
    

Can be encrypted using **AWS KMS**.

---

## Audit Logging

CloudTrail logs all Config API actions.

---

## Integration with Security Services

AWS Config integrates with:

- Security Hub
    
- GuardDuty
    
- Systems Manager
    

---

# 9. Scaling and Performance Characteristics

---

## Fully Managed Service

AWS handles scaling automatically.

---

## Large Environment Support

Supports monitoring across:

- thousands of resources
    
- multiple accounts
    
- multiple regions
    

---

## Event-Driven Evaluation

Rules run:

- when resources change
    
- periodically
    

---

# 10. When to Use the Service

Use AWS Config when you need:

- infrastructure compliance monitoring
    
- configuration change tracking
    
- auditing infrastructure
    
- detecting misconfigurations
    

Examples:

- security monitoring
    
- compliance enforcement
    
- configuration drift detection
    

---

# 11. When NOT to Use the Service

Do not use AWS Config when:

|Scenario|Better Service|
|---|---|
|Track API activity|CloudTrail|
|Monitor system metrics|CloudWatch|
|Threat detection|GuardDuty|
|Vulnerability scanning|Inspector|

---

# 12. Exam Triggers (Important for AWS SAA)

Key phrases indicating **AWS Config**:

- "track configuration changes"
    
- "audit AWS resource configurations"
    
- "ensure compliance with policies"
    
- "detect configuration drift"
    
- "evaluate resources against rules"
    

---

# 13. Common Exam Scenarios

---

### Scenario 1

A company needs to **track changes made to security groups and ensure compliance policies are enforced**.

Correct answer:

**AWS Config**

---

### Scenario 2

An organization must ensure **all EBS volumes are encrypted**.

Correct answer:

**AWS Config rule**

---

### Scenario 3

A company wants to **automatically detect and remediate public S3 buckets**.

Correct answer:

**AWS Config + automated remediation**

---

# 14. Common Exam Traps

---

### Trap 1 — Choosing CloudTrail

CloudTrail tracks **API activity**, not configuration state.

---

### Trap 2 — Choosing CloudWatch

CloudWatch monitors **metrics and logs**, not compliance.

---

### Trap 3 — Choosing Security Hub

Security Hub aggregates findings but does not record configuration history.

---

# 15. Memory Trick

Think:

```
CONFIG = Configuration Compliance
```

Or:

```
Track → Evaluate → Enforce
```

---

# 16. Final Architect-Level Summary

AWS Config is a **continuous configuration monitoring and compliance service** that records the configuration state of AWS resources and evaluates them against defined rules.

It enables organizations to:

- track infrastructure changes
    
- enforce compliance policies
    
- detect misconfigurations
    
- automate remediation
    

From an architect perspective, AWS Config is essential for **governance, compliance, and auditing of cloud infrastructure**, ensuring that resources remain aligned with security and operational best practices.

---

✅ **Architect takeaway:**  
Whenever a system must **continuously track AWS resource configurations and ensure compliance with policies**, the correct service is **AWS Config**.