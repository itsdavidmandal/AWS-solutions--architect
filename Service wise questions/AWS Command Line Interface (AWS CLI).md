[AWS Command Line Interface (AWS CLI)](../Notes%20-%20by%20topic/AWS%20Command%20Line%20Interface%20(AWS%20CLI).md)

Here are **20 AWS SAA-C03 level practice questions on AWS Command Line Interface (AWS CLI)**, with the **correct answer shown after each question**. These questions cover **automation, authentication, configuration, and AWS API interaction**, which are relevant concepts for the **SAA-C03 exam**.

---

# AWS Command Line Interface (AWS CLI) — Practice Questions (SAA-C03)

---

### 1. What is the primary purpose of the **AWS Command Line Interface (AWS CLI)**?

a) To create graphical dashboards for AWS services  
b) To interact with AWS services using command-line commands  
c) To monitor AWS infrastructure  
d) To store AWS logs

✅ **Answer:** b) To interact with AWS services using command-line commands

---

### 2. Which protocol does the AWS CLI primarily use to communicate with AWS services?

a) FTP  
b) HTTP/HTTPS APIs  
c) SSH  
d) TCP sockets

✅ **Answer:** b) HTTP/HTTPS APIs

---

### 3. Which AWS CLI command is used to **configure credentials and default region settings**?

a) aws init  
b) aws configure  
c) aws setup  
d) aws login

✅ **Answer:** b) aws configure

---

### 4. Where are AWS CLI credentials typically stored on a local machine?

a) ~/.aws/credentials  
b) ~/.aws/config  
c) Both of the above  
d) /etc/aws/credentials

✅ **Answer:** c) Both of the above

---

### 5. Which AWS CLI command lists all **Amazon S3 buckets** in an AWS account?

a) aws s3 list  
b) aws s3 ls  
c) aws s3 show  
d) aws s3 buckets

✅ **Answer:** b) aws s3 ls

---

### 6. Which AWS service provides the **credentials used by AWS CLI for authentication**?

a) AWS Identity and Access Management (IAM)  
b) AWS Config  
c) AWS Trusted Advisor  
d) AWS Systems Manager

✅ **Answer:** a) AWS Identity and Access Management (IAM)

---

### 7. Which AWS CLI feature allows users to **execute commands using temporary credentials from IAM roles**?

a) Role-based authentication  
b) Credential profiles  
c) IAM role assumption  
d) Access token management

✅ **Answer:** c) IAM role assumption

---

### 8. Which AWS CLI command retrieves information about **running EC2 instances**?

a) aws ec2 describe-instances  
b) aws ec2 list-instances  
c) aws ec2 get-instances  
d) aws ec2 show-instances

✅ **Answer:** a) aws ec2 describe-instances

---

### 9. Which AWS CLI feature allows users to **store multiple credential configurations**?

a) Multiple authentication tokens  
b) Named profiles  
c) Credential containers  
d) Access roles

✅ **Answer:** b) Named profiles

---

### 10. Which AWS service records **API activity triggered by AWS CLI commands**?

a) AWS CloudTrail  
b) AWS Config  
c) AWS GuardDuty  
d) AWS Inspector

✅ **Answer:** a) AWS CloudTrail

---

### 11. Which AWS CLI command is used to **copy files to Amazon S3**?

a) aws s3 upload  
b) aws s3 cp  
c) aws s3 copy  
d) aws s3 put

✅ **Answer:** b) aws s3 cp

---

### 12. Which AWS CLI feature allows **automation of repetitive AWS tasks**?

a) Command scripting  
b) Automation modules  
c) CLI workflows  
d) AWS macros

✅ **Answer:** a) Command scripting

---

### 13. Which AWS CLI command is used to **synchronize local directories with an S3 bucket**?

a) aws s3 copy  
b) aws s3 sync  
c) aws s3 upload  
d) aws s3 move

✅ **Answer:** b) aws s3 sync

---

### 14. Which AWS CLI command retrieves **identity information for the current AWS account**?

a) aws iam get-user  
b) aws sts get-caller-identity  
c) aws iam get-account  
d) aws account get-identity

✅ **Answer:** b) aws sts get-caller-identity

---

### 15. Which AWS CLI command format is generally used?

a) aws  
b) aws  
c) aws  
d) aws

✅ **Answer:** a) aws

---

### 16. Which AWS CLI feature allows **filtering and formatting output**?

a) Output options and query parameters  
b) Command modifiers  
c) CLI formatters  
d) Output modules

✅ **Answer:** a) Output options and query parameters

---

### 17. Which AWS CLI command option specifies **the output format (JSON, text, table)**?

a) --format  
b) --output  
c) --display  
d) --view

✅ **Answer:** b) --output

---

### 18. Which AWS CLI capability allows **automating infrastructure management through scripts**?

a) CLI automation  
b) Infrastructure scripting  
c) Infrastructure as Code integration  
d) Command orchestration

✅ **Answer:** c) Infrastructure as Code integration

---

### 19. Which AWS service allows **running AWS CLI commands directly from the browser without local installation**?

a) AWS CloudShell  
b) AWS Systems Manager  
c) AWS CloudWatch  
d) AWS Config

✅ **Answer:** a) AWS CloudShell

---

### 20. Which of the following best describes **AWS CLI**?

a) A command-line tool that allows users to interact with AWS services by issuing commands to AWS APIs  
b) A graphical dashboard for monitoring AWS infrastructure  
c) A storage service for AWS logs  
d) A database management tool

✅ **Answer:** a) A command-line tool that allows users to interact with AWS services by issuing commands to AWS APIs

---

# Key AWS CLI Concepts (SAA-C03)

|Concept|Explanation|
|---|---|
|**Purpose**|Command-line interaction with AWS APIs|
|**Authentication**|IAM credentials or assumed roles|
|**Configuration Files**|~/.aws/config and ~/.aws/credentials|
|**Profiles**|Multiple credential configurations|
|**Automation**|Script-based infrastructure management|
|**Output Formats**|JSON, table, or text|

---

# Important SAA-C03 Exam Scenarios

|Scenario|Correct Tool|
|---|---|
|Automate AWS operations via scripts|**AWS CLI**|
|Programmatically interact with AWS services|**AWS CLI or SDK**|
|Run commands from browser without installing CLI|**AWS CloudShell**|
|Monitor API activity from CLI commands|**AWS CloudTrail**|

---

If you'd like, I can also generate:

- **20 extremely tricky AWS developer & management tool questions** (CLI vs SDK vs Console vs CloudShell)
    
- **A full AWS management tools comparison chart**
    
- **A DevOps & automation cheat sheet for SAA-C03** (very helpful for exam scenarios).