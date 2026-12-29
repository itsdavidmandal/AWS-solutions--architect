These are part of AWS’s **application migration strategies** (often called the _“R’s of migration”_). I’ll break each one down clearly so you can **differentiate them fast for SAA-C03** 👇

---

# 🚀 AWS Migration Strategies Explained

## 🅐 Replatforming (“Lift, Tinker, and Shift”)

![Image](https://images.openai.com/static-rsc-4/ow0uG_qEPM83FUkVe8Fh6lSR0bot-nCmOGrzL_Y3wLzErmGapMVpfxPfjXKFucksaE5DDXp6T4_PzW__p9YbJejrYuIOptwu6iv3ylHdCFR69MdUlexMMSogQfzfXGn6Y-NTKjHNGx1q3ACpeT5XdS_Gmwgqcw5wLBBvaS7WOzkOx9kcZIB9X2vv_98KY3Uo?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/HJqIDaKjE6lDQB8rZ7WdFWSs1FPpj_G59eAmCqqRBYha1zZoQS1cuRjpAHbKN54fqygIbP2LdLCVoMYuJOIVrU98wmYmZM4nJ78Ic0m8cPT3NLr75Kk9pXusJdYYQ99K4wDRK6XZ8WPvQcu7SO1JCYY-7qRvF-EmZqTbmUYCEai_R6phEdHfQJmHMdanMkB7?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/mfvmP-_3p9yZ8TsJBeEizV_HSdlpuaAzxSpQO0r4ISyF1OBujbVPZJb0tNTtk6QDbrtGbNEGbJQiR8J0d8Ln-SkZdwi97AiaE8M5M8INWnl4b1y3wD_T5iw3cHi6tQf0He8nwnU-shDGln0ca7p3uvXmxl0CrWhOCETQaUuMPD0XWOXK1JFSnLVhMtJp0LCm?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/0nF9Wc-wPPhgBr49vO7bip1lKzcjh_jYmA8DDLBIdEEwF0Zp3tXsra3vKkuDlfcLAboeVsKwg5PiGAWsxgl9RIrk871Db5OsjqFDHBmCYtpQeezecBiOMhhL653n2xpqJrDmtrraF43TGOqRfJNHrvJiYI9VeiEhYQF0Chm8g4qmWMWQTl-K5EIgwByFJk_z?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/zDGU94bCn-RfszoJtQpuHu1-ao55_gO4MOS3BoErhGBpz591Jb7LDTG3fHfREdto2bz8FhukSXpzoR4ABNbl02N_YpChPwrNxWwZY4Gj8j4NM5mMQtAMCP7DL7W5D3_xZdqkxPFdnfrcE92Bxsmk7KEotU1YSplXTS3mF6egA74tEDu8uDDAdMhSHAM1LcDi?purpose=fullsize)

**👉 What it means:**  
You move your app to AWS but **make small optimizations** to take advantage of cloud features.

**🔧 Example:**

- Move app from on-prem → EC2
    
- Replace self-managed database → **Amazon RDS**
    

**💡 Key idea:**  
👉 Same app, **slightly improved infrastructure**

**🧠 When to use:**

- Want quick migration + some benefits
    
- Don’t want major code changes
    

---

## 🅑 Refactoring (Re-architecting)

![Image](https://images.openai.com/static-rsc-4/IlmPd-p7DnFtCoZNlD7dgWT8TK6c7ct3Fx8BYJz14LEBGCb4HYZVkp1x3iYI1EJ8XXLyxernFov5R4wmcgNh8Tem2sO2VipHPprE-TvjfpqPInBfRca4qi__xnF4WCegE2se4LEqEkOJ1NbG8o0fS8nJfGH5NkQF445Y6-L8WecOBk9Q1MzGAb5GgY8pdHpu?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/k0hOtpQhnXDSsKjoIcfaHTXOqEta9VcrodDh7NMBe4Kh90o4nbyXFHpfgzqYPxtvHfb3a0H7-HXclMN_mg7xyO9aWfLqzwTC6na3xhyLCnmuTuKY9lNFyjNbMNlAtmNO28FAxyvC_0WPIPcOfn0fjPOXSfmdLFlUMwpIEXo6YzefXTfVjtYD51BM58R-tG97?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/yidlVzYYVqDrecQSZ7lJFg0fvrZWAQCTYV3f5iSf72ffANJyTRvsQ5A2uxnMgHpvWsIQjsqZg0Rz-H9shQVUwGOw9m3JjFB2PX7jFwKERX40J8v8TjpzLSLnLqUgtuaI55dMWCQFShb55R9OGzVtnvgMVLcG_Rk1RNIzksMkjhSsKDKkL2ZyfMyKXb9gCDIF?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/ePR7HAoBwL4-K3p3XFbZQfqGihu7F3Fm0PnHmS52tkwqZthLmUWpyWedSldUrYCqCbDzCzDSMXG-P7cEABS2THIcfdC_4z4u_oBZ9xsucODIDMRmkIVOlx3lFYMC3OJBf8EiB_f0HvoeFbKj-bTR4OJrs9xze8HU3GKknrWxCdFA4kKdTc2bXiYWmrjlsvuK?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/9IstYPfrQyIsNLTrerUHj5vCfgtW30bKcm4yb0Glt0IvM0PCMzHphCc59jhRmqp3yJhgchw3nZPDOS7atcCCjJ5XHLo1exp5XQGTHPOAi-kJPSJd2GgHKb738ITH0QZ54LNRxo3K2UhGYJoW06B396ME5MJQvcwuqAJFqNBaZY1C2Wi6JU1RHBekUzfSaot0?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/-XFc1xVAwskvIevvi3x-aHcpTLmMhd8VW0WEpb6cnF_8YXuseGrvjcPCJrGm-8IY9H4dkrVQfFscFTQq3gO3M_jDylaf0_YoOwXEHVUgvDH3YqQ61hg1TuHbMT1vXwZrmrCSomuglIPID-X4OVRA36c-Fn8RyRpYl3Y1j9bfFPaecbuC4nKVcNc__uGLhqYa?purpose=fullsize)

**👉 What it means:**  
You **redesign the application completely** to be cloud-native.

**🔧 Example:**

- Monolith → Microservices
    
- EC2 app → **AWS Lambda + API Gateway + DynamoDB**
    

**💡 Key idea:**  
👉 **Change the code + architecture** for scalability & performance

**🧠 When to use:**

- Need high scalability
    
- Want serverless/cloud-native benefits
    
- Long-term optimization matters
    

---

## 🅒 Rehosting (Lift and Shift)

![Image](https://images.openai.com/static-rsc-4/ow0uG_qEPM83FUkVe8Fh6lSR0bot-nCmOGrzL_Y3wLzErmGapMVpfxPfjXKFucksaE5DDXp6T4_PzW__p9YbJejrYuIOptwu6iv3ylHdCFR69MdUlexMMSogQfzfXGn6Y-NTKjHNGx1q3ACpeT5XdS_Gmwgqcw5wLBBvaS7WOzkOx9kcZIB9X2vv_98KY3Uo?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/CzHM43lvkbN0Jle8XfaA7WwQHj_w2hwIUedXJ6unJbtpfg1FcSF8czB54arBu9ItE5v23cf11bpcQ6I0Tqz9nNhH8CO8UkE0VlCR_AAijGg4-C3s1LStH4hpDnTsq_8D2Rhx0IR4TT46ckb6FUWESq-YC9hvLpA7Sg52ElYsMNVvTCQP1dTBb5j5V7IorhPy?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/ClX6bAyYP5tT6tNE9aZnpMb7MVBA8s_vGFqeFyYOIhe6Q16715clTrvz7MjG5LULJxOoZu4VkoTXdse9Uu7tMGlQJq4IIrgKrDRZM5ehEpUJlqIumXkR7g4aZnwRkJXEdX_n4aTQ_REvN3_GeIldQhOUjsGc53DNpb0KlJWk8Uv0qYOgmhAHiCazUS7coyXT?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/PlbPaURy1w6FiRnzEV9qQfRcakE2iKunAgW7kczPK-HJ_NP5FF1_dwGfvGk7gs3HsAyOlZF6In_ilqvYesDT9Ci-Q7IgpaZahGxMW2vb8s8ximAjiDPcJ25AdExtq8Hyz39DUoeItubNZzBpf5oO_H4uqnrgOx5NgUUIDOo9tj_43qpvhmsOPxjNe95zUnnM?purpose=fullsize)

**👉 What it means:**  
You move applications **as-is** to AWS with **no changes**.

**🔧 Example:**

- On-prem VM → EC2 (same OS, same app)
    

**💡 Key idea:**  
👉 **Fastest migration, zero modification**

**🧠 When to use:**

- Tight deadlines
    
- Legacy apps
    
- No time/resources to modify code
    

---

## 🅓 Rebuilding (Rewrite)

![Image](https://images.openai.com/static-rsc-4/kfFp3-zjVJPuFTF1r_CUcNI21nRmTU5mia1aZdWPRF5mQ2oBTAynhvzM91eDIxJ1kbIcSO1ZOZQYSkGkHn16HRzWEcBPnBIl57AOzACCJgQwMngrr9P6j1vqZrG1s-MX5e2l2gneyL6SePa6n5WNNfx8NVqkx_LQrvY97qtcCX-joHtCbYkSs7BtZQ_zZBFt?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/IlmPd-p7DnFtCoZNlD7dgWT8TK6c7ct3Fx8BYJz14LEBGCb4HYZVkp1x3iYI1EJ8XXLyxernFov5R4wmcgNh8Tem2sO2VipHPprE-TvjfpqPInBfRca4qi__xnF4WCegE2se4LEqEkOJ1NbG8o0fS8nJfGH5NkQF445Y6-L8WecOBk9Q1MzGAb5GgY8pdHpu?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/oYWKp5w231y5SxFMcd8uDY8MfQlzZZmQd1v4hYP-72585H82ycIIW3IWjSlyvARlKdhiFi6v2zrBFMqz8RIYOIUWno6LktBjvWdQM-zWW_R-XgORb3N9RaP8gvMxfEP83fX-9hrRzAnZ80GHRGUFPFo49naUIRIqOx3wIN1jV6TNWYfE8gW2D5eesIQ_W6f3?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/CzQoc4nil1pq1cNscGivV2Cqkgysm1PXQh-sjRWNFGe9xPMWZUyIiVZioAyVqrHy5907F0nncX8MPs_NSrtQ2hhT_Fwikz_ngfG4CVTyZm_6yexxbu2XxqGURepmVxS_KYY57EG1biHe1KXzmVJY3wmbHGC9Ub3rA2hfu9xy1cBAIMrifwf4JnpRa-2ZKjlB?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/5uRNNU2qlboSGFN0an3L1u9W6_gbwpBUSWHBsaJ5FTzD6m3ZuJtjndcuiXDKC6xFFN7XfIEMsPwCzHipD6qt-ci6V40NZ-pFmx2b0i5FATqTeWO6L8c2EiQ5Xg172j-A18tur-g6nhn3XNVQdK103JQh-IU58Zh0i_-CexX7ey_ghceU_h_j90xBxWBk7PmE?purpose=fullsize)

**👉 What it means:**  
You **build a completely new application from scratch**.

**🔧 Example:**

- Old legacy system → Brand new serverless app
    

**💡 Key idea:**  
👉 **Discard old system, start fresh**

**🧠 When to use:**

- Old app is outdated/unmaintainable
    
- Business requirements changed completely
    

---

# ⚡ Quick Comparison (Exam Gold)

|Strategy|Code Change|Speed|Cost|Cloud Optimization|
|---|---|---|---|---|
|Rehosting|❌ None|🚀 Fastest|💲 Low|❌ Minimal|
|Replatforming|⚠️ Minor|⚡ Fast|💲 Medium|✅ Moderate|
|Refactoring|✅ Major|🐢 Slow|💲💲 High|🚀 Maximum|
|Rebuilding|✅ Full rewrite|🐢 Slowest|💲💲💲 Very High|🚀 Maximum|

---

# 🧠 How to Identify in Exam Questions

- **“Move quickly with no changes”** → ✅ Rehosting
    
- **“Use RDS instead of DB server”** → ✅ Replatforming
    
- **“Convert to microservices/serverless”** → ✅ Refactoring
    
- **“Replace old app entirely”** → ✅ Rebuilding
    

---

If you want, I can give you **tricky SAA-C03 exam questions** on these (AWS LOVES mixing replatforming vs refactoring 😈).