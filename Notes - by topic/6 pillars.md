Here’s a **detailed, practical “action list”** for each of the **6 pillars** of the AWS Well-Architected Framework (WA-F). Use this like a checklist when designing or reviewing an architecture.

---

## 1) Operational Excellence

Actions that help you **run**, **monitor**, and **improve** systems continuously.

- **Define operational ownership**
    
    - Assign service owners, on-call rotations, escalation paths.
        
    - Maintain a clear RACI for infra/app/security changes.
        
- **Use Infrastructure as Code (IaC) everywhere**
    
    - Terraform/CloudFormation/CDK for repeatability.
        
    - Standardize modules/templates and enforce review.
        
- **Set up CI/CD with safe deployments**
    
    - Automated builds/tests, linting, security checks.
        
    - Use blue/green or canary deployments for risky changes.
        
    - Add automated rollbacks on alarms.
        
- **Centralize logs, metrics, and traces**
    
    - CloudWatch Logs + metrics + alarms.
        
    - Distributed tracing (X-Ray / OpenTelemetry).
        
    - Standardize log format (JSON), correlation IDs.
        
- **Runbooks + playbooks**
    
    - Step-by-step guides for common incidents.
        
    - “Day-2 operations” docs for new engineers.
        
- **Incident management**
    
    - Severity levels, incident commander role, comms template.
        
    - Post-incident reviews (no blame) with tracked actions.
        
- **Change management**
    
    - Use change approvals for high-risk changes.
        
    - Maintenance windows, feature flags, progressive exposure.
        
- **Continuous improvement**
    
    - Regular game days (inject failures).
        
    - Monthly ops review: alarms quality, noisy alerts, MTTR trends.
        

---

## 2) Security

Actions to protect **data, systems, and assets** and prove control.

- **Strong identity foundation**
    
    - Use IAM Identity Center (SSO) for human access.
        
    - Enforce MFA everywhere.
        
    - Use roles, not long-term keys; minimize access keys.
        
- **Least privilege by default**
    
    - Start with deny-by-default, then add only required actions.
        
    - Use permission boundaries for dev self-service.
        
    - Use SCPs in AWS Organizations for guardrails.
        
- **Network security**
    
    - Private subnets for backend/data tiers.
        
    - Security groups as primary control; NACLs when needed.
        
    - Restrict inbound, restrict egress (where feasible).
        
- **Data protection**
    
    - Encrypt at rest (KMS) for S3/EBS/RDS/DynamoDB, etc.
        
    - Encrypt in transit (TLS); enforce HTTPS-only.
        
    - Rotate keys/secrets; use Secrets Manager/Parameter Store.
        
- **Secure logging and detection**
    
    - Enable CloudTrail (org-wide) + log file integrity.
        
    - Enable GuardDuty, Security Hub, Detective (as needed).
        
    - Centralize logs to a dedicated logging account.
        
- **Vulnerability management**
    
    - Patch strategy (SSM Patch Manager).
        
    - ECR image scanning; dependency scanning in CI.
        
    - Regular AMI refresh and hardened baselines.
        
- **Threat modeling & secure SDLC**
    
    - Threat model critical flows (auth, payments, admin paths).
        
    - Code reviews + SAST/DAST + IaC scanning.
        
- **Incident response readiness**
    
    - Pre-create IR roles, break-glass accounts.
        
    - Forensic logging retention, snapshots, isolation playbooks.
        

---

## 3) Reliability

Actions to ensure the system **works correctly**, recovers, and scales.

- **Set reliability targets**
    
    - Define SLOs/SLIs (availability, latency, error rate).
        
    - Decide RTO/RPO for each workload.
        
- **Design for failure**
    
    - Use Multi-AZ for databases and stateful layers.
        
    - Use retries with exponential backoff + jitter.
        
    - Timeouts, circuit breakers, bulkheads.
        
- **Build resilient foundations**
    
    - Use managed services where possible (RDS, DynamoDB, SQS).
        
    - Avoid single points of failure (NAT, bastions, EC2 pets).
        
- **Automate recovery**
    
    - Auto Scaling, health checks, self-healing.
        
    - Automated failover (Route 53, RDS Multi-AZ).
        
- **Data backup & restore tested**
    
    - Versioning + lifecycle policies (S3).
        
    - Automated backups for RDS/EFS/EBS; cross-region if needed.
        
    - Regular restore drills (don’t just “enable backups”).
        
- **Capacity management**
    
    - Load test regularly; plan for spikes.
        
    - Use scaling policies and service quotas monitoring.
        
- **Change safety**
    
    - Progressive rollouts and rollback mechanisms.
        
    - Dependency mapping to understand blast radius.
        
- **Multi-region strategy when required**
    
    - Active-active / active-passive patterns.
        
    - Replication for data stores (where applicable).
        

---

## 4) Performance Efficiency

Actions to use resources **efficiently** while meeting performance goals.

- **Right service and right architecture**
    
    - Use serverless where it fits (Lambda, API Gateway, Step Functions).
        
    - Use containers (ECS/EKS) when you need control/portability.
        
    - Use EC2 only when necessary.
        
- **Measure first, optimize second**
    
    - Baseline latency/throughput; profile bottlenecks.
        
    - Use tracing to find slow dependencies.
        
- **Right-size compute**
    
    - Choose correct instance families (compute/memory/network optimized).
        
    - Use Graviton where compatible.
        
    - Use autoscaling; remove over-provisioning.
        
- **Caching strategy**
    
    - CloudFront for static/content caching.
        
    - ElastiCache/Redis for hot reads/sessions/rate limiting.
        
    - Application-level caching with TTL and invalidation plan.
        
- **Database performance**
    
    - Indexing and query tuning.
        
    - Read replicas, partitioning/sharding when needed.
        
    - Consider DynamoDB for high-scale key-value patterns.
        
- **Asynchronous decoupling**
    
    - SQS/SNS/EventBridge to smooth traffic and reduce coupling.
        
    - Use batching where possible.
        
- **Use the right storage**
    
    - S3 for object storage; EFS for shared POSIX; EBS for block.
        
    - Lifecycle policies and intelligent tiering.
        
- **Continuous performance testing**
    
    - Load tests in CI for critical services.
        
    - Regression alerts for p95/p99 latency.
        

---

## 5) Cost Optimization

Actions to **control spend** without sacrificing required outcomes.

- **Cost visibility**
    
    - Enable Cost Explorer + Budgets + alerts.
        
    - Tagging strategy (owner, env, app, cost-center).
        
    - Use CUR (Cost & Usage Report) for deep analysis.
        
- **Right-sizing**
    
    - Regular review: EC2, RDS, NAT Gateways, EBS, EIP.
        
    - Remove idle resources (old snapshots, unattached volumes).
        
- **Use pricing models**
    
    - Savings Plans / Reserved Instances for steady workloads.
        
    - Spot for flexible workloads (batch, CI runners, stateless).
        
- **Storage cost controls**
    
    - S3 lifecycle policies, compression, object tiering.
        
    - Log retention policies (keep what you need).
        
- **Architect for cost**
    
    - Serverless for spiky workloads.
        
    - Event-driven patterns to avoid always-on compute.
        
- **Control data transfer costs**
    
    - Use CloudFront; keep traffic inside same AZ/VPC when feasible.
        
    - Avoid cross-region chatter unless justified.
        
- **Governance**
    
    - Cost anomaly detection.
        
    - Quotas/guardrails to prevent surprise spend.
        
- **Unit economics**
    
    - Track cost per request/user/tenant.
        
    - Tie cost to business KPIs.
        

---

## 6) Sustainability

Actions to reduce **environmental impact** while still meeting requirements.

- **Measure & report**
    
    - Use the Customer Carbon Footprint Tool (if available in your org).
        
    - Track resource utilization trends over time.
        
- **Maximize utilization**
    
    - Autoscaling (scale to zero where possible).
        
    - Consolidate workloads; remove idle environments.
        
- **Choose efficient services**
    
    - Prefer managed services and serverless for better shared efficiency.
        
    - Use Graviton for better performance per watt (when compatible).
        
- **Data lifecycle management**
    
    - Reduce stored data: retention, archival, deletion.
        
    - Choose lower-energy storage tiers when access is rare.
        
- **Reduce data movement**
    
    - Cache at the edge (CloudFront).
        
    - Keep services close (same region/AZ when appropriate).
        
- **Efficient software**
    
    - Optimize queries and payload sizes.
        
    - Batch events/messages.
        
- **Environment strategy**
    
    - Turn off non-prod outside working hours.
        
    - Smaller dev/test footprints; ephemeral preview environments.
        

---

If you want, tell me your **current target architecture** (e.g., “3-tier web app with ALB + ECS + RDS” or “serverless API + DynamoDB”), and I’ll turn this into a **pillar-by-pillar review checklist** tailored to that setup.