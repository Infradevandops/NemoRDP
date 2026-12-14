# NemoRDP Master Remediation Plan

This is the active backlog. Route scope and acceptance live in [Marketplace Page Catalogue](../Engineering/MARKETPLACE_PAGE_CATALOG.md) and [Frontend Page Readiness](../Engineering/FRONTEND_PAGE_READINESS.md). Execute [active sprints](Sprints/README.md).

## Phase 0 — Security and repository containment (P0)
- [ ] Review Git history, branches, tags, artifacts and backups; rotate potentially exposed secrets.
- [ ] Confirm runtime secrets/data are absent from current tree and release artifacts.
- [ ] Encrypt RDP credentials, enforce owner-only retrieval and redact logs.
- [ ] Tenant isolation, staff RBAC, MFA and audit tests.
- [ ] Versioned migrations, rollback and retention/deletion policy.

## Phase 1 — Payment and provider provisioning (P0)
- [ ] Canonical signed Paystack webhook and provider-side transaction verification.
- [ ] Immutable payment ledger, atomic state, idempotency and transactional outbox.
- [ ] Durable provider deployment state machine, retries, compensation and orphan reconciliation.
- [ ] Verify guest OS/RDP health before active state and credential delivery.
- [ ] Real SKU/OS/region validation; configurable callback and sourced FX.

## Phase 2 — Marketplace and customer portal pages (P0/P1)
- [ ] Implement every P0 page in [Marketplace Page Catalogue](../Engineering/MARKETPLACE_PAGE_CATALOG.md).
- [ ] Public catalogue, category/product detail, configurator, checkout and payment states.
- [ ] Contact, acceptable-use, refund/cancellation and status pages; legal approval.
- [ ] Customer profile/security/notifications, services, connection details, invoices and support tickets.
- [ ] Admin orders/payments/instances/providers/catalog/pricing/inventory/support.
- [ ] Complete existing routes; add route-to-API-to-permission-to-provider-to-test matrix.

## Phase 3 — Product, conditional capabilities and commercial controls (P1/P2)
- [ ] Usage, backups, snapshots, firewall/network, reinstall and resize only when provider support is verified.
- [ ] Pricing/versioning, supplier cost, FX, tax/fees, refunds and gross margin.
- [ ] Reconciliation payment → order → provider resource → invoice.
- [ ] Audit, staff roles, announcements/content and operational analytics.
- [ ] API keys, public API docs and customer webhooks only after stable contracts/security review.

## Phase 4 — Staging and production graduation (P0 release gate)
- [ ] Every P0 page passes route, API, authorization, accessibility and browser E2E.
- [ ] Provider sandbox purchase-to-ready, replay, timeout, worker restart and rollback tests.
- [ ] Security/dependency/abuse/load review; backup restore; alerts and incident runbook.
- [ ] Record deployed SHA, TLS/security headers, smoke evidence and provider-side resource proof.

## Phase 5 — Post-launch operations and growth
- [ ] Monitor settlement, provisioning, provider errors, queue health, abuse, support and margin.
- [ ] Review funnel, checkout abandonment, support topics and customer feedback.
- [ ] Add features/providers only after operational and economic validation.

## Phase 6 — Series B/C first-party hosting and entitlement evolution (FUTURE / NOT SCHEDULED)
- [ ] Reassess only after approved investment and NemoRDP is operating its own RDP hosting infrastructure.
- [ ] Validate first-party capacity, licensing, network, security, support, disaster recovery and unit economics.
- [ ] Design an auditable entitlement ledger that separates subscription calendar validity from paid runtime and other usage balances.
- [ ] Define whether eligible purchased runtime remains consumable after calendar expiry; define stopped/retained/reactivation states and all costs before making a customer promise.
- [ ] Meter runtime and resource usage from authoritative first-party host telemetry; reconcile duplicate/missing events, refunds and chargebacks.
- [ ] Add capacity admission controls, idle-resource policies, quotas and retention limits before enabling post-expiry consumption.
- [ ] Pilot with explicit customer terms and measured economics before general availability.

**Hard boundary:** this future phase does not alter current provider-backed purchase, billing, renewal, suspension or expiry behaviour. Do not implement post-expiry runtime carryover, a usage wallet or free continuation while external provider APIs are supplying the RDP capacity.

See [Internal Blueprint](../Internal/blueprint.md) and [Internal Planning Index](../Internal/README.md).
