
**1. Cost vs. Availability (The "Insurance" Tradeoff)**

To make an app highly available, you must deploy it across multiple **Availability Zones (AZs)** or **Regions**.

- **The Tradeoff:** Redundancy is expensive. Running two EC2 instances in two AZs doubles your compute cost and adds "Data Transfer Out" fees for syncing data between them.
- **The Decision:**
    - **Max Availability:** Use Multi-AZ for Amazon RDS (High cost, zero downtime).
    - **Max Savings:** Use a single AZ with frequent Amazon EBS Snapshots (Low cost, minutes/hours of downtime during recovery).

**2. Latency vs. Consistency (The "CAP Theorem" Tradeoff)**

When data is spread across the globe, how fast do you need the "truth" to update everywhere?

- **The Tradeoff:** Forcing every user to see the exact same data at the exact same microsecond (Strong Consistency) creates lag because the system must wait for all databases to sync.
- **The Decision:**
    - **Consistency (Strong):** Use Amazon DynamoDB Strong Consistent Reads for banking or inventory. (Higher latency, higher cost).
    - **Latency (Eventual):** Use [Amazon CloudFront](https://aws.amazon.com/cloudfront/) or DynamoDB Eventual Consistency for social media "likes." (Blazing fast, but users might see slightly outdated data for a second).

**3. Performance vs. Operational Effort (The "Serverless" Tradeoff)**

Do you want to "tweak the engine" or just "drive the car"?

- **The Tradeoff:** **EC2** gives you total control to tune performance for specific workloads, but you have to manage patches and scaling. **AWS Lambda** handles everything for you but limits your execution time and memory.
- **The Decision:**
    - **Control (EC2/EKS):** Better for complex, long-running high-performance computing (HPC).
    - **Agility (Lambda/Fargate):** Better for scaling instantly from zero to thousands of requests without managing servers (Higher cost per unit of compute, but lower "human labor" cost).

**4. Security vs. Complexity (The "Friction" Tradeoff)**

The most secure system is one that no one can access—but that's useless.

- **The Tradeoff:** Implementing "Zero Trust" with AWS PrivateLink, fine-grained IAM Policies, and VPC Endpoints makes your architecture very secure but much harder to debug and manage.
- **The Decision:**
    - **High Security:** Use VPC Private Subnets with no IGW (Internet Gateway).
    - **Ease of Use:** Use Public Subnets with Security Groups.