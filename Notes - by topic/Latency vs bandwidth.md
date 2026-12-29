**1. Latency (The "Speed" or Delay)** 

Latency is the time it takes for a single data packet to travel from the source to its destination, typically measured in **milliseconds (ms)**. 

- **The Goal:** Lower is better. High latency feels like "lag".

- **AWS Optimization Examples:**
    - **Distance:** Use [AWS Local Zones](https://aws.amazon.com/about-aws/global-infrastructure/regions_az/) or Amazon CloudFront to place content physically closer to users, shortening the travel path.
    - **Architecture:** Use Cluster Placement Groups to pack EC2 instances on the same physical hardware, reducing communication delay to as low as **35 microseconds**.
    - **Routing:** AWS Global Accelerator routes traffic over the private AWS global network instead of the public internet, avoiding "internet weather" and congestion.

**2. Bandwidth (The "Capacity")**

Bandwidth is the maximum theoretical amount of data that can be transferred over a network connection in a given time, usually measured in **bits per second (bps, Mbps, Gbps)**. 

- **The Goal:** Higher is better for large data transfers (e.g., streaming 4K video or large database backups).
- **AWS Optimization Examples:**
    - **Instance Selection:** Different EC2 Instance Types have different baseline and burstable bandwidths (e.g., an `m6in` instance supports up to **100 Gbps**).
    - **Enhanced Networking:** Enable [ENA Express](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/placement-groups.html) to increase single-flow bandwidth from 5 Gbps to up to **25 Gbps** using the Scalable Reliable Datagram (SRD) protocol.
    - **Direct Connectivity:** AWS Direct Connect provides dedicated bandwidth up to **100 Gbps**, bypassing the shared bandwidth of the public internet.

**The "Water Pipe" Analogy**

- **Bandwidth** is the **width** of the pipe (how much water can flow at once).
- **Latency** is the **length** of the pipe or the speed of the water (how long it takes for a drop to reach the other end).
- **Throughput** is the **actual amount** of water coming out of the pipe at any given moment, which is limited by both the pipe's width and any friction/clogs (latency/packet loss).