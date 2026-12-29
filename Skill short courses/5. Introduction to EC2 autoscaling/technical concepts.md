## **Auto Scaling Group (ASG)**

- **Definition:** A logical grouping of EC2 instances managed as a single unit.
    
- **Key Functions:**
    
    - Defines **minimum, maximum, and desired instance counts**
        
    - Automatically **launches instances** to maintain desired capacity
        
    - **Terminates instances** when demand decreases
        
- **Integration:** Works with **Launch Configurations / Launch Templates** and **Load Balancers**
    
- **Use Case Example:** Auto-scale web server fleet behind an ELB to handle spikes in traffic

---

## **Launch Configuration**

- **Definition:** Template used by Auto Scaling Groups to **launch EC2 instances**.
    
- **Key Components:**
    
    - AMI ID (operating system and pre-installed software)
        
    - Instance type (t2.micro, m5.large, etc.)
        
    - Security groups
        
    - Key pairs
        
    - User data scripts (startup tasks)
        
- **Note:** Launch Configurations are **immutable** — to make changes, you create a new launch configuration and update the ASG.
    

**Alternative:** **Launch Templates** — more flexible, support versioning and multiple instance types.



---

## **4. Scaling Policies**

- **Definition:** Rules that determine **when and how to scale your Auto Scaling Group**.
    
- **Types of Scaling Policies:**
    

### **4.1 Target Tracking Scaling**

- Adjusts capacity to maintain a **metric near a target value**
    
- Example: Maintain **average CPU utilization at 50%**
    

### **4.2 Step Scaling**

- Adjusts capacity **in steps** based on **metric thresholds**
    
- Example: Increase 1 instance if CPU > 70%, increase 2 instances if CPU > 90%
    

### **4.3 Simple Scaling**

- Triggered when a metric breaches a threshold
    
- Executes a **single scaling action**
    
- Followed by a **cooldown period** to prevent rapid scaling

---


## **Cooldown Period**

- **Definition:** Time after a scaling activity during which **further scaling is temporarily suspended**.
    
- **Purpose:**
    
    - Prevents **over-provisioning** due to metric spikes
        
    - Ensures **system stabilization** after scaling actions
        
- **Default:** 300 seconds (5 minutes), but configurable
    
- **Example:** After adding 2 instances, ASG waits for cooldown before adding more
---

## **Health Checks**

- **Definition:** Mechanism to determine whether instances in the ASG are **healthy or unhealthy**.
    
- **Types of Health Checks:**
    
    1. **EC2 Status Checks:** Detect instance-level issues (hardware/software failures)
        
    2. **Elastic Load Balancer (ELB) Health Checks:** Detect application-level issues
        
- **Actions:**
    
    - Replace unhealthy instances automatically
        
    - Maintain desired capacity and availability

---

## **Load Balancing**

- **Integration with Elastic Load Balancer (ELB):**
    
    - Auto Scaling works seamlessly with **Application Load Balancer (ALB)** or **Classic Load Balancer**
        
    - Ensures **incoming traffic is distributed** across all healthy instances
        
    - Supports **health check integration**, so traffic only goes to healthy instances
        
- **Benefits:**
    
    - Improves **fault tolerance**
        
    - Provides **horizontal scaling** without downtime
        
    - Works with multiple Availability Zones for **high availability**