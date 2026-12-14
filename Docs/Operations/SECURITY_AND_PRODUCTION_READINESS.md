# NemoRDP — Security and Production Readiness

**Current assessment: NOT PRODUCTION READY.** Reviewed against current main source on 2026-12-14.

## Containment completed in current branch
- Runtime environment files and root SQLite database were removed from the current tracked tree.
- Tracked Python bytecode was removed and ignore rules corrected.
- JWT signing secret and database password now require deployment configuration.
- Paystack missing-configuration paths fail closed; missing webhook signature/secret is rejected.
- Mock crypto checkout and fake provider success paths were disabled.
- Provisioning task output no longer prints provider credentials; shared static Linux bootstrap password was removed and generated per-instance credentials are used.

This does not prove historical Git objects, branches, tags, Actions artifacts, logs or backups are clean. Rotate potentially exposed credentials and assess historical database contents.

## Remaining critical blockers
1. **Historical secret/data exposure:** rotate Paystack, Vultr, Contabo, database, SMTP, JWT and other credentials that may have existed in Git history. Review historical database blobs for personal/customer data and assess history rewrite/invalidation.
2. **Credential storage:** the instance model still stores password in a normal database string column and the detail UI displays it. Implement managed-key encryption, owner-only retrieval, audit logging and retention/deletion.
3. **Payment correctness:** the billing webhook currently returns only received; it does not settle payment or dispatch provisioning. The separate webhook route contains an incomplete metadata/idempotency approach. Consolidate to one canonical verified handler.
4. **Payment validation:** verify HMAC signature, event allowlist, reference, amount, currency and provider-side transaction status; persist immutable events and enforce idempotency, refund and reconciliation.
5. **Provider readiness:** validate every Vultr/Contabo lifecycle operation against sandbox resources; do not treat API acceptance as guest/RDP readiness. Add capability-aware operations and provider/database reconciliation.
6. **Deployment configuration:** billing retains a fixed USD/NGN mock FX rate and localhost callback URL; CORS also assumes localhost. These must be environment/configuration driven.
7. **Application wiring:** backend main includes the support router twice and request-ID middleware mutates private request-header internals. Correct and test route registration/middleware.
8. **Production test evidence:** CI backend job still echoes a placeholder instead of executing pytest. Frontend workflow failures must be resolved; skipped/placeholder tests are not passes.

## High-priority controls
- Versioned database migrations and rollback policy; remove create_all as production schema strategy.
- Tenant/instance ownership checks and server-side admin RBAC.
- Rate limits and abuse controls for auth, password reset, deployment and expensive provider actions.
- TLS-only ingress, HSTS, CSP, secure cookies and restrictive CORS.
- Structured logs with secrets redacted, request correlation and audit trails.
- Separate liveness/readiness checks for database, Redis and workers.
- Backup, restore drill, incident response, alerting and provider/payment reconciliation.
- Sourced FX, auditable price snapshots and plan margin monitoring.

## Release gate
Do not accept public payments or provision production customer servers until credential rotation/history review, encrypted instance credentials, canonical payment verification, provider readiness, idempotency, tenant isolation, migrations, security review, restore testing and staging E2E are evidenced.

## Non-claims
Live provider accounts, Paystack configuration, secret manager, deployed infrastructure, production database contents, live headers, customer traffic and historical secret blobs were not inspected. These remain unverified.
