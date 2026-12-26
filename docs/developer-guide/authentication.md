# Authentication

Tenant and Central authentication are fully isolated: separate route trees, Sanctum guards, user models, password-reset brokers, and SPA token storage.

## Architecture

| Concern | Tenant Application | Central Application |
|---------|--------------------|---------------------|
| SPA routes | `/login`, `/register`, `/forgot-password`, `/reset-password/{token}` | `/{prefix}/login`, `/{prefix}/forgot-password`, `/{prefix}/reset-password/{token}` (default prefix `central`) |
| API prefix | `/api/tenant/v1` | `/api/central/v1` |
| Guard | `tenant-api` | `central-api` |
| User model | `App\Models\User` (`users`) | `App\Models\CentralUser` (`central_users`) |
| Password broker | `users` | `central_users` |
| SPA token key | `dc_saas_token_tenant` | `dc_saas_token_central` |
| Token name | `tenant-token` | `central-token` |

A tenant login never authenticates a Central administrator, and a Central login never authenticates a tenant user.

`/login` is the shared tenant entry point. Central login lives under the configurable SPA path prefix (default `/central/login` locally with Vite BrowserRouter, or `/#/central/login` in production HashRouter builds) and never accepts a workspace.

### Custom Central path prefix (per install)

Operators who sell/host the platform can obscure the Central UI the same way WHMCS customizes `/admin`:

| Layer | Env | Example |
|-------|-----|---------|
| SPA (`config.js` / Vite) | `VITE_CENTRAL_PATH_PREFIX` | `dc-s87s` → prod `/#/dc-s87s/login`, local Vite `/dc-s87s/login` |
| API (password-reset / verify emails) | `CENTRAL_PATH_PREFIX` | must match the SPA value |

Keep both in sync on every install. Invalid or tenant-reserved prefixes fall back to `central`. **API routes stay `/api/central/v1`** — only the SPA path changes. This is obscurity, not a substitute for strong passwords, lockout, or MFA.

### Failed Central login alerts

Wrong-password attempts against a live Central account email:

- The targeted `CentralUser`
- Platform `support_email` (when set and different from the user)

Ordinary failures are throttled (one mail per account+IP per 15 minutes). Account lockouts always notify. Set **Central → Settings → Support email** so operators see probes even when the secret SPA path is guessed.

Persisted lockouts live on `central_users` / `users` (`failed_login_attempts`, `locked_until`; `LoginLockoutService`, 5 attempts → 15 minutes). Admins with `users.clear-lockout` can clear them via `POST /api/{central|tenant}/v1/users/{user}/clear-lockout` (Users UI: **Clear login lockout**). Central operators with `tenants.update` can clear any workspace user’s lockout via `POST /api/central/v1/tenants/{tenant}/clear-user-lockout` `{ email }` (tenant detail **Clear login lockout**), or the owner shortcut `POST …/clear-owner-lockout`. Production checklist: [Clear login lockout audit](/developer-guide/clear-login-lockout-audit).

```mermaid
flowchart LR
  subgraph SPA
    TAuth["/login /register /reset-password"]
    CAuth["/{prefix}/login /{prefix}/reset-password"]
    TDash["/dashboard widgets"]
    CAdmin["/{prefix}/dashboard …"]
  end

  subgraph API
    TAPI["tenant-api + User"]
    CAPI["central-api + CentralUser"]
    Reg["POST /public/register-workspace"]
  end

  TAuth --> TAPI
  CAuth --> CAPI
  TAuth -->|register| Reg
  Reg --> TAPI
  TAPI --> TDash
  CAPI --> CAdmin
```

## Guards

Defined in `config/auth.php`:

- `central-api` — Sanctum driver, `central_users` provider
- `tenant-api` — Sanctum driver, `users` provider

Tenant routes also run `tenancy` + `tenant.available`. Workspace resolution prefers the request host (including future custom domains), then the authenticated token's workspace, then the submitted `workspace` value or `X-Tenant-Domain` header. **Login, forgot-password, and reset-password** resolve the workspace from a globally unique tenant user email **before** any client `X-Tenant-*` / `workspace` hint (same as the shared SPA on `app.elosync.com`), so a leftover localStorage domain from another workspace cannot bind the wrong tenant. Unknown emails on those routes do not fall back to a stale header. Central routes run `central.domain`.

When a Bearer token is present, that token's workspace wins even if `X-Tenant-Domain` points at another tenant (shared-host SPA + Central impersonation). The SPA also omits `X-Tenant-Domain` whenever a Bearer is attached. A true missing-workspace case with no Bearer still returns **400** with `code: workspace_required`; the SPA treats that as session expiry on authenticated API calls (not `skipAuth`) so idle token-clear races hard-redirect to login instead of toasting.

Tenant and Customer Portal token TTL come from the workspace `session_lifetime_minutes` setting (`1`–`43200`; never-expire `0` is rejected and legacy zeros migrate/clamp to `120`), falling back to Central when unset. Remember-me still extends a positive TTL to at least 30 days. The SPA idle monitor uses the same minutes value but **clamps** the `setTimeout` delay to the browser 32-bit signed max (~24.8 days / 35791 minutes) so a 30-day setting cannot overflow and log users out immediately after sign-in.

The tenant SPA always stores the bearer token in **`localStorage`** (`dc_saas_token_tenant`) so new browser tabs share the same session. **Keep me signed in for 30 days** only affects the `remember` flag sent at login (server TTL). Central tokens still use `localStorage` when remember-me is checked and `sessionStorage` otherwise. Legacy tenant tokens found only in `sessionStorage` are promoted to `localStorage` on read.

Spatie roles/permissions are isolated by `guard_name` (`central-api` vs `tenant-api`).

## Registration

`POST /api/central/v1/public/register-workspace` honours `registration_enabled` for ordinary self-service registration. Public launch keeps registration on. It also accepts an optional `invite_token`; a valid accepted, unexpired, unactivated Founding Beta invite bypasses disabled open registration:

1. Creates workspace + domain
2. `TenantProvisioningService` — billing profile, default-included modules (Leads, Tasks, ToDos), authorization defaults, module seed data
3. `TenantAuthBootstrapService::createOwner` — owner `User` with workspace `superadmin` role (roles must already exist)
4. Returns Sanctum `tenant-token` for immediate SPA login

Login and subsequent authenticated requests **do not** create or repair roles/permissions. See [tenant-provisioning.md](/developer-guide/tenant-provisioning).

Required body fields: `company_name`, `owner_name`, `email`, `password`, `password_confirmation`. The invite-led path adds `invite_token` (64 characters), requires the submitted email to match the beta application, and atomically marks the application activated after provisioning.

When registration is disabled and no invite token is supplied, the API returns 403 with message *We are not currently accepting new registrations.* The SPA `/register` route redirects to `/registration-closed`; tokenized invite links may still open registration.

## Password reset

On the shared tenant SPA (`/forgot-password`, `/reset-password/{token}`), users enter **email only**. `InitializeTenancy` resolves the workspace from that email the same way login does. Unknown emails still return the generic “If the email address you entered is registered with us…” success (no `workspace_required`). Reset emails may include `?workspace=` as a hint; it is not required to complete the reset. The reset form always uses the token from the current URL so HashRouter navigations cannot keep a stale hidden token. Password-reset notifications (tenant, Central, and Customer Portal) send **in the HTTP request** (not the `emails` queue) so a missing Horizon worker cannot leave a reset token without mail. Tenant and portal reset mail always use the **Central** mail provider — never the workspace custom SMTP/Postmark — so workspaces that have not configured mail still receive reset links.

| Step | Tenant | Central |
|------|--------|---------|
| Request | `POST /api/tenant/v1/auth/forgot-password` (`{ email }`) | `POST /api/central/v1/auth/forgot-password` |
| Email link | `{FRONTEND_URL}/reset-password/{token}?email=` | `{FRONTEND_URL}/central/reset-password/{token}?email=` |
| Reset | `POST /api/tenant/v1/auth/reset-password` | `POST /api/central/v1/auth/reset-password` |

Both reset endpoints use `App\Rules\PasswordRule`, which reads Central settings (`password_min_length`, `password_require_uppercase`, `password_require_special`) plus always-on complexity rules.

Set `FRONTEND_URL` in the backend `.env` so reset/invite emails open the SPA.

## Profile avatar

Authenticated users can upload a profile picture on **Profile**. Multipart endpoints:

- `POST /api/central/v1/me/avatar` and `POST /api/tenant/v1/me/avatar` (`file`: jpg/jpeg/png/webp, max 2 MB)
- `DELETE /api/{central|tenant}/v1/me/avatar`

Stored via `UserAvatarService` under `central/users/{id}/avatars/` or `tenants/{tenantId}/users/{id}/avatars/` on the **avatar disk** (`FILESYSTEM_AVATAR_DISK`, default `public`). Avatars are never written to S3 when `FILESYSTEM_DISK=s3`. Serve them from `{APP_URL}/storage/...` and keep `storage/app/public` on shared/persistent storage across zero-downtime deploys. Login and `GET /me` return an absolute `avatar_url`; the SPA resolves relative asset URLs against the API origin so the topbar and sidebar show the photo instead of initials.

## User security settings (2FA, passkeys, sessions)

Profile **Security** tab (tenant + Central) exposes password change, TOTP two-factor authentication, passkey management, and browser session revocation. All destructive/setup actions require the current password.

| Area | Tenant | Central |
|------|--------|---------|
| Sessions | `GET/DELETE /api/tenant/v1/me/sessions*` | `GET/DELETE /api/central/v1/me/sessions*` |
| Two-factor | `GET/POST/DELETE /api/tenant/v1/me/two-factor*` | same under `/api/central/v1` |
| Login challenge | `POST /api/tenant/v1/auth/two-factor/challenge` | `POST /api/central/v1/auth/two-factor/challenge` |
| Passkeys (manage) | `GET/POST/DELETE /api/tenant/v1/me/passkeys*` | same under `/api/central/v1` |
| Passkeys (login) | `GET/POST /api/tenant/v1/auth/passkeys/login*` | `GET/POST /api/central/v1/auth/passkeys/login*` |

**Sessions** — Sanctum `personal_access_tokens` with `token_type = session`; metadata columns `ip_address`, `user_agent`, `last_active_at`. Integration and impersonation tokens are excluded from listings. Profile password change **always** revokes other sessions and integration API tokens (client `revoke_other_sessions` is ignored). Confirming or disabling 2FA also revokes other sessions + integration tokens. Profile email change requires `current_password`, clears `email_verified_at`, and sends a verification email. `session.last_active` middleware throttles `last_active_at` updates on `/me/*`.

**Integration API tokens** — Created with scoped Sanctum abilities (`integration`, not `*`). Middleware `deny.integration` blocks users/roles/impersonation/developers routes (`403` `integration_token_forbidden`). Tokens are revoked on profile password change, role change, admin password reset, and suspend.

**Deferred (Security PR-4)** — Impersonation `resumeToken` remains client-held in SPA storage; move to a server-side resume session when hardening leftovers land.

**Two-factor** — Fortify `TwoFactorAuthenticatable` on `User` and `CentralUser` (headless API only; Fortify web routes are not mounted). Password login returns `{ two_factor_required: true, challenge_token }` when TOTP is confirmed; `POST /auth/two-factor/challenge` issues the normal login payload. On tenant APIs, tenancy may be resolved from the challenge token’s stored `tenant_id` (same as email-based login) so shared SPAs do not need a workspace header on the challenge step.

**Passkeys** — `laravel/passkeys` with polymorphic `passkeyable` on `users` and `central_users`. SPA ceremonies use cache-backed `options_token` (5 minutes). Passkey login issues a normal Sanctum session token and **skips TOTP** when WebAuthn succeeds. Requires HTTPS and `config/passkeys.php` `allowed_origins` aligned with `FRONTEND_URL` / tenant hosts. On the shared-host tenant SPA, `GET/POST /api/tenant/v1/auth/passkeys/login*` work **without** `X-Tenant-Domain`: options are discoverable, and login binds the workspace from the verified passkey user’s `tenant_id` (same idea as email-based password login / 2FA challenge). A conflicting workspace header still fails closed.

**Auto-enroll after password login** — Tenant and Central `LoginResource` expose `user.passkeys_enabled`. The SPA, after a successful password (or password + 2FA) login, calls the existing authenticated register ceremony when WebAuthn is supported and `passkeys_enabled` is false, reusing the password just entered (still required by `POST /me/passkeys`). Dismissal is remembered in `localStorage` per context+user so cancelled prompts do not repeat; failures never block navigation to the dashboard.

**Audit** — `two_factor_enabled`, `two_factor_disabled`, `passkey_registered`, `passkey_deleted`, `session_revoked`, `sessions_revoked_others` via `PlatformAuditService`.

## Email verification

Tenant `User` and Central users implement `MustVerifyEmail`. Verification is required before protected Central and tenant application APIs can be used. Routes:

- `GET /api/tenant/v1/auth/email/verify/{id}/{hash}` (signed)
- `POST /api/tenant/v1/me/email/verification-notification` (self-service resend)
- `POST /api/tenant/v1/users/{user}/resend-verification` (`users.verify`; throttled `6,1`)
- `POST /api/tenant/v1/users/{user}/verify-email` (`users.verify`; manual mark verified)

Admin verify/resend cannot target self or (for non-owners) the workspace owner. Manual verify and resend write platform audit events `tenant_user_email_verified` / `tenant_user_verification_resent`.

## Impersonation compatibility

Login and registration issue tokens through `TenantAuthBootstrapService::issueAccessToken()` only — that service has **no authorization side effects**.  
`ImpersonationService` (Central) reuses the same token helper for Central → Tenant owner handoff when issuing a tenant token.

### Central platform impersonation

Central administrators with `impersonation.start` impersonate a workspace owner via `POST /api/central/v1/tenants/{tenant}/impersonate` (required `reason`, 5–1000 chars). The SPA:

1. Clears the Central admin bearer from browser storage (do **not** stash it as `resumeToken`) and swaps to the short-lived tenant bearer from the start response.
2. Clears any prior `dc_saas_tenant_domain` hint and sets it from the start response `workspace.domain` / `workspace.slug` so subsequent tenant calls target the impersonated workspace.
3. Ends with `POST /api/central/v1/impersonation/{id}/return` authenticated by the active tenant impersonation PAT (not the Central admin bearer). The response includes a fresh `central_token`.
4. Applies `central_token` locally and redirects to `/central/dashboard`. If return fails, impersonation state is cleared and the admin must sign in again.

`POST /api/central/v1/impersonation/{id}/end` remains for Central-authenticated operators ending a session without issuing a resume token.

History and audit surfaces (tenant details tabs):

| Endpoint | Permission | Notes |
|----------|------------|-------|
| `GET /api/central/v1/tenants/{tenant}/impersonation-sessions` | `impersonation.list` | Paginated; reason, admin, start/end, duration; **no tokens**; `is_active` / `is_expired` reflect `ended_at` and `expires_at` |
| `GET /api/central/v1/tenants/{tenant}/audit-logs` | `tenants.read` | Paginated platform `activity_log` rows scoped to the workspace |

List responses for audit logs **allowlist** `properties` keys (reason, impersonation session ids, duration, `tenant_id`, actor/ip metadata, module/subscription hints). Nested `before` / `after` blobs and other unreviewed keys are omitted from the API payload. Full write-path audit rows are unchanged; only the Central list resource redacts.

See [Central API v1 — Impersonation](/api/central-v1#impersonation) and [Admin UI — Tenant details](/user-guide/admin-ui#tenants).

### Tenant user impersonation

Workspace owners (permission `users.impersonate`) can start a same-workspace session as another non-owner user via `POST /api/tenant/v1/users/{user}/impersonate`. The SPA swaps to the returned `target_token` without stashing the actor bearer, then restores via `POST /api/tenant/v1/user-impersonation/{id}/return` (returns `actor_token`). Nested impersonation is blocked when the active bearer token name is `impersonation` or `user-impersonation`. Owner targets are always refused. Admin password reset revokes the target’s tokens. Role grant/clone/assign and privileged email changes follow the [privilege ceiling](/api/tenant-v1-users#privilege-ceiling-roles--users). See [Tenant Users API](/api/tenant-v1-users#user-impersonation-login-as-user).

## Content-Security-Policy (remaining gap)

Portal/project HTML is sanitized (Security PR-1). A strict browser CSP (`script-src 'self'`, etc.) is still **deferred**: the SPA, Vite, passkeys, and third-party embeds need a dedicated header pass (CDN/Nginx + SPA meta) rather than a small API-only header. Track as a follow-up; do not claim CSP is enforced yet.

## Email uniqueness (enumeration note)

- **Tenant staff (`users.email` / `users.username`)** and **Central admins (`central_users.email`)** are **platform-global unique** (login resolution by email). Unique rules are intentionally not tenant-scoped.
- User create/update FormRequests **authorize before** unique validation so unauthorized callers get `403` instead of a `422` unique probe.
- Public workspace registration still validates owner email uniqueness globally.

## Token ↔ workspace binding

Sanctum tenant tokens are not intrinsically bound to a workspace. Authenticated tenant routes use middleware `tenant.user` (`EnsureTenantUserBelongsToCurrentTenant`) so a token issued for workspace A is rejected (401) if tenancy were initialized to workspace B. With a Bearer present, `InitializeTenancy` initializes from the token (not a conflicting header), so impersonation and shared-host sessions stay consistent.

`InitializeTenancy` re-resolves the tenant on every request. Without a Bearer, clients may still swap `X-Tenant-Domain` on the shared API host for public/accept-link flows.

The SPA does not persist a workspace identifier in `localStorage`. It derives workspace context from the current host or the explicitly supplied login/request workspace, preventing stale browser state from selecting a different workspace.

## Rate limiting

- Login: `throttle:auth-login` (5/minute by email or IP)
- Forgot/reset password: `throttle:6,1`
- Register workspace: `throttle:10,1`

## Tenant dashboard

`GET /api/tenant/v1/dashboard` (auth + verified + subscription + `dashboard.view`) returns welcome copy, workspace info, installed modules, a **widget registry** (module + permission + assignee scoped), and overall `scope`. See [tenant-v1-dashboard.md](/api/tenant-v1-dashboard).
