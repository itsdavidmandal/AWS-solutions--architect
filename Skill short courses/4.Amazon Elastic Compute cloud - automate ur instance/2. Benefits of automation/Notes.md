> [!NOTE]
> **Automation is the use of processes and cloud management tools to reduce or eliminate manual intervention.**


# Defining automation: 
**Automation** is defined as **the use of processes and cloud management tools to reduce or eliminate manual intervention**.

Automation focuses on the setup, configuration, deployment, and support of infrastructure and the applications that run on it. Using automation, you can deploy environments in a rapid, standardized, and repeatable manner. You can improve efficiency and lower costs by removing manual processes.

# Benefits of automation : 


- **Reduces manual work** by automating repetitive and labor-intensive tasks.
    
- **Enables rapid, secure deployment** of multiple identical instances.
    
- **Eliminates human error** by ensuring consistent configurations across all deployments.
    
- **Improves operational tasks** such as inventory management, patching, compliance, and troubleshooting.
    
- **Faster incident resolution** because infrastructure becomes predictable and well-documented.
    
- **Better troubleshooting data** due to reduced likelihood of one-off configurations or accidental software additions.
    
- **Enhances observability** by providing a consistent foundation for monitoring.
    
- **Standardizes monitoring agents**, producing identical metrics across instances.
    
- **Simplifies dashboard and alarm creation** through consistent metric output.
    
- **Makes errors easier to detect** in a uniformly deployed environment.
    
- **Increases administrator effectiveness** through familiarity with a consistent setup.

# Roles involved in automating tasks : 

## AWS customers : 

Any AWS customer who wants to improve their operational efficiency at scale. Automation reduces errors associated with manual intervention, and can reduce time to resolution of common issues should use automation.

## Architects : 

Infrastructure experts responsible for resource design and deployment who want to automate their environment's deployment and configuration tasks should use automation. These are architects trusted to build automation solutions.

## Administrators 

Administrators who want to reliably resolve common issues, improve troubleshooting efficiency, and reduce repetitive operations should use automation.

## Users

Users who want to save time and use repeatable processes to automate time-consuming tasks that they typically perform manually should use automation.

# Types of automation : 

## Infrastructure automation : 

With infrastructure automation, you can build infrastructure components with a template that includes all the AWS resources that you want. 

Example resources you can include are EC2 instances or Amazon Relational Database Service (Amazon RDS) DB instances. 

After you create the template, the infrastructure automation tool takes care of provisioning and configuring the resources for you. 

You do not need to individually create and configure resources. 

You can replicate the templates across your organization and deploy them in identical infrastructure across AWS Regions and accounts. 

Use version-controlled templates for troubleshooting and compliance data.

==AWS CloudFormation is the AWS tool for infrastructure automation.==

![](attachments/Pasted%20image%2020251124220719.png)

## Deployment automation 

With deployment automation, you use cloud-centered tools to reduce manual efforts, whether through automating applications or using code to reduce manual effort. 

The use of automation increases velocity of deployments and decreases technical error caused by manual inputs.

AWS tools include the following:

- AWS CodeDeploy
- AWS Lambda
- AWS CodePipeline
- AWS Auto Scaling
- AWS Systems Manager

## Self -healing and self monitoring 

With self-healing and self-monitoring, the resources make proactive corrections and notifications when resources change.

Monitoring tools and configuration management scripts proactively create alarms and notifications and resolve issues. 

For example, when an instance doesn't respond, it is put into an unhealthy state. The tool deploys a new instance, or your load balancer automatically shifts traffic patterns to a healthy instance and notifies the team of the situation.

AWS tools include the following:

- Lambda
- AWS Config
- Amazon Inspector
- AWS CloudTrail

## Tools covered in this course 
Sofía provides the team with the most critical topics to consider when automating the infrastructure. These are AMIs, Auto Scaling groups, CodePipeline, observability and monitoring solutions, and auditing for compliance and security purposes. 

You will learn about each of these topics as you move through the course.