## **1. Edge Location (The First Stop)**

An **Edge Location** (also known as a Point of Presence or PoP) is a small, strategically placed data center in a major city that serves content directly to users with the lowest possible latency. 

- **Purpose:** To cache and serve the most popular, high-traffic content (like logos or trending videos).

- **Reach:** There are over **600+ Edge Locations** worldwide, far outnumbering AWS Regions.

- **Capabilities:** They handle user requests, perform SSL/TLS termination, and can even run lightweight code like CloudFront Functions for instant header manipulation.

## **2. Regional Edge Cache (The Mid-Tier)**

A **Regional Edge Cache (REC)** is a larger data center that sits between your **Origin server** and the **Edge Locations**. 

- **Purpose:** It acts as a "backup" warehouse. If an Edge Location doesn't have the file (a cache miss), it checks the Regional Edge Cache before going all the way back to your origin server.

- **Capacity:** RECs have a much larger storage capacity than individual Edge Locations, allowing them to keep content for longer periods even after it expires from the edges.

- **Origin Shield:** For even higher efficiency, you can enable CloudFront Origin Shield, which adds another centralized caching layer to further protect your origin from traffic spikes.





