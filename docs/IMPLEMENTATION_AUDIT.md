# NemoRDP — Implementation Audit

**Audit basis:** current main source and frontend route tree, reviewed 2026-12-14. CI was not intentionally run. This is not production certification.

## Implemented foundations
- FastAPI backend, SQLAlchemy persistence and JWT authentication.
- Celery task-based provisioning and Redis integration.
- Vultr Windows and Contabo Linux provider adapter classes.
- Paystack initialization scaffolding and billing routes.
- Frontend customer/admin route foundations and Docker/deployment artifacts.
- 20 App Router page/layout files.

## Material implementation gaps

| Area | Current observation | Required work |
|---|---|---|
| Payment initialization | Missing Paystack configuration now fails closed; crypto checkout is disabled | Complete provider-side verification, payment ledger, canonical webhook, idempotency and refunds |
| Billing webhook | Billing router webhook returns only received; no payment settlement/provisioning transition occurs | Implement one canonical signed webhook with atomic payment transition |
| Other webhook route | Separate webhook has incomplete metadata and duplicate-processing approach | Consolidate and retire duplicate path after compatibility review |
| FX/callback | Fixed USD/NGN mock rate and localhost callback remain | Sourced timestamped FX quote and configured public callback |
| Provider readiness | Provider adapters exist but readiness/lifecycle behaviour is not proven end-to-end | Sandbox contract tests, readiness polling, truthful state and reconciliation |
| Linux guest setup | Static shared password removed; generated per-instance password is used | Encrypt it at rest and ensure secure retrieval/rotation |
| Credential handling | Instance model stores password in a normal string field | Managed-key encryption, strict retrieval, audit and retention |
| Provisioning | Celery task exists but durable job/idempotency/reconciliation are not established | State machine, outbox, retries, compensation and orphan cleanup |
| Schema lifecycle | Startup calls Base.metadata.create_all; no versioned migration system was found | Add migrations and rollback gate |
| Backend wiring | Support router is included twice; request-ID middleware mutates private request-header internals | Correct duplicate route and middleware implementation |
| CI evidence | Backend workflow echoes a placeholder instead of executing pytest | Replace placeholder with real tests; do not mark placeholder as pass |

## Frontend and route findings
- 20 page/layout files exist. See [Frontend Page Readiness](FRONTEND_PAGE_READINESS.md).
- Instance detail page fetches the entire instance list and filters locally; a TODO requests a single-instance endpoint. Add authorized GET /instances/{id}.
- Support ticket form calls /api/support/tickets, but no matching Next.js App Router API route was found in the tracked tree.
- Many pages fall back to http://localhost:8000 if NEXT_PUBLIC_API_URL is absent.
- UI presence does not prove backend authorization, provider side effects or error handling.

## Acceptance evidence required
- Backend unit/integration tests against PostgreSQL and Redis.
- Payment tests for valid, invalid, duplicate, delayed, refunded and mismatched events.
- Provider contract and sandbox create/readiness/lifecycle/terminate tests.
- Purchase-to-ready browser E2E, retries, worker restart and compensation.
- Tenant isolation/admin authorization tests.
- Frontend lint, unit tests, production build and route smoke tests.
