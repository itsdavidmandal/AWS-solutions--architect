# Introduction to AWS EC2 auto scaling 

Amazon EC2 Auto Scaling is a fully managed Amazon Web Services (AWS) service. It automatically adjusts the number of Amazon Elastic Compute Cloud (Amazon EC2) instances (virtual servers) in your application environment based on real-time demand. Amazon EC2 Auto Scaling monitors your application and provides the right amount of computing power at the right time.

![](attachments/Pasted%20image%2020251201003223.png)

Amazon EC2 Auto Scaling has a cost-effective pricing model where you pay only for the AWS resources you actually use. This means you pay for the EC2 instances Amazon EC2 Auto Scaling launches and the CloudWatch monitoring metrics you configure.



# Architecture and use cases 

![](attachments/Pasted%20image%2020251201003351.png)

## Create a VPC

Set up a virtual private cloud (VPC) with multiple Availability Zones, subnets, and security groups. These constructs isolate your application resources while maintaining secure access patterns.

## Auto Scaling group

Upload your application to an Amazon Machine Image (AMI) or containerize it with Amazon Elastic Container Registry (Amazon ECR) or Amazon Elastic Container Service (Amazon ECS). Then, configure an Auto Scaling group to automatically adjust the number of EC2 instances based on predefined metrics, such as CPU utilization or request count.

## Multi-AZ deployment

Enable Elastic Load Balancing (ELB) within multiple Availability Zones to increase the fault tolerance of your applications.

## Application Load Balancer

Increase the scalability and  
availability of your application  
by registering the Auto Scaling group with an Application Load Balancer. The Application Load Balancer will distribute incoming traffic across multiple instances to provide fault tolerance for your application.

# AWS services that integrate with **Amazon EC2 Auto Scaling**

![](attachments/Pasted%20image%2020251201003531.png)

# Key Points for Exam / Interview

- **ASG = core management unit** for scaling EC2 instances
    
- **Launch Configuration = immutable template**, use Launch Template for versioning/flexibility
    
- **Scaling policies:** Target tracking (automatic), Step scaling (threshold-based), Simple scaling (manual)
    
- **Cooldown period prevents rapid/flapping scaling actions**
    
- **Health checks + ELB integration** ensure availability and fault tolerance
    
- Supports **multi-AZ deployments** for high availability
    
- Works with **CloudWatch metrics** for scaling triggers

