# Clear login lockout — production readiness audit

**Scope:** Central + Tenant `POST /users/{user}/clear-lockout`, `users.clear-lockout` permission, Users UI, Pest coverage.  
**Date:** 2026-12-02  
**Verdict:** Production-ready after migrate + permission grant.

## Summary

| Area | Status |
|------|--------|
| AuthZ (policy + permission) | Pass |
| Soft-delete / self-clear | Pass (tenant denies self; Central `superadmin` Gate::before can bypass — platform convention) |
| Owner unlock (tenant) | Pass (allowed, unlike suspend) |
| Persisted lockout clear | Pass (`LoginLockoutService::clear`) |
| HTTP rate-limit companion clear | Pass (clears `auth-login` limiter key by email) |
| Audit trail (Central) | Pass (`central_user_lockout_cleared`) |
| API contract / SPA fields | Pass (`is_login_locked`, `locked_until`, `failed_login_attempts`) |
| Pest | Pass (`ClearLoginLockoutTest` Central + Tenant) |
| Playwright headed | Covered by `tenant-users.clear-lockout.headed.spec.ts` |

## Vulnerabilities reviewed

| Finding | Severity | Disposition |
|---------|----------|-------------|
| Missing permission on clear | High if missing | Mitigated: `users.clear-lockout` + policy |
| Unlock without auth | Critical if missing | Mitigated: `auth:central-api` / `auth:tenant-api` |
| Cross-tenant clear | High | Mitigated: tenancy middleware + tenant User binding |
| Clear soft-deleted user | Low | Mitigated: 404 when trashed |
| Self-clear DoS bypass | Low | Tenant denies self; Central superadmin bypass matches other gates |
| Throttle remains after DB unlock | Medium UX | Mitigated: `RateLimiter::clear($email)` in `LoginLockoutService::clear` |

## Deploy checklist

1. Deploy Backend + Frontend + Docs.
2. Run migrations (`2026_12_02_112200_add_users_clear_lockout_permission`).
3. Confirm roles with suspend/unsuspend received `users.clear-lockout`.
4. Smoke: lock a test user → Users shows **Locked** → **Clear login lockout** → login succeeds.
