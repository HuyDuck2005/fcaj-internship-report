---
title: "Proposal"
date: 2026-11-27
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

## AstralFood – Cloud-Native Order Management & AWS Serverless E-Invoice Platform

## 1. Executive Summary
**AstralFood** is a multi-channel food ordering and e-commerce platform deployed on **AWS Singapore (`ap-southeast-1`)** serving Customers, Merchants, and Admins. Member 2 owns the ACID Order Engine (PostgreSQL/Prisma), real-time Store Analytics, and the event-driven serverless post-order pipeline (**1 Amazon SQS Queue → 1 Unified AWS Lambda running `Promise.allSettled` → Amazon S3 Watermarked PDF Invoice & Amazon SES Email Notification**).

## 2. Problem Statement
### Current Challenges
- Generating PDF invoices and sending emails synchronously inside `POST /api/v1/orders` causes 2–4s latency and peak-hour timeouts.
- Attaching two separate Lambda functions to one SQS Queue causes competing-consumer conflicts, dropping either PDFs or emails.
- Without scoped S3 Public Read on `invoices/*`, invoice URLs fail with `403 Forbidden`; unverified recipients in Amazon SES Sandbox throw `MessageRejected`, causing infinite SQS retry loops if treated as transient failures.

### Proposed Solution
- **Decouple with Amazon SQS (`astralfood-orders-queue`):** Validate JWT, compute server-side pricing inside `prisma.$transaction`, enqueue `ORDER_CREATED` (`< 50ms`), and respond immediately with HTTP 201.
- **Unify into 1 AWS Lambda (`astralfood-order-processor`, Node.js 22.x):** Execute `processInvoice` and `processNotification` concurrently with `Promise.allSettled` and `ReportBatchItemFailures`.
- **Branded Watermark PDF on S3 & Resilient SES:** Generate A4 Solar Starburst PDF invoices with diagonal watermark & digital stamp stored at `astralfood-invoices-<account-id>/invoices/INV-{orderId}.pdf` (scoped `PublicReadInvoicesOnly` policy on `invoices/*` with ACLs blocked); send XSS-safe 6-status HTML emails via SES and skip non-retryable `MessageRejected` errors via `isNonRetryableSesError`.

### Benefits & ROI
- Sub-50ms order API response, strict ACID financial integrity, 100% automated invoicing and notifications, and near-zero monthly cost (**~$0.05 – $0.55/month** within AWS Free Tier & 200 USD FCAJ credit).

## 3. Solution Architecture

*(Download the editable **draw.io XML** diagram using official AWS4 icons: [astralfood-architecture.xml](/files/astralfood-architecture.xml))*

![Order Engine & AWS Event-Driven Serverless Architecture](/images/proposal/architecture-serverless.png)

![Order Status Lifecycle & Amazon SQS Triggers](/images/proposal/order-lifecycle.png)

![AstralFood Branded Watermark PDF Invoice Sample](/images/proposal/invoice-watermark-preview.png)

### AWS Services Used
- **Amazon CloudFront & S3 Static Web:** HTTPS delivery for React/Vite frontend (`https://dl2uzojz50nh6.cloudfront.net`).
- **Amazon EC2 & RDS PostgreSQL:** Hosts Express/TypeScript/Prisma Backend Core API and 6 relational tables.
- **Amazon SQS (`astralfood-orders-queue`):** Buffers `ORDER_CREATED` and `ORDER_STATUS_UPDATED` events with `ReportBatchItemFailures`.
- **AWS Lambda (`astralfood-order-processor`):** Unified Node.js 22.x worker (`256 MB`, `30s`) running parallel PDF generation & SES email delivery.
- **Amazon S3 (`astralfood-invoices-<account-id>`):** Stores PDFs under `invoices/` with scoped `s3:GetObject` public read.
- **Amazon SES, IAM & CloudWatch Logs:** Verified SES identity (`vuhuyduc1234dn@gmail.com`), least-privilege Execution Role (`astralfood-order-processor-role`), and live CloudWatch logging.

## 4. Technical Implementation & Roadmap
- **Month 1 (21/09 – 17/10/2026):** Core AWS Labs (IAM, S3, EC2, VPC, RDS, CloudWatch, Lambda) & 200 USD credit.
- **Month 2 (19/10 – 14/11/2026):** Serverless/Scaling/IaC Labs & AstralFood kickoff (27/10).
- **Month 3 (16/11 – 21/12/2026):** ACID Order Engine & Analytics (`15/15` API tests PASS), Unified Lambda (`5/5` unit tests PASS), PR #12 merged, live AWS deployment (25/11), S3 Public Read HTTP 200 + SES `MessageRejected` fix + Watermark PDF upgrade (27/11, commit `f3a2641`).

## 5. Budget Estimation (`ap-southeast-1`)

| AWS Service | Estimated Usage | Monthly Cost |
| :--- | :--- | :--- |
| AWS Lambda | 5,000 invocations/mo, 256 MB, ~1.1s | $0.00 (Free Tier) |
| Amazon SQS | 10,000 requests/mo | $0.00 (Free Tier) |
| Amazon S3 (Invoices) | ~1 GB PDFs + 5,000 PUT/GET | ~$0.05/mo |
| Amazon SES | 5,000 emails/mo | $0.00 – $0.50/mo |
| Amazon CloudWatch Logs | < 0.5 GB/mo | $0.00 (Free Tier) |
| **Total TV2 Serverless** | Internship / Demo scale | **~$0.05 – $0.55/mo** |

## 6. Risk Assessment & Actual Results
- Eliminated SES Sandbox retry loops (`batchItemFailures: []` verified live), resolved S3 `403 Forbidden` (public PDF verified HTTP 200, 6,516 bytes), enforced `.gitignore` secret hygiene and IAM Execution Role least privilege.
- Repository: <https://github.com/KiroYHR/astral-food>
