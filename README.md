# NemoRDP

NemoRDP is an RDP / cloud-desktop SaaS codebase with a FastAPI backend, frontend application, asynchronous provisioning, and external provider integrations.

**Status: engineering baseline / not production-ready.** Payment settlement, provider readiness, credential protection, idempotency, database lifecycle and operational evidence remain incomplete.

## Initial launch model
The initial launch is based on NemoRDP's own external-provider API integrations. The product must complete its payment, provisioning, support, security and customer lifecycle independently. Do not treat a future infrastructure strategy or an integration with another platform as a launch dependency.

## Stack
- Backend: FastAPI, SQLAlchemy, PostgreSQL
- Jobs: Celery and Redis
- Providers: Vultr and Contabo adapters
- Payments: Paystack integration scaffolding
- Frontend: application under frontend/

## Setup
Use tracked example environment files as templates. Configure strong unique secrets, provider credentials, database/Redis URLs, payment callback URL and frontend origin. Never commit runtime environment files, database files, signing keys or customer credentials.

## Documentation
Start with [Docs/README.md](Docs/README.md). Active sprint sequencing is in [Docs/Delivery/Sprints/README.md](Docs/Delivery/Sprints/README.md). Internal business and platform planning is separated under [Docs/Internal](Docs/Internal/README.md). Historical overlapping sprint documents are archived and are not active execution plans.

## Release status
CI was not intentionally run for the documentation restructuring. The historical workflow contains a backend placeholder rather than a real pytest run; do not treat that placeholder as test evidence. No live provider deployment, Paystack settlement, security certification or production smoke test is claimed.

## Product direction
A feature is available only when frontend request, backend persistence, provider operation, customer state and acceptance evidence are all connected.

## License
See the repository license file.
