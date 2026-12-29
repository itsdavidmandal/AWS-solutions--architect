
# 💻 **AWS CLI (Command Line Interface)**

**AWS CLI** is a **unified tool** to manage AWS services from your **command line or scripts**. It provides a way to **interact with AWS programmatically without using the console**.

> Think: **“Everything you can do in the AWS console, you can automate via CLI.”**

---

## 🔹 Key Features

- **Unified tool** → Single CLI for all AWS services
    
- **Cross-platform** → Works on Windows, macOS, Linux
    
- **Scripting & Automation** → Automate repetitive tasks
    
- **Output Formats** → JSON, text, table
    
- **Profiles & Configurations** → Multiple accounts, roles, regions
    
- **Integration with CI/CD** → DevOps pipelines, scripts
    

---

## 🔹 Basic Architecture

```
User/Script
     ↓
AWS CLI Command
     ↓
AWS SDK (Python/Boto3 or others)
     ↓
AWS Service API
     ↓
Response to CLI
```

---

## 🔹 Common Commands & Patterns

|Command|Description|
|---|---|
|`aws s3 ls`|List S3 buckets or objects|
|`aws ec2 describe-instances`|List EC2 instances|
|`aws iam list-users`|List IAM users|
|`aws configure`|Configure access key, secret, region, output format|
|`aws s3 cp`|Copy files to/from S3|
|`aws cloudformation deploy`|Deploy CloudFormation stacks|
|`--profile`|Use a specific AWS profile|
|`--region`|Override default region for a command|
|`--query`|Filter output using JMESPath|

---

## 🔹 Security

- Uses **Access Key ID and Secret Access Key** for authentication
    
- Can assume **IAM roles** for temporary credentials
    
- Can use **MFA** for added security
    
- Supports **named profiles** for multiple accounts
    

---

## 🔹 Use Cases

- Automate EC2, S3, RDS, and other resource creation
    
- Manage IAM users, roles, and policies programmatically
    
- Script deployments and updates for DevOps pipelines
    
- Retrieve metrics or logs from CloudWatch
    
- Bulk operations on S3 or DynamoDB
    

---

## 🔹 Exam Focus / Probable Question Scenarios

- **Scenario 1:** “Automate EC2 instance creation using CLI” → **`aws ec2 run-instances`**
    
- **Scenario 2:** “Copy multiple files to S3 efficiently” → **`aws s3 cp` or `aws s3 sync`**
    
- **Scenario 3:** “Switch between multiple AWS accounts in scripts” → **Use `--profile`**
    
- **Scenario 4:** “Filter output to include only certain fields” → **`--query` parameter**
    
- **Scenario 5:** “Set region-specific commands without changing default” → **`--region` parameter**
    
- **Scenario 6:** “Integrate with CI/CD pipelines for automation” → **AWS CLI scripts**
    

---

## 🔹 One-Line Summary

> **AWS CLI is a unified command-line tool to manage AWS services, automate tasks, and integrate with scripts or DevOps pipelines.**

---

If you want, I can next **create a “Quick AWS CLI Cheat Sheet”** with **all major commands and their exam-relevant use cases**—very handy for SAA-C03 prep.

Do you want me to make that?