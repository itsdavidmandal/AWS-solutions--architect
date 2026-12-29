**“Ad hoc”** basically means:

👉 **Something created or done on the spot, for a specific need, not pre-planned or routine.**

---

### In the context of databases / your question:

**Ad hoc queries = queries that employees write and run whenever they need some information**, instead of using predefined reports.

### Example:

Instead of a fixed dashboard, an employee might suddenly ask:

> “How many orders did we get from Kathmandu last week from new customers?”

So they quickly write a query like:

```sql
SELECT COUNT(*)
FROM orders
WHERE city = 'Kathmandu'
AND customer_type = 'new'
AND order_date >= CURDATE() - INTERVAL 7 DAY;
```

👉 That’s an **ad hoc query** — written _on demand_.

---

### Ad hoc vs Regular queries:

|Type|Meaning|
|---|---|
|**Ad hoc query**|One-time, custom, unpredictable|
|**Predefined query/report**|Saved, optimized, run regularly|

---

### Why ad hoc queries can be problematic:

- Often **not optimized**
    
- May scan **huge datasets**
    
- Can **slow down production systems** (like in your question)
    

---

### Simple analogy:

- Predefined report → like a **scheduled monthly bank statement**
    
- Ad hoc query → like asking, _“Hey, can you quickly calculate all my expenses from last 9 days grouped by category?”_
    

---

### One-line takeaway:

👉 _Ad hoc = done on the fly, for a specific need, not pre-built or optimized._