In Amazon Web Services, a **TLS listener** is used in load balancers to handle **secure (encrypted) traffic using TLS/SSL**.

You’ll mainly see this with:

- Network Load Balancer (TLS listener)
    
- Also conceptually related to HTTPS listeners in Application Load Balancer
    

---

# 🔷 What is a TLS Listener?

👉 A **listener** checks for incoming traffic on a specific **port + protocol**.

A **TLS listener**:

- Listens on **port 443 (usually)**
    
- Uses **TLS (Transport Layer Security)** to encrypt traffic
    
- Requires an SSL/TLS certificate
    

---

# 🔐 TLS vs HTTPS (IMPORTANT)

- **TLS** = encryption protocol
    
- **HTTPS** = HTTP over TLS
    

👉 In AWS:

- ALB → uses **HTTPS listener**
    
- NLB → uses **TLS listener**
    

---

# 🔷 How TLS Listener Works (NLB)

### Flow:

```id="tlsflow"
Client → TLS Listener (NLB) → Target (EC2, etc.)
```

---

## 🔑 TLS Termination

At the load balancer:

- Decrypts incoming traffic
    
- Forwards it to backend
    

---

### Certificates come from:

- AWS Certificate Manager
    

---

# 🔥 Key Features of TLS Listener

## ✅ 1. High Performance

- Designed for **millions of requests/sec**
    
- Very low latency
    

---

## ✅ 2. End-to-End Encryption (Optional)

You can:

- Terminate TLS at LB OR
    
- Pass encrypted traffic to backend
    

---

## ✅ 3. Static IP Support

- NLB provides static IPs
    
- Useful for whitelisting
    

---

## ✅ 4. Layer 4 + TLS Support

- Works at transport layer (TCP + TLS)
    

---

# ⚔️ TLS Listener vs HTTPS Listener

|Feature|TLS Listener (NLB)|HTTPS Listener (ALB)|
|---|---|---|
|Layer|Layer 4|Layer 7|
|Protocol|TLS|HTTP + TLS|
|Routing|❌ No path-based|✅ Path-based|
|Performance|🔥 Very high|High|
|Use case|Low-level control|Web apps|

---

# 🧠 When to Use TLS Listener (Exam Clues)

### 🔹 Use TLS Listener when:

- “Need ultra-high performance”
    
- “Static IP required”
    
- “Low-level TCP control”
    
- “Non-HTTP protocols”
    

👉 ✅ Answer = NLB with TLS listener

---

### 🔹 Use HTTPS (ALB) when:

- “Path-based routing”
    
- “Host-based routing”
    
- “Web applications”
    

👉 ❌ Not TLS listener → use ALB

---

# ⚠️ Common Exam Traps

### ❌ Choosing ALB when static IP needed

👉 ALB doesn’t support static IP → use NLB

---

### ❌ Choosing NLB for path-based routing

👉 NLB cannot do that

---

### ❌ Confusing TLS with TCP

- TCP = no encryption
    
- TLS = encrypted
    

---

# 🔥 Real Scenario

- Financial app needs:
    
    - Static IP
        
    - High throughput
        
    - Secure traffic
        

👉 Use:

- **NLB + TLS listener**
    

---

# 🧠 One-Line Memory

👉 “TLS listener = secure, high-performance traffic handling on NLB.”

---

If you want, I can give you a **full comparison of ALB vs NLB vs CLB** with tricky exam scenarios (very high probability topic).