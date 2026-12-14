# Changelog

## 2026-12-14 — Repository remediation baseline

- Added a documentation index, code-backed implementation audit, security/release assessment, and unified master remediation plan.
- Corrected project status language; production readiness is not claimed.
- Removed tracked runtime environment files and the root SQLite database from the current branch (historical Git objects remain; secrets must be rotated and the database contents assessed from backups/history).
- Required an explicit JWT signing secret; removed Paystack mock-success and missing-secret webhook acceptance paths; disabled mock crypto settlement.
- Removed mock provider success paths, redacted provisioning credentials from task logs, and replaced the shared Linux bootstrap password with a per-instance generated password.
- Removed tracked Python bytecode artifacts and corrected ignore rules.
- CI was intentionally not run. Changes remain unverified by automated tests; see `docs/MASTER_REMEDIATION_PLAN.md`.
