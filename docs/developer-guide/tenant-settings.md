# Tenant Settings — Developer Guide

## Core types

| Piece | Role |
|-------|------|
| `App\Support\TenantSettingDefinitions` | Catalog of overridable keys + sensitive keys (includes `task_reminder_time`, `follow_up_reminder_lead_minutes`, `contract_renewal_notice_days`, `email_notifications`, attendance office-hour keys, `meetings_default_provider`, `trash.retention_days`, `team-chat.retention_days`, `session_lifetime_minutes`, `leads.inactivity_working_days`, `leads.inactivity_active_only`, `leads.inactivity_skip_pending_follow_up`, `leads.inactivity_manager_email`, `leads.inactivity_assignee_notify`, `leads.inactivity_reminder_working_days`, `leads.convert_require_opportunity`, `leads.convert_min_opportunity_amount`) |
| `App\Services\Tenant\TenantSettingService` | Hierarchy resolver, cache, branding uploads, runtime mail/config, public bootstrap |
| `App\Services\Storage\FileUploadService` | Disk-agnostic store/replace/delete/url (shared with Central) |
| `TenantSettingController` | Authenticated list/update, test-mail, branding upload |
| `PublicSettingsController` (tenant) | `GET /api/tenant/v1/public/settings` — resolved payload, no secrets |
| `InitializeTenancy` | After tenancy init, calls `TenantSettingService::applyRuntimeConfig()` |

## Hierarchy

`TenantSettingService::resolve($key)` returns `{ value, source }` where `source` is one of:

- `tenant` — row in `tenant_settings`
- `workspace` — Tenant model column (`workspace_name`, `company_name`, `timezone`, …)
- `central` — `SystemSettingService`
- `system` — hard-coded / config fallback

Business code must call the service (`applicationName()`, `logoUrl()`, `supportEmail()`, `buttonColor()`, `usesCustomMailProvider()`, …) instead of branching on raw settings.

`task_reminder_time` is a string `H:i` value (default `09:00`) under the `general` group (UI label: **Daily Reminder Time**). `crm:send-due-notifications` compares `now($workspaceTimezone)->format('H:i')` against that value so digests and daily CRM summaries gate on the workspace timezone even if the scheduler process default remains UTC. `applyRuntimeConfig()` still sets PHP `app.timezone` / `date_default_timezone_set` for `today()` / due-date queries and Sanctum; mail overlay failures must not undo that timezone.

`follow_up_reminder_lead_minutes` is an integer under the `general` group (default **30**, validated `5`–`1440`; UI presets 15 / 30 / 60). Individual Lead / Contact / Company `*FollowUpDueNotification` nudges fire when `UtcInstant::now()` reaches `due_at − lead` (once per follow-up via `NotificationIdempotency`). The daily `FollowUpDueDigestNotification` still gates on `task_reminder_time` and claims `follow_up_digest_deliveries` once per user per workspace day. Digest mail honors any of `lead_follow_up_due` / `contact_follow_up_due` / `company_follow_up_due`; the in-app digest always sends when the user has today/overdue items.

`contract_renewal_notice_days` is an integer under the `general` group (default **30**, validated `1`–`365`). When Contracts is entitled, `crm:send-due-notifications` sends in-app `ContractRenewalDueNotification` (`contract.renewal_due`) for **Active** contracts whose `end_date` falls between workspace-local today and today + notice days (assignee, else creator; daily dedupe).

Contract public-accept requirement booleans (general group, default **false**): `contracts.acceptance_require_phone`, `contracts.acceptance_require_signature_image`, `contracts.acceptance_require_id_document`. Resolve via `TenantSettingService::contractAcceptanceRequirements()` (or `get()`). When true, `POST /public/contracts/accept/{token}` requires the matching field/file; signature and ID uploads go through `WorkspaceUploadPolicy` and `WorkspaceStorageService` (Storage entitlement). Staff download paths: `GET …/contracts/{id}/acceptance-signature` and `…/acceptance-id-document` (`contracts.view`).

`storage.upload_policy` is a JSON object under the `storage` group (Settings → Storage when Storage is installed). Shape: `max_image_kb`, `max_video_kb`, `max_document_kb`, plus boolean maps `images` / `videos` / `documents` for allowed extensions. Platform ceilings live in `config/storage.php` (`upload_policy.platform_max_*_kb`). Resolve via `WorkspaceUploadPolicy` / `TenantSettingService::get('storage.upload_policy')`. Writing the key requires `storage.manage` in addition to `settings.update`. Client hints are exposed on `GET /storage/usage` as `upload_policy` (not public bootstrap).

`email_notifications` is a JSON object under the `notifications` group. Keys (`task_assigned`, `task_status`, `task_mentioned`, `lead_follow_up_created`, `lead_follow_up_due`, `lead_mentioned`, `meeting_events`, `module_assigned`) default to `false`. Event notifications call `ResolvesOptionalMailChannel::withOptionalMail()` so only the `mail` channel is gated; `database` / `broadcast` / `webpush` stay on. Task due digest, daily CRM summary, and auth mail never consult this map. Follow-up due digests honor the `*_follow_up_due` toggles (same as individual due nudges). Resolve via `EmailNotificationPreferenceService` / `TenantSettingService::resolve('email_notifications')`.

Attendance group keys (system defaults when unset): `office_start_time` (`09:00`), `office_end_time` (`18:00`), `attendance_grace_minutes` (`15`), `work_week_days` (`[1,2,3,4,5]` ISO weekdays), `attendance_late_report_enabled` (**false**) + `attendance_late_report_time` (`09:30`), `attendance_daily_report_enabled` (**false**) + `attendance_daily_report_time` (`08:00`), `payroll_deduct_absent` / `payroll_deduct_unpaid_leave` (**true**), `payroll_deduct_adjacent_non_work` (**false**), `payroll_deduct_late` (**false**) + `payroll_late_deduction_rules`. Used by login check-in, `PayPeriodCalculator`, and `attendance:send-daily-reports` (workspace-local send clocks).

`meetings_default_provider` is `none` \| `google_meet` \| `zoom` (default `none`) under the `general` group. It preselects the Meetings schedule form; OAuth connections remain on Meetings → Integrations.

`session_lifetime_minutes` is an integer under the `security` group (`1`–`43200`). Never-expire (`0`) is **deprecated and rejected** on write; legacy `0` rows migrate/clamp to `120`. Public bootstrap exposes the resolved positive lifetime; SPA idle logout and Sanctum `expires_at` always use that value. When unset, resolution falls back to Central `session_lifetime_minutes`.

Leads group keys (Settings → Leads when Leads is installed; system defaults when unset):

| Key | Type | Default | Notes |
|-----|------|---------|-------|
| `leads.inactivity_working_days` | integer | `3` | `0` disables inactivity alerts |
| `leads.inactivity_active_only` | boolean | `true` | Restrict idle digests to status Active |
| `leads.inactivity_skip_pending_follow_up` | boolean | `true` | Skip leads with a future pending follow-up |
| `leads.inactivity_manager_email` | boolean | `true` | One manager table email per workspace day |
| `leads.inactivity_assignee_notify` | boolean | `true` | One assignee in-app/push digest per workspace day |
| `leads.inactivity_reminder_working_days` | integer | `7` | `0` = first threshold crossing only. `1` = daily digest while idle. `7` = at most one digest per recipient per 7 working days, listing every still-idle assigned lead. |
| `leads.convert_require_opportunity` | boolean | `false` | Requires Opportunities entitlement to enable; enforced on `POST /leads/{id}/convert` |
| `leads.convert_min_opportunity_amount` | numeric | `0` | Floor for effective opportunity amount on convert |

Resolve convert gates via `TenantSettingService::leadsConvertRequireOpportunity()` / `leadsConvertMinOpportunityAmount()`.

Invoice PDF company/payment keys (`invoices` group, workspace-only — no Central fallback): `company_tagline`, `company_address`, `company_phone`, `company_website`, `invoice_payment_terms`, `invoice_bank_accounts` (json list of `{id, bank_name, account_name, account_number, iban, swift, enabled, sort_order}` — max 10; PDF/API show **enabled** only), legacy flat `invoice_bank_name` / `invoice_bank_account_name` / `invoice_bank_account_number` / `invoice_bank_iban` / `invoice_bank_swift` (still hydrate when `invoice_bank_accounts` is empty; synced from the first enabled account on write), `invoice_default_notes`, `invoice_default_terms_and_conditions`. Edited in SPA **Settings → Branding** (with logo / `button_color` / `support_email` when Branded is entitled). Visual overrides (`app_logo_path`, `auth_logo_path`, `email_logo_path`, `favicon_path`, `button_color`, `auth_image_*_path`) require the **Branded** module. Invoice / PDF `logo_path` and `watermark_logo_path` also allow **FBR Invoicing**. Public bootstrap `app_logo_url` / `auth_logo_url` / `email_logo_url` apply the dedicated chain, then the invoice logo; `logo_url` stays the invoice / PDF / share mark. FBR-only invoice logos do not leak onto App / Auth / Email URLs. `tenants.logo_path` stays the invoice / profile column and is not synced from App / Auth / Email uploads — see [branded.md](/developer-guide/branded). General-group `tax_registration_id` is also included in the PDF company profile and cache fingerprint: when filled, invoice / quotation / estimate / pay-slip PDF seller headers print it; when blank, the line is omitted. `CustomerInvoicePdfService` (and peers including `MyPaySlipService`) embeds the tenant logo as a data URI (Dompdf remote URLs disabled) and includes these keys in the PDF cache fingerprint where caching applies. Empty document notes/terms fall back to `invoice_default_notes` / `invoice_default_terms_and_conditions` on invoice, quotation, and estimate PDFs. New invoices prefill terms from `invoice_default_terms_and_conditions`.

`team-chat.retention_days` is an integer under the `team-chat` group (Team Chat module). Allowed product values: **30**, **90**, **365**, or **0** (forever). Default when unset is **0** (keep forever). The scheduled command `team-chat:purge-expired` permanently deletes messages older than the window when `days > 0`; attachments are removed with those messages. Resolve via `TenantSettingService::get('team-chat.retention_days', 0, $tenant)`.

`trash.retention_days` is an integer under the `general` group. Allowed product values: **30**, **90**, **365**, or **0** (forever). Default when unset is **0** (keep SoftDeletes rows until manual force-delete). Validated in `UpdateTenantSettingsRequest` (`in:0,30,90,365`). The scheduled command `trash:purge-expired` force-deletes soft-deleted rows older than the window for models in `App\Support\TrashPurgeRegistry` (CRM/module SoftDeletes — excludes Users, Team Chat, EmailAccount disconnect lifecycle, and IMAP `EmailMessage`). Resolve via `TenantSettingService::get('trash.retention_days', 0, $tenant)`. Always schedule the command (`withoutOverlapping(120)`); it no-ops when the setting is `0`.

## Workspace timezone convention {#timezone-and-scheduled-datetimes}

**Rule (all current and future tenant modules):** One workspace timezone (`Settings → General → Timezone`, e.g. `Asia/Karachi`) is the wall-clock source of truth for **all** tenant date/time behavior. Every shipped module and every new module must honor it. Do **not** invent a second timezone per module. Server / process UTC is for storage and wire format only — never for user-facing scheduling clocks.

This is part of the [Module Development Standard](/developer-guide/module-development) Definition of Done.

### What uses the workspace timezone today

| Area | Setting / field | Behavior when timezone is `Asia/Karachi` |
|------|-----------------|------------------------------------------|
| Daily Reminder Time | `task_reminder_time` | Digests and daily CRM summaries send at that **Karachi** wall clock (compare `now($workspaceTimezone)`), not server UTC |
| Follow-up reminder lead time | `follow_up_reminder_lead_minutes` | Individual due nudges fire that many minutes before `due_at` (UTC instant compare via `UtcInstant`) |
| Task due dates | `tasks.due_at` | Entered/shown in workspace TZ; stored as UTC instants |
| Lead follow-ups | `lead_follow_ups.due_at` | Same as tasks — display/edit in workspace TZ; daily digest uses workspace “today”; individual nudge uses lead minutes |
| Meetings / calendar | `starts_at` / `ends_at` / `remind_at` | Form locked to workspace TZ; list/detail format in that TZ |
| Attendance login check-in | “today” + `check_in` | `Carbon::now($workspaceTimezone)` for date and clock; late vs present uses office hours in that TZ |
| Attendance digests | `attendance_late_report_time` / `attendance_daily_report_time` | Late-today and yesterday digests gate on workspace-local `H:i` via `attendance:send-daily-reports` |
| Office hours | `office_start_time` / `office_end_time` / grace | Separate clocks from Daily Reminder Time, but same workspace timezone |
| Work week / payroll calendar | `work_week_days` | Working days interpreted with workspace-local dates |

Future modules with due dates, schedules, office hours, digests, or “today” logic must extend this table the same way — reuse workspace timezone; do not add a module-scoped timezone setting unless product explicitly requires multi-region offices in one tenant.

Wall-clock settings (`H:i` strings such as Daily Reminder Time and office start/end) are always **local to the workspace timezone**. Absolute scheduled datetimes are stored as UTC and projected into that timezone for UI and business “today/due” logic.

### Module obligations

| Obligation | Detail |
|------------|--------|
| Display / edit | SPA uses `EloSync-Frontend/src/lib/datetime.ts` + `useSettingsStore` timezone |
| Absolute datetimes | Backend `UtcDateTime` cast + `UtcIso` on API resources; SQL vs those columns uses `App\Support\UtcInstant` (`now('UTC')` / workspace day bounds converted to UTC) — never bind bare `now()` / `today()` |
| Wall-clock settings | `H:i` strings interpreted in workspace TZ only |
| Schedulers / gates | Prefer `now($workspaceTimezone)` / `Carbon::now($timezone)` over bare `now()` when process TZ may be UTC |
| Runtime config | Rely on `applyRuntimeConfig()`; never assume server `APP_TIMEZONE` |
| Docs | User/developer guides must state times follow Settings → General → Timezone |

### Implementation notes

- `applyRuntimeConfig()` sets PHP `app.timezone` and `date_default_timezone_set` to the resolved workspace timezone (for `now()` / `today()`, Sanctum expiry comparisons, reminder gates, and template placeholders). Apply timezone **before** mail overlay; mail failures must not leave the process on server UTC.
- Scheduled / absolute fields the SPA sends as UTC ISO (meetings, calendar events, task due times, lead follow-ups) use `App\Casts\UtcDateTime` so naive DB values are always read/written as **UTC**, then projected into `app.timezone` for in-app Carbon. API resources serialize those fields with `App\Support\UtcIso` (unambiguous UTC ISO-8601). Do **not** use the default `datetime` cast for new absolute scheduling columns when `app.timezone` may be non-UTC.
- SQL filters against those UTC columns (`due_at < now`, due today / this week) must use `App\Support\UtcInstant` (`now()`, `dayBounds()`, `startOfWeek()` / `endOfWeek()`). Binding workspace `now()` / `today()` compares Karachi (or any non-UTC) wall clock to UTC storage and falsely marks upcoming due times as overdue. In-memory Carbon after the cast is already in `app.timezone` and may use `now()` / `startOfDay()`. Announcements visibility uses the same UTC instant compare.
- Reminder gates in `crm:send-due-notifications` must compare against `now($workspaceTimezone)`, not bare `now()`, so scheduler workers stuck on UTC still honor the workspace clock.
- Attendance login check-in must resolve “today” / check-in / late threshold with an explicit workspace timezone (`Carbon::now($timezone)`), not the server default.
- SPA display/edit helpers live in `EloSync-Frontend/src/lib/datetime.ts` (`formatAppDate`, `formatAppTime`, `formatAppDateTime`, `appLocalInputToIso`, `isoToAppLocalInput`, …) and use the workspace timezone + `date_format` / `time_format` from `useSettingsStore`. With 12-hour format (`g:i A`), meridiems are always uppercase **AM** / **PM**. Do **not** use browser `toLocaleTimeString` / `toLocaleDateString` for scheduled times, and do **not** send raw `datetime-local` strings or `.slice(0, 16)` of a UTC ISO value — that ignores Settings → General and shows UTC hours in the picker.
- **Calendar date-only values** (`YYYY-MM-DD` from Laravel `date` casts / `toDateString()`, e.g. pay-run periods, attendance day, invoice issue dates) are formatted by `formatAppDate` as wall calendar days — they are **not** projected through the workspace timezone (that would shift the day near UTC midnight). Absolute instants still use the workspace timezone.

## Mail provider

`mail_mode` is `system` (inherit Central via `EmailManager`) or `custom` (tenant provider: SMTP / Postmark / Mailgun / …).

`usesCustomMailProvider()` is true when `mail_mode=custom`, or (legacy) when `mail_host` is filled and `mail_mode` is unset. Backfill with `php artisan email:migrate-tenant-mail-modes`.

Queued mail re-applies config via `ApplyEmailRuntimeConfig` on the `emails` queue (notifications via `QueuesOnEmails`; queued mailables such as `BillingDocumentEmail` register the same middleware).

Secrets are encrypted with `Crypt` and masked as `********` in the admin API.

## Admin API

| Method | Path | Notes |
|--------|------|-------|
| GET | `/api/tenant/v1/settings` | Resolved values + `source` / `is_overridden` |
| PUT | `/api/tenant/v1/settings` | `{ "settings": { "key": value } }` |
| POST | `/api/tenant/v1/settings/test-mail` | `{ "email": "…", "settings"?: {…} }` — structured result |
| POST | `/api/tenant/v1/settings/branding/{asset}` | Multipart `file` under `tenants/{uuid}/branding/…`. Same asset slugs as Central (`logo`, `app-logo`, `auth-logo`, `email-logo`, `favicon`, `watermark`, `auth-image-*`). App / Auth / Email / favicon / auth images require **Branded** (403 otherwise). Invoice `logo` and PDF `watermark` also allow **FBR Invoicing**. |
| GET | `/api/tenant/v1/email-logs` | Workspace-scoped delivery logs |
| GET | `/api/tenant/v1/email-logs/{uuid}` | Show one log |

Permissions (`config/tenant-permissions.php`): `settings.list`, `settings.update`, `email-logs.list`, `email-logs.view`.

Object storage: [object-storage.md](/developer-guide/object-storage).

Requires tenancy (`X-Tenant-Domain` / domain) + `auth:tenant-api`.

## Public API

| Method | Path | Notes |
|--------|------|-------|
| GET | `/api/tenant/v1/public/settings` | Resolved branding (`logo_url`, `app_logo_url`, `auth_logo_url`, `email_logo_url`, favicon, button color) + Central-inherited maintenance/password/session |

## Frontend

| Piece | Role |
|-------|------|
| `TenantSettingsPage` | `/settings` — General / Security / Branding / Mail |
| `tenantSettingService` | Tenant API client |
| `useSettingsStore` | Bootstraps from `GET …/public/settings` on app mount and again after auth settles (session restore, soft login, logout). Tenant path sends Bearer token and, when known, `X-Tenant-Domain` from the auth workspace so `InitializeTenancy` can resolve without a host-bound domain. Guest loads may fall back to Central once. In-app brand text stays empty until `loaded`; tab title falls back to `EloSync`. Central fallback never overwrites branding that is already loaded (avoids stomping after save/login). Covered by `src/store/settings-store.test.ts`. |

## Schema

`tenant_settings`: `tenant_id`, `key`, `value`, `type`, `group`, unique `(tenant_id, key)`.

Profile sync: saving `company_name`, `timezone`, `locale`, `currency`, `logo_path` also updates the `tenants` row. App / Auth / Email logo keys do **not** sync to `tenants.logo_path`. `workspace_name` is stored on the tenant (not as a KV override of Central).

## Tests

```bash
php artisan test --compact tests/Feature/Tenant/Settings/
```

Playwright: `npm run test:e2e:tenant-settings` in `EloSync-Frontend`.
