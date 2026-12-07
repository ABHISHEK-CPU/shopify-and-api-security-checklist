# Shopify App & SaaS API Security Checklist (2027)

An open-source, developer-first security checklist maintained by [Scantra Security](https://getscantra.com/) for teams preparing for **Shopify App Store / Level 2 Data Protection Reviews**, **SOC 2 Type II**, **ISO 27001**, **Google CASA Tier 2**, and **Salesforce AppExchange** security reviews.

> **Interactive Tools (Free, No Signup):**
> - [HTTP Security Headers Checker](https://getscantra.com/security-headers-checker) — Instant A+ to F passive scan
> - [Shopify App Pre-Review Security Grader](https://getscantra.com/shopify-app-security-checker) — 10-point score & gap list
> - [SOC 2 & ISO 27001 Pentest Readiness Checker](https://getscantra.com/soc2-iso27001-readiness-checker) — Audit prep grader
> - [VAPT & Pentest Cost Estimator (USD & INR)](https://getscantra.com/vapt-cost-estimator) — Instant budget range
> - [All Free Security Tools](https://getscantra.com/free-security-tools)

---

## 1. Shopify Embedded App & App Proxy Security
- [ ] Verify App Bridge JWT session-token signature, `exp`, `nbf`, `aud`, and `dest` on **every** backend route.
- [ ] Derive `shop_id` / tenant context strictly from the verified JWT—never from request body or query params.
- [ ] Validate Shopify App Proxy HMAC signatures in constant time (`crypto.timingSafeEqual`) and block direct-to-origin bypasses.
- [ ] Verify `X-Shopify-Hmac-Sha256` against the **raw unparsed body** on all webhooks.
- [ ] Implement & test mandatory privacy webhooks (`customers/data_request`, `customers/redact`, `shop/redact`).
- [ ] Encrypt offline Admin API tokens at rest (KMS / envelope encryption) and scrub tokens from all logs.
- [ ] Enforce dynamic `Content-Security-Policy: frame-ancestors` for embedded admin pages and sanitize Liquid responses.

## 2. Multi-Tenant SaaS & API Security (OWASP API Top 10)
- [ ] Enforce server-side object-level ownership checks (prevent cross-tenant BOLA / IDOR on invoices, exports, webhooks).
- [ ] Test every endpoint with at least **two isolated tenants** and **multiple RBAC roles** (Owner, Admin, Member, Viewer).
- [ ] Protect payment, credit, coupon, and ledger endpoints against concurrent race conditions and negative values.
- [ ] Restrict GraphQL depth/complexity limits and disable introspection in production where not required.
- [ ] Validate outbound webhook/integration URLs against SSRF (block cloud metadata `169.254.169.254` and private CIDRs).

## 3. Cloud, Headers & Audit Readiness
- [ ] Audit AWS/Azure/GCP IAM roles for `iam:PassRole` escalation chains and public storage buckets.
- [ ] Configure `Strict-Transport-Security`, `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, and `Permissions-Policy`.
- [ ] Retain UTC-normalized access, auth, deployment, and webhook logs for incident timeline reconstruction.
- [ ] Schedule an independent manual penetration test 6–8 weeks before your audit or marketplace deadline (preview a [redacted Sample VAPT Report](https://getscantra.com/sample-vapt-report)).

---

### Further Reading
- [State of Application, API & Shopify App Security (2027 Field Report)](https://getscantra.com/state-of-application-security-report)
- [Shopify Level 2 Protected Customer Data Review Guide](https://getscantra.com/blog/shopify-level-2-data-protection-review-security-evidence)
- [Shopify Embedded App Session Tokens & App Proxy Security](https://getscantra.com/blog/shopify-embedded-app-session-tokens-and-app-proxy-security)
