# Clear login lockout — production readiness audit

**Scope:** Central + Tenant `POST /users/{user}/clear-lockout`, Central `POST /tenants/{tenant}/clear-owner-lockout` + `clear-user-lockout`, `users.clear-lockout` / `tenants.update`, Users + tenant-detail UI, Pest coverage.  
**Date:** 2026-12-02 (updated for Central any-user unlock)  
**Verdict:** Production-ready after migrate + permission grant.

## Summary

| Area | Status |
|------|--------|
| AuthZ (policy + permission) | Pass (`users.clear-lockout` in central + tenant permission configs; owner unlock uses `tenants.update`) |
| Soft-delete / self-clear | Pass (tenant denies self; Central `superadmin` Gate::before can bypass — platform convention) |
| Owner unlock (tenant) | Pass (allowed by design for recovery; documented) |
| Owner unlock (Central) | Pass (`clear-owner-lockout` + tenant detail button when `owner.is_login_locked`) |
| Any workspace user unlock (Central) | Pass (`clear-user-lockout` by email + always-visible tenant detail dialog) |
| Persisted lockout clear | Pass (`LoginLockoutService::clear`) |
| HTTP rate-limit companion clear | Pass (clears `auth-login` limiter key by email) |
| Clear-lockout route throttle | Pass (`throttle:10,1` on Central + Tenant user clear + Central owner clear) |
| Audit trail (Central) | Pass (`central_user_lockout_cleared`, `workspace_owner_lockout_cleared`, `workspace_user_lockout_cleared`) |
| Audit trail (Tenant) | Pass (`tenant_user_lockout_cleared`) |
| API contract / SPA fields | Pass (`is_login_locked`, `locked_until`, `failed_login_attempts` on users + tenant `owner`) |
| Pest | Pass (`ClearLoginLockoutTest` Central + Tenant; `TenantClearOwnerLockoutTest`; `TenantClearUserLockoutTest`) |
| Playwright headed | Covered by `tenant-users.clear-lockout.headed.spec.ts` |

## Vulnerabilities reviewed

| Finding | Severity | Disposition |
|---------|----------|-------------|
| Missing permission on clear | High if missing | Mitigated: `users.clear-lockout` + policy |
| Unlock without auth | Critical if missing | Mitigated: `auth:central-api` / `auth:tenant-api` |
| Cross-tenant clear | High | Mitigated: tenancy middleware + tenant User binding + Pest isolation case |
| Clear soft-deleted user | Low | Mitigated: 404 when trashed |
| Self-clear DoS bypass | Low | Tenant denies self; Central superadmin bypass matches other gates |
| Throttle remains after DB unlock | Medium UX | Mitigated: `RateLimiter::clear($email)` in `LoginLockoutService::clear` |
| Missing tenant audit | Medium hardening | Mitigated: `tenant_user_lockout_cleared` |
| Unthrottled clear endpoint | Low hardening | Mitigated: `throttle:10,1` |
| Auto-grant via suspend/unsuspend | Medium hardening | Accepted: migration grants to roles already holding suspend/unsuspend |
| Owner unlock by non-owner admin | Low design | Accepted: recovery path; audited |

## Deploy checklist

1. Deploy Backend + Frontend + Docs.
2. Run migrations (`2026_12_02_112200_add_users_clear_lockout_permission`).
3. Confirm roles with suspend/unsuspend received `users.clear-lockout`.
4. Smoke: lock a test user → Users shows **Locked** → **Clear login lockout** → login succeeds.
5. Smoke: lock a workspace owner → Central tenant detail shows **Clear owner lockout** → owner can sign in.
6. Smoke: lock a non-owner member → Central tenant detail **Clear login lockout** with that email → member can sign in.
