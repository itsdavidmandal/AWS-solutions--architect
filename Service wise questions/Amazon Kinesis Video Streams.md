
[Amazon Kinesis](../Notes%20-%20by%20topic/Amazon%20Kinesis.md)

Here are **20 AWS SAA-C03–level questions on Amazon Kinesis Video Streams**, covering **architecture, use cases, integrations, security, and key features**.

---

# Amazon Kinesis Video Streams – SAA-C03 Practice Questions

---

### 1. What is the primary purpose of Amazon Kinesis Video Streams?

A) To process batch analytics workloads  
B) To securely ingest, store, and process streaming video data  
C) To host live video streaming websites  
D) To compress media files for storage

✅ **Correct Answer:** B  
**Explanation:** Amazon Kinesis Video Streams enables **secure ingestion, storage, and analysis of streaming video data from devices** such as cameras and IoT sensors.

---

### 2. Which type of devices commonly send data to Amazon Kinesis Video Streams?

A) IoT cameras  
B) Security surveillance systems  
C) Drones  
D) All of the above

✅ **Correct Answer:** D

---

### 3. Which AWS service can analyze video streams from Amazon Kinesis Video Streams to detect objects or faces?

A) Amazon Rekognition  
B) Amazon Comprehend  
C) Amazon Transcribe  
D) Amazon Textract

✅ **Correct Answer:** A

---

### 4. Which AWS service allows real-time analytics on video stream metadata generated from Kinesis Video Streams?

A) Amazon Athena  
B) Amazon Kinesis Data Analytics  
C) AWS Glue  
D) Amazon Redshift

✅ **Correct Answer:** B

---

### 5. Which protocol is commonly used by devices to upload video to Amazon Kinesis Video Streams?

A) RTSP  
B) HTTP  
C) WebRTC  
D) All of the above

✅ **Correct Answer:** D

---

### 6. Which Amazon Kinesis Video Streams feature enables real-time peer-to-peer video streaming for interactive applications?

A) HLS Streaming  
B) WebRTC Support  
C) Data Firehose Integration  
D) MediaLive Integration

✅ **Correct Answer:** B

---

### 7. Which streaming format is commonly used to deliver video playback from Amazon Kinesis Video Streams to viewers?

A) MPEG-DASH  
B) HTTP Live Streaming (HLS)  
C) RTMP  
D) FTP

✅ **Correct Answer:** B

---

### 8. What is a **stream** in Amazon Kinesis Video Streams?

A) A storage container for video fragments  
B) A compute instance  
C) A Lambda function  
D) A monitoring service

✅ **Correct Answer:** A

---

### 9. Which AWS service can store metadata extracted from Kinesis Video Streams for further analysis?

A) Amazon DynamoDB  
B) Amazon RDS  
C) Amazon EBS  
D) Amazon EFS

✅ **Correct Answer:** A

---

### 10. Which AWS service can trigger automated processing when new video fragments are available?

A) AWS Lambda  
B) Amazon EC2  
C) AWS Batch  
D) Amazon EMR

✅ **Correct Answer:** A

---

### 11. Which feature of Amazon Kinesis Video Streams ensures secure data transmission from devices to AWS?

A) TLS encryption  
B) IAM policies  
C) Stream-level access control  
D) All of the above

✅ **Correct Answer:** D

---

### 12. Which AWS service is commonly used to store long-term video archives extracted from Kinesis Video Streams?

A) Amazon S3  
B) Amazon Aurora  
C) Amazon Redshift  
D) Amazon Neptune

✅ **Correct Answer:** A

---

### 13. A company wants to analyze video streams from security cameras to identify suspicious activity in real time. Which AWS services combination is best suited?

A) Kinesis Video Streams + Amazon Rekognition  
B) Amazon EC2 + Amazon RDS  
C) AWS Batch + Amazon Athena  
D) Amazon SQS + Amazon MQ

✅ **Correct Answer:** A

---

### 14. Which feature allows playback of video fragments stored in Amazon Kinesis Video Streams?

A) Media Playback API  
B) Streaming Analytics API  
C) Video Pipeline API  
D) Storage Gateway API

✅ **Correct Answer:** A

---

### 15. Which AWS service can monitor metrics such as stream throughput and fragment ingestion for Kinesis Video Streams?

A) Amazon CloudWatch  
B) AWS CloudTrail  
C) AWS Config  
D) AWS Inspector

✅ **Correct Answer:** A

---

### 16. A company wants to store video stream data for only a limited period to reduce storage costs. Which configuration supports this?

A) Retention Period Setting  
B) Stream Lifecycle Rule  
C) Lambda Retention Policy  
D) Kinesis Storage Class

✅ **Correct Answer:** A

---

### 17. Which AWS service records API activity for Amazon Kinesis Video Streams?

A) AWS CloudTrail  
B) Amazon CloudWatch  
C) AWS Trusted Advisor  
D) AWS Inspector

✅ **Correct Answer:** A

---

### 18. Which feature enables low-latency real-time video streaming between devices and applications?

A) HLS Streaming  
B) WebRTC  
C) Amazon SQS  
D) AWS Step Functions

✅ **Correct Answer:** B

---

### 19. A company wants to build a video-based IoT application that collects camera feeds from thousands of devices. Why is Amazon Kinesis Video Streams suitable?

A) It automatically scales for large volumes of streaming video data  
B) It provides managed infrastructure for video ingestion and storage  
C) It integrates with AI services for video analytics  
D) All of the above

✅ **Correct Answer:** D

---

### 20. Which architecture best represents a common use case for Amazon Kinesis Video Streams?

A) Cameras → Kinesis Video Streams → Rekognition → S3 Storage → CloudFront  
B) Cameras → EC2 → DynamoDB → Route 53  
C) Cameras → RDS → Lambda → EFS  
D) Cameras → SQS → SNS → EC2

✅ **Correct Answer:** A

---

✅ These questions cover **key SAA-C03 concepts for Kinesis Video Streams**, including:

- Video ingestion from IoT devices
    
- WebRTC and HLS streaming
    
- Integration with Rekognition
    
- Security (TLS, IAM)
    
- Retention and storage
    
- Monitoring with CloudWatch
    
- Event-driven processing with Lambda
    

---

💡 **SAA-C03 Exam Tip**

AWS exam questions often test the difference between these **Kinesis services**:

|Service|Purpose|
|---|---|
|**Kinesis Data Streams**|Real-time streaming data processing|
|**Kinesis Data Firehose**|Load streaming data into S3/Redshift/OpenSearch|
|**Kinesis Data Analytics**|SQL/Flink analytics on streams|
|**Kinesis Video Streams**|Ingest and process **video streams**|

---

If you want, I can also generate:

- **20 very difficult scenario-based Kinesis questions (real SAA exam difficulty)**
    
- **A full comparison of all Kinesis services (very important for SAA)**
    
- **The 15 most common AWS streaming architecture questions in the exam.**