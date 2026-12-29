
![](attachments/Pasted%20image%2020251204103906.png)

## **Your Answer (Incorrect): Amazon S3**

### ❌ Why your answer is incorrect

S3 is **object storage**, not a database. It cannot:

- Perform atomic updates, overwrites, or deletes like a database.
    
- Guarantee immediate consistency for overwrites/deletes in all regions.
    
- Support database-style queries.
    

S3 is meant for storing files (objects), not for running transactional applications.

---

## **Correct Answer: Amazon RDS**

### ✅ Why this is correct

The question says:

- **“a lot of overwrites and deletes”** → This is transactional behavior (OLTP).
    
- **“latest information available anytime data is read”** → Requires **strong consistency**.
    
- **“queries on database tables”** → Requires **SQL / relational engine**.
    

Amazon RDS provides:

- Strong read-after-write consistency.
    
- ACID transactions.
    
- Reliable updates, deletes, and multi-row operations.
    
- Managed MySQL, PostgreSQL, Oracle, SQL Server, MariaDB.
    

This makes RDS the perfect fit.

---

## **Topics You Need to Study**

### 📚 Focus on these AWS concepts:

1. **RDS fundamentals**
    
    - What types of workloads it is meant for (OLTP, transactions).
        
    - ACID properties.
        
    - Automatic backups & Multi-AZ.
        
2. **When NOT to use S3**
    
    - Object storage vs relational databases.
        
    - Consistency model of S3.
        
3. **Use cases of specialized databases**
    
    - Neptune → graph databases.
        
    - ElastiCache → caching layer, not a system of record.
        

---

## **Real AWS Examples for Understanding**

### 📌 **1. RDS Example**

An online ticket booking system frequently updates seat availability.  
Multiple users may try to book the _last seat_.  
RDS ensures:

- Immediate availability of the latest seat count.
    
- Transaction rollback if two users try to book simultaneously.
    

This is exactly what your exam question describes.

---

### 📌 **2. S3 Example**

Storing product images for an e-commerce website.  
Overwrites/deletes are rare, no SQL queries needed — perfect for S3.

---

### 📌 **3. Neptune Example**

Social network “friend” relationships → graph queries like:

> "Find friends-of-friends within 3 hops."

Not suitable for overwrite-heavy transactional workloads.

---

### 📌 **4. ElastiCache Example**

Used to **speed up reads**, but NOT for persistent, always-updated data storage.

Example:  
Caching top 10 most viewed products.

---



![](attachments/Screenshot%20from%202025-12-04%2010-40-45.png)

==**the us-west-1 region when the user's source IP is 10.200**==**.200.200** is the true statement.

Here is the reasoning based on the provided policy:

- The policy includes a `Deny` statement that blocks all EC2 actions unless the region is `us-west-1`. If the user is operating within the `us-west-1` region, this `Deny` condition is not met, so the action is not blocked by the deny rule.
- The policy also includes an `Allow` statement specifically for the `ec2:TerminateInstances` action, provided the source IP is in the `10.200.200.0/24` range. The IP address `10.200.200.200` falls within this permitted range.
- Because the action is not explicitly denied and meets the explicit allow condition, the user is permitted to terminate the instance under those specific circumstances.

---

![](attachments/Pasted%20image%2020251204104916.png)


# ✅ Correct selections (MOST secure)

- **For security group A:** Add an inbound rule that allows traffic from all sources on port **443**. **Add an outbound rule with the destination as security group B on port 1433.**
    
- **For security group B:** Add an inbound rule that allows traffic only from **security group A** on port **1433**.
    

---

# Why these are correct

1. **Least privilege between tiers:** Security Group B (the database) only accepts traffic on the DB port **1433** from the web tier’s security group (SG A). That restricts DB access to only the web servers — no IP ranges, no internet.
    
2. **Correct port usage:** Web servers must talk to the DB on **1433** (MSSQL). Outbound from SG A must target SG B on **1433**, not 443. If web servers' outbound is limited to the DB SG on port 1433, that enforces the intended app flow.
    
3. **Stateful security groups:** AWS security groups are stateful, so allowing inbound 443 from the internet to SG A is fine; responses to clients are automatically allowed back. Similarly, allowing inbound 1433 from SG A to SG B lets DB respond to web servers.
    

---

# Why the other options are incorrect

- **“For security group B: Add an inbound rule that allows traffic only from all sources on port 1433”**  
    → This opens the DB to the whole internet on port 1433. Bad: DB becomes publicly reachable and vulnerable. Violates least privilege.
    
- **“For security group B: Add an inbound rule that allows traffic only from security group A on port 443”**  
    → Wrong port. The DB speaks on **1433**, not 443. Even if restricted to SG A, the port mismatch prevents proper DB communication and is semantically incorrect.
    
- **“For security group A: Add an inbound rule that allows traffic from all sources on port 443. Add an outbound rule with the destination as security group B on port 443”**  
    → Wrong outgoing port. Web → DB traffic must use the DB port (1433). Allowing outbound to SG B on 443 would not permit MSSQL traffic.
    

---

# Topics & concepts to study (short list)

- **AWS Security Groups** — stateful nature, referencing other security groups, inbound vs outbound rules.
    
- **Least Privilege Networking** — limit access by port and source.
    
- **AWS Network ACLs (NACLs)** — stateless subnet-level control (complementary to SGs).
    
- **Public vs Private Subnets** — what should be in each and why (web in public, DB in private).
    
- **Common service ports** — e.g., HTTPS 443, MSSQL 1433, SSH 22, RDP 3389.
    
- **Bastion/jump hosts or Systems Manager Session Manager** — secure admin access to private instances.
    
- **Encryption in transit** — TLS for web (443) and DB TLS if supported.
    
- **Defense in depth** — security groups + NACLs + IAM + encryption + monitoring (CloudWatch, GuardDuty).
    

---

# Short explanations + concrete AWS examples

**Security groups are stateful**

- Explanation: If you allow inbound traffic, return packets are allowed automatically. You don’t need to explicitly open the outbound for responses.
    
- Example: Allow inbound 443 to SG A from 0.0.0.0/0; clients connect — responses flow back automatically.
    

**Referencing a security group as source**

- Explanation: Instead of allowing a CIDR block, you can specify another security group as the allowed source. This means _any resource that has that SG_ can connect on the allowed port.
    
- Example: DB SG inbound rule: `Type=Custom TCP, Port=1433, Source=sg-0123456789abcdef` (where `sg-0123...` is the web servers’ SG).
    

**Least privilege across layers**

- Explanation: Only open ports and sources you absolutely need. Don’t expose DB ports to the internet.
    
- Example: For a web app: SG A inbound `HTTPS (443)` from `0.0.0.0/0`; SG B inbound `MSSQL (1433)` from `sg-A`. No rules that allow `0.0.0.0/0` to SG B.
    

**Admin access to private instances**

- Explanation: Don’t open RDP/SSH to the world. Use a bastion host in a public subnet or AWS Systems Manager Session Manager for admin access.
    
- Example: Put a small EC2 (bastion) in a public subnet with SSH allowed from your office IP; allow SSH from bastion security group to private instances’ SG.
    

**Monitoring & alerts**

- Explanation: Use GuardDuty, VPC Flow Logs, and CloudWatch alarms to detect unexpected traffic.
    
- Example: Enable VPC Flow Logs for the VPC and push to CloudWatch or S3; set an alarm for spikes in inbound traffic to DB port.
    

---

![](attachments/Pasted%20image%2020251204105319.png)


---

# ✅ **Correct Answer: AWS Secrets Manager**

---

# ❌ **Why your chosen answer (AWS KMS) is incorrect**

AWS KMS **does not store secrets** like passwords.  
KMS is only for:

- **Encrypting and decrypting data**
    
- Creating and managing **encryption keys**
    
- Enforcing key rotation (NOT secret rotation)
    

KMS **cannot rotate your database passwords**, cannot store them securely on its own, and is not designed to manage application credentials.

---

# ✅ **Why the correct answer (AWS Secrets Manager) is right**

AWS Secrets Manager is specifically built for:

### ✔ Securely storing secrets like:

- Database passwords
    
- API keys
    
- Tokens
    
- Rotation credentials
    

### ✔ Automatic rotation

Secrets Manager supports **automated rotation** using Lambda.  
You can set rotation policies like **every 90 days**.

### ✔ Native integration with:

- Amazon RDS
    
- Aurora
    
- Redshift
    

It can rotate database passwords automatically **without downtime**.

---

# 📚 Topics You Need to Study

### Study these AWS concepts:

1. **AWS Secrets Manager**
    
    - Secret storage
        
    - Automatic rotation
        
    - Lambda-based rotation
        
    - Integration with RDS
        
2. **AWS KMS**
    
    - Key generation & encryption
        
    - Key rotation (only for keys, NOT passwords)
        
    - Envelope encryption
        
3. **SSM Parameter Store**
    
    - SecureString vs String parameters
        
    - NO automatic rotation (unless you build it)
        
4. **CloudHSM**
    
    - Dedicated hardware-based key storage
        
    - Use cases for compliance (not for secrets/password rotation)
        

---

# 🧠 Easy Real AWS Examples

### **1. Secrets Manager example**

You store an RDS MySQL password in Secrets Manager.  
Every 90 days:

- Secrets Manager triggers a Lambda function
    
- Lambda connects to RDS
    
- Updates the password
    
- Stores the new one in Secrets Manager  
    Your application retrieves it automatically via the API.  
    No redeploy needed.
    

---

### **2. KMS example**

Encrypt an S3 object:

- Your app sends data to AWS KMS
    
- KMS returns an encrypted data key
    
- S3 encrypts the file using that key  
    KMS rotates the **key**, NOT your database password.
    

---

### **3. SSM Parameter Store example**

You store a simple config value like:

```
/myapp/max_user_limit = 500
```

No rotation.  
Useful for configuration, not secrets requiring rotation.

---

### **4. CloudHSM example**

A bank wants full control of cryptographic hardware.  
They use CloudHSM to manage encryption keys in FIPS 140-2 Level 3 hardware.  
Not used for application credentials or password rotation.

---


![](attachments/Pasted%20image%2020251204131343.png)


# ✅ Correct Answer: **Max I/O**

(_Not Provisioned Throughput_)

---

# ❌ Why your chosen answer (Provisioned Throughput) is incorrect

Provisioned Throughput allows you to **increase throughput**, but it **does NOT improve concurrency or scalability for big data workloads**.

Problems with choosing Provisioned Throughput:

- It only affects **throughput**, not **latency** or **parallel operations**.
    
- It is used when your workload has **small files** with predictable, constant throughput requirements.
    
- It does **not** optimize EFS for **hundreds or thousands of concurrent connections** (big data workloads depend heavily on concurrency).
    

This option is useful when:

- Your dataset is small but you need high throughput.
    
- You want to decouple throughput from storage size.
    

But it’s **NOT** the right answer for **big data processing**.

---

# ✅ Why the correct answer (**Max I/O**) is right

Amazon EFS has **two performance modes**:

### ✔ **General Purpose**

- Low latency
    
- Suitable for web servers & CMS
    
- Not for large-scale data analytics
    

### ✔ **Max I/O** (**Correct for analytics / big data**)

- Higher latency (acceptable for analytics)
    
- Designed for **massively parallel workloads**
    
- Supports **thousands of concurrent clients**
    
- Maximizes aggregate throughput
    

Big data workflows (Spark, Hadoop, EMR, analytics clusters) typically require:

- High concurrency
    
- High parallelism
    
- High total throughput
    

Max I/O is optimized exactly for this.

---

# 🧠 Topics You Need to Study

1. **EFS Performance Modes**
    
    - General Purpose
        
    - Max I/O
        
2. **EFS Throughput Modes**
    
    - Bursting Throughput
        
    - Provisioned Throughput
        
3. **When to choose which:**
    
    - General Purpose → low latency apps
        
    - Max I/O → analytics, ML training, big data
        
    - Provisioned Throughput → small datasets + high throughput
        
    - Bursting → default, scales with storage size
        
4. **How EFS scales with concurrency**
    
5. **Difference between performance mode and throughput mode**  
    (Most candidates confuse them!)
    

---

# 📌 Real AWS Examples (Easy to Understand)

### **Max I/O Example**

You run Spark on Amazon EMR with hundreds of nodes reading/writing to EFS.  
You need **high total throughput**, not low latency.  
Max I/O allows thousands of I/O operations simultaneously.

---

### **Provisioned Throughput Example**

Your application stores only 10 GB of data in EFS, but you need:

- 100 MB/s constant throughput  
    Because bursting mode scales with data size, you'd choose **Provisioned**.
    

This does not help big data clusters — it’s for apps with stable, predictable throughput.

---

### **General Purpose Example**

You host a PHP site where EFS stores user-uploaded images.  
Low latency matters → choose General Purpose.

---

### **Bursting Throughput Example**

Most apps use this by default.  
Throughput scales with storage size (1 TB = 50 MB/s).

---


![](attachments/Pasted%20image%2020251204132019.png)


# ✅ **Correct Answer: Amazon S3 Bucket Policies**

---

# ❌ **Why your chosen answer (IAM policies) is incorrect**

IAM policies **cannot grant access to resources in another AWS account** unless the resource itself (S3 bucket) allows it.

Cross-account access **must be granted by the bucket owner**, and IAM **alone** cannot do that.

Limitations of IAM for this scenario:

### ✘ IAM policies:

- Apply only to **users/roles in the same AWS account**
    
- Cannot override bucket-level permissions
    
- Cannot allow _another AWS account_ to access your S3 data  
    (unless the S3 bucket policy explicitly allows it)
    

Therefore IAM policies alone **cannot handle cross-account access**.

---

# ✅ **Why the correct answer (S3 Bucket Policies) is right**

S3 bucket policies are specifically designed for:

### ✔ Cross-account access

You can allow:

- Another AWS account
    
- A role in another account
    
- A user in another account
    

### ✔ User-level and account-level permissions

You can control access at:

- The **account** level — entire AWS account allowed
    
- The **IAM principal** level — specific users or roles
    

### ✔ Resource-based policy

Unlike IAM, bucket policies attach directly to the S3 bucket, controlling who can perform actions on that resource.

This makes bucket policies the **MOST optimized** and flexible solution for:

- Multi-user access within the same account
    
- Cross-account permissions
    
- Fine-grained controls (specific folders, prefixes, permissions)
    

---

# 🧠 Topics You Need to Study

1. **IAM vs Resource-based policies**
    
    - IAM → identity-based
        
    - S3 bucket policy → resource-based
        
2. **Cross-account S3 access patterns**
    
    - When to use bucket policies
        
    - When to use IAM roles with STS AssumeRole
        
3. **S3 ACLs**
    
    - Legacy
        
    - Only for object-level permission compatibility
        
    - NOT recommended for new designs
        
4. **Security Groups**
    
    - Do NOT apply to S3
        
    - SGs only work for ENIs (EC2, RDS, Lambda ENI, etc.)
        

---

# 📌 Real AWS Examples (Simple)

### **Bucket Policy Example (Cross-account access)**

You want Account B to read your bucket in Account A:

```json
{
  "Effect": "Allow",
  "Principal": { "AWS": "arn:aws:iam::222222222222:root" },
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::mybucket/*"
}
```

This gives account-level access.

---

### **IAM Policy Example (Same-account access)**

User in same account can read a specific S3 prefix:

```json
{
  "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::project-data/user123/*"
}
```

IAM works well for same-account users **but fails for cross-account** unless the bucket policy permits it.

---

### **ACL Example (Not recommended)**

Legacy way to give object-level permissions.  
Hard to manage, limited, not scalable.

---

### **Security Groups Example**

Security groups cannot restrict or allow access to S3 — S3 is a **global service**.

---

![](attachments/Pasted%20image%2020251204132300.png)

# ✅ Best choice

**Leverage Amazon Aurora MySQL with Multi-AZ Aurora Replicas and create the dev database by restoring from the automated backups of Amazon Aurora.**

---

# ✅ Why this is the best answer

- **Aurora is designed for high read scale**: Aurora separates storage from compute and supports many **Aurora Replicas** that share the same storage layer, giving low-latency reads and fast failover.
    
- **Restoring from automated backups / snapshots (or using fast clone) does not impact production I/O** the way a logical dump (mysqldump) or a blocking full copy would. Snapshots are storage-level and are quick to create; restores produce an independent DB for dev without heavy read/write load on the production DB.
    
- **Multi-AZ + replicas** gives strong availability and read-scaling while keeping the production cluster responsive during dev copy operations.
    

(Aurora also supports fast database cloning which creates copies almost instantly by using copy-on-write storage techniques — ideal for dev/test copies without heavy production impact.)

---

# ❌ Why the other options are wrong

**1. RDS for MySQL Multi-AZ and use the standby as dev**

- The Multi-AZ **standby** is a synchronous _failover target_, not available for reads or dev use. You cannot use the standby for dev copies without promoting it (which causes downtime). This would break availability.
    

**2. Aurora MySQL + Multi-AZ replicas and restore dev via `mysqldump`**

- `mysqldump` is a **logical export** that reads all data and writes it out row-by-row — it is **I/O and CPU intensive** and will cause the same latency you’re trying to avoid. Using mysqldump on a production DB with heavy load is not acceptable for daily dev copies.
    

**3. RDS for SQL Server with Multi-AZ and read replica; use read replica as dev**

- RDS SQL Server support for read replicas is limited and, even when available, using a read replica as a dev database is risky: read replicas are intended for scaling reads, not as independent writable dev instances. Promoting a replica to be independent can be slow or disruptive (and promotion semantics differ by engine). Also migrating from MSSQL to RDS SQL Server may not solve the read-scaling pain as well as Aurora’s architecture does.
    

---

# Topics & concepts to study (precise list)

1. **Amazon Aurora architecture**
    
    - Separation of compute & distributed storage
        
    - Aurora Replicas vs RDS read replicas
        
    - Failover behavior and Multi-AZ for Aurora
        
2. **EFS / RDS / Aurora backup & restore**
    
    - Automated backups, snapshots, and snapshot restore flows
        
    - Fast database cloning (Aurora Clone / zero-copy snapshot techniques)
        
    - Point-in-time recovery
        
3. **Logical vs physical copy methods**
    
    - `mysqldump` (logical) vs snapshots/cloning (physical/volume-level) — impact on performance
        
4. **Read-scaling patterns**
    
    - Offload reads to replicas, caching (ElastiCache), read routing
        
5. **Dev/test data provisioning best practices**
    
    - Use snapshots/clones for rapid, low-impact provisioning
        
    - Masking/anonymizing sensitive data in dev copies
        
6. **Migration considerations**
    
    - Compatibility and trade-offs when migrating from SQL Server to Aurora MySQL (SQL dialect, stored procs, features)
        
7. **Cost & operational considerations**
    
    - Snapshot storage costs, extra clusters for dev, automated clone lifecycle
        

---

# Short, concrete AWS examples

**Aurora read-scaling**

- Architecture: One Aurora writer instance + multiple Aurora Replicas in the same cluster. All replicas share the cluster’s storage (no separate full copy), so reads scale without duplicating storage.
    

**Fast dev copies (recommended)**

- Take an **Aurora DB cluster snapshot** (instant metadata operation).
    
- **Restore snapshot** into a new Aurora cluster in minutes (or use Aurora fast clone).
    
- The restore/cloning operation uses storage-level copy-on-write so production I/O is minimal.
    

**Why not mysqldump**

- `mysqldump -u user -p --databases prod_db > prod_db.sql` will sequentially read every table and write out SQL — this will stress production CPU and I/O and cause the latency you’re seeing.
    

**Real scenario**

- Media company runs Aurora cluster for production (writer + 5 replicas). Each morning they need a dev copy. They take a snapshot and restore it into a small Aurora cluster for dev (or use fast cloning). Production stays responsive; dev gets a consistent snapshot of data.


![](attachments/Pasted%20image%2020251205133956.png)


# ✅ **Correct Answer: Use Amazon EC2 Instance Hibernate**

---

# ❌ **Why your chosen answer (Create an AMI) is incorrect**

Creating an AMI **does not reduce application startup time**.

Why?

- An AMI only captures the _disk state_ (OS + installed software).
    
- It does **NOT** capture the _in-memory state_.
    
- When you start an EC2 instance from an AMI, it **boots from scratch** again.
    
- All your auxiliary programs still need to run → so the application still takes 3 minutes to initialize.
    

AMI = good for cloning servers  
AMI ≠ good for speeding up repeated startup after stop/start

So choosing AMI does **not** solve the "3-minute bootstrap delay."

---

# ✅ **Why the correct answer is: EC2 Hibernate**

EC2 Hibernate preserves RAM state by saving it to the EBS root volume when you stop the instance.

This means:

### ✔ Your application stays _warm_

All your in-memory processes, software, and application state resume instantly when you start the instance again.

### ✔ Startup time is dramatically reduced

EC2 resumes from a hibernated state **just like a laptop waking from sleep**.

### ✔ Perfect for long-running processes and ML workloads

Machine learning applications often load large models, libraries, or auxiliary programs into memory — hibernate avoids reloading them each time.

So instead of 3 minutes, startup might take only a few seconds.

---

# 🧠 Topics you need to study

1. **EC2 Instance Lifecycle**
    
    - start/stop vs reboot vs terminate
        
2. **EC2 Hibernate**
    
    - How it works
        
    - Requirements (EBS-backed instance, encrypted root volume, instance types with enough RAM)
        
    - What is saved (RAM, processes)
        
3. **Amazon Machine Images (AMIs)**
    
    - What AMIs include
        
    - When to use AMIs (cloning, autoscaling)
        
4. **User Data**
    
    - Used for _bootstrapping_ configuration on first launch
        
    - Runs on _initial boot only_, not subsequent stops/starts
        
5. **Instance Metadata**
    
    - For retrieving user data, IAM roles, instance info
        
    - Not relevant to performance
        
6. **Difference between AMI vs Hibernate vs User Data**
    
    - Common exam confusion topic
        

---

# 📌 Real AWS Examples (easy to understand)

### **EC2 Hibernate Example**

A researcher loads a 2GB deep learning model into memory.  
Without hibernate:

- Instance starts → OS boots → model loads → takes 3 minutes.
    

With hibernate:

- Instance stops, RAM is saved.
    
- When restarted → resumes instantly with model already loaded.
    

Startup time becomes 5–10 seconds.

---

### **AMI Example**

You create an AMI of the instance.  
Starting a new instance from AMI still requires:

- OS boot
    
- Application startup
    
- All auxiliary programs to run
    

Total time = still around 3 minutes.

---

### **User Data Example**

User data runs a bootstrap script at **first launch only**, e.g.:

```bash
#!/bin/bash
yum install httpd -y
service httpd start
```

But it **does not run** when simply stopping and starting the instance.

---

### **Metadata Example**

Metadata lets you fetch instance-specific settings:

```
curl http://169.254.169.254/latest/meta-data/instance-id
```

It has nothing to do with boot time.

---

![](attachments/Pasted%20image%2020251205134258.png)


Amazon EFS Infrequent Access  
  
Amazon Elastic File System (Amazon EFS) provides a simple, scalable, fully managed elastic NFS file system for use with AWS Cloud services and on-premises resources. Amazon EFS is a regional service storing data within and across multiple Availability Zones (AZs) for high availability and durability.  
  
Amazon EFS Infrequent Access (EFS IA) is a storage class that provides price/performance that is cost-optimized for files, not accessed every day, with storage prices up to 92% lower compared to Amazon EFS Standard. Therefore, this is the correct option.


---

![](attachments/Pasted%20image%2020251205134436.png)



## ✅ **Correct Answer: Dedicated Instances**

### ✔ Why?

- **Dedicated Instances** run on hardware dedicated to a single customer.
    
- They satisfy **regulatory and compliance requirements** that require single-tenant isolation.
    
- They do **not** require purchasing or managing physical hardware.
    
- They are **cheaper** than **Dedicated Hosts** because:
    
    - You are not paying for the full physical host.
        
    - You are only paying a per-instance fee + dedicated tenancy surcharge.
        

---

## ❌ Why NOT the other options?

### **Dedicated Hosts**

- Provide full control over the physical host.
    
- Needed only when:
    
    - You must bring your own licenses (BYOL), e.g., Windows Server or SQL Server licensing.
        
    - You require host-level visibility (CPU topology, sockets).
        
- **Most expensive option** — so not the "most cost-effective."
    

### **On-Demand Instances**

- Not single-tenant → **fails compliance requirement**.
    

### **Spot Instances**

- Also multi-tenant.
    
- Also not suitable for regulated workloads.
    

---

## Final Explanation (short & exam-ready)

> **Dedicated Instances** are the MOST cost-effective way to ensure that EC2 instances run on single-tenant hardware for compliance reasons. Dedicated Hosts are more expensive and only needed when host-level control or BYOL licensing is required.

---

![](attachments/Pasted%20image%2020251205134627.png)


# **Question 11 — Your Answer: Lambda Authorizer

Correct Answer: **Amazon Cognito User Pools**

---

## **1. Why Your Chosen Answer (Lambda Authorizer) Is Incorrect**

A **Lambda Authorizer** (formerly Custom Authorizer):

- **Does NOT provide built-in user management.**  
    It only verifies tokens or custom logic you define. You must **build and maintain** the entire authentication system yourself (user database, passwords, tokens).
    
- It increases complexity:  
    – You write custom code  
    – You manage identity storage  
    – You handle token issuance
    
- It is ideal when you must integrate with **custom identity systems**, **legacy authentication**, or **third-party identity providers** with special logic.
    

But the question explicitly says:

> **“The company would prefer a solution that offers _built-in user management_.”**

A Lambda authorizer does not offer this.

---

## **2. Why the Correct Answer (Cognito User Pools) Is Right**

**Amazon Cognito User Pools** is AWS’s built-in service for:

- Managing **user accounts** (create, store, delete users)
    
- Handling **passwords**
    
- Performing **authentication flow**
    
- Supporting **MFA**, **password policies**, **email/phone verification**
    
- Automatically issuing **JWT tokens**
    
- Integrating directly with API Gateway as an **authorizer**  
    → API Gateway can validate Cognito tokens **without Lambda**, **no custom code needed**.
    

This matches the requirement perfectly:

> **“built-in user management”**

Cognito **User Pools = user directory + authentication system**, exactly what is needed.

---

## **3. Topics & Concepts You Need to Study (With Short Explanations & AWS Examples)**

### **✔ Cognito User Pools**

- **What it is:** Managed user directory for apps.
    
- **Exam example:**  
    Your mobile app needs sign-up / sign-in + MFA → Use Cognito User Pools.
    

### **✔ Cognito Identity Pools**

- **What it is:** Provides **temporary AWS credentials** (STS) to users after they are authenticated.
    
- **Exam tip:** Used for S3, DynamoDB access **from client apps**.
    

### **✔ API Gateway Authorizers**

Study the differences:

|Option|Manages Users?|Use Case|
|---|---|---|
|**Cognito User Pools**|✔ Yes|Apps needing built-in user sign-in|
|**Lambda Authorizer**|❌ No|Custom auth logic, external IdP|
|**AWS_IAM Authorization**|❌ No|IAM roles, SigV4 signing (server-to-server)|

### **✔ IAM Authorization (SigV4)**

- Used for **machine-to-machine authenticated requests**.
    
- Example: EC2 instance calling API Gateway using instance role.
    

---

## **4. Simple Real AWS Example for Understanding**

### **Scenario: You are building a mobile app. Users should log in and call your API.**

Using **Cognito User Pools**:

1. User signs up → Cognito stores username/password.
    
2. User logs in via mobile app → Cognito returns a **JWT token**.
    
3. App calls API Gateway → token is included in headers.
    
4. API Gateway checks token against **User Pool authorizer**.
    
5. If valid → request reaches Lambda backend.
    

**No custom code for auth. No user DB. Fully managed.**

---

![](attachments/Pasted%20image%2020251205134832.png)

---

![](attachments/Pasted%20image%2020251205135122.png)


---

# **Question 13 — Your Answer: Aurora Multi-Master

Correct Answer: Aurora Global Database**

---



## **1. Why Your Chosen Answer (Aurora Multi-Master) Is Incorrect**

**Aurora Multi-Master** allows **multiple write nodes in the same region**, which helps with:

- High availability **within a single region**
    
- Distributing writes across multiple instances in that region
    

❌ Limitations for this use case:

- Multi-master is **not global** — all nodes are in the same AWS region.
    
- Users in other geographies still experience **high latency** for read/write operations.
    
- RPO and RTO for cross-region disaster recovery is **not covered**; only regional failover is supported.
    

So it **does not meet the “least latency globally” requirement**.

---

## **2. Why the Correct Answer (Aurora Global Database) Is Right**

**Aurora Global Database** is designed for **global, low-latency applications**:

- **Primary cluster in one region** handles writes
    
- **Secondary clusters in multiple regions** handle reads
    
- Uses **physical replication** with typical latency of **less than a second** → meets **RPO of seconds**
    
- Failover to a secondary region can happen **within a minute** → meets **RTO of ~1 minute**
    
- Reduces latency for read-heavy workloads by directing users to the nearest **regional read cluster**
    

**Key points**:

- Best for **multi-region apps** with global users
    
- Optimizes **read latency**
    
- Provides **disaster recovery** and low RTO/RPO
    

---

## **3. Why the Other Options Are Wrong**

1. **Aurora Provisioned DB cluster**
    
    - Standard single-region cluster
        
    - No global replication → high latency for international users
        
2. **Aurora Multi-Master**
    
    - Multiple writes in a single region
        
    - **Does not reduce latency for users in other geographies**
        
3. **Aurora Serverless**
    
    - Scales compute automatically
        
    - **Still single-region**, not designed for global read/write low latency
        

---

## **4. Topics & Concepts You Need to Study**

1. **Aurora Deployment Types**
    
    - Standard Provisioned
        
    - Multi-Master (multi-node writes, single region)
        
    - Global Database (multi-region reads + disaster recovery)
        
    - Serverless
        
2. **Recovery Objectives**
    
    - **RPO (Recovery Point Objective)**: max data loss tolerated
        
    - **RTO (Recovery Time Objective)**: max downtime tolerated
        
3. **Global Database Architecture**
    
    - Physical replication across regions
        
    - Read-only regional clusters for global latency reduction
        
    - Failover process
        
4. **Read/Write Scaling**
    
    - Multi-Master: write scaling within a region
        
    - Global DB: read scaling across regions
        

---

## **5. Real AWS Example**

- A healthcare app has users in **US, Europe, and Asia**.
    
- Aurora Global DB setup:
    

|Region|Role|Purpose|
|---|---|---|
|US-East-1|Primary writer|Accepts writes|
|EU-West-1|Secondary reader|Local reads for EU users|
|AP-Southeast-1|Secondary reader|Local reads for Asia users|

- Users in Europe read from **EU cluster** → latency < 50 ms
    
- Users in Asia read from **AP cluster** → latency < 100 ms
    
- If US cluster fails, failover can promote EU cluster in ~1 min → meets RTO/RPO requirements
    

---

