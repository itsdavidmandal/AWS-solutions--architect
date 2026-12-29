> [!NOTE]
> ****Launch templates store launch parameters, so you don't have to specify them every time you launch an instance.****


# **Launch Templates**

### **Definition**

- A **launch template** stores all the parameters needed to launch an EC2 instance.
    
- Instead of specifying these parameters every time, you can reuse the template.
    

### **What It Can Include**

- **AMI ID** (the base image for the instance)
    
- **Instance type** (size and capacity)
    
- **Network settings** (VPC, subnets, security groups)
    
- **Other launch parameters** like key pairs, storage, or tags
    

### **Benefits**

- **Streamlines instance launch** by capturing all parameters in one place.
    
- **Reduces steps and errors** during instance creation.
    
- **Ensures standards and best practices** are applied consistently.
    
- **Helps manage costs** by standardizing instance types and configurations.
    
- **Improves security** by consistently applying security settings.
    

---

## **Key Parameters in a Launch Template**

### **1. Instance Configuration**

- **AMI ID** – the base Amazon Machine Image to launch.
    
- **Instance type** – size and compute capacity (e.g., t3.micro, m5.large).
    
- **Key pair** – SSH key for accessing the instance.
    
- **User data** – scripts or commands to run at launch (bootstrapping).
    
- **IAM role** – instance profile for permissions.
    
- **Monitoring** – enable or disable CloudWatch monitoring.
    

### **2. Network & Security**

- **VPC & Subnet** – network placement of the instance.
    
- **Security groups** – firewall rules for inbound/outbound traffic.
    
- **Private IP addresses** – specify static IPs if needed.
    
- **Elastic IPs** – attach public IPs to instances.
    

### **3. Storage**

- **Root volume configuration** – size, type (EBS), and delete-on-termination flag.
    
- **Additional EBS volumes** – attach extra storage volumes.
    
- **Volume encryption** – enable encryption for security.
    

### **4. Advanced Options**

- **Placement groups** – control instance placement for high availability or performance.
    
- **Tenancy** – default or dedicated instances.
    
- **Capacity reservation preferences** – optional reservation for guaranteed capacity.
    
- **Spot instance options** – max price, interruption behavior, or spot allocation strategy.
    

### **5. Tags**

- **Resource tags** – key-value pairs to categorize and manage instances.
    

# **Versioning templates**

For each launch template, you can create one or more numbered launch template versions. 

Each version can have different launch parameters. 

When you launch an instance from a launch template, you can use any version of the launch template. 

If you do not specify a version, the default version is used. 

You can set any of your launch template versions as the default version. 

However, if no default version is specified, the first version of the launch template is used.

![](attachments/Pasted%20image%2020251125003948.png)

# Launch template benefits

Implementing a launch template helps you do the following:

- Streamline and simplify the launch process.
- Reduce the number of steps required to create an instance by capturing all the launch parameters in one resource. 
- Simplify implementation of standards and best practices.
- Manage costs better.
- Improve your security posture.
- Minimize the risk of deployment errors.


# **Launch template restrictions**

The following rules apply to launch templates and launch template versions:

- **Quotas** – Each AWS account can have up to a maximum of **5,000 launch templates per Region** and up to **10,000 versions per launch template**.
    
- **Optional parameters** – Launch template parameters are optional. However, you must ensure that your request to launch an instance includes all the required parameters. **For example, if your launch template does not include an AMI ID, you must specify the launch template and AMI ID when you launch an instance.**
    
- **Validation** – Launch template **parameters are not fully validated** when you create the launch template. If you specify incorrect values for parameters, or if you do not use supported parameter combinations, the instance cannot launch using this launch template. Ensure that you specify the correct values for the parameters and that you use supported parameter combinations. For example, to launch an instance in a placement group, you must specify a supported instance type.
    
- **Tags** – **You can tag a launch template**, but **you cannot tag a launch template version**.
    
- **Immutable** – Launch templates are immutable. **To modify a launch template, you must create a new version** of the launch template.
    
- **Version numbers** – Launch template versions are **numbered in the order in which you create them.** When you create a launch template version, you cannot specify the version number yourself.

![](attachments/Pasted%20image%2020251125004136.png)


![](attachments/Pasted%20image%2020251125004211.png)


# Designing for scalability 

## EC2 instances and availability zones 

### **Why Spread Instances Across AZs**

- Protects applications from **failure in a single AZ**.
    
- Improves **availability and resilience** during planned or unplanned interruptions.
    

### **Best Practices for Distribution**

- **Equal distribution**: Spread instances evenly across AZs.
    
    - Example: 9 instances across 3 AZs → 3 instances per AZ.
        
    - If one AZ fails, only a portion of instances is impacted.
        
- **Avoid unequal distribution**:
    
    - Example: 8 instances in one AZ and 2 in others.
        
    - If the heavily loaded AZ fails, remaining capacity may not be sufficient for all users.
        

### **Using Auto Scaling**

- **Amazon EC2 Auto Scaling** ensures instances are **evenly distributed and available**.
    
- **Scaling** adjusts compute capacity automatically:
    
    - Increase or decrease instance count based on demand.
        
    - Maintain a minimum number of instances for high availability.
        

## **Amazon EC2 Auto Scaling**

### **Purpose**

- Ensures you have the **right number of EC2 instances** to handle your application’s load.
    
- Automatically adjusts the number of instances **up or down** based on demand.
    

### **Key Concepts**

- **Auto Scaling Group (ASG):** A collection of EC2 instances managed together.
    
- **Minimum size:** The smallest number of instances the group should maintain.
    
- **Maximum size:** The largest number of instances the group can scale up to.
    
- **Desired capacity:** The target number of instances that should be running under normal conditions.
    

### **How It Works**

1. **Set the desired capacity** when creating the group (or modify later).
    
2. **Scaling policies** define when to add or remove instances.
    
3. Auto Scaling **launches or terminates instances** automatically:
    
    - If demand **increases**, more instances are added (up to max size).
        
    - If demand **decreases**, extra instances are terminated (not below min size).
        

### **Example**

- **Minimum:** 1 instance
    
- **Desired capacity:** 2 instances
    
- **Maximum:** 4 instances
    
- If traffic spikes, Auto Scaling can add **2 more instances** to handle the load (total = 4).
    
- When traffic drops, the extra instances are **terminated**, returning to the desired capacity of 2.

![](attachments/Pasted%20image%2020251125004555.png)

## Understanding your workloads: 

![](attachments/Pasted%20image%2020251130204442.png)

## Setting the number of instances

  
If you need a fixed number of instances, you can set the same value for minimum, maximum, and desired capacity. After you create your Amazon EC2 Auto Scaling group, the group starts by launching enough instances to meet its desired capacity. If there are no other scaling conditions attached to the group, it maintains this number of running instances at all times. Your Amazon EC2 Auto Scaling group continues to maintain a fixed number of instances even if an instance becomes unhealthy.


##  Health checks for auto scaling instances

|                                               |                                                                                                                                                                                                                                                                                            |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Health Check Type**                         | **What It Checks**                                                                                                                                                                                                                                                                         |
| Amazon EC2 status checks and scheduled events | This health check type verifies the instance is running and looks for underlying hardware or software issues.<br><br>This is the default health check for an Amazon EC2 Auto Scaling group.                                                                                                |
| ELB health checks                             | This health check type verifies if the load balancer reports the instance as healthy and confirms if the instance is available to handle requests.<br><br>To run this health check type, you must activate it for your Amazon EC2 Auto Scaling group.                                      |
| Amazon VPC Lattice health checks              | This health check type verifies if Amazon Virtual Private Cloud (Amazon VPC) Lattice reports the instance as healthy. It also confirms if the instance is available to handle requests.<br><br>To run this health check type, you must activate it for your Amazon EC2 Auto Scaling group. |
| Custom health checks                          | This health check type looks for any other problems that might indicate instance health issues according to your custom health checks.                                                                                                                                                     |

## Ways to scale : 

### Manual scaling : 

Manual scaling is the most basic way to scale your resources. 

You specify the change in the maximum, minimum, or desired capacity of your Amazon EC2 Auto Scaling group. 

Amazon EC2 Auto Scaling manages the process of creating or terminating instances to maintain the updated capacity. 

For more information, see [Manual Scaling for Amazon EC2 Auto Scaling(opens in a new tab)](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-manual-scaling.html).

### Dynamic scaling : 

Dynamic scaling scales the capacity of your Amazon EC2 Auto Scaling group as traffic changes occur. You define a scaling policy that dynamically resizes your Amazon EC2 Auto Scaling group to meet changes in demand.

For example, let's say you have a web application that currently runs on two instances. You want the CPU utilization of the Amazon EC2 Auto Scaling group to stay at around 50 percent when the load on the application changes. 

Dynamic scaling is useful for scaling in response to changing conditions. If you don't know when the conditions will change, you can set up Amazon EC2 Auto Scaling to respond for you. For more information, see [Dynamic Scaling for Amazon EC2 Auto Scaling.(opens in a new tab)](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scale-based-on-demand.html)


Amazon EC2 Auto Scaling supports the following types of dynamic scaling policies:

- Target tracking scaling – Increase and decrease the current capacity of the group based on a CloudWatch metric and a target value. It works similar to the way your thermostat maintains the temperature of your home—you select a temperature, and the thermostat does the rest.
    
- Step scaling – Increase and decrease the current capacity of the group based on a set of scaling adjustments, known as step adjustments. These adjustments vary based on the size of the alarm breach.
    
- Simple scaling – Increase and decrease the current capacity of the group based on a single scaling adjustment with a cooldown period between each scaling activity.

### Predictive scaling : 

Use predictive scaling to increase the number of EC2 instances in your Amazon EC2 Auto Scaling group in advance of daily and weekly patterns in traffic flows.

  

Predictive scaling is well suited for situations where you have the following:

- Cyclical traffic, such as high use of resources during regular business hours and low use of resources during evenings and weekends
    
- Recurring on-and-off workload patterns, such as batch processing, testing, or periodic data analysis
    
- Applications that take a long time to initialize, causing a noticeable latency impact on application performance during scale-out events
    

You can combine predictive scaling and dynamic scaling to scale your Amazon EC2 capacity faster. For more information, see [Predictive Scaling for Amazon EC2 Auto Scaling.](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-predictive-scaling.html)

### Scheduled scaling : 

Scheduled scaling helps you to set up your own scaling schedule according to predictable load changes. For example, let's say that every week the traffic to your web application starts to increase on Wednesday. 

It then remains high on Thursday and starts to decrease on Friday. You can configure a schedule for Amazon EC2 Auto Scaling to increase capacity on Wednesday and decrease capacity on Friday.

Scaling by schedule means that Amazon EC2 Auto Scaling performs the scaling actions automatically as a function of time and date. This is useful when you know exactly when to increase or decrease the number of instances in your group because the need is predictable. For more information, see [Scheduled Scaling for Amazon EC2 Auto Scaling.](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-scheduled-scaling.html)

## Latency mitigation : 

![](attachments/Pasted%20image%2020251130205754.png)

![](attachments/Pasted%20image%2020251130205807.png)

![](attachments/Pasted%20image%2020251130205815.png)

