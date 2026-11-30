---
title: "Kiá»ƒm thá»­, CloudWatch & Gá»¡ lá»—i"
date: 2026-11-28
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

## Kiá»ƒm thá»­ End-to-End, GiÃ¡m sÃ¡t CloudWatch Alarms & Troubleshooting

### 1. Kiá»ƒm chá»©ng thá»±c táº¿ Ä‘Æ¡n hoÃ n táº¥t (`COMPLETED`) & Video Demo
- **á»¨ng dá»¥ng Production:** <https://dl2uzojz50nh6.cloudfront.net>
- **HÃ³a Ä‘Æ¡n PDF sá»‘ng trÃªn S3 (HTTP 200):** <https://astralfood-invoices-722769295479.s3.ap-southeast-1.amazonaws.com/invoices/INV-live-test-001.pdf>
- **Video Demo thá»±c táº¿:** [Xem / Táº£i AstralFood_Live_Demo_VuHuyDuc.mp4](/videos/AstralFood_Live_Demo_VuHuyDuc.mp4)

<video controls poster="/images/proposal/architecture-serverless.png" width="100%" style="max-width:860px;border-radius:10px;border:1px solid #d1d5db;margin:10px 0 16px 0;">
  <source src="/videos/AstralFood_Live_Demo_VuHuyDuc.mp4" type="video/mp4">
</video>

```bash
curl -I https://astralfood-invoices-722769295479.s3.ap-southeast-1.amazonaws.com/invoices/INV-live-test-001.pdf
# HTTP/1.1 200 OK | Content-Type: application/pdf | Content-Length: 6516
```
- Lambda xá»­ lÃ½ Ä‘Æ¡n `#live-test-001` trong **~1,1 giÃ¢y**, tráº£ `{"statusCode": 200, "batchItemFailures": [], "processedCount": 1}` vÃ  gá»­i email HTML tháº­t qua `amazonses.com`.

![Máº«u hÃ³a Ä‘Æ¡n PDF Ä‘iá»‡n tá»­ AstralFood cÃ³ Watermark](/images/proposal/invoice-watermark-preview.png)

### 2. Kiá»ƒm thá»­ ká»‹ch báº£n lá»—i (Negative Testing â€“ SES Sandbox)
- Gá»­i sá»± kiá»‡n tá»›i email chÆ°a xÃ¡c minh (`customer@gmail.com`): Lambda nháº­n diá»‡n lá»—i cá»‘ Ä‘á»‹nh `MessageRejected`, ghi `WARN [SES][SKIPPED]` trÃªn CloudWatch Logs vÃ  tráº£ **`batchItemFailures: []`**, dá»«ng triá»‡t Ä‘á»ƒ vÃ²ng láº·p retry SQS.

### 3. Thiáº¿t láº­p CloudWatch Alarm giÃ¡m sÃ¡t lá»—i Lambda & DLQ
```bash
aws cloudwatch put-metric-alarm   --alarm-name astralfood-order-processor-errors   --namespace AWS/Lambda   --metric-name Errors   --dimensions Name=FunctionName,Value=astralfood-order-processor   --statistic Sum --period 300 --threshold 1   --comparison-operator GreaterThanOrEqualToThreshold   --evaluation-periods 1 --region ap-southeast-1
```

### 4. BÃ i há»c xá»­ lÃ½ sá»± cá»‘ thá»±c táº¿ (Troubleshooting & Lessons Learned)
| Sá»± cá»‘ thá»±c táº¿ Ä‘Ã£ gáº·p | NguyÃªn nhÃ¢n gá»‘c | CÃ¡ch Ä‘Ã£ kháº¯c phá»¥c |
| :--- | :--- | :--- |
| Hai Lambda gáº¯n chung 1 SQS lÃ m máº¥t hÃ³a Ä‘Æ¡n hoáº·c máº¥t email | CÆ¡ cháº¿ Competing Consumers cá»§a SQS chá»‰ giao má»—i message cho 1 consumer | Há»£p nháº¥t thÃ nh 1 Lambda `astralfood-order-processor` cháº¡y `Promise.allSettled`. |
| Má»Ÿ link hÃ³a Ä‘Æ¡n PDF trÃªn trÃ¬nh duyá»‡t bá»‹ **403 Forbidden** | S3 bucket máº·c Ä‘á»‹nh báº­t Block Public Access cháº·n má»i GET áº©n danh | Giá»¯ khÃ³a ACL, gáº¯n Bucket Policy `PublicReadInvoicesOnly` riÃªng trÃªn `invoices/*` â†’ **HTTP 200**. |
| SQS retry vÃ´ háº¡n vá»›i Ä‘Æ¡n thá»­ nghiá»‡m dÃ¹ng `customer@gmail.com` | SES Sandbox tráº£ `MessageRejected`, bá»‹ Ä‘áº©y láº¡i vÃ o `batchItemFailures` | Bá»• sung `isNonRetryableSesError` ghi `WARN [SES][SKIPPED]` & tráº£ `batchItemFailures: []` (commit `4af2bcb`). |
