# NemoRDP — Frontend Page Readiness

**Review date:** 2026-12-14. **Current source inventory:** 20 App Router page/layout files.  
**Verdict:** a useful UI baseline, not a complete marketplace or production-certified portal.

## Existing routes
- `/`, auth register/login/verify/forgot/reset; `/dashboard`, deploy, instances/list/detail, billing, settings, support; `/admin`, users; terms and privacy.

All listed routes are **EXISTS — UNVERIFIED** unless noted below. Source presence is not evidence of working API integration, correct permissions or real provider operations.

## Known partial routes
- `/dashboard/instances/[id]`: PARTIAL; fetches all instances and filters locally. Implement authorized `GET /instances/{id}`.
- `/dashboard/support`: PARTIAL; ticket endpoint and quick links need repair.
- Backend support router was registered twice and request-ID middleware needs correction.

## Missing launch page groups
- Public catalogue, category and plan detail, configurator, checkout and payment return states.
- Contact, acceptable-use, refund/cancellation, service status; compare/regions/about/help centre as prioritised.
- Customer profile, security/MFA/sessions, notifications, secure connection details and invoice detail.
- Support ticket list, create and conversation/detail.
- Admin orders, payments/refunds, instances, provider configuration, catalogue, region controls, staff roles, audit and reconciliation.
- Full route priorities and acceptance criteria: [Marketplace Page Catalogue](MARKETPLACE_PAGE_CATALOG.md).

## Capability safeguards
Backups, snapshots, firewall/network controls, reinstall, resize, usage graphs and browser console are CONDITIONAL on provider API support. Never advertise unsupported controls. Credential reveal requires encryption, owner authorization and audit. Production must not fall back to localhost API origins.

## Acceptance
- [ ] All P0 catalogue routes implemented and linked to sprint tasks.
- [ ] Every visible action maps to an authorized API and verified result.
- [ ] Loading/empty/error/retry/unavailable states are complete.
- [ ] Mobile, keyboard, screen-reader and security checks pass.
- [ ] Purchase-to-ready, connection, billing, support and cancellation pass staging E2E.
- [ ] No unsupported provider capability is advertised.
