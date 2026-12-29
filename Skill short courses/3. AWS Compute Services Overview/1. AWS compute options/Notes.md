# Course Scenario 

![](attachments/Pasted%20image%2020251121112433.png)

# AWS compute Options 

![](attachments/Pasted%20image%2020251121112712.png)

![](attachments/Pasted%20image%2020251121112745.png)

![](attachments/Pasted%20image%2020251121113145.png)

![](attachments/Pasted%20image%2020251121113206.png)

![](attachments/Pasted%20image%2020251121113217.png)

![](attachments/Pasted%20image%2020251121113241.png)

# AWS compute options 

## Compute 

### Compute 

![](attachments/Pasted%20image%2020251121113414.png)

![](attachments/Pasted%20image%2020251121113432.png)


### EC2 

![](attachments/Pasted%20image%2020251121113500.png)

![](attachments/Pasted%20image%2020251121113512.png)

## Containers 

### Container services 

![](attachments/Pasted%20image%2020251121113633.png)


### Amazon EKS

![](attachments/Pasted%20image%2020251121113656.png)


### Amazon ECS 

![](attachments/Pasted%20image%2020251121113717.png)


## Serverless

### Serverless

![](attachments/Pasted%20image%2020251121113801.png)

### Lambda 

![](attachments/Pasted%20image%2020251121113820.png)

![](attachments/Pasted%20image%2020251121113829.png)

# Defining serverless computing 

![](attachments/Pasted%20image%2020251121113930.png)


![](attachments/Pasted%20image%2020251121113958.png)

## **What is serverless computing on the AWS Cloud?**

![](attachments/Pasted%20image%2020251121114038.png)

![](attachments/Pasted%20image%2020251121114046.png)

![](attachments/Pasted%20image%2020251121114059.png)

## Differentiating compute options 

### Instances : Amazon EC2

![](attachments/Pasted%20image%2020251121114157.png)

![](attachments/Pasted%20image%2020251121114211.png)

![](attachments/Pasted%20image%2020251121114234.png)

### Containers : Amazon ECS and Amazon EKS

![](attachments/Pasted%20image%2020251121114305.png)

![](attachments/Pasted%20image%2020251121114324.png)

Because the application is self contained, it can either run on an EC2 instance or run serverlessly on AWS Fargate. 

AWS Fargate is a technology that you can use with Amazon ECS to run containers without having to manage servers or clusters of Amazon EC2 instances. 

With Fargate, you no longer have to provision, configure, or scale clusters of virtual machines to run containers.

How can a container run on either an EC2 instance or serverless with Fargate? 

Think of the container as a suitcase. You pack it with all the items that the application needs to run. Inside a container are all the necessary executables, binary code, libraries, and configuration files. 

No matter where you take this suitcase, the application runs just the same because all the items that the application needs are stuffed inside the suitcase. You can place the container down and then run the application on Amazon EC2 or on a serverless service. And you can even run it if the underlying hardware changes. 

With regard to size, a container is also smaller and more portable than an EC2 instance, but it's larger than your typical code snippet.

### Serverless : Lambda

![](attachments/Pasted%20image%2020251121114442.png)

With Lambda, you don't have to provision or manage any server instances. 

You build your code, and Lamdba automatically allocates compute resources to run it. 

Lambda handles everything required to run your code based on the incoming request or event and will scale automatically as needed. 

You can set up your code to be automatically invoked from other AWS services or call it directly from any web or mobile app.

Unlike running instances, which you pay for even when they are not busy, with Lambda you pay only for the compute time you consume. 

You only pay when your code is running.