# NemoRDP Implementation Audit

**Audit basis:** current `main` source inspection. CI was not run. This is not a production certification.

## Implemented foundations
- FastAPI backend, SQLAlchemy persistence, JWT authentication scaffolding.
- Celery task-based provisioning workflow and Redis integration.
- Vultr Windows and Contabo Linux adapter classes.
- Paystack integration scaffolding and billing route.
- Frontend and deployment artifacts.
- Planning documentation for beta, deployment, provider gaps and enterprise direction.

## Material implementation gaps
| Area | Observed state | Required work |
|---|---|---|
| Payment initialization | Missing Paystack key produces mock checkout/success; billing auto-marks payment successful and provisions | Fail closed; no paid side effects without verified provider transaction |
| Webhook | Billing webhook is a stub; signature verifier accepts missing secret | Implement one canonical verified webhook and payment ledger transition |
| Crypto | Static sample wallet addresses and fixed mock amount | Disable until wallet allocation, chain monitoring, confirmations, refunds and reconciliation exist |
| FX | Fixed USD/NGN conversion constant | Use a sourced, timestamped quote and store quote/fees on order |
| Provider fallback | Contabo can return fake instance ID/IP when credentials are missing | No mock success outside isolated tests; provider readiness and reconciliation |
| Linux guest setup | Shared password embedded in cloud-init; duplicate setup commands | Per-instance secret/bootstrap, hardened firewall and verified guest readiness |
| Provisioning | Task stores provider response directly and logs credentials | Durable idempotency, lifecycle state machine, encrypted secrets, redacted logs |
| Instance state | Contabo can return `provisioning` while task/email flow treats operation as completed | Do not send ready credentials until IP, guest agent/RDP and health checks pass |
| Schema lifecycle | No complete migration/rollback discipline established in inspected path | Versioned migrations, backup/restore and release migration gate |
| CI evidence | Backend job previously used a placeholder instead of running pytest; frontend job failed | Replace placeholder with executable tests; report skipped/not run honestly |

## Architecture and product gaps
- Provider selection is based mainly on OS type, not a provider capability/availability/cost scheduler.
- Plan mapping is fixed to a small set of provider SKUs; configurable CPU/RAM/storage/GPU cannot be assumed to provision as requested.
- No demonstrated provider reconciliation loop for orphaned, deleted, expired or externally modified instances.
- Provider-specific capabilities (firewall, reverse DNS, backups, startup scripts, metrics, snapshots) need an explicit capability matrix.
- Payment, instance provisioning and customer notification need a durable order/deployment state machine with idempotent side effects.

## Acceptance evidence
- Executable backend tests, not echo/placeholders.
- Paystack sandbox tests for valid, invalid, duplicate, delayed and mismatched-amount events.
- Provider contract tests with sanitized fixtures and sandbox create/readiness/terminate evidence.
- Purchase-to-ready E2E test plus retry, timeout, duplicate event and worker restart tests.
- Reconciliation and orphan cleanup tests.
