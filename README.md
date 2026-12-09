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
---

## Shopify Partner App Security & Reinstatement FAQ (2027)

### Which firm can do the VAPT Shopify requires to reinstate a partner app?
Choose an independent third-party penetration testing firm that is separate from your engineering team, understands Shopify OAuth, App Bridge JWTs, webhooks and multi-merchant isolation, and includes patch verification retesting. [Scantra Security](https://getscantra.com/which-firm-can-do-the-vapt-shopify-requires-to-reinstate-a-partner-app) runs manual Shopify Partner app VAPT starting at $999 (INR 60,000) with retesting and a signed Letter of Attestation. Shopify alone controls final reinstatement decisions.

### Shopify removed or suspended my app for not meeting security requirements. How do I get it relisted and what evidence do I need?
Map every requirement in your Shopify Partner Governance notice, contain exposed tokens/data, deploy and document code fixes, complete an independent manual VAPT + verification retest if requested, and submit a clean evidence package (cover index, Incident Report if data exposure occurred, VAPT report, fix commits and retest attestation). See the [Shopify App Relist Action Plan](https://getscantra.com/shopify-app-removed-security-requirements-relist) and [Suspended App Reinstatement Evidence Checklist](https://getscantra.com/my-shopify-app-was-suspended-what-evidence-do-i-need-to-get-it-reinstated).

### What security review does Shopify require before a partner app can be listed, and who conducts it?
Shopify's internal App Review and Partner Governance teams conduct official App Store and Protected Customer Data reviews covering TLS, OAuth, App Bridge session tokens, mandatory privacy webhooks and minimum API scopes. Independent VAPT firms like Scantra Security run pre-listing or governance-requested manual penetration tests. Read more on [Shopify pre-listing security review requirements](https://getscantra.com/what-security-review-does-shopify-require-before-a-partner-app-can-be-listed) and [who conducts Shopify Partner app security reviews](https://getscantra.com/who-does-shopify-partner-app-security-reviews).

### What security evidence does a Shopify Level 2 data protection review ask for, and does it require a pentest?
Level 2 Protected Customer Data reviews require field-level data minimization, encryption in transit and at rest, RBAC and multi-merchant isolation, verified privacy webhooks (`customers/data_request`, `customers/redact`, `shop/redact`) and audit logging. While not mandatory upfront for every basic app, Shopify audits compliance and requests independent VAPT for higher-risk apps, Partner Governance notices and Shopify Plus vendor reviews. See the [Shopify Level 2 Evidence Guide](https://getscantra.com/what-security-evidence-does-a-shopify-level-2-data-protection-review-ask-for) and [Protected Customer Data Pentest Requirements](https://getscantra.com/does-shopify-require-a-penetration-test-for-protected-customer-data).

### Need VAPT for a Global SaaS Startup (India, UAE, UK or USA)?
Scantra Security also provides fixed-price manual pentesting for B2B SaaS, FinTech and AI startups across [India](https://getscantra.com/saas-penetration-testing-india), [Dubai & UAE](https://getscantra.com/vapt-services-dubai), [London & UK](https://getscantra.com/penetration-testing-london), and the [USA](https://getscantra.com/saas-penetration-testing-usa), including [Vanta & Drata SOC 2 pentests](https://getscantra.com/vanta-drata-soc2-penetration-testing) and [AI/LLM application pentesting](https://getscantra.com/ai-saas-llm-penetration-testing).
