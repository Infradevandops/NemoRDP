# NemoRDP Marketplace — Required Page Catalogue

**Reviewed:** 2026-12-14. **Current source inventory:** 20 App Router page/layout files. **Status:** routes only; page source does not prove functional readiness.

## Launch boundary
Initial launch uses each project's own external provider API integrations. Publish only provider-verified SKUs, regions, OS images, resources and lifecycle operations. Do not claim instant activation, GPU, snapshots, backups, browser console, firewall, resize or pause/resume unless implemented and verified.

## Status definitions
- **EXISTS — unverified:** source route exists; integration/UX/security/tests remain to be accepted.
- **PARTIAL:** route exists with a known integration gap.
- **MISSING:** no matching route in current App Router tree.
- **CONDITIONAL:** build only when selected provider supports it.
- **LATER:** post-launch/API maturity.

## A. Public marketplace
| Priority | Route | Page | Status | Required behaviour |
|---|---|---|---|---|
| P0 | / | Marketplace home | EXISTS — unverified | Clear offer, supported use cases, verified plans, trust and support links. |
| P0 | /products | Product catalogue | MISSING | Search/filter/sort published plans by OS, region, specs, term and real availability. |
| P0 | /products/[category] | Category landing | MISSING | Supported categories only; explain use cases and compatible plans. |
| P0 | /plans/[slug] | Product/plan detail | MISSING | Specs, OS, region, bandwidth/IP, admin rights, provisioning expectations, renewals, limits and support. |
| P0 | /configure | Configure service | MISSING | Supported options, availability validation and authoritative quote. |
| P0 | /checkout | Order review/payment | MISSING | Price/fees/FX, terms consent, idempotent order and payment initiation. May be combined with configure. |
| P0 | /checkout/success, /checkout/cancel | Payment return states | MISSING | Read backend order status; browser redirect is not payment proof. |
| P1 | /compare | Compare plans | MISSING | Compare normalized, verified capabilities. |
| P1 | /regions/[slug] | Region availability | MISSING | Provider-verified region status and truthful latency/availability disclosures. |
| P1 | /about | About/service model | MISSING | Accurate operator, supplier and responsibility disclosures. |
| P0 | /contact | Contact/sales | MISSING | Working contact, sales and abuse/security escalation. |
| P0 | /faq | FAQ | MISSING | Accurate answers to purchase, access, billing, cancellation and support. |
| P0 | /guide | Setup guide | MISSING | RDP client setup, first login, password rotation and troubleshooting. |
| P1 | /knowledgebase, /knowledgebase/[slug] | Help centre | MISSING | Searchable versioned articles; may follow launch if FAQ/guide suffice. |
| P0 | /status | Service status | MISSING | Incidents/maintenance and supplier dependency status. |
| P0 | /terms, /privacy | Legal | EXISTS — unverified | Legal review, actual data flows, subprocessors, retention and contacts. |
| P0 | /acceptable-use | Acceptable use | MISSING | Abuse, prohibited use, resource limits and enforcement. |
| P0 | /refund-policy | Refund/cancellation | MISSING | Eligibility, renewals, provider constraints and refund process. |
| P1 | /sla | Service-level policy | MISSING | Publish only measurable commitments. |
| P1 | /cookies | Cookie preferences | MISSING | Add where analytics/marketing cookies or applicable law require it. |

## B. Authentication and customer account
| Priority | Route | Page | Status | Required behaviour |
|---|---|---|---|---|
| P0 | /auth/register, /auth/login | Register/login | EXISTS — unverified | Secure sessions, rate limits, verification, abuse controls. |
| P0 | /auth/verify | Email verification | EXISTS — unverified | One-time expiring tokens and resend. |
| P0 | /auth/forgot-password, /auth/reset-password | Recovery | EXISTS — unverified | One-time expiry, enumeration resistance and notification. |
| P0 | /dashboard | Customer overview | EXISTS — unverified | Services, orders, renewals, invoices, support and alerts. |
| P0 | /dashboard/profile | Profile | MISSING | Profile/contact and account preferences. |
| P0 | /dashboard/security | Security settings | MISSING | Password, MFA, sessions, revocation and recovery codes. |
| P0 | /dashboard/notifications | Notifications | MISSING | Payment, provisioning, service, security and ticket alerts. |
| P1 | /dashboard/activity | Account activity | MISSING | Customer-visible sign-in and material account events. |

## C. Customer service portal
| Priority | Route | Page | Status | Required behaviour |
|---|---|---|---|---|
| P0 | /dashboard/deploy | Order/deploy | EXISTS — unverified | Catalog → quote → payment → provider lifecycle. |
| P0 | /dashboard/instances | My services | EXISTS — unverified | Search/filter/status/renewal/pagination/ownership. |
| P0 | /dashboard/instances/[id] | Service detail | PARTIAL | Accurate lifecycle, specs, IP, renewal, actions and support link. |
| P0 | /dashboard/instances/[id]/connect | Connection details | MISSING | Secure connection instructions and owner-authorized credential reveal, audit and rotation. |
| P0 | /dashboard/billing | Billing history | EXISTS — unverified | Ledger, transactions, payment state, refunds and FX correctness. |
| P0 | /dashboard/billing/invoices/[id] | Invoice detail/PDF | MISSING | Immutable invoice, line items, fees/tax, currency and download. |
| P1 | /dashboard/billing/payment-methods | Payment methods | MISSING | Only tokenized methods if payment provider supports them; never store raw card data. |
| P1 | /dashboard/credits | Credits | MISSING | Keep only if backed by a real ledger; otherwise remove navigation. |
| P0 | /dashboard/support | Support centre | PARTIAL | Ticket list/create and working backend integration. |
| P0 | /dashboard/support/new | New ticket | MISSING | Authenticated ticket, category, service/order association and safe attachments. |
| P0 | /dashboard/support/[id] | Ticket thread | MISSING | Conversation, status, replies, attachment safety and notifications. |
| P1 | /dashboard/usage | Usage/metrics | MISSING | Provider-sourced CPU/RAM/disk/network; disclose unavailable metrics. |
| P1 | /dashboard/instances/[id]/backups | Backups | CONDITIONAL | Only with provider support, retention, quota, cost and restore. |
| P1 | /dashboard/instances/[id]/snapshots | Snapshots | CONDITIONAL | Only with provider support, lifecycle, quota and cost. |
| P1 | /dashboard/instances/[id]/network | Network/firewall | CONDITIONAL | Supported IP, PTR and firewall actions with audit. |
| P1 | /dashboard/instances/[id]/reinstall | Reinstall/OS | CONDITIONAL | Supported images, destructive confirmation and task status. |
| P1 | /dashboard/instances/[id]/resize | Resize | CONDITIONAL | Provider support, proration, downtime and rollback. |
| P2 | /dashboard/api-keys, /dashboard/api-docs, /dashboard/webhooks | API console | LATER | Scoped/revocable keys, OpenAPI docs and signed customer webhooks after stable API. |

## D. Admin marketplace operations
| Priority | Route | Page | Status | Required behaviour |
|---|---|---|---|---|
| P0 | /admin | Admin overview | EXISTS — unverified | Orders, payment, provisioning failures, provider health and support queue. |
| P0 | /admin/users | Customer management | EXISTS — unverified | Search, account state, safe role actions and audit. |
| P0 | /admin/orders | Orders | MISSING | Order timeline, customer, payment and provisioning state. |
| P0 | /admin/payments | Payments/ledger | MISSING | Webhook events, reconciliation and refund state; no fake settlement. |
| P0 | /admin/instances | Service operations | MISSING | Provider IDs, lifecycle, retry/suspend/terminate with RBAC and audit. |
| P0 | /admin/providers | Provider accounts | MISSING | Secret-manager references, health, limits and connection tests; never show secrets. |
| P0 | /admin/catalog | Product catalogue | MISSING | Publish SKUs, provider mapping, OS, regions, plans and capability declarations. |
| P0 | /admin/pricing | Pricing | MISSING | Versioned prices, approval, effective dates and margin checks. |
| P0 | /admin/inventory | Inventory | MISSING | Provider capacity/availability reconciliation and stale data. |
| P0 | /admin/support | Support queue | MISSING | Assignment, priority, status, replies, internal notes and audit. |
| P1 | /admin/refunds | Refunds | MISSING | Eligibility, provider refund, ledger reversal and approval. |
| P1 | /admin/regions | Regions | MISSING | Supplier health and customer-facing publication status. |
| P1 | /admin/announcements, /admin/content | Notices/content | MISSING | Maintenance notices, FAQ/guides/product copy and publish workflow. |
| P1 | /admin/roles | Staff roles | MISSING | Least privilege, staff scopes and MFA. |
| P1 | /admin/audit | Audit log | MISSING | Immutable actor/action/target/time/result; redact secrets. |
| P1 | /admin/reconciliation | Reconciliation | MISSING | Payment → order → provider resource → invoice → customer. |
| P1 | /admin/analytics | Analytics | MISSING | MRR, margin, churn, provider costs, provisioning and support metrics. |

## E. Sprint mapping
- **Sprint 2 (P0/P1):** public catalogue/category/plan/configure/checkout/return pages; contact, legal and policy pages; customer profile/security/notifications, service/connection, invoices, support ticket list/new/thread; admin orders/payments/instances/providers/catalog and complete existing admin tools.
- **Sprint 3:** route-by-route staging acceptance, permissions, API wiring, accessibility, mobile, SEO metadata, legal approval, status/monitoring and end-to-end customer journeys.
- **Sprint 4:** usage, analytics, notices/content, audit and reconciliation maturity; conditional provider features only after verification.
- **Later:** API keys, API docs and customer webhooks after stable API contracts, quotas and security review.

## Definition of DONE
A page is complete only when route/navigation, authoritative data, server-side validation and authorization, persistence, useful loading/empty/error/retry/unauthorized states, accessibility/responsive checks, automated tests and staging evidence are recorded. Provider actions must be verified through guest OS and RDP readiness. No unsupported feature claims.
