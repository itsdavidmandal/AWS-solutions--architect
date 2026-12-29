# AWS Service Catalog

---

# 1. What the Service Is

**AWS Service Catalog** is a **governance and provisioning service** that allows organizations to **create and manage a catalog of approved AWS resources that users can deploy**.

It enables administrators to define **standardized, pre-approved cloud architectures** and make them available to developers, teams, or departments.

In simple terms:

**Service Catalog is like an internal “cloud marketplace” where employees can deploy pre-approved AWS infrastructure safely.**

Instead of creating resources manually, users choose from **predefined templates**.

Example:

```text
Employee wants to deploy a web server
        │
Service Catalog
        │
Select approved template
        │
Launch infrastructure automatically
```

---

# 2. The Problem the Service Solves

In large organizations, developers often deploy infrastructure in inconsistent ways.

Common challenges include:

|Problem|Explanation|
|---|---|
|Lack of standardization|Each team deploys infrastructure differently|
|Security risks|Developers may create insecure configurations|
|Compliance issues|Infrastructure may violate policies|
|Operational overhead|DevOps teams must manually review deployments|
|Cost control|Developers may create expensive resources|

AWS Service Catalog solves this by:

- providing **pre-approved infrastructure templates**
    
- enforcing **governance policies**
    
- enabling **self-service infrastructure deployment**
    

This balances **developer agility with organizational control**.

---

# 3. Core Concepts and Components

### Portfolio

A **portfolio** is a collection of products.

Example portfolio:

```text
Development Portfolio
├── EC2 Web Server
├── Kubernetes Cluster
└── RDS Database
```

Portfolios can be shared with specific users, groups, or accounts.

---

### Product

A **product** is a deployable resource defined using templates.

Products are usually built using:

- **AWS CloudFormation templates**
    

Example product:

```text
3-tier web application
```

Includes:

- VPC
    
- EC2
    
- RDS
    
- Load Balancer
    

---

### Provisioned Product

When a user launches a product, it becomes a **provisioned product**.

Example:

```text
Product: Standard Web Server
Provisioned Product: WebServer-Dev-01
```

---

### Constraints

Constraints define rules for how products can be deployed.

Examples include:

|Constraint Type|Purpose|
|---|---|
|Launch constraint|Specifies IAM role used to deploy product|
|Template constraint|Restricts template parameters|
|Notification constraint|Sends notifications during provisioning|

---

# 4. How the Service Works (Architecture Explanation)

### Service Catalog Architecture

```text
Administrator
      │
Define Products (CloudFormation templates)
      │
Create Portfolio
      │
Grant Access to Users
      │
Developers launch approved resources
```

---

### Deployment Flow

```text
Developer
     │
AWS Service Catalog
     │
Select Product
     │
CloudFormation Template
     │
Infrastructure deployed
```

The underlying infrastructure is created using **CloudFormation**.

---

### Governance Enforcement

Policies ensure deployments follow rules.

Example:

```text
Only approved EC2 instance types allowed
```

---

# 5. Key Features and Capabilities

### 1. Self-Service Infrastructure

Developers can deploy infrastructure without needing admin privileges.

---

### 2. Standardized Architectures

Organizations define **approved templates**.

Example:

```text
Approved 3-tier web architecture
```

Ensures consistency.

---

### 3. Governance and Compliance

Service Catalog enforces rules such as:

- approved instance types
    
- allowed regions
    
- security settings
    

---

### 4. Integration with CloudFormation

Products are defined using **CloudFormation templates**.

---

### 5. Access Control

Administrators control who can launch products.

---

### 6. Multi-Account Support

Portfolios can be shared across **AWS accounts using AWS Organizations**.

---

# 6. Real Architecture Examples

---

## Example 1 — Standard Web Server Deployment

```text
Developer
   │
Service Catalog
   │
Standard EC2 Template
   │
CloudFormation
   │
EC2 Instance + Security Groups
```

Purpose:

Developers deploy approved web servers.

---

## Example 2 — Enterprise Application Template

```text
Service Catalog Product
      │
CloudFormation Template
      │
VPC
EC2
RDS
Load Balancer
```

Purpose:

Deploy complex infrastructure safely.

---

## Example 3 — Multi-Team Organization

```text
DevOps Team
     │
Service Catalog
     │
Shared Portfolio
     │
Developers / QA / Operations
```

Each team deploys approved architectures.

---

# 7. Service Comparisons

### Service Catalog vs CloudFormation

|Feature|Service Catalog|CloudFormation|
|---|---|---|
|Purpose|Governance and product catalog|Infrastructure deployment|
|User access|Controlled|Direct|
|Templates|Uses CloudFormation|Native|

CloudFormation builds infrastructure, Service Catalog **controls who can deploy it**.

---

### Service Catalog vs AWS Marketplace

|Feature|Service Catalog|AWS Marketplace|
|---|---|---|
|Purpose|Internal infrastructure catalog|Third-party software marketplace|
|Audience|Internal teams|AWS customers|

---

### Service Catalog vs Terraform

|Feature|Service Catalog|Terraform|
|---|---|---|
|Purpose|Governance of AWS resources|Infrastructure as Code tool|
|Template engine|CloudFormation|HashiCorp configuration|

---

# 8. Security Model

### IAM Integration

IAM controls:

- who can access portfolios
    
- who can launch products
    
- who can manage products
    

---

### Launch Constraints

Admins define **IAM roles used for provisioning**.

This prevents users from needing elevated permissions.

---

### Compliance Controls

Policies enforce security standards.

Example:

```text
Only encrypted EBS volumes allowed
```

---

### Audit Logging

Service Catalog integrates with:

- AWS CloudTrail
    
- AWS Config
    

---

# 9. Scaling and Performance Characteristics

Service Catalog is designed for **enterprise-scale cloud governance**.

|Feature|Behavior|
|---|---|
|User scale|Thousands of users|
|Deployment|Managed by CloudFormation|
|Infrastructure|Fully managed|

It supports **large multi-account environments**.

---

# 10. When to Use the Service

Use Service Catalog when you need:

- standardized infrastructure templates
    
- self-service cloud provisioning
    
- governance over deployments
    
- multi-team AWS environments
    
- enterprise cloud management
    

Typical environments:

- large enterprises
    
- regulated industries
    
- DevOps organizations
    

---

# 11. When NOT to Use the Service

Service Catalog should not be used when:

|Scenario|Better Service|
|---|---|
|Direct infrastructure provisioning|CloudFormation|
|Third-party software deployment|AWS Marketplace|
|Infrastructure automation pipelines|Terraform / CI/CD|

---

# 12. Exam Triggers (Important for AWS SAA Exam)

Key phrases:

- "approved infrastructure templates"
    
- "self-service provisioning"
    
- "governed cloud resources"
    
- "developers deploy approved architectures"
    
- "standardized AWS resource deployments"
    

These strongly indicate **AWS Service Catalog**.

---

# 13. Common Exam Scenarios

### Scenario 1

Requirement:

> Developers must deploy infrastructure using **pre-approved templates**.

Solution:

**AWS Service Catalog**

---

### Scenario 2

Requirement:

> Organization wants **standardized infrastructure across teams**.

Solution:

**Service Catalog**

---

### Scenario 3

Requirement:

> Developers should deploy infrastructure **without full administrative privileges**.

Solution:

**Service Catalog with launch constraints**

---

# 14. Common Exam Traps

### Trap 1

Choosing **CloudFormation instead of Service Catalog**.

CloudFormation deploys infrastructure.

Service Catalog **governs deployment access**.

---

### Trap 2

Confusing **Service Catalog vs Marketplace**.

Marketplace provides third-party software.

Service Catalog provides **internal infrastructure templates**.

---

### Trap 3

Thinking Service Catalog deploys resources directly.

It actually uses **CloudFormation under the hood**.

---

# 15. Memory Trick

Think:

```text
Service Catalog = Internal AWS App Store
```

Mnemonic:

**Catalog of approved cloud resources.**

---

# 16. Final Architect-Level Summary

AWS Service Catalog provides a **governed self-service infrastructure provisioning platform** that allows organizations to maintain control over AWS resource deployments while enabling developer productivity.

It helps enterprises standardize cloud infrastructure by offering **pre-approved products defined using CloudFormation templates**.

From an architecture perspective, Service Catalog is critical for:

- enterprise cloud governance
    
- standardized infrastructure deployments
    
- multi-team AWS environments
    
- controlled self-service infrastructure
    

It is commonly used in **large organizations where infrastructure consistency, security, and compliance are essential**.