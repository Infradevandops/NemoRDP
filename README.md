# NemoRDP

NemoRDP is an RDP / cloud-desktop SaaS codebase with a FastAPI backend, frontend application, asynchronous provisioning, and Vultr/Contabo provider integrations.

## Current implementation
The repository contains the baseline account, billing, provider and provisioning foundations, alongside planning material for beta launch, deployment and provider capabilities.

**Status: engineering baseline / not production-ready.** Payment confirmation, provider readiness, credential protection, idempotency, database lifecycle and operational evidence remain incomplete. Mock payment and provider behaviour must not be used to represent a real paid deployment.

## Stack
- Backend: FastAPI, SQLAlchemy, PostgreSQL
- Jobs: Celery and Redis
- Providers: Vultr and Contabo adapters
- Payments: Paystack integration scaffolding
- Frontend: application under `frontend/`

## Setup
Use the tracked example environment files as templates. Create local runtime environment files and configure strong unique secrets, provider credentials, database/Redis URLs, payment callback URL and frontend origin. Never commit environment files, database files, signing keys or customer credentials.

## Documentation
Start with [docs/README.md](docs/README.md). Existing API, deployment, provider-gap and sprint documents remain available. The current code-backed implementation audit, security assessment and master remediation sequence are linked from the index.

## Release status
CI was not run during the latest repository remediation pass. The historical workflow contains a backend placeholder rather than a real pytest run; do not treat that placeholder as test evidence. No live provider deployment, Paystack settlement, security certification or production smoke test is claimed.

## Product direction
The roadmap may include richer provider management, GPU resources and enterprise features. A feature is available only when the frontend request, backend persistence, provider operation, customer state and acceptance evidence are all connected.

## License
See the repository license file.
