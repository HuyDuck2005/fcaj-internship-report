---
title: "Dọn dẹp tài nguyên"
date: 2026-11-28
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

## Dọn dẹp tài nguyên triệt để (Clean-up)

Sau khi hoàn tất thực hành, kiểm thử hoặc nghiệm thu để bảo đảm **0 USD chi phí phát sinh ngoài ý muốn**:

### 1. Xóa tự động bằng AWS CLI & CloudFormation
```bash
# 1. Làm trống S3 bucket hóa đơn trước khi xóa stack
aws s3 rm s3://astralfood-invoices-722769295479/invoices/ --recursive --region ap-southeast-1

# 2. Xóa CloudWatch Alarm & Log Group
aws cloudwatch delete-alarms --alarm-names astralfood-order-processor-errors --region ap-southeast-1
aws logs delete-log-group --log-group-name /aws/lambda/astralfood-order-processor --region ap-southeast-1

# 3. Xóa toàn bộ CloudFormation Stack (SQS, DLQ, S3, IAM Role, Lambda)
aws cloudformation delete-stack --stack-name astralfood-serverless-tv2 --region ap-southeast-1
```

### 2. Kiểm tra đối soát cuối cùng
- Mở **AWS Billing & Cost Management → Bills** và **AWS Budgets** để xác nhận không còn tài nguyên nào chạy nền hoặc tính phí.
