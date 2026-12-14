## 2026-12-14 — Future first-party entitlement strategy

- Added `Docs/Internal/blueprint.md` to record the future post-expiry paid-runtime preservation concept.
- Explicitly gated the capability on Series B/C, approved first-party RDP hosting, metering, capacity controls and validated unit economics.
- Reaffirmed that external-provider purchase, billing, renewal and expiry rules remain unchanged; no current runtime wallet or post-expiry continuation is in scope.
- Linked the focused blueprint from the internal planning index, master remediation plan, sprint sequence and Sprint 2 exclusions.
- Documentation-only change; application code and CI were not run.

## 2026-12-14 — Delivery lifecycle and page readiness

- Added a complete development-to-post-launch delivery lifecycle with development, integration, staging, production release, stabilization and scale gates.
- Added a route-by-route frontend readiness assessment for 20 App Router page/layout files.
- Revalidated implementation and security assessments, including the incomplete billing webhook, instance detail API, support route and backend CI placeholder.
- Updated the documentation index and master remediation plan. CI was not intentionally run; push-triggered workflow runs reported failures.

# Changelog

## 2026-12-14 — Repository remediation baseline

- Added a documentation index, code-backed implementation audit, security/release assessment, and unified master remediation plan.
- Corrected project status language; production readiness is not claimed.
- Removed tracked runtime environment files and the root SQLite database from the current branch (historical Git objects remain; secrets must be rotated and the database contents assessed from backups/history).
- Required an explicit JWT signing secret; removed Paystack mock-success and missing-secret webhook acceptance paths; disabled mock crypto settlement.
- Removed mock provider success paths, redacted provisioning credentials from task logs, and replaced the shared Linux bootstrap password with a per-instance generated password.
- Removed tracked Python bytecode artifacts and corrected ignore rules.
- CI was intentionally not run. Changes remain unverified by automated tests; see `docs/MASTER_REMEDIATION_PLAN.md`.
