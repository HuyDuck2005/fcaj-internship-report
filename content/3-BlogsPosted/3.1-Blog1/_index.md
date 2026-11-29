---
title: "Article 1: 1 SQS → 1 Unified Lambda"
date: 2026-11-27
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

## Optimizing Event-Driven Serverless: From 2 Separate Lambdas to 1 Unified Lambda with `Promise.allSettled`

In **AstralFood**, each order triggers two independent background tasks: **generating a PDF invoice to Amazon S3** and **sending an HTML email via Amazon SES**.

### Why 1 SQS Queue → 2 Lambdas Fails
Amazon SQS uses a *Competing Consumers* model where each message is delivered to only one consumer. Attaching two separate Lambdas to `astralfood-orders-queue` causes orders to randomly miss either their PDF or email.

### Unified Solution with `Promise.allSettled` & `ReportBatchItemFailures`
- Consolidated into one Lambda (`astralfood-order-processor`, Node.js 22.x) with modular `normalizeOrder.js`, `invoiceService.js`, and `notificationService.js`.
- Executed both tasks in parallel via `Promise.allSettled` so transient failures in one branch never block the other, combined with SQS `ReportBatchItemFailures`.
- **Published & Approved Post on AWS Study Group Vietnam:** <https://www.facebook.com/groups/awsstudygroupfcj/posts/2353307685434190/>
- **Source document:** `docs/BAO_CAO_KIEN_TRUC_SERVERLESS_TV2.md` at <https://github.com/KiroYHR/astral-food>
