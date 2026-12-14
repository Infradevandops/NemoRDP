# Sprint 0 — Security and Repository Containment

**Priority:** P0. **Status:** Partially complete; open evidence remains.

## Work
- Review Git history, branches, tags, releases, Actions artifacts, logs and backups for historical secrets or customer data.
- Rotate potentially exposed Paystack, provider, database, SMTP and signing credentials.
- Confirm runtime secrets, keys, certificates and databases are excluded while safe example templates remain tracked.
- Review mock/test/debug endpoints and disable them in production.
- Encrypt RDP credentials at rest; restrict retrieval and redact logs.
- Add tenant ownership/admin authorization tests.
- Adopt versioned migrations and rollback procedure.

## Acceptance
- [ ] Credential rotation and history review recorded.
- [ ] No secrets/customer data in current tracked files or release artifacts.
- [ ] Production config fails closed when required secrets are absent.
- [ ] Credential storage/retrieval is encrypted, authorized and audited.
- [ ] Migration and rollback rehearsed in disposable environment.
