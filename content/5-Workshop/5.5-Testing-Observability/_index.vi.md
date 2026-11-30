---
title: "Kiểm thử, CloudWatch & Gỡ lỗi"
date: 2026-11-28
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

## Kiểm thử End-to-End, Giám sát CloudWatch Alarms & Troubleshooting

### 1. Kiểm chứng thực tế đơn hoàn tất (`COMPLETED`) & Video Demo
- **Ứng dụng Production:** <https://dl2uzojz50nh6.cloudfront.net>
- **Hóa đơn PDF sống trên S3 (HTTP 200):** <https://astralfood-invoices-722769295479.s3.ap-southeast-1.amazonaws.com/invoices/INV-live-test-001.pdf>
- **Video Demo thực tế:** [Xem / Tải AstralFood_Live_Demo_VuHuyDuc.mp4](/videos/AstralFood_Live_Demo_VuHuyDuc.mp4)

<video controls poster="/fcaj-internship-report/images/proposal/architecture-serverless.png" width="100%" style="max-width:860px;border-radius:10px;border:1px solid #d1d5db;margin:10px 0 16px 0;">
  <source src="/videos/AstralFood_Live_Demo_VuHuyDuc.mp4" type="video/mp4">
</video>

```bash
curl -I https://astralfood-invoices-722769295479.s3.ap-southeast-1.amazonaws.com/invoices/INV-live-test-001.pdf
# HTTP/1.1 200 OK | Content-Type: application/pdf | Content-Length: 6516
```
- Lambda xử lý đơn `#live-test-001` trong **~1,1 giây**, trả `{"statusCode": 200, "batchItemFailures": [], "processedCount": 1}` và gửi email HTML thật qua `amazonses.com`.

![Mẫu hóa đơn PDF điện tử AstralFood có Watermark](/images/proposal/invoice-watermark-preview.png)

### 2. Kiểm thử kịch bản lỗi (Negative Testing – SES Sandbox)
- Gửi sự kiện tới email chưa xác minh (`customer@gmail.com`): Lambda nhận diện lỗi cố định `MessageRejected`, ghi `WARN [SES][SKIPPED]` trên CloudWatch Logs và trả **`batchItemFailures: []`**, dừng triệt để vòng lặp retry SQS.

### 3. Thiết lập CloudWatch Alarm giám sát lỗi Lambda & DLQ
```bash
aws cloudwatch put-metric-alarm   --alarm-name astralfood-order-processor-errors   --namespace AWS/Lambda   --metric-name Errors   --dimensions Name=FunctionName,Value=astralfood-order-processor   --statistic Sum --period 300 --threshold 1   --comparison-operator GreaterThanOrEqualToThreshold   --evaluation-periods 1 --region ap-southeast-1
```

### 4. Bài học xử lý sự cố thực tế (Troubleshooting & Lessons Learned)
| Sự cố thực tế đã gặp | Nguyên nhân gốc | Cách đã khắc phục |
| :--- | :--- | :--- |
| Hai Lambda gắn chung 1 SQS làm mất hóa đơn hoặc mất email | Cơ chế Competing Consumers của SQS chỉ giao mỗi message cho 1 consumer | Hợp nhất thành 1 Lambda `astralfood-order-processor` chạy `Promise.allSettled`. |
| Mở link hóa đơn PDF trên trình duyệt bị **403 Forbidden** | S3 bucket mặc định bật Block Public Access chặn mọi GET ẩn danh | Giữ khóa ACL, gắn Bucket Policy `PublicReadInvoicesOnly` riêng trên `invoices/*` → **HTTP 200**. |
| SQS retry vô hạn với đơn thử nghiệm dùng `customer@gmail.com` | SES Sandbox trả `MessageRejected`, bị đẩy lại vào `batchItemFailures` | Bổ sung `isNonRetryableSesError` ghi `WARN [SES][SKIPPED]` & trả `batchItemFailures: []` (commit `4af2bcb`). |
