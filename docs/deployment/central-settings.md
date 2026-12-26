# Central Application Settings — Production Guide

## Checklist

1. Run migrations (includes `2026_07_12_160000_refactor_central_system_settings`).
2. Seed or re-seed settings: `SystemSettingsSeeder` (or full Central seeder).
3. Configure object storage: local `FILESYSTEM_DISK=public` + `php artisan storage:link`, or production `FILESYSTEM_DISK=s3`. Keep branding + profile avatars on local public storage (`FILESYSTEM_BRANDING_DISK=public`; avatars default via `FILESYSTEM_AVATAR_DISK=public`) and persist `storage/app/public` across zero-downtime deploys (see [object-storage.md](/developer-guide/object-storage)).
4. Configure **Mail** in Central UI (or via API) with production SMTP; send a test email. Set **Operator notification email** if operators should receive new feedback, beta applications, and self-service workspace signups. Leave it blank to send none of those.
5. Set Application Name, Company Name, timezone, locale, currency, date/time formats.
6. Upload App / Auth / Email / Invoice logos + favicon; set button color and support email. Empty dedicated logos reuse the Invoice / PDF logo.
7. Confirm password policy (min length / uppercase / special character) matches security policy.
8. Leave **Tenant maintenance** off unless intentionally draining the Tenant Application.
9. Confirm **Registration enabled** matches go-live policy (closed → dedicated SPA page + API `403`).

## Security

| Concern | Practice |
|---------|----------|
| SMTP password | Encrypted at rest; never returned in clear text from admin API |
| Branding uploads | Image validation (no SVG); stored via `FileUploadService` under `branding/logos`, `branding/app-logos`, `branding/auth-logos`, `branding/email-logos`, `branding/favicons`, and `branding/auth-images/{asset}` on the branding disk (`FILESYSTEM_BRANDING_DISK`) |
| Session lifetime | Applied to `config('session.lifetime')` at boot / after update |
| Maintenance | Only Tenant routes use `tenant.available` — never attach to Central |

## Ops signals

| Signal | Where |
|--------|-------|
| Wrong product title in UI | `app_name` not saved / public bootstrap not loaded |
| Emails from wrong address | Mail From settings vs env fallbacks — settings win after `applyRuntimeConfig` |
| Tenant 503 while Central works | Expected when `maintenance_mode` is on |
| Registration still open | Check `registration_enabled` and SPA `/register` route |

## Do not

- Put payment gateway secrets in Settings (use Billing → Payment Gateways).
- Run `php artisan down` for “tenant maintenance” — that would take Central down too.
- Commit real SMTP passwords or production branding assets into the repo.
