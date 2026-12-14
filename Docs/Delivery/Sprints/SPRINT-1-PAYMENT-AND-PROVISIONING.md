# Sprint 1 — Payment and External Provider Provisioning

**Priority:** P0. **Status:** Not complete.

**Goal:** prove one repeatable paid-order-to-healthy-RDP lifecycle using the external provider APIs intended for initial launch.

## Work
- Define supported provider/OS/region/plan matrix from real products and account limits.
- Implement one canonical signed Paystack webhook; verify event, reference, amount, currency and provider-side transaction.
- Persist immutable payment events and atomic payment/order states.
- Add idempotency and transactional outbox before provisioning dispatch.
- Add durable deployment job and explicit requested/queued/creating/configuring/verifying/active/failed/terminating states.
- Implement provider adapter contracts, capability registry and product validation.
- Add retries, compensation, orphan cleanup and provider/database reconciliation.
- Poll guest OS and RDP health before marking active or delivering credentials.
- Encrypt RDP credentials at rest and remove credential values from logs.

## Acceptance
- [ ] Invalid, duplicate, delayed and mismatched events cannot provision or double-credit.
- [ ] Valid payment creates at most one provider resource.
- [ ] Provider create/readiness/failure/terminate tested against sandbox resources.
- [ ] Customer status reflects real guest/RDP readiness.
- [ ] Purchase-to-ready E2E evidence includes commit, tests and provider trace.
