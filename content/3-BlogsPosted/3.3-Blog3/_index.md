---
title: "Article 3: SES Sandbox Fix & Watermark PDF"
date: 2026-11-27
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

## Stopping Amazon SES Sandbox Retry Loops (`MessageRejected`) & Generating Watermarked PDF Invoices with PDFKit

### 1. Separating Permanent vs. Transient Errors from CloudWatch Logs
In SES Sandbox mode, unverified recipients like `customer@gmail.com` trigger `MessageRejected`. Returning these in `batchItemFailures` causes infinite SQS retry loops. Adding `isNonRetryableSesError(err)` logs `[SES][SKIPPED]` and returns `batchItemFailures: []`, while transient errors still retry cleanly.

### 2. Lightweight Vector Watermark PDF Invoices on AWS Lambda
Using pure **PDFKit** vector primitives (`invoiceService.js`), each invoice renders a Solar Starburst gradient header, vector starburst emblem, zebra-striped table, digital `PAID / COMPLETED` stamp, and diagonal `ASTRALFOOD` watermark (~6.5 KB per PDF).

![AstralFood Watermarked PDF Invoice](/images/proposal/invoice-watermark-preview.png)

- **Source:** `lambda-workers/order-processor/` at <https://github.com/KiroYHR/astral-food>
