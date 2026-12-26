# Authentication — Production Guide

## Mail configuration

Password reset and invite emails require a working mailer.

Configure via Central **Settings → Mail** (or env fallbacks):

- `MAIL_MAILER`, `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`
- From name/address (system settings override runtime config)

Send a test message from Settings before go-live.

## Password reset configuration

| Setting | Purpose |
|---------|---------|
| `FRONTEND_URL` | Absolute SPA URL used in reset/invite email links |
| `auth.passwords.users.expire` | Tenant reset token lifetime (minutes) |
| `auth.passwords.central_users.expire` | Central reset token lifetime (minutes) |

Tenant links: `{FRONTEND_URL}/reset-password/{token}?email=`  
Central links: `{FRONTEND_URL}/central/reset-password/{token}?email=`

## Password policy

Central Settings → Security:

- `password_min_length`
- `password_require_uppercase`
- `password_require_special`

Enforced by `App\Rules\PasswordRule` on registration, reset, and change-password flows. Do not duplicate validation in clients beyond UX hints.

## Authentication security

- Separate Sanctum guards: `central-api` / `tenant-api`
- Separate SPA token storage keys (central vs tenant)
- Tenant workspace resolution is hybrid: host/domain first, then token context, then an explicit Workspace value or `X-Tenant-Domain` header. This supports the shared `/login` today and future custom workspace domains without changing API paths.
- Do not persist a tenant/workspace selection in `localStorage`; the SPA resolves it from the active host or the current login/request.
- Login throttling (`auth-login`, 5/minute)
- Password-gated security mutations (`auth-sensitive`, 10/minute per user): change-password, 2FA management, passkey register/delete
- Forgot/reset throttling (`6,1`)
- Soft-deleted and suspended users receive a generic credentials error
- Email verification is enforced for protected Central and tenant application endpoints; the SPA `VerifyEmailGate` **Sign out** action clears the session and navigates to the context login route
- CSRF: SPA uses Bearer tokens; stateful Sanctum cookie auth remains available when configured
- Open registration is gated by `registration_enabled`; an accepted, valid Founding Beta `invite_token` may register while it is off

## Registration and Founding Beta access

| Setting | Purpose |
|---------|---------|
| `registration_enabled` | Enables ordinary self-service workspace registration. Keep on for public launch. |
| `founding_beta_enabled` | Shows the Founding Beta action on the registration-closed screen and re-opens public beta intake. It does not enable registration by itself. Keep off for public launch. |
| `founding_beta_apply_url` | Absolute application URL for the registration-closed beta CTA (validated as URL). |
| `founding_beta_invite_ttl_days` | Invite lifetime in days (**1–90**; runtime clamp matches). |

The public application, invite preview/resend, and workspace registration endpoints are API routes using throttling and JSON. `POST /public/beta-applications` returns **403** while Founding Beta is off. Marketing-site requests do not use Sanctum cookie authentication and therefore do not require a CSRF-cookie handshake; keep allowed CORS origins explicit.

`SANCTUM_STATEFUL_DOMAINS` is only for first-party SPAs that intentionally use Sanctum's stateful cookie authentication. Do **not** add marketing or Vite development origins merely to make public beta requests work. Doing so unnecessarily makes those origins eligible for stateful-cookie handling; configure CORS for public cross-origin requests instead.

## Session configuration

| Key | Notes |
|-----|-------|
| `SESSION_DRIVER` | Prefer `database` in production |
| `SESSION_LIFETIME` | Overridden at runtime by `session_lifetime_minutes` system setting |
| `SESSION_ENCRYPT` | Enable in production if cookies are used |
| `SESSION_DOMAIN` | Set for shared parent domain if using cookie SPA auth |

API auth for the React apps is primarily Bearer token based; remember-me stores the token in `localStorage` vs `sessionStorage`.

## Two-factor authentication and passkeys

Fortify powers TOTP and passkey **Actions** only — Fortify **web routes are disabled** (`Fortify::ignoreRoutes()`). All product flows use the SPA + `/api/{central|tenant}/v1/me/*` and `/auth/*` JSON endpoints.

| Variable | Purpose |
|----------|---------|
| `PASSKEYS_RELYING_PARTY_ID` | WebAuthn relying party ID (production SPA hostname, e.g. `app.example.com`) |
| `PASSKEYS_ALLOWED_ORIGINS` | Comma-separated allowed SPA origins for WebAuthn ceremonies (include Branded custom domains) |
| `PASSKEYS_USER_HANDLE_SECRET` | Optional. Leave unset to use `APP_KEY`. Only set a dedicated value if you need handles stable across `APP_KEY` rotations; do not invent a new secret after passkeys are already registered unless you understand the trade-off |

Requirements:

- SPA served over **HTTPS** in production (WebAuthn secure context)
- `FRONTEND_URL` and `APP_URL` must match deployed origins
- When tenants use Branded custom domains, add each HTTPS SPA origin to `PASSKEYS_ALLOWED_ORIGINS`
- Shared-host tenant passkey login (`app.example.com/#/login`) does **not** require `X-Tenant-Domain`; the API binds the workspace from the verified passkey user

Production readiness checklists: [User security settings](/deployment/user-security-settings-production-readiness) · [Tenant passkey shared-host](/deployment/tenant-passkey-shared-host-production-readiness).

## Checklist

- [ ] `FRONTEND_URL` points at the production SPA
- [ ] Mail delivers reset emails to a real inbox
- [ ] Registration enabled and Founding Beta enabled match public-launch policy
- [ ] Outstanding Founding Beta invite lifetime still matches operator policy
- [ ] Marketing/Vite origins are absent from `SANCTUM_STATEFUL_DOMAINS`
- [ ] Password policy matches compliance requirements
- [ ] Rate limiters confirmed under load
- [ ] Central (`/central/login`) and tenant (`/login`, including Workspace entry) both verified
- [ ] `PASSKEYS_RELYING_PARTY_ID` and `PASSKEYS_ALLOWED_ORIGINS` set for production SPA origins (including Branded domains)
- [ ] TOTP login challenge and passkey register/login smoke-tested on staging HTTPS
- [ ] Workspace host resolution verified for a platform subdomain and at least one custom-domain candidate
- [ ] Central and tenant email-verification gates verified
