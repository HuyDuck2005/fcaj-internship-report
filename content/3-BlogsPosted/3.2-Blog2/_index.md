---
title: "Article 2: AWS Cost Management & 5 Credit Traps"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

## AWS Cost Management for Student Projects: 5 Hidden Credit Traps & Keeping Serverless Under $1/Month

- **Author (Team GDTW – Member 2):** Vu Huy Duc
- **Approved Post on AWS Study Group Vietnam (29/11/2026):** <https://www.facebook.com/share/p/1CmeH7PhbR/>

![AWS Cost Management: 5 Credit Traps & Serverless Cost Estimation (5,000 orders/month)](/images/blogs/blog2-cost-optimization-aws.png)

### 5 Hidden AWS Credit Traps in Student Projects (`ap-southeast-1`)
1. **Idle NAT Gateway (`~$32+/month`):** Charged `~$0.045/hr` even with zero traffic -> always delete NAT Gateways immediately after VPC labs.
2. **Elastic IP on Stopped EC2 (`$0.005/hr`):** Public IPv4 addresses incur hourly charges even when instances are stopped.
3. **CloudWatch Logs Set to `Never expire`:** Always configure Log Retention to `7–14 days` upon Lambda creation to stay within the 5 GB Free Tier.
4. **Infinite `SQS <-> Lambda` Retry Loops:** Permanent Amazon SES Sandbox `MessageRejected` errors must be skipped (`batchItemFailures: []`) instead of retried endlessly.
5. **Running a 24/7 EC2 Background Worker:** Costs `$15–$30/month` idle vs. pay-per-millisecond Serverless execution.

### Monthly Serverless Cost Estimate (5,000 Orders/Month)
- **AWS Lambda (256 MB, ~1.1s), Amazon SQS & CloudWatch Logs (14d):** `$0.00` *(AWS Free Tier)*.
- **Amazon S3 (~6.5 KB PDFs):** `~$0.05/month` *(Production recommendation: S3 Lifecycle 90d Standard-IA / 365d Glacier IR)*.
- **Amazon SES:** `~$0.00 – $0.50/month`.
- **Total Estimated Cost:** **`~$0.05 – $0.55 / month`** (**> 95% savings** vs. 24/7 EC2), protected by **AWS Budgets** email alerts at `$5` and `$10`.
