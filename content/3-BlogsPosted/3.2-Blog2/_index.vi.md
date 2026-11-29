---
title: "Bài viết 2: Deploy AWS & S3 Public Read"
date: 2026-11-27
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

## Triển khai tự động AWS Lambda, IAM Least Privilege và S3 Public Read chỉ cho `invoices/*`

Để đảm bảo mọi thành viên trong nhóm đều có thể triển khai đồng nhất trên vùng **AWS `ap-southeast-1`**, em đã chuẩn hóa kịch bản PowerShell `lambda-workers/deploy-aws.ps1` và tài liệu `lambda-workers/README.md`.

### Các điểm bảo mật trọng tâm
- **IAM Execution Role tối thiểu (`astralfood-order-processor-role`):** Chỉ cấp 3 nhóm quyền cần thiết (`sqs:ReceiveMessage/DeleteMessage/GetQueueAttributes`, `s3:PutObject` trên `invoices/*`, `ses:SendEmail`), không lưu cứng Access Key trong Lambda.
- **Mở S3 Public Read có kiểm soát:** Giữ khóa toàn bộ ACL (`BlockPublicAcls=true`, `IgnorePublicAcls=true`), chỉ mở Bucket Policy `PublicReadInvoicesOnly` cho phép `s3:GetObject` duy nhất trên `arn:aws:s3:::astralfood-invoices-<account-id>/invoices/*` — giúp khách hàng mở link hóa đơn PDF đạt **HTTP 200** mà không lộ toàn bộ bucket.

- **Tài liệu & kịch bản gốc:** `lambda-workers/README.md` và `lambda-workers/deploy-aws.ps1` tại <https://github.com/KiroYHR/astral-food>
