In Amazon DynamoDB, **Read Capacity Units (RCU)** and **Write Capacity Units (WCU)** define how much **throughput** your table can handle.

Think of it like:  
👉 “How many reads/writes per second can my table support?”

---

# 🔷 1️⃣ Read Capacity Units (RCU)

### 📖 Definition:

1 **RCU** allows:

- **1 strongly consistent read/sec** of up to **4 KB**, OR
    
- **2 eventually consistent reads/sec** of up to **4 KB**
    

---

### 🧠 Key concepts:

### 🔹 Strongly consistent read

- Always returns **latest data**
    
- Costs **more (1 RCU per read)**
    

---

### 🔹 Eventually consistent read

- May return slightly stale data
    
- Costs **half (0.5 RCU per read)**
    

---

### 🔹 If item size > 4 KB:

RCUs scale proportionally

👉 Example:

- 8 KB item → **2 RCUs per read**
    
- 12 KB item → **3 RCUs**
    

---

### 🔥 Example:

You read:

- 10 items/sec (4 KB each, strongly consistent)
    

👉 Need = **10 RCUs**

---

# 🔷 2️⃣ Write Capacity Units (WCU)

### ✍️ Definition:

1 **WCU** allows:

- **1 write/sec** of up to **1 KB**
    

---

### 🧠 Key concepts:

### 🔹 If item size > 1 KB:

WCUs scale proportionally

👉 Example:

- 2 KB item → **2 WCUs per write**
    
- 3.5 KB item → **4 WCUs** (rounded up)
    

---

### 🔥 Example:

You write:

- 5 items/sec (1 KB each)
    

👉 Need = **5 WCUs**

---

# ⚔️ RCU vs WCU (Quick Comparison)

|Feature|RCU|WCU|
|---|---|---|
|Operation|Read|Write|
|Size limit|4 KB|1 KB|
|Consistency|Strong / Eventual|N/A|
|Scaling|Per 4 KB|Per 1 KB|

---

# 🔥 Combined Example (Exam Style)

You have:

- 10 reads/sec (4 KB, strongly consistent) → **10 RCUs**
    
- 5 writes/sec (2 KB items) → **10 WCUs**
    

👉 Total:

- **RCU = 10**
    
- **WCU = 10**
    

---

# ⚠️ Common Exam Traps

### ❌ Forgetting size factor

- Always check **item size**
    

---

### ❌ Ignoring consistency type

- Eventually consistent = **half RCU**
    

---

### ❌ Not rounding up WCUs

- Always **round up writes**
    

---

# 🔷 On-Demand vs Provisioned

### 🔹 Provisioned mode:

- You set RCUs & WCUs manually
    

---

### 🔹 On-demand mode:

- AWS auto-scales capacity
    
- You don’t calculate RCU/WCU
    

👉 Exam tip:  
If question says “unpredictable traffic” → choose **on-demand**

---

# 🧠 Memory Trick

- 📖 Reads → 4 KB → RCU
    
- ✍️ Writes → 1 KB → WCU
    

---

If you want, I can give you **calculation-heavy SAA questions** (they LOVE mixing size + consistency + throughput to confuse you).