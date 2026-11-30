---
title: "Article 3 (TV1 – Tran Le Gia Huy): Wrapping EC2 Backend HTTPS with CloudFront"
date: 2026-11-28
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

## Frontend HTTPS (CloudFront), Backend EC2 HTTP: Wrapping Backend APIs with CloudFront HTTPS

- **Author (Team GDTW – Member 1):** Tran Le Gia Huy
- **Approved Post on AWS Study Group Vietnam (28/11/2026):** <https://www.facebook.com/groups/awsstudygroupfcj/posts/2352492748849017/>

![Wrapping EC2 Backend with Amazon CloudFront Custom Origin HTTPS](/images/blogs/blog-tv1-cloudfront-ec2-https.jpg)

### Overview
Hosting a React SPA on **Amazon CloudFront (HTTPS)** while calling a Node.js backend on **Amazon EC2 (HTTP port 8000)** immediately triggers browser **Mixed Content** blocks. For **AstralFood** in `ap-southeast-1`, instead of provisioning an Application Load Balancer (~$18.4/month fixed plus LCU and custom domain costs since ACM does not issue public certificates for raw IPs or `*.compute.amazonaws.com`), our team placed a **CloudFront Custom Origin Distribution** in front of EC2 to provide free HTTPS (or consolidated via `/api/*` behavior for Same-Origin requests without CORS overhead).

### Core Configuration (Custom Origin → EC2 Public DNS)
- **Origin Protocol Policy:** `HTTP only` (port `8000`).
- **Viewer Protocol Policy:** `Redirect HTTP to HTTPS`.
- **Allowed HTTP Methods:** `GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE`.
- **Cache Policy:** `Managed-CachingDisabled`.
- **Origin Request Policy:** `Managed-AllViewer` (or `Managed-AllViewerExceptHostHeader` behind Nginx).
- *Note:* CloudFront requires a domain name (not a raw IP). An Elastic IP keeps Public DNS stable across restarts (note that an EIP attached to a stopped EC2 still incurs `$0.005/hr` Public IPv4 charges).

### 4 Real-World Pitfalls & Fixes
1. **Stripped `Authorization` Header (HTTP 401):** Disabling cache alone does not forward JWTs, and CloudFront disallows manually adding `Authorization` to custom Origin Request Policies -> pair `Managed-CachingDisabled` with `Managed-AllViewer`.
2. **Leaving Default `CachingOptimized` Policy:** Caches `GET` JSON API responses, returning stale order data or leaking cross-user responses.
3. **CORS Failures & `502` / `504` Errors:**
   - CORS fails if `OPTIONS` is disabled or `Origin` is not forwarded.
   - `502 Bad Gateway`: wrong Origin port or Express server stopped/crashed.
   - `504 Gateway Timeout`: Security Group blocks port or heavy endpoints (e.g., AI calls) exceed CloudFront's default 30s timeout.
4. **Exposing Port 8000 to `0.0.0.0/0` (Bypassing CloudFront/WAF):**
   - Restrict Inbound Security Group strictly to AWS Managed Prefix List `com.amazonaws.global.cloudfront.origin-facing` *(uses 55/60 default SG rules)*.
   - Block other AWS accounts' CloudFront distributions by injecting a secret Custom Origin Header (`X-Origin-Verify`) validated in Express middleware (returns `403` if missing/invalid).

### Post-Deployment Verification
- **HTTPS & No-Cache:** `curl -i https://<cf-domain>/api/v1/health` -> `HTTP/2 200` and `x-cache: Miss from cloudfront`.
- **CORS & JWT:** Test `OPTIONS` with `Origin` + `Access-Control-Request-Headers: Authorization`, then `GET` with Bearer JWT.
- **Direct Bypass Blocked:** Calling `http://<ec2-ip>:8000` must time out (SG block) or return `403` (middleware block).

### Limitations & Production Path
Ideal for student AWS Free Tier budgets (CloudFront Always Free 1 TB & 10M requests/month), with two known limits: `CloudFront -> EC2` uses HTTP (not end-to-end TLS) and a single EC2 in a Public Subnet is a Single Point of Failure. Production upgrades move EC2 into a **Private Subnet behind an ALB with ACM TLS (Custom Domain) + Auto Scaling + AWS WAF**.

### AWS Documentation References
- [CloudFront Custom Origins (EC2)](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistS3AndCustomOrigins.html)
- [Managed Origin Request Policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-origin-request-policies.html)
- [Managed Cache Policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-cache-policies.html)
- [CloudFront Managed Prefix List](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/LocationsOfEdgeServers.html)
