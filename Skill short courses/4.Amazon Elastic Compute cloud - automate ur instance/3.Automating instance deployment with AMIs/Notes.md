# Introducing AMIs

> [!NOTE]
> An AMI is a template that contains the software configuration required to launch a virtual compute instance.

Standardizing your deployed EC2 instances makes daily administration and troubleshooting less complicated. 

A standard image, stops unknown applications, agents, utilities, or one-off configurations that might require additional troubleshooting in the event of an unexpected issue. 

You can create a set of golden images for the different EC2 instance types and configurations in use. 

A golden image is the finalized, approved version of an instance used to create multiple copies of that image.

> A **golden image** is a finalized, approved EC2 instance snapshot used as a standardized template to create multiple identical instances.


## Understanding AMIs

An AMI is **a template that contains the software configuration required to launch an instance.*

This information includes the operating system, any preinstalled software, and the configuration files required to run the instance. 

An AMI can be very basic, such as containing only the operating system, or as complex as your needs dictate.


![](attachments/Pasted%20image%2020251124221106.png)

To launch a new EC2 instance, you need an AMI. A single AMI can launch multiple identical EC2 instances.

You can use an AMI provided by AWS or by the AWS community or an AMI purchased from the AWS Marketplace. You can also create your own. You can share, buy, or sell AMIs.

## Different types of AMIs

### AWS managed AMIs : 

![](attachments/Pasted%20image%2020251124235628.png)

## Create ur own AMIs: 

![](attachments/Pasted%20image%2020251124235649.png)


### AWS marketplace : 

![](attachments/Pasted%20image%2020251124235711.png)

### Shared AMIs

![](attachments/Pasted%20image%2020251124235721.png)

### Paid AMIs

![](attachments/Pasted%20image%2020251124235737.png)

### Verified providers : 

![](attachments/Pasted%20image%2020251124235805.png)

### Public shared AMIs : 

![](attachments/Pasted%20image%2020251124235822.png)

## Working with Paid AMIs

- Launching an instance from a paid AMI is the same as launching an instance from any other AMI. No additional parameters are required. 

- Billing for the instance is charged according to the rates set by the owner of the AMI. This is in addition to standard usage fees for the related web services, such as the hourly rate for running an m1.small instance type in Amazon EC2. Additional taxes might also apply.  
    Things to remember:
    - The owner of the paid AMI can confirm whether a specific instance was launched using that paid AMI. 
    - At the end of each month, you receive an email with the amount charged to your credit card for using any paid or supported AMIs during the month. This bill is separate from your regular Amazon EC2 bill.

- To see the verified provider designation from the AWS Command Line Interface (AWS CLI), run the **describe-images**command.

- Public images owned by Amazon or a verified provider have an aliased owner, which is either **amazon** or **aws-marketplace**. In the AWS CLI output, these values appear for **ImageOwnerAlias**. Other users can't alias their AMIs. Therefore, you can easily find AMIs from Amazon or verified providers.

## Pieces of an AMI 

### Root volume 

![](attachments/Pasted%20image%2020251125000035.png)


> **root volume** in an AMI is the main storage disk that contains everything needed for the instance to start and run—like the operating system and essential files.
 
> **Amazon Elastic Block Store (Amazon EBS)**
> 
> Amazon EBS is a type of storage you attach to EC2 instances.  
> Think of it like a durable hard drive in the cloud that your EC2 server uses to store its operating system, applications, and data.


> **Amazon EBS Snapshots**
> 
> EBS snapshots are backups of your EBS volumes.  
> They capture the state of your storage at a specific point in time so you can restore or create new volumes from them whenever needed.
> 

### Launch permissions 

![](attachments/Pasted%20image%2020251125000103.png)



### Block device mapping 

![](attachments/Pasted%20image%2020251125000120.png)

## AMI supported operating systems 

### Linux 

Amazon Linux 2023 and Amazon Linux 2 are AMIs supported and maintained by AWS. The following are some of the features of the Amazon Linux 2023 AMI and Amazon Linux 2 AMI:

- Repository access to multiple versions of MySQL, PostgreSQL, Python, Ruby, Apache Tomcat, and many more common packages
    
- Updates on a regular basis to include the latest components—these updates are also made available in the yum repositories for installation on running instances
    
- Packages that integrate with AWS services, including AWS CLI, Amazon EC2 API and AMI tools, the Boto library for Python, and the Elastic Load Balancing (ELB) tools
    

For detailed information about Linux AMIs, see [Amazon Machine Images (AMI)(opens in a new tab)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html).

### Windows 

AWS provides a set of publicly available AMIs that contain software configurations specific to Windows. 

- When you launch an instance from a Windows AMI, the **root device** for the Windows instance **is an EBS volume**.
- **Windows AMIs do not support instance store** for the root device.

For detailed information about Windows AMIs, see [AWS Windows AMIs(opens in a new tab)](https://docs.aws.amazon.com/AWSEC2/latest/WindowsGuide/windows-ami-version-history.html).

### macOS

Amazon EC2 Mac instances support macOS. EC2 Mac instances are ideal for developing, building, testing, and signing applications for Apple devices, such as iPhone, iPad, iPod, Mac, Apple Watch, and Apple TV.

  

For detailed information about macOS AMIs and instances, see [Amazon EC2 Mac Instances(opens in a new tab)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-mac-instances.html).

## Tagging 

With Amazon EC2, you can add tags to your AMIs and Amazon EBS snapshots during AMI creation. **Tags are key-value pairs that you assign to help organize, search, and identify resources. You can use tags to create cost allocation reports and control access.** You define fine-grained access controls using tags and AWS Identity and Access Management (IAM) policies to control access to resources and actions. 

You tag your AMIs and EBS snapshots through the **CreateImage API** or the AWS Management Console. By tagging resources at the time of creation, you eliminate the need to run custom tagging scripts to add tags after the instance creation.

# Automate for deployment 

## Bootstrapping : 

> **bootstrapping** is the process of automatically preparing and configuring an EC2 instance _as soon as it launches_, without needing manual setup.

Bootstrapping is the process of installing applications, dependencies, or customizations when an EC2 instance is launched.

### **What Bootstrapping Means in EC2**

When an EC2 instance starts for the first time, AWS gives you a way to run commands automatically.  

Bootstrapping uses this capability to:

- Install software (like web servers, agents, or application packages)
    
- Configure settings (network, environment variables, file changes)
    
- Download application code or dependencies
    
- Apply updates or security patches
    
- Customize the instance for its purpose
    

This is all done using a **user data script**, which executes as the instance boots.


### Step 1 Configure a base Amazon EC2 image 

![](attachments/Pasted%20image%2020251125000453.png)

The first step in bootstrapping is to configure a base Amazon EC2 AMI. 

Perhaps it's an AMI you built or one you acquired from the AWS Marketplace. 

This AMI has the operating system, patches, and any base utilities required for your environment.

### Step 2 : create a user data script

![](attachments/Pasted%20image%2020251125000521.png)
The second step is to add a script to the user data field when launching your image. 

To do this, provide commands or a command script to run when launching your instance. 

Input is base64 encoded when you launch your instance unless you select the **User data has already been base64 encoded** check box.

### Step 3 : Launching instance 

![](attachments/Pasted%20image%2020251125000839.png)

Using the standard base AMI, launch your EC2 instance. 

After the OS is up and running, it runs the user data script. 

The script automatically installs your applications, dependencies, and updates based on what's written in the user data script.

### **How It Works in Practice**

1. You start with a **base AMI** (just OS + basic tools).
    
2. In the **user data field**, you paste a script (bash, PowerShell, cloud-init, etc.).
    
3. When the EC2 instance launches:
    
    - The OS boots.
        
    - AWS passes the script to the instance.
        
    - The script runs automatically and performs the setup tasks.
        
4. The instance becomes fully configured and ready to use.

![](attachments/Pasted%20image%2020251125002749.png)


## Prebaking : 

Prebaking, sometimes called AMI baking, is the process of embedding a significant portion of your application artifacts in the AMI. Let's see how this is done. 

### Launch and EC2 Instance : 

The first step in prebaking is to launch the appropriate Amazon EC2 image you want to work with.

### Configure applications 

After launching the EC2 instance, install and configure any operating system patches, applications, dependencies, updates, utilities, system agents, and anything else required to run on the instance. 

When you're at this point, the instance looks like it would if you were to deploy it as part of your workload. This is a golden image.

### Create and AMI 

After your EC2 instance is configured with all the required software, you can create an AMI of this instance.


![](attachments/Pasted%20image%2020251125001411.png)

After the AMI is complete, you can deploy multiple identical copies of this instance with all your software installed and configured. 

Prebaking application components into an AMI can speed up the time to launch and operationalize an EC2 instance.

## Prebaking vs Bootstrapping : 

> so basically the prebaked ec2 instances come loaded with all the softwares and they only need to boot . but the bootstrapped ec2 instance will run the script when it is booted 


### ✅ **Prebaked EC2 Instances**

- Come **already loaded** with all required software, patches, agents, and configurations.
    
- When launched, they **only need to boot** — no extra installation steps.
    
- Very fast and consistent startup.
    

### ✅ **Bootstrapped EC2 Instances**

- Start from a more basic AMI.
    
- **Run a user-data script at boot** to install software, dependencies, and configurations.
    
- Slower startup and more dependent on the script running correctly.
    

### 🔑 **Simple comparison:**

**Prebaked = Everything is already installed. Just turn it on.**  
**Bootstrapped = Install everything when it turns on.**

|**Bootstrapping**|**Perbaking**|
|---|---|
|Installs software at launch using a user-data script|Installs software _before_ launch during AMI creation|
|Slower startup times|Very fast startup times|
|Risk of failures during boot|More stable because configuration is done ahead of time|
|Good for dynamic or frequently changing tasks|Great for consistent, static setups|

## Hybrid method 

The hybrid method means you **prebake the most important and stable components** into your AMI, and then **use bootstrapping scripts to apply dynamic, environment-specific, or frequently changing configurations** when the instance boots.

> **Hybrid = Prebake the big, stable stuff + Bootstrap the small, changing stuff.**

### **How the Hybrid Method Works**

### **1. Prebake (build into the AMI):**

These are items that rarely change and benefit from being ready immediately:

- Operating system & patches
    
- Core runtime (Java, Python, .NET, etc.)
    
- Security agents (antivirus, monitoring)
    
- Common tools/dependencies
    
- Frequently used packages
    
- Organization-wide baseline configuration
    

### **2. Bootstrap (user-data script at launch):**

Used for tasks that may vary by environment or change often:

- Environment-specific settings (DEV/QA/PROD)
    
- Application version downloads
    
- Configuration files pulled from S3/SSM/Secrets Manager
    
- Registering instance with monitoring or load balancers
    
- Temporary or dynamic settings

### Launch a base instance 

###  Prebake the instance but do not customize it

Install the patches, applications, and agents, but do not configure the application or add customer or vendor-specific information. 

This step prebakes a generic version of your software onto the base operating system. 

It differs from prebaking in that you do not include any configuration information.

### Create an AMI 

This instance has all the software and dependencies preinstalled, but none of the applications are configured.

### Bootstrape the instance : 

Now, use the prebaked AMI and add a user data script to run at the launch of the AMI to configure it with customized information. 

This essentially bootstraps the information when the instance launches.

![](attachments/Pasted%20image%2020251125001912.png)


# Image builder : 

- **What it is:**  
    A fully managed AWS service to **automate the creation, management, and deployment of customized server images (AMIs).**
    
- **Ownership:**  
    You **retain full ownership** of any images created in your account.
    
- **Key Features:**
    
    - Configure **pipelines** to automatically update and patch images.
        
    - Run **one-off image builds** without a pipeline.
        
    - Automates image maintenance, reducing manual effort.
        
    - Includes **AWS security settings** and built-in automation.
        
    - Automatically creates new images when software updates are available.
        
- **Cost & Integration:**
    
    - **No additional cost** for using Image Builder.
        
    - Integrates with **AWS Organizations** and allows sharing AMIs across accounts.
        
- **How to use it:**
    
    - Access via **AWS Console**, **CLI**, or **APIs**.
        
    - The **Console** provides a step-by-step wizard to guide image creation.
        
- **Benefits:**
    
    - Keeps images **up to date and secure** automatically.
        
    - Reduces manual effort for patching and maintenance.
        
    - Ensures **consistency and compliance** across your infrastructure.
        

**Monitoring and Notifications**

- Track the **progress of image builds** in real time.
    
- Use **Amazon CloudWatch Events** to get notifications for troubleshooting or debugging.
    

**Recipe File**

- Image Builder generates a **recipe file** that defines how the image is built.
    
- The recipe can be used with **version control systems** and **CI/CD pipelines** for repeatable automation.
    
 **Automatic Updates and Distribution**

- When new software updates are available, Image Builder:
    
    - **Automatically creates a new image**.
        
    - **Runs tests** on the image to ensure it works correctly.
        
    - **Distributes the image** to the specified AWS Regions.


# **Runbooks**

### **Definition**

- A **runbook** is a series of standardized steps for implementing, configuring, or managing items in your environment.
    
- Think of it as a **how-to guide** specific to your workloads or applications.
    

### **Purpose & Benefits**

- Provides **necessary instructions** to successfully implement workloads or procedures.
    
- Ensures **consistency, faster implementation, quicker response times**, and **fewer manual errors**.
    

### **Example**

Updating a static website might involve steps like:

1. Stage the content in a designated location.
    
2. Update the website to reference the new content.
    
3. Validate that the new content displays correctly.
    
4. Remove old content.
    

- Runbooks can also include **rollback steps** and notifications if something goes wrong.
    

### **How Runbooks Are Created**

- You can **use predefined runbooks** in AWS Systems Manager.
    
- You can **create custom runbooks** tailored to your specific needs.
    
- Runbooks can be monitored via the **Systems Manager console** or CLI.
    

### **Integration with Incident Management**

- **Incident Manager** (part of AWS Systems Manager) helps:
    
    - Mitigate and recover from application incidents.
        
    - Notify the right team members about impact.
        
    - Highlight relevant troubleshooting data.
        
    - Provide collaboration tools and automated response plans.
        
    - Escalate issues to reduce time to resolution.
        

### **Automation & Event-Driven Architecture**

- Runbooks can integrate with **Amazon EventBridge** to trigger **automations based on events**.
    
- Helps build scalable, automated, and event-driven operational workflows.