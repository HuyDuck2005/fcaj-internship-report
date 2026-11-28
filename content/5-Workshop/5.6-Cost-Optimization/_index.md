---
title: "Cost Estimation & Optimization"
date: 2026-11-28
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

## Cost Estimation (AWS Pricing Calculator) & Optimization Strategy

### 1. Detailed Monthly Cost Estimation in `ap-southeast-1` (Singapore)
*(Modeled using **AWS Pricing Calculator** across 3 realistic workload tiers)*

| AWS Service | Intern / Dev Tier (5,000 orders/mo) | Startup Tier (50,000 orders/mo) | Scale Tier (500,000 orders/mo) |
| :--- | :---: | :---: | :---: |
| **AWS Lambda** (256 MB, ~1.1s/order) | $0.00 *(Free Tier: 1M req & 400k GB-s)* | $0.00 *(Free Tier)* | $2.10 |
| **Amazon SQS (+ DLQ)** (2 req/order) | $0.00 *(Free Tier: 1M req)* | $0.00 *(Free Tier)* | $0.40 |
| **Amazon S3** (6.5 KB PDFs + PUT/GET) | ~$0.05 | ~$0.30 | ~$2.80 |
| **Amazon SES** ($0.10 / 1,000 emails) | ~$0.50 *(or $0.00 in test)* | $5.00 | $47.50 |
| **Amazon CloudWatch** (Logs + 1 Alarm) | $0.00 *(Free Tier: 5 GB & 10 Alarms)* | $0.00 *(Free Tier)* | $0.50 |
| **Estimated Monthly Total** | **~$0.05 – $0.55 / month** | **~$5.30 / month** | **~$53.30 / month** |

### 2. Operational Cost Optimization Strategies
1. **Serverless Pay-per-Use:** Eliminates ~$15–$30/month of idle EC2 worker instances for PDF/email background jobs.
2. **Right-Sized Lambda Memory (`256 MB`):** Balances fast PDFKit rendering (~1.1s) with minimal GB-second billing.
3. **S3 Lifecycle Policy ([s3-lifecycle-invoices.json](/files/s3-lifecycle-invoices.json)):** Transitions invoices older than 90 days to `STANDARD_IA` (~45% savings) and >365 days to `GLACIER_IR` (~80% savings).
4. **SES Non-Retryable Guard (`isNonRetryableSesError`):** Prevents thousands of wasted Lambda invocations and CloudWatch log bytes from unverified Sandbox recipients.
5. **AWS Budgets & Post-Lab Cleanup:** Configure a $5 budget alert and follow [5.7 Resource Cleanup](../5.7-Cleanup/) when decommissioning.
