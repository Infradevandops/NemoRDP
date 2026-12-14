# NemoRDP — Frontend Page Readiness

**Review date:** 2026-12-14  
**Inventory:** 20 App Router page/layout files in the current main tree.  
**Verdict:** core screens exist, but the application is not page-complete or production-ready.

## Route inventory and readiness

| Route / area | Source present | Current assessment | Work before production |
|---|---:|---|---|
| / landing | Yes | Landing composition present | Validate product claims, pricing, CTA and responsive/accessibility behaviour. |
| /auth/login, /auth/register | Yes | UI present | Verify API integration, email verification, rate limits and secure session handling. |
| /auth/verify, /auth/forgot-password, /auth/reset-password | Yes | UI present | Verify email delivery, token expiry, one-time use and recovery security. |
| /dashboard | Yes | API-driven dashboard | Validate metrics/actions, loading/error states and server-side authorization. |
| /dashboard/deploy | Yes | Deployment form and payment initiation | Validate quote, plan, region, OS, provider mapping, payment and readiness lifecycle. |
| /dashboard/instances | Yes | Instance list | Validate pagination, filtering, empty/error states and ownership. |
| /dashboard/instances/[id] | Yes | Detail UI present | INCOMPLETE: page fetches the full instance list and filters locally; TODO calls for a single-instance endpoint. Implement authorized GET /instances/{id}. Verify every lifecycle action. |
| /dashboard/billing | Yes | Billing history UI | Verify authoritative payment ledger, receipts, refunds and currency/FX correctness. |
| /dashboard/settings | Yes | SSH key management UI | Verify key validation, ownership, storage and deletion. |
| /dashboard/support | Yes | FAQ and ticket UI | NOT READY: ticket form calls /api/support/tickets; no matching Next.js API route was found. Quick-link buttons also need working destinations/actions. |
| /admin, /admin/users | Yes | Basic admin UI | Verify server-side RBAC, audit logging and destructive-action protections. |
| /terms, /privacy | Yes | Static content routes | Review legal accuracy, links and approval. |

## Confirmed integration gaps

1. The instance detail page contains a TODO for a single-instance endpoint and currently downloads the instance collection to find one record.
2. The support page submits to /api/support/tickets; no Next.js API route exists in the inspected App Router tree. Backend route integration must be corrected.
3. Pages default to http://localhost:8000 when NEXT_PUBLIC_API_URL is missing. Production deployment must require an explicit API origin.
4. backend/main.py includes the support router twice and mutates private request-header internals in request-ID middleware; verify/fix before production.
5. UI controls and provider actions need end-to-end verification; route presence does not prove the operation works.
6. Instance password fields are stored in a plain string database column and rendered in the detail UI. Add encrypted storage and strict owner-only retrieval.
7. CI backend job is a placeholder, not a real pytest run. Push-triggered CI runs failed; no build or browser test is claimed to pass.

## Acceptance checklist

- [ ] Every route has staging smoke coverage.
- [ ] Every visible control has a verified action or is clearly disabled.
- [ ] All API calls handle loading, empty, failure, retry and unauthorized states.
- [ ] User routes enforce ownership and admin routes enforce server-side roles.
- [ ] Mobile, keyboard, screen-reader and contrast checks pass.
- [ ] Production bundle contains no localhost URL, mock response or test secret.
- [ ] Purchase-to-ready, connect, billing, support and cancellation journeys pass E2E.
