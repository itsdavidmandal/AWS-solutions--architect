
In Amazon S3, **object delete markers** are a key concept when **versioning is enabled**.

---

# 🔷 What is a Delete Marker?

A **delete marker** is a _special placeholder version_ that gets created when you “delete” an object in a **versioned S3 bucket**.

👉 Instead of actually deleting the object, S3:

- Keeps all previous versions
    
- Adds a **delete marker as the latest version**
    

---

# 🧠 Simple Idea

Think of it like:

> “S3 doesn’t delete your file — it just hides it.”

---

# 🔥 What happens when you delete an object (Versioning ON)?

### Suppose you have:

```
file.txt (v1)
file.txt (v2)
```

Now you click **Delete** →

### Result:

```
file.txt (v1)
file.txt (v2)
file.txt (delete marker) ← latest
```

---

# 🔍 Behavior After Delete Marker

### 1️⃣ Normal GET request:

- Returns **404 Not Found**  
    👉 Because the delete marker is now the “current version”
    

---

### 2️⃣ Old versions still exist:

- You can still access:
    

```
file.txt?versionId=v1
file.txt?versionId=v2
```

---

### 3️⃣ You can restore the object:

- Just **delete the delete marker**  
    👉 The previous version becomes current again
    

---

# 🔁 What if Versioning is NOT enabled?

- Object is **permanently deleted**
    
- ❌ No delete marker
    
- ❌ No recovery
    

---

# ⚠️ Important Edge Cases (EXAM TRAPS)

### 🔹 Multiple deletes

Each delete creates a **new delete marker**

---

### 🔹 Deleting a delete marker

- Removes the marker
    
- Restores previous version as latest
    

---

### 🔹 Lifecycle rules

You can configure rules to:

- Delete old versions
    
- Remove delete markers automatically
    

---

# 📦 Storage Impact

- Delete markers are small
    
- But **old versions still cost storage 💸**
    

👉 So versioning + deletes ≠ free cleanup

---

# 🧠 When are Delete Markers useful?

### ✅ Use cases:

- Accidental delete recovery
    
- Audit/history tracking
    
- Version rollback
    
- Compliance scenarios
    

---

# ⚔️ Quick Summary (Exam Style)

|Action|Result|
|---|---|
|Delete object (versioning ON)|Create delete marker|
|GET object|404 (hidden)|
|Access old version|Works|
|Delete delete marker|Object restored|
|Versioning OFF|Permanent delete|

---

# 🔥 Real Exam Trick

If question says:

- “Object deleted but still recoverable” → ✅ Delete Marker
    
- “Cannot see object but versions exist” → ✅ Delete Marker
    
- “Restore deleted file” → ❗ Delete the delete marker
    

---

If you want, I can give you a **visual diagram + tricky MCQ** where people confuse delete markers with lifecycle policies and replication.