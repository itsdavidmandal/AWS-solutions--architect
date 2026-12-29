Manually managing a large Amazon EC2 environment is time-consuming. As your Amazon Web Services (AWS) environment scales, administrative tasks, such as provisioning, managing, and monitoring your instances, introduce new challenges to existing resources. 

This course explores automation tools and techniques for your Amazon EC2 workloads. The course covers a variety of AWS provided tools to assist you in your automation goals and standardize your deployments. It also covers how to monitor and observe your infrastructure to ensure your automation compliance.

By the end of this course, you should be able to do the following:

- Describe the concepts and benefits of automating your Amazon EC2 infrastructure.
- Build, manage, and deploy Amazon Machine Images (AMIs).
- Automate and launch EC2 instances at scale.
- Implement mechanisms to automate inventory, patching, and auditing.
- Manage and secure instance configuration data.

# Course scenario : 

One year ago, Sofía's team custom built an Amazon EC2 environment in preparation to migrate their on-premises data center into the AWS Cloud.

The initial migration finished without any issues. However, after a few months, the team encountered an issue that unexpectedly increased the costs of their production manufacturing workloads.

This issue, caused by increased demand and usage, forced the team to reevaluate the size and types of their production EC2 instances. During troubleshooting, the team discovered many deviations in their provisioned instances. More than 25 percent of the instances deviated from their approved golden image in very small, potentially accidental, ways. This can impact them legally because some of their workloads have compliance and regulatory requirements. A 25 percent deviation from their standard indicates the addition of potentially unapproved, untested software or configurations. As an action item, Sofía and the team started researching observability solutions to detect deviations and discrepancies in deployed instances.

The observability solution they implemented works fine for this one workload. However, the team spends most of their time performing manual tasks for the remaining AWS environment. Manual administration means that they have no time to innovate. Because of the size of their environment, maintenance consumes most of the staff's time and often leads to overtime.

The company recently initiated a hiring freeze, so the team cannot add additional employees to help administer the environment. Sofía and her team must find ways to optimize and automate the manual tasks to meet their innovation and business goals.

Sofía created an action plan to address the tasks that require the most time. She uses the action plan to identify the areas where her team needs training. They include the following:

- Standardize all provisioned EC2 instances based on company policy.
- Automatically scale infrastructure based on use.
- Prohibit deployments of nonstandard and unapproved resources.
- Automate patching and inventory.
- Create an observability and monitoring plan for security and compliance initiatives.