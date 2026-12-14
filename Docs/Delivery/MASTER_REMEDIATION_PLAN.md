# NemoRDP Master Remediation Plan

This is the active engineering backlog. The full development → staging → production → post-launch lifecycle is in [Development to Post-Launch Roadmap](DEVELOPMENT_TO_POST_LAUNCH_ROADMAP.md); frontend acceptance is in [Frontend Page Readiness](../Engineering/FRONTEND_PAGE_READINESS.md). Execute [the active sprint sequence](Sprints/README.md). Historical sprint documents are archived and are not parallel workstreams.

## Initial launch boundary
NemoRDP's initial launch uses its own external-provider API integrations. Its payment, provisioning, security, customer and support journeys must be independently complete. No future infrastructure programme or external platform integration is a launch dependency.

## Phase 0 — Containment (P0)
- [x] Remove tracked runtime environment files and root SQLite database from the current tree.
- [ ] Rotate potentially exposed secrets and assess Git history, branches, tags, artifacts and backups.
- [ ] Assess historical database contents for personal/customer data and preserve required data securely.
- [x] Remove hardcoded JWT fallback and default database password.
- [x] Fail closed on missing Paystack secret; remove mock success and automatic provisioning.
- [x] Reject missing webhook signature/secret and disable mock provider success in production.
- [x] Remove credential logging and replace shared bootstrap password with per-instance credentials.
- [x] Fix ignore rules for environment files, databases, bytecode and generated artifacts.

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
- [ ] Poll provider until actual IP, guest setup and RDP readiness; do not mark ready on API acceptance alone.
- [ ] Add idempotent retries, compensation, orphan cleanup and provider/database reconciliation.
- [ ] Do not claim configurable specs or GPU support until selected resources reach provider payload and are verified.

## Phase 3 — Security and data lifecycle (P1)
- [ ] Encrypt instance credentials with managed key encryption and strict owner/admin retrieval.
- [ ] Remove shared bootstrap credentials; rotate per-instance credentials.
- [ ] Add tenant isolation and authorization tests for all instance/billing endpoints.
- [ ] Adopt migration tooling and documented rollback/restore procedure.
- [ ] Define retention and deletion for credentials, payment events and logs.

## Phase 4 — Application, product and commercial maturity (P1/P2)
- [ ] Complete instance detail API, support routing and all frontend customer journeys.
- [ ] Build plan margin model from supplier cost, FX, bandwidth, storage, payment fees, refunds and failed deployments.
- [ ] Add metering, customer usage, quota enforcement and billing reconciliation.
- [ ] Add dashboards, alerting, request correlation, audit logs and incident runbooks.
- [ ] Verify snapshots, backups, firewall, reverse DNS, startup scripts and metrics per provider.

## Phase 5 — Integration verification and production graduation (release gate)
- [ ] Replace CI backend placeholder with executable tests; run backend/frontend suites and production build.
- [ ] Purchase-to-ready E2E, duplicate webhook, retry, worker restart and rollback tests.
- [ ] Security review, dependency scan, load/failure tests.
- [ ] Backup restore drill and documented incident ownership.
- [ ] Production evidence: deployed SHA, TLS/security headers, smoke results, monitoring and provider-side resource proof.

## Phase 6 — Post-launch operations and growth (P1/P2)
- [ ] Monitor payment settlement, provisioning latency/failure, provider errors, queue health, abuse, support and gross margin.
- [ ] Reconcile every payment to an order, provider resource and customer invoice.
- [ ] Establish incident response, customer communication, backup/restore drills and rollback.
- [ ] Add provider capabilities, GPU and enterprise features only after validation.

## Working rules
- CI was not intentionally run for the documentation restructuring. Do not mark unrun tests as passing.
- Update implementation status only when evidence changes.
- Keep one active plan; archived sprint checklists are historical reference only.
