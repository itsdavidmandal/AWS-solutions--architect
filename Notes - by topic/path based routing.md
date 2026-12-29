## 🛣️ Path-Based Routing in AWS

**Path-based routing** is a feature of **Elastic Load Balancing**, specifically the **Application Load Balancer (ALB)**, that routes incoming requests to different targets based on the **URL path**.

👉 In simple terms:

> The URL path determines where the request goes.

---

# 🧠 Example

URL requests:

- `https://example.com/api/users` → goes to **User service**
    
- `https://example.com/api/orders` → goes to **Order service**
    
- `https://example.com/images/logo.png` → goes to **Static content service**
    

---

# ⚙️ How It Works

1. Client sends a request to ALB
    
2. ALB inspects the **path in the URL**
    
3. Matches it against listener rules
    
4. Forwards request to the appropriate **target group**
    

---

# 🧩 Components Involved

- **Listener** → Receives incoming requests (e.g., HTTP/HTTPS)
    
- **Rules** → Define conditions (path-based rules)
    
- **Target Groups** → Backend services (EC2, Lambda, containers)
    

---

# 📦 Path-Based Routing Rules

Examples of rules:

- `/api/*` → Target Group A
    
- `/images/*` → Target Group B
    
- `/admin/*` → Target Group C
    

👉 ALB evaluates rules in priority order.

---

# ⚖️ Path-Based vs Other Routing Types

|Routing Type|Based On|Example|
|---|---|---|
|Path-based|URL path|`/api/users`|
|Host-based|Domain name|`api.example.com`|
|Query-based|Query parameters|`?type=admin` (not natively ALB, requires app logic)|

---

# 🧪 Real Use Case

👉 Microservices architecture:

- `/api/users` → User microservice
    
- `/api/payments` → Payment microservice
    
- `/api/products` → Product microservice
    

All behind a single ALB → clean routing without multiple load balancers.

---

# 🎯 Why Use Path-Based Routing?

- Consolidate multiple services under one ALB
    
- Simplify routing logic
    
- Reduce infrastructure cost
    
- Enable microservices architecture
    
- Improve scalability and maintainability
    

---

# 🔥 Exam Keywords

Look for:

- “route traffic based on URL path”
    
- “single load balancer for multiple services”
    
- “/api, /images, /admin routing”
    
- “microservices behind ALB”
    

👉 These almost always point to **Application Load Balancer path-based routing**.

---

# 🔥 One-Line Summary

> Path-based routing directs incoming requests to different backend services based on the URL path using rules defined in an Application Load Balancer.

---

If you want, I can also explain:  
✅ Path-based vs host-based routing with diagrams  
✅ How ALB rules evaluation priority works  
✅ Tricky SAA questions involving routing decisions