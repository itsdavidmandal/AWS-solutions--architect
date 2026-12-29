## 🔐 Signed URLs vs Signed Cookies in AWS (CloudFront)

Both are features of **Amazon CloudFront** used to **restrict access to content** so only authorized users (like subscribers) can view it.

---

# 🔹 1. Signed URLs

### 💡 What it is:

A **signed URL** is a special link with:

- Expiration time ⏳
    
- Signature (security token) 🔑
    

---

### 🧠 How it works:

- You generate a URL like:
    
    ```
    https://cdn.example.com/video.mp4?Expires=...&Signature=...&Key-Pair-Id=...
    ```
    
- CloudFront checks:
    
    - Is it valid?
        
    - Has it expired?
        

👉 If yes → access granted  
👉 If no → access denied ❌

---

### ✅ Use cases:

- Downloading a **single file**
    
- Pay-per-view content
    
- Temporary access sharing
    

---

# 🔹 2. Signed Cookies

### 💡 What it is:

Instead of signing each URL, you:

- Send **cookies** to the user’s browser
    

---

### 🧠 How it works:

- User logs in
    
- Server sets cookies like:
    
    - `CloudFront-Policy`
        
    - `CloudFront-Signature`
        
- Now user can access:
    
    ```
    https://cdn.example.com/video1.mp4
    https://cdn.example.com/video2.mp4
    ```
    

👉 No need to sign each URL!

---

### ✅ Use cases:

- Streaming platforms 🎬
    
- Subscription-based access
    
- Access to multiple files
    

---

# ⚖️ Key Differences (Exam Gold)

|Feature|Signed URL|Signed Cookie|
|---|---|---|
|Access|Single file|Multiple files|
|Setup|Per URL|One-time cookie|
|Best for|Downloads|Streaming / subscriptions|
|Complexity|Simple|Slightly complex|

---

# 🚀 When to use what?

### 👉 Use Signed URL when:

- “Give access to ONE object”
    
- “Temporary download link”
    

---

### 👉 Use Signed Cookies when:

- “User logs in and accesses MANY files”
    
- “Subscription-based content”
    

---

# 🔥 Important Extras (often tested)

### 1. Expiration control

- Both support:
    
    - Start time
        
    - End time
        

---

### 2. IP restriction

- You can restrict access to:
    
    - Specific IP ranges
        

---

### 3. Security mechanism

- Uses:
    
    - Public/private key pair (RSA)
        

---

# 🧠 Memory Trick

👉 **URL = One file**  
👉 **Cookie = Whole session**

---

# 🎯 Real-world analogy:

- Signed URL = 🎟️ **One movie ticket**
    
- Signed Cookie = 🎫 **Netflix subscription pass**
    

---

If you want, I can give you a **tricky exam scenario where both appear and you have to pick one** (they love confusing these 😄)