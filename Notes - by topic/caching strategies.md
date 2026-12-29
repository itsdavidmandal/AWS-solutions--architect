These are **common caching strategies** you’ll see in system design and also indirectly in Amazon Web Services architectures (especially with services like Amazon ElastiCache, Amazon CloudFront, etc.).

Let’s break each one clearly 👇

---

# 🔷 1️⃣ TTL (Time-To-Live) Caching Strategy

### 💡 What it is:

Cache data for a **fixed duration**, after which it **expires automatically**.

---

### 🧠 Flow:

```id="ttlflow"
Request → Cache hit → return data  
           OR  
Cache expired → fetch from DB → update cache
```

---

### ✅ Use cases:

- Frequently accessed data
    
- Data that doesn’t change often
    
- APIs with predictable freshness
    

---

### 🔥 Example:

- Cache user profile for **5 minutes**
    
- After 5 mins → refresh from DB
    

---

### ⚠️ Pros:

- Simple
    
- Automatic invalidation
    

### ❌ Cons:

- Data can be **stale before TTL expires**
    

---

# 🔷 2️⃣ Lazy Loading (Cache-Aside Strategy)

### 💡 What it is:

Data is **loaded into cache only when requested**

---

### 🧠 Flow:

```id="lazyflow"
Request → Cache miss → fetch from DB → store in cache → return  
Request → Cache hit → return
```

---

### ✅ Use cases:

- Large datasets
    
- Data not always needed
    
- Cost optimization
    

---

### 🔥 Example:

- First time user requests profile → DB hit
    
- Next time → cache hit
    

---

### ⚠️ Pros:

- Efficient (only cache what is needed)
    
- Saves memory
    

### ❌ Cons:

- First request is slow (cache miss)
    

---

# 🔷 3️⃣ Write-Through Caching

### 💡 What it is:

Every write goes to **cache AND database at the same time**

---

### 🧠 Flow:

```id="writeflow"
Write → Cache + DB  
Read → Cache
```

---

### ✅ Use cases:

- Strong consistency required
    
- Frequently read data after write
    

---

### 🔥 Example:

- Update user profile → update DB + cache instantly
    

---

### ⚠️ Pros:

- Cache always up-to-date
    
- No stale reads
    

### ❌ Cons:

- Higher write latency
    
- Writes even if data is never read
    

---

# 🔷 4️⃣ AppConfig Caching Strategy

This relates to AWS AppConfig

---

### 💡 What it is:

- Cache **application configuration locally**
    
- Periodically fetch updates from AppConfig
    

---

### 🧠 Flow:

```id="appconfigflow"
App → local cache → periodic refresh from AppConfig
```

---

### ✅ Use cases:

- Feature flags
    
- Dynamic configuration
    
- Avoid repeated API calls
    

---

### 🔥 Example:

- Feature toggle cached locally
    
- Refresh every 30 seconds
    

---

### ⚠️ Pros:

- Low latency
    
- Reduced API calls
    

### ❌ Cons:

- Slight delay in config updates
    

---

# ⚔️ Comparison (VERY IMPORTANT)

|Strategy|When data is loaded|Consistency|Performance|
|---|---|---|---|
|TTL|Pre-cached, expires later|Medium|Fast|
|Lazy Loading|On demand|Medium|First slow|
|Write-Through|On write|High|Writes slower|
|AppConfig Cache|Periodic refresh|Medium|Fast|

---

# 🧠 When to Use What (Exam Style)

### 🔹 If question says:

- “cache expires after time”  
    👉 ✅ TTL
    

---

### 🔹 If question says:

- “load data only when needed”  
    👉 ✅ Lazy Loading
    

---

### 🔹 If question says:

- “cache must always be up-to-date”  
    👉 ✅ Write-Through
    

---

### 🔹 If question says:

- “config / feature flags / dynamic settings”  
    👉 ✅ AppConfig caching
    

---

# ⚠️ Common Confusion

### ❌ Lazy vs TTL

- Lazy = _when accessed_
    
- TTL = _time-based expiration_
    

---

### ❌ Write-through vs Write-back (not asked but important)

- Write-through → sync
    
- Write-back → async (faster but risky)
    

---

# 🧠 Final Mental Model

- TTL → “refresh after time”
    
- Lazy → “fetch when needed”
    
- Write-through → “update everything immediately”
    
- AppConfig → “cache configs locally, refresh periodically”
    

---

If you want, I can give you a **real system design question** (like designing Instagram feed or caching layer using these strategies) — very useful for both interviews and AWS scenarios.