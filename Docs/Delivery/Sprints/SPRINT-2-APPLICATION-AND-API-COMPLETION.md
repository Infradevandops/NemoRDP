# Sprint 2 — Application and API Completion

**Priority:** P1. **Status:** Not complete.

## Work
- Add authorized GET /instances/{id}; stop fetching the full instance list for detail views.
- Correct duplicate support router registration and request-ID middleware implementation.
- Connect support UI to a real backend endpoint or authenticated proxy; verify rewrites before treating missing Next.js routes as a defect.
- Replace localhost API fallbacks with required deployment configuration.
- Verify signup, email verification, login, password recovery, deploy, instance detail/lifecycle, billing, SSH-key settings, support and admin flows.
- Implement a canonical billing webhook that settles payment and dispatches provisioning only after verified success.
- Add loading, empty, error, retry, unauthorized and provider-unavailable states.
- Ensure every visible control has a real action or is explicitly disabled.

## Acceptance
- [ ] Route-to-API-to-domain-action matrix complete.
- [ ] Tenant ownership and admin permissions enforced server-side.
- [ ] No localhost or mock data in production build.
- [ ] Browser E2E covers core customer and support journeys.
- [ ] No unverified feature claims in UI or pricing pages.
