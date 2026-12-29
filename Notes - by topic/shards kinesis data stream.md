## 🔥 Shards in **Amazon Kinesis Data Streams**

A **shard** is the **basic throughput unit** of a Kinesis data stream.

👉 Think of a shard as:

> A small, ordered “lane” that handles a portion of your streaming data.

---

# 🧠 Simple Analogy

- A **Kinesis stream** = highway
    
- A **shard** = a lane on that highway
    
- More shards = more lanes = more traffic handled
    

---

# ⚙️ What a Shard Provides

Each shard has **fixed capacity limits**:

### 📥 Ingestion (Write)

- Up to **1 MB/sec** OR
    
- **1000 records/sec**
    

### 📤 Retrieval (Read)

- Up to **2 MB/sec** per shard (shared across consumers)
    

---

# 🧩 How Data is Distributed Across Shards

Each record in Kinesis has a:

👉 **Partition Key**

AWS uses this to decide which shard receives the data.

- Same partition key → same shard
    
- Different keys → may go to different shards
    

This ensures:

> **Ordering is preserved within a partition key**

---

# 🔁 Ordering Guarantee

- Ordering is guaranteed **only within a shard**
    
- Not guaranteed across multiple shards
    

👉 So if ordering matters:

- Use the same partition key
    
- But that may limit parallelism
    

---

# 📊 Scaling Shards

You can:

### ➕ Increase shards (Shard Splitting)

- To handle more throughput
    

### ➖ Decrease shards (Shard Merging)

- To reduce cost
    

👉 This is called **resharding**

---

# ⚖️ Why Shards Matter

Shards determine:

- Throughput capacity
    
- Parallel processing ability
    
- Cost (you pay per shard-hour)
    

---

# 🧪 Example

Let’s say:

- You have a streaming app logging user clicks
    

### Case 1:

- 1 shard → limited throughput
    
- May become a bottleneck
    

### Case 2:

- 10 shards → higher throughput
    
- Data distributed across shards using partition keys like:
    
    - user_id
        
    - session_id
        

---

# 🧠 Important Exam Points (SAA-C03)

👉 Remember:

- Shard = unit of capacity
    
- Partition key → determines shard assignment
    
- Ordering → only within a shard
    
- Scaling → shard splitting/merging
    
- Parallelism → more shards = more consumers can read efficiently
    

---

# ⚡ Common Trick Question

❓ “How does Kinesis maintain ordering?”

✅ Answer:

- Ordering is maintained **within a shard using partition key**
    

---

# 🎯 One-Line Summary

> A shard in Kinesis Data Streams is a unit of capacity that defines throughput limits and ensures ordered processing of records within a partition key.

---

If you want, I can explain:  
✅ How **partition keys are hashed to shards**  
✅ How **consumers read from shards (enhanced fan-out vs standard)**  
✅ Real exam scenarios involving shard limits and scaling decisions