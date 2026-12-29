# AWS Systems Manager (SSM)

---

> AWS Systems Manager is used to **centrally manage, automate, and secure** nodes at scale across AWS, on-premises, and multicloud environments without needing SSH keys or open inbound ports.


# 1. What the Service Is

**AWS Systems Manager (SSM)** is a **centralized operations management service** that helps you **manage, automate, patch, and monitor infrastructure across AWS and on-premises environments**.

It provides tools to:

- manage **EC2 instances**
    
- automate **administrative tasks**
    
- securely access servers
    
- manage **patching and updates**
    
- store **configuration and secrets**
    

Systems Manager allows administrators to **operate infrastructure without directly logging into servers**.

Key idea:

**Systems Manager is the central control plane for operating AWS infrastructure at scale.**

---

# 2. The Problem the Service Solves

Managing infrastructure manually is difficult, especially at scale.

Common operational challenges include:

|Problem|Explanation|
|---|---|
|Manual server management|Logging into servers individually|
|Patch management complexity|Ensuring all systems stay updated|
|Security risk|SSH access exposes servers to internet|
|Configuration inconsistency|Servers drift from desired configuration|
|Large infrastructure|Hard to manage thousands of servers|

AWS Systems Manager solves these problems by providing:

- centralized management
    
- automation tools
    
- secure remote access
    
- configuration control
    
- patch management
    

This reduces operational complexity and improves security.

---

# 3. Core Concepts and Components

Systems Manager contains **multiple tools and capabilities**.

### Managed Nodes

Systems Manager manages **compute resources called managed nodes**.

These include:

- EC2 instances
    
- on-premises servers
    
- virtual machines
    

Nodes run the **SSM Agent**.

---

### SSM Agent

The **SSM Agent** is software installed on instances that enables communication with Systems Manager.

Architecture:

```text
EC2 Instance
     │
SSM Agent
     │
AWS Systems Manager
```

---

### Systems Manager Features

|Feature|Purpose|
|---|---|
|Session Manager|Secure shell access without SSH|
|Run Command|Execute commands remotely|
|Patch Manager|Automated patching|
|State Manager|Configuration management|
|Parameter Store|Store configuration and secrets|
|Automation|Automated workflows|
|Inventory|Collect system metadata|

---

# 4. How the Service Works (Architecture Explanation)

### Systems Manager Architecture

```text
Administrator
      │
AWS Systems Manager
      │
SSM Agent
      │
Managed Instances (EC2 / On-Prem)
```

Flow:

1. Admin sends command via Systems Manager.
    
2. Systems Manager communicates with SSM Agent.
    
3. Agent executes command on instance.
    
4. Results returned to Systems Manager.
    

---

### Session Manager Example

Secure shell access without opening SSH ports.

```text
Administrator
     │
AWS Console
     │
Session Manager
     │
SSM Agent
     │
EC2 Instance
```

Benefits:

- no SSH ports
    
- no bastion host
    
- secure access
    

---

# 5. Key Features and Capabilities

### 1. Session Manager (Secure Remote Access)

Allows secure shell access without:

- SSH
    
- bastion hosts
    
- open ports
    

---

### 2. Run Command

Run commands across multiple instances simultaneously.

Example:

```bash
sudo yum update -y
```

Run across **hundreds of instances at once**.

---

### 3. Patch Manager

Automates patching of operating systems.

Supported OS:

- Amazon Linux
    
- Ubuntu
    
- Windows
    
- Red Hat
    

---

### 4. Parameter Store

Secure storage for:

- configuration values
    
- secrets
    
- passwords
    
- API keys
    

Supports encryption via **AWS KMS**.

Example parameter:

```text
/database/password
```

---

### 5. State Manager

Ensures systems maintain a desired configuration.

Example:

- ensure antivirus installed
    
- ensure specific packages installed
    

---

### 6. Automation

Automate operational workflows.

Example:

```text
Stop EC2 → Snapshot EBS → Start EC2
```

---

### 7. Inventory

Collects metadata about instances.

Example:

- installed software
    
- OS version
    
- network configuration
    

---

# 6. Real Architecture Examples

---

## Example 1 — Secure Instance Access

```text
Admin
   │
Session Manager
   │
SSM Agent
   │
EC2 Instance
```

Use case:

Replace **bastion hosts**.

---

## Example 2 — Automated Patching

```text
Patch Manager
     │
Systems Manager
     │
Multiple EC2 Instances
```

Use case:

Keep infrastructure updated automatically.

---

## Example 3 — Centralized Configuration Management

```text
State Manager
      │
Configuration Rules
      │
EC2 Fleet
```

Ensures configuration consistency.

---

# 7. Service Comparisons

### Systems Manager vs SSH/Bastion Hosts

|Feature|Systems Manager|Bastion Host|
|---|---|---|
|Security|No open ports|Requires SSH|
|Management|Centralized|Manual|
|Scaling|Easy|Difficult|

Systems Manager is **recommended over bastion hosts**.

---

### Parameter Store vs Secrets Manager

|Feature|Parameter Store|Secrets Manager|
|---|---|---|
|Cost|Free tier available|Paid|
|Use case|Configuration values|Database credentials|
|Rotation|Limited|Automatic rotation|

---

### Systems Manager vs AWS OpsWorks

|Feature|Systems Manager|OpsWorks|
|---|---|---|
|Configuration management|Yes|Yes|
|Automation|Yes|Yes|
|Modern AWS operations|Preferred|Legacy|

---

# 8. Security Model

### IAM Integration

IAM controls:

- who can access instances
    
- who can run commands
    
- who can start sessions
    

---

### Encryption

Parameter Store supports encryption using:

- **AWS KMS**
    

Session Manager traffic is encrypted.

---

### Network Security

Systems Manager does not require:

- open SSH ports
    
- internet access
    

Instances communicate via:

- **VPC endpoints**
    
- AWS APIs
    

---

### Audit Logging

Systems Manager integrates with:

- CloudTrail
    
- CloudWatch Logs
    

Session activity can be logged.

---

# 9. Scaling and Performance Characteristics

Systems Manager is designed for **large-scale infrastructure management**.

|Feature|Behavior|
|---|---|
|Scaling|Automatic|
|Instance management|Thousands of instances|
|Command execution|Parallel|
|Automation|Highly scalable|

AWS manages the backend infrastructure.

---

# 10. When to Use the Service

Use Systems Manager when you need:

- centralized infrastructure management
    
- secure remote instance access
    
- automated patching
    
- configuration management
    
- large-scale operations automation
    

Typical use cases:

- DevOps operations
    
- enterprise infrastructure management
    
- security automation
    

---

# 11. When NOT to Use the Service

Systems Manager should not be used when:

|Scenario|Better Service|
|---|---|
|Application deployment|CodeDeploy|
|Infrastructure provisioning|CloudFormation|
|Secret rotation|Secrets Manager|

---

# 12. Exam Triggers (Important for AWS SAA Exam)

Key phrases:

- "secure access to EC2 without SSH"
    
- "execute commands across multiple instances"
    
- "automated patching"
    
- "store configuration parameters"
    
- "manage servers without opening ports"
    

These strongly indicate **AWS Systems Manager**.

---

# 13. Common Exam Scenarios

### Scenario 1

Requirement:

> Access EC2 instances **without opening SSH ports**.

Solution:

**Session Manager**

---

### Scenario 2

Requirement:

> Execute commands across **hundreds of EC2 instances simultaneously**.

Solution:

**SSM Run Command**

---

### Scenario 3

Requirement:

> Automatically apply OS patches to servers.

Solution:

**Patch Manager**

---

# 14. Common Exam Traps

### Trap 1

Using **bastion host instead of Session Manager**.

Session Manager is the recommended approach.

---

### Trap 2

Confusing **Parameter Store vs Secrets Manager**.

Secrets Manager is used for **automatic secret rotation**.

---

### Trap 3

Thinking Systems Manager only works for EC2.

It can manage **on-prem servers too**.

---

# 15. Memory Trick

Think:

```text
SSM = Server System Manager
```

Mnemonic:

**SSM manages servers without logging into them.**

---

# 16. Final Architect-Level Summary

AWS Systems Manager is a **centralized operational management service** that allows administrators to control and automate infrastructure across AWS and hybrid environments.

It provides powerful capabilities for:

- infrastructure automation
    
- patch management
    
- secure instance access
    
- configuration management
    
- operational visibility
    

From a cloud architecture perspective, Systems Manager plays a key role in **DevOps automation and operational governance**, allowing teams to manage large-scale infrastructure securely and efficiently without relying on traditional server access methods like SSH or bastion hosts.

It integrates with many AWS services such as:

- **EC2**
    
- **CloudWatch**
    
- **IAM**
    
- **KMS**
    

making it a **core service for managing modern cloud infrastructure**.