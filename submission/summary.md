# AstralFood – Cloud-Native Food Ordering & Event-Driven Serverless Order Processing on AWS

- **Team Name (Registered on FCAJ Portal):** `GDTW`
- **Project:** AstralFood (AWS `ap-southeast-1` – Singapore)
- **Team Members (3):**
  - **Vũ Huy Đức** *(Group Leader / Member 2 – TV2: Order Engine, Analytics & AWS Serverless Pipeline)* — MSSV: `2302700303`, Email: `vuhuyduc1234dn@gmail.com`
  - **Trần Lê Gia Huy** *(Member 1 – TV1: Core Backend EC2, RDS PostgreSQL, CloudFront HTTPS & AWS WAF)* — MSSV: `2302700324`
  - **Hà Quang Huy** *(Member 3 – TV3: Multi-Tenant Frontend React, S3/CloudFront CDN & Media Presigned URL)* — MSSV: `2302700150`
- **Live Workshop & Report (Bilingual EN/VI):** https://huyduck2005.github.io/fcaj-internship-report/
- **Live Production Web App (Frontend CloudFront):** https://dl2uzojz50nh6.cloudfront.net
- **Live Backend API (CloudFront + AWS WAF):** https://d2mihrc22u6swg.cloudfront.net/api/v1
- **Live Video Demo (5m12s Walkthrough):** https://huyduck2005.github.io/fcaj-internship-report/videos/AstralFood_Live_Demo_VuHuyDuc.mp4
- **Source Code Repository:** https://github.com/KiroYHR/astral-food

---

## Problem Statement

In modern multi-tenant food delivery and e-commerce platforms, executing synchronous post-order tasks (generating A4 PDF invoices and sending transactional HTML emails) inside the main checkout API creates four critical engineering challenges:

1. **Checkout Latency & Request Timeouts:** Generating PDF files and waiting on SMTP/email gateways inside `POST /api/v1/orders` slows checkout responses to 2–5 seconds and risks timeout failures during lunch/dinner traffic spikes.
2. **Competing Consumers Conflict on Amazon SQS:** Attaching two separate AWS Lambda functions (one for PDF invoicing and one for email notifications) to the same Standard SQS queue causes messages to be delivered to only one consumer at random—resulting in orders missing either their invoice PDF or confirmation email.
3. **Infinite Retry Loops in Amazon SES Sandbox:** When testing or operating with unverified recipient emails under SES Sandbox, SES returns a permanent `MessageRejected` error. Returning this message to SQS `batchItemFailures` triggers endless retries, inflating Lambda invocations and CloudWatch Logs costs.
4. **Pricing Integrity, Storage Security & Student Cloud Budgets:** Accepting client-submitted `totalAmount` risks price tampering; exposing an entire S3 bucket or enabling public ACLs risks data leaks; and running a dedicated 24/7 EC2 background worker wastes $15–$30/month for student/startup workloads.

---

## Proposed Solution

We designed and deployed a **Hybrid Core + Event-Driven Serverless Architecture** on **AWS `ap-southeast-1` (Singapore)** adhering strictly to the **AWS Well-Architected Framework**:

- **Multi-Tenant Frontend CDN & Direct S3 Media Upload (React 19 + S3 + CloudFront – TV3):** Hosts the Customer/Merchant/Admin SPA on Amazon S3 behind a dedicated CloudFront distribution with Custom Error Responses (`403`/`404` → `/index.html` `200 OK`) and `/*` cache invalidation. Replaces Base64 (+33% bloat) with JWT-authenticated **S3 Presigned URLs** (`HTTP PUT` with scoped CORS & `Content-Type` matching), synchronous Zustand auth hydration, and `SesVerificationBanner` polling for SES Sandbox UX.
- **Edge HTTPS & WAF Protection (Amazon CloudFront Custom Origin + AWS WAF – TV1 & TV3):** Wraps the Node.js/Express EC2 backend (port `8000` on `d2mihrc22u6swg.cloudfront.net`) with HTTPS using `Managed-CachingDisabled` + `Managed-AllViewer` and **AWS WAF Core Protections (Free Plan $0)**, preserving JWT `Authorization` & CORS `OPTIONS` while eliminating Mixed Content without an $18.4/mo ALB.
- **Core Transactional API (Default VPC + EC2 `t3.micro` + Amazon RDS PostgreSQL 18.3):** Runs Node.js/Express (`:8000`, PM2) and `db.t4g.micro` (Single-AZ, mandatory SSL, 7 normalized tables) inside Default VPC protected by `astralfood-ec2-sg` (`:8000`, `:22`) and `astralfood-rds-sg` (`:5432`). Handles `POST /api/v1/orders` and `PATCH /api/v1/orders/:id/status` inside an atomic `prisma.$transaction` (re-querying product prices from PostgreSQL, validating store ownership & vouchers, and committing `orders` + `order_items` atomically in `< 50 ms`). Also integrates external **Google Gemini AI API (`v1beta`)** with `flash-lite → flash` cascade and Vietnamese fallback for merchant menu assistance.
- **Asynchronous Decoupling (Amazon SQS):** `astralfood-orders-queue` buffers `ORDER_CREATED` and `ORDER_STATUS_UPDATED` events immediately after database commit, absorbing peak traffic spikes.
- **Unified Serverless Consumer (AWS Lambda – Node.js 22.x, 256 MB, 30s):** Consolidated into a single Lambda function (`astralfood-order-processor`) using `Promise.allSettled([processInvoice, processNotification])` to eliminate SQS Competing Consumers conflicts, paired with `ReportBatchItemFailures` so only transient failures are retried.
- **Lightweight Watermarked PDF Invoicing & Scoped S3 Security (Amazon S3):** Uses pure Node.js `PDFKit` (~6.5 KB A4 PDF with diagonal `ASTRALFOOD` watermark & `PAID / COMPLETED` stamp, ~1.1s/order) instead of heavy headless Chromium. Blocks 100% of bucket ACLs (`BlockPublicAcls`, `IgnorePublicAcls`) and attaches a narrowly scoped Bucket Policy (`PublicReadInvoicesOnly`) permitting `s3:GetObject` strictly on `invoices/*` (HTTP 200).
- **XSS-Safe Transactional Emails & Sandbox Guard (Amazon SES):** Sanitizes all dynamic order fields via `escapeHtml()` across 6 order statuses and classifies permanent `MessageRejected` errors via `isNonRetryableSesError` to log `WARN [SES][SKIPPED]` and return `batchItemFailures: []`, stopping infinite retry loops.
- **Least-Privilege IAM & Observability (AWS IAM + Amazon CloudWatch):** Dedicated Execution Role (`astralfood-order-processor-role`) scoped strictly to SQS consume (`ReceiveMessage`, `DeleteMessage`, `GetQueueAttributes`), S3 `PutObject` on `invoices/*`, and SES `SendEmail`, with zero hardcoded credentials and full CloudWatch execution logs (`/aws/lambda/astralfood-order-processor`).
- **Production Roadmap (IaC Recommendations in `astralfood-serverless-cfn.yaml`):** Planned upgrades when scaling beyond student Free Tier include SQS Dead-Letter Queue (`maxReceiveCount = 3`, `VisibilityTimeout = 180s`), Private Subnet + ALB/ACM, `X-Origin-Verify` header validation, SES Production Access, S3 Lifecycle policies (`90d Standard-IA`, `365d Glacier IR`), and CloudWatch Error/DLQ Alarms.

---

## End-to-End Workflow

1. **SPA Delivery, Auth & SES Auto-Verify (`① HTTPS SPA`):** Customer, Merchant, or Admin loads the React 19 + TypeScript SPA via Frontend CloudFront (`https://dl2uzojz50nh6.cloudfront.net` → S3 Static Website Hosting). On `POST /auth/register`, EC2 triggers `VerifyEmailIdentityCommand`, polls `GetIdentityVerificationAttributes`, and sends a deduplicated Welcome Email via Amazon SES once verified.
2. **Direct Media Upload (`⑤ Direct Presigned PUT`):** Merchants request a short-lived (300s) JWT-authenticated S3 Presigned URL from EC2 and upload product images directly from the browser to the S3 Media bucket (`ap-southeast-1`) via CORS-scoped `HTTP PUT`, bypassing EC2 bandwidth.
3. **Order Placement (`② HTTPS API + JWT` → `③ HTTP :8000`):** Customer submits cart items (`productId`, `quantity`, `deliveryAddress`, optional voucher code) through Backend CloudFront + AWS WAF Free Plan (`d2mihrc22u6swg.cloudfront.net`) to Express on EC2 (`astralfood-ec2-sg`).
4. **ACID Persistence (EC2 → Amazon RDS PostgreSQL 18.3 via SSL):** Backend validates JWT and input, fetches authoritative product prices from PostgreSQL (`astralfood-rds-sg :5432`), applies valid discounts, and writes `orders` + `order_items` inside `prisma.$transaction` (auto-rollback on any error).
5. **Async Event Dispatch (`④ Enqueue Order Event` → Amazon SQS):** Backend publishes an `ORDER_CREATED` JSON payload to `astralfood-orders-queue` and immediately returns `HTTP 201 Created` (`< 50 ms`) to the user.
6. **Parallel Post-Order Execution (SQS → Unified AWS Lambda):** SQS triggers `astralfood-order-processor` (`Batch=10`, `ReportBatchItemFailures` enabled). Lambda normalizes the payload and executes two tasks in parallel via `Promise.allSettled`:
   - **Branch A (Amazon S3 Invoices):** Renders the watermarked A4 PDF invoice (~6.5 KB) in memory via `PDFKit` and uploads it to `invoices/INV-<orderId>.pdf` (accessible via HTTP 200 through the scoped `PublicReadInvoicesOnly` policy).
   - **Branch B (Amazon SES):** Escapes all dynamic HTML fields and sends the status email with a direct PDF download link. If SES Sandbox rejects an unverified address (`MessageRejected`), the guard logs `WARN [SES][SKIPPED]` and skips retry.
7. **Order Status Lifecycle, Merchant AI Assistant & Observability:** When a Merchant/Admin updates status via `PATCH /api/v1/orders/:id/status` (RBAC-protected), completed orders update PostgreSQL Analytics dashboards and trigger `ORDER_STATUS_UPDATED` events. Merchants can also invoke the external **Google Gemini AI API (`v1beta`, `flash-lite → flash` cascade + Vietnamese fallback)** from EC2 for menu copy, tags, and pricing suggestions. All Lambda execution metrics (~1.1s/order), Sandbox warnings, and traces are logged to Amazon CloudWatch (`/aws/lambda/astralfood-order-processor`).

---

## Additional (Optional)

- **Live Verification & Automated Test Results:**
  - Backend TV2 Integration Suite: `15/15 PASS`; Lambda Unit Tests (`index.test.js`): `5/5 PASS`; TypeScript build: `0 errors`.
  - Live Video Demo (720p self-recorded walkthrough, 5m12s): embedded directly in Section `5-Workshop` of the report (`AstralFood_Live_Demo_VuHuyDuc.mp4`).
- **Approved AWS Study Group Vietnam Community Blogs:**
  1. *Amazon SQS + AWS Lambda + SES Sandbox: 3 Real-World Serverless Pitfalls* — https://www.facebook.com/groups/awsstudygroupfcj/posts/2353307685434190/
  2. *AWS Cost Management for Student Projects: 5 Credit Traps & Serverless < $1/Month* — https://www.facebook.com/share/p/1CmeH7PhbR/
  3. *Frontend HTTPS (CloudFront), Backend EC2 HTTP* (TV1 Teammate) — https://www.facebook.com/groups/awsstudygroupfcj/posts/2352492748849017/
  4. *From Local Mock to Production AWS: 5 Multi-Tenant Lessons* (TV3 Teammate) — https://www.facebook.com/groups/awsstudygroupfcj/posts/2352518148846477/
- **Infrastructure as Code & Automation Artifacts:** Included in `static/files/` (`astralfood-serverless-cfn.yaml`, `deploy-aws.ps1`, `lambda-execution-role-policy.json`, `s3-public-read-invoices-policy.json`, `s3-lifecycle-invoices.json`).

---

## Cost

Modeled using **AWS Pricing Calculator** for region **`ap-southeast-1` (Singapore)**:

- **Full Production Stack (EC2 `t3.micro` + RDS `db.t4g.micro` + CloudFront + AWS WAF Free Plan `$0` + S3 + SQS + Lambda + SES + CloudWatch):** **`~$0.00 – $0.20 / month`** under AWS Free Tier, and **`~$24.30 / month`** Post-Free-Tier (saving `$32.85/mo` by avoiding a NAT Gateway and `$18.40/mo` by using CloudFront Custom Origin instead of an ALB).
- **Serverless Post-Order Pipeline Breakdown (across order volumes):**

| AWS Service (`ap-southeast-1`) | Intern / Dev Tier (5,000 orders/mo) | Startup Tier (50,000 orders/mo) | Scale Tier (500,000 orders/mo) |
| :--- | :---: | :---: | :---: |
| **AWS Lambda** (256 MB, ~1.1s/order) | **$0.00** *(Free Tier: 1M req & 400k GB-s)* | **$0.00** *(Free Tier)* | **$2.10** |
| **Amazon SQS** (Standard Queue, 2 req/order) | **$0.00** *(Free Tier: 1M req)* | **$0.00** *(Free Tier)* | **$0.40** |
| **Amazon S3** (~6.5 KB PDF/order + PUT/GET) | **~$0.05** | **~$0.30** | **~$2.80** |
| **Amazon SES** (Transactional HTML emails) | **$0.00 – $0.50** *(Free Tier / $0.10 per 1k)* | **$5.00** | **$50.00** |
| **Amazon CloudWatch Logs** (14-day retention) | **$0.00** *(Free Tier: 5 GB)* | **$0.00** *(Free Tier)* | **~$1.20** |
| **Estimated Monthly Total** | **~$0.05 – $0.55 / month** | **~$5.30 / month** | **~$56.50 / month** |

### Cost Optimization & Cleanup Highlights
- **> 95% Savings vs. Always-On EC2 Worker:** Pay-per-millisecond Serverless execution replaces a $15–$30/month idle EC2 background worker.
- **Zero-Waste Guardrails:** Set CloudWatch Log Retention to 7–14 days (avoiding default `Never expire`), skip redundant retries on permanent SES Sandbox errors, configure AWS Budgets alerts ($5 / $10), and apply S3 Lifecycle policies (`Standard-IA` at 90 days for ~45% savings, `Glacier IR` at 365 days for ~80% savings) in production.
- **Full Resource Clean-up:** Step-by-step cleanup commands (`5.7 Resource Cleanup`) remove Lambda, SQS, S3 objects/bucket, IAM role, and CloudWatch Log Groups to guarantee $0 residual cost after evaluation.
