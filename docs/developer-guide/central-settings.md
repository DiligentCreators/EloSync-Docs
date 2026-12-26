# Central Application Settings — Developer Guide

## Core types

| Piece | Role |
|-------|------|
| `App\Support\SystemSettingDefinitions` | Catalog of keys, groups, types; obsolete key list; sensitive keys |
| `App\Services\Central\SystemSettingService` | Cache, typed get/set, runtime config, public bootstrap, branding uploads, password defaults |
| `App\Services\Storage\FileUploadService` | Disk-agnostic store/replace/delete/url for branding and future uploads |
| `SystemSettingController` | Admin list/update, test-mail, branding upload |
| `PublicSettingsController` | `GET /public/settings`, gated workspace registration |
| `EnsureTenantApplicationAvailable` | Tenant API `503` when `maintenance_mode` |
| `App\Rules\PasswordRule` | Centralized password policy from settings |
| `App\Mail\SystemSettingsTestMail` | Test message using company/support branding |

## Boot

`AppServiceProvider::boot()` calls:

```php
$settings->applyRuntimeConfig();
$settings->configurePasswordDefaults();
```

`applyRuntimeConfig()` overlays `app.name`, timezone, locale, session lifetime, Cashier currency, and mail via `EmailManager` (SMTP / Postmark / Mailgun / log / array / sendmail).

`Password::defaults()` and `PasswordRule` both read live settings (min length, uppercase letter, special character).

## Admin API

| Method | Path | Notes |
|--------|------|-------|
| GET | `/api/central/v1/system-settings` | Masked secrets |
| PUT | `/api/central/v1/system-settings` | `{ "settings": { "key": value } }` |
| POST | `/api/central/v1/system-settings/test-mail` | `{ "email": "…", "settings"?: {…} }` — structured result; optional unsaved draft |
| POST | `/api/central/v1/system-settings/branding/{asset}` | Multipart `file` → `FileUploadService`. Assets: `logo`, `app-logo`, `auth-logo`, `email-logo`, `favicon`, `auth-image-login`, `auth-image-register`, `auth-image-forgot-password`, `auth-image-reset-password`, `auth-image-email-verify` |
| GET | `/api/central/v1/email-logs` | Filter by status/provider/date/search |
| GET | `/api/central/v1/email-logs/{uuid}` | Show one log |

Permissions: `system-settings.list`, `system-settings.update`, `email-logs.list`, `email-logs.view`.

Empty / `********` secrets (`mail_password`, Postmark token, Mailgun secret) on update leave existing encrypted values unchanged.

Mail keys include `mail_provider` (canonical; `mail_driver` mirrored), SMTP fields, `mail_reply_to`, `mail_timeout`, provider credentials, and `ops_notification_email`. That mailbox receives new feedback, beta applications, and self-service workspace signups. It is not part of the public bootstrap. An empty value sends none of those alerts. Runtime apply lives in `App\Services\Email\EmailManager`.

Branding assets use the configured branding disk (`FILESYSTEM_BRANDING_DISK`, defaults to uploads). Invoice / PDF logos under `branding/logos`; App / Auth / Email logos under `branding/app-logos`, `branding/auth-logos`, `branding/email-logos`; favicon under `branding/favicons`; auth panel images under `branding/auth-images/{asset}`. See [object-storage.md](/developer-guide/object-storage).

Public bootstrap includes `logo_url` (invoice / PDF / share), `app_logo_url`, `auth_logo_url`, `email_logo_url`, `favicon_url`, `button_color`, and `auth_image_*_url`. Empty dedicated logos fall back to `logo_path`, then the default EloSync icon on consumers that need a mark. Existing installs receive the new Central keys from migration `2026_12_26_163803_add_split_branding_logo_settings` — do not `db:seed` in production.

## Public API

| Method | Path | Notes |
|--------|------|-------|
| GET | `/api/central/v1/public/settings` | Bootstrap payload — no secrets |
| POST | `/api/central/v1/public/register-workspace` | `403` when registration disabled |

## Frontend

| Piece | Role |
|-------|------|
| `useSettingsStore` | Bootstraps public settings; sets `document.title`, favicon, CSS `--primary` |
| `formatAppDate` / `formatAppDateTime` | `@/lib/datetime` — PHP-style formats → dayjs |
| `/register` | Registration-closed page when disabled |
| Tenant mode | Full-screen maintenance page when `maintenance_mode` |

## Notifications / mail

Tenant + Central password-reset and invite notifications use:

- `companyName()` for salutation
- `supportEmail()` when set
- Runtime mail From from settings

## Schema / seed

- Migration `2026_07_12_160000_refactor_central_system_settings` migrates `primary_color` → `button_color` and drops obsolete keys.
- `SystemSettingsSeeder` seeds the catalog and deletes obsolete keys.

## Tests

```bash
php artisan test --compact tests/Feature/Central/Settings/SystemSettingsTest.php
php artisan test --compact tests/Feature/Central/Settings/SplitBrandingLogosTest.php
```

Playwright: `npm run test:e2e:settings` in `EloSync-Frontend`.

Tenant workspace overrides: see [tenant-settings-developer.md](/developer-guide/tenant-settings).
