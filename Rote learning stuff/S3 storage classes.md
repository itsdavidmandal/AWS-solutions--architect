
[Amazon S3](../Notes%20-%20by%20topic/Amazon%20S3.md)


| Storage Class                            | Primary Use Case                                                        | Availability | Durability            | Minimum Storage Duration | Retrieval Time                 | Cost Level                   | Multi-AZ or Single AZ |
| ---------------------------------------- | ----------------------------------------------------------------------- | ------------ | --------------------- | ------------------------ | ------------------------------ | ---------------------------- | --------------------- |
| **Amazon S3 Standard**                   | Frequently accessed data (websites, apps, big data analytics)           | 99.99%       | 99.999999999% (11 9s) | None                     | Milliseconds                   | Highest storage cost         | Multi-AZ              |
| **Amazon S3 Standard-IA**                | Infrequently accessed data but needs quick access (backups, DR copies)  | 99.9%        | 11 9s                 | 30 days                  | Milliseconds                   | Lower than Standard          | Multi-AZ              |
| **Amazon S3 Intelligent-Tiering**        | Data with **unknown or changing access patterns**                       | 99.9%        | 11 9s                 | None (for frequent tier) | Milliseconds                   | Cost optimized automatically | Multi-AZ              |
| **Amazon S3 One Zone-IA**                | Infrequent access but **non-critical or recreatable data**              | 99.5%        | 11 9s                 | 30 days                  | Milliseconds                   | Cheaper than Standard-IA     | **Single AZ**         |
| **Amazon S3 Glacier Instant Retrieval**  | Archive data needing **instant access** (medical records, media assets) | 99.9%        | 11 9s                 | 90 days                  | Milliseconds                   | Lower than IA                | Multi-AZ              |
| **Amazon S3 Glacier Flexible Retrieval** | Archival storage where retrieval takes minutes to hours                 | 99.99%       | 11 9s                 | 90 days                  | 1–12 hours (expedited minutes) | Very low                     | Multi-AZ              |
| **Amazon S3 Glacier Deep Archive**       | Long-term archives (compliance, backups, legal records)                 | 99.99%       | 11 9s                 | 180 days                 | 12–48 hours                    | Lowest                       | Multi-AZ              |



|Category|Best Storage Class|
|---|---|
|Frequently accessed data|**S3 Standard**|
|Infrequent but needs fast access|**S3 Standard-IA**|
|Unknown access patterns|**S3 Intelligent-Tiering**|
|Cheapest IA storage|**S3 One Zone-IA**|
|Archive with instant access|**Glacier Instant Retrieval**|
|Archive with minutes-hours retrieval|**Glacier Flexible Retrieval**|
|Ultra-cheap long-term archive|**Glacier Deep Archive**|

|Data Temperature|Storage Class|
|---|---|
|Hot data|S3 Standard|
|Warm data|Standard-IA|
|Unpredictable|Intelligent-Tiering|
|Cold data|Glacier Instant Retrieval|
|Very cold|Glacier Flexible Retrieval|
|Frozen|Glacier Deep Archive|
