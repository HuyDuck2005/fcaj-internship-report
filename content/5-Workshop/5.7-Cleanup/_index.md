---
title: "Resource Cleanup"
date: 2026-11-28
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

## Complete Resource Cleanup

After completing the lab or final project defense, remove all unused resources to guarantee **$0 unintended charges**:

### 1. Automated Cleanup via AWS CLI & CloudFormation
```bash
# 1. Empty the invoice S3 bucket before deleting the stack
aws s3 rm s3://astralfood-invoices-722769295479/invoices/ --recursive --region ap-southeast-1

# 2. Delete CloudWatch Alarm & Log Group
aws cloudwatch delete-alarms --alarm-names astralfood-order-processor-errors --region ap-southeast-1
aws logs delete-log-group --log-group-name /aws/lambda/astralfood-order-processor --region ap-southeast-1

# 3. Delete the CloudFormation Stack (SQS, DLQ, S3, IAM Role, Lambda)
aws cloudformation delete-stack --stack-name astralfood-serverless-tv2 --region ap-southeast-1
```

### 2. Final Billing Verification
- Open **AWS Billing & Cost Management → Bills** and **AWS Budgets** to confirm zero running resources or unexpected charges.
