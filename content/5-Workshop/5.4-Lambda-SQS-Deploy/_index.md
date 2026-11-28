---
title: "Deploy Lambda & SQS Trigger"
date: 2026-11-27
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

## Deploy Unified AWS Lambda & Attach SQS Trigger

### 1. Core Handler Pattern (`index.js`: `Promise.allSettled` + `ReportBatchItemFailures`)
```javascript
const [invoiceResult, emailResult] = await Promise.allSettled([
  shouldGenerateInvoice ? generateAndUploadInvoice(order) : Promise.resolve(null),
  sendOrderStatusEmail(order),
]);

if (emailResult.status === "rejected" && isNonRetryableSesError(emailResult.reason)) {
  console.warn(`[SES][SKIPPED] Non-retryable Sandbox rejection for order ${order.orderId}`);
} else if (invoiceResult.status === "rejected" || emailResult.status === "rejected") {
  batchItemFailures.push({ itemIdentifier: record.messageId });
}
```

### 2. Run Local Unit Tests
```powershell
cd astral-food/lambda-workers/order-processor
npm install
npm test
```
All **5/5 unit tests PASS**, covering `ORDER_CREATED`, `PREPARING`, `COMPLETED`, XSS escaping, `Promise.allSettled` isolation, and SES `MessageRejected` skipping.

### 3. Deploy via CloudFormation or `deploy-aws.ps1`
- **Option 1 – CloudFormation (IaC):** Download [astralfood-serverless-cfn.yaml](/files/astralfood-serverless-cfn.yaml) and run:
```bash
aws cloudformation deploy   --template-file astralfood-serverless-cfn.yaml   --stack-name astralfood-serverless-tv2   --capabilities CAPABILITY_NAMED_IAM   --region ap-southeast-1
```
- **Option 2 – PowerShell Script ([download deploy-aws.ps1](/files/deploy-aws.ps1)):**
```powershell
cd astral-food/lambda-workers
.\deploy-aws.ps1 -Region ap-southeast-1 -SenderEmail vuhuyduc1234dn@gmail.com
```
- Runtime configuration: **Node.js 22.x**, `256 MB`, `30s`, SQS Trigger `astralfood-orders-queue` (Batch size `10`, **Report batch item failures** enabled).
