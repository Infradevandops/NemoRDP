# NemoRDP — Internal Platform Blueprint

**Classification:** Internal strategy; not a customer-facing promise.  
**Status:** Future capability only — Series B/C investment and first-party hosting gate.  
**Current delivery boundary:** External infrastructure-provider APIs remain the hosting model through the current launch and scale phases.

## 1. Purpose

This blueprint records the long-range direction for NemoRDP. It must be read alongside the existing engineering, delivery and provider-integration documents. It does not change current product behaviour or authorize an infrastructure migration.

## 2. Current operating model — external providers

Until a separately approved first-party hosting programme begins:

- Customers purchase the available provider-backed RDP plans for defined terms.
- Each project uses its own external-provider API integrations and commercial/provider accounts.
- Purchase, payment verification, provisioning, renewal, billing and expiry follow the applicable provider-backed product rules.
- At expiry, the current suspension/termination and data-retention policy applies.
- Unused provider capacity or elapsed subscription time does not create a right to continue consuming provider resources without a valid paid extension.
- Do not advertise runtime carryover, a post-expiry usage bank, free continuation, pause/resume or any capability that the selected provider does not contractually and technically support.

This boundary protects unit economics: neither project should absorb unpriced provider charges on the assumption that a customer may continue using a resource after its paid term.

## 3. Future Series B/C capability — first-party runtime and usage entitlements

When NemoRDP operates its own RDP hosting infrastructure, the product may introduce a more flexible entitlement model:

- Preserve the full quantity of eligible runtime or usage that a customer has purchased and paid for.
- Do not automatically forfeit that paid balance solely because a calendar subscription period has elapsed, where the applicable first-party product terms promise consumption of the purchased balance.
- Track purchased, consumed, remaining, adjusted, refunded and expired quantities as auditable ledger entries.
- Separate calendar subscription validity from runtime, compute, storage, bandwidth and other metered entitlements.
- Define whether a customer's instance remains running, is gracefully stopped, or is retained for later reactivation. Preserving a paid entitlement does not itself require keeping compute running indefinitely.
- Apply explicit rules for promotional credits, refunds, chargebacks, account abuse, storage retention and dormant resources.
- Display balances, consumption, expiry/retention rules and any reactivation costs transparently.

The customer promise must be defined in commercial terms before implementation. Do not silently reinterpret a monthly subscription as perpetual compute access.

## 4. Investment and activation gate

This capability is not part of the external-provider launch, post-launch stabilization, or an automatic Series A deliverable. Revisit it only when all of the following are true:

1. The company has approved and operates first-party RDP hosting capacity.
2. The Series B/C investment and operating plan explicitly funds the infrastructure, staffing, support and liabilities.
3. Unit economics account for compute, storage, bandwidth, power, IP transit, licensing, security, abuse and dormant-resource costs.
4. The control plane can meter runtime and usage reliably from authoritative host telemetry.
5. Entitlement ledger, reconciliation, audit, suspension, restore and dispute workflows are designed and tested.
6. Product terms and customer communications clearly define what remains usable after a plan's calendar term.
7. Capacity admission controls prevent entitlement promises from becoming unbounded infrastructure obligations.

Series B/C is a planning gate, not a claim that funding, hosting capacity or delivery is secured.

## 5. Required architecture when activated

- An entitlement service independent of subscription invoicing and provider adapters.
- Append-only usage/credit ledger with idempotent metering and reconciliation.
- Distinct balances for runtime, compute class, storage, bandwidth and promotional grants.
- Host-side metering with tamper-resistant event provenance and correction records.
- Policy engine for active, grace, stopped, retained, reactivation and final-deletion states.
- Quotas, admission control, idle-resource policies, retention limits and cost alerts.
- Customer and admin views showing purchased, consumed and remaining balances.
- Tests for expiry boundaries, clock drift, duplicate events, host failure, refunds, chargebacks, account suspension and restoration.

Do not implement a wallet or post-expiry access path in the current provider-backed billing system merely to prepare for this future model.

## 6. Non-goals and safeguards

- No change to current provider-backed expiry or renewal behaviour.
- No promise that an instance remains powered on after a subscription expires.
- No unlimited compute, storage or network usage.
- No assumption that a prepaid runtime balance can be converted between resource types.
- No cross-project API-key sharing or unapproved runtime dependency.
- No migration to Proxmox, AWS, Azure, GCP or another substrate without a separate architecture, licensing, security and economics decision.

## 7. Related documents

- [Marketplace page catalogue](../Engineering/MARKETPLACE_PAGE_CATALOG.md)
- [Master remediation plan](../Delivery/MASTER_REMEDIATION_PLAN.md)
- [Active sprint sequence](../Delivery/Sprints/README.md)

For NemoRDP, this file is the focused policy record for future post-expiry usage entitlements. The wider infrastructure strategy remains in the existing platform or internal planning blueprint where present.
