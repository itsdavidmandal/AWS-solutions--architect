![](attachments/Pasted%20image%2020260330203343.png)

![](attachments/Pasted%20image%2020260330203359.png)


![](attachments/Pasted%20image%2020260330203417.png)


![](attachments/Pasted%20image%2020260330203433.png)

![](attachments/Pasted%20image%2020260330203447.png)

![](attachments/Pasted%20image%2020260330203818.png)


![](attachments/Pasted%20image%2020260330203828.png)


![](attachments/Pasted%20image%2020260330203844.png)

![](attachments/Pasted%20image%2020260330204136.png)


![](attachments/Pasted%20image%2020260330204147.png)

![](attachments/Pasted%20image%2020260330204216.png)

![](attachments/Pasted%20image%2020260330204320.png)


Look at the key clues in the question:

- **On-premises server using SMB file share**
- Wants to **move data to AWS**
- Needs **low-latency access like local storage**
- Cannot build a custom solution

👉 This is a **classic hybrid storage use case**

### What AWS Storage Gateway does:

- Acts as a **bridge between on-prem and AWS**
- Supports **SMB/NFS file shares**
- Provides **local caching** for frequently accessed data
- Stores rest in AWS (like S3)

👉 So:

- Frequently used data → **low latency (cached locally)**
- Old data → **cheap cloud storage**

![](attachments/Pasted%20image%2020260330204422.png)

![](attachments/Pasted%20image%2020260330204448.png)



| Action    | Instance Store | EBS                  | Host          | IP           |
| --------- | -------------- | -------------------- | ------------- | ------------ |
| Stop      | ❌ Lost         | ✅ preserved          | 🔄 May change | ✅ Same (EIP) |
| Terminate | ❌ Lost         | ❌ (unless preserved) | ❌             | ❌            |

![](attachments/Pasted%20image%2020260331131635.png)

![](attachments/Pasted%20image%2020260331131707.png)


![](attachments/Pasted%20image%2020260331131725.png)


![](attachments/Pasted%20image%2020260331131753.png)


![](attachments/Pasted%20image%2020260331131808.png)


![](attachments/Pasted%20image%2020260331131841.png)


![](attachments/Pasted%20image%2020260331131906.png)


![](attachments/Pasted%20image%2020260331132046.png)

![](attachments/Pasted%20image%2020260331132056.png)

![](attachments/Pasted%20image%2020260331132106.png)

![](attachments/Pasted%20image%2020260331132126.png)

![](attachments/Pasted%20image%2020260331132137.png)


![](attachments/Pasted%20image%2020260331132151.png)


![](attachments/Pasted%20image%2020260331132222.png)


![](attachments/Pasted%20image%2020260331132238.png)


![](attachments/Pasted%20image%2020260331132303.png)


![](attachments/Pasted%20image%2020260331132406.png)


![](attachments/Pasted%20image%2020260331132418.png)


![](attachments/Pasted%20image%2020260331132430.png)


![](attachments/Pasted%20image%2020260331132512.png)


![](attachments/Pasted%20image%2020260331132606.png)


|Setting|Value|
|---|---|
|Default retention|**24 hours**|
|Max retention|Up to **365 days** (extended retention)|


![](attachments/Pasted%20image%2020260331132640.png)


![](attachments/Pasted%20image%2020260331132716.png)


![](attachments/Pasted%20image%2020260331132726.png)


![](attachments/Pasted%20image%2020260331132742.png)


![](attachments/Pasted%20image%2020260331132826.png)


![](attachments/Pasted%20image%2020260331132843.png)


![](attachments/Pasted%20image%2020260331132901.png)



|Step|Service|
|---|---|
|Store logs|S3|
|Analyze logs|EMR / Athena / Redshift|

![](attachments/Pasted%20image%2020260331133033.png)


| Step                    | Requirement             |
| ----------------------- | ----------------------- |
| Lambda tries to decrypt | Uses execution role     |
| IAM check               | `kms:Decrypt` allowed ✅ |
| KMS key policy check    | Role allowed ✅          |
| Result                  | Decryption succeeds     |
![](attachments/Pasted%20image%2020260331133115.png)


![](attachments/Pasted%20image%2020260331133128.png)


![](attachments/Pasted%20image%2020260331133214.png)


![](attachments/Pasted%20image%2020260331133242.png)


![](attachments/Pasted%20image%2020260331133303.png)


![](attachments/Pasted%20image%2020260331133323.png)


![](attachments/Pasted%20image%2020260331133349.png)


![](attachments/Pasted%20image%2020260331133407.png)


![](attachments/Pasted%20image%2020260331140322.png)


![](attachments/Pasted%20image%2020260331141119.png)

|Component|Purpose|
|---|---|
|Direct Connect|On-prem ↔ AWS|
|Direct Connect Gateway|Multi-region/account DX access|
|Transit Gateway|Central VPC connectivity hub|

![](attachments/Pasted%20image%2020260331141226.png)


![](attachments/Pasted%20image%2020260331152513.png)


![](attachments/Pasted%20image%2020260331152606.png)


|Method|Retention Limit|Use Case|
|---|---|---|
|Automated backups|~35 days max|Short-term recovery|
|Manual snapshots|Indefinite|Long-term retention|
|AWS Backup|✅ Custom retention (e.g., 90 days)|Enterprise backup policies|

![](attachments/Pasted%20image%2020260331152645.png)


![](attachments/Pasted%20image%2020260331152701.png)


![](attachments/Pasted%20image%2020260331152720.png)

![](attachments/Pasted%20image%2020260331152753.png)


![](attachments/Pasted%20image%2020260331165333.png)

![](attachments/Pasted%20image%2020260331165349.png)


![](attachments/Pasted%20image%2020260331165414.png)



![](attachments/Pasted%20image%2020260331165501.png)


![](attachments/Pasted%20image%2020260331165512.png)


![](attachments/Pasted%20image%2020260331165531.png)


![](attachments/Pasted%20image%2020260331165601.png)


![](attachments/Pasted%20image%2020260331165608.png)


![](attachments/Pasted%20image%2020260331165628.png)


![](attachments/Pasted%20image%2020260331165707.png)


![](attachments/Pasted%20image%2020260331165729.png)


![](attachments/Pasted%20image%2020260331165745.png)


![](attachments/Pasted%20image%2020260331165754.png)

![](attachments/Pasted%20image%2020260331165845.png)


![](attachments/Pasted%20image%2020260331165909.png)


![](attachments/Pasted%20image%2020260331165946.png)



![](attachments/Pasted%20image%2020260331170002.png)



![](attachments/Pasted%20image%2020260331170039.png)


![](attachments/Pasted%20image%2020260331170109.png)


![](attachments/Pasted%20image%2020260331170140.png)


![](attachments/Pasted%20image%2020260331170206.png)


![](attachments/Pasted%20image%2020260331170306.png)


![](attachments/Pasted%20image%2020260331170325.png)


![](attachments/Pasted%20image%2020260331170406.png)


![](attachments/Pasted%20image%2020260331170449.png)


![](attachments/Pasted%20image%2020260331170501.png)

![](attachments/Pasted%20image%2020260331170537.png)

Overall explanation  
Rules are evaluated starting with the lowest numbered rule. As soon as a rule matches traffic, it's applied immediately regardless of any higher-numbered rule that may contradict it.  
  
  
  
We have 3 rules here:  
  
1. Rule 100 permits all traffic from any source.  
  
2. Rule 101 denies all traffic coming from 110.238.109.37  
  
3. The Default Rule (*) denies all traffic from any source.  
  
The Rule 100 will first be evaluated. If there is a match, then it will allow the request. Otherwise, it will then go to Rule 101 to repeat the same process until it goes to the default rule. In this case, when there is a request from 110.238.109.37, it will go through Rule 100 first. As Rule 100 says it will permit all traffic from any source, it will allow this request and will not further evaluate Rule 101 (which denies 110.238.109.37) nor the default rule.


![](attachments/Pasted%20image%2020260331170610.png)


![](attachments/Pasted%20image%2020260331170640.png)



![](attachments/Pasted%20image%2020260331170939.png)


![](attachments/Pasted%20image%2020260331171035.png)


![](attachments/Pasted%20image%2020260331171044.png)


![](attachments/Pasted%20image%2020260331171103.png)


![](attachments/Pasted%20image%2020260331171910.png)

![](attachments/Pasted%20image%2020260331171945.png)


![](attachments/Pasted%20image%2020260331172007.png)


![](attachments/Pasted%20image%2020260331172018.png)


![](attachments/Pasted%20image%2020260331172053.png)


![](attachments/Pasted%20image%2020260331172102.png)


![](attachments/Pasted%20image%2020260331172124.png)


![](attachments/Pasted%20image%2020260331172147.png)



![](attachments/Pasted%20image%2020260331172201.png)


![](attachments/Pasted%20image%2020260331172231.png)



![](attachments/Pasted%20image%2020260331172257.png)

![](attachments/Pasted%20image%2020260331172326.png)


![](attachments/Pasted%20image%2020260331172406.png)



![](attachments/Pasted%20image%2020260331172416.png)



![](attachments/Pasted%20image%2020260331172426.png)



![](attachments/Pasted%20image%2020260331172454.png)



![](attachments/Pasted%20image%2020260331172603.png)


![](attachments/Pasted%20image%2020260331172633.png)

![](attachments/Pasted%20image%2020260331172701.png)



![](attachments/Pasted%20image%2020260331172731.png)



![](attachments/Pasted%20image%2020260331172746.png)



![](attachments/Pasted%20image%2020260331172815.png)


![](attachments/Pasted%20image%2020260331172834.png)


![](attachments/Pasted%20image%2020260331172856.png)


![](attachments/Pasted%20image%2020260331172925.png)



![](attachments/Pasted%20image%2020260331172948.png)


![](attachments/Pasted%20image%2020260331173002.png)


![](attachments/Pasted%20image%2020260331173024.png)


![](attachments/Pasted%20image%2020260331173202.png)


![](attachments/Pasted%20image%2020260331173217.png)



![](attachments/Pasted%20image%2020260331173246.png)


![](attachments/Pasted%20image%2020260331174124.png)



![](attachments/Pasted%20image%2020260331174133.png)


![](attachments/Pasted%20image%2020260331174158.png)


![](attachments/Pasted%20image%2020260331174218.png)

![](attachments/Pasted%20image%2020260331174247.png)


![](attachments/Pasted%20image%2020260331174324.png)


![](attachments/Pasted%20image%2020260331174344.png)


![](attachments/Pasted%20image%2020260331174406.png)


![](attachments/Pasted%20image%2020260331174425.png)


![](attachments/Pasted%20image%2020260331174449.png)


![](attachments/Pasted%20image%2020260331174525.png)



![](attachments/Pasted%20image%2020260331174555.png)


![](attachments/Pasted%20image%2020260331174614.png)


