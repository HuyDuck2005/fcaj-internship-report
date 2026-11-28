---
title: "Prerequisites & IAM Role"
date: 2026-11-27
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

## Prerequisites & Least-Privilege IAM Execution Role

### 1. Requirements
- Active AWS account in Region **`ap-southeast-1` (Singapore)** with **AWS CLI v2** configured.
- **Node.js v22.x LTS**, **Docker** (optional for local Backend), and repository cloned from <https://github.com/KiroYHR/astral-food>.
- Download infrastructure templates: [astralfood-serverless-cfn.yaml](/files/astralfood-serverless-cfn.yaml) | [lambda-execution-role-policy.json](/files/lambda-execution-role-policy.json) | [Dockerfile](/files/Dockerfile) | [docker-compose.yml](/files/docker-compose.yml).

### 2. Create IAM Execution Role (`astralfood-order-processor-role`)
1. Trusted entity: **AWS service → Lambda**, attach `AWSLambdaBasicExecutionRole` for CloudWatch Logs.
2. Attach the least-privilege inline policy granting only SQS consume, `s3:PutObject` on `invoices/*`, and `ses:SendEmail`:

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
