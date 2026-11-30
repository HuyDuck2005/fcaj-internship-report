---
title: "Workshop"
date: 2026-11-28
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## Personal Workshop: Event-Driven Order Processing & Watermarked PDF Invoicing on AWS Serverless

### Overview & Real-World Value
This workshop is an **original, end-to-end personal implementation** designed, coded, tested, and deployed live on **AWS `ap-southeast-1` (Singapore)** for the **AstralFood** platform (zero copied template lab content). It orchestrates **6 AWS services** (**Amazon SQS + DLQ, AWS Lambda Node.js 22.x, Amazon S3, Amazon SES, Amazon CloudWatch, and AWS IAM Least Privilege**) to solve real e-commerce post-order bottlenecks:
- **Asynchronous Decoupling:** Order API responds in `< 50ms` after committing the ACID database transaction and enqueueing to `astralfood-orders-queue`.
- **Parallel Isolated Execution:** A single unified AWS Lambda (`astralfood-order-processor`) runs watermarked Solar Starburst PDF generation (S3) and 6-state XSS-safe HTML email delivery (SES) concurrently via `Promise.allSettled` + `ReportBatchItemFailures`.
- **Smart Fault Tolerance & Cost Control:** Skips permanent SES Sandbox `MessageRejected` errors to stop infinite retries, applies S3 Lifecycle tiering, and monitors health via CloudWatch Alarms.

### Live Production Demo & Video Proof
- **Live Web App (CloudFront):** <https://dl2uzojz50nh6.cloudfront.net>
- **Live Watermarked PDF Invoice on S3 (HTTP 200, 6,516 bytes):** <https://astralfood-invoices-722769295479.s3.ap-southeast-1.amazonaws.com/invoices/INV-live-test-001.pdf>
- **Source Code:** <https://github.com/KiroYHR/astral-food/tree/main/lambda-workers/order-processor>
- **Live Demo Recording (MP4):** [Download Demo Video](/videos/AstralFood_Live_Demo_VuHuyDuc.mp4)

<video controls poster="/fcaj-internship-report/images/proposal/architecture-serverless.png" width="100%" style="max-width:860px;border-radius:10px;border:1px solid #d1d5db;margin:10px 0 18px 0;">
  <source src="/videos/AstralFood_Live_Demo_VuHuyDuc.mp4" type="video/mp4">
  Your browser does not support inline video playback. Please download the MP4 above.
</video>

### Downloadable Attachments & IaC Files
| Attachment | Description | Download |
| :--- | :--- | :---: |
| `astralfood-architecture.xml` | Official draw.io AWS Architecture XML (AWS4 Icons) | [Download XML](/files/astralfood-architecture.xml) |
| `astralfood-serverless-cfn.yaml` | AWS CloudFormation Template (SQS + DLQ + S3 + IAM Role + Lambda) | [Download YAML](/files/astralfood-serverless-cfn.yaml) |
| `deploy-aws.ps1` | PowerShell automation script deploying Lambda to `ap-southeast-1` | [Download Script](/files/deploy-aws.ps1) |
| `Dockerfile` & `docker-compose.yml` | Backend Node.js/TypeScript + Prisma & PostgreSQL 15 containers | [Dockerfile](/files/Dockerfile) / [Compose](/files/docker-compose.yml) |
| `s3-public-read-invoices-policy.json` | Scoped S3 Bucket Policy (`PublicReadInvoicesOnly` on `invoices/*`) | [Download JSON](/files/s3-public-read-invoices-policy.json) |
| `s3-lifecycle-invoices.json` | S3 Lifecycle Policy transitioning old PDFs to Standard-IA & Glacier IR | [Download JSON](/files/s3-lifecycle-invoices.json) |
| `lambda-execution-role-policy.json` | Least-Privilege IAM Inline Policy for Lambda Execution Role | [Download JSON](/files/lambda-execution-role-policy.json) |

### Workshop Contents
1. [Architecture Overview & AWS Well-Architected](5.1-Workshop-overview/)
2. [Prerequisites & IAM Least Privilege](5.2-Prerequiste/)
3. [Amazon S3 (Scoped Public Read + Lifecycle) & Amazon SES Setup](5.3-S3-SES-Setup/)
4. [Deploy Unified AWS Lambda, SQS Trigger & DLQ](5.4-Lambda-SQS-Deploy/)
5. [E2E Testing, CloudWatch Alarms & Troubleshooting](5.5-Testing-Observability/)
6. [Cost Estimation & Optimization (AWS Pricing Calculator)](5.6-Cost-Optimization/)
7. [Resource Cleanup](5.7-Cleanup/)
