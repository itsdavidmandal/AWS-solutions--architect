|Feature|Multi-AZ|Read Replica|
|---|---|---|
|Purpose|High Availability|Read Scaling|
|Replication|Synchronous|Asynchronous|
|Failover|Automatic|Manual|
|Read Usage|❌ No|✅ Yes|
|Data Consistency|Strong (no lag)|Eventual (lag possible)|
|Number of Copies|1 standby|Multiple replicas|

Here’s a clean, no-BS breakdown of **Multi-AZ vs Read Replica** (this comes up a lot in AWS exams and real systems 👇):

---

# 🔁 Multi-AZ (High Availability)

Think: **backup + failover**

### What it does:

- Creates a **synchronous standby replica** in another Availability Zone
    
- Keeps data **exactly in sync** with the primary DB
    
- If primary fails → **automatic failover** happens
    

### Key points:

- ✅ **Disaster recovery / high availability**
    
- ✅ **Automatic failover**
    
- ❌ **No performance improvement for reads**
    
- ❌ You **cannot read** from standby
    

### Example:

You’re running a production app. If your DB crashes, AWS switches to the standby instantly → minimal downtime.

---

# 📖 Read Replica (Scaling Reads)

Think: **performance + scaling**

### What it does:

- Creates **asynchronous copies** of your DB
    
- Used to **offload read traffic**
    
- You can have **multiple replicas**
    

### Key points:

- ✅ **Improves read performance**
    
- ✅ Used for **analytics, reporting, heavy queries**
    
- ❌ **No automatic failover** (by default)
    
- ❌ Data can be slightly **out of sync (lag)**
    

### Example:

Your app has lots of users reading data → send reads to replicas, writes to primary.

---

# ⚔️ Direct Comparison

|Feature|Multi-AZ|Read Replica|
|---|---|---|
|Purpose|High Availability|Read Scaling|
|Replication|Synchronous|Asynchronous|
|Failover|Automatic|Manual|
|Read Usage|❌ No|✅ Yes|
|Data Consistency|Strong (no lag)|Eventual (lag possible)|
|Number of Copies|1 standby|Multiple replicas|

---

# 🧠 Easy Way to Remember

- **Multi-AZ = Safety**
    
- **Read Replica = Speed**
    

---

# 🔥 Real-world combo (important for AWS SAA-C03)

You often use **both together**:

- Multi-AZ → for **failover**
    
- Read Replicas → for **handling traffic**
    

---

If you want, I can give you **actual AWS exam trick questions** on this—this topic is heavily tested and easy to mess up.