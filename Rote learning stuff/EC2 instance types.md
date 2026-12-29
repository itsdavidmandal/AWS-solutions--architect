
[Amazon EC2](../Notes%20-%20by%20topic/Amazon%20EC2.md)


| Instance Category                    | Description                                                                                            | Typical Use Cases                                                                               |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| **General Purpose**                  | - Balanced CPU, memory, and networking resources <br>- suitable for a wide variety of workloads.       | Web servers, <br>small databases, <br>development environments, <br>application servers         |
| **Compute Optimized**                | Provides high CPU performance for compute-intensive applications.                                      | Batch processing, <br>gaming servers, <br>high-performance web servers, <br>scientific modeling |
| **Memory Optimized**                 | Designed for workloads requiring large amounts of RAM and fast memory access.                          | In-memory databases, <br>real-time big data analytics, <br>SAP HANA                             |
| **Storage Optimized**                | Provides high-speed local storage and high IOPS for workloads that need fast access to large datasets. | NoSQL databases, data warehousing, log processing, big data workloads                           |
| **Accelerated Computing**            | Uses hardware accelerators such as GPUs or FPGAs to perform specialized computations.                  | Machine learning, AI training, video rendering, scientific simulations                          |
| **High Performance Computing (HPC)** | Optimized for tightly coupled compute workloads requiring high networking throughput and low latency.  | Weather forecasting, financial risk modeling, molecular modeling, deep learning training        |

| Category              | Example Instance Families |
| --------------------- | ------------------------- |
| General Purpose       | **t3, t4g, m5, m6g**      |
| Compute Optimized     | **c5, c6i, c7g**          |
| Memory Optimized      | **r5, r6g, x1, z1d**      |
| Storage Optimized     | **i3, i4, d3, h1**        |
| Accelerated Computing | **p4, g5, f1, inf1**      |
| HPC                   | **hpc6a, hpc6id**         |