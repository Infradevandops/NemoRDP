# NemoRDP Documentation Index

This index identifies the maintained documentation and the engineering source of truth.

## Start here
- [Implementation status](IMPLEMENTATION_STATUS.md) — historical status snapshot; revalidate every completion claim against code and evidence.
- [API integration guide](API-INTEGRATION-GUIDE.md) — API/provider integration notes.
- [Missing provider features](MISSING_PROVIDER_FEATURES.md) — provider capability gaps.
- [Deployment runbook](DEPLOYMENT_RUNBOOK.md) — deployment operations.
- [Implementation audit](IMPLEMENTATION_AUDIT.md) — current code-backed findings.
- [Security and production readiness](SECURITY_AND_PRODUCTION_READINESS.md) — release blockers.
- [Master remediation plan](MASTER_REMEDIATION_PLAN.md) — one sequenced backlog.

## Sprint document governance
The repository contains overlapping Sprint 2 provisioning and Sprint 3 launch/production plans. They are retained for historical traceability, but must not be treated as independent active workstreams. The master remediation plan is the current execution order. Before a sprint is reactivated, reconcile its checklist against current code and mark each item implemented, partially implemented, blocked, or not started with evidence.

## Completion policy
A green workflow is not sufficient if its test step is a placeholder. A task is complete only when executable tests or operational evidence support it. CI was not run during this documentation/safety pass.
