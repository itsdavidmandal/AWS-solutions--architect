https://docs.google.com/forms/d/e/1FAIpQLSd8cxSLvQqEndnff6zRbn3c3Rol84ET_Z5dLOdzx50AKxa6ag/viewscore?viewscore=AE0zAgA-GkVljQDP97srXNjcnlrtHHFKHpjOi6lh6QEEw0XuqxeJ5BBlp-kD2Y3JS8ANFbg

---

![](attachments/Pasted%20image%2020260319234823.png)


![](attachments/Pasted%20image%2020260319235042.png)

### 1. **NS & SOA records issue**

> ❌ Wrong

- In a **private hosted zone**, you **don’t manage NS/SOA like public DNS**
    
- AWS handles these automatically
    
- These records are **not even used the same way internally**
    

👉 Exam trap: Anything about manually fixing NS/SOA → usually wrong for private zones

---

### 2. **Remove overlapping namespaces**

> ❌ Misleading

- Overlapping namespaces **can cause issues**, but:
    
    - This is **not the primary reason DNS completely fails**
        
    - AWS has defined resolution rules (private takes precedence inside VPC)
        

👉 This is a **secondary edge case**, not the root cause here

---

### 3. **Resolver rule conflict**

> ❌ Also not the best answer

- Yes, conflicts with Resolver rules **can break DNS**
    
- But:
    
    - The question says **“DNS queries remain unresolved” right after setup**
        
    - No mention of hybrid DNS or custom resolver rules
        

👉 This is an **advanced scenario**, not the default issue

---

## ✅ Why the correct answer is right

### 👉 You must enable these two VPC settings:

- **DNS resolution (enableDnsSupport = true)**
    
- **DNS hostnames (enableDnsHostnames = true)**
    

Without these:

- The VPC **cannot resolve DNS at all**
    
- So your private hosted zone becomes useless


[Private hosted zones](../../Notes%20-%20by%20topic/Private%20hosted%20zones.md)


![](attachments/Pasted%20image%2020260319235444.png)


![](attachments/Pasted%20image%2020260319235454.png)

![](attachments/Pasted%20image%2020260319235515.png)

![](attachments/Pasted%20image%2020260319235550.png)

![](attachments/Pasted%20image%2020260319235813.png)

![](attachments/Pasted%20image%2020260319235854.png)

![](attachments/Pasted%20image%2020260320000050.png)


![](attachments/Pasted%20image%2020260320000116.png)

![](attachments/Pasted%20image%2020260320000127.png)

![](attachments/Pasted%20image%2020260320000202.png)

![](attachments/Pasted%20image%2020260320000227.png)

![](attachments/Pasted%20image%2020260320004118.png)

![](attachments/Pasted%20image%2020260320004131.png)

[Launch config and template](../../Notes%20-%20by%20topic/Launch%20config%20and%20template.md)

![](attachments/Pasted%20image%2020260320004254.png)

![](attachments/Pasted%20image%2020260320004555.png)

![](attachments/Pasted%20image%2020260320004615.png)

|Performance Mode|Best For|Notes|
|---|---|---|
|General Purpose|Low latency apps|Web servers, CMS|
|Max I/O|Big data, analytics|High parallelism, scalable throughput|
|Bursting Throughput|Default small-medium workloads|Throughput scales with size|
|Provisioned Throughput|Extra throughput for small EFS|Paid separately|

![](attachments/Pasted%20image%2020260320004828.png)

![](attachments/Pasted%20image%2020260320004846.png)

![](attachments/Pasted%20image%2020260320004954.png)

![](attachments/Pasted%20image%2020260320005125.png)


![](attachments/Pasted%20image%2020260320005159.png)


![](attachments/Pasted%20image%2020260320005239.png)


![](attachments/Pasted%20image%2020260320005251.png)

![](attachments/Pasted%20image%2020260320005305.png)

![](attachments/Pasted%20image%2020260320005338.png)

![](attachments/Pasted%20image%2020260320005451.png)


![](attachments/Pasted%20image%2020260320005502.png)

![](attachments/Pasted%20image%2020260320005700.png)

![](attachments/Pasted%20image%2020260320005710.png)

![](attachments/Pasted%20image%2020260320005721.png)

|Component|Role|
|---|---|
|**AWS DataSync**|Automates data transfer NFS → EFS|
|**Direct Connect (private VIF)**|Secure, private, high-speed connectivity|
|**EFS mount targets / VPC peering**|Allows EC2 to access EFS inside VPC|
|**Scheduled task**|Automates transfer, minimal operational effort|

![](attachments/Pasted%20image%2020260320005803.png)

![](attachments/Pasted%20image%2020260320005909.png)

![](attachments/Pasted%20image%2020260320005923.png)


![](attachments/Pasted%20image%2020260320005934.png)


|Feature|Key Idea|
|---|---|
|IAM Permission Boundary|**Max permissions a user can have**. Even if a policy allows more, boundary restricts it|
|IAM Policy|Grants permissions, but doesn’t **cap privileges** on its own|
|SCP|Organizational-level restriction, not per-user|
|Group boundary|Can’t replace **per-user boundary** for security enforcement|


![](attachments/Pasted%20image%2020260320010015.png)

![](attachments/Pasted%20image%2020260320010220.png)

![](attachments/Pasted%20image%2020260320010229.png)

![](attachments/Pasted%20image%2020260320010238.png)

![](attachments/Pasted%20image%2020260320010257.png)

![](attachments/Pasted%20image%2020260320010316.png)

![](attachments/Pasted%20image%2020260320010338.png)

![](attachments/Pasted%20image%2020260320010539.png)

![](attachments/Pasted%20image%2020260320010548.png)

![](attachments/Pasted%20image%2020260320010620.png)

![](attachments/Pasted%20image%2020260320010718.png)

![](attachments/Pasted%20image%2020260320010729.png)

![](attachments/Pasted%20image%2020260320010756.png)

![](attachments/Pasted%20image%2020260320010828.png)

[Lambda execution role](../../Notes%20-%20by%20topic/Lambda%20execution%20role.md)

![](attachments/Pasted%20image%2020260320011049.png)

![](attachments/Pasted%20image%2020260320011112.png)

![](attachments/Pasted%20image%2020260320011144.png)

![](attachments/Pasted%20image%2020260320011224.png)

![](attachments/Pasted%20image%2020260320011259.png)

![](attachments/Pasted%20image%2020260320011344.png)

![](attachments/Pasted%20image%2020260320011416.png)

![](attachments/Pasted%20image%2020260320011501.png)

![](attachments/Pasted%20image%2020260320011518.png)

![](attachments/Pasted%20image%2020260320011540.png)



![](attachments/Pasted%20image%2020260320011621.png)


![](attachments/Pasted%20image%2020260320011705.png)

![](attachments/Pasted%20image%2020260320011715.png)

![](attachments/Pasted%20image%2020260320011811.png)

![](attachments/Pasted%20image%2020260320011844.png)

![](attachments/Pasted%20image%2020260320011905.png)

![](attachments/Pasted%20image%2020260320012220.png)

![](attachments/Pasted%20image%2020260320012227.png)

![](attachments/Pasted%20image%2020260320012237.png)


![](attachments/Pasted%20image%2020260320012332.png)


![](attachments/Pasted%20image%2020260320012427.png)

![](attachments/Pasted%20image%2020260320012439.png)

![](attachments/Pasted%20image%2020260320012505.png)

![](attachments/Pasted%20image%2020260320012640.png)

![](attachments/Pasted%20image%2020260320012737.png)


![](attachments/Pasted%20image%2020260320012947.png)

![](attachments/Pasted%20image%2020260320012958.png)

![](attachments/Pasted%20image%2020260320013019.png)

![](attachments/Pasted%20image%2020260320013043.png)

![](attachments/Pasted%20image%2020260320013208.png)


![](attachments/Pasted%20image%2020260320013224.png)

![](attachments/Pasted%20image%2020260320013242.png)

![](attachments/Pasted%20image%2020260320013257.png)

![](attachments/Pasted%20image%2020260320013317.png)

![](attachments/Pasted%20image%2020260320013342.png)

![](attachments/Pasted%20image%2020260320013352.png)



![](attachments/Pasted%20image%2020260320013417.png)


![](attachments/Pasted%20image%2020260320013501.png)


![](attachments/Pasted%20image%2020260320013609.png)

![](attachments/Pasted%20image%2020260320013723.png)![](attachments/Pasted%20image%2020260320013749.png)

![](attachments/Pasted%20image%2020260320013833.png)


![](attachments/Pasted%20image%2020260320013842.png)

![](attachments/Pasted%20image%2020260320013936.png)

![](attachments/Pasted%20image%2020260320014047.png)

![](attachments/Pasted%20image%2020260320014055.png)![](attachments/Pasted%20image%2020260320014122.png)

![](attachments/Pasted%20image%2020260320014142.png)

![](attachments/Pasted%20image%2020260320014213.png)

![](attachments/Pasted%20image%2020260320014324.png)


![](attachments/Pasted%20image%2020260320014334.png)

![](attachments/Pasted%20image%2020260321151805.png)

![](attachments/Pasted%20image%2020260321151840.png)

![](attachments/Pasted%20image%2020260321151909.png)

![](attachments/Pasted%20image%2020260321152016.png)

![](attachments/Pasted%20image%2020260321152027.png)


![](attachments/Pasted%20image%2020260321152058.png)


![](attachments/Pasted%20image%2020260321152323.png)

![](attachments/Pasted%20image%2020260321152345.png)

![](attachments/Pasted%20image%2020260321152453.png)


![](attachments/Pasted%20image%2020260321152516.png)

![](attachments/Pasted%20image%2020260321152542.png)



![](attachments/Pasted%20image%2020260321152658.png)

![](attachments/Pasted%20image%2020260321152711.png)

![](attachments/Pasted%20image%2020260321152644.png)

![](attachments/Pasted%20image%2020260321152730.png)


![](attachments/Pasted%20image%2020260321152804.png)

![](attachments/Pasted%20image%2020260321152850.png)


![](attachments/Pasted%20image%2020260321152902.png)

![](attachments/Pasted%20image%2020260321152930.png)

![](attachments/Pasted%20image%2020260321152957.png)


|Component|Role|
|---|---|
|EventBridge Scheduler|Cron replacement|
|ECS Fargate|Serverless container execution|
|Lambda|Limited to 15 min (not suitable here)|
|AWS Batch|Not serverless (uses EC2)|

![](attachments/Pasted%20image%2020260321153023.png)

![](attachments/Pasted%20image%2020260321153419.png)


![](attachments/Pasted%20image%2020260321153450.png)


![](attachments/Pasted%20image%2020260321153519.png)

![](attachments/Pasted%20image%2020260321153534.png)

![](attachments/Pasted%20image%2020260321153655.png)


![](attachments/Pasted%20image%2020260321153811.png)

![](attachments/Pasted%20image%2020260321153819.png)


![](attachments/Pasted%20image%2020260321153835.png)


![](attachments/Pasted%20image%2020260321153900.png)


![](attachments/Pasted%20image%2020260321153919.png)


![](attachments/Pasted%20image%2020260321153935.png)


![](attachments/Pasted%20image%2020260321154000.png)


![](attachments/Pasted%20image%2020260321154011.png)![](attachments/Pasted%20image%2020260321155656.png)


![](attachments/Pasted%20image%2020260321155715.png)


![](attachments/Pasted%20image%2020260321155740.png)


![](attachments/Pasted%20image%2020260321155824.png)

![](attachments/Pasted%20image%2020260321155839.png)


![](attachments/Pasted%20image%2020260321155901.png)


![](attachments/Pasted%20image%2020260321155942.png)




