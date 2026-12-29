# **✅ What is a Database Cluster?**

A **database cluster** is **a collection of database instances that work together as a single logical database**.

It’s **not just one server** — it’s multiple instances that share data, provide redundancy, and scale reads/writes.

---

# **Key Concepts**

1. **Primary (Writer) Instance**
    
    - Handles all **write operations**.
        
    - Can also handle reads if needed.
        
2. **Read Replicas (Reader Instances)**
    
    - Handle **read operations** to reduce load on the primary.
        
    - Provide **failover** support in case the primary fails.
        
3. **Shared Storage**
    
    - All instances in the cluster **share the same underlying data**.
        
    - In Aurora, storage is automatically replicated across **3 Availability Zones**.
        
4. **Endpoints (Aurora-specific)**
    
    - **Cluster Endpoint:** Connects to primary (writer).
        
    - **Reader Endpoint:** Load-balances read requests across replicas.
        
    - **Instance Endpoint:** Connects to a specific instance.