# Sprint 3 — Staging and Production Launch

**Priority:** P0 release gate. **Status:** Blocked until Sprints 0–2 pass.

## Work
- Deploy production-like staging with isolated database, Redis, domain and secrets.
- Configure TLS, secure cookies, CSP, HSTS, restrictive CORS, rate limits and secret manager.
- Run versioned migrations and rehearse rollback/backup restore.
- Connect Paystack test mode and provider sandbox resources.
- Run purchase-to-ready E2E plus duplicate webhook, timeout, worker restart, partial failure and refund tests.
- Run load, abuse, dependency and security assessments.
- Verify alerting, dashboards, log redaction, on-call ownership and incident runbooks.
- Approve supported product matrix, pricing, terms, privacy, AUP and refund policy.
- Record deployed SHA, smoke evidence and launch approval.

## Acceptance
- [ ] Signed staging acceptance with no open P0/P1 defects.
- [ ] Backup restore and rollback demonstrated.
- [ ] Live secrets, DNS, callbacks and provider limits verified.
- [ ] Controlled production purchase-to-ready test passed.
- [ ] Named incident owner and launch approval recorded.
