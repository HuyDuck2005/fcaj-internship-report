---
title: "Testing, CloudWatch & Troubleshooting"
date: 2026-11-28
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

## End-to-End Testing, CloudWatch Alarms & Troubleshooting

### 1. Live `COMPLETED` Order Verification & Demo Video
- **Live Production Web App:** <https://dl2uzojz50nh6.cloudfront.net>
- **Live Public Watermarked PDF Invoice (HTTP 200):** <https://astralfood-invoices-722769295479.s3.ap-southeast-1.amazonaws.com/invoices/INV-live-test-001.pdf>
- **Live Demo Video:** [Watch / Download AstralFood_Live_Demo_VuHuyDuc.mp4](/videos/AstralFood_Live_Demo_VuHuyDuc.mp4)

<video controls poster="/fcaj-internship-report/images/proposal/architecture-serverless.png" width="100%" style="max-width:860px;border-radius:10px;border:1px solid #d1d5db;margin:10px 0 16px 0;">
  <source src="/videos/AstralFood_Live_Demo_VuHuyDuc.mp4" type="video/mp4">
</video>

```bash
curl -I https://astralfood-invoices-722769295479.s3.ap-southeast-1.amazonaws.com/invoices/INV-live-test-001.pdf
# HTTP/1.1 200 OK | Content-Type: application/pdf | Content-Length: 6516
```
- Lambda processed `#live-test-001` in **~1.1s**, returning `{"statusCode": 200, "batchItemFailures": [], "processedCount": 1}` and delivering the live HTML email via `amazonses.com`.

![AstralFood Watermarked PDF Invoice](/images/proposal/invoice-watermark-preview.png)

### 2. Negative Testing (Unverified SES Sandbox Recipient)
- Invoking with `customer@gmail.com` logged `WARN [SES][SKIPPED]` in CloudWatch Logs and returned **`batchItemFailures: []`**, proving zero infinite SQS retries.

### 3. CloudWatch Alarm for Lambda Errors & DLQ Monitoring
```bash
aws cloudwatch put-metric-alarm   --alarm-name astralfood-order-processor-errors   --namespace AWS/Lambda   --metric-name Errors   --dimensions Name=FunctionName,Value=astralfood-order-processor   --statistic Sum --period 300 --threshold 1   --comparison-operator GreaterThanOrEqualToThreshold   --evaluation-periods 1 --region ap-southeast-1
```

### 4. Real-World Troubleshooting & Lessons Learned
| Issue Encountered | Root Cause | Resolution Applied |
| :--- | :--- | :--- |
| Two Lambdas on one SQS queue dropped either PDF or email | SQS Competing Consumers delivers each message to only one consumer | Consolidated into unified `astralfood-order-processor` with `Promise.allSettled`. |
| Opening S3 PDF invoice link returned **403 Forbidden** | S3 default Block Public Access denied anonymous `GetObject` | Kept ACLs blocked, applied scoped `PublicReadInvoicesOnly` on `invoices/*` → **HTTP 200**. |
| Infinite SQS retry loop for `customer@gmail.com` test orders | SES Sandbox `MessageRejected` was re-queued in `batchItemFailures` | Added `isNonRetryableSesError` guard logging `WARN [SES][SKIPPED]` & returning `batchItemFailures: []` (`4af2bcb`). |
