---
title: "Architecture Overview"
date: 2026-11-28
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

## Architecture Overview & AWS Well-Architected Alignment

### 1. AWS Architecture Diagram
*(Download editable draw.io AWS4 XML diagram: [astralfood-architecture.xml](/files/astralfood-architecture.xml))*

![Order Engine & AWS Serverless Architecture](/images/proposal/architecture-serverless.png)

### 2. Order Lifecycle & Data Flow
![AstralFood 6-State Order Lifecycle](/images/proposal/order-lifecycle.png)

### 3. AWS Service Selection Rationale
| AWS Service | Role in Workshop | Selection Rationale |
| :--- | :--- | :--- |
| **Amazon SQS (+ DLQ)** | Decoupling queue & Dead-Letter Queue (`maxReceiveCount=3`) | Keeps Order API `< 50ms`, absorbs traffic spikes, isolates poison-pill messages cleanly. |
| **AWS Lambda (Node.js 22.x)** | Unified worker `astralfood-order-processor` (256 MB, 30s) | Pay-per-millisecond Serverless compute; single consumer avoids Competing Consumers conflicts. |
| **Amazon S3** | Watermarked PDF invoice storage (`invoices/INV-*.pdf`) | 11 nines durability, scoped `PublicReadInvoicesOnly` policy, Lifecycle tiering for cost savings. |
| **Amazon SES** | 6-state transactional HTML email delivery | Native AWS SDK v3 integration, high deliverability, $0.10 per 1,000 emails. |
| **AWS IAM** | Role `astralfood-order-processor-role` | Strict **Least Privilege** with temporary credentials (zero hardcoded keys). |
| **Amazon CloudWatch** | Logs, metrics & Alarms | Tracks ~1.1s execution latency and alerts on Lambda errors or DLQ depth. |

### 4. AWS Well-Architected Framework Alignment
1. **Operational Excellence:** Repeatable IaC ([astralfood-serverless-cfn.yaml](/files/astralfood-serverless-cfn.yaml)) + `deploy-aws.ps1`, automated `5/5 PASS` unit tests.
2. **Security:** Least-Privilege IAM, S3 ACLs locked ON, zero hardcoded credentials, `escapeHtml` XSS prevention.
3. **Reliability:** `Promise.allSettled` branch isolation, `ReportBatchItemFailures` partial retries, DLQ + SES `MessageRejected` guard.
4. **Performance Efficiency:** Sub-50ms API response via async SQS; tuned `256 MB` Lambda completing in ~1.1s.
5. **Cost Optimization:** AWS Free Tier alignment, Serverless pay-per-use, and S3 Lifecycle rules.
6. **Sustainability:** Zero idle compute servers for asynchronous document & notification workloads.
