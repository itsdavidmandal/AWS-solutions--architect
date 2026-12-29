## **1. Best Practice: "The Gold Standard"**

Following the AWS Well-Architected Framework to ensure reliability and automation.

- **Decouple Everything:** Use Amazon SQS to ensure that if one part of your app fails, the whole system doesn't crash.
- **Infrastructure as Code (IaC):** Use AWS CloudFormation or CDKs. Never click around the console to build production environments.
- **Principle of Least Privilege:** Grant only the minimum permissions needed using AWS IAM.

## **2. Anti-Pattern: "The Shortcut that Hurts Later"**

An anti-pattern is a solution that seems like a good idea at first but creates long-term technical debt.

- **The "Monolith" Migration:** Moving a giant, single-server app to a giant EC2 instance (Lift-and-Shift) without using cloud-native features like Auto Scaling. You pay cloud prices but get none of the cloud benefits.
- **Hardcoding Secrets:** Putting database passwords or API keys directly into your code instead of using AWS Secrets Manager.
- **Over-Provisioning:** Buying a massive `m5.4xlarge` instance "just in case" instead of using AWS Compute Optimizer to right-size.

## **3. Worst Practice: "The Disaster Recipe"**

These are critical mistakes that lead to security breaches, massive bills, or data loss.

- **Using the Root Account:** Performing daily tasks using the **Root User** instead of an IAM user. If that's hacked, your entire business is gone.
- **Public S3 Buckets:** Leaving sensitive data in an Amazon S3 bucket with public "Read" access.
- **No Backups/Single AZ:** Running a production database in a single **Availability Zone** with no RDS Snapshots. If that data center has a hiccup, your business stops.
