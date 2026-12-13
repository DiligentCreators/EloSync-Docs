# Tenant Passkey Shared-Host Login — Production Readiness

Audit date: **2026-12-13** · Branch: `fix/tenant-passkey-shared-host-login`

## Verdict

**Production-ready** after remediation in this change set. Ship **EloSync-Backend** and **EloSync-Docs** together. No Frontend change required: the SPA already calls tenant passkey login with `skipAuth` and optional `X-Tenant-Domain`.

## Problem

On `https://app.elosync.com/#/login` (shared SPA host), logout clears `dc_saas_tenant_domain`. Password login can resolve the workspace from email; passkey login cannot. Production returned:

```json
{"message":"Workspace context is required.","code":"workspace_required"}
```

Central passkey login was already fine. ENV (`PASSKEYS_RELYING_PARTY_ID`, origins, Redis cache) was correct.

## Scope

| Surface | Change |
|---------|--------|
| `InitializeTenancy` | Passkey options/login may proceed when no workspace is resolved yet |
| Tenant `PasskeyLoginController` | After WebAuthn, bind tenancy from verified `User.tenant_id`; unavailable workspaces return `workspace_unavailable` |
| `Passkey::user()` | Morph load ignores `TenantScope` so wrong-header ceremonies fail closed in the controller |
| Docs | Developer + deployment notes; this audit page |

## Security audit

| Area | Result |
|------|--------|
| Auth bypass | Bypass of `workspace_required` limited to `tenant.auth.passkeys.login.options` / `.login` |
| Tenant isolation | Session only after verified passkey user + available workspace + `user.tenant_id` match |
| Conflicting `X-Tenant-*` | Still fail closed (generic credentials error) |
| Central vs tenant | Non-`User` passkeyables rejected on tenant login |
| Disclosure | Options stay discoverable (empty `allowCredentials`); no tenant enumeration |
| Throttle | Existing `throttle:auth-login` retained |

**Security Review:** no severity-ranked findings on the deferred-bind design.

**Bugbot follow-ups fixed before ship:**

| Severity | Finding | Fix |
|----------|---------|-----|
| Medium | Suspended workspace returned misleading `workspace_required` | `unavailablePayload()` → 403 + `workspace_unavailable` |
| Medium | Conflict path / `TenantScope` on passkey owner morph | `Passkey::user()` without global scopes |
| Low | Late `tenancy()->initialize()` skipped runtime settings | `TenantSettingService::applyRuntimeConfig()` |
| Low | Missing runtime `instanceof User` | Explicit guard before bind |

**Post-deploy 500 (2026-12-13):** `PasskeyVerified` TypeError when `$passkey->user` was null under shared-host login. Fixed with `App\Actions\Auth\VerifyPasskey` (bound over the package action) that resolves the owner with `withoutGlobalScopes()` and fails closed via `InvalidPasskeyException` instead of a 500.

## Environment (unchanged)

| Variable | Production expectation |
|----------|------------------------|
| `PASSKEYS_RELYING_PARTY_ID` | SPA host, e.g. `app.elosync.com` |
| `PASSKEYS_ALLOWED_ORIGINS` | `https://app.elosync.com` (+ branded origins) |
| `PASSKEYS_USER_HANDLE_SECRET` | Leave unset (uses `APP_KEY`) unless handles must survive key rotation |
| `CACHE_STORE` | Shared store (`redis`) for `options_token` |
| `FRONTEND_URL` / `APP_URL` | HTTPS SPA + API origins |

## Checklist

- [x] Shared-host options succeed without `X-Tenant-Domain`
- [x] Shared-host login binds workspace from verified user
- [x] Conflicting workspace header fails closed
- [x] Unavailable workspace returns `workspace_unavailable`
- [x] Pest: `tests/Feature/Tenant/Auth/PasskeyLoginTest.php`
- [x] Docs + changelog updated
- [ ] Manual prod smoke after deploy: register passkey → sign out → **Sign in with passkey** on `#/login`

## Related

- [Authentication (developer)](/developer-guide/authentication)
- [Deployment — Authentication](/deployment/authentication)
- [User security settings production readiness](/deployment/user-security-settings-production-readiness)
- [Changelog](/changelog/)
