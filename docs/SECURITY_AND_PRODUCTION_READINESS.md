# NemoRDP Security and Production Readiness

**Current assessment: NOT PRODUCTION READY.**

## Critical blockers
1. **Tracked environment files:** `.env` and `.env.prod` are present in the Git tree. Remove from the current tree, rotate every potentially exposed credential, and assess history exposure. Deleting latest versions does not remove historical blobs.
2. **JWT secret:** backend configuration contains a hardcoded fallback signing key. Require a high-entropy deployment secret and fail startup when absent.
3. **Payment bypass:** missing Paystack configuration can generate mock success; billing marks payment successful and queues provisioning. This is a direct revenue and infrastructure-abuse risk.
4. **Webhook authenticity:** signature verification accepts requests when the secret is absent; billing webhook itself is a stub.
5. **Guest password:** cloud-init embeds a fixed Linux account password. Replace with per-instance bootstrap credentials or key-based setup.
6. **Credential handling:** task logs provider results containing credentials; instance passwords are stored as ordinary database fields. Remove logging, encrypt secrets at rest, restrict access and rotate credentials.
7. **Mock provider responses:** Contabo missing-credential paths return fake instance data and several lifecycle methods can report success without a provider call.
8. **Tracked local database:** root `nemordp.db` is committed. Confirm it contains no customer/test secrets or personal data; remove it from version control and rotate/reset any exposed records as appropriate.

## High priority
- Idempotent payment ledger and canonical webhook.
- Verify provider-side amount, currency, reference and transaction status.
- Database migrations for secret encryption and lifecycle/payment fields.
- Tenant/instance ownership authorization tests.
- Configurable CORS, callback URLs and production origins.
- Remove fixed FX assumptions; price from auditable provider cost and FX snapshots.
- TLS ingress, security headers, secret redaction, rate limits and audit trails.
- Readiness/liveness endpoints that correctly represent database and queue availability.
- Backups, restore drill, provider reconciliation, monitoring and incident response.

## Release gate
No real customer billing or provisioning until secret rotation, payment verification, provider authenticity, credential protection, idempotency, live provider readiness, backup recovery and security review are evidenced.

## Explicit non-claims
This review did not inspect live provider accounts, Paystack configuration, deployed infrastructure, database contents, secret-manager state, or production traffic. Those remain unverified.
