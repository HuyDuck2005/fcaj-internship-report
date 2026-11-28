---
title: "Cấu hình S3 & Amazon SES"
date: 2026-11-28
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

## Cấu hình Amazon S3 (Public Read + Lifecycle) & Amazon SES

### 1. Tạo S3 Bucket hóa đơn & mở Public Read có kiểm soát (`invoices/*`)
- Tạo bucket `astralfood-invoices-722769295479` tại `ap-southeast-1`.
- Trong **Permissions → Block public access**: giữ khóa 2 mục ACL, tắt 2 mục chặn Bucket Policy.
- Áp dụng **Bucket Policy (`PublicReadInvoicesOnly`)** ([tải JSON](/files/s3-public-read-invoices-policy.json)):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadInvoicesOnly",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::astralfood-invoices-722769295479/invoices/*"
    }
  ]
}
```

### 2. Cấu hình S3 Lifecycle Policy tối ưu chi phí lưu trữ
Tự động chuyển hóa đơn cũ sang **S3 Standard-IA** sau 90 ngày và **S3 Glacier Instant Retrieval** sau 365 ngày ([tải JSON](/files/s3-lifecycle-invoices.json)):
```bash
aws s3api put-bucket-lifecycle-configuration   --bucket astralfood-invoices-722769295479   --lifecycle-configuration file://s3-lifecycle-invoices.json   --region ap-southeast-1
```

### 3. Xác minh Email trên Amazon SES (`ap-southeast-1`)
```bash
aws ses verify-email-identity   --email-address vuhuyduc1234dn@gmail.com   --region ap-southeast-1
```
Mở hộp thư Gmail và bấm liên kết xác nhận từ AWS để chuyển sang trạng thái **Verified**.
