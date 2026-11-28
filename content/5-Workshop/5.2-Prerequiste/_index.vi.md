---
title: "Chuẩn bị & IAM Role"
date: 2026-11-27
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

## Chuẩn bị môi trường & Phân quyền IAM Least Privilege

### 1. Yêu cầu trước khi thực hành
- Tài khoản AWS đang hoạt động tại Region **`ap-southeast-1` (Singapore)** và **AWS CLI v2** đã cấu hình.
- Cài đặt **Node.js v22.x LTS**, **Docker** (tùy chọn cho Backend cục bộ) và clone kho mã nguồn: <https://github.com/KiroYHR/astral-food>.
- Tải sẵn bộ tệp hạ tầng: [astralfood-serverless-cfn.yaml](/files/astralfood-serverless-cfn.yaml) | [lambda-execution-role-policy.json](/files/lambda-execution-role-policy.json) | [Dockerfile](/files/Dockerfile) | [docker-compose.yml](/files/docker-compose.yml).

### 2. Tạo IAM Execution Role (`astralfood-order-processor-role`)
1. Chọn Trusted Entity: **AWS service → Lambda** và gắn Managed Policy `AWSLambdaBasicExecutionRole`.
2. Gắn Inline Policy tối thiểu (**Least Privilege**) gồm đúng 3 quyền cần thiết:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ConsumeOrderQueue",
      "Effect": "Allow",
      "Action": ["sqs:ReceiveMessage", "sqs:DeleteMessage", "sqs:GetQueueAttributes"],
      "Resource": "arn:aws:sqs:ap-southeast-1:722769295479:astralfood-orders-queue"
    },
    {
      "Sid": "UploadInvoicePdfOnly",
      "Effect": "Allow",
      "Action": ["s3:PutObject"],
      "Resource": "arn:aws:s3:::astralfood-invoices-722769295479/invoices/*"
    },
    {
      "Sid": "SendOrderNotificationEmail",
      "Effect": "Allow",
      "Action": ["ses:SendEmail", "ses:SendRawEmail"],
      "Resource": "*"
    }
  ]
}
```
