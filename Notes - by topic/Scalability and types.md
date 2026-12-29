In AWS, **scalability** is the ability of your workload to handle increases in demand by adding resources, and to shrink gracefully when demand drops. 

There are two primary ways to scale:

## **1. Vertical Scaling (Scaling UP)**

This involves adding more power (CPU, RAM, Storage) to an **existing** resource. 

- **How it works:** You stop your instance and change it from a `t3.micro` to a `m5.2xlarge`.

- **The Tradeoff:** It has a "ceiling" (you can only go as big as the largest available instance) and usually requires a brief **downtime** while the hardware spec is swapped.

- **Best for:** Legacy applications that aren't designed to run on multiple servers simultaneously.

- **AWS Tools:** Amazon EC2 Instance Types, RDS DB Instance Scaling. 

## **2. Horizontal Scaling (Scaling OUT)**

This involves adding **more resources** (more instances) to your fleet to share the load. 

- **How it works:** Instead of one giant server, you have ten small servers working together behind a Load Balancer.
- **The Tradeoff:** It requires a "stateless" architecture (where user data isn't saved on a specific server) but offers **infinite growth** and better fault tolerance.
- **Best for:** Modern web apps, microservices, and high-availability systems.
- **AWS Tools:** Amazon EC2 Auto Scaling, Amazon Aurora Read Replicas.