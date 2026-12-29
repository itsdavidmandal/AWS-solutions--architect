# AWS Audit Manager — AWS SAA-C03 Detailed Study Notes

---

# 1. What the Service Is

**AWS Audit Manager** is a **governance and compliance service** that helps organizations **automatically collect evidence to demonstrate compliance with regulatory frameworks and internal policies**.

It continuously gathers **configuration, activity, and security data from AWS services** and organizes it into **audit-ready reports**.

Instead of manually collecting screenshots, logs, and evidence for audits, AWS Audit Manager **automates the evidence collection process**.

Common compliance frameworks supported include:

- **SOC 2**
    
- **PCI DSS**
    
- **HIPAA**
    
- **ISO 27001**
    
- **NIST**
    
- **GDPR**
    

Example:

Auditor request: Show proof that S3 buckets are not public.

Audit Manager can automatically provide **evidence gathered from AWS Config and other services**.

---

# 2. The Problem the Service Solves

Organizations operating in regulated industries must regularly prove compliance with **security and governance standards**.

Traditional auditing processes have major challenges.

---

### Manual Evidence Collection

Compliance teams must collect evidence from:

- configuration settings
    
- access logs
    
- policies
    
- resource states
    

This process often requires:

- screenshots
    
- log exports
    
- manual documentation
    

---

### Time-Consuming Audits

Audits can take weeks or months due to manual data collection.

---

### Inconsistent Evidence

Human errors may cause:

- missing documentation
    
- incorrect evidence
    
- outdated records
    

---

### Multi-Service Complexity

Evidence may come from many services:

- CloudTrail
    
- Config
    
- IAM
    
- S3
    
- EC2
    

Manually correlating this data is difficult.

---

AWS Audit Manager solves these problems by **automating compliance evidence collection and organizing it for auditors**.

---

# 3. Core Concepts and Components

---

## Audit Frameworks

Frameworks define **sets of controls that must be evaluated during an audit**.

Examples include:

|Framework|Purpose|
|---|---|
|PCI DSS|Payment card security|
|HIPAA|Healthcare data protection|
|SOC 2|Security controls for organizations|
|ISO 27001|Information security management|

Audit Manager provides **prebuilt frameworks**.

Organizations can also create **custom frameworks**.

---

## Controls

Controls are **specific compliance requirements**.

Example controls:

- All S3 buckets must be private
    
- All EBS volumes must be encrypted
    
- MFA must be enabled for root accounts
    

Each control requires **evidence to prove compliance**.

---

## Evidence

Evidence is the data used to demonstrate compliance.

Examples:

- CloudTrail logs
    
- AWS Config resource configurations
    
- IAM policy settings
    
- Security group configurations
    

Audit Manager **automatically collects this evidence**.

---

## Assessments

An **assessment** evaluates resources against a compliance framework.

Example:

Assessment: PCI DSS compliance

It continuously gathers evidence from AWS services.

---

## Evidence Folders

Evidence is organized into **folders grouped by control**.

Example:

PCI DSS  
 ├─ Control: Encryption  
 ├─ Control: Access Control  
 └─ Control: Logging

This structure helps auditors easily review evidence.

---

# 4. How the Service Works (Architecture Explanation)

---

### Audit Manager Evidence Collection Flow

AWS Resources  
(EC2, S3, IAM, etc.)  
        │  
        ▼  
AWS Config / CloudTrail / Security Services  
        │  
        ▼  
AWS Audit Manager  
        │  
        ▼  
Evidence Collection  
        │  
        ▼  
Audit Assessment  
        │  
        ▼  
Compliance Report

---

### Example Architecture

AWS Account  
     │  
     ▼  
Audit Manager Assessment  
     │  
     ▼  
Evidence Collection  
(Config + CloudTrail)  
     │  
     ▼  
Audit Evidence Repository  
     │  
     ▼  
Audit Report for Compliance

---

# 5. Key Features and Capabilities

---

## Automated Evidence Collection

Audit Manager automatically collects evidence from:

- AWS Config
    
- CloudTrail
    
- IAM
    
- Security services
    

---

## Prebuilt Compliance Frameworks

Supports major regulatory frameworks such as:

- PCI DSS
    
- SOC
    
- HIPAA
    
- ISO
    

---

## Custom Compliance Frameworks

Organizations can create custom frameworks for internal governance.

---

## Continuous Monitoring

Evidence is collected continuously, not just during audits.

---

## Audit-Ready Reports

Audit Manager generates reports containing:

- compliance evidence
    
- control evaluations
    
- audit findings
    

---

## Integration with AWS Services

Audit Manager integrates with:

- AWS Config
    
- CloudTrail
    
- Security Hub
    
- IAM
    
- AWS Organizations
    

---

# 6. Real Architecture Examples

---

## Example 1 — SOC 2 Compliance Monitoring

Architecture:

AWS Resources  
      │  
      ▼  
AWS Config + CloudTrail  
      │  
      ▼  
AWS Audit Manager  
      │  
      ▼  
SOC 2 Evidence Collection  
      │  
      ▼  
Audit Report

Used by organizations preparing for SOC 2 audits.

---

## Example 2 — PCI DSS Compliance

Payment Processing Infrastructure  
         │  
         ▼  
AWS Audit Manager  
         │  
         ▼  
PCI DSS Controls Evaluation  
         │  
         ▼  
Compliance Evidence Report

Helps demonstrate compliance with payment security standards.

---

## Example 3 — Internal Security Audit

Internal Security Policies  
        │  
        ▼  
Custom Audit Framework  
        │  
        ▼  
AWS Audit Manager  
        │  
        ▼  
Evidence Dashboard

Used for internal governance.

---

# 7. Service Comparisons

---

## Audit Manager vs AWS Config

|Feature|Audit Manager|AWS Config|
|---|---|---|
|Compliance auditing|Yes|Limited|
|Evidence collection|Yes|No|
|Configuration tracking|No|Yes|
|Compliance frameworks|Yes|Limited|

---

## Audit Manager vs AWS CloudTrail

|Feature|Audit Manager|CloudTrail|
|---|---|---|
|Compliance reporting|Yes|No|
|API activity logging|No|Yes|
|Audit evidence|Yes|No|

---

## Audit Manager vs AWS Security Hub

|Feature|Audit Manager|Security Hub|
|---|---|---|
|Compliance auditing|Yes|Yes|
|Evidence organization|Yes|No|
|Security findings aggregation|No|Yes|

---

# 8. Security Model

---

## IAM Access Control

IAM controls who can:

- create assessments
    
- view evidence
    
- generate reports
    

---

## Data Encryption

Evidence can be encrypted using:

- AWS KMS
    

---

## CloudTrail Logging

All API actions in Audit Manager are logged.

---

## Data Privacy

Sensitive audit evidence can be restricted using IAM permissions.

---

# 9. Scaling and Performance Characteristics

---

## Automated Evidence Collection

Scales automatically with AWS resource usage.

---

## Multi-Account Support

Works across **AWS Organizations accounts**.

---

## Continuous Evidence Updates

Evidence is collected automatically whenever changes occur.

---

# 10. When to Use the Service

Use AWS Audit Manager when:

- preparing for compliance audits
    
- collecting audit evidence automatically
    
- demonstrating regulatory compliance
    
- organizing compliance documentation
    

Examples:

- SOC audits
    
- HIPAA compliance
    
- PCI DSS verification
    

---

# 11. When NOT to Use the Service

Do not use Audit Manager when:

|Scenario|Better Service|
|---|---|
|Track configuration changes|AWS Config|
|Log API activity|CloudTrail|
|Monitor security threats|GuardDuty|
|Aggregate security alerts|Security Hub|

---

# 12. Exam Triggers (Important for AWS SAA)

Key phrases indicating **AWS Audit Manager**:

- "automatically collect evidence for compliance audits"
    
- "generate audit-ready reports"
    
- "demonstrate regulatory compliance"
    
- "organize compliance evidence"
    

---

# 13. Common Exam Scenarios

---

### Scenario 1

A company must **collect evidence for SOC 2 compliance audits automatically**.

Correct answer:

**AWS Audit Manager**

---

### Scenario 2

An organization needs to **generate audit-ready compliance reports using AWS resource data**.

Correct answer:

**AWS Audit Manager**

---

### Scenario 3

A financial company must **automatically collect compliance evidence for PCI DSS audits**.

Correct answer:

**AWS Audit Manager**

---

# 14. Common Exam Traps

---

### Trap 1 — Choosing AWS Config

Config monitors configurations but does not produce **audit-ready reports**.

---

### Trap 2 — Choosing CloudTrail

CloudTrail records API calls but does not organize evidence for audits.

---

### Trap 3 — Choosing Security Hub

Security Hub aggregates security findings but is not an auditing system.

---

# 15. Memory Trick

Think:

Audit Manager = Compliance Evidence Collector

Or:

Audits → Audit Manager

---

# 16. Final Architect-Level Summary

AWS Audit Manager is a **compliance automation service** that helps organizations **continuously collect and organize evidence required for security and regulatory audits**.

It integrates with multiple AWS services to gather **configuration data, activity logs, and security findings**, and organizes them into **audit-ready reports aligned with compliance frameworks**.

From a cloud architect perspective, AWS Audit Manager simplifies **compliance management and audit preparation**, significantly reducing manual effort while ensuring accurate and consistent evidence collection.

---

✅ **Architect takeaway:**  
Whenever a system must **automatically collect and organize evidence for compliance audits**, the correct service is **AWS Audit Manager**.