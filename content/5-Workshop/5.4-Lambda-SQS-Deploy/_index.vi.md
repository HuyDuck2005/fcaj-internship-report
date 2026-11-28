---
title: "Deploy Lambda & SQS Trigger"
date: 2026-11-27
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

## Triển khai Unified AWS Lambda & Gắn SQS Trigger

### 1. Logic cốt lõi trong `index.js` (`Promise.allSettled` + `ReportBatchItemFailures`)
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

### 2. Kiểm thử đơn vị cục bộ trước khi deploy
```powershell
cd astral-food/lambda-workers/order-processor
npm install
npm test
```
Kết quả đạt **5/5 unit test PASS** (kiểm chứng `ORDER_CREATED`, `PREPARING`, `COMPLETED`, chống XSS, lỗi độc lập `Promise.allSettled` và bỏ qua `MessageRejected`).

### 3. Triển khai bằng CloudFormation hoặc Script `deploy-aws.ps1`
- **Cách 1 – CloudFormation (IaC):** Tải [astralfood-serverless-cfn.yaml](/files/astralfood-serverless-cfn.yaml) và chạy:
```bash
aws cloudformation deploy   --template-file astralfood-serverless-cfn.yaml   --stack-name astralfood-serverless-tv2   --capabilities CAPABILITY_NAMED_IAM   --region ap-southeast-1
```
- **Cách 2 – PowerShell Script ([tải deploy-aws.ps1](/files/deploy-aws.ps1)):**
```powershell
cd astral-food/lambda-workers
.\deploy-aws.ps1 -Region ap-southeast-1 -SenderEmail vuhuyduc1234dn@gmail.com
```
- Cấu hình triển khai: Runtime **Node.js 22.x**, Memory **256 MB**, Timeout **30s**, SQS Trigger `astralfood-orders-queue` (Batch size `10`, bật **Report batch item failures**).
