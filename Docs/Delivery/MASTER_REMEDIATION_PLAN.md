# NemoRDP Master Remediation Plan

This is the active engineering backlog. The full development → staging → production → post-launch lifecycle is in [DEVELOPMENT_TO_POST_LAUNCH_ROADMAP.md](DEVELOPMENT_TO_POST_LAUNCH_ROADMAP.md); page-level work is in [FRONTEND_PAGE_READINESS.md](FRONTEND_PAGE_READINESS.md). Existing Sprint 2 and Sprint 3 documents are historical references, not parallel workstreams.

## Phase 0 — Containment (P0)
- [x] Remove tracked `.env` and `.env.prod` from the current tree.
- [ ] Rotate all potentially exposed secrets and assess Git history, branches, tags, artifacts and backups.
- [x] Remove root SQLite database from the current tree.
- [ ] Assess historical database contents for personal/customer data and preserve required data securely.
- [x] Remove hardcoded JWT fallback and require deployment configuration.
- [x] Remove default database password and require deployment configuration.
- [x] Fail closed on missing Paystack secret; remove mock success and automatic provisioning.
- [x] Make webhook signature verification reject missing secret/signature.
- [x] Disable mock provider success paths in production.
- [x] Remove credential logging and replace shared cloud-init password with per-instance bootstrap password.
- [x] Fix ignore rules for environment files, databases, bytecode and generated artifacts.

**Exit:** no tracked runtime secrets/data; no payment or provider success can be fabricated in production.

## Phase 1 — Payment correctness (P0/P1)
- [ ] Implement one canonical Paystack webhook, signature validation, event allowlist and provider-side transaction verification.
- [ ] Persist immutable payment events and atomic pending/succeeded/failed/refunded states.
- [ ] Validate reference, amount and currency; reject replay and duplicate provisioning.
- [ ] Use an idempotent outbox to dispatch provisioning after committed payment.
- [ ] Replace fixed FX and localhost callback URL with deployment configuration and auditable quote snapshots.
- [ ] Keep crypto disabled until custody/wallet generation, chain monitoring, confirmation, refunds and reconciliation are live.

## Phase 2 — Provisioning and provider control (P1)
- [ ] Add deployment job model and lifecycle: requested, queued, creating, configuring, verifying, active, failed, terminating, terminated.
- [ ] Add provider capability registry, product/region/image validation and typed adapter contracts.
- [ ] Poll Contabo until actual IP and guest/RDP readiness; do not mark ready on API acceptance alone.
- [ ] Add idempotent retries, compensation, orphan cleanup and provider/database reconciliation.
- [ ] Do not claim configurable specs or GPU support until selected resources reach provider payload and are verified.

## Phase 3 — Security and data lifecycle (P1)
- [ ] Encrypt instance credentials with managed key encryption and strict owner/admin retrieval.
- [ ] Remove shared bootstrap credentials; rotate per-instance credentials.
- [ ] Add tenant isolation and authorization tests for all instance/billing endpoints.
- [ ] Adopt migration tooling and documented rollback/restore procedure.
- [ ] Define retention and deletion for credentials, payment events and logs.

## Phase 4 — Commercial and operational maturity (P1/P2)
- [ ] Build plan margin model from supplier cost, FX, bandwidth, storage, payment fees, refunds and failed deployments.
- [ ] Add metering, customer usage, quota enforcement and billing reconciliation.
- [ ] Add dashboards, alerting, request correlation, audit logs and incident runbooks.
- [ ] Verify snapshots, backups, firewall, reverse DNS, startup scripts and metrics per provider.

## Phase 5 — Production graduation (release gate)
- [ ] Real backend test suite and provider/payment contract tests.
- [ ] Purchase-to-ready E2E, duplicate webhook, retry, worker restart and rollback tests.
- [ ] Security review, dependency scan, load/failure tests.
- [ ] Backup restore drill and documented incident ownership.
- [ ] Production evidence: deployed SHA, TLS/security headers, smoke results, monitoring and provider-side resource proof.

## Phase 6 — Post-launch operations and growth (P1/P2)
- [ ] Monitor payment settlement, provisioning latency/failure, provider errors, queue health, abuse, support and gross margin.
- [ ] Reconcile every payment to an order, provider resource and customer invoice.
- [ ] Establish incident response, customer communication, backup/restore drills and rollback.
- [ ] Add GPU, multi-provider and enterprise capabilities only after validation.

## Working rules
- CI was skipped for this pass. Do not mark unrun tests as passing.
- Update the existing implementation status only when evidence changes.
- Keep one active plan; archive superseded sprint checklists rather than duplicating them.
