The AWS Well-Architected Framework is a set of "north star" principles designed to help you build secure, high-performing, and efficient infrastructure.

Here are the **6 Pillars**:

1. **Operational Excellence**: Focuses on running and monitoring systems, and continually improving processes. Key concept: **"Perform operations as code"** using tools like AWS CloudFormation.

2. **Security**: Focuses on protecting data and systems. It emphasizes **strong identity foundations** through AWS IAM and maintaining traceability with AWS CloudTrail.

3. **Reliability**: Ensures a workload performs its intended function correctly and consistently. It relies on **distributed architecture** to prevent single points of failure and AWS Auto Scaling for recovery.

4. **Performance Efficiency**: Focuses on using computing resources efficiently. It encourages "going global in minutes" and using **serverless architectures** like AWS Lambda to remove the burden of managing hardware.

5. **Cost Optimization**: Focuses on avoiding unnecessary costs. This involves using **Managed Services** to reduce operational costs and analyzing spend with AWS Cost Explorer.

6. **Sustainability**: The newest pillar (added in 2021), focusing on minimizing the **environmental impact** of running cloud workloads by optimizing resource utilization and reducing energy consumption.

---

==**Operational Excellence** is about _how you work_ (the human and process side),
**Performance Efficiency** is about _how your tech works_ (the speed and resource side)==.

---

## **1. Operational Excellence (Process & People)**

This pillar focuses on managing the lifecycle of your application. It’s about making sure you can deploy changes reliably and recover from failures without a headache.

- **Core Goal:** Continuous improvement and predictability.
- **Key Habit:** "Everything as Code." If you can't script it, it's a liability.
- **AWS Example:** Using AWS CloudFormation to deploy your entire stack so that your "Test" and "Production" environments are identical. If something breaks, you use AWS CloudWatch to see exactly why.

## **2. Performance Efficiency (Speed & Resources)**

This pillar focuses on using the right technical resources to meet your requirements as demand changes. It’s about picking the fastest, most efficient "engine" for the job.

- **Core Goal:** Speed and avoiding waste.
- **Key Habit:** "Selection and Scaling." Don't use a massive server if a Lambda function can do it in seconds.
- **AWS Example:** Choosing an Amazon Graviton3 instance because it offers 25% better performance for your specific code compared to a standard x86 instance.

