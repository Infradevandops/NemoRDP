# Sprint 2 — Marketplace, Customer Portal and API Completion

**Priority:** P0/P1. **Status:** Not complete.  
**Source of truth:** [Marketplace Page Catalogue](../../Engineering/MARKETPLACE_PAGE_CATALOG.md).

## Goal
Build the complete launch-grade RDP marketplace and self-service customer portal. Initial launch uses this project's own external-provider API integrations. A page is not done merely because its route renders.

## A. Public marketplace pages (P0)
- [ ] Build searchable/filterable `/products` catalogue with only purchasable provider-verified SKUs.
- [ ] Add `/products/[category]` and `/plans/[slug]` pages with accurate product specs, regions, OS, terms, limits and support.
- [ ] Add `/configure`, availability validation, server quote and `/checkout`.
- [ ] Add payment success/cancel/pending return states reading backend order state, never trusting browser redirect as proof.
- [ ] Add contact, acceptable-use, refund/cancellation and status pages; review terms/privacy.
- [ ] Complete FAQ and connection guide; compare, region, about and knowledgebase follow catalogue priority.

## B. Customer account and service portal (P0)
- [ ] Complete registration/login/verification/recovery and secure sessions.
- [ ] Add profile, security/MFA/session and notification settings.
- [ ] Complete dashboard, deploy, service list and detail.
- [ ] Add secure connection instructions and credential reveal with owner authorization, encryption, audit and rotation.
- [ ] Add invoice detail/download and authoritative billing history.
- [ ] Repair support endpoint; add ticket list, create and conversation/detail.
- [ ] Add clear renewal/cancellation, pending/failed/active lifecycle and support handoff.

## C. Admin marketplace operations (P0)
- [ ] Add order timeline and customer order management.
- [ ] Add payment events/ledger/reconciliation and refund workflow.
- [ ] Add service/instance operations with audited retry/suspend/terminate.
- [ ] Add provider configuration/health via secret-manager references; never plaintext secrets.
- [ ] Add catalog, provider SKU mapping, OS, region and capability controls.
- [ ] Complete pricing approval/versioning and inventory reconciliation.
- [ ] Complete admin support queue, staff roles and audit trail.

## D. Existing route and integration repairs
- [ ] Implement authorized `GET /instances/{id}`.
- [ ] Correct duplicate support router registration and request-ID middleware.
- [ ] Repair support routing and verify rewrites.
- [ ] Verify auth/dashboard/deploy/instances/billing/settings/admin.
- [ ] Replace backend CI placeholder with real tests when test work is scheduled.
- [ ] Create route → component → API → permission → domain action → provider capability → test matrix.
- [ ] Replace localhost fallbacks with validated required deployment configuration.
- [ ] Ensure every control has loading, success, empty, error, retry and unavailable states.
- [ ] Enforce tenant ownership and staff RBAC on the server.
- [ ] Add responsive, keyboard, screen-reader and metadata checks.
- [ ] Remove or qualify unsupported GPU/custom sizing/backup/snapshot/firewall/resize/pause claims.

## Conditional and later scope
- [ ] Usage metrics, backups, snapshots, network/firewall, reinstall and resize only when provider support, cost and lifecycle are verified.
- [ ] API keys, customer webhooks, public API docs and partner/reseller capabilities are later work after stable API contracts, quotas and security review.

## Explicitly out of scope for this sprint
- Post-expiry runtime carryover, runtime wallet/usage bank, or continued compute access after the paid provider term.
- First-party RDP hosting, hypervisor fleet, Proxmox deployment or migration off external providers.
- Any billing exception that would require NemoRDP to keep paying an external provider after the customer's paid term without a separately funded and contracted basis.

The normal provider-backed purchase → payment verification → provisioning → renewal → expiry/suspension lifecycle remains authoritative. See [Internal Blueprint](../../Internal/blueprint.md) for the Series B/C future concept.

## Acceptance
- [ ] All P0 routes in the page catalogue implemented and individually accepted.
- [ ] Every P0 form/action maps to a real authorized API and persisted outcome.
- [ ] A customer can register, verify, select a real plan, pay, await actual RDP readiness, retrieve connection details, manage invoices and use support.
- [ ] Admin can trace payment → order → provider resource → customer invoice.
- [ ] No plaintext credentials, fake success, localhost URLs or unsupported claims.
- [ ] API/browser E2E, accessibility and staging evidence linked for each page group.
