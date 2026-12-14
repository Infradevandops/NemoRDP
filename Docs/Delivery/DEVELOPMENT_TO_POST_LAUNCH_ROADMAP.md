# NemoRDP — Development to Post-Launch Delivery Lifecycle

**Status reviewed:** 2026-12-14  
**Current decision:** Baseline application with core routes and provider/payment scaffolding; NOT ready for production credentials or customer traffic.

This is the single lifecycle plan from development through launch and post-launch. It supersedes overlapping sprint checklists as the active execution sequence. Historical sprint documents remain reference material only.

## Executive status

| Stage | Status | Meaning |
|---|---|---|
| Repository containment | Partially complete | Runtime env files, local SQLite DB and bytecode removed from current tree; history and credential rotation remain open. |
| Core application development | Incomplete | Auth, dashboard, deployment, billing, instances and basic admin exist; key API flows remain unfinished. |
| Frontend page implementation | Partial / unverified | 20 App Router page/layout files exist; route count does not establish page completion. |
| Payment/provider integration | Incomplete | Paystack initialization scaffolding exists; billing webhook remains a stub; real provider lifecycle is not proven. |
| Staging / pre-production | Not demonstrated | No verified staging purchase-to-ready flow or sandbox acceptance evidence. |
| Production launch | Blocked | Payment, security, provider readiness, data and operational gates remain open. |
| Post-launch operations | Not evidenced | Monitoring, reconciliation, support and incident procedures have not been demonstrated. |

## Phase 0 — Repository and security containment (P0)

**Status: partially complete.**

- [x] Remove .env and .env.prod from the current tracked tree.
- [x] Remove root nemordp.db from the current tracked tree.
- [x] Remove tracked Python bytecode and correct ignore rules.
- [x] Require deployment-provided JWT signing secret and database password.
- [x] Fail closed when Paystack configuration is missing; reject missing webhook signature/secret.
- [x] Disable mock crypto checkout and fake provider success paths.
- [x] Remove credential values from provisioning task logs and remove shared Linux bootstrap password.
- [ ] Rotate credentials that may have existed in Git history and review history, branches, tags, artifacts and backups.
- [ ] Assess historical SQLite database content for personal/customer data; preserve required data securely and handle exposed records.
- [ ] Verify mock/test endpoints and debug routes are unavailable outside isolated test configuration.

**Exit evidence:** credential rotation and history review, clean tree, validated production config and security review.

## Phase 1 — Complete core development (P0/P1)

**Status: incomplete.**

### Frontend and product
- [ ] Fix instance detail loading. The detail page currently fetches the full instance list and filters locally; it also contains a TODO for a single-instance endpoint. Add an authorized GET /instances/{id} route and use it.
- [ ] Fix support ticket routing: UI calls /api/support/tickets; no matching Next.js API route was found. Connect to the actual backend route or implement a secure proxy.
- [ ] Replace localhost API fallbacks with required environment configuration.
- [ ] Complete and test dashboard, deploy, instance lifecycle, billing, SSH-key settings, support and admin workflows.
- [ ] Add real loading/error/empty/retry states and verify responsive/accessibility behaviour.
- [ ] Ensure all quick links and visible controls perform a real action or are clearly disabled.
- [ ] Reconcile FAQs, refunds, pricing and advertised provider features with actual service capability.

### Backend and domain correctness
- [ ] Implement one canonical Paystack webhook; current billing webhook returns only received and does not settle payment or dispatch provisioning.
- [ ] Remove duplicate/competing webhook handling; validate HMAC signature, event type, reference, amount, currency and provider transaction status.
- [ ] Persist immutable payment events and atomic payment state transitions; add idempotency and an outbox for provisioning.
- [ ] Replace fixed USD/NGN conversion and localhost callback URL with sourced FX and configured public callback.
- [ ] Ensure missing or invalid payment cannot create or provision a server.
- [ ] Add durable deployment job and lifecycle states; poll provider until IP, guest setup and RDP service are healthy.
- [ ] Add provider capability matrix, typed adapter contracts, retries, compensation, orphan cleanup and provider/database reconciliation.
- [ ] Encrypt instance passwords at rest; model currently stores password in a normal string column.
- [ ] Replace Base.metadata.create_all() as deployment schema strategy with versioned migrations and rollback policy.
- [ ] Correct duplicate support router inclusion in backend/main.py; verify route registration and request middleware without mutating private request-header internals.
- [ ] Configure CORS, callback URLs and frontend origins by environment; separate liveness/readiness and verify database/Redis/worker dependencies.
- [ ] Replace fixed plans and provider SKU mapping with a validated provider product catalogue before claiming custom sizing/GPU capability.

**Exit evidence:** API contract, migration tests, payment/provider tests, browser E2E and purchase-to-ready proof.

## Phase 2 — Integration and quality verification (P0/P1)

- [ ] Replace the CI backend placeholder (echo Backend tests placeholder passed) with actual pytest invocation and meaningful tests.
- [ ] Execute frontend lint, unit tests and production build.
- [ ] Add browser E2E for signup, email verification, login, deploy, payment, provisioning, instance operations, billing and support.
- [ ] Test valid/invalid/duplicate/delayed Paystack events, mismatched amount/currency, replay and refunds.
- [ ] Test Vultr and Contabo create/readiness/reboot/terminate against sandbox resources.
- [ ] Test task retry, worker restart, duplicate webhook, provider timeout, partial failure and reconciliation.
- [ ] Test tenant isolation, admin permissions, credential retrieval and support access.
- [ ] Record exact commit, commands, artifacts and results; a placeholder or skipped test is not a pass.

## Phase 3 — Staging / pre-production (P1)

- [ ] Deploy production-like staging with separate credentials, database, Redis, domain and test accounts.
- [ ] Configure TLS, secure cookies, CSP, HSTS, CORS, rate limits and secret manager.
- [ ] Run versioned migrations and rehearse rollback/backup restore.
- [ ] Connect Paystack test mode and provider sandbox resources.
- [ ] Run end-to-end customer journey and operations smoke tests.
- [ ] Validate FX, fees, price, refunds, renewals, expiry, notifications and support escalation.
- [ ] Run load, abuse, dependency and security assessments.
- [ ] Finalize deployment, rollback, backup, restore, incident and support runbooks.

**Exit:** signed staging acceptance and no open P0/P1 payment/security blockers.

## Phase 4 — Production launch (release gate)

- [ ] Approve supported OS/region/plan/provider matrix.
- [ ] Rotate and load live Paystack, Vultr, Contabo, database, email and observability secrets through a secret manager.
- [ ] Confirm provider account limits, products, quotas, balances and billing.
- [ ] Configure production domain, TLS, CORS, callback and webhook endpoints.
- [ ] Validate live payment signatures and server-side transaction verification.
- [ ] Perform a controlled internal purchase-to-ready-server flow with spend limits.
- [ ] Confirm mock routes and test shortcuts are disabled.
- [ ] Confirm backups, restore point, rollback release and incident ownership.
- [ ] Publish accurate pricing, supported features, acceptable-use, privacy, terms and refund policy.
- [ ] Record deployed SHA, smoke evidence, security headers and launch approval.

**Launch decision:** no public payment or production provisioning until all gates pass.

## Phase 5 — Post-launch stabilization (P0/P1)

First 30 days:
- [ ] Monitor payment settlement, provisioning success/failure, queue latency, provider API errors, active instances and support volume.
- [ ] Reconcile every payment to an order, provider resource and invoice.
- [ ] Track plan/provider/region gross margin, utilization, refunds and failed deployment costs.
- [ ] Review abuse, authentication failures, unusual usage and provider spend.
- [ ] Verify backup jobs and complete a restore drill.
- [ ] Establish incident severity, on-call/escalation, customer communication and refund workflows.
- [ ] Review customer support feedback and fix onboarding, connection and billing friction.
- [ ] Publish status/known-issues communication and retain rollback capability.

## Phase 6 — Growth and platform maturity (P2)

- [ ] Add provider features only after capability contracts and tests exist.
- [ ] Add GPU/enterprise/multi-provider scheduling only after real product, cost, security and operational validation.
- [ ] Add metering, quotas, usage billing, RBAC, audit export and capacity planning.
- [ ] Establish SLOs, error budgets, disaster-recovery objectives and cost controls.

## Definition of done

A phase is complete only with code, review, executable tests, migration/rollback evidence where relevant, documentation, security assessment and named acceptance. Credentials are a configuration dependency, not a replacement for unfinished implementation.

## CI note

CI was not intentionally run as part of the 2026-12-14 review. GitHub Actions is configured for pushes, so repository commits automatically triggered workflow runs that reported failures. Do not treat the branch as verified.
