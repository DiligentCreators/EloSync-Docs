## Client Outreach ZIP import (2027-01-02)

- **EloSync-Backend:** `POST /client-campaigns/import-zip` turns a ZIP with one HTML file and images into sanitized HTML with inline CSS for an email body, header, or footer. Images are stored on the branding/public disk by content hash, so unchanged images are reused and changed images never replace one that an earlier email uses. Saving an imported header or footer clears the previous builder design. ZIP uploads have their own rate limit, so they do not use up test sends. No migration or new dependency. Pest: `EmailZipImportTest`.
- **EloSync-Backend (security):** Updated `livewire/livewire`, `masterminds/html5`, `egulias/email-validator`, `league/commonmark`, `nette/utils`, and `spomky-labs/cbor-php` to patched versions. Run `composer install` on deploy.
- **EloSync-Frontend:** Templates, campaigns, header, and footer have **Copy all placeholders** and **Upload ZIP**. Imported designs open as a preview with editable HTML instead of the drag-and-drop builder. Playwright: `client-campaigns.zip-import.spec.ts`.
- **EloSync-Docs:** Client Outreach, Central API, Playwright, [production readiness](/deployment/client-outreach-zip-import-production-readiness), and this changelog.

## Client Outreach public image storage (2026-12-27)

- **EloSync-Backend:** `POST /client-campaigns/assets` stores campaign images on the branding/public disk, so the returned URL is publicly readable like a logo. `storage:migrate-to-s3` leaves `central/outreach/` on the public disk. Sent mail still embeds that public image when other uploads stay on S3. Pest: `EmailCampaignBuilderTest`, `MigrateStorageToS3CommandTest`.
- **EloSync-Docs:** Client Outreach, Central API, and object storage notes for public campaign image storage.

## Client Outreach image upload (2026-12-27)

- **EloSync-Frontend:** Uploading an image in the Client Outreach builder now applies it to the selected image, checks that the hosted URL loads, and restores saved images in the picker when a template, campaign, or header/footer is reopened.
- **EloSync-Backend:** `POST /client-campaigns/assets` returns the hosted URL only when the stored file exists. Saving MJML keeps the image `src` in the compiled email HTML. Sent outreach mail embeds stored campaign images and the default header icon, so those images stay in the message. Email log preview and resend keep the embedded image. Pest: `EmailCampaignBuilderTest`, `ClientCampaignTest`.
- **EloSync-Docs:** Client Outreach, Central API, and object storage notes for campaign image uploads.

## Workspace complimentary licensing and trial (2026-12-26)

- **EloSync-Backend:** Central can mark a tenant complimentary so every module, storage pack, and AI credit pack stays free. New customer workspaces can start one trial from Settings → Billing (`workspace_trial_enabled`, `workspace_trial_days`, default off / 30 days). Trial modules are free until `tenants.trial_ends_at`; storage packs and AI credit packs are unavailable during trial. Complimentary wins over trial. `billing:run-consolidated` converts expired trial modules to paid billing before charging. Migrate adds `tenants.complimentary_modules` and the new settings keys (**do not** `db:seed`). Pest: `WorkspaceComplimentaryTrialTest`.
- **EloSync-Frontend:** Settings → Billing has the new-workspace trial controls. Tenant details can toggle complimentary and set or clear the trial end date. Marketplace hides storage and AI credit packs during trial and uses free-install copy for complimentary and trial workspaces.
- **EloSync-Docs:** Entitlements, billing engine, Central settings, admin UI, tenant Marketplace, Central API, tenant Marketplace API, database, and this changelog.

## Split branding logos: App, Auth, Email (2026-12-26)

- **EloSync-Backend:** Central and tenant branding now store dedicated `app_logo_path`, `auth_logo_path`, and `email_logo_path` uploads. Public bootstrap adds `app_logo_url`, `auth_logo_url`, and `email_logo_url`. Empty dedicated logos fall back to the invoice / PDF `logo_path`, then the EloSync default icon. Channel Branded overrides inherit Central when unset. FBR-only invoice logos stay on documents and `logo_url`. Tenant mail CSS allows a horizontal email mark. Maintenance 503 uses the Auth logo. Web push prefers the App logo. Migrate inserts missing Central rows and bumps branded **1.0.0 → 1.1.0** (**do not** `db:seed`). Pest: `SplitBrandingLogosTest`.
- **EloSync-Frontend:** Settings → Branding uploads App (circle preview), Auth, and Email logos. Existing Logo is labeled **Invoice / PDF logo**. Sidebar and portal use the round App logo. Auth and guest pages use the horizontal Auth logo. Invoice share pages still use `logo_url`.
- **EloSync-Mobile:** Login, forgot password, and verify email fetch workspace branding and show the Auth logo in a horizontal mark. In-app header, native icon, splash, and FCM native notifications are unchanged. Logo upload remains web-only.
- **EloSync-Docs:** Central/tenant settings, Branded, API, object storage, mobile, upgrade, and this changelog.

## Public launch and open registration (2026-12-26)

- **EloSync-Website:** Founding Beta CTAs are removed. **Start free** opens `https://app.elosync.com/#/register`. `/pricing` and module pages describe public registration and the USD à-la-carte catalog. `/beta/` stays reachable for old links, explains that applications are closed, and still offers invite resend for already-accepted applicants.
- **EloSync-Backend:** Migrate sets `registration_enabled` on and `founding_beta_enabled` off, then clears the settings cache. Fresh installs seed the same launch defaults. Missing-setting defaults match public launch. Public `POST /beta-applications` returns **403** while Founding Beta is off. Short-link branded 404 uses a **Start free** CTA. Confirm Central → Settings → General after deploy (**do not** `db:seed`).
- **EloSync-Frontend:** Public settings fallback treats Founding Beta as off unless Central enables it.
- **EloSync-Docs:** Getting started, authentication, troubleshooting, short links, Central settings, and Founding Beta product notes now describe open registration.

## USD à-la-carte backfill and grandfathering (2026-12-26)

- **EloSync-Backend:** `pricing:backfill-alacarte` installs missing free Storage, marks already-free active installs as grandfathered, keeps a 1 GB storage base on existing workspaces, converts leftover included AI credits to prepaid, sets monthly included AI credits to 0, and normalizes EloSync subscription and invoice currency to USD. The first successful run records the storage-base cutover so a later re-run does not give 1 GB to newer workspaces. `--dry-run` writes nothing. Catalog list prices are not rewritten. `pricing:migrate-provider-subscriptions` is scheduled daily: it cancels legacy provider subscriptions at period end, then clears the provider id while keeping the module active. A gateway cancel webhook for a scheduled migration also keeps the module active.
- **EloSync-Frontend:** Settings → Storage shows the workspace free base from the usage API, so grandfathered workspaces display 1 GB instead of a hardcoded 100 MB label.
- **EloSync-Docs:** Upgrade, storage, billing engine, entitlements, and database notes for the backfill commands and grandfather flag.

## Marketing website USD à-la-carte pricing (2026-12-25)

- **EloSync-Website:** `/pricing` lists the locked USD catalog: included Leads, Tasks, ToDos, and 100 MB Storage; Ask EloSync at $0; Standard $2, Mid $3, Heavy $4; storage packs with the 3-month minimum; one-time credit packs and the $10 BYOK unlock. Marketplace cards overlay those locked prices so an unsynced live catalog cannot show the old $29 rates.
- **EloSync-Docs:** Getting started, entitlements, marketplace catalog tiers, Calendar, Meetings, and Branded prices.

## Workspace marketplace and billing UI (2026-12-25)

- **EloSync-Frontend:** Marketplace prices display in USD, including one-time credit packs and BYOK. Paid modules show a mid-cycle pro-rata note. Workspace billing page lists the next invoice, queued charges, and invoice history. Ask EloSync is labeled free. Storage settings show the 100 MB base, pack replacement, 3-month minimum, and usage breakdown. Central module form edits billing type and one-time USD price. Settings → AI lists the catalog pack slugs.
- **EloSync-Backend:** Central module create and update refresh the row so availability defaults serialize.
- **EloSync-Docs:** Marketplace, workspace billing, Ask EloSync $0 / BYOK unlock, and 100 MB storage notes.

## Consolidated workspace billing and mid-cycle pro-rata (2026-12-25)

- **EloSync-Backend:** Recurring marketplace modules activate immediately. Mid-cycle pro-rata under $1.37 is queued and added to the next monthly workspace invoice. `billing:run-consolidated` invoices every billable recurring item, queued line, and due yearly renewal. Stripe collects the invoice total; Kelviq leaves the invoice open because checkout cannot charge a variable amount. Paid cancels keep the module until the paid period ends. Workspace billing summary, invoice list, and pay endpoints are tenant-scoped. Failed collection marks `past_due` without disabling free core modules. Invoices stay USD.
- **EloSync-Docs:** Billing Engine, Marketplace API, entitlements, Stripe Cashier, and database notes.

## Client Outreach targeting, templates, and email rendering (2026-12-24)

- **EloSync-Backend:** Saving header or footer MJML keeps `{{logo_url}}` and `{{website_url}}`. Compiled designs keep complete Outlook table comments. Footer saves still require `{{unsubscribe_block}}`. Blank builder bodies, including the old placeholder text, are rejected. MJML text without a font size compiles at 13px. Header and footer editor payload includes preview values for the logo and website.
- **EloSync-Frontend:** The email HTML field shows the compiled body fragment. Mobile preview uses the portrait canvas width. GrapesJS is pinned to 0.22 so CI can install `@grapesjs/react`. A blank builder body cannot be saved. The header canvas shows the current logo while the saved HTML keeps `{{logo_url}}`.
- **EloSync-Docs:** [Client Outreach](/user-guide/client-outreach), Central API, and upgrade notes.

## Client Outreach drag-and-drop email builder (2026-12-24)

- **EloSync-Backend:** Campaign steps store `body_mjml` and `design_json`. The server compiles MJML, sanitizes HTML, keeps Outlook comments, and no longer forces designed table colors to dark text. Header and footer can be saved from MJML. `POST /client-campaigns/assets` uploads hosted campaign images. HTML limits are raised above 100000. Footer saves must keep `{{unsubscribe_block}}`.
- **EloSync-Frontend:** Campaign, template, header, and footer editors use a self-hosted GrapesJS MJML builder with desktop/mobile preview, undo/redo, merge tags, and image upload.
- **EloSync-Docs:** [Client Outreach](/user-guide/client-outreach), Admin UI, Central API, database, upgrade notes, and Playwright.

## Client Outreach reusable templates (2026-12-24)

- **EloSync-Backend:** Central operators can save, edit, duplicate, and delete outreach templates at `/api/central/v1/client-campaigns/templates`. Categories: announcement, offer, greeting, drip.
- **EloSync-Frontend:** Client Outreach adds **Templates**. Campaign compose can **Start from template**.
- **EloSync-Docs:** [Client Outreach](/user-guide/client-outreach), Admin UI, Central API, database, upgrade notes, and Playwright.

## Client Outreach module and country audience (2026-12-24)

- **EloSync-Backend:** Campaign audience can filter workspace owners by selected modules (`using_any` or `not_using_any`) and by country, including workspaces with no country. Drafts store those filters. `GET /client-campaigns/audience-options` lists published modules for the picker.
- **EloSync-Frontend:** Client Outreach compose adds Module and Country filters, matching-owner counts, and **Select all matching**.
- **EloSync-Docs:** [Client Outreach](/user-guide/client-outreach), Admin UI, Central API, database, upgrade notes, and Playwright.

## Email header whitespace and local FBR QA login (2026-12-23)

- **EloSync-Backend:** Saving the shared email header or footer rejects whitespace-only HTML. The local FBR QA seed marks the QA owner email verified and inserts catalog units when the local HS/UOM table is empty.
- **EloSync-Frontend:** Note composers expose the visible Add note label to assistive tech. Playwright accepts Move to Trash on lists that renamed Delete, and closes a late announcement inbox before calendar search.
- **EloSync-Docs:** Central API notes the whitespace check on email chrome.

## Playwright project split and admin session refresh (2026-12-23)

- **EloSync-Frontend:** Central billing specs stay on the Chromium project. Tenant-only specs no longer run a second time without a workspace session. After the two-factor auth spec revokes other Central tokens, Playwright rewrites the saved admin session.
- **EloSync-Docs:** [Playwright](/developer-guide/playwright) notes the project split and the local FBR QA tenant seed.

## Playwright Herd Host header on loopback API calls (2026-12-23)

- **EloSync-Frontend:** When `E2E_API_URL` is loopback and `E2E_API_HOST` is set, the Playwright request fixture sends that Host header so Herd receives API calls from Node.
- **EloSync-Docs:** [Playwright](/developer-guide/playwright) notes the Windows Herd API override.

## Client Outreach clickable merge tags (2026-12-23)

- **EloSync-Frontend:** Campaign compose shows the owner, workspace, and company merge tags as buttons. Clicking a tag inserts it at the cursor in that email body.
- **EloSync-Docs:** [Client Outreach](/user-guide/client-outreach) notes the clickable merge tags.

## Client Outreach shared email header and footer (2026-12-23)

- **EloSync-Backend:** Central operators can store one header HTML and one footer HTML. Outreach mail uses those blocks when the campaign includes them, and system mail, including invoices, uses the same header and footer. Tenant-branded mail keeps the workspace chrome. `GET/PUT /api/central/v1/client-campaigns/email-chrome`. Campaigns store `include_header` and `include_footer` (default on). Saving the HTML requires `system-settings.update`.
- **EloSync-Frontend:** Client Outreach shows **Header & footer** to the right of **New campaign**. Campaign drafts can tick the default header and footer.
- **EloSync-Docs:** [Client Outreach](/user-guide/client-outreach), Admin UI, Central API, database, and upgrade notes.

## Client Outreach branded email (2026-12-23)

- **EloSync-Backend:** Outreach and drip mail now send in a branded template. The Central branding logo is centered in the header, campaign text stays dark in inbox clients, and the footer shows the website, company name, and unsubscribe link. Grey editor color marks are removed from the sent body so Outlook and Gmail do not render the message in grey.
- **EloSync-Docs:** [Client Outreach](/user-guide/client-outreach) notes the branded header, dark body text, and website footer.

## Central Client Outreach (2026-12-23)

- **EloSync-Backend:** Central-only owner campaigns (`/api/central/v1/client-campaigns`) with audience picker, one-time and drip send, schedule, test mail, follow-up drafts, Postmark/Mailgun/SMTP delivery via Central mail, open/click tracking from existing webhooks, and public unsubscribe at `/outreach/unsubscribe/{token}`. Staff emails are never mailed. Permissions: `client-campaigns.*`. List/read go to roles that can list tenants; create/update/delete/send go to roles that can update tenants. Outreach mail includes a `List-Unsubscribe` header. Scheduler: `client-campaigns:process-due` every five minutes.
- **EloSync-Frontend:** **Platform → Client Outreach** list, compose, recipient tracking, schedule/test/send, drip pause/resume, and follow-up. Scheduled and cancelled campaigns keep the selected owner count, and the campaign page refreshes while a send is still in progress.
- **EloSync-Docs:** [Client Outreach](/user-guide/client-outreach), Admin UI, Central API, database, upgrade notes, and Playwright `npm run test:e2e:client-campaigns`.

## FBR Import EloSync tooltip (2026-12-19)

- **EloSync-Frontend:** Invoice list **Import EloSync** hover text now lists the real sheet columns: Invoice No, Company, dates, Total, FBR Invoice Number, and product lines.
- **EloSync-Docs:** FBR Invoicing user guide notes the import columns + this changelog.

## Password uppercase docs leftover (2026-12-19)

- **EloSync-Docs:** Developer guide and tenant settings now mention the Central **uppercase letter** password rule, matching the already-shipped `password_require_uppercase` toggle.

## Bidirectional user ↔ employee status sync (2026-12-17)

- **EloSync-Backend:** Suspend / unsuspend on a workspace user now keeps the linked employee in sync (`inactive` ↔ suspended login, `active` ↔ unsuspended). Changing an employee to inactive or terminated suspends the linked login (tokens revoked); setting the employee active unsuspends the login. Terminating an employee requires `termination_date`. Owner/self guards still block suspending a protected linked user via the employee form. Pest: `UserEmployeeStatusSyncTest`.
- **EloSync-Frontend:** Employee form requires a termination date when status is Terminated. Headed Playwright: `employees.user-status-sync.headed.spec.ts`.
- **EloSync-Docs:** Users / Employees user-guide notes + [production readiness](/deployment/user-employee-status-sync-production-readiness) + this changelog.

## Kanban board viewport fill (2026-12-14)

- **EloSync-Frontend:** App shell uses `h-dvh` with `main` as the scrollport so module Kanban boards can flex-fill remaining height instead of a fragile `100dvh − 16rem` guess. Shared `KanbanBoard` / `ModuleListSurface fillHeight` adopted on Tasks, Leads, Opportunities, Projects, Help Desk, and ToDos board views — removes the large empty band under the board.
- **EloSync-Docs:** This changelog.

## Auto-enroll passkey after password sign-in (2026-12-13)

- **EloSync-Backend:** Tenant + Central login payloads include `user.passkeys_enabled` so the SPA can decide whether to offer WebAuthn registration after sign-in.
- **EloSync-Frontend:** After password (or password + 2FA) login on a supported browser, if the account has no passkey, start the platform authenticator ceremony once; cancel is remembered per user; login is never blocked.
- **EloSync-Docs:** User + developer auth notes + this changelog.

## Tenant passkey login on shared host (2026-12-13)

- **EloSync-Backend:** Tenant `GET/POST /api/tenant/v1/auth/passkeys/login*` no longer require a workspace header on the shared SPA host. Options are discoverable; login initializes tenancy from the verified passkey user’s `tenant_id` (conflicting `X-Tenant-Domain` still fails closed; unavailable workspaces return `workspace_unavailable`). Pest: `PasskeyLoginTest`. Follow-up: custom `VerifyPasskey` prevents `PasskeyVerified` TypeError when the morph owner was scoped out (`PasskeyOwnerResolutionTest`).
- **EloSync-Docs:** Auth developer + deployment notes + [production readiness audit](/deployment/tenant-passkey-shared-host-production-readiness).

## Follow-up hybrid reminders + digest (2026-12-08)

- **EloSync-Backend:** Lead / Contact / Company follow-up **due** alerts no longer fire one email per item for the whole day. Individual `*FollowUpDueNotification` nudges fire once when `due_at − follow_up_reminder_lead_minutes` is reached (default **30**, range 5–1440). At **Daily Reminder Time**, each assignee gets one `FollowUpDueDigestNotification` (in-app + optional mail) with today/overdue counts, a short preview, and an EloSync CTA to `/leads?follow_up=today`. Digest mail includes only modules whose `*_follow_up_due` pref is on. Delivery table `follow_up_digest_deliveries`. Vendor mail header links use `FrontendUrl` (not API `app.url`) and stay tight to logo/text. Pest: `FollowUpDueDigestNotificationTest`.
- **EloSync-Frontend:** Settings → General **Follow-up reminder lead time** (15 / 30 / 60). Leads list hydrates `?follow_up=today|overdue`; dashboard follow-up widgets “View all” pass the same query. Notification registry: `follow_up.due_digest`. Headed e2e: `test:e2e:follow-up-digest:headed`.
- **EloSync-Docs:** Tenant settings / contacts / companies reminder copy + [production readiness](/deployment/follow-up-hybrid-digest-production-readiness) + this changelog.

## SPA idle timeout overflow (session kick after login) (2026-12-05)

- **EloSync-Frontend:** `sessionIdleTimeoutMs` clamps delays to the browser `setTimeout` 32-bit signed max (~24.8 days). Values like workspace `session_lifetime_minutes = 43200` (30 days) previously overflowed and fired **immediately**, clearing the token and redirecting to `/login?session=expired` with **no 401**. Vitest covers the clamp.
- **EloSync-Docs:** Auth developer + user guide note the SPA clamp vs server token TTL.

## Central clear any workspace user lockout (2026-12-02)

- **EloSync-Backend:** `POST /api/central/v1/tenants/{tenant}/clear-user-lockout` (`tenants.update`, body `email`, throttle 10/min) clears lockout for any user in that workspace. Audited as `workspace_user_lockout_cleared`. Pest: `TenantClearUserLockoutTest`.
- **EloSync-Frontend:** Tenant details always shows **Clear login lockout** (email dialog; defaults to workspace contact email).
- **EloSync-Docs:** Central API / Admin UI / auth / troubleshooting + this changelog.

## Central clear workspace owner lockout (2026-12-02)

- **EloSync-Backend:** `POST /api/central/v1/tenants/{tenant}/clear-owner-lockout` (`tenants.update`, throttle 10/min) clears the workspace owner’s login lockout via `LoginLockoutService`. Tenant detail `owner` exposes `is_login_locked` / `locked_until` / `failed_login_attempts`. Platform audit `workspace_owner_lockout_cleared`. Pest: `TenantClearOwnerLockoutTest`.
- **EloSync-Frontend:** Tenant details shows **Clear owner lockout** when the owner is locked; Overview owner line notes **Locked**.
- **EloSync-Docs:** Central API / Admin UI / auth / troubleshooting + this changelog.

## Password uppercase toggle + lockout menu visibility (2026-12-02)

- **EloSync-Backend:** Central setting `password_require_uppercase` (Security group; default on). `PasswordRule` / public bootstrap honor the toggle. Pest: SystemSettings + TenantAuth coverage.
- **EloSync-Frontend:** Central Settings → Security **Require uppercase letter in passwords**. Password forms/validation follow the central policy. Users row menu always shows **Clear login lockout** (disabled with “Not locked” when the account is not locked).
- **EloSync-Docs:** Central settings / auth / API notes + this changelog.

## Clear login lockout hardening (2026-12-02)

- **EloSync-Backend:** Tenant clear-lockout writes `tenant_user_lockout_cleared`; Central + Tenant routes use `throttle:10,1`. Pest adds protected central user + cross-tenant isolation cases.
- **EloSync-Docs:** Audit page updated for security-review follow-ups.

## Clear login lockout from Users (2026-12-02)

- **EloSync-Backend:** `POST /users/{user}/clear-lockout` on Central and Tenant APIs clears persisted failed-login lockouts (`failed_login_attempts` / `locked_until`) via `LoginLockoutService` (also clears the `auth-login` RateLimiter key by email). New permission `users.clear-lockout` (seeded + granted to roles that already hold suspend/unsuspend). User list/show resources expose `is_login_locked`, `locked_until`, and `failed_login_attempts`. Pest: `ClearLoginLockoutTest` (Central + Tenant).
- **EloSync-Frontend:** Users row menu **Clear login lockout** (enabled when locked); status badge **Locked**; view sheet shows locked-until. Headed Playwright: `tenant-users.clear-lockout.headed.spec.ts`.
- **EloSync-Docs:** Auth user/developer notes + Central/Tenant Users API + [production audit](/developer-guide/clear-login-lockout-audit) + this changelog.

## Security PR-4 — Hardening leftovers (2026-12-01)

- **EloSync-Backend:** Impersonation resume is server-issued (`POST …/impersonation/{id}/return`, `POST …/user-impersonation/{id}/return`) so SPAs do not stash admin/actor bearers. User FormRequests authorize before unique email probes; staff/central emails remain platform-global unique (documented). List sort allowlists (`TenantUserService`, Leads, Products, Central users, …) reject invalid/sensitive columns with `422`. Reserved workspace slugs reuse/expand `short-links.reserved_slugs` on register/create/update. Production `TrustHosts` + `TRUSTED_PROXIES` / `TRUSTED_HOSTS`; portal `portal.user` tenant bind middleware. `LeadPolicy` delete/restore/forceDelete match assignee visibility. Postmark webhook compare is constant-time; Telescope defaults off outside local. CSP remains deferred (SPA + third-party surface). Pest: `ImpersonationReturnTest`, `SortAllowlistTest`, `ReservedWorkspaceSlugTest`, `AuthBeforeValidationTest`, `LeadPolicyDeleteScopeTest`, `PortalTenantBindTest`.
- **EloSync-Frontend:** Impersonation begin clears Central/actor bearers; End calls return endpoints and applies issued tokens (no `resumeToken` in `sessionStorage`).
- **EloSync-Docs:** Authentication / deployment proxy notes + this changelog. CSP gap noted until a dedicated SPA header pass.

## Security PR-3 — Tokens + email (2026-12-01)

- **EloSync-Backend:** Portal Sanctum tokens always get `expires_at` from workspace/Central `session_lifetime_minutes` (clamped 1–43200). Tenant `session_lifetime_minutes` rejects `0` (never-expire deprecated); migration/clamp normalizes legacy zeros to `120`. Integration API tokens mint with scoped abilities and are blocked from users/roles/impersonate/developers; password change / role change / suspend revoke them. Profile email change requires `current_password`, clears `email_verified_at`, and sends verification. Profile password change always revokes other sessions + integration tokens (client flag ignored). 2FA confirm/disable also revokes other sessions + integration tokens. Impersonation `resumeToken` deferred to PR-4. Pest: `PortalTokenExpiryTest`, `DeveloperApiTokenSecurityTest`, `ProfileSecurityHardeningTest`.
- **EloSync-Frontend:** Removed never-timeout toggle; session lifetime min 1. Profile email change asks for current password; password change UI always signs out other devices.
- **EloSync-Docs:** Authentication / tenant settings / developers API + this changelog. Notes PR-4 deferral for server-side impersonation resume.

## Security PR-2 — Privilege ceiling (2026-12-01)

- **EloSync-Backend:** Tenant role permission grants are capped to permissions the actor already holds (workspace Owner / `superadmin` exempt). Cloning protected roles is forbidden; reserved clone names (e.g. `superadmin`) are rejected; clone also refuses sources whose permissions exceed the actor. Role assignment rejects roles that outrank the actor while keeping API blocks on assigning Owner. User email changes are denied when the target outranks the actor; admin password reset always revokes the target’s Sanctum tokens and writes `tenant_user_password_reset` audit. Impersonation remains non-Owner. Pest: `PrivilegeCeilingTest`, `UserTakeoverMitigationTest`.
- **EloSync-Docs:** Tenant Users API + Tenant RBAC / authentication notes for the privilege ceiling.

## Security PR-1 — Meta Lead Ads authz + portal project XSS (2026-12-01)

- **EloSync-Backend:** Central `MetaLeadAdsSettingsController` now `Gate::authorize`s `SystemSetting` viewAny/update (same as WhatsApp Cloud). Low-privilege Central users get `403`. Project descriptions sanitized with `DocumentHtmlSanitizer` on create/update; portal project resource re-sanitizes for legacy rows. Catalog **projects 1.10.0 → 1.10.1**. Pest: `MetaLeadAdsSettingsAuthorizationTest`, project + portal description sanitize cases.
- **EloSync-Frontend:** Portal project overview renders via `RichTextHtml` (DOMPurify) instead of raw `dangerouslySetInnerHTML`.
- **EloSync-Docs:** Central API + Meta App Setup permission notes; customer-portal / projects API sanitize notes; this changelog.
- **Ops:** Rotate Meta Lead Ads app secret + webhook verify token after deploy.
- **Deferred (PR-4):** SPA/API `Content-Security-Policy` — not small/safe in this PR (Vite, third-party scripts, hosting).

## FBR Invoicing Batch 4 docs (2026-11-15)

- **EloSync-Docs:** User / developer / invoices API notes for Batch 4: invoice number year/month prefix (Settings → General → Document number prefixes; FBR-only switches; counter restarts per year/month in workspace TZ); FBR invoice PDF (**SALES TAX INVOICE**, draft watermark before submit, IRN/QR/**Verified by FBR** text badge after; `fbrPdf` / `:fbr` cache); bulk **Send N to FBR** on Invoices (max 25; `POST …/fbr-invoicing/invoices/bulk-submit`, permission `fbr-invoicing.submit`, per-item submitted/failed/skipped). Staff role gains `accounting.export`.

## FBR Invoicing R3 + Batch 3 docs (2026-11-14)

- **EloSync-Docs:** User / developer / deployment guides + changelog for R3 and Batch 3: line editor keeps typed 0% in live totals with amber “FBR will reject 0%” warning and empty rate → product FBR profile per-line note; Validate retries once on contradictory FBR results then try-again (duplicate `item_errors` shown once); seller address required (settings + readiness; validate/submit blocked while empty); proforma convert copies issue date (today), due date, payment terms and includes further tax in the invoice total; after IRN, partial/full payments keep the FBR lock; trash/restore/permanent delete for companies/contacts/products with permanent delete refused when used on an FBR-submitted document; share FBR invoice by email (PDF IRN + QR) and WhatsApp only when `whatsapp-cloud` entitled; local QA uses log mail and no real WhatsApp. Bulk send / watermark / month-year prefix still not shipped (Batch 4+).

## FBR Invoicing retest-2 + Batch 2 Proforma + R2-8 docs (2026-11-14)

- **EloSync-Docs:** User / developer / deployment guides + changelog for QA retest-2 and Batch 2: seller NTN save 7–9 / FBR wire 7 or 13 via `nic_validate` with warning; tax-rate omitted→profile (+ notice) vs explicit 0% kept and blocked; submit inconsistency retry once (no double-submit); readiness read-only after submit; API invoice currency defaults to workspace currency on FBR tenants; blocked Live-switch audited; token hint bullets + last 4; line editor 0% warning / empty→profile rate; Proforma on Estimates (never FBR HTTP; banner; validity/due/payment/delivery/advance terms; estimated GST/further tax — 1200 @ retail 1500 × 18% = 270 / 1470; Expired display; convert → Draft then Validate/Submit); R2-8 payments only after IRN (UI disabled + API 422; non-FBR unchanged). Bulk send / watermark / month-year prefix still not shipped.
- **EloSync-Frontend (general):** First-time page tours now close when you leave the page, so they no longer cover other forms.

## FBR Invoicing Batch 1 docs (2026-11-14)

- **EloSync-Docs:** User / developer / deployment guides updated for Batch 1 as shipped: credentials environment badge, admin-only Live + typed `LIVE`, local Live guard, environment-change audit, masked last-4 token hints, blank token keeps saved token, 7 canonical provinces with aliases; gated buyer FBR fields (NTN 7 / CNIC 13, registration type never auto-set); optional import columns with row-level errors and no Verify; document-level errors as `Invoice: message`; readiness checklist from saved data; 0% tax blocked on validate and submit for standard-rate/3rd-schedule with amount match (zero-rated/exempt and non-FBR unaffected); buyer-verify informational sandbox status. Developer guide only: `local:fbr-backfill-submitted-status`.

## Central FBR Catalog CRUD + empty default catalog (2026-11-13)

- **EloSync-Backend:** Removed starter HS/UoM and scenario seed inserts. Soft-delete + update APIs for HS/UoM and scenarios. Pest covers update/delete.
- **EloSync-Frontend:** FBR Catalog row actions — create / edit / delete for HS/UoM and scenarios.

## Central FBR Catalog sample CSVs (2026-11-13)

- **EloSync-Frontend:** FBR Catalog page and import dialogs offer **Sample HS/UoM** and **Sample scenarios** downloads before upload.

## Central FBR Catalog upload UI (2026-11-13)

- **EloSync-Frontend:** Central **Catalog → FBR Catalog** page lists shared HS/UoM + scenarios and imports CSV via multipart upload (no SSH/`artisan` required). Gated by `modules.list` / `modules.update`.
- **EloSync-Backend:** `fbr-catalog` routes require `modules.list`/`modules.update`; import endpoints throttled. Pest: `FbrCatalogImportTest`.

## FBR HS/UoM catalog sync hardening (2026-11-13)

- **EloSync-Backend:** `fbr_hs_uoms.description` widened to `TEXT`. `fbr:sync-hs-uom` / Central CSV import: preserve leading-zero HS codes, default empty `unit_name` to **Others**, rejoin broken description quotes. Pest: `FbrHsUomCatalogSyncTest`.

## FBR Invoicing module 1.0.0 (2026-11-10)

- **EloSync-Backend:** Free Marketplace module `fbr-invoicing` (hard deps **invoices** + **products**; optional companies/contacts). Central shared `fbr_hs_uoms` / `fbr_registration_scenarios`; tenant encrypted credentials; `product_fbr_profiles`; invoice validate→submit with FBR number + submission audit; Artisan `fbr:sync-hs-uom` / `fbr:sync-scenarios`; Central catalog API. Pest: `FbrInvoicingModuleTest`.
- **EloSync-Frontend:** Billing → FBR Invoicing credentials page; invoice Validate/Submit actions; company FBR buyer fields when entitled; Playwright smoke `test:e2e:fbr-invoicing`.
- **EloSync-Docs:** User / developer / deployment guides + module-dependencies. No historical client importer (manual pilot onboarding).
## Lemon Squeezy Marketplace checkout redirect (2026-11-09)

- **EloSync-Backend:** Billable Marketplace Subscribe with Lemon Squeezy as default always stays **Pending** until the payment webhook, returns a real Lemon Squeezy checkout URL, and requires Variant product mapping even if `capabilities` were incomplete. Settings → Default payment gateway now syncs `payment_gateways.is_default` (so choosing LS no longer silently settles via Manual). Migrate-only upsert for `payment_gateways.code=lemonsqueezy` (idempotent; does not clobber credentials / is_default / is_active).
- **EloSync-Frontend:** Marketplace Subscribe no longer toasts “Module subscription started” when an external/pending purchase returns no checkout URL — shows an error instead. Manual / immediate-settle success toast unchanged.
- **EloSync-Docs:** This changelog.

## Lemon Squeezy API key length validation (2026-11-09)

- **EloSync-Backend:** Payment gateway config `secret_key` / `webhook_secret` max length raised from 255 → 4096 so Lemon Squeezy JWT API keys save successfully. Pest covers a long JWT-shaped key on `lemonsqueezy`.

## Central Lemon Squeezy payment gateway (2026-11-09)

- **EloSync-Backend:** `LemonSqueezyGateway` implements `PaymentGatewayInterface` (JSON:API client + `X-Signature` HMAC). Seeds `payment_gateways.code=lemonsqueezy`. Marketplace checkout uses mapped **variant** ids + store relationship; custom checkout data carries `tenant_id` for webhook correlation. No catalog sync (Lemon Squeezy has no product-create API). Webhook: `POST /webhooks/gateways/lemonsqueezy`. Env: `LEMONSQUEEZY_ENABLED`, `LEMONSQUEEZY_ENV`, `LEMONSQUEEZY_API_KEY`, `LEMONSQUEEZY_STORE_ID`, `LEMONSQUEEZY_WEBHOOK_SECRET`. Pest: `LemonSqueezyGatewayTest`, `LemonSqueezyWebhookTest`.
- **EloSync-Frontend:** Central Payment Gateways configure (API key / store id / webhook secret) + product-mapping UI for variant IDs; Settings billing default gateway select includes `lemonsqueezy`.
- **EloSync-Docs:** [Lemon Squeezy gateway](/developer-guide/lemonsqueezy), overview/webhooks/user-guide/deployment/CHANGELOG updates.
- **Follow-up:** tenant-owned Lemon Squeezy keys for customer invoice checkout — after Central sandbox E2E.

## Staff ↔ customer portal login cross-links (2026-11-09)

- **EloSync-Frontend:** Tenant workspace login shows a secondary **Customer portal sign-in** link; portal login shows **Workspace sign-in** for team members. `withWorkspaceQuery()` preserves shared-host `?workspace=` (also on portal forgot / magic-link back links). Vitest helper coverage + Playwright smoke for the guest hop. Auth stores/guards stay isolated.
- **EloSync-Docs:** User/developer guides + [production readiness / audit](/deployment/staff-portal-login-cross-links-production-readiness) (**Go**).

## Portal Stripe min-amount messaging + gateway method labels (2026-11-09)

- **EloSync-Backend:** Portal Stripe Checkout preflight rejects balances below Stripe’s published presentment minimums; maps `amount_too_small` (e.g. low PKR after settlement FX) to a clear validation message. `PortalPaymentResource` exposes `gateway_provider`; receipts show Stripe/Creem/Kelviq instead of generic Gateway. Catalog PATCH: payment-gateways **1.0.0 → 1.0.1**, payments **1.9.0 → 1.9.1**, customer-portal **1.7.0 → 1.7.1**.
- **EloSync-Frontend:** Portal and staff Payments Method column/detail use the gateway provider label when `method=gateway`.
- **EloSync-Docs:** User/developer tenant payment gateways notes for minimum charges and provider labels.

## Tenant Payment Gateways module 1.0.0 (2026-11-08)

- **EloSync-Backend:** Free opt-in module `payment-gateways` (`is_billable=false`, not default-included). Required dep **payments**; optional **customer-portal**. Table `tenant_payment_gateway_connections` (migrates legacy Stripe rows; rebuild migration if an abandoned Connect-shaped table exists). Multi-enable Stripe / Creem / Kelviq with workspace default; enable requires checkout-ready config. Staff API `/payment-gateways/*`; portal checkout accepts `provider`; webhooks `POST /webhooks/tenant/{tenant}/gateways/{provider}/customer-payments` (legacy Stripe URL kept). Catalog bumps: payments **1.8.0 → 1.9.0**, customer-portal **1.6.0 → 1.7.0**. Pest: `PaymentGateway/*` (+ updated portal/Stripe tests).
- **EloSync-Frontend:** Billing → **Payment Gateways** page (configure / test / default / disconnect); Payments list links here; portal invoice provider picker when multiple gateways are ready. Headed e2e: `test:e2e:payment-gateways:headed` (8 shared-session tests). Playwright payments workflow + Stripe headed suite updated.
- **EloSync-Docs:** [User guide](/user-guide/tenant-payment-gateways), [developer guide](/developer-guide/tenant-payment-gateways), [production readiness](/deployment/tenant-payment-gateways-1-0-0-production-readiness) (Go).

## Stripe/Creem catalog sync docs + Stripe Pest coverage (2026-11-08)

- **EloSync-Backend:** Pest proves Stripe Sync catalog creates Product + Prices and upserts Product Mapping (parity with Creem/Kelviq coverage).
- **EloSync-Docs:** Stripe and Creem guides document **Sync catalog** for sandbox and live (replacing “manual only” / “never auto-create” wording).

## Queued payment gateway catalog sync (2026-11-08)

- **EloSync-Backend:** `POST …/sync-catalog` returns **202** and runs `SyncPaymentGatewayCatalogJob` on Horizon queue `catalog-sync`; `GET …/sync-catalog/{id}` for status. Artisan command remains synchronous.
- **EloSync-Frontend:** Product Mapping Sync polls the run until completed/failed (no 30s browser timeout).
- **EloSync-Docs:** Kelviq sync note + this changelog.

## Kelviq catalog sync maps even when publish fails (2026-11-08)

- **EloSync-Backend:** Catalog sync upserts `elosync-{slug}` mappings after product/plan/prices succeed; Kelviq publish is best-effort and no longer blocks Product Mapping when it returns HTML 500 or leaves `isLatest` false.
- **EloSync-Docs:** Kelviq sync note + this changelog.

## Kelviq catalog sync tolerates already-published plans (2026-11-08)

- **EloSync-Backend:** Catalog sync skips publish when the Kelviq plan is already `isLatest`, and if publish returns 400/500 it re-checks and still upserts mappings when published. Clearer Kelviq HTTP error messages (incl. HTML 500). Pest coverage for already-published / failed-republish paths.
- **EloSync-Docs:** Kelviq sync note + this changelog.

## Gateway catalog sync hardening (2026-11-07)

- **EloSync-Backend:** Catalog sync no longer reports success when credentials fail with zero items. Kelviq sync creates a BOOLEAN `elosync-access` feature for FLAT prices, recovers from existing product/plan conflicts, and surfaces the first provider error. New Artisan `payment-gateways:sync-catalog {gateway}`. `storage:verify-pack-mappings --gateway=kelviq` resolves by gateway **code**.
- **EloSync-Frontend:** Sync toast/error shows the first failed module message from `sync-catalog`.
- **EloSync-Docs:** Kelviq guide CLI notes + this changelog.

## Gateway catalog sync (Kelviq / Stripe / Creem) (2026-11-07)

- **EloSync-Backend:** `POST /payment-gateways/{id}/sync-catalog` creates missing provider catalog objects from billable EloSync modules and upserts `payment_gateway_module_prices`. Kelviq: product + plan (`elosync-{slug}`) + MONTHLY/YEARLY prices + publish. Stripe: Product + Price per cycle. Creem: Product per cycle (`every-month` / `every-year`). Optional `overwrite` + `module_ids`. Capability `catalog_sync`. Pest: `GatewayCatalogSyncTest`.
- **EloSync-Frontend:** Product mapping dialog **Sync catalog** / **Sync & overwrite**.
- **EloSync-Docs:** User guide, Kelviq guide, central API, this changelog.

## Central Kelviq payment gateway (sandbox) (2026-11-07)

- **EloSync-Backend:** `KelviqGateway` implements `PaymentGatewayInterface` (HTTP client + webhook HMAC + 300s replay window). Seeds `payment_gateways.code=kelviq`. Marketplace checkout uses tenant UUID as Kelviq `customerId` and mapped `planIdentifier` / `MONTHLY|YEARLY`. Maps `invoice.paid` renewals; pause → `suspended` / resume → `active`. Webhook: `POST /webhooks/gateways/kelviq`. Env: `KELVIQ_ENABLED`, `KELVIQ_ENV`, `KELVIQ_SERVER_API_KEY`, `KELVIQ_WEBHOOK_SECRET`. Pest: `KelviqGatewayTest`, `KelviqWebhookTest`.
- **EloSync-Frontend:** Payment Gateways configure + product-mapping UI for Kelviq; Settings billing default gateway select includes `kelviq`. Headed e2e: `test:e2e:billing:kelviq:headed`.
- **EloSync-Docs:** [Kelviq gateway](/developer-guide/kelviq), [production readiness](/deployment/kelviq-production-readiness), overview/webhooks/user-guide/CHANGELOG updates.
- **Follow-up (shipped 2026-11-08):** tenant-owned Kelviq keys for customer invoice checkout — see [Tenant Payment Gateways 1.0.0](/changelog/#tenant-payment-gateways-module-1-0-0-2026-11-08).
- **Go-live:** business verification + payouts, publish production plans, production keys + `KELVIQ_ENV=production`, production webhook on `https://api.elosync.com/webhooks/gateways/kelviq`.

## Tasks create: allow null recurrence interval (2026-11-01)

- **EloSync-Backend:** Store/update task validation accepts `nullable` `recurrence_interval` so the SPA can clear recurrence fields when Repeat is off. Update path coerces null/off recurrence interval to `1` (non-nullable column). Pest regression in `TaskRecurrenceTest`.
- **EloSync-Docs:** This changelog.

## Quotations UI/UX redesign — Module 4 (2026-10-29)

- **EloSync-Frontend:** Quotes list restyled to match batch1 mocks — compact KPI strip, status view chips (All / Draft / Sent / Accepted / Expired), column visibility prefs (default-hidden: company, phone, email, opportunity, latest note), Trash banner + **Move to Trash** wording, empty-state triad. Detail/peek: Draft → Sent → Accepted → Invoiced status trail (`PipelineStageBar`), ready-to-bill callout, relabelled **Mark as sent** / **Email quote** / **Share link**. Convert to invoice enabled for **Draft, Sent, and Accepted** (matches current backend `isConvertible()`), confirm creates a **draft** invoice only. Create form keeps rich-text Notes/Terms toolbar and **Create and view** / **Create and send**. Public accept/share success icons use theme success tokens.
- **EloSync-Docs:** User + developer quotations guides updated for convert-from-draft and action labels; this changelog.
- **Deferred (no invent):** list Export and Created-date filter (API lacks support); Duplicate action (no endpoint); mock “Value sent” KPI (stats expose `accepted_value` only).

## Platform-wide note @mentions (full page + drawer) (2026-10-27)

- **EloSync-Backend:** Polymorphic `note_mentions` + `MentionableNoteRegistry` + `RecordNoteMentionedNotification` extend Lead/Task/Help Desk mention parity to Activity, Asset, Company, Contact, Contract, Credit Note, Invoice, Payment, Estimate, Expense, Knowledge Base, Opportunity, Product, Project, Purchase Order, Quotation, Reseller, Vendor, and Warehouse notes. Per-module optional email prefs (default off). Catalog MINOR bumps for those modules (+ Help Desk **1.18.0 → 1.19.0** for drawer parity).
- **EloSync-Frontend:** Shared `useMentionUsers` + `RecordSheetNotesPanel` `MentionComposer`; Notes work in list peeks and full pages. Invoice/Quotation/Estimate peeks unlock editable notes with `@`. Notification registries + Settings → Notifications mention toggles.
- **EloSync-Docs:** Settings + developer notes + this changelog.
- **Go-live:** Migrate-only through `2026_10_27_180000_bump_modules_for_platform_note_mentions` (includes `create_note_mentions_table`). Readiness: [Platform note mentions](/deployment/platform-note-mentions-production-readiness).

## Announcement multi-audience + customer portal delivery (announcements 1.3.0 / customer-portal 1.5.0) (2026-10-26)

- **EloSync-Backend:** Audience flags `visible_to_staff`, `visible_to_customer_portal`, `visible_to_vendor_portal` (vendor reserved; staff inbox excludes vendor-only). Portal APIs `GET/POST /portal/announcements` (+ show, mark-read) with `announcement_portal_reads`. Soft entitlement on `announcements`. Publish fan-out splits staff vs active `PortalUser`s. Catalog **announcements 1.2.0 → 1.3.0**, **customer-portal 1.4.0 → 1.5.0**.
- **EloSync-Frontend:** Staff create/edit audience switches (Customer/Vendor gated by module). Portal Announcements nav + list/view/mark-read.
- **EloSync-Mobile:** Audience switches on create/edit.
- **EloSync-Docs:** User/API/developer guides + vendor-readiness note + this changelog.
- **Go-live:** Migrate-only through `2026_10_26_043000_create_announcement_portal_reads_and_bump_announcement_audiences`. Readiness: [Announcements 1.3.0](/deployment/announcements-1-3-0-production-readiness) (includes portal Bearer tenancy fix A1).

## Quotation client share accept + digital signature (quotations 1.11.0) (2026-10-25)

- **EloSync-Backend:** Catalog **1.10.1 → 1.11.0**. One client link: Send mints share + acceptance tokens; email appends `/#/view/quotations/{token}` (“Review and accept”). Public share summary exposes `can_accept` + `acceptance_requirements`; `POST …/public/quotations/view/{token}/accept` accepts with optional phone / drawn-or-uploaded signature / ID (Settings `quotations.acceptance_require_*`, Storage-gated like contracts). Evidence columns, staff downloads, PDF acceptance stamp. Legacy `/accept/` links still work with the same evidence payload.
- **EloSync-Frontend:** Guest share page Accept + `QuotationAcceptForm` (draw/upload signature). Staff **Copy client link** (share only). Settings → General quotation acceptance toggles. Staff evidence downloads on the record.
- **EloSync-Docs:** User guide / overview / Settings / upgrade + this changelog.
- **Go-live:** Migrate-only through `2026_10_25_144855_add_quotation_acceptance_evidence_fields_to_quotations_table` (catalog **1.11.0**). Enable signature/ID only with Storage installed.

## Live Chat 2.1.0 headed e2e retest — Windows baseURL harness (2026-10-25)

- **EloSync-Frontend:** Playwright `E2E_BASE_URL` normalizes `localhost` → `127.0.0.1` so Windows does not hit another Vite on `[::1]:5173`. `.env.e2e.example` documents the pitfall. Retest: `npm run test:e2e:live-chat:headed` **11/11**.
- **EloSync-Docs:** Playwright guide note + [2.1.0 readiness](/deployment/live-chat-2-1-0-production-readiness) finding **LC21-07** + retest evidence.

## Marketing site → 20i StackCP (2026-10-24)

- **EloSync-Website:** Production deploy for `elosync.com` matches shaz3e / resellerbytes / diligentcreators: CI publishes static `build-artifacts`, then notifies a signed HTTPS webhook; host `deploy.php` git-resets the document root and writes `/config.js` from `~/deploy-config.php` (API URL + marketing pixels). Added `server/` (`deploy.php`, `refresh-config.php`, `marketing-config-lib.php`, `deploy-config.example.php`), [DEPLOYMENT.md](https://github.com/DiligentCreators/EloSync-Website/blob/main/DEPLOYMENT.md), and webhook step in **Website production build**. `.htaccess` documents the 20i CDN rule (www→apex only; no `%{HTTPS}` force).
- **EloSync-Docs:** Forge guide treats marketing on 20i as preferred; optional Forge marketing retained. Deployment index links the Website DEPLOYMENT guide.
- **Go-live (ops):** On main 20i StackCP — add site + SSL, SSH deploy key, checkout `build-artifacts`, install untracked `deploy.php` + `~/deploy-config.php`, set GitHub secrets `DEPLOYMENT_WEBHOOK_URL` / `DEPLOYMENT_WEBHOOK_SECRET`, disable Forge marketing auto-deploy if still wired, run workflow, purge StackCDN, smoke apex + `/beta/` + `/config.js`. API CORS / `MARKETING_URL` must allow `https://elosync.com`.

## Live Chat 2.1.0 — pre-chat department + phone, richer intake notify (2026-10-24)

- **EloSync-Backend:** Catalog **2.0.0 → 2.1.0**. Visitors must submit **name, email, phone**, and **department** (when departments exist) before opening a chat or leaving an offline message. `live_chat_visitors.phone`; bootstrap returns `departments` + `default_department_id`; public open/leave-message accept `department_id` + identity. Intake notifications include `visitor_name` / `visitor_email` / `visitor_phone` / `department_name` (in-app + FCM wake + optional email). Widget default-department validation scoped to tenant; conversation eager load includes visitor `phone`; inbox search matches phone; embed cache-bust **2.1.0**. Offline leave-a-message blocked cleanly when offline mode is off.
- **EloSync-Frontend:** Settings clears stale default department ids; visitor panel shows phone; copy clarifies pre-chat identity; headed e2e covers phone on visitor panel.
- **EloSync-Mobile:** Visitor type includes optional `phone`.
- **EloSync-Website:** Marketing embed cache-bust **`?v=2.1.0`**.
- **EloSync-Docs:** User / developer / deployment hubs, [2.1.0 production readiness](/deployment/live-chat-2-1-0-production-readiness) (**Go** + local Pest / headed e2e evidence), and this changelog.
- **Go-live:** Migrate-only through `2026_10_24_190027_expand_live_chat_visitor_phone_prechat_and_bump_to_2_1_0`. Redeploy Backend widget JS; re-copy embed snippet with `live-chat.js?v=2.1.0`. Ensure each widget has a default department and agents with `live-chat.reply` on that roster.

## Live Chat 2.0.0 — proactive rules, CSAT, transcript, IP ban, visitor notes (2026-10-23)

- **EloSync-Backend:** Catalog **1.9.0 → 2.0.0** (`live_chat_phase_four_and_bump_to_2_0_0`). **Proactive rules** (`live_chat_proactive_rules`) + `live-chat:scan-proactive` (every minute) open chats and send invite messages when path/dwell/pages match; fans out `LiveChatInvite` + Automation `live_chat.proactive_invite_sent`. **CSAT** after close (`csat_score` / comment on conversation; public `POST …/csat`; widget `csat_enabled`). **Email transcript on close** (`email_transcript_on_close`, `LiveChatTranscriptMail`, soft-fail). **IP ban list** (`live_chat_banned_ips`; optional `ban_ip` on visitor ban). **Visitor notes** CRUD (`live_chat_visitor_notes`). Embed cache-bust **2.0.0** (`WidgetScriptVersion`). **Production remediations:** reactivate widgets on module activate/reinstall; unique per-visitor session revoke hashes (fixes unique constraint on cancel).
- **EloSync-Frontend:** Settings → Live Chat proactive rules panel, CSAT + transcript toggles; inbox visitor panel notes + **Also ban this IP**; invite dialog validation + close; headed e2e **11/11** one-session coverage.
- **EloSync-Mobile:** Live visitors invite body (from **1.7.0**); visitor intel type fields synced.
- **EloSync-Docs:** User / developer / API / deployment hubs, [2.0.0 production readiness](/deployment/live-chat-2-0-0-production-readiness) (Go + local Pest/headed evidence), and this changelog.
- **Go-live:** Migrate-only through `2026_10_23_130100_live_chat_phase_four_and_bump_to_2_0_0` (catalog **2.0.0**). Ensure scheduler runs `live-chat:scan-proactive` (with `live-chat:scan-idle` and `live-chat:purge-visitors`). Deploy Backend widget JS + Frontend SPA; re-copy embed snippet with `live-chat.js?v=2.0.0` (or purge CDN for stale unversioned URLs).

## Live Chat 1.9.0 — public identify (2026-10-23)

- **EloSync-Backend:** Catalog **1.8.0 → 1.9.0**. Public `POST …/identify` (Bearer session) sets name/email, `external_user_id` (`user_id`), and `custom_attributes` (max 20 keys). Visitor merge by `client_id` on session create when returning browsers match.
- **EloSync-Frontend:** Visitor panel shows external user id + custom attributes when present.
- **EloSync-Docs:** Developer + API identify docs; folded into **2.0.0** go-live path above.

## Live Chat 1.8.0 — visitor intel (2026-10-23)

- **EloSync-Backend:** Catalog **1.7.0 → 1.8.0**. Heartbeat/session capture page title, page history (rolling), city/region, device type, screen, language, landing URL, UTM params, `session_started_at`, `visit_count`, `client_id` (indexed per tenant). CDN headers enrich geo when available.
- **EloSync-Frontend:** Live visitors + inbox visitor panel show richer intel (page trail, UTM, device, dwell hints).
- **EloSync-Docs:** Developer heartbeat intel + user visitor panel; folded into **2.0.0** go-live path above.

## Live Chat 1.7.0 proactive invite delivery (2026-10-23)

- **EloSync-Backend:** Catalog **1.6.0 → 1.7.0**. `POST …/visitors/{id}/open-chat` accepts optional `body` invite text; fans out public `LiveChatInvite` on `live-chat.visitor.{uuid}` plus agent message when body present. Embed hydrates/polls/subscribes when heartbeat discovers an open conversation; subscribes to the visitor channel as soon as a session exists; auto-opens panel + soft beep on invite. Embed cache-bust stepped toward **2.0.0**.
- **EloSync-Frontend:** Live visitors **Chat** opens an invite dialog (message required) then switches to Inbox.
- **EloSync-Mobile:** `openVisitorChat` accepts optional invite body.
- **EloSync-Docs:** User / developer / API hubs + this changelog.
- **Go-live:** Included in the **2.0.0** migrate chain (`1.7.0` catalog bump migration + later phase migrations). Ship **2.0.0** readiness checklist for production.

## Website module catalog sync (2026-10-23)

- **EloSync-Website:** Static `MODULES` fallback and `/modules/[slug]/` pages now mirror Central product modules previously missing from marketing (Resellers, Reseller Payouts, Email, Announcements, Live Chat, Team Chat, Departments, Storage, Customer Portal, Assets, Short Links). Added `storage` and `collaboration` marketplace categories and Lucide icon maps. Mounted a light-theme filterable catalog on `/marketplace/` (was copy-only). Headed Playwright `npm run test:e2e:modules:headed` **1/1** (one session: catalog filters, detail pages, pricing free list, beta HTML5 validation + resend invite). Capacity packs stay in-app Marketplace billing, not marketing cards.
- **EloSync-Docs:** [Website module catalog sync production readiness](/deployment/website-module-catalog-sync-production-readiness).
- **Go-live:** Deploy Website static export after `npm run build`. No Backend/Frontend migrate.

## Short Links 2.0.0 — analytics, experiences, marketing, geo/domains (2026-10-22)

- **EloSync-Backend:** Catalog **short-links 1.2.0 → 2.0.0**. Richer click analytics (unique clicks, browser/OS, hourly buckets, date filters, CSV export). Link types `redirect` \| `splash` \| `bio` with public Blade pages and `view`/`cta` click events. Marketing controls: `starts_at`, password gate, max clicks, campaign/tags, QR SVG (BaconQrCode). Geo via `CF-IPCountry`/`X-Country-Code`, daily rollups (`short-links:rollup-clicks`), custom short domains with TXT verify. Pest ShortLink suite **25** tests.
- **EloSync-Frontend:** Analytics charts/date range/export/countries; splash/bio editors; marketing fields; QR download; list type column/filter; view/sheet splash & bio panels; custom short domain panel (propose / TXT / verify). Playwright `test:e2e:short-links` (+ headed 2.0 workflow) covers unique clicks, export, splash/bio, QR, and domain panel.
- **EloSync-Mobile:** Short link create/edit/view supports redirect/splash/bio types (headline/CTA/theme and bio link lines).
- **EloSync-Mobile:** Analytics summary (totals + unique + recent by-day) on view; type field on models.
- **EloSync-Docs:** User/developer/API/deployment short-links pages updated for 2.0.
- **Go-live:** Backend migrate-only through `bump_short_links_module_to_2_0_0`. Deploy Frontend after build; hard-refresh SPA. Keep queue workers running for click jobs. Optional: schedule `short-links:rollup-clicks --prune`.

## Stale workspace header + Central owner login credentials (2026-10-21)

- **EloSync-Backend:** `InitializeTenancy` prefers Bearer-token workspace over a conflicting `X-Tenant-*` header, and prefers email → workspace over a stale header on login / forgot / reset. Central `POST /tenants/{tenant}/owner-credentials` (`tenants.update`) updates owner login email and/or password (revokes tokens on password change; syncs contact email when it matched the previous owner email). Impersonation start returns `workspace` slug/domain. Pest: `StaleWorkspaceHeaderAuthTest`, `TenantUpdateOwnerCredentialsTest`, impersonation start payload.
- **EloSync-Frontend:** Tenant axios omits `X-Tenant-Domain` when a Bearer is attached; Central impersonation clears/replaces `dc_saas_tenant_domain` from the start response. Tenant details **Owner login** dialog for email/password. Headed Playwright `npm run test:e2e:owner-credentials:headed` (one Central session).
- **EloSync-Docs:** Authentication, Central API, Admin UI, [production readiness](/deployment/owner-access-stale-tenant-header-production-readiness), and this changelog.
- **Go-live:** Deploy Backend and Frontend together. No migrate. Hard-refresh the SPA after Frontend deploy.

## Customizable tenant dashboard layouts (2026-10-21)

- **EloSync-Backend:** Per-user `users.dashboard_layout` JSON. `GET /dashboard` returns ordered/visible widgets plus `layout` (catalog, templates, `new_widget_ids`). `PUT /dashboard/layout` applies a platform template or custom show/hide + order. Eligibility (module + permission) always wins. Pest: `DashboardLayoutTest` + widget suite **14/14**.
- **EloSync-Frontend:** Dashboard **Customize** sheet — templates (Balanced, Sales rep, Sales manager, Service desk, Project ops, Finance ops, CRM lite), drag-reorder, show/hide, save. Insights grid follows the saved order. Headed one-session Playwright `npm run test:e2e:tenant-dashboard:customize:headed` **1/1**; tenant dashboard suite **3/3**.
- **EloSync-Docs:** Tenant application user guide, [tenant dashboard API](/api/tenant-v1-dashboard), and [production readiness](/deployment/dashboard-layout-customize-production-readiness).
- **Go-live:** Backend migrate-only (`users.dashboard_layout`). Deploy Frontend after production build; hard-refresh SPA.

## Documents nested folders + version history (documents 1.7.0) (2026-10-20)

- **EloSync-Backend:** Nested `document_folders` (max depth 5) with optional `documents.folder_id`; list filter `folder_id` / unfiled; folder CRUD under `/documents/folders`. File replace archives the previous blob as `document_versions`; list / download / restore versions (restore copies to a new path). Storage `usedBytes` includes version bytes; force-delete removes current + version objects. Catalog **documents 1.6.0 → 1.7.0**. Pest: `DocumentTest` folders + versions.
- **EloSync-Frontend:** Manage folders dialog, folder filter/picker, Versions panel on view + list peek. Playwright Documents workflow covers nested folders, folder filter, replace → version download/restore.
- **EloSync-Docs:** Documents user/developer/API/deployment guides, roadmap, [production readiness](/deployment/documents-folders-versions-1-7-0-production-readiness), and this changelog.
- **Go-live:** Backend migrate-only (`document_folders`, `document_versions`, `folder_id`, catalog bump). Deploy Frontend after production build; hard-refresh SPA. Mobile Documents folders/versions remain out of scope for this release.

## Central operator notification mailbox (2026-10-20)

- **EloSync-Backend:** System setting `ops_notification_email` (Central Settings → Mail) receives queued mail for new feedback, beta applications, and self-service workspace signups. A blank address sends none of those. Superadmin users are not recipients. Admin-created workspaces stay quiet. Critical bugs use the same feedback mail with a critical subject. Public `support_email` is unchanged. Pest: feedback, beta application, registration, tenant provisioning, and system settings.
- **EloSync-Frontend:** Operator notification email field on Central Settings → Mail. Headed Playwright `npm run test:e2e:ops-notification:headed` (one central login): invalid email shows the field error and toast, a valid address saves and reloads, clearing it saves blank, then the previous value is restored.
- **EloSync-Docs:** Central settings, feedback system, central API, [production readiness](/deployment/ops-notification-email-production-readiness), and this changelog.
- **Go-live:** No migrate. Deploy Backend and Frontend together, then set the mailbox under Central Settings → Mail. Until it is set, these three alerts are not sent.

## Expense itemized lines (expenses 1.7.0) (2026-10-19)

- **EloSync-Backend:** Optional `lines` on expense create/update (description, amount, tax, category, max 50). Header amount and tax are recomputed from the lines; header category is that category when every line shares one, otherwise null. Category list filter matches the header or any line. Purchase-order convert copies each line and splits purchase-order tax in proportion to line amount. Pay still posts one expense debit for the gross. Catalog **expenses 1.6.0 → 1.7.0**. Pest: `ExpenseLinesTest`, `ExpensesModuleVersion170BumpTest`.
- **EloSync-Frontend:** Draft expense form line editor. List, view, and record sheet show lines and a Mixed badge when categories differ. Headed Playwright `npm run test:e2e:expenses:lines:headed`.
- **EloSync-Mobile:** Create, edit, and view send and render the same lines.
- **EloSync-Docs:** Expenses user guide, developer guide, tenant API, roadmap, upgrade, and [production readiness](/deployment/expense-lines-1-7-0-production-readiness). Reimbursement beyond paid stays deferred.

## Expense unpay (expenses 1.6.0) (2026-10-19)

- **EloSync-Backend:** `POST /expenses/{id}/unpay` (`expenses.pay`) returns a paid expense to approved, clears the payment account links, and voids the payment journal when Accounting is entitled. A locked fiscal period leaves the expense paid. `POST /expenses/{id}/status` to `approved` from `paid` uses the same path and permission. Catalog **expenses 1.5.0 → 1.6.0**. Pest: `ExpenseAccountingTest`, `ExpensesModuleVersion160BumpTest`.
- **EloSync-Frontend:** Expense page **Undo payment** confirm. Headed one-session Playwright `npm run test:e2e:expenses:unpay:headed` covers create validation, pay-dialog cancel, posted `6000`/`1000` journal, undo cancel, voided journal, and a second pay.
- **EloSync-Mobile:** Expense screen **Undo payment** confirm, including expenses paid on the web.
- **EloSync-Docs:** Expenses and accounting guides, API, roadmap, upgrade, and [production readiness](/deployment/expense-unpay-production-readiness).
- **Go-live:** Backend migrate-only. Deploy Frontend after production build; hard-refresh SPA. Ship the mobile build with the same API.

## Asset depreciation journals (assets 1.3.0 / accounting 1.10.0) (2026-10-18)

- **EloSync-Backend:** Straight-line monthly depreciation. First post capitalizes Dr Fixed Assets `1500` / Cr Owner Equity `3000`. Each month debits Depreciation Expense `6500` and credits Accumulated Depreciation `1550`. New permission `assets.depreciate`. Soft dependency assets → accounting. Catalog **assets 1.2.0 → 1.3.0**, **accounting 1.9.0 → 1.10.0**. Pest: `AssetDepreciationTest`.
- **EloSync-Frontend:** Asset form useful life, salvage, and depreciation start. Asset page and list **Post depreciation**. Headed one-session Playwright covers empty name, salvage, early month, journal lines `1500`/`3000` and `6500`/`1550`, duplicate month, and list batch skip. `npm run test:e2e:assets:depreciation:headed` **1/1**.
- **EloSync-Mobile:** Same fields, book value, and post action on the asset screen.
- **EloSync-Docs:** Assets and accounting guides, API, roadmap, upgrade, and [production readiness](/deployment/asset-depreciation-journals-production-readiness).
- **Go-live:** Backend migrate-only. Deploy Frontend after production build; hard-refresh SPA. Ship the mobile build with the same API. Existing assets are not backfilled.

## Payment create hides fully paid invoices (2026-10-18)

- **EloSync-Backend:** `GET /invoices?allocatable=1` returns invoices with `balance_due > 0` whose status is not `paid` or `cancelled`. Pest: `CustomerInvoiceTest`.
- **EloSync-Frontend:** Create payment allocation picker uses that filter. Edit still shows invoices already allocated on the draft.
- **EloSync-Docs:** Payments user/developer guides, invoice API query, [production readiness](/deployment/payment-allocatable-invoice-picker-production-readiness), and this changelog.
- **Go-live:** deploy Backend and Frontend together. No migrate.

## Ask EloSync Inventory triage tools (ai 1.22.0) (2026-10-17)

- **EloSync-Backend:** Ask EloSync Inventory triage: `get_product` (stock levels / value when `inventory.view`), `get_low_stock`, `get_inventory_stats`, confirmed write `add_product_note`. Catalog **ai 1.21.0 → 1.22.0** (migrate-only + CatalogSeeder). Pest: authz + write confirmation + catalog bump.
- **EloSync-Frontend:** Playwright AI suite Inventory triage propose→confirm product note.
- **EloSync-Docs:** AI tools / API / user guide / deployment + [production readiness](/deployment/ai-inventory-triage-production-readiness) + this changelog.
- **Go-live:** Backend migrate-only catalog bump. Confirm UI is tool-agnostic.

## Inventory moving-average valuation (1.5.0) (2026-10-17)

- **EloSync-Backend:** Stock in and purchase-order receive fold inbound unit cost into a product-level moving average on `products.cost`. Stock movements store `unit_cost`. Stock levels expose `unit_cost` / `value`; stats add `total_inventory_value`. Optional adjust `unit_cost` for stock in / set-quantity increases. Catalog **inventory 1.4.0 → 1.5.0**. Pest: `InventoryMovingAverageValuationTest`, catalog bump.
- **EloSync-Frontend:** Stock list shows Avg cost and Value; KPI **Inventory value**; adjust dialog optional unit cost. Playwright inventory-phase asserts the value KPI after stock in.
- **EloSync-Docs:** Inventory user/developer/API/deployment guides + [production readiness](/deployment/inventory-moving-average-1-5-0-production-readiness) + this changelog.
- **Go-live:** Backend migrate-only (`unit_cost` on `stock_movements`, catalog bump). Deploy Frontend after production build; hard-refresh SPA.

## Inventory serial/lot PO receive + transfers (inventory 1.4.0 / purchase-orders 1.7.0) (2026-10-17)

- **EloSync-Backend:** Purchase-order receive accepts per-line `serials[]` / `lot` (+ optional `lot_expires_at`) and posts serial/lot stock in. Omitting `lines` on full receive is rejected when any remaining line is serial/lot tracked. Transfer complete accepts per-line `serials[]` / `lot`, moves serials between warehouses, and adjusts lot quantities on transfer out/in. Catalog **inventory 1.3.0 → 1.4.0**, **purchase-orders → 1.7.0**. Pest: `StockSerialTest`, `StockLotTest`, `PurchaseOrderSerialLotReceiveTest`, catalog bumps.
- **EloSync-Frontend:** Receive dialog collects serials/lot per tracked line. Transfer complete dialog collects serials/lot when lines are tracked. Headed Playwright: `test:e2e:inventory-phase:headed` **10/10**.
- **EloSync-Docs:** Inventory/PO user, developer, API, deployment guides + [production readiness](/deployment/inventory-serial-lot-receive-transfer-1-4-0-production-readiness) + this changelog.
- **Go-live:** Backend migrate-only (catalog bumps). Deploy Frontend after production build; hard-refresh SPA.

## Inventory serial + lot tracking MVP (products 1.5.0 / inventory 1.3.0) (2026-10-17)

- **EloSync-Backend:** Products gain `track_serials` and `track_lots` (mutually exclusive; enable only at zero on-hand). `stock_serials` stores per-unit serials; `stock_lots` stores lot quantities with optional `expires_at`. Stock adjust `in`/`out` accept `serials[]` or `lot` (+ optional `lot_expires_at`). Absolute adjust, purchase-order receive, and warehouse transfer complete reject serial/lot-tracked products. Catalog **products → 1.5.0**, **inventory → 1.3.0**. Pest: `StockSerialTest`, `StockLotTest`, `ProductSerialFlagTest`, catalog bumps.
- **EloSync-Frontend:** Product form **Track serials** / **Track lots** switches; Adjust stock collects serials or lot (+ optional expiry). Inventory-phase Playwright covers missing-serial and missing-lot validation plus happy-path stock in.
- **EloSync-Docs:** Products/Inventory user, developer, API, deployment guides + [production readiness](/deployment/inventory-serial-lot-1-3-0-production-readiness) + this changelog.
- **Go-live:** Backend migrate-only (`track_serials`, `track_lots`, `stock_serials`, `stock_lots`, catalog bumps). Deploy Frontend after production build; hard-refresh SPA. Serial/lot-aware PO receive and transfers remain deferred.

## Accounting vendor AP settle / Pay vendor (1.9.0 / 1.6.0) (2026-10-17)

- **EloSync-Backend:** `POST /purchase-orders/{id}/pay-vendor` with `paid_from_account_id` posts Dr Accounts Payable `2000` / Cr cash-bank for each open receipt journal, stores `payment_journal_entry_id` + `paid_from_account_id` on the receipt, and rejects a second settle. New permission `purchase-orders.pay`. Catalog **accounting 1.8.0 → 1.9.0**, **purchase-orders 1.5.0 → 1.6.0**. Pest: `PurchaseOrderVendorPaymentTest`, `AccountingModuleVersion190BumpTest`.
- **EloSync-Frontend:** Purchase order page shows **Accounts payable open** and **Pay vendor** (cash/bank picker) when Accounting is entitled and AP is open; convert-to-expense is hidden while AP is open.
- **EloSync-Docs:** Accounting and purchase-order guides, roadmap, upgrade, and [production readiness](/deployment/accounting-vendor-ap-settle-1-9-0-production-readiness).
- **Go-live:** Backend migrate-only (receipt payment columns, permission grant, catalog bumps). Deploy Frontend after production build; hard-refresh SPA.

## Fix — Purchase order positive-amount tests and receipt stock idempotency (2026-10-17)

- **EloSync-Backend:** `StockService::postPurchaseOrderReceipt` locks the purchase order, advances `quantity_received`, and skips a second full post so stock cannot double. Purchase order Pest creates that relied on zero-total drafts now send a positive line (`ValidatePositiveDocumentAmount`). Pest: `PurchaseOrderTest`, `InventoryTest`, `InventoryCostJournalTest` green.
- **EloSync-Docs:** This changelog note + [production readiness](/deployment/accounting-ap-cogs-1-8-0-production-readiness) regression note.
- **Go-live:** deploy Backend; no migrate / no catalog bump.

## Accounting purchase receipts and inventory journals (1.8.0) (2026-10-17)

- **EloSync-Backend:** Receiving a purchase order posts one journal when Accounting is installed. Tracked products debit Inventory Asset `1200` and credit Accounts Payable `2000` at quantity × unit price. Other lines debit Operating Expenses `6000`. `tax_rate` is not posted. A receipt that already has a journal is not posted again. Manual stock in debits `1200` and credits Owner Equity `3000` at product cost. Manual stock out debits Cost of Goods Sold `5000` and credits `1200`. Stock adjust journals only the quantity change. Warehouse transfers post no journal. Purchase-order receipt stock-in does not also post a movement journal. If the purchase order was already converted to an expense, the payable journal is skipped. Convert to expense is rejected when a receipt journal already exists. Cancelling a purchase order does not reverse stock or journals. Catalog **accounting 1.7.2 → 1.8.0**. Optional soft dependencies: purchase-orders and inventory → accounting. Pest: `InventoryCostJournalTest`, `AccountingModuleVersion180BumpTest`.
- **EloSync-Frontend:** No new posting screen. Headed one-session Playwright covers empty purchase-order validation, an over-receive that stays open, the receipt journal (`1200` / `2000`), an unbalanced journal that stays on the form, stock-adjust validation then stock out, a transfer that adds no movement journal, and convert-to-expense blocked after the receipt journal. `test:e2e:accounting:ap-cogs:headed` **1/1**.
- **EloSync-Docs:** Accounting user, developer, and dependency guides, purchase-order and inventory guides, API notes, roadmap, upgrade, and [production readiness](/deployment/accounting-ap-cogs-1-8-0-production-readiness).
- **Go-live:** Backend migrate-only (`journal_entry_id` on receipts and stock movements, catalog bump). No SPA change. Existing receipts are not backfilled. See [production readiness](/deployment/accounting-ap-cogs-1-8-0-production-readiness).

## Automation if/else branches (1.9.0) (2026-10-17)

- **EloSync-Backend:** Workflows can store `branches` (first match wins; one otherwise branch last, with no conditions). Shared actions still run first. Branch conditions are not workflow gates. The chosen action ids are stored on the run so a delay resumes the same plan. Template `manual_priority_branch`. Catalog **automation 1.8.0 → 1.9.0**. Pest: `AutomationBranchTest`.
- **EloSync-Frontend:** Builder gains **Branches** (Add branch / Add otherwise) after shared actions. An empty branch condition shows the API validation toast and stays on the form. Headed one-session Playwright: `test:e2e:automation:headed` **1/1**.
- **EloSync-Docs:** User, developer, API, roadmap, upgrade + [production readiness](/deployment/automation-branching-1-9-0-production-readiness) + this changelog.
- **Go-live:** Backend migrate-only (new `automation_branches` table, nullable `branch_id` on conditions and actions, catalog bump). Deploy Frontend after production build; hard-refresh SPA. Existing linear workflows keep running. See [production readiness](/deployment/automation-branching-1-9-0-production-readiness).

## Payments live Stripe refunds (1.7.0) (2026-10-17)

- **EloSync-Backend:** Posted payments with `gateway_provider=stripe` refund the captured PaymentIntent on the workspace Stripe account before the ledger write (`TenantStripeRefundService`). Checkout Session ids resolve to a PaymentIntent. `customer_payments.gateway_mode` records sandbox/live; `customer_payment_refunds.stripe_refund_id` is unique. `refund.created` / `charge.refunded` book the ledger once. Manual methods stay ledger-only. Catalog **payments 1.6.0 → 1.7.0**. Pest: `CustomerPaymentStripeRefundTest`.
- **EloSync-Frontend:** Payment page uses **Refund via Stripe** when the payment is a Stripe capture and **Record refund** otherwise. A blank, zero, or over-balance amount shows an inline error and stays disabled. Refund rows show `stripe_refund_id`. Headed Playwright: `test:e2e:payments:headed` **10/10** (one workflow login covers validation, a $20 ledger refund, and the Stripe label without a live charge).
- **EloSync-Docs:** Payments user, developer, and API guides + roadmap + [production readiness](/deployment/payments-stripe-refunds-1-7-0-production-readiness) + this changelog.
- **Go-live:** Backend migrate-only. Deploy Frontend after production build; hard-refresh SPA. Add `refund.created` to the workspace Stripe webhook. See [production readiness](/deployment/payments-stripe-refunds-1-7-0-production-readiness).

## Companies duplicate matching and merge (1.5.0) (2026-10-16)

- **EloSync-Backend:** Companies store a non-unique `normalized_name` (lowercase, trimmed, punctuation and suffixes such as Inc/LLC/Ltd removed), backfilled for existing rows. Company CSV/XLSX import matches that key, or website/email domain, before creating a company. Contact import and lead conversion reuse the same key so spelling variants stay on one company. Preview reports matched existing company vs new company. `POST /companies/{id}/merge-preview` and `POST /companies/{id}/merge` (`companies.delete`) move related records onto the primary, fill only empty fields, write a merged-from activity, and soft-delete the duplicates. Catalog **companies 1.4.0 → 1.5.0**. Pest: `CompanyDuplicateTest`.
- **EloSync-Frontend:** Company import preview shows the matched/new counts. The company directory badges possible duplicates. The company page lists them and confirms a merge with the records that will move. The create form rejects an invalid email before submit, and the merge confirmation labels empty fields (Email, Phone, Website, Industry, Address, Source). Headed one-session Playwright: `npm run test:e2e:companies:headed`.
- **EloSync-Docs:** Companies user, developer, and API guides + [production readiness](/deployment/companies-duplicate-merge-1-5-0-production-readiness) + this changelog.
- **Go-live:** Backend migrate-only (adds `companies.normalized_name`, backfills it, bumps the catalog). Deploy Frontend after production build; hard-refresh SPA. Do not add a unique index until existing duplicate companies are merged. See [production readiness](/deployment/companies-duplicate-merge-1-5-0-production-readiness).

## Fix — Task drawer @mentions (2026-10-16)

- **EloSync-Frontend:** Task list peek Comments tab uses `MentionComposer` (`#task-sheet-note`) like the full record page and Leads notes sheet — typing `@` suggests teammates and persists `@[Name](user:ID)` tokens for `task.mentioned` notifications.
- **EloSync-Docs:** Tasks user/developer guides + [tabbed drawers readiness](/deployment/tabbed-module-record-drawers-production-readiness) R2 update + this changelog note.
- **Go-live:** deploy Frontend after production build; hard-refresh SPA. No Backend migrate.

## Queued mail resolves tenant provider without tenancy bootstrap (2026-10-16)

- **EloSync-Backend:** `EmailConfigResolver::forQueueJob()` + `ApplyEmailRuntimeConfig` fall back to the job’s `tenantId` / notifiable `tenant_id` when Stancl tenancy is not initialized on the worker, so custom-SMTP workspaces no longer inherit a broken Central Postmark. System-mode tenants still use Central (failures remain acceptable when Central is misconfigured). Pest: `EmailQueueRuntimeConfigTest` lost-tenancy cases.
- **EloSync-Docs:** [Multi-provider email](/developer-guide/multi-provider-email) + this changelog note.
- **Go-live:** deploy Backend; restart Horizon (`php artisan horizon:terminate`). No migrate. Optional: prune old `emails` failed jobs that only failed with Postmark “valid Server token” after confirming custom-SMTP digests send.

## Payroll deduct offs/holidays adjacent to absences (2026-10-15)

- **EloSync-Backend:** New tenant setting `payroll_deduct_adjacent_non_work` (Attendance group, default **off**). When on, `PayPeriodCalculator` deducts contiguous weekly offs and workspace holidays whose adjacent work day is full Absent (incl. inferred) or unpaid leave. Paid leave does not bridge. Pest: `PayPeriodCalculatorTest` adjacent cases.
- **EloSync-Frontend:** Settings → Attendance toggle **Deduct salary for offs/holidays next to absences**. Headed one-session Playwright: `test:e2e:payroll-adjacent-non-work:headed`.
- **EloSync-Docs:** User/developer attendance, payroll, tenant-settings + [production readiness](/deployment/payroll-adjacent-non-work-deduction-production-readiness) + this changelog note.
- **Go-live:** deploy Backend + Frontend together; no migrate / no catalog bump. Toggle stays off until an admin enables it. See [production readiness](/deployment/payroll-adjacent-non-work-deduction-production-readiness).

## Attendance holidays + auto-absent (1.10.0) (2026-10-14)

- **EloSync-Backend:** Workspace holidays (`attendance_holidays`) with admin/owner CRUD (`/attendance-holidays`). Month matrix synthesizes `source=inferred` Absent for past/today work days with no record (never future; never holidays) and `source=holiday` cells. Export adds `H=Holiday`. `PayPeriodCalculator` deducts inferred absents and skips holidays. Catalog **attendance 1.9.0 → 1.10.0**. Pest: `AttendanceHolidayAndMatrixInferenceTest`, catalog bump; existing matrix/payroll tests freeze time before fixture months.
- **EloSync-Frontend:** Settings → Attendance **Manage holidays**; Attendance → Month **Holidays** dialog + click day header to mark/clear; matrix shows Holiday / auto-Absent vs off-day/future blanks.
- **EloSync-Docs:** User/API/developer/deployment + this changelog note for holidays and auto-absent.

## Attendance month matrix + export (1.9.0) (2026-10-14)

- **EloSync-Backend:** `GET /attendance-records/matrix` (employee × day for `month=YYYY-MM`) and `GET /attendance-records/export` (CSV/XLSX with `P`/`A`/`L`/`R`/`HD` codes). New permission `attendance.export` granted to default admin + manager. Visibility matches list (`visibleEmployeeIds`). Catalog **attendance 1.8.0 → 1.9.0**. Pest: `AttendanceMatrixTest`, catalog bump.
- **EloSync-Frontend:** Attendance **Table | Month** toggle, month stepper (calendar-safe, no timezone day-shift), department/employee-status filters, matrix grid, Export CSV/Excel. Playwright headed shared-session: validation, CRUD, self check-in/out, late reason, month matrix + export downloads (`test:e2e:attendance:headed`).
- **EloSync-Docs:** User/developer/API/deployment guides + [production readiness](/deployment/attendance-month-matrix-1-9-0-production-readiness) + this changelog.
- **Go-live:** migrate-only (grant `attendance.export` + catalog bump). Deploy Frontend after production build; hard-refresh SPA. See [production readiness](/deployment/attendance-month-matrix-1-9-0-production-readiness).

## Tenant Stripe + Customer Portal invoice Checkout (1.6.0 / 1.4.0) (2026-10-13)

- **EloSync-Backend:** Workspace Stripe connection (`tenant_stripe_connections`) with sandbox/live keys, mode toggle, enable, test, disconnect; permission `payments.manage_integrations`. Soft-deleted connections are **restored** on save so reconnect stays ready on GET. Portal `POST /portal/invoices/{id}/checkout` creates Stripe Checkout Session; webhook `POST /webhooks/tenant/{tenant}/stripe/customer-payments` posts gateway `CustomerPayment` (idempotent). Catalog **payments 1.5.0 → 1.6.0**, **customer-portal 1.3.0 → 1.4.0**. Pest: `TenantStripeIntegrationTest` (incl. restore), `PortalInvoiceCheckoutTest`, catalog bumps.
- **EloSync-Frontend:** Payments → Stripe dialog; portal invoice **Pay now** when `online_payment_available`. Playwright payments workflow asserts Stripe dialog.
- **EloSync-Docs:** User/developer/API/upgrade/roadmap + [production readiness](/deployment/tenant-stripe-portal-checkout-production-readiness) + this changelog.
- **Go-live:** Backend migrate-only; deploy Frontend after production build; hard-refresh SPA. Configure Stripe webhook URL from the dialog for sandbox and/or live.

## Calendar named-calendar provider sync/watches (1.10.0) (2026-10-13)

- **EloSync-Backend:** Named EloSync calendars get secondary Google/Outlook calendars + watches (`calendar_provider_links`); ensure on create / Sync now / OAuth connect. Named-calendar events push to the link’s secondary calendar; inbound pull/webhook resolve link watches and ingest with `calendar_id`. Per-provider `calendar_event_provider_mappings` (fixes dual-connect single-column clobber). Google OAuth scope → full `calendar` (reconnect required). Catalog **calendar 1.9.0 → 1.10.0**. Pest: `NamedCalendarProviderSyncTest`, catalog bump.
- **EloSync-Frontend:** Manage calendars shows Google/Outlook synced badges from `provider_links`; Sync panel copy covers named-calendar secondary calendars + reconnect note. Playwright integrations asserts named-calendar copy.
- **EloSync-Docs:** User/developer/API/upgrade/roadmap + [production readiness](/deployment/calendar-named-provider-sync-1-10-0-production-readiness) + this changelog.
- **Go-live:** Backend migrate-only; deploy Frontend after production build; hard-refresh SPA. Existing Google connections must disconnect/reconnect for the expanded scope.

## WhatsApp Help Desk auto-ticket + bidirectional note sync (1.6.0 / 1.18.0) (2026-10-13)

- **EloSync-Backend:** Opt-in `auto_create_help_desk_tickets` on WhatsApp connections; inbound chats can auto-open Help Desk tickets when Help Desk is entitled. Public notes sync both ways (WhatsApp inbound → ticket notes without SLA first response; staff public notes → WhatsApp inside the 24h window) with FK loop prevention. Catalog **whatsapp-cloud 1.5.0 → 1.6.0**, **help-desk 1.17.x → 1.18.0**. Pest: `WhatsAppHelpDeskBridgeTest` + catalog bumps.
- **EloSync-Frontend:** WhatsApp inbox setting toggle for auto-create Help Desk tickets (gated by Help Desk entitlement). Playwright headed one-session: `test:e2e:whatsapp-cloud:headed` **10/10**.
- **EloSync-Mobile:** Connection type exposes `auto_create_help_desk_tickets`.
- **EloSync-Docs:** User/developer/API/upgrade/roadmap + [production readiness](/deployment/whatsapp-help-desk-bridge-1-6-0-production-readiness) + this changelog.
- **Go-live:** Backend migrate-only; deploy Frontend after production build; hard-refresh SPA.

## Human-readable status timing (tasks 1.10.1 / help-desk 1.17.1) (2026-10-13)

- **EloSync-Backend:** Status timing `formatted` / `duration_formatted` values use compact human text (`45m`, `3h`, `1d 2h 5m`) instead of `DD:HH:MM`. Catalog **tasks 1.10.0 → 1.10.1**, **help-desk 1.17.0 → 1.17.1**. Pest: `DurationFormatTest`, status timing + catalog bump tests.
- **EloSync-Frontend:** Timing summaries and activity duration fallbacks use the same human-readable formatter.
- **EloSync-Docs:** User/developer/API guides + this changelog.
- **Go-live:** Backend migrate-only; deploy Frontend after production build; hard-refresh SPA.

## Help Desk status timing (1.17.0) (2026-10-13)

- **EloSync-Backend:** Help Desk tickets track per-status time. Nullable `started_at` (first `in_progress`) and `resolved_at` (first `resolved` / `closed`); activity type `status_changed` with `duration_seconds`; detail `timing` summary (`created_to_resolved`, `started_to_resolved`, segments, `time_in_status`) as `DD:HH:MM`. Reopen clears `started_at` / `resolved_at` and starts a new cycle. Catalog **help-desk 1.16.0 → 1.17.0**. Pest: `HelpDeskStatusTimingTest`.
- **EloSync-Frontend:** Timeline (full page) and list peek Activity show timing summary; status-change rows show durations. Playwright workflow asserts Created → Resolved timing.
- **EloSync-Docs:** User/developer/API/upgrade/roadmap + [production readiness](/deployment/help-desk-1-17-0-production-readiness) + this changelog.
- **Go-live:** Backend migrate-only; deploy Frontend after production build; hard-refresh SPA.

## Invoice PDF omit-empty bank fields + quotation share payment_bank (2026-10-12)

- **EloSync-Backend:** Invoice Dompdf Payment Information omits remittance cells when bank name / account name / account number / IBAN / SWIFT are empty (no dash placeholders). Quotation public view summary includes `payment_bank` (enabled accounts only), matching invoices. Pest: sparse-bank PDF HTML + quotation share `payment_bank`.
- **EloSync-Frontend:** Quotation guest share passes `payment_bank` into the shared preview (empty fields already hidden). Headed e2e asserts enabled bank on quotation guest page.
- **EloSync-Docs:** API/user-guide + this changelog.
- **Go-live:** deploy Backend + Frontend together; no migrate / no catalog bump.

## Task status timing (1.10.0) (2026-10-12)

- **EloSync-Backend:** Tasks track per-status time. Nullable `started_at` (first `in_progress`); activity type `status_changed` with `duration_seconds`; detail `timing` summary (`created_to_completed`, `started_to_completed`, segments, `time_in_status`) as `DD:HH:MM`. Reopen clears `started_at` / `completed_at` and starts a new cycle. Catalog **tasks 1.9.0 → 1.10.0**. Pest: `TaskStatusTimingTest`.
- **EloSync-Frontend:** Activity section (full page) and list peek overview show timing summary; status-change rows show durations. Playwright workflow asserts Created → Completed timing.
- **EloSync-Docs:** User/developer/API guides + this changelog.
- **Go-live:** Backend migrate-only; deploy Frontend after production build; hard-refresh SPA.

## Tabbed module record drawers (2026-10-12)

- **EloSync-Frontend:** List peeks use tabbed `ModuleRecordSheet` / `EntityRecordSheet` view mode (Overview, Notes, Follow-ups, Activity, Lines, Timeline, etc.) so agents can work without opening the full page. Shared `RecordSheet*Panel` helpers; **Open full page** remains the escape hatch. Billing docs stay view-peek only for create/edit. Playwright headed one-session: `test:e2e:sheets:headed`.
- **EloSync-Docs:** Module-development / shared-layout hybrid-sheet guidance updated for `renderTabs`; [production readiness](/deployment/tabbed-module-record-drawers-production-readiness) + this changelog.
- **Go-live:** deploy Frontend after production build; hard-refresh SPA. No Backend migrate. See [production readiness](/deployment/tabbed-module-record-drawers-production-readiness).

## Guest share preview PDF parity + branded logo chrome (2026-10-12)

- **EloSync-Backend:** Public invoice/quotation view summaries add Branded-gated chrome (`branded_active`, `logo_url`, `brand_name`), seller `issuer`, `bill_to`, richer lines (`body`, tax), and invoice paid/credited fields for guest HTML preview. Catalog **invoices 1.12.0 → 1.12.1**, **quotations 1.10.0 → 1.10.1**. Pest: share preview chrome + catalog bump.
- **EloSync-Frontend:** Guest `/#/view/invoices|quotations/:token` uses API chrome (tenant logo when Branded; else EloSync) and renders a full document-style preview (issuer, bill-to, lines, totals, banks, notes/terms) with PDF download retained.
- **EloSync-Docs:** User/API/developer notes + this changelog.
- **Go-live:** Backend migrate-only (catalog bump); deploy Frontend after **Frontend production build** publishes `build-artifacts`; Forge-deploy SPA; hard-refresh guest share links.

## Fix invoice/quotation share link SPA publish (2026-10-12)

- **EloSync-Frontend:** Multi-bank settings save typed `invoice_bank_accounts` correctly for TypeScript (`InvoiceBankAccountSetting`), unblocking `tsc` after the billing share PR. Production **Frontend production build** had failed on merge of that feature, so `build-artifacts` never received **Copy share link** / guest view pages; this fix re-publishes artifacts once merged to `main`.
- **EloSync-Docs:** This changelog note + redeploy reminder.
- **Go-live:** merge Frontend → wait for Actions to update `build-artifacts` → Forge deploy SPA from `build-artifacts` (not `main`). Hard-refresh; **Copy share link** appears on unpaid/paid invoices and sent/accepted quotations.

## Open invoice digest email render fix (2026-10-10)

- **EloSync-Backend:** HTML mail for `CustomerInvoiceOverdueDigestNotification` no longer references undefined `$remainingCount` (leftover from the old capped digest). That undefined variable aborted the mail channel after the in-app notification was written, so recipients saw a bell item but no Email Log / inbox message, and same-day dedupe blocked retries. Pest: render regression in `CustomerInvoiceExportAndDigestTest`.
- **Go-live:** deploy Backend; no migrate. For workspaces already marked sent today with no email, clear today’s `invoice.digest:{date}:{userId}` notifications (and matching cache dedupe keys) then run `php artisan invoices:send-overdue-digest`, or wait until the next workspace day.

## Multi bank accounts + public invoice/quotation share links (2026-10-10)

- **EloSync-Backend:** Settings `invoice_bank_accounts` (json) supports multiple remittance accounts with per-account enable/disable; PDF Payment Information and invoice `payment_bank.bank_accounts` show enabled accounts only; legacy flat `invoice_bank_*` keys still hydrate and sync from the first enabled account (cleared when none enabled). Public share tokens on invoices/quotations: `POST …/share-link`, guest `GET …/public/{invoices|quotations}/view/{token}` + `/pdf` (same branded PDF as CRM). Catalog **invoices 1.11.0 → 1.12.0**, **quotations 1.9.0 → 1.10.0**. Pest: bank accounts settings, public share invoice/quotation (incl. token rotation), catalog bump.
- **EloSync-Frontend:** Settings → Branding multi-bank UI (add/remove + show-on-invoice toggle). Invoice/quotation record **Copy share link**; guest pages `/#/view/invoices/:token` and `/#/view/quotations/:token` with PDF download. Accept links remain separate for quotations. Playwright headed one-session: `test:e2e:billing-share:headed`.
- **EloSync-Docs:** User/developer/API guides + [production readiness](/deployment/billing-share-multi-bank-2026-10-10-production-readiness) + this changelog.
- **Go-live:** migrate-only; no new permissions. Existing single bank settings continue to work until edited. See [production readiness](/deployment/billing-share-multi-bank-2026-10-10-production-readiness).

## Communication Templates shared/private visibility (1.1.0) (2026-10-09)

- **EloSync-Backend:** Communication Templates gain `is_shared` (default `true`; existing rows backfilled shared). List scope mirrors Email templates: own + shared for staff; workspace owner sees all private on the manage list; picker/`for_use=1` is own + shared + active only. Update/delete limited to creator or owner. Resource exposes `can_edit` / `can_delete`. Catalog **communication-templates 1.0.0 → 1.1.0**. Pest: `CommunicationTemplateSharingTest`.
- **EloSync-Frontend / Mobile:** “Shared with workspace” on create/edit; Shared/Private column + visibility filter; WhatsApp picker uses `for_use`; row actions respect `can_edit` / `can_delete`. Playwright headed one-session: validation + shared/private CRUD (`test:e2e:communication-templates:headed`).
- **EloSync-Docs:** User/developer/API guides + [production readiness](/deployment/communication-templates-1-1-0-production-readiness) + this changelog.
- **Go-live:** migrate-only; no new permissions. Existing templates stay shared. See [production readiness](/deployment/communication-templates-1-1-0-production-readiness).

## Invoice edit-requests migration idempotent for Forge (2026-10-09)

- **EloSync-Backend:** `2026_10_08_171215_create_customer_invoice_edit_requests_table` skips create when the table already exists and ensures short index `cie_edit_req_tenant_invoice_status_idx` (avoids MySQL 64-char name / half-applied deploy `42S01`).
- **EloSync-Docs:** Upgrade note for operators when Forge migrate fails with table already exists.
- **Go-live:** pull Backend + Docs; re-run `php artisan migrate --force` (no seed). If still blocked on an old release, use the SQL bookkeeping steps in [Upgrade](/deployment/upgrade).

## Configurable digests: open invoices + department report recipients (2026-10-09)

- **EloSync-Backend:** One open-invoice digest (draft / unpaid / partial; Overdue Yes/No column; no row cap) gated by Settings `invoices.digest_enabled` (default off), `invoices.digest_time` (`H:i`), `invoices.digest_user_ids`. Command `invoices:send-overdue-digest` every 5 minutes. Attendance late/yesterday digests send only to department **report recipients** (`department_report_user`); manager not auto-included; no owner fallback; multi-dept recipients get one combined email. Department task summary digest at Daily Reminder Time for the same recipients. Catalog **invoices 1.10.0 → 1.11.0**, **departments 1.1.1 → 1.2.0**, **attendance 1.7.0 → 1.8.0**. Pest: invoice digest, department report recipient digests, attendance digest updates.
- **EloSync-Frontend:** Settings → Notifications invoice digest controls (searchable recipients; current user includable); department create/edit **Report recipients** multi-select (searchable); Playwright headed `tenant-settings.invoice-digest` + departments report-recipient coverage.
- **EloSync-Docs:** Guides/deployment + [production readiness](/deployment/configurable-digests-2026-10-09-production-readiness) + this changelog.
- **Go-live:** migrate-only (`department_report_user` + catalog bumps). Configure invoice digest recipients and department report recipients after deploy; enable attendance digests and assign recipients or emails will not send.

## Attendance backdate permission (1.7.0) (2026-10-08)

- **EloSync-Backend:** Manual create/update for a date other than workspace **today** requires new `attendance.backdate` (default admin + manager). Workspace owner (`superadmin`) may always backdate without the permission. Staff remain today-only. Catalog **attendance 1.6.0 → 1.7.0**. Pest: `AttendanceBackdateTest`.
- **EloSync-Frontend / Mobile:** Date picker locked to today unless the actor has `attendance.backdate` (owner bypass via existing `hasPermission` superadmin rule).
- **EloSync-Docs:** User/developer/API/deployment + this changelog.
- **Go-live:** migrate-only; grant `attendance.backdate` to default admin/manager roles.

## Invoices post-send edit approval (1.10.0) (2026-10-08)

- **EloSync-Backend:** Unpaid invoices (no payments/credits) can receive a **pending edit request** (`POST …/edit-requests`); live content unchanged until `approve`. New permission `invoices.approve_edit` (admin/manager defaults). Approvers notified in-app + email (`customer_invoice.edit_requested`). Reject discards the proposal. Catalog **invoices 1.9.5 → 1.10.0**. Pest: `CustomerInvoiceEditApprovalTest`.
- **EloSync-Frontend:** Request edit from list/view for unpaid; form submits for approval; view banner + Approve/Reject for `approve_edit`.
- **EloSync-Docs:** User/developer/API/deployment + this changelog.
- **Go-live:** migrate-only; grant `invoices.approve_edit`.

## Invoices overdue KPI money scope (1.9.5) (2026-10-08)

- **EloSync-Backend:** `GET /invoices/stats?overdue=1` scopes money KPIs (`total_amount`, `received_amount`, `pending_amount`, `outstanding_balance`) to the overdue set (same as the list). Catalog **invoices 1.9.4 → 1.9.5**. Pest: overdue-scoped stats.
- **EloSync-Docs:** User/developer/API + this changelog.
- **Go-live:** migrate-only; no new permissions.

## Invoices money KPIs, export, overdue digest (1.9.4) (2026-10-08)

- **EloSync-Backend:** Invoice stats add money KPIs (`total_amount`, `received_amount`, `pending_amount`, `outstanding_balance`); stats ignore `overdue` so the KPI strip stays stable. List/export accept `date_from` / `date_to` (issue date). `GET /invoices/export` (CSV/XLSX) behind new `invoices.export`. Show includes workspace `payment_bank` from Branding. Daily `invoices:send-overdue-digest` emails managers (`invoices.view` + `invoices.assign` / superadmin) with overdue rows and deep links (`?overdue=1`). Catalog **invoices 1.9.3 → 1.9.4**. Pest: export, stats money fields, digest, payment bank, catalog bump.
- **EloSync-Frontend:** List defaults to month-to-date issue dates; money KPI strip (colors); Overdue KPI/`?overdue=1` clears dates; 60‑minute list/stats poll; Export menu; create form defaults issue/due to today; record view shows bank account when configured; notification route for `invoice.overdue.digest`.
- **EloSync-Docs:** User/developer/API/deployment + this changelog.
- **Go-live:** migrate-only; grant `invoices.export` to default admin/manager roles via bump migration. Confirm scheduler includes `invoices:send-overdue-digest`.

## Payroll pay slip PDF polish (1.5.1) (2026-10-08)

- **EloSync-Backend:** Pay slip PDF hides **Daily rate**; slip number displays as zero-padded four digits (`0001`). Catalog **payroll 1.5.0 → 1.5.1**. Pest: `MyPaySlipTest` + catalog bump.
- **EloSync-Docs:** User/developer guides + this changelog.
- **Go-live:** migrate-only; no new permissions. Pay-run admin table still shows daily rate for audit.

## Leads follow-up KPI filters (1.9.1) (2026-10-08)

- **EloSync-Backend:** List/board/export accept `follow_up=today|overdue` (pending follow-ups via `UtcInstant` day bounds / now). Stats ignores `follow_up` so KPI strip stays stable. Catalog **leads 1.9.0 → 1.9.1**. Pest: filter + catalog bump.
- **EloSync-Frontend:** Today's / Overdue follow-up KPI cards toggle the matching list/board filter (click again to clear).
- **EloSync-Docs:** User/developer/API + this changelog.
- **Go-live:** migrate-only; no new permissions.

## Help Desk multi-channel intake (1.16.0) + WhatsApp escalate (1.5.0) (2026-10-08)

- **EloSync-Backend:** WhatsApp Cloud `POST …/conversations/{id}/escalate` creates a Help Desk ticket (`source=whatsapp`, transcript snapshot, soft FK `whatsapp_conversations.help_desk_ticket_id`); soft-fails when Help Desk not entitled. Help Desk list accepts `?source=`. Catalog **help-desk 1.15.0 → 1.16.0**, **whatsapp-cloud 1.4.0 → 1.5.0**. Pest: escalate happy/fail + catalog bumps.
- **EloSync-Frontend:** WhatsApp inbox **Escalate** + ticket deep link; Help Desk source badges for email / portal / live-chat / whatsapp. Playwright WhatsApp one-session escalate assert.
- **EloSync-Docs:** User/developer/API/upgrade/roadmap + [production readiness](/deployment/help-desk-1-16-0-production-readiness) + this changelog.
- **Go-live:** migrate-only; no new permissions. Headed Playwright Help Desk **3/3** + WhatsApp Cloud **9/9**. Verdict **Go**.

## Automation generate_order / Purchase Order (1.8.0) (2026-10-08)

- **EloSync-Backend:** New action `generate_order` → `PurchaseOrderService::create` (empty lines; requires `vendor_id` from config or vendor trigger). Optional `auto_send` / `auto_send_whatsapp` mark Sent and email/WhatsApp the vendor (reuses `AutomationDocumentWhatsAppSender`). Registered in `AutomationActionRegistry` / `ActionRunner`; starter template `manual_generate_purchase_order` (`required_modules: ['purchase-orders']`). Catalog **automation 1.7.0 → 1.8.0**. Pest: generate_order draft + email auto-send; catalog bump; companion versions.
- **EloSync-Frontend:** Builder **Generate Purchase Order** (vendor picker, title/notes/assignee, email + WhatsApp auto-send). Playwright extends one-session automation workflow (PO action + WA persist).
- **EloSync-Docs:** User/developer/deployment/upgrade/roadmap + [production readiness](/deployment/automation-generate-order-1-8-0-production-readiness) + this changelog.
- **Go-live:** migrate-only; Horizon `automations` / `emails` / `whatsapp-outbound`. Headed Playwright `test:e2e:automation:headed` **1/1**. Verdict **Go**.

## Automation WhatsApp document auto-send (1.7.0) (2026-10-08)

- **EloSync-Backend:** Optional `auto_send_whatsapp` on `generate_quotation` / `generate_invoice` — after create (and after email `send()` when both flags set), render PDF and `queueMedia` document into an open 24h conversation via `AutomationDocumentWhatsAppSender` (resolve `conversation_id` → `lead_id` → bill-to phone). Soft-gates WhatsApp Cloud; fails the run when conversation/window/actor missing. Catalog **automation 1.6.0 → 1.7.0**. Pest: WA happy path, outside window, module missing, email+WA both on.
- **EloSync-Frontend:** Builder checkbox “Also send PDF on WhatsApp (open 24h conversation)” gated by `hasModule('whatsapp-cloud')`; config persisted. Playwright toggle + save/reload.
- **EloSync-Docs:** Guides + [production readiness](/deployment/automation-whatsapp-document-auto-send-1-7-0-production-readiness) + this changelog.
- **Go-live:** migrate-only; no new permissions. Headed Playwright `test:e2e:automation:headed` **1/1**. Verdict **Go**.

## Calendar named team/department calendars (1.9.0) (2026-10-08)

- **EloSync-Backend:** New `calendars` table (tenant-scoped, soft-deletable `name` + unique `slug` + optional `department_id`, `created_by`). `calendar_events.calendar_id` nullable FK — `null` stays personal (unchanged default). `CalendarController` (`GET/POST/PUT/DELETE /calendar/calendars`, `module:calendar`) behind new `calendar.manage_calendars` permission (admin/manager defaults) for CRUD. `CalendarEventService::applyVisibilityScope` adds named-calendar visibility: the calendar's creator, department members/manager (only when the soft `departments` module is entitled), and anyone with `calendar.view_all`/`calendar.manage_calendars`. Posting an event onto a named calendar requires `calendar.create` **and** membership (creator, department member/manager, or an admin override) — enforced in `CalendarEventService::resolveCalendarId` and mirrored in `CalendarEventPolicy::view` for single-event checks. Overlays (task/lead/meeting) and provider push continue to key off `organizer_id`/`source` and always stay `calendar_id = null`. Catalog **calendar 1.8.0 → 1.9.0** (migrate-only + CatalogSeeder). Pest: `NamedCalendarTest` (CRUD authorization, department entitlement gating, visibility scoping, posting membership), catalog bump test.
- **EloSync-Frontend:** Calendar page gains filter chips (**All** / **Personal** / one per named calendar) wired to the existing events query; a **Manage calendars** action (gated by `calendar.manage_calendars`) opens a create/edit/delete dialog for named calendars, with the department picker soft-gated by `hasModule('departments')`. Event create/edit dialog adds a **Calendar** picker (Personal or any named calendar the user may post to) once at least one named calendar exists. Event detail sheet shows the calendar name as a badge. Playwright named-calendar coverage in one-session `calendar-overlay-sync.spec.ts` and `calendar.workflow.spec.ts`.
- **EloSync-Docs:** Developer/user/API/roadmap + [production readiness](/deployment/calendar-named-calendars-1-9-0-production-readiness) + this changelog.
- **Go-live:** migrate-only; new tenant permission `calendar.manage_calendars` is additive (granted to admin/manager by default via the bump migration). Headed Playwright `test:e2e:calendar` **7/7**. Verdict **Go**.

## Calendar webhook-driven inbound sync (1.8.0) (2026-10-08)

- **EloSync-Backend:** `createWatch` / `renewWatch` / `stopWatch` on `CalendarSyncProviderInterface` (Google channel + Microsoft Graph subscription, same soft-fail/fake pattern as `listEvents`); watch id/resource id/client-state/expiry persisted on `calendar_provider_connections.meta.watch` (+ `external_calendar_id`). Watch is ensured on OAuth connect success and **Sync now**. Public `POST /webhooks/calendar-sync/{provider}` (Google `X-Goog-*` headers; Microsoft Graph `validationToken` handshake + `clientState`-verified notifications) resolves the connection and queues the existing `PullCalendarEventsFromProviderJob` (reuses `pullForUser`). New `calendar:renew-provider-watches` (daily) renews anything inside its expiry window — Microsoft Graph event subscriptions cap out around ~3 days. Hourly `calendar:pull-provider-events` stays as the backstop. Catalog **calendar 1.7.0 → 1.8.0**. Pest: `CalendarProviderWatchTest`, `CalendarWebhookInboundSyncTest`, catalog bump test.
- **EloSync-Frontend:** Calendar → Sync panel now notes connected accounts update in near real-time via provider webhooks (hourly sync as backstop); per-provider "Near real-time" badge once a watch is active.
- **EloSync-Docs:** Developer/user/API/roadmap + [production readiness](/deployment/calendar-webhook-inbound-1-8-0-production-readiness) + this changelog.
- **Go-live:** migrate-only; no new tenant-facing permissions. Verdict **Go**.

## Calendar Project/Contact/Company overlay push (1.7.0) (2026-10-08)

- **EloSync-Backend:** `CalendarEventSourceEnum::shouldPushToProvider()` now returns true for **Project**, **Contact**, and **Company** (still false for **External**). Same soft-fail `PushCalendarEventToProviderJob` path as Meeting/Task/Lead. Catalog **calendar 1.6.0 → 1.7.0** (migrate-only + CatalogSeeder). Pest: `CalendarEventProviderPushTest` overlay + project/contact/company API lifecycle cases; catalog bump test.
- **EloSync-Frontend:** Calendar → Sync panel copy lists Meeting/Task/Lead/Project/Contact/Company overlays; Playwright `calendar-overlay-sync.spec.ts` asserts the expanded copy (and that deferred P/C/C wording is gone).
- **EloSync-Docs:** User/developer/API/roadmap + [production readiness](/deployment/calendar-overlay-provider-push-1-7-0-production-readiness) + this changelog.
- **Go-live:** migrate-only; Horizon **`calendar-sync`** unchanged. Verdict **Go**. Dual-provider single-column mapping remains a known limitation from **1.4.0**.

## Customer Portal depth + Help Desk reopen (1.3.0 / 1.15.0) (2026-10-08)

- **EloSync-Backend:** Portal magic-link (`POST /portal/auth/magic-link` + consume; Central mail; 15 min single-use token); Fortify TOTP on `PortalUser` (login/magic-link challenge + `/portal/auth/two-factor*`); published Knowledge Base portal read APIs. Help Desk: `reopenFromCustomerReply` on portal/email public notes (closed/resolved → open); `HelpDeskCustomerReplyNotification`; email prefs `help_desk_closed` / `help_desk_reopened` / `help_desk_customer_reply` (default off; in-app always). Catalog **customer-portal 1.2.0 → 1.3.0**, **help-desk 1.14.0 → 1.15.0**. Pest: PortalAuth/TwoFactor/KnowledgeBase/HelpDesk reopen + catalog bump tests.
- **EloSync-Frontend:** Portal magic-link request/consume pages, Security (2FA), Knowledge Base list/view, login 2FA challenge; Help Desk staff + portal conversation UI polish; Settings → Notifications Help Desk email toggles; `help_desk.customer_reply` notification registry. Headed Playwright `test:e2e:customer-portal:headed` **3/3** (magic-link, KB, reopen-on-reply, Security, settings toggles); `test:e2e:help-desk:headed` **3/3**.
- **EloSync-Docs:** User/developer/API/roadmap + [Customer Portal 1.3.0 audit](/deployment/customer-portal-1-3-0-production-readiness) / [Help Desk 1.15.0 audit](/deployment/help-desk-1-15-0-production-readiness) + this changelog.
- **Go-live:** migrate-only; deploy Backend + Frontend together. Verdict **Go**.

## Help Desk public replies vs internal notes (1.14.0) (2026-10-07)

- **EloSync-Backend:** `help_desk_notes.is_internal` (default staff internal; portal/email public). Staff `POST …/notes` accepts `is_internal` + richer body max; SLA first response only on staff public replies (or leave Open). Portal show filters public notes; multipart reply + note-attachment download; portal replies never set SLA first response. AI confirm forces internal. Catalog **help-desk 1.13.0 → 1.14.0**, **customer-portal 1.1.0 → 1.2.0** (migrate-only + CatalogSeeder). Pest: `PortalHelpDeskTest`, `HelpDeskSlaTest`, mail/AI note cases, version bump tests.
- **EloSync-Frontend:** Ticket view **Conversation** (TipTap public reply) + **Internal notes** (`MentionComposer`). Portal Support TipTap description/reply + attachments. Playwright help-desk + customer-portal workflows updated (SLA Priority combobox locator hardened for headed e2e).
- **Go-live:** [Help Desk public replies 1.14.0 production readiness](/deployment/help-desk-public-replies-1-14-0-production-readiness).
- **EloSync-Mobile:** Help Desk note composer toggles Internal vs Reply to customer; strips HTML for display.
- **EloSync-Docs:** User/API/developer/deployment/upgrade guides + roadmap + [production readiness / audit](/deployment/help-desk-public-replies-1-14-0-production-readiness) + this changelog.

## Customer Portal projects & tasks (1.1.0) (2026-10-07)

- **EloSync-Backend:** Portal read APIs for shared projects — `GET /portal/projects`, `/{id}`, `/{id}/tasks`, `/{id}/timeline`. Projects need `portal_visible` + Contact/Company scope; tasks need `visible_to_portal` (default internal). Unsharing a project clears task portal flags. Customer-safe timeline (no members/assignee/notes internals). Catalog **customer-portal 1.0.0 → 1.1.0**, **projects 1.8.0 → 1.9.0**, **tasks 1.8.0 → 1.9.0**. Pest: `PortalProjectsTest`.
- **EloSync-Frontend:** Staff toggles — Share with customer portal (project) and Visible to customer (task). Portal SPA Projects nav + list/detail (milestones, customer-visible tasks, timeline). Logout preserves `?workspace=` on shared hosts. Headed Playwright `test:e2e:customer-portal:headed` **3/3**.
- **EloSync-Docs:** Guides + API + [production readiness / audit](/deployment/customer-portal-1-1-0-production-readiness) + this changelog.

## Password reset uses Central mail (2026-10-07)

- **EloSync-Backend:** Tenant and Customer Portal forgot-password always apply the **Central** mail provider (`CentralMail::apply`) before sending, so workspaces without custom SMTP/Postmark still receive reset links. Workspace billing/CRM mail is unchanged. Pest: `TenantPasswordResetUsesCentralMailTest`.
- **EloSync-Docs:** Changelog + authentication / production-readiness notes.

## Password reset mail sends immediately (2026-10-06)

- **EloSync-Backend:** Tenant, Central, and Customer Portal password-reset notifications no longer implement `ShouldQueue`. Forgot-password creates the token and sends mail in the same request so delivery does not wait on Horizon / the `emails` worker. Other product mail stays on the `emails` queue. Pest: `AuthPasswordResetNotificationSyncTest`.
- **EloSync-Docs:** Changelog + production-readiness note for the email-only tenant reset ship.

## Email-only tenant password reset (2026-10-06)

- **EloSync-Backend:** `InitializeTenancy` resolves workspace from email for `POST /auth/forgot-password` and `POST /auth/reset-password` (same globally unique tenant emails as login). Unknown emails return the generic reset-link success instead of `workspace_required`. Pest: `TenantAuthTest`, `PasswordResetParityTest`.
- **EloSync-Frontend:** Shared-host `/forgot-password` and `/reset-password/{token}` no longer require a workspace name. Reset form keeps the token in sync with the HashRouter URL. Headed Playwright workflow: validation, unknown/known email, reset, sign-in (one session).
- **EloSync-Mobile:** Forgot-password workspace is optional; email alone submits the reset request.
- **EloSync-Docs:** User/developer authentication + mobile-app notes + [production readiness](/deployment/email-only-tenant-password-reset-production-readiness) + this changelog.

## Customer Portal MVP 1.0.0 (2026-10-06)

- **EloSync-Backend:** Free Operations Marketplace module `customer-portal` **1.0.0** (hard dep `contacts`). `PortalUser` + Sanctum `portal-api` guard; staff invite/resend/disable/enable; portal auth accept-invite / login / forgot-reset; scoped invoices/payments/quotations/contracts (PDF + acceptance-link) and Help Desk submit/track. Help Desk notes gain nullable `portal_user_id` — catalog **help-desk 1.12.0 → 1.13.0**. Shared-host `POST /api/central/v1/public/portal-workspaces` returns only workspaces that already invited that email (rate-limited; not a tenant directory). Pest: `PortalAuthTest`, `PortalDocumentsTest`, `PortalHelpDeskTest`, `PortalWorkspaceLookupTest`.
- **EloSync-Frontend:** Staff Operations → Customer Portal + Contact invite actions. Isolated portal SPA (`/#/portal/*`, own auth store/layout). Persists portal workspace domain (`dc_saas_portal_workspace`) so shared-host tenancy survives navigation. Shared-host portal login/forgot: email first, then searchable company picker. Playwright `test:e2e:customer-portal` (smoke + full human workflow) **3/3**. Sidebar Operations unit test updated so production publish is not blocked by the new nav item.
- **EloSync-Docs:** User/developer/API/deployment + [production readiness / audit](/deployment/customer-portal-1-0-0-production-readiness) + roadmap (Customer Portal shipped; Vendor Portal remains parked) + this changelog.
- **EloSync-Website:** Roadmap copy updated — Customer Portal MVP shipped.

## Calendar two-way inbound sync (1.6.0) (2026-10-05)

- **EloSync-Backend:** Inbound pull via `listEvents` on Google/Microsoft providers (fake sample in tests). `CalendarSyncService::pullForUser` creates/updates `source=external` events; skips EloSync-owned mappings. `POST /calendar/integrations/sync`, hourly `calendar:pull-provider-events`, pull after OAuth connect. Restores missing calendar integrations tenant routes. Catalog **calendar 1.5.0 → 1.6.0**. Pest: `CalendarInboundPullTest`.
- **EloSync-Frontend:** Calendar → Sync **Sync now** + two-way copy; External event badge/help. Playwright integrations/overlay sync asserts.
- **EloSync-Docs:** Guides + roadmap + [production readiness](/deployment/calendar-two-way-inbound-1-6-0-production-readiness) + this changelog.

## Automation document auto-send (1.6.0) (2026-10-05)

- **EloSync-Backend:** Optional `auto_send` on `generate_quotation` / `generate_invoice` — after create, call `send()` then email PDF to bill-to via existing email services; run fails when no recipient email (document may already be Sent/Unpaid). Catalog **automation 1.5.0 → 1.6.0**. Pest: `AutomationDocumentAndWhatsAppActionsTest` auto-send cases.
- **EloSync-Frontend:** Builder checkboxes for auto-send on Generate Quotation / Invoice; config persisted as boolean. Playwright automation suite covers the opt-in.
- **EloSync-Docs:** Automation guides + roadmap + [production readiness](/deployment/automation-document-auto-send-1-6-0-production-readiness) + this changelog.

## Calendar overlay provider push (1.5.0) (2026-10-05)

- **EloSync-Backend:** `CalendarEventSourceEnum::shouldPushToProvider()` gates `PushCalendarEventToProviderJob` for **manual + meeting + task + lead** (create/update/cancel/delete). Project / Contact / Company overlays stay deferred. Same soft-fail `CalendarSyncService::pushEvent` path as **1.4.0**. Catalog **calendar 1.4.0 → 1.5.0** (migrate-only + CatalogSeeder). Pest: `CalendarEventProviderPushTest` — overlay push + deferred sources + task API lifecycle.
- **EloSync-Frontend:** Calendar → Sync dialog copy documents Meeting/Task/Lead overlay push. Playwright `calendar-overlay-sync.spec.ts` (one session: panel copy, create validation, manual event, Task/Lead/Meeting overlays) + `calendar-integrations.spec.ts` copy assert.
- **EloSync-Docs:** User/developer/deployment/roadmap/upgrade + [production readiness](/deployment/calendar-overlay-provider-push-1-5-0-production-readiness) + this changelog.

## Projects real-time board sync (1.8.0) (2026-10-05)

- **EloSync-Backend:** Private Reverb channel `tenant.{tenantId}.projects.board` (`ProjectBoardChannel` auth: same tenant + `projects.view`, mirrors Help Desk 1.12.0 / Tasks 1.8.0) registered in `routes/channels.php`. `ProjectEventSubscriber` fires `ShouldBroadcastNow` events `ProjectCreated` / `ProjectUpdated` / `ProjectStatusChanged` (with `previous_status`) / `ProjectAssigned` (with `assigned_to`) / `ProjectDeleted` off the existing domain events, wrapped in `SafeRealtimeBroadcast`. Shared `ProjectBoardBroadcastPayload`. Catalog **projects 1.7.0 → 1.8.0** (migrate-only + CatalogSeeder). Pest: `ProjectRealtimeBoardTest`.
- **EloSync-Frontend:** `useProjectsBoardRealtime` hook — joins the tenant board channel via `window.Echo` while Kanban is mounted (not Gantt/Heatmap), debounce-invalidates `projects/board` + `projects/stats`.
- **EloSync-Docs:** Projects user/developer guides + roadmap + changelog + [production readiness](/deployment/projects-realtime-board-sync-1-8-0-production-readiness).

## Help Desk real-time board sync (1.12.0) (2026-10-05)

- **EloSync-Backend:** Private Reverb channel `tenant.{tenantId}.help-desk.board` (`HelpDeskBoardChannel` auth: same tenant + `help-desk.view`, mirrors Tasks 1.8.0) registered in `routes/channels.php`. `HelpDeskEventSubscriber` fires `ShouldBroadcastNow` events `HelpDeskTicketCreated` / `HelpDeskTicketUpdated` / `HelpDeskTicketStatusChanged` (with `previous_status`, from the existing status domain event) / `HelpDeskTicketAssigned` (with `assigned_to`) / `HelpDeskTicketDeleted` off the existing domain events, wrapped in `SafeRealtimeBroadcast` so a Reverb outage never breaks ticket writes. Shared `HelpDeskBoardBroadcastPayload` keeps the `action` / `ticket_id` / `uuid` / `actor_id` / `status` shape consistent. Catalog **help-desk 1.11.0 → 1.12.0** (migrate-only + CatalogSeeder). Pest: `HelpDeskRealtimeBoardTest` — channel auth, SPA payload contract, create/update/status/close/assign/unassign/delete, no spurious status_changed on subject edit, broadcast-failure resilience.
- **EloSync-Frontend:** `useHelpDeskBoardRealtime` hook — joins the tenant board channel via the shared `window.Echo` instance while the Kanban view is mounted, listens for `.HelpDeskTicketCreated` / `.HelpDeskTicketUpdated` / `.HelpDeskTicketStatusChanged` / `.HelpDeskTicketAssigned` / `.HelpDeskTicketDeleted`, and debounces (~200ms) invalidation of `help-desk/board` + `help-desk/stats`. Wired into `HelpDeskPage` only when `viewMode === 'board'`.
- **EloSync-Docs:** Help Desk user/developer guides + roadmap + changelog + [production readiness](/deployment/help-desk-realtime-board-sync-1-12-0-production-readiness).

## Lead inactivity manager digest (1.9.0) (2026-10-05)

- **EloSync-Backend:** Daily `leads:notify-inactive` sends one assignee digest (`lead.inactive.digest`) and one manager/owner digest (`lead.inactive_escalation.digest`) instead of one alert per idle lead. Manager email is a branded table (clickable name, phone, email). Leads stay assigned. New Settings → Leads keys: `leads.inactivity_active_only`, `leads.inactivity_skip_pending_follow_up`, `leads.inactivity_manager_email`, `leads.inactivity_assignee_notify`, `leads.inactivity_reminder_working_days`. Catalog **leads 1.8.0 → 1.9.0**. Pest: `LeadInactiveNotificationTest`.
- **EloSync-Frontend:** Settings → Leads controls for Active-only, skip scheduled follow-up, manager table email, assignee in-app digest, and reminder cadence. Notification registry for the digest types. Playwright `tenant-settings.leads-inactivity.spec.ts` (one session).
- **EloSync-Docs:** Tenant settings + Leads developer guide + [production readiness](/deployment/leads-inactivity-digest-1-9-0-production-readiness) + this changelog.

## Tasks real-time board sync (1.8.0) (2026-10-04)

- **EloSync-Backend:** Private Reverb channel `tenant.{tenantId}.tasks.board` (`TaskBoardChannel` auth: same tenant + `tasks.view`, mirrors Leads 1.8.0 / Opportunities 1.3.0) registered in `routes/channels.php`. `TaskEventSubscriber` fires `ShouldBroadcastNow` events `TaskCreated` / `TaskUpdated` / `TaskStatusChanged` (with `previous_status`, from `TaskUpdated` when status changes) / `TaskAssigned` (with `assigned_to`) / `TaskDeleted` off the existing domain events, wrapped in `SafeRealtimeBroadcast` so a Reverb outage never breaks task writes. Shared `TaskBoardBroadcastPayload` keeps the `action` / `task_id` / `uuid` / `actor_id` / `status` shape consistent. Catalog **tasks 1.7.0 → 1.8.0** (migrate-only + CatalogSeeder). Pest: `TaskRealtimeBoardTest` — channel auth, SPA payload contract, create/update/status/complete/assign/unassign/delete, no spurious status_changed on title edit, broadcast-failure resilience.
- **EloSync-Frontend:** `useTasksBoardRealtime` hook — joins the tenant board channel via the shared `window.Echo` instance while the Kanban view is mounted, listens for `.TaskCreated` / `.TaskUpdated` / `.TaskStatusChanged` / `.TaskAssigned` / `.TaskDeleted`, and debounces (~200ms) invalidation of `tasks/board` + `tasks/stats`. Wired into `TasksPage` only when `viewMode === 'board'`.
- **EloSync-Docs:** Tasks user/developer guides + roadmap + changelog + [production readiness](/deployment/tasks-realtime-board-sync-1-8-0-production-readiness); closes the "Real-time board sync (Reverb / Echo)" deferred item on the Tasks overview.

## Opportunities real-time board sync (1.3.0) (2026-10-04)

- **EloSync-Backend:** Private Reverb channel `tenant.{tenantId}.opportunities.board` (`OpportunityBoardChannel` auth: same tenant + `opportunities.view`, mirrors Leads 1.8.0) registered in `routes/channels.php`. `OpportunityEventSubscriber` fires `ShouldBroadcastNow` events `OpportunityCreated` / `OpportunityUpdated` / `OpportunityStageChanged` (with `previous_stage_id`) / `OpportunityAssigned` (with `assigned_to`) / `OpportunityDeleted` off the existing domain events, wrapped in `SafeRealtimeBroadcast` so a Reverb outage never breaks opportunity writes. Shared `OpportunityBoardBroadcastPayload` keeps the `action` / `opportunity_id` / `uuid` / `actor_id` / `stage_id` shape consistent. Catalog **opportunities 1.2.0 → 1.3.0** (migrate-only + CatalogSeeder). Pest: `OpportunityRealtimeBoardTest` — channel auth + dispatch assertions on create/update/stage/assign/delete + broadcast-failure resilience.
- **EloSync-Frontend:** `useOpportunitiesBoardRealtime` hook — joins the tenant board channel via the shared `window.Echo` instance while the Kanban view is mounted, listens for `.OpportunityCreated` / `.OpportunityUpdated` / `.OpportunityStageChanged` / `.OpportunityAssigned` / `.OpportunityDeleted`, and debounces (~200ms) invalidation of `opportunities/board` + `opportunities/stats`. Wired into `OpportunitiesPage` only when `viewMode === 'board'`.
- **EloSync-Docs:** Opportunities user/developer guides + roadmap + changelog + [production readiness](/deployment/opportunities-realtime-board-sync-1-3-0-production-readiness); closes the "Real-time board sync (Reverb / Echo)" deferred item on the Opportunities overview.

## Sidebar active module highlight + scroll (2026-10-03)

- **EloSync-Frontend:** Navigating to a module (sidebar, command palette, deep link) always opens that module’s sidebar group, highlights the current `NavLink`, and scrolls it into the sidebar viewport. Stored collapse still applies to inactive groups. Unit tests for group-open + scroll helper; Playwright tenant dashboard covers Tasks highlight after a jump from Dashboard.
- **EloSync-Docs:** Tenant application user guide + shared layout / module-development notes + this changelog.

## Live Chat 1.6.0 department-routed notifications (2026-10-03)

- **EloSync-Backend:** Catalog **1.5.2 → 1.6.0**. First visitor message wakes Live Chat **department** agents (`database` + `broadcast` + FCM), not everyone with `live-chat.view`. Later messages go to the assignee (in-app only). First agent reply auto-assigns. Widget `idle_minutes` (default 5, 0 = off) plus `live-chat:scan-idle` alert other department agents. Public `agent_name` on visitor messages; embed cache-bust **1.6.0**.
- **EloSync-Frontend:** Settings → Live Chat idle minutes + copy that only department agents get first-chat push. Notification registry `live-chat.assigned` / `live-chat.idle`. Playwright idle-minutes control.
- **EloSync-Docs:** User/developer/API/deployment + changelog **1.6.0**.

## Document-field TipTap (2026-10-03)

- **EloSync-Frontend:** Shared TipTap `RichTextEditor` on document bodies only: announcements `body` (required), Help Desk ticket `description`, task/project `description`, activity `body`. Display uses `RichTextHtml` (DOMPurify). List/dashboard/peek snippets strip tags (`htmlToPlainText`). Notes, chat, addresses, and other textareas stay plain. Playwright `fillRichText` helper.
- **EloSync-Backend:** HTML stored as submitted (Knowledge Base pattern, not billing sanitizer). Pest store cases. Catalog MINOR: **announcements 1.1.0 → 1.2.0**, **help-desk 1.10.0 → 1.11.0**, **tasks 1.6.0 → 1.7.0**, **projects 1.6.0 → 1.7.0**, **activities 1.1.0 → 1.2.0** (migrate-only + CatalogSeeder).
- **EloSync-Mobile:** Strip HTML for announcement/task/project/help-desk/activity view and edit (`lib/html.ts`). Create/edit remain `FormTextarea`.
- **EloSync-Docs:** User/API/developer guides + [document-field TipTap production readiness](/deployment/document-tiptap-fields-production-readiness) + this changelog.

## Pulse uncached slow-path follow-up (2026-10-03)

- **EloSync-Backend:** Speed the remaining Pulse slow *requests* (no slow queries) without raising TTLs: lean `GET /leads/stats`, dashboard widget miss (GROUP BY pipeline, memoized stages, `hasModule` via 1h entitlements cache), public settings miss (request-scoped settings hydrate + cached central bootstrap), attendance `/today` single employee load. Invoice PDF left as Dompdf; `SyncEmailAccountJob` unchanged (`tries=1`). Pest: stats query-log, attendance today employee query, public bootstrap invalidation.
- **EloSync-Docs:** [Pulse uncached slow-path follow-up production readiness](/deployment/pulse-uncached-slow-paths-production-readiness) + this changelog.

## Pulse slow-path hardening (2026-10-03)

- **EloSync-Backend:** Remediations for Pulse slow requests/queries/jobs — attendance GET list/stats/today via `AttendanceRecordReadService` (date-range predicates, grouped stats, indexes) while preserving department-manager `visibleEmployeeIds` scope from attendance **1.6.0**; tenant + central email-log lists omit body longtext (`list_has_body`) with list/prune indexes; IMAP sync unique job (`tries=1`, error backoff, ≤25 msgs/folder, single-connection body fetch); `SafeRealtimeBroadcast` for Leads/Live Chat; public bootstrap cache keyed by tenant epoch + central fingerprint; short-TTL unread-count + dashboard widget caches; mail transport fail-fast (SMTP 5xx / Dsn TypeError). Pest coverage + stable test `APP_KEY`.
- **EloSync-Docs:** [Pulse slow-path production readiness](/deployment/pulse-slow-paths-production-readiness) + this changelog.

## OSS readiness: LICENSE + SECURITY.md (2026-10-02)

- **All repos** (Backend, Frontend, Website, Mobile, Docs): added MIT `LICENSE` (copyright Diligent Creators; Mobile replaces the previous Expo template license) and root `SECURITY.md` with private reporting via GitHub Security Advisories and `security@elosync.com`.
- **Frontend / Website / Mobile / Docs:** set `"license": "MIT"` in `package.json` (Backend already declared MIT in `composer.json`).

## Ask EloSync Vendor triage tools (ai 1.21.0) (2026-10-08)

- **EloSync-Backend:** Ask EloSync Vendor triage: `get_vendor` plus confirmed writes `assign_vendor` / `add_vendor_note` (`EligibleVendorAssignee`; status exposed on get; no Active/Inactive write tool in this MINOR). Catalog **ai 1.20.0 → 1.21.0** (migrate-only + CatalogSeeder). Pest: write confirmation + registry authz + catalog version bump.
- **EloSync-Frontend:** Playwright AI suite Vendor triage propose→confirm note/assign.
- **EloSync-Docs:** User guide, AI tools, deployment/CHANGELOG/roadmap for **1.21.0**, [production readiness](/deployment/ai-vendor-triage-production-readiness).

## Ask EloSync product guidance (ai 1.20.0) (2026-10-03)

- **EloSync-Backend:** Always-on `search_product_help` tool over a curated Settings → Action recipe catalog (`app/AI/ProductHelp/`). System prompt + scope guard allow EloSync how-tos while still refusing off-topic/external-tool requests. Catalog always-on fallback includes the new tool. Catalog **ai 1.19.0 → 1.20.0** (migrate-only). Pest: product-help search/filter, scope-guard how-tos, catalog version bump.
- **EloSync-Frontend:** Help starters (“Set timezone”, “Create a lead”), citation support for `/settings`, `/roles`, `/marketplace`, and module list/new paths; Playwright starter chip for product-help timezone.
- **EloSync-Docs:** User guide, AI tools + architecture notes, deployment/CHANGELOG/roadmap for **1.20.0**, [production readiness](/deployment/ai-product-guidance-production-readiness).

## Attendance department-scoped digests and list (1.6.0) (2026-10-03)

- **EloSync-Backend:** Attendance digests, list, KPIs, and mark/edit/delete for others are scoped: **Owners / Admins** remain company-wide; **department managers** (`departments.manager_id`) only see/receive employees in their managed departments (`department_employee` ∪ linked `department_user` employees, plus own linked employee). Spatie `manager` without a department assignment is self-scoped and does not receive digests. Catalog **attendance 1.5.0 → 1.6.0**. Pest: department-scope cases in `AttendanceDailyReportDigestTest`, `AttendanceTest`, people analytics.
- **EloSync-Frontend:** Settings → Attendance digest help text clarifies Owner/Admin vs department-manager recipients.
- **EloSync-Docs:** User/developer/API/deployment attendance guides + [production readiness](/deployment/attendance-department-scoped-1-6-0-production-readiness) + this changelog.

## Mobile EAS Update (OTA) (2026-10-02)

- **EloSync-Mobile:** Enabled Expo EAS Update so JavaScript/asset changes ship without a new App Store / Play Store review. Added `expo-updates`, `runtimeVersion` (`appVersion` policy), update URL, and `preview`/`production` channels on EAS Build profiles. Cold-start update check in `app/_layout.tsx` (`lib/expo-updates.ts`, 5s timeout). Scripts: `npm run update:preview` / `update:production`. Native binary still required for plugin/SDK/permission changes; first OTA-capable build must include `expo-updates`.
- **EloSync-Docs:** Developer mobile guide + user guide “App updates” note + this changelog — OTA vs store-rebuild matrix.

## Payroll calendar-month working days (1.5.0) (2026-10-02)

- **EloSync-Backend:** Tenant setting `payroll_working_days_basis` (`work_week` default | `calendar_month`); `PayPeriodCalculator` pro-rata gross + late-only adjustments; `pay_run_lines.daily_rate` / `days_counted`; CSV register export `GET pay-runs/{id}/export`; full-month period validation when calendar basis is on; historic line backfill. Catalog **payroll 1.4.1 → 1.5.0**.
- **EloSync-Frontend:** Settings → Attendance working-day basis radios; pay-run Days counted / Daily rate columns + Export CSV; playslip breakdown fields.
- **EloSync-Docs:** Payroll user/developer guides + this changelog.

## Mobile polish: CRM links, stats, trash, PDF, 2FA (2026-10-01)

- **EloSync-Mobile:** Email message screen gains CRM linking (`EmailCrmLinks`, mirrors the web component) to link/unlink a Lead, Contact, Company, or Opportunity via `POST`/`DELETE /email/messages/{uuid}/link`, gated by module + view/update permissions per record type; record selection uses the existing `CycleField` chip picker. New `ModuleStatsStrip` KPI cards on the Leads, Contacts, Companies, and Payments list screens (`GET .../stats`). Leads gains a **Trash** screen (restore / permanently delete soft-deleted leads via `POST /leads/{id}/restore` and `DELETE /leads/{id}/force`), reachable from a new trash icon on the list header, gated by new `leads.restore` / `leads.force.delete` permissions. Payments and Invoices view screens gain a **Download (PDF)** action that fetches the authenticated PDF and shares it via `expo-sharing` (generalized `lib/document-download.ts` helper, previously hardcoded to the Documents module). Two-factor authentication: login now handles the `{ two_factor_required, challenge_token }` response with a code-entry screen (`POST /two-factor/challenge`), and a new Profile → **Two-factor authentication** settings screen drives enable/confirm/disable/regenerate-recovery-codes; the enrollment step shows the raw TOTP secret for manual entry instead of rendering a QR code (no new native dependency). **Deferred:** passkey login, shipped on web, is not yet supported on mobile.
- **EloSync-Docs:** Mobile app developer guide updated for CRM links, list KPI strips, Leads trash/restore, Payments/Invoices PDF download, and the 2FA challenge + settings flow; changelog entry (this one) notes the passkey gap.

## Payments partial refunds + gateway record (1.5.0) (2026-10-01)

- **EloSync-Backend:** Partial/full refunds on posted customer payments (`POST …/payments/{id}/refund`, `payments.refund`); `customer_payment_refunds` ledger, `amount_refunded` + `partially_refunded`/`refunded` statuses, optional allocation reversals + reversing journal when Accounting is entitled; nullable gateway provider/transaction metadata on payments. Catalog **payments 1.4.0 → 1.5.0**. Pest: `CustomerPaymentRefundTest`.
- **EloSync-Frontend:** Payment view **Record refund** dialog (auto allocation reversals when Accounting is installed) + refunds list on the payment page.
- **EloSync-Docs:** Payments deployment notes + [production readiness](/deployment/payments-partial-refunds-gateway-record-1-5-0-production-readiness).

## Automation WhatsApp interactive + document draft actions (2026-10-01)

- **EloSync-Backend:** Automation action `send_whatsapp_interactive` (module `whatsapp-cloud`) wraps `WhatsAppConversationService::queueInteractive` — reply buttons or a list, same conversation/lead resolution as `send_whatsapp_template`; requires the conversation's 24-hour customer service window to be open. Actions `generate_quotation` (module `quotations`, **requires `opportunity_id`** from config or an `opportunity.*` trigger, soft-links company/contact + notes the opportunity) and `generate_invoice` (module `invoices`, no FK required, soft-links quotation/company/contact from the trigger + notes it) via `QuotationService`/`CustomerInvoiceService::create` — generated documents always stay **draft**, never sent. Starter templates `opportunity_stage_generate_quotation` and `whatsapp_inbound_quick_replies`. Catalog **automation 1.4.0 → 1.5.0** (no `whatsapp-cloud` bump; interactive *send* already shipped in **1.4.0**). Pest: registry/template unit coverage + `AutomationDocumentAndWhatsAppActionsTest` (draft quotation soft-link/note, missing-opportunity failure, draft invoice soft-link/note, WhatsApp interactive queue).
- **EloSync-Frontend:** Automation builder config for `send_whatsapp_interactive` (type/body/buttons/list rows/footer), `generate_quotation` (opportunity picker/title/notes/assignee), and `generate_invoice` (title/notes/assignee).
- **EloSync-Docs:** Automation user/developer/deployment guides + roadmap + changelog + [production readiness](/deployment/automation-whatsapp-interactive-document-actions-1-5-0-production-readiness); closes the "Automation interactive send" and "generate quote/invoice" deferred items (order generation remains deferred).

## Calendar Google/Outlook sync (1.4.0) (2026-09-30)

- **EloSync-Backend:** Catalog **calendar 1.3.0 → 1.4.0**. Per-user Google/Microsoft OAuth (`calendar_provider_connections`, platform env in `config/calendar-sync.php`); tenant API `GET /calendar/integrations`, `GET …/{google|microsoft}/authorize`, `DELETE …/{provider}` (`calendar.manage_integrations`, admin role default). One-way push for **manual** events via `PushCalendarEventToProviderJob` on queue **`calendar-sync`** (`CalendarEventSubscriber` → `CalendarSyncService` + `GoogleCalendarProvider` / `MicrosoftCalendarProvider`). Nullable `external_provider` / `external_event_id` on `calendar_events`. Provider push soft-fails without blocking writes. Migrate-only bump + permission migration + CatalogSeeder. Pest: `CalendarIntegrationTest`, `CalendarEventProviderPushTest`.
- **EloSync-Frontend:** **Calendar → Sync** dialog (`CalendarIntegrationsPanel`) — Google Calendar + Microsoft Outlook connect/disconnect; disabled Connect when platform OAuth not configured. Playwright: `calendar-integrations.spec.ts` (panel smoke).
- **EloSync-Docs:** User/developer/API/deployment/roadmap + [production readiness](/deployment/calendar-google-outlook-sync-1-4-0-production-readiness) (**Go**; live OAuth smoke post-deploy). Named team calendars and two-way sync stay **deferred** on [roadmap](/getting-started/product-roadmap).

## Leads real-time board sync (1.8.0) (2026-09-30)

- **EloSync-Backend:** Private Reverb channel `tenant.{tenantId}.leads.board` (`LeadBoardChannel` auth: same tenant + `leads.view`, mirrors `LiveChatInboxChannel`) registered in `routes/channels.php`. `LeadEventSubscriber` fires `ShouldBroadcastNow` events `LeadCreated` / `LeadUpdated` / `LeadStageChanged` (with `previous_stage_id`) / `LeadAssigned` (with `assigned_to`) / `LeadDeleted` off the existing domain events, wrapped in a `safeBroadcast` guard so a Reverb outage never breaks lead writes. Shared `LeadBoardBroadcastPayload` helper keeps the `action` / `lead_id` / `uuid` / `actor_id` / `stage_id` shape consistent (mirrors `LiveChatBroadcastPayload`); domain events stay separate from the new `App\Events\Lead\*Broadcast` classes. Catalog **leads 1.7.0 → 1.8.0** (migrate-only + CatalogSeeder). Pest: `LeadRealtimeBoardTest` — channel auth + dispatch assertions on create/update/stage/assign/delete + broadcast-failure resilience.
- **EloSync-Frontend:** `useLeadsBoardRealtime` hook — joins the tenant board channel via the shared `window.Echo` instance while the Kanban view is mounted, listens for `.LeadCreated` / `.LeadUpdated` / `.LeadStageChanged` / `.LeadAssigned` / `.LeadDeleted`, and debounces (~200ms) invalidation of `leads/board` + `leads/stats` so bursts of events collapse into one refetch. Mirrors the Live Chat inbox invalidate pattern (not Team Chat message patching). Wired into `LeadsPage` only when `viewMode === 'board'`.
- **EloSync-Docs:** Leads user/developer guides + roadmap + changelog + [production readiness](/deployment/leads-realtime-board-sync-1-8-0-production-readiness); closes the "Leads: real-time board sync" deferred item.

## Contact/Company follow-ups + import/export (2026-09-30)

- **EloSync-Backend:** Follow-ups CRUD + complete (`pending`/`completed`) on Contacts and Companies (`contact_follow_ups` / `company_follow_ups`, shared `FollowUpStatusEnum`); denormalized `next_follow_up_at` on each record; Calendar projection when Calendar is entitled (source **Contact** / **Company**); daily due/overdue reminders via `crm:send-due-notifications` (`notifyContactFollowUps()` / `notifyCompanyFollowUps()`). CSV/XLSX import wizard (upload → map → options → preview → run) with unique email/phone duplicate detection and Skip/Update/Keep modes — **no equal-distribute `assignment_mode`** (Assigned To column only, unlike Leads). CSV/XLSX export of the current filtered set. New permissions `contacts.export` / `contacts.import` / `companies.export` / `companies.import` granted to admin + manager roles. Catalog **contacts 1.6.0 → 1.7.0**, **companies 1.3.0 → 1.4.0** (migrate-only + CatalogSeeder). Pest: `ContactFollowUpTest`, `ContactImportTest`, `ContactExportTest`, `CompanyFollowUpTest`, `CompanyImportTest`, `CompanyExportTest`.
- **EloSync-Frontend:** Follow-ups `RecordSection` on Contact/Company view pages and list-sheet peek overview (next follow-up); Import/Export toolbar on Contact/Company list pages with a 5-step import wizard and import history dialog. Playwright: `contacts.follow-ups.spec.ts`, `contacts.import.spec.ts`, `companies.follow-ups.spec.ts`, `companies.import.spec.ts`.
- **EloSync-Docs:** Contacts/Companies user/developer/API guides + roadmap + changelog + [production readiness](/deployment/contacts-companies-follow-ups-import-export-production-readiness); closes the follow-ups/import-export residual noted in [workspace record cohesion readiness](/deployment/workspace-record-cohesion-production-readiness).

## Attendance daily digests (1.5.0) (2026-09-30)

- **EloSync-Backend:** Settings → Attendance adds `attendance_late_report_enabled` / `attendance_late_report_time` (default off / `09:30`) and `attendance_daily_report_enabled` / `attendance_daily_report_time` (default off / `08:00`). Scheduled `attendance:send-daily-reports` emails owners/admins/managers: late-today (checked-in late + not arrived past grace) and yesterday’s summary (late + missing check-out). Idempotent via `daily_summary_deliveries`. Catalog **attendance 1.4.0 → 1.5.0**.
- **EloSync-Frontend:** Attendance settings toggles + send-time inputs (workspace timezone).
- **EloSync-Docs:** Attendance / tenant-settings / notifications API + changelog.

## Workspace record cohesion (2026-09-29)

- **EloSync-Backend:** Documents list filter `linkable_type` + `linkable_id` plus party `contact_id`/`company_id` (AND). Email message `links` via `EmailMessageLinkResource`. Catalog bumps: **contacts 1.5.0 → 1.6.0**, **companies 1.2.0 → 1.3.0**, **documents 1.5.0 → 1.6.0**, **email 1.3.0 → 1.4.0**. Pest: linkable / dual-party / invalid type; email link/unlink; CatalogSeeder companion.
- **EloSync-Frontend:** Contact/Company related hubs; Email CRM link/unlink UI; party chips; Playwright related-hub + email CRM links.
- **EloSync-Mobile:** Contact/Company `PartyRelatedHub` (opportunities, help desk, projects, documents).
- **EloSync-Docs:** Guides + [production readiness](/deployment/workspace-record-cohesion-production-readiness) (**Go**; I1/I2/I3 closed).

## Automation create_project + AI Company triage (2026-09-29)

- **EloSync-Backend:** Automation action `create_project` (module `projects`) — soft-links opportunity/company/contact from the trigger, notes the related record, optional `starts_in_days` / `ends_in_days`. Starter template `opportunity_stage_create_project`. Catalog **automation 1.3.0 → 1.4.0**. Ask EloSync Company triage: `get_company` plus confirmed writes `assign_company` / `add_company_note` (`EligibleCompanyAssignee`; no lifecycle status on companies). Catalog **ai 1.18.0 → 1.19.0**. Opportunity automation payloads include `company_id` / `contact_id`. Pest: related-context create project, registry/templates, write confirm + authz. Readiness remediations: missing-opportunity soft-link null + CatalogSeeder companion expectations.
- **EloSync-Frontend:** Automation builder config for Create Project; Playwright AI suite Company triage propose→confirm note/assign.
- **EloSync-Docs:** Automation / Projects / AI tools / API / roadmap / changelog + [depth rollup](/deployment/automation-create-project-ai-company-2026-09-29-production-readiness) (**Go**) · [Automation create_project 1.4.0](/deployment/automation-create-project-1-4-0-production-readiness) · [AI Company triage](/deployment/ai-company-triage-production-readiness).

## Projects workload heatmap (1.6.0) (2026-09-29)

- **EloSync-Backend:** `GET /projects/heatmap` — assignee × week cells (open project schedule overlap + soft project Tasks due that week when entitled). Pressure score/band; same filters/visibility as list. Catalog **projects 1.5.0 → 1.6.0** (migrate-only + CatalogSeeder). Pest: `ProjectHeatmapTest` (4) + catalog bump.
- **EloSync-Frontend:** Projects view toggle **Heatmap**; weekly heat cells + open/overdue/pressure columns. Playwright heatmap coverage in projects workflow.
- **EloSync-Docs:** User / developer / API / deployment / roadmap / changelog + [Projects Heatmap 1.6.0 production readiness](/deployment/projects-heatmap-1-6-0-production-readiness).

## Projects portfolio Gantt (1.5.0) (2026-09-29)

- **EloSync-Backend:** `GET /projects/gantt` — portfolio rows (project dates, milestones, soft Tasks when entitled + Task policy). Same filters/visibility as list. Lean eager loads; `depends_on_task_ids` filtered to visible tasks. Catalog **projects 1.4.0 → 1.5.0** (migrate-only + CatalogSeeder). Pest: `ProjectGanttTest` (4) + catalog bump.
- **EloSync-Frontend:** Projects view toggle **Gantt**; day-scale timeline with expand for milestones/tasks; drag bars to shift dates when `projects.update` (preserves null `ends_on`; no post-drag open). Playwright Gantt bar coverage in projects workflow.
- **EloSync-Docs:** User/developer/API/deployment/upgrade/roadmap/changelog + [production readiness](/deployment/projects-gantt-1-5-0-production-readiness) (**Go**; M1/M2/L1/L2 closed).

## Depth program WA + Calendar + AI Contact (2026-09-28)

- **EloSync-Docs:** Rollup production readiness for WhatsApp interactive **1.4.0**, Calendar shares **1.3.0**, and AI Contact triage **1.18.0** — [depth-wa-cal-ai-2026-09-28-production-readiness](/deployment/depth-wa-cal-ai-2026-09-28-production-readiness). Re-verified local Pest + Playwright (**Go** engineering; merge/deploy + live WABA smoke remaining).

## AI Contact triage tools (ai 1.18.0) (2026-09-28)

- **EloSync-Backend:** Ask EloSync adds `get_contact` plus confirmed writes `update_contact_status`, `assign_contact`, and `add_contact_note`. Lifecycle via `ContactService::update`; assign uses `EligibleContactAssignee`. Catalog **ai 1.17.0 → 1.18.0** (migrate-only + CatalogSeeder). Pest: write confirmation + registry authz.
- **EloSync-Frontend:** Playwright AI suite covers contact propose→confirm status/assign/note.
- **EloSync-Docs:** AI tools / deployment / roadmap / changelog + [production readiness](/deployment/ai-contact-triage-production-readiness) (**Go**).

## Calendar event shares (1.3.0) (2026-09-28)

- **EloSync-Backend:** Catalog **calendar 1.2.0 → 1.3.0**. `calendar_event_shares` (viewer/editor); visibility + policy; nested share CRUD. Pest: `CalendarEventShareTest`. Migrate-only bump + CatalogSeeder.
- **EloSync-Frontend:** Share manager on manual event detail; Playwright share viewer flow in `calendar.workflow.spec.ts`.
- **EloSync-Docs:** User/developer/API/deployment/roadmap/changelog + [production readiness](/deployment/calendar-event-shares-1-3-0-production-readiness) (**Go**).

## WhatsApp Cloud interactive (1.4.0) (2026-09-28)

- **EloSync-Backend:** Catalog **whatsapp-cloud 1.3.0 → 1.4.0**. `interactive_payload` on messages; Graph `sendInteractive`; webhook parses `button_reply` / `list_reply`; `POST …/conversations/{id}/interactive` (24h window). Pest: `WhatsAppInteractiveTest`. Migrate-only bump + CatalogSeeder.
- **EloSync-Frontend:** Inbox interactive composer (reply buttons / list) + thread render; Playwright coverage in WhatsApp Cloud suite.
- **EloSync-Docs:** User/developer/API/deployment/roadmap/changelog + [production readiness](/deployment/whatsapp-cloud-interactive-1-4-0-production-readiness) (**Go**; live WABA smoke deferred).

## Mobile iOS Business OS UI pass (2026-09-21)

- **EloSync-Mobile:** Shared shell restyled to the approved wireframes — gray canvas, white inset groups, brand purple `#7C3AED`, large titles with circular create, `FilterChips` on Leads/Tasks, borderless RecordCards / More groups, Dashboard greeting + focus + quick-action grid + Create sheet, login fields on the same tokens.
- **EloSync-Docs:** Mobile developer guide Shell UX note + changelog.

## Mobile dashboard shell and Live Chat (2026-09-20)

- **EloSync-Mobile:** Dashboard adds a self check-in card, Today's focus, and a create sheet for Lead, Task, Meeting, and Invoice. List rows and More use grouped rows. Live Chat inbox, thread (reply, note, canned replies, assign, close/reopen), and live visitors are available from More. Notification taps open the conversation by uuid. Widget settings stay on the web app. Cloud test builds use the `preview` profile so the installed app opens the tenant sign-in screen against `https://api.elosync.com`, not the Expo dev-client launcher.
- **EloSync-Docs:** Mobile user guide.

## Calendar invitee ACL (1.2.0) (2026-09-27)

- **EloSync-Backend:** Catalog **calendar 1.1.0 → 1.2.0**. Staff without `calendar.view_all` can list/view meeting-projected calendar events when they are on `meeting_attendees` for that meeting; update/cancel/delete stay organizer/`view_all` only. Resource adds `read_only`. Migrate-only bump + CatalogSeeder. Pest: `MeetingInviteeCalendarAclTest`.
- **EloSync-Frontend:** Agenda/detail show **View only** for invitee meeting projections; Week/Day drag disabled for `read_only` / non-manual sources. Playwright invitee flow in `calendar.workflow.spec.ts`.
- **EloSync-Docs:** User/developer/API/deployment/roadmap/changelog + [production readiness](/deployment/calendar-invitee-acl-1-2-0-production-readiness) (**Go**).

## AI Contract triage tools (ai 1.17.0) (2026-09-27)

- **EloSync-Backend:** Ask EloSync adds `get_contract` plus confirmed writes `update_contract_status`, `assign_contract`, and `add_contract_note` (text only). Status tool uses `AiToolAnyOfPermissions` (`contracts.update` **or** `send` **or** `accept`) and routes Sent→`send()` (acceptance token), Active-from-Sent→`accept()`, else `changeStatus` via `ContractAiSupport`. Confirm-time assign re-validates `EligibleOpportunityAssignee`; note confirm re-checks `max:5000`. Get payload returns `title` (no `number`), party, value, dates, `assigned_to`, and `assignee_name`. Catalog **ai 1.16.0 → 1.17.0** (migrate-only + CatalogSeeder). Pest: write confirmation + registry authz.
- **EloSync-Frontend:** Playwright AI suite (same login session) covers contract propose→confirm status/assign and note body validation — no product UI change (confirm UI is tool-agnostic).
- **EloSync-Docs:** AI tools / Tenant AI API / AI Assistant + Contracts cross-links; VitePress sidebar; roadmap; [production readiness](/deployment/ai-contract-triage-production-readiness) (**Go**); changelog.

## Contracts auto-renew (1.8.0) (2026-09-27)

- **EloSync-Backend:** Catalog **contracts 1.7.0 → 1.8.0**. `contracts.auto_renew` boolean (default off; requires `end_date`). Daily `contracts:process-auto-renewals` extends Active auto-renew terms by the prior start→end length and records `auto_renewed` activity. Active/Sent may toggle auto-renew via update without full draft edit. Pest: `ContractAutoRenewalTest` (7).
- **EloSync-Frontend:** Create/edit Auto-renew checkbox; Active/Sent record Switch; Playwright validation + toggle in contracts workflow.
- **EloSync-Docs:** User/developer/roadmap/changelog + [production readiness](/deployment/contracts-auto-renew-1-8-0-production-readiness) (**Go**).

## Branded pay slip PDF Layout A (payroll 1.4.1) (2026-09-27)

- **EloSync-Backend:** Catalog **payroll 1.4.0 → 1.4.1**. `MyPaySlipService` uses `BrandedDocumentPdfContext` (logo, primary color, company profile address/contact/tax ID, workspace currency). `resources/views/payroll/payslip.blade.php` Layout A: branded header + **PAY SLIP** meta, Employee | Period details parties strip, Gross/Adjustments table, NET PAY bar, notes, footer. CatalogSeeder payroll `version` **1.4.1**. Pest: `MyPaySlipTest` branded HTML assertions.
- **EloSync-Docs:** Payroll user/developer/API + tenant-settings PDF note + changelog **1.4.1**.

## Payroll Mark paid → Paid from bank (1.4.0) (2026-09-26)

- **EloSync-Backend:** Catalog **payroll 1.3.0 → 1.4.0**. When Accounting is entitled, `POST /pay-runs/{id}/pay` requires `paid_from_account_id` (cash/bank), ensures a posted accrual (`Dr` Salary Expense `6400` / `Cr` Salaries Payable `2200`; posts an existing draft or creates+posts), then auto-posts the payment journal (`Dr` payable / `Cr` paid-from). New pay run columns: `paid_from_account_id`, `expense_account_id`, `liability_account_id`, `payment_journal_entry_id`. Starter CoA adds `2200` / `6400`. CatalogSeeder payroll `version` aligned to **1.4.0**. FKs on accrual + payment journal columns (`2026_09_26_190924_…`). Without Accounting, Mark paid stays status-only. Pest: `PayrollTest` (19) — accounting pay / missing paid-from / no-accounting / draft-then-pay / net ≤ 0 / locked period.
- **EloSync-Frontend:** Mark paid opens Paid-from dialog (list, peek, view) when Accounting is entitled; record shows paid-from and accrual/payment journals. Playwright helper handles the dialog.
- **EloSync-Mobile:** Pay run detail Mark paid opens cash/bank picker when Accounting is entitled.
- **EloSync-Website:** Payroll marketing copy notes Accounting Paid-from on Mark paid.
- **EloSync-Docs:** Payroll user/developer/API/overview, Accounting soft cash movement notes, mobile guide, changelog. Go-live: [Payroll 1.4.0 paid-from production readiness](/deployment/payroll-1-4-0-paid-from-production-readiness) — **Go** (all audit findings closed).

## Lead convert opportunity settings (1.7.0) (2026-09-26)

- **EloSync-Backend:** Catalog **1.6.0 → 1.7.0**. Tenant settings `leads.convert_require_opportunity` (boolean, default off) and `leads.convert_min_opportunity_amount` (numeric, default `0`). Enforced in `LeadService::convert` (require opportunity when Opportunities entitled; min amount on effective `opportunity.amount` / `lead_value`). Enabling require without Opportunities returns settings 422. Pest: `LeadConvertOpportunitySettingsTest` (5).
- **EloSync-Frontend:** Settings → Leads toggles + minimum amount; lead record convert UI respects require (forced opportunity fields) and min amount validation via `useTenantSettingsQuery`.
- **EloSync-Docs:** Leads user/developer/API/deployment + tenant settings + changelog + hubs **1.7.0**.

## Leads created_by / updated_by (1.6.0) (2026-09-26)

- **EloSync-Backend:** Catalog **1.5.0 → 1.6.0**. Denormalized `leads.created_by` / `updated_by` (nullable FKs → users), batched backfill from `lead_activities` on migrate (created-type + earliest-actor fallback). `LeadService` sets both on create and `updated_by` on update/convert/restore/delete **and** notes / tag sync / follow-ups. List/board/stats/export filter via `created_by` / `updated_by` (`system` = null). API embeds `creator` / `updater`. Pest: `LeadCreatedByUpdatedByTest` (4).
- **EloSync-Frontend:** Leads table columns + filters (Created by / Updated by); board card badge; peek and record overview fields; import e2e queue-worker hint on `test:e2e:leads`.
- **EloSync-Docs:** Leads user/developer/API/database + changelog + hubs **1.6.0**. Go-live: [Leads 1.6.0 created/updated by production readiness](/deployment/leads-created-by-updated-by-1-6-0-production-readiness) — **Go** (I1/L1/L2/I2 remediated).

## Live Chat 1.5.2 inbound notification broadcast (2026-09-25)

- **EloSync-Backend:** Catalog **1.5.1 → 1.5.2**. `LiveChatInboundMessageNotification` fans out on `database` + `broadcast` (`BroadcastsCrmNotification`) so the open-tab notification center receives `NotificationCreated` while Echo is connected (SPA disables poll fallback when Echo is up). Pest covers channel list on visitor send.
- **EloSync-Docs:** Changelog + hubs **1.5.2**.

## Contract accept evidence (contracts 1.7.0) (2026-09-24)

- **EloSync-Backend:** Catalog **1.6.0 → 1.7.0**. Optional tenant settings `contracts.acceptance_require_phone`, `contracts.acceptance_require_signature_image`, `contracts.acceptance_require_id_document` (default off). Public accept summary returns `acceptance_requirements`; multipart accept stores phone, drawn/uploaded signature, and ID document (private disk) with IP + user agent. Staff `GET …/acceptance-signature` and `…/acceptance-id-document`. Storage entitlement required to enable signature/ID settings; orphan upload cleanup on failed accept; force-delete purges evidence files; download timeline events; PDF embeds signature image. Pest: `ContractAcceptanceTest` evidence path.
- **EloSync-Frontend:** Settings → General toggles (signature/ID disabled without Storage); guest accept page draws/uploads signature and ID when required; contract record shows phone/IP and download buttons.
- **EloSync-Docs:** Contracts user/developer/API/deployment + tenant settings + changelog. Go-live: [Contracts 1.7.0 accept evidence production readiness](/deployment/contracts-1-7-0-production-readiness) — **Go**.

## Tenant form validation UX + edit select hydration (2026-09-25)

- **EloSync-Frontend:** Client Zod failures always toast via `handleFormInvalid` / `firstFormErrorMessage` (never silent empty submit). Tenant create/edit forms wire field errors on enum Selects; remount keys / `Controller` for edit hydration (billing `line_discount_type`, employee employment/status, leads, todos, and other status/method selects). Billing line editor shows per-line quantity/price/discount/tax errors and seeds linked products on edit. Playwright: `npm run test:e2e:validation:headed` (`e2e/tests/validation/`).
- **EloSync-Backend:** `php artisan local:entitle-demo-modules --all` installs published catalog modules for local demo QA and activates pending billable rows (skips storage/AI credit packs). Expanded `config/local-demo.php` `demo_modules`. Pest: `LocalEntitleDemoModulesCommandTest`.
- **EloSync-Docs:** Shared UI form validation note; Playwright validation audit script; changelog.

## Live Chat 1.5.1 production-readiness remediations (2026-09-25)

- **EloSync-Backend:** Catalog **1.5.0 → 1.5.1**. Soft-fail conversation open/close automation after persist; structured `live-chat.side-effect-failed` / `integrations.forward-failed` logs; embed send lock + hydrate-before-retry (LC15-06); Settings embed snippet `widgets/live-chat.js?v=1.5.1`. Pest: open/close soft-fail + embed snippet cache-bust.
- **EloSync-Docs:** Readiness audit remediations closed; upgrade + changelog + hubs **1.5.1**. Go-live: [Live Chat 1.5.0 / 1.5.1 production readiness](/deployment/live-chat-1-5-0-production-readiness) — **Go**.

## Live Chat 1.5.0 send resilience + Tawk-like typing (2026-09-25)

- **EloSync-Backend:** Catalog **1.4.2 → 1.5.0**. Visitor and agent message sends soft-fail notify / Reverb broadcast / automation fan-out after persist so a realtime outage no longer returns HTTP 500. Public `POST …/conversations/{uuid}/typing` and tenant `POST …/conversations/{uuid}/typing` fan out `LiveChatTyping` (private inbox/conversation + public visitor channel). Embed (`public/widgets/live-chat.js`): in-panel error + Retry (no `alert`), visitor typing pulses, “agent is typing…” via realtime. Pest: broadcast-outage send + typing endpoints.
- **EloSync-Frontend:** Agent desk posts typing for visitors; listens for visitor `LiveChatTyping`; composer `/` filters canned replies. E2E helper prefers Herd PHP **8.5** for Artisan tinker.
- **EloSync-Docs:** Live Chat user / developer / API / deployment + changelog + roadmap **1.5.0**. Go-live: [Live Chat 1.5.0 / 1.5.1 production readiness](/deployment/live-chat-1-5-0-production-readiness) — **Go**.

## Platform PHP 8.5 runtime (2026-09-23)

- **EloSync-Backend:** Requires **PHP 8.5+** (`composer.json` `"php": "^8.5"`). CI Quality Gate / Pest matrices run on **8.5**. Unblocked via **maatwebsite/excel** **3.1 → 4.0** (PhpSpreadsheet **1.x → 5.x**; PhpSpreadsheet 1.x hard-blocked PHP 8.5). Equal-mode lead import now keeps created leads unassigned until auto-distribution runs (Excel 4 `Import` marker + explicit null assignee). Set Laravel Cloud / Forge site PHP to **8.5** and redeploy.
- **EloSync-Docs:** Installation, Forge, release-process, and Email IMAP (Herd `php85`) notes updated for 8.5.

## Hide suspended users and inactive employees (2026-09-19)

- **EloSync-Backend:** Departments **1.1.0 → 1.1.1**, Live Chat **1.4.1 → 1.4.2**. Department member lists, counts, and performance omit suspended users and inactive or terminated employees. New manager, member, and Live Chat agent assignments reject those people. Existing links stay on the pivot and reappear when the person is active again. Live Chat conversation assign rejects suspended users.
- **EloSync-Frontend:** Department, employee, live chat, dashboard owner, asset, and document pickers no longer offer suspended users or inactive employees. Users and Employees directories are unchanged.
- **EloSync-Mobile:** Department, employee, lead, vendor, reseller, purchase order, and team-chat pickers request active users only.
- **EloSync-Docs:** Departments user, developer, and API guides; changelog.

## Tasks / ToDos tags, assignee pickers, draft invoice payments (2026-09-18)

- **EloSync-Backend:** Tasks **1.5.0 → 1.6.0**, ToDos **1.2.0 → 1.3.0** — catalog tag rename/delete (`PUT`/`DELETE` …/task-tags|todo-tags) and record unassign restricted to workspace **superadmin**; assign still allowed with update/create. User list `verified=1` filter; eligible assignees require verified email (not just non-suspended). Posting a payment against a **draft** invoice opens it to **unpaid**/**paid** from balance. Payment list filters: `paid_from`/`paid_to`, `created_from`/`created_to`.
- **EloSync-Frontend:** Manage tags dialogs on Tasks/ToDos; unassign UI owner-only; assignee pickers request active + verified users; Payments list date filters.
- **EloSync-Docs:** Tasks/ToDos/Payments user + API guides; changelog.

## Live Chat 1.4.1 embed resume + form isolation (2026-09-17)

- **EloSync-Backend:** Catalog **1.4.0 → 1.4.1** — public embed persists visitor session in `localStorage` and resumes open conversations after refresh; Shadow DOM + dark Name/Email labels so host CSS cannot hide the pre-chat form; `POST …/heartbeat` returns `open_conversation_uuid` for resume; Pest coverage for heartbeat resume.
- **EloSync-Docs:** Live Chat developer / API / user guides + changelog.

## Live Chat 1.4.0 Tawk-style desk + live visitors (2026-09-17)

- **EloSync-Backend:** Catalog **1.3.0 → 1.4.0** — visitor heartbeat / presence (`last_seen_at`, browser/OS/country, pages viewed); public `POST …/heartbeat`; suggested replies + agent display name + powered-by branding; agent internal notes (`direction=note`, hidden from public poll); tenant `GET …/visitors/live`, `GET …/stats`, `POST …/visitors/{id}/open-chat`; Tawk-like embed UI in `public/widgets/live-chat.js`.
- **EloSync-Frontend:** `/live-chat` tabs — Overview / Inbox / Live visitors; Reply|Note composer; richer visitor panel; Settings suggested replies + display name + powered-by.
- **EloSync-Docs:** Live Chat guides + API + changelog.

## Live Chat 1.3.1 UI split (2026-09-17)

- **EloSync-Frontend:** Agent inbox at `/live-chat` is a Team Chat–style fullscreen shell (no page scroller). Widget, departments, and canned replies move to **Settings → Live Chat** (`/settings?tab=live-chat`); inbox links there via Settings. Playwright + user guide updated.
- **EloSync-Docs:** Live Chat + tenant settings user guides; changelog.

## Live Chat 1.3.0 (2026-09-17)

Catalog **1.0.1 → 1.1.0 → 1.2.0 → 1.3.0** (shipped together):

- **1.1.0:** Widget branding, business hours, offline leave-a-message, canned replies, inbox filters / assign / visitor panel, optional agent email notify.
- **1.2.0:** Agent Echo realtime (inbox + conversation channels) + visitor public channel; typing whispers; poll fallback.
- **1.3.0:** Departments + routing, media attachments, Help Desk escalate, visitor ban, Automation triggers (live_chat.conversation_opened / message_inbound / conversation_closed).
# Changelog

## Live Chat production readiness remediations 1.0.1 (2026-09-17)

- **EloSync-Backend:** Catalog **1.0.0 → 1.0.1** — `LiveChatPublicCors` for third-party embeds; public DTOs (no agent/Lead/IP leak); key regen + module cancel revoke sessions / deactivate widgets; 7-day session TTL; `live-chat:purge-visitors`; PlatformAudit + LogsActivity; `UtcDateTime`; Pest security matrix.
- **EloSync-Frontend:** Query `ErrorState` + retry on widget / conversations / messages.
- **EloSync-Docs:** [Production readiness](/deployment/live-chat-production-readiness) flipped to **Go**; deploy note + changelog.

## Live Chat production readiness audit (2026-09-17)

- **EloSync-Docs:** [Live Chat production readiness](/deployment/live-chat-production-readiness) — initially **No-Go**; remediations above closed the ship bar.

## Live Chat MVP 1.0.0 (2026-09-17)

- **EloSync-Backend:** Free Communication Marketplace module `live-chat` (**1.0.0**, not default-included). Tables for widgets/visitors/conversations/messages; public widget API (`/api/public/live-chat/{publicKey}/…` + `public/widgets/live-chat.js`); tenant inbox API; soft Lead link; inbound `live-chat.inbound` notifications. Permissions `view`/`reply`/`assign`/`manage`. Pest: `LiveChatModuleTest`.
- **EloSync-Frontend:** `/live-chat` shared inbox (WhatsApp-style) + widget settings; Communication nav; notification deep-link. Playwright: `test:e2e:live-chat`.
- **EloSync-Docs:** User/developer/API/deployment + entitlements, licensing, database, roadmap, changelog.

## Phased depth Steps 1–4 + Lead convert polish (2026-09-16)

- **EloSync-Backend:** (1) Projects milestones + Tasks `milestone_id` / same-project `task_dependencies` — catalog **projects 1.3→1.4**, **tasks 1.4→1.5**. (2) Contract renewal reminders via `crm:send-due-notifications` + setting `contract_renewal_notice_days` — **contracts 1.5→1.6** (in-app `contract.renewal_due`). (3) PO per-line partial quantity receive (`lines` on receive, `quantity_received`, `purchase_order_receipts`) — **purchase-orders 1.4→1.5**. (4) Calendar Task/Lead overlays (`source` task/lead) — **calendar → 1.1.0**. (5) Lead convert polish — `LeadConverted`, Automation `lead.converted`, company activity `ConvertedFromLead`, optional `company_id`/`company_name`, `conversion_meta` names — **leads 1.4→1.5**. Pest coverage for each slice.
- **EloSync-Docs:** Roadmap + module user/developer/API/database/settings/automation/notifications + changelog; hard exclusions remain deferred (Gantt/heatmaps, team Calendar ACL, WhatsApp interactive, Customer Portal, multi-currency, PO/Vendor portals, contract auto-renew boolean). *(Google/Outlook sync shipped in calendar 1.4.0 — see entry above.)*

## Pulse / Horizon latency + mail config fail-fast (2026-09-16)

- **EloSync-Backend:** Queued mail middleware (`ApplyEmailRuntimeConfig`) fails jobs immediately on configuration errors (invalid/missing Postmark token, etc.) instead of retrying. Task digests and CRM daily summaries mark those failures as **permanent** (`retry_after = null`) and stop reclaiming them; digests also gain a max-attempt cap. Horizon `supervisor-general` switches from `auto` balancing to ordered (`balance => false`) with **max 2** processes so eight queues no longer spawn ~8 workers on small VPS RAM. `.env.example` documents production `PULSE_INGEST_DRIVER=redis` + `pulse:work`. Pest: `MailTransportFailureTest`, `TaskDigestDeliveryServiceTest`, `EmailQueueRuntimeConfigTest`.
- **EloSync-Docs:** Laravel Forge daemons — document Horizon process-cap behavior, add `pulse:work` + `pulse:restart` for Redis Pulse ingest; changelog.
- **Ops:** Fix Postmark server token in Central/Tenant mail settings; set `PULSE_INGEST_DRIVER=redis`, add Forge `pulse:work` daemon, redeploy so `horizon:terminate` picks up the new worker limits.

## Contract PDF + e-signature accept links (contracts 1.5.0) (2026-09-16)

- **EloSync-Backend:** Contracts gain `sent` in the status machine (`draft → sent|active|terminated`; `sent → active|expired|terminated`; `active → expired|terminated`). `POST /contracts/{id}/send` issues a hashed acceptance token + `signature_requested` activity; `POST …/acceptance-link` / email (when **Sent**) rotate the link; public `GET/POST /api/tenant/v1/public/contracts/accept/{token}` (throttle `contract-acceptance`) accepts with signer name/email/IP → `active`, records `signed`, invalidates the token. Staff `POST …/accept` activates from **Sent**; draft may still activate without signature via status. PDF `GET …/pdf` (`contracts.view`, throttle `contracts-pdf`); email `POST …/email` (`contracts.send`). Permissions `contracts.send` / `contracts.accept`. Catalog **contracts 1.4.0 → 1.5.0** (migrate-only + CatalogSeeder). Pest: `ContractAcceptanceTest`.
- **EloSync-Frontend:** Guest page `/#/accept/contracts/:token`; contract view shows **Send for signature**, **Copy accept link**, **Activate without signature**, **Download PDF**, **Email customer**, and signer metadata.
- **EloSync-Docs:** Contracts user/developer/API/deployment + roadmap; changelog.

## Quotation e-signature accept links (quotations 1.9.0) (2026-09-16)

- **EloSync-Backend:** Sent quotations issue a hashed acceptance token. Staff can `POST /quotations/{id}/acceptance-link` (`quotations.send`) or email a Sent quote (link appended to the message). Public `GET/POST /api/tenant/v1/public/quotations/accept/{token}` (throttle `quotation-acceptance`) shows a summary and accepts with signer name/email/IP — transitions `sent → accepted`, records `signature_requested` / `signed` timeline events, and invalidates the token. Reject/expire/internal accept clear outstanding links. Catalog **quotations 1.8.0 → 1.9.0** (migrate-only + CatalogSeeder). Pest: `QuotationAcceptanceTest`.
- **EloSync-Frontend:** Guest page `/#/accept/quotations/:token`; quotation view shows **Copy accept link**, active-link hint, and customer acceptance metadata.
- **EloSync-Docs:** Quotations user/developer/API + roadmap; changelog.

## AI Leave triage tools (ai 1.16.0) (2026-09-16)

- **EloSync-Backend:** Ask EloSync adds `get_leave_request`, `get_pending_leave_requests`, plus confirmed writes `approve_leave_request` and `reject_leave_request`. No assign/timeline-note tools. Approve/reject require `leave-management.approve`, mirror HTTP via `LeaveAiSupport` + `LeaveRequestService` (self-approve blocked for non-admin). Reject requires `review_notes`; approve supports optional `review_notes` / `deduct_salary` with the same override-notes rule as the HTTP review request. Catalog **ai 1.15.0 → 1.16.0** (migrate-only + CatalogSeeder). Pest: write confirmation + registry authz.
- **EloSync-Docs:** AI tools / Tenant AI API / AI Assistant + Leave cross-links; VitePress sidebar; roadmap; [production readiness](/deployment/ai-leave-triage-production-readiness) (**Go**); changelog.
- **SPA / Mobile:** No code changes — existing pending-action Confirm/Cancel UI is tool-agnostic.

## AI Credit Note triage tools (ai 1.15.0) (2026-09-16)

- **EloSync-Backend:** Ask EloSync adds `get_credit_note` plus confirmed writes `update_credit_note_status`, `assign_credit_note`, and `add_credit_note_note` (text only). Status tool uses `AiToolAnyOfPermissions` (`credit-notes.update` **or** `issue` **or** `apply` **or** `void` **or** `refund`) and mirrors Payment-style dedicated actions via `CreditNoteAiSupport::authorizeStatusChange` + `issue()` / `apply()` / `void()` / `refund()` (Draft target rejected). Confirm-time assign re-validates `EligibleCreditNoteAssignee`; note confirm re-checks `max:5000`. Get payload returns number, title, amounts, linked invoice, `assigned_to` (user id), and `assignee_name`. Catalog **ai 1.14.0 → 1.15.0** (migrate-only + CatalogSeeder). Pest: write confirmation + registry authz.
- **EloSync-Docs:** AI tools / Tenant AI API / AI Assistant + Credit Notes cross-links; VitePress sidebar; roadmap; [production readiness](/deployment/ai-credit-note-triage-production-readiness) (**Go**); changelog.
- **SPA / Mobile:** No code changes — existing pending-action Confirm/Cancel UI is tool-agnostic.

## AI Quotation triage tools (ai 1.14.0) (2026-09-16)

- **EloSync-Backend:** Ask EloSync adds `get_quotation` plus confirmed writes `update_quotation_status`, `assign_quotation`, and `add_quotation_note` (text only). Status tool uses `AiToolAnyOfPermissions` (`quotations.update` **or** `send` **or** `accept`) and mirrors HTTP `POST …/status` auth via `QuotationAiSupport::authorizeStatusChange` + `changeStatus`. Confirm-time assign re-validates `EligibleOpportunityAssignee`; note confirm re-checks `max:5000`. Get payload returns `title` (no `number`), `assigned_to` (user id), and `assignee_name`. Catalog **ai 1.13.0 → 1.14.0** (migrate-only + CatalogSeeder). Pest: write confirmation + registry authz.
- **EloSync-Docs:** AI tools / Tenant AI API / AI Assistant + Quotations cross-links; VitePress sidebar; roadmap; [production readiness](/deployment/ai-quotation-triage-production-readiness) (**Go**); changelog.
- **SPA / Mobile:** No code changes — existing pending-action Confirm/Cancel UI is tool-agnostic.

## AI Estimate triage tools (ai 1.13.0) (2026-09-16)

- **EloSync-Backend:** Ask EloSync adds `get_estimate` plus confirmed writes `update_estimate_status`, `assign_estimate`, and `add_estimate_note` (text only). Status tool uses `AiToolAnyOfPermissions` (`estimates.update` **or** `send` **or** `accept`) and mirrors HTTP `POST …/status` auth via `EstimateAiSupport::authorizeStatusChange` + `changeStatus`. Confirm-time assign re-validates `EligibleEstimateAssignee`; note confirm re-checks `max:5000`. Get payload returns `assigned_to` (user id) and `assignee_name`. Catalog **ai 1.12.0 → 1.13.0** (migrate-only + CatalogSeeder). Pest: write confirmation + registry authz.
- **EloSync-Docs:** AI tools / Tenant AI API / AI Assistant + Estimates cross-links; VitePress sidebar; roadmap; [production readiness](/deployment/ai-estimate-triage-production-readiness) (**Go**); changelog.
- **SPA / Mobile:** No code changes — existing pending-action Confirm/Cancel UI is tool-agnostic.

## AI Lead assign + note tools (ai 1.12.0) (2026-09-15)

- **EloSync-Backend:** Ask EloSync adds confirmed writes `assign_lead` and `add_lead_note` (text only) alongside existing Lead reads and `update_lead_status`. Assign uses `leads.assign` + `EligibleLeadAssignee` at propose **and** confirm (optional reason); note confirm re-checks `max:5000`. `get_lead` / `search_leads` expose `assigned_to` (user id) and `assignee_name`. Catalog **ai 1.11.0 → 1.12.0** (migrate-only + CatalogSeeder). Pest: write confirmation + registry authz (propose≠mutate, unassign, suspended assignee, view-only / no-assign exclusions).
- **EloSync-Docs:** AI tools / Tenant AI API / AI Assistant + Leads cross-links; VitePress sidebar; roadmap; [production readiness](/deployment/ai-lead-assign-note-production-readiness) (**Go**); changelog.
- **SPA / Mobile:** No code changes — existing pending-action Confirm/Cancel UI is tool-agnostic.

## AI Payment triage tools (ai 1.11.0) (2026-09-15)

- **EloSync-Backend:** Ask EloSync adds `get_payment` plus confirmed writes `update_payment_status`, `assign_payment`, and `add_payment_note` (text only). Status tool uses `AiToolAnyOfPermissions` (`payments.update` **or** `payments.post` **or** `payments.void`); confirm calls **`post()`** for Posted and **`void()`** for Void (Draft target rejected). Confirm-time assign re-validates `EligiblePaymentAssignee`; note confirm re-checks `max:5000`. Get payload returns `assigned_to` (user id) and `assignee_name`. Catalog **ai 1.10.0 → 1.11.0** (migrate-only + CatalogSeeder). Pest: write confirmation + registry authz (propose≠mutate, post/void gates, soft-delete, unassign, suspended assignee, view-only confirm deny).
- **EloSync-Docs:** AI tools / Tenant AI API / AI Assistant + Payments cross-links; VitePress sidebar; roadmap; [production readiness](/deployment/ai-payment-triage-production-readiness) (**Go**); changelog.
- **SPA / Mobile:** No code changes — existing pending-action Confirm/Cancel UI is tool-agnostic.

## AI Purchase Order triage tools (ai 1.10.0) (2026-09-15)

- **EloSync-Backend:** Ask EloSync adds `get_purchase_order` plus confirmed writes `update_purchase_order_status`, `assign_purchase_order`, and `add_purchase_order_note` (text only). Status tool uses `AiToolAnyOfPermissions` (`purchase-orders.update` **or** `send` **or** `receive` **or** `cancel`) and mirrors HTTP `POST …/status` auth via `PurchaseOrderAiSupport::authorizeStatusChange` + `changeStatus`. Confirm-time assign re-validates eligible assignee; note confirm re-checks `max:5000`. Get payload returns `assigned_to` (user id) and `assignee_name`. Catalog **ai 1.9.0 → 1.10.0** (migrate-only + CatalogSeeder). Pest: write confirmation + registry authz (propose≠mutate, send/receive/cancel gates, soft-delete, unassign, suspended assignee, view-only confirm deny).
- **EloSync-Docs:** AI tools / Tenant AI API / AI Assistant + Purchase Orders cross-links; VitePress sidebar; roadmap; [production readiness](/deployment/ai-purchase-order-triage-production-readiness) (**Go**); changelog.
- **SPA / Mobile:** No code changes — existing pending-action Confirm/Cancel UI is tool-agnostic.

## AI Project triage tools (ai 1.9.0) (2026-09-15)

- **EloSync-Backend:** Ask EloSync adds confirmed writes `update_project_status`, `assign_project`, and `add_project_note` (text only) on top of existing `get_project` / search / overdue. Status requires `projects.update` and uses `ProjectService::changeStatus` (same as HTTP `POST …/status`). Confirm-time assign re-validates `EligibleProjectAssignee`; note confirm re-checks `max:5000`. Get payload returns `assigned_to` (user id) and `assignee_name`. Catalog **ai 1.8.0 → 1.9.0** (migrate-only + CatalogSeeder). Pest: write confirmation + registry authz (propose≠mutate, illegal transition, soft-delete, unassign, suspended assignee, view-only / no-assign exclusions).
- **EloSync-Docs:** AI tools / Tenant AI API / AI Assistant + Projects cross-links; VitePress sidebar; roadmap; [production readiness](/deployment/ai-project-triage-production-readiness) (**Go**); changelog.
- **SPA / Mobile:** No code changes — existing pending-action Confirm/Cancel UI is tool-agnostic.

## AI Expense triage tools (ai 1.8.0) (2026-09-15)

- **EloSync-Backend:** Ask EloSync adds `get_expense` plus confirmed writes `update_expense_status`, `assign_expense`, and `add_expense_note` (text only). Status tool uses `AiToolAnyOfPermissions` (`expenses.update` **or** `submit` **or** `approve` **or** `reject` **or** `pay` **or** `cancel`) and mirrors HTTP `POST …/status` auth via `ExpenseAiSupport::authorizeStatusChange` + `ExpenseService::changeStatus` (Paid → `pay([])`). Confirm-time assign re-validates `EligibleExpenseAssignee`; note confirm re-checks `max:5000`. `get_expense_pending_approval` returns `assigned_to` (user id) and `assignee_name`. Catalog **ai 1.7.0 → 1.8.0** (migrate-only + CatalogSeeder). Pest: write confirmation + registry authz (approve-only visibility, approve deny without perm, draft→approved transition fail, pay with paid-from account, unassign, suspended assignee, view-only confirm deny).
- **EloSync-Docs:** AI tools / Tenant AI API / AI Assistant + Expenses cross-links; VitePress sidebar; roadmap; [production readiness](/deployment/ai-expense-triage-production-readiness) (**Go**); changelog.
- **SPA / Mobile:** No code changes — existing pending-action Confirm/Cancel UI is tool-agnostic.

## AI Invoice triage tools (ai 1.7.0) (2026-09-15)

- **EloSync-Backend:** Ask EloSync adds `get_invoice` plus confirmed writes `update_invoice_status`, `assign_invoice`, and `add_invoice_note` (text only). Status tool uses `AiToolAnyOfPermissions` (`invoices.update` **or** `invoices.send` **or** `invoices.void`) and mirrors HTTP `POST …/status` auth (Unpaid→send, Cancelled→void, else update) via `CustomerInvoiceService::changeStatus`. Confirm-time assign re-validates `EligibleInvoiceAssignee`; note confirm re-checks `max:5000`. `get_overdue_invoices` returns `assigned_to` (user id) and `assignee_name`. Catalog **ai 1.6.0 → 1.7.0** (migrate-only + CatalogSeeder). Pest: write confirmation + registry authz (send-only Draft→Unpaid, void deny, ledger cancel guard, invalid transition, soft-delete, unassign, suspended assignee, view-only confirm deny).
- **EloSync-Docs:** AI tools / Tenant AI API / AI Assistant + Invoices cross-links; VitePress sidebar; roadmap; [production readiness](/deployment/ai-invoice-triage-production-readiness) (**Go**); changelog.
- **SPA / Mobile:** No code changes — existing pending-action Confirm/Cancel UI is tool-agnostic.

## AI Opportunity triage tools (ai 1.6.0) (2026-09-15)

- **EloSync-Backend:** Ask EloSync adds `get_opportunity`, `get_opportunity_stages`, plus confirmed writes `update_opportunity_stage`, `assign_opportunity`, and `add_opportunity_note` (text only). Stage tool uses integer `stage_id`. `search_opportunities` returns `stage_id`, assignee id, and `assignee_name`. HTTP `POST …/stage` tenant-scopes `stage_id`. Confirm-time assign re-validates `EligibleOpportunityAssignee`; note confirm re-checks `max:5000`. Catalog **ai 1.5.0 → 1.6.0** (migrate-only + CatalogSeeder). Pest: write confirmation + registry authz (propose≠mutate, invalid stage, confirm-without-update, soft-delete, unassign, suspended assignee, view-only / no-assign exclusions, cross-tenant stage HTTP).
- **EloSync-Docs:** AI tools / Tenant AI API / AI Assistant + Opportunities cross-links; VitePress sidebar; roadmap; [production readiness](/deployment/ai-opportunity-triage-production-readiness) (**Go**); changelog.
- **SPA / Mobile:** No code changes — existing pending-action Confirm/Cancel UI is tool-agnostic.

## AI Task triage tools (ai 1.5.0) (2026-09-15)

- **EloSync-Backend:** Ask EloSync adds `get_task` plus confirmed writes `update_task_status`, `assign_task`, and `add_task_note` (text only). Status tool uses `AiToolAnyOfPermissions` (`tasks.update` **or** `tasks.complete`) so complete-only staff match HTTP complete/reopen. Confirm-time assign re-validates `EligibleTaskAssignee`; note confirm re-checks `max:5000`. Catalog **ai 1.4.0 → 1.5.0** (migrate-only + CatalogSeeder). Pest: write confirmation + registry authz (complete-only happy path, non-complete deny, reopen deny, unassign, soft-delete, suspended assignee).
- **EloSync-Docs:** AI tools / Tenant AI API / AI Assistant + Tasks cross-links; VitePress sidebar; roadmap; [production readiness](/deployment/ai-task-triage-production-readiness) (**Go** — A1/R1 remediations closed); changelog.
- **SPA / Mobile:** No code changes — existing pending-action Confirm/Cancel UI is tool-agnostic.

## AI Help Desk triage tools (ai 1.4.0) (2026-09-15)

- **EloSync-Backend:** Ask EloSync adds `get_help_desk_ticket` plus confirmed writes `update_help_desk_ticket_status`, `assign_help_desk_ticket`, and `add_help_desk_ticket_note` (text only). Status confirm mirrors Help Desk close/reopen/update gates. Confirm-time assign re-validates `EligibleHelpDeskAssignee`; note confirm re-checks `max:5000`. Catalog **ai 1.3.0 → 1.4.0** (migrate-only + CatalogSeeder). Pest: write confirmation + registry authz + residual negatives (propose-close, unassign, illegal transition, soft-delete).
- **EloSync-Docs:** AI tools / Tenant AI API / AI Assistant + Help Desk cross-links; VitePress sidebar entries; roadmap; [production readiness](/deployment/ai-help-desk-triage-production-readiness) (**Go**); changelog.
- **SPA / Mobile:** No code changes — existing pending-action Confirm/Cancel UI is tool-agnostic.

## Auth branding split layout + Branded visual chrome (2026-09-14)

- **EloSync-Backend:** Per-page auth panel image settings (`auth_image_*_path`) on Central and tenant catalogs; public bootstrap exposes `auth_image_*_url`. Branding upload assets expand beyond logo/favicon (auth images max **8 MB**; logo/favicon max **2 MB**). Tenant **logo / favicon / button_color / auth images** resolve and write only when **Branded** is entitled; otherwise Central defaults apply (stored overrides ignored until Branded returns). Pest: Central + tenant settings branding suites.
- **EloSync-Frontend:** Guest `AuthLayout` is form-left / image-right with **centered** logo and copyright. Central and Tenant Settings → Branding show recommended dimensions and larger previews. Tenant Branding gates visual chrome behind Branded (Marketplace upsell); support email + invoice company profile stay available.
- **EloSync-Docs:** Branded / central / tenant settings + auth notes; changelog.

## Task edit status/priority validation (2026-09-14)

- **EloSync-Frontend:** Task create/edit form keeps status and priority in react-hook-form via `Controller` + required enums (no `|| 'open'` / `|| 'medium'` display fallbacks that masked empty values). Empty strings no longer reach the API as invalid status/priority on edit. Vitest: `task-form-values`.
- **EloSync-Docs:** Changelog.

## Workspace File a complaint (Help Desk) (2026-09-14)

- **EloSync-Frontend:** Tenant shell **File a complaint** entry (user menu + command palette) opens a quick dialog that creates a Help Desk ticket (subject, description, category, priority). Gated by Help Desk entitlement + `help-desk.create`. Toast includes ticket number and Open ticket link. Distinct from Give Feedback (Central). One-session Playwright human workflow (`complaint-dialog.spec.ts`).
- **EloSync-Backend:** Catalog **help-desk 1.9.0 → 1.10.0** (MINOR; shell quick-create surface). CatalogSeeder aligned.
- **EloSync-Docs:** Help Desk + Give Feedback user guides; Help Desk developer guide; [production readiness](/deployment/workspace-complaint-dialog-production-readiness) (**Go**); changelog.

## Hybrid list e2e + calendar date display (2026-09-14)

- **EloSync-Frontend:** Playwright page objects/specs align with hybrid list sheets (`Open full page`, sheet Cancel as button|link, create peeks). Stock adjust dialog closes before query invalidation (no stuck pending button). Project form resets only when `id` / `updated_at` change so cache rewrites do not wipe in-progress edits. `formatAppDate` treats `YYYY-MM-DD` calendar dates as wall days (no timezone day-shift for pay periods and similar). Payroll e2e targets the created Draft pay run via create-response periods. Vitest: calendar date-only formatting.
- **EloSync-Docs:** Tenant settings timezone note for calendar date-only formatting; changelog.

## Party-first billing hubs & statements (2026-09-12)

- **EloSync-Backend:** Contact/company **billing-summary** and **statement** (+ PDF); vendor **purchasing-summary** and **statement**. Aged receivables rows include contact/company identity. Statement credits count **applied** notes only; vendor totals exclude drafts. Statements expose **`opening_balance`** + closing `balance_due`. Catalog **contacts 1.4.0 → 1.5.0**, **companies 1.1.0 → 1.2.0**, **vendors 1.1.0 → 1.2.0**. Pest: party billing summary/statement suite.
- **EloSync-Frontend:** List deep links `?contact=` / `?company=` / `?vendor=` with clearable chips; party hubs on contact/company/vendor views (balances + related docs incl. credit notes; hub ErrorState); statement pages with opening/closing labels; vendor “purchasing activity” copy; aged receivables customer column + drill-downs. Playwright: contact + company hub + PDF smoke.
- **EloSync-Docs:** Contacts/companies/vendors user + developer guides; payments list API query params; financial reports aged receivables note; [party billing production readiness](/deployment/party-billing-production-readiness) (**Go**); changelog.

## Invoice PDF tax registration ID (2026-09-12)

- **EloSync-Backend:** Invoice PDF seller header prints workspace `tax_registration_id` (Settings → General) when set; omits the line when blank. Included in `BrandedDocumentPdfContext` company profile + PDF cache fingerprint. Catalog **invoices 1.9.2 → 1.9.3**. Pest: PDF HTML show/hide.
- **EloSync-Docs:** Invoices user/developer guides + tenant settings PDF note; tax types already referenced the field; changelog.

## Invoice list search by customer (2026-09-09)

- **EloSync-Backend:** Invoice list `search` also matches related contact name/phone/company text and company name/phone (still matches title/number). Catalog **invoices 1.9.1 → 1.9.2**. Pest: customer field search.
- **EloSync-Frontend / Mobile:** Invoice list and payment/credit-note invoice pickers hint that name, company, and phone are searchable; allocation keywords include phone.
- **EloSync-Docs:** Invoices user/API/developer guides + payments allocation search note; changelog.

## Workspace upload policy + Task media (2026-09-09)

- **EloSync-Backend:** Workspace setting `storage.upload_policy` (allowed image/video/document types + separate max sizes, platform-capped). Shared `WorkspaceUploadPolicy` enforces limits on Chat, Expenses, Help Desk, Documents, Feedback, Knowledge Base, Lead imports, WhatsApp, and Tasks. Task + task-note multi-file attachments on S3/uploads disk with quota accounting (batch byte sum before store; mid-batch failure rolls back objects/rows). Catalog **storage → 1.1.0**, **tasks → 1.4.0** (+ CatalogSeeder aligned). Settings `updateMany` resolves admin catalog outside the write transaction. Pest: upload policy + task attachments (batch quota, `storage.manage` 403, cross-tenant download/delete, mid-batch rollback).
- **EloSync-Frontend:** Settings → Storage upload limits UI (`storage.manage`); Tasks create/view/note attachments; `useUploadPolicy` client hints from storage usage wired into Documents, Help Desk, Expenses, Knowledge Base, Feedback, Team Chat, WhatsApp, and Lead import (`accept` + client-side type/size checks). Playwright one-session human flow: `npm run test:e2e:upload-policy`.
- **EloSync-Docs:** Storage / tenant settings / Tasks / Documents / Expenses / object-storage / API notes; [production readiness](/deployment/workspace-upload-policy-task-media-production-readiness) (**Go**); changelog.

## Automation real-world coverage (2026-09-08)

- **EloSync-Backend:** Removed dual `AutomationEventBridge` (sole fan-out = `IntegrationEventDispatcher`). Wired Contacts / Quotations / Expenses / Employees / Payments / Credit Notes / Projects / Estimates / Contracts / Purchase Orders / Leave / Documents / Knowledge Base / Assets triggers; fixed invoice module slug to `invoices`. Templates gain `required_modules` + entitlement filter. Catalog **automation 1.1.1 → 1.2.0 → 1.3.0** (+ companion module MINOR bumps; CatalogSeeder versions aligned). Pest: CrossModule samples, template entitlement negatives, registry↔dispatcher parity.
- **EloSync-Frontend:** Builder respects catalog `available` (Module not installed); activate disabled until entitled; one-session Playwright human workflow (`test:e2e:automation`).
- **EloSync-Docs:** User recipes, developer Automation + Module Development Automation hooks checklist; [1.3.0 production readiness](/deployment/automation-1-3-0-production-readiness) (**Go**); changelog; deferred Automation trigger notes cleared for wired modules.

## Automation related-context builder (2026-09-08)

- **EloSync-Backend:** Semantic `trigger_assignee`; tag/stage by id or name/slug; `create_task` note-link + opt-in `create_lead_follow_up`; Catalog **1.1.0 → 1.1.1** (migrate + CatalogSeeder). Pest related suites.
- **EloSync-Frontend:** Builder pickers, multi-notify, schedule config, Manual Run related-record dialog; Playwright related-context chrome.
- **EloSync-Docs:** User/developer guides + [related-context production readiness](/deployment/automation-related-context-production-readiness) (**Go**); changelog.

## Attendance location + edit history (2026-09-07)

- **EloSync-Backend:** Self check-in/out, login/2FA/passkey auto check-in, and manual create/update stamp **IP** from the request and best-effort **lat/lng** from the client. Manual create/update require `change_reason`. New `attendance_record_activities` timeline (`GET …/timeline`) records who/why/field diffs. Catalog **attendance 1.3.0 → 1.4.0**.
- **EloSync-Frontend:** Check-in/out dialogs, create/edit form, and tenant login/2FA/passkey send best-effort geolocation. Create/edit require a reason. Attendance view shows **Edit history**.
- **EloSync-Docs:** Attendance user/developer/API/deployment guides; changelog.

## Consistent 12-hour AM/PM casing (2026-09-07)

- **EloSync-Frontend:** Tenant dashboard widget times and the impersonation expiry banner use `formatAppTime` (workspace `time_format`) instead of browser `toLocaleTimeString`, so 12-hour clocks always show uppercase **AM** / **PM** like the rest of the SPA.
- **EloSync-Docs:** Tenant settings timezone note; changelog.

## Kanban production scroll hardening (2026-09-07)

- **EloSync-Frontend:** Production follow-up on board scroll: column scrollports no longer use `touch-none` (finger pan works; drag stays on cards), board height uses a fixed `100dvh - 16rem` chrome budget, dnd-kit auto-scroll skips the document and targets board/column scrollers, and `data-tour="module-table"` is only on `ModuleListSurface` (`data-kanban-board` on the board). Vitest + Playwright board visibility anchors updated.
- **EloSync-Docs:** Shared UI / module tours + board module developer notes; changelog.

## Kanban column + board scroll containment (2026-09-07)

- **EloSync-Frontend:** Shared `KanbanBoard` gives each column its own vertical scroller (titles stay fixed) and contains horizontal overflow inside the board surface (`min-w-0` + `scrollbar-modern`), matching table-style contained scroll instead of browser page scrollbars. `ModuleListSurface` is width-bounded (`w-full min-w-0`). Applies to Leads, Tasks, Opportunities, Projects, Help Desk, and To-Dos. Vitest: `kanban-board`.
- **EloSync-Docs:** Tasks developer guide shared-board note; changelog.

## SPA stale-chunk reload after deploy (2026-09-07)

- **EloSync-Frontend:** After a production deploy, open tabs that hit a missing Vite lazy chunk auto-reload once instead of showing the root “Something went wrong” screen (`vite:preloadError`, `lazyWithDeployRecovery`, ErrorBoundary recovery). Vitest: `spa-deploy-recovery`.
- **EloSync-Docs:** Production runbook, frontend build artifacts, shared layout; changelog.

## Fix migrate:fresh --seed demo tenant ID (2026-09-06)

- **EloSync-Backend:** `DatabaseSeeder` no longer mutes Eloquent events for `local:seed-demo`. `WithoutModelEvents` on the whole seeder blocked Stancl `GeneratesIds`, so creating `demo-crm` failed with `Field 'id' doesn't have a default value`. Central seed still runs inside `Model::withoutEvents()`; `TenantService` / `TenantFactory` also set string IDs explicitly as a safety net.
- **EloSync-Docs:** Changelog.

## Per-employee hours + late salary ladder (2026-09-06)

- **EloSync-Backend:** Settings → Attendance adds per-employee schedule toggle, late deduction ladder (`X` lates → `Y` day salary), and toggles for absent / unpaid-leave salary deductions. Employees store optional on-site and remote start/end times. Late remote check-ins are status **Late** (work mode still remote). Pay runs store `late_count` / `late_deduction_days`; payslips list them. One late day never deducts; ladder highest-match applies. Catalog **employees / attendance / payroll → 1.3.0**.
- **EloSync-Frontend:** Attendance settings UI for the new toggles and ladder editor; employee form work-hours fields; pay-run lines show late count/days.
- **EloSync-Docs:** Attendance, payroll, employees, tenant settings, API notes; changelog.

## Account decimals, payroll currency, employee number (2026-09-06)

- **EloSync-Frontend:** `formatCurrency` always shows two decimal places (e.g. `0.87`, `$100.00`). Payroll profile create defaults currency to the workspace currency from Settings. Employee create prefills the next `EMP-####` (still editable). Vitest: `utils.currency`.
- **EloSync-Backend:** Payroll profiles omit-currency create uses workspace currency (`TenantSettingService`). `GET /employees/meta/next-number` for create forms. Catalog **employees 1.1.0 → 1.2.0**, **payroll 1.2.1 → 1.2.2**.
- **EloSync-Docs:** Employees / payroll user + API guides; changelog.

## Payroll list/peek approve + ModuleRecordSheet cache fix (2026-09-05)

- **EloSync-Frontend:** Pay runs list row menu and quick peek expose **Approve** / **Mark paid** (permission-gated) so draft runs do not require the full page. Shared `ModuleRecordSheet` now caches `ApiSuccessResponse` (same shape as dedicated view pages) and accepts optional `renderViewActions` — fixes peek → **Open full page** hanging on Loading within `staleTime`. Playwright payroll suite approves from the list.
- **EloSync-Backend:** Catalog **payroll 1.2.0 → 1.2.1**.
- **EloSync-Docs:** Payroll user guide workflow; module-development hybrid-sheet cache note; changelog.

## SPA scroll to top on navigation (2026-09-05)

- **EloSync-Frontend:** Client-side route changes reset window scroll to the top of the new page (`ScrollToTop` in the router). Query-string updates on the same path (filters, pagination) do not. Vitest: `scroll-to-top`.
- **EloSync-Docs:** Shared layout and Tenant Application navigation notes; changelog.

## List peek overviews (2026-09-05)

- **EloSync-Frontend:** List/board record sheets that used the empty `ModuleRecordSheet` “Quick peek” stub now pass `renderOverview` with key fields (status, dates, assignee, amounts, etc.). Covers Tasks and other tenant CRUD peeks (Contacts, Companies, Opportunities, Activities, Meetings, To-Dos, Projects, Help Desk, and the remaining stub modules). Billing/line-item peeks were already field-complete. **Open full page** remains the escape hatch for notes, activity, and deep work.
- **EloSync-Docs:** Tasks user guide and module-development hybrid-sheet guidance updated; changelog.

## Platform hybrid list sheets (2026-09-04)

- **EloSync-Frontend:** Shared `ModuleRecordSheet` + `EntityFormEmbedProvider` / `useEntitySheetState` roll list-side create/peek/edit sheets across tenant CRUD modules (mirror Leads). Simple modules: **New** / `n` opens the sheet; row/board peek uses tabs-ready sheet with **Open full page**. Heavy billing/line-item modules (invoices, quotations, estimates, credit notes, payments, purchase orders, journals): **view peek only** — create/edit stay on dedicated builder pages. Dedicated routes and deep links remain canonical.
- **EloSync-Docs:** Module development hybrid-sheet standard updated for all modules; changelog.

## Leads hybrid list sheets (2026-09-04)

- **EloSync-Frontend:** Leads list **New** / shortcut `n` and board/table peek open a professional `EntityRecordSheet` (create, tabbed view, light edit) so agents stay on the list. **Create** closes the sheet; **Create & open** / **Open full page** use dedicated routes. Deep links and notifications still open full record pages. Playwright: `leads.sheet` plus updated shortcuts / page object.
- **EloSync-Backend:** Catalog **leads 1.3.2 → 1.4.0**.
- **EloSync-Docs:** Module development hybrid-sheet standard; Leads user guide create/peek flows; changelog.

## Invoice payments on view, billing email delivery, default T&Cs (2026-09-04)

- **EloSync-Backend:** `BillingDocumentEmail` registers `ApplyEmailRuntimeConfig` on the `emails` queue (same as notifications); `BillingDocumentMailer` applies provider config before queueing. Invoice show eager-loads `payment_allocations` with nested payment. New workspace setting `invoice_default_terms_and_conditions` — PDF fallback for invoices/quotations/estimates when document terms are empty. Catalog **invoices 1.9.0 → 1.9.1**.
- **EloSync-Frontend:** Invoice record **Payments** section lists posted allocations; Settings → Branding default terms field; new invoices prefill terms from that setting.
- **EloSync-Docs:** Multi-provider email (queued mailables), tenant settings, invoices user/developer guides, changelog.

## Platform-wide related inline creates (2026-09-03)

- **EloSync-Frontend:** Cross-module create/edit forms offer a gated **New** beside related pickers (Contact, Company, Opportunity, Lead, Vendor). Dialogs create the record and auto-select it without leaving the page. **New** appears only when the related module is entitled and the user has `*.create`. Shared: `Create*Dialog` + `RelatedEntityPicker` (dialogs reset on close to avoid open/fill races; dialog `onSubmit` uses `stopPropagation` so the parent form is not submitted). Playwright: `related-creates` shared session + authz (no create → no **New**) + `invoices` / `quotations` / `purchase-orders` / `contacts.related-creates`. URL `?contact=` / `?company=` prefills preserved across form reset.
- **EloSync-Backend:** Catalog MINOR bumps — `invoices` **1.8.1 → 1.9.0**, `quotations` **1.6.0 → 1.7.0**, `estimates` **1.5.0 → 1.6.0**, `contracts` **1.2.1 → 1.3.0**, `payments` **1.2.0 → 1.3.0**, `credit-notes` **1.2.0 → 1.3.0**, `purchase-orders` **1.2.0 → 1.3.0**, `opportunities` **1.1.1 → 1.2.0**, `projects` **1.1.0 → 1.2.0**, `activities` **1.0.0 → 1.1.0**, `help-desk` **1.7.0 → 1.8.0**, `documents` **1.3.0 → 1.4.0**, `expenses` **1.3.0 → 1.4.0**, `assets` **1.0.0 → 1.1.0**.
- **EloSync-Docs:** Module Development Guide related-create standard; user-guide create steps for all wired modules; [production readiness](/deployment/related-inline-creates-production-readiness) (**Go** — audit residuals remediated).

## Contacts related creates (2026-09-03)

- **EloSync-Frontend:** Contact create/edit can open a **New company** dialog (Companies entitled + `companies.create`) that creates and auto-selects the company. Contact view adds gated **New quotation** / **New invoice** / **New payment** links that open those modules’ create pages with `?contact=` (and `?company=` when linked). Quotation, invoice, and payment create forms prefill from those query params. Playwright: `contacts.related-creates`.
- **EloSync-Backend:** Catalog **contacts 1.1.0 → 1.2.0**.
- **EloSync-Docs:** Contacts user/developer guides and related company/sales notes updated.

## Collapsible sidebar categories (2026-09-03)

- **EloSync-Frontend:** Tenant sidebar sections now match catalog categories. The former **Workspace** dump is split into **CRM**, **Communication**, and **Operations**. Each section with more than one item is a collapsible accordion; the group for the current page stays open, and extra expanded sections persist per Central/Tenant context. Playwright: `expectSidebarNavLinkVisible` expands sections before asserting links; tenant dashboard covers CRM collapse/expand.
- **EloSync-Docs:** Shared layout, tenant application, and Projects guides updated for the new groups.

## User security settings — 2FA, passkeys, sessions (2026-09-02)

- **EloSync-Backend:** Per-user Security APIs on tenant + Central guards — browser session list/revoke (`SessionTokenService`), Fortify TOTP enable/confirm/disable + login challenge, `laravel/passkeys` registration/login with polymorphic `passkeyable`. Password change revokes other sessions by default. Pest: `tests/Feature/Auth/*`.
- **EloSync-Frontend:** Profile **Security** tab (password, 2FA, passkeys, sessions); login two-step TOTP challenge + **Sign in with passkey** (`@laravel/passkeys` + `@simplewebauthn/browser`). Playwright: profile security tab coverage.
- **EloSync-Docs:** User + developer authentication guides, API reference, deployment/upgrade notes, and [production readiness checklist](/deployment/user-security-settings-production-readiness).

## Attendance self check-in/out without RBAC (2026-09-01)

- **EloSync-Backend:** Self check-in, check-out, and today timer no longer require `attendance.create` / `attendance.update` — only a linked active employee, Attendance module entitlement, and **Show check-in / check-out** enabled. Reason list readable for self-service pickers. Catalog **attendance 1.2.0 → 1.2.1**.
- **EloSync-Frontend:** Top header and Attendance list self-service buttons gate on employee link + self-check setting (not create/update permissions).
- **EloSync-Docs:** API + user/developer attendance guides updated.

## Inline tag editing — Leads & Tasks (2026-09-01)

- **EloSync-Frontend:** Leads and Tasks list/board views support ClickUp-style inline tag editing — click tag badges (or **Add tags**) to open a popover without opening the record. Tasks auto-save on toggle (including inline tag create when permitted). Leads use **Save tags** in the popover; **Follow Up Later** still requires a follow-up due date. Playwright: `leads.inline-tags`, `tasks.inline-tags`.
- **EloSync-Backend:** Catalog **leads 1.3.1 → 1.3.2**, **tasks 1.2.0 → 1.2.1** (UI-only; existing `PUT …/tags` endpoints unchanged).
- **EloSync-Docs:** Leads/Tasks user guides + tenant API notes updated.

## Mobile OS push via FCM (2026-09-01)

- **EloSync-Backend:** `HttpFcmClient` sends platform-aware FCM HTTP v1 messages — web keeps data + `webpush`; `android` / `ios` tokens get `notification` (+ `android.priority` / `apns`) while still carrying `data.payload` for deep links. Pest covers web/android/ios shapes.
- **EloSync-Mobile:** Profile **Push notifications** toggle registers native device tokens on `/fcm-device-tokens` (`expo-notifications`); login/bootstrap sync + logout unregister (opt-in retained). Tap-to-open + inbox row navigation via route resolver. Graceful degrade until Firebase Android/iOS apps + EAS rebuild.
- **EloSync-Docs:** User/developer/deployment notification guides updated for native FCM tokens.

## AI workspace search — remediations + Eng Ready (2026-08-31)

- **EloSync-Backend:** Wave C providers (documents, knowledge-base, activities, meetings); per-provider try/catch (`modules_failed`); prompt citation paths expanded. Pest **18/18** (Wave C + provider isolation).
- **EloSync-Frontend:** Lead create no longer defaults `assigned_to` to ineligible owners (`isEligibleLeadAssigneeCandidate`); Wave C citation maps.
- **EloSync-Mobile / Docs / Website:** Wave C citations; audit **Eng Ready**; marketing roadmap next focus synced (API & Webhooks already shipped).
- **Operator remaining:** merge `feature/ai-workspace-search`, migrate **ai → 1.3.0**, deploy SPA/Mobile, staging smoke. See [production readiness](/deployment/ai-workspace-search-production-readiness).

## AI workspace search — production readiness (2026-08-31)

- **EloSync-Docs:** [AI workspace search production readiness](/deployment/ai-workspace-search-production-readiness) — **Go** (engineering on `feature/ai-workspace-search`); operator next: merge PRs, migrate catalog **ai → 1.3.0**, deploy SPA/Mobile, staging smoke.

## AI workspace search (2026-08-31)

- **EloSync-Backend:** Ask EloSync tool `search_workspace` fans out across entitled Wave A+B+C modules (leads, tasks, projects, opportunities, contacts, companies, invoices, help-desk, estimates, payments, credit-notes, vendors, purchase-orders, expenses, employees, products, documents, knowledge-base, activities, meetings) with per-module view gates. Catalog **ai 1.2.0 → 1.3.0**. Pest coverage for gating, filters, limits, resilience, and tenant isolation.
- **EloSync-Frontend / Mobile:** Citation deep links for Wave A+B+C record paths; **Search workspace** starter chip (`ai` + `ai.use`).
- **EloSync-Docs:** AI tools / API / user guide / deployment / roadmap updated for workspace search.

## Phased Depth Program — merged to main (2026-08-31)

- **Five repos** (`feature/phased-depth-program` → `main`): Backend [#165](https://github.com/DiligentCreators/EloSync-Backend/pull/165), Frontend [#159](https://github.com/DiligentCreators/EloSync-Frontend/pull/159), Docs [#234](https://github.com/DiligentCreators/EloSync-Docs/pull/234), Mobile [#51](https://github.com/DiligentCreators/EloSync-Mobile/pull/51), Website [#42](https://github.com/DiligentCreators/EloSync-Website/pull/42).
- **EloSync-Docs:** [Production readiness](/deployment/phased-depth-production-readiness) — **Go**; operator next: `migrate --force`, queue restart, staging smoke.

## Phased Depth Program — production readiness (2026-08-31)

- **EloSync-Backend / Frontend / Docs / Mobile / Website:** Phases 0–3c complete on `feature/phased-depth-program` — hygiene, webhook depth + Developers Edit UI, credit-note applied refund (**1.2.0**), Help Desk @mentions (**1.5.0**), Kanban board (**1.6.0**), Communication Template replies (**1.7.0**).
- **EloSync-Docs:** [Phased Depth production readiness](/deployment/phased-depth-production-readiness) — **Go** after PR merge + migrate-first deploy. Remediated doc drift, mobile CN refund guide, Playwright `local:seed-demo` prerequisites, Backend `phpunit.xml` memory for Pest.
- **Verification:** Depth Playwright re-verified green (2026-08-31); tenant settings e2e hardened; Backend `phpunit.xml` memory for Pest.

## Help Desk status Kanban (2026-08-31)

- **EloSync-Backend:** `GET /help-desk/board` — fixed `HelpDeskStatusEnum` columns (mirrors Tasks, not Opportunities stages); `HelpDeskTicketService::board()`; Pest board coverage. Catalog **help-desk 1.5.0 → 1.6.0**.
- **EloSync-Frontend:** Help Desk list Board/List toggle (`KanbanBoard`); drag calls `POST …/status` with update/close/reopen gates.
- **EloSync-Docs:** User/dev/API/deployment guides + roadmap deferred list updated for Kanban.

## Help Desk Communication Template replies (2026-08-31)

- **EloSync-Backend:** `HelpDeskPlaceholderProvider` context `help-desk` registered on `PlaceholderRegistry` (soft entitlement — no `module_dependencies`). Ticket contact API refs include `email` / `phone`. Catalog **help-desk → 1.7.0** (Kanban owns **1.6.0** in parallel). Pest coverage for placeholder resolve/render.
- **EloSync-Frontend:** Generalized `WhatsAppTemplatePickerDialog` for any context; Help Desk ticket view soft-gates WhatsApp when Communication Templates is installed + `communication-templates.use` and the linked contact has a phone.
- **EloSync-Docs:** Help Desk + Communication Templates user/developer/deployment guides, roadmap, and this note.

## Help Desk @mentions (2026-08-31)

- **EloSync-Backend:** Help Desk ticket notes support `@mentions` (`help_desk_note_mentions`, `HelpDeskMentionedNotification`); email-ingest notes without `user_id` skip mention sync. Catalog **help-desk 1.4.0 → 1.5.0**.
- **EloSync-Frontend:** Ticket note composer uses `MentionComposer`; notification registry maps `help_desk.mentioned`.
- **EloSync-Docs:** Help Desk guides updated; deferred list no longer claims mentions unshipped.

## Tenant API & Webhooks depth (2026-08-31)

- **EloSync-Backend / Frontend / Mobile / Docs:** Credit Notes **1.1.0 → 1.2.0** — applied refund (`POST /credit-notes/{id}/refund`, `credit-notes.refund`). Status `applied → refunded` (void stays draft/issued only). Reverses invoice `amount_credited`, voids linked apply journal when Accounting is entitled, updates invoice cancel guard to require refunds first. SPA + mobile Refund action; Playwright + Pest coverage.
- **EloSync-Backend:** Expanded outbound webhook catalog with `customer_payment.posted`, `customer_credit_note.applied`, and Help Desk `ticket_created` / `ticket_status_changed` / `sla_breached` (Help Desk Automation now fans out via `IntegrationEventDispatcher`). Pest coverage for catalog, edit, and new event delivery.
- **EloSync-Frontend:** Settings → Developers webhook endpoints support full **Edit** (name, URL, events) in addition to Enable/Disable. Playwright round-trip for edit.
- **EloSync-Docs / Website:** Developer/deployment webhook docs + marketing roadmap “Next” updated; event catalog documents the new events.
- **EloSync-Docs:** Prior hygiene note — rebuilt Product Roadmap + credit-notes/PO PDF copy sync.

## Docs hygiene — roadmap rebuild + billing PDF copy (2026-08-31)

- **EloSync-Docs:** Rebuilt corrupted [Product Roadmap](/getting-started/product-roadmap) as clean UTF-8 from module dependencies, changelog, and user-guide deferred lists. Synced [Credit Notes](/user-guide/credit-notes) and [Purchase Orders](/user-guide/purchase-orders) user guides so PDF/email match overviews (shipped, not deferred). Documented credit-note PDF/email API routes.
- FCM-only desktop push remains as previously shipped — no product change in this note.

- **EloSync-Mobile:** Dashboard **Quick Actions** (permission-gated shortcuts: new lead/task/deal, log activity, attendance, new to-do). **Tasks** list filters (All, My tasks, Overdue, status chips). **More** screen groups modules into Work / Sales / Billing / Purchasing / Inventory / Finance / HR / Tools with icons per module (`config/modules.ts` category + icon).
- **EloSync-Docs:** Mobile user guide + this changelog note.

## FCM-only desktop push + once-per-device enable (2026-08-30)

- **EloSync-Backend:** Closed/background push is **FCM only** (`FcmChannel`). Removed Minishlink / Laravel VAPID (`WebPushChannel`, `push_subscriptions` API, `VAPID_*` / `WEBPUSH_*`). Icon/TTL/urgency live under `FCM_*`. Migration drops `push_subscriptions`.
- **EloSync-Frontend:** Enable flow registers an FCM web token (Firebase Messaging + `/sw.js`). Logout unregisters the token but **keeps** the per-browser opt-in flag; next login silently re-registers without the enable dialog.
- **EloSync-Docs:** Deployment / architecture / API / install / Forge updated for FCM-only env keys and once-per-device persistence.

## Help Desk SLAs + shared email intake (2026-08-30)

- **EloSync-Backend:** Help Desk **1.2.0 → 1.3.0 → 1.4.0** — SLA policies with response/resolve clocks (`UtcDateTime` / `UtcInstant`), breach scanner (`help-desk:scan-sla-breaches`), breach notifications, list filters/stats (`sla_breached`, `sla_at_risk`), and Automation triggers `help_desk.ticket_created` / `ticket_status_changed` / `sla_breached`. Shared IMAP mailboxes (`help_desk_mailboxes`) with ingest sync (`help-desk:sync-mailboxes` → queue `help-desk-ingest`): create `source=email` tickets or append notes when `HD-#####` is referenced; soft contact match by sender email.
- **EloSync-Frontend:** **Manage SLAs** and **Manage mailboxes** dialogs; SLA badges/filters/KPIs on the list; SLA section on ticket view; Email source badge; notification routes for SLA breaches. Playwright coverage extended for SLA CRUD and mailbox form smoke.
- **EloSync-Docs:** User/developer/deployment/API guides + Forge queue note + this changelog; deferred lists no longer claim attachments/SLAs/email/Automation triggers as unshipped.

## Topbar attendance timer, CRM staff pressure, semantic badges (2026-08-29)

- **EloSync-Frontend:** Attendance **HH:MM** timer + Check in/out in the tenant topbar (next to theme toggle). CRM Analytics report shows a **Staff workload** table (open load, cycle times, pressure score with semantic health badges). Status/active/unread badges use fixed semantic colors (`success` / `warning` / `info` / `destructive`) — not tenant primary.
- **EloSync-Backend:** CRM domain report includes `staff` rows with explainable pressure score (0–100).
- **EloSync-Docs:** Attendance + Analytics user/dev guides and this note.

## Assignee pickers — search filters + non-lead eligibility (2026-08-29)

- **EloSync-Frontend:** List **Assignee** filters use searchable `AssigneeFilterSelect`. Form/view/filter assignee pickers omit **suspended** users (current assignee kept so they can be cleared). Non-lead modules (quotations, invoices, tasks, etc.) list all active users — including workspace owners and users flagged **Exclude from lead assignment**. **Leads** keep `filterLeadAssigneeOptions` (owners / exclude-from-lead omitted).
- **EloSync-Backend:** `User::isEligibleAssignee` / `scopeEligibleAssignees` (not suspended). Non-lead `Eligible*Assignee` rules and new `EligibleTaskAssignee` use it. `EligibleLeadAssignee` unchanged.
- **EloSync-Docs:** Module development, tasks, contracts, assets guides + this note.

## Shared list pagination — page numbers + page size (2026-08-29)

- **EloSync-Frontend:** Module `DataTable` pagination now shows numbered page buttons (with ellipsis), previous/next chevrons, and a **Rows per page** control (`10` / `25` / `50` / `100`). `useListQueryState` exposes `setPerPage` (resets to page 1). Wired across tenant/central list pages.
- **EloSync-Docs:** Changelog note for the shared table UX change.

## Attendance check-in / pay slips (2026-08-28)

- **EloSync-Backend / Frontend / Docs:** Attendance **1.1.0 → 1.2.0** — explicit self check-in/out (login auto check-in off by default), live HH:MM timer from saved check-in, on-site/remote mode, admin-managed late/check-out reasons (Other → free text), settings toggles + remote grace, today/presence APIs. When auto-login is on and late reasons are required, late logins skip auto check-in so staff must submit a reason explicitly.
- **EloSync-Backend / Frontend / Docs:** Payroll **1.1.0 → 1.2.0** — employees with `payroll.view_own` can list and download their own paid pay-slip PDFs (`/my-pay-slips`).

## Local Vite — BrowserRouter (2026-08-28)

- **EloSync-Frontend:** `npm run dev` uses **BrowserRouter** so post-login navigation to `/dashboard` works without a `#` prefix (Vite SPA fallback). Production builds keep **HashRouter** (`/#/...`) for static hosting. Playwright local routes match path mode; set `E2E_USE_HASH_ROUTER=1` for preview/prod targets. Safe post-login redirects normalize `/#/path` → `/path` to avoid the SPA 404 page.

## Tasks — complete from list (2026-08-28)

- **EloSync-Frontend:** **Tasks** list row menu — **Complete** / **Reopen** (permission-gated with `tasks.complete`), matching the record-page actions so tasks can be finished without opening the view.
- **EloSync-Docs:** Tasks user guide updated for list complete/reopen; catalog **tasks 1.3.0 → 1.3.1**.
- **EloSync-Backend:** Catalog PATCH bump **tasks** `1.3.0` → `1.3.1`.

## Tenant web — auth, invoices, quotations (2026-08-27)

- **EloSync-Frontend:** Tenant bearer tokens always persist in `localStorage` so new tabs and “open in new tab” on records stay signed in without **Keep me signed in for 30 days**. That checkbox now only extends server token lifetime (30 days). Legacy tenant tokens in `sessionStorage` migrate on read. Tenant login label updated accordingly.
- **EloSync-Frontend:** **Invoices** list — issue-date range filters (`date_from` / `date_to`) in the filter bar.
- **EloSync-Backend:** Invoice list and stats accept `date_from` / `date_to` (filters on issue date, or created date when issue date is unset).
- **EloSync-Frontend:** **Quotations** list — Contact, Company, Phone, and Email columns; view page shows phone and email on related contact/company cards.
- **EloSync-Backend:** Quotation and invoice list APIs include `phone` on contact and company refs.
- **EloSync-Frontend:** Module list layout — title + page tour, description, action buttons, then filters; breadcrumbs stay in the topbar only.

## EloSync Mobile — module polish wave 3 (2026-08-27)

- **EloSync-Mobile:** Shared **RecordTimelineSection** on record view screens — reads `activities` from the show API and displays audit timeline entries (actor, timestamp, event type). Wired across CRM, sales, purchasing, inventory, and help-desk modules that expose timeline on show.
- **EloSync-Docs:** Mobile user guide, developer mobile guide, and changelog updated for timeline polish.

## EloSync Mobile — module polish wave 2 (2026-08-27)

- **EloSync-Mobile:** Extended shared **RecordNotesSection** to Activities, Products, Assets, Expenses, Quotations, Contracts, Projects, Invoices, Payments, Credit notes, Estimates, Warehouses, and Knowledge base (list + add when update permitted). Refactored Vendors, Purchase orders, and Help desk ticket views to the shared component. `addNote` API methods added for each module.
- **EloSync-Docs:** Mobile user guide, developer mobile guide, and changelog updated for polish wave 2.

## EloSync Mobile — module polish (2026-08-27)

- **EloSync-Mobile:** Shared **RecordNotesSection** on Leads, Opportunities, Contacts, Companies, Tasks (list + add when update permitted); **RecordAiCopilotSection** on Lead and Opportunity view (summarize, next action, draft follow-up with share). Resellers notes refactored to shared component. Copilot API methods added to `lib/api/ai.ts`.
- **EloSync-Docs:** Mobile user guide, developer mobile guide, and changelog updated for polish delivery.

## EloSync Mobile — AI module (2026-08-27)

- **EloSync-Mobile:** **EloSync AI** assistant — conversation list, new thread, chat with starter prompts, credit balance, structured insights/references, confirm/cancel write actions when permitted. API client `lib/api/ai.ts`. Routes under `app/(app)/(tabs)/ai/`. Record copilot panels and Settings → AI configuration remain web-only on mobile v1.
- **EloSync-Docs:** Mobile user guide, developer mobile guide, product roadmap, and changelog updated for AI delivery.

## EloSync Mobile — Branded module (2026-08-27)

- **EloSync-Mobile:** **Branded** custom website address screen — status, DNS instructions (TXT, A, CNAME), propose/verify/remove when permitted, share DNS values, pull-to-refresh. API client `lib/api/branded.ts`. Routes under `app/(app)/(tabs)/branded/`. Settings → General branded panel parity on mobile v1; logo upload remains web-only.
- **EloSync-Docs:** Mobile user guide, developer mobile guide, product roadmap, and changelog updated for Branded delivery.

## EloSync Mobile — Storage module (2026-08-27)

- **EloSync-Mobile:** **Storage** workspace usage screen — used/allowance bytes, percent bar, pack label, pull-to-refresh (permission-gated). API client `lib/api/storage.ts`. Routes under `app/(app)/(tabs)/storage/`. Marketplace pack purchase and settings panel remain web-only on mobile v1.
- **EloSync-Docs:** Mobile user guide, developer mobile guide, product roadmap, and changelog updated for Storage delivery.

## EloSync Mobile — Reseller Payouts module (2026-08-27)

- **EloSync-Mobile:** **Reseller Payouts** commission ledger list, search, status and party filters, view entry details, approve, mark paid, and void (permission-gated). API client `lib/api/reseller-payouts.ts`. Routes under `app/(app)/(tabs)/reseller-payouts/`. Stats dashboard KPI strip remains web-only on mobile v1; entries are system-generated (no create/edit).
- **EloSync-Docs:** Mobile user guide, developer mobile guide, product roadmap, and changelog updated for Reseller Payouts delivery.

## EloSync Mobile — Resellers module (2026-08-27)

- **EloSync-Mobile:** **Resellers** list, search, status filter, create, view, edit, delete; assignee on create/edit when permitted, commission rates, internal notes field, note entries list and add note on view (permission-gated). API client `lib/api/resellers.ts`. Routes under `app/(app)/(tabs)/resellers/`. Stats dashboard, activity timeline, trash/restore, invite login, and dedicated assign endpoint remain web-only on mobile v1.
- **EloSync-Docs:** Mobile user guide, developer mobile guide, product roadmap, and changelog updated for Resellers delivery.

## EloSync Mobile — Purchase Orders module (2026-08-27)

- **EloSync-Mobile:** **Purchase Orders** list, search, status filter, create, view, edit (draft), delete; send, receive (with optional warehouse when Inventory + Warehouses entitled), cancel, convert to expense, notes, and vendor picker (permission-gated). API client `lib/api/purchase-orders.ts`. Routes under `app/(app)/(tabs)/purchase-orders/`. PDF, email vendor, stats, timeline, trash/restore, multi-line editor, and product picker remain web-only on mobile v1.
- **EloSync-Docs:** Mobile user guide, developer mobile guide, product roadmap, and changelog updated for Purchase Orders delivery.

## EloSync Mobile — Vendors module (2026-08-27)

- **EloSync-Mobile:** **Vendors** list, search, status filter, create, view, edit, delete; assignee on create/edit when permitted, notes list and add note on view (permission-gated). API client `lib/api/vendors.ts`. Routes under `app/(app)/(tabs)/vendors/`. Stats dashboard, activity timeline, trash/restore, dedicated assign endpoint, and default withholding tax picker remain web-only on mobile v1.
- **EloSync-Docs:** Mobile user guide, developer mobile guide, product roadmap, and changelog updated for Vendors delivery.

## EloSync Mobile — Departments module (2026-08-27)

- **EloSync-Mobile:** **Departments** list, search, status filter, create, view, edit, delete; manager assignment, user/employee member chips, and read-only performance summary when permitted (permission-gated). Expanded `lib/api/departments.ts`. Routes under `app/(app)/(tabs)/departments/`. Stats dashboard, performance reports, trash/restore, and separate attach/detach endpoints remain web-only on mobile v1.
- **EloSync-Docs:** Mobile user guide, developer mobile guide, product roadmap, and changelog updated for Departments delivery.

## EloSync Mobile — Payroll module (2026-08-27)

- **EloSync-Mobile:** **Payroll** profiles and pay runs — list, search, create, view, edit, delete; pay run status filter, approve, mark paid, and post to journal (permission-gated). API clients `lib/api/payroll-profiles.ts` and `lib/api/pay-runs.ts`. Routes under `app/(app)/(tabs)/payroll/` (hub, `profiles/*`, `pay-runs/*`). Line gross/adjustment editing, journal account picker, trash/restore, and staff self-scope remain web-only on mobile v1.
- **EloSync-Docs:** Mobile user guide, developer mobile guide, product roadmap, and changelog updated for Payroll delivery.

## EloSync Mobile — Leave Management module (2026-08-27)

- **EloSync-Mobile:** **Leave Management** leave requests list, search, status filter, create, view, edit (draft), delete, submit, approve, reject, cancel, self-service for linked employees, and read-only balance summary on view (permission-gated). API clients `lib/api/leave-requests.ts`, `lib/api/leave-types.ts`, `lib/api/leave-balances.ts`. Routes under `app/(app)/(tabs)/leave-management/`. Leave type CRUD, balance administration, trash/restore, and salary-deduction overrides remain web-only on mobile v1.
- **EloSync-Docs:** Mobile user guide, developer mobile guide, product roadmap, and changelog updated for Leave Management delivery.

## EloSync Mobile — Attendance module (2026-08-27)

- **EloSync-Mobile:** **Attendance** daily records list, search, status filter, create, view, edit, delete, self check-in/check-out, and manager employee picker (permission-gated). API client `lib/api/attendance-records.ts` (`/attendance-records`). Routes under `app/(app)/(tabs)/attendance/`. KPI stats, date-range filters, trash/restore, and geolocation remain web-only on mobile v1.
- **EloSync-Docs:** Mobile user guide, developer mobile guide, product roadmap, and changelog updated for Attendance delivery.

## EloSync Mobile — Employees module (2026-08-27)

- **EloSync-Mobile:** **Employees** directory list, search, create, view, edit, and delete (permission-gated). Department multi-select when Departments module is entitled; linked user picker when `users.list` is granted. API clients `lib/api/employees.ts` and `lib/api/departments.ts` (`/employees`, `/departments`). Routes under `app/(app)/(tabs)/employees/`. Payroll, attendance, leave, and department management remain web-only on mobile v1.
- **EloSync-Docs:** Mobile user guide, developer mobile guide, product roadmap, and changelog updated for Employees delivery.

## EloSync Mobile — Accounting module (2026-08-27)

- **EloSync-Mobile:** **Accounting** chart of accounts (list, search, create, view, edit, delete) and journal entries (list, search, create, view, edit draft, delete draft, post, void) with balanced multi-line forms (permission-gated). API clients `lib/api/accounts.ts` and `lib/api/journal-entries.ts` (`/accounts`, `/journal-entries`). Routes under `app/(app)/(tabs)/accounting/`. General ledger, transfers, bank reconciliation, periods, opening balances, and tax types remain web-only on mobile v1.
- **EloSync-Docs:** Mobile user guide, developer mobile guide, product roadmap, and changelog updated for Accounting delivery.

## EloSync Mobile — Financial Reports module (2026-08-27)

- **EloSync-Mobile:** **Financial Reports** trial balance, profit and loss, balance sheet, and aged receivables with date filters (permission-gated). API client `lib/api/financial-reports.ts` (`/financial-reports/*`). Routes under `app/(app)/(tabs)/financial-reports/`. CSV export remains web-only on mobile v1.
- **EloSync-Docs:** Mobile user guide, developer mobile guide, product roadmap, and changelog updated for Financial Reports delivery.

## EloSync Mobile — Analytics module (2026-08-27)

- **EloSync-Mobile:** **Analytics** KPI overview with preset periods, domain report links (CRM, Sales, Billing, Purchasing, People), metrics, and tabular rows (permission-gated). API client `lib/api/analytics.ts` (`/analytics/overview`, `/analytics/reports/{area}`). Routes under `app/(app)/(tabs)/analytics/`. Charts, CSV export, and custom date ranges remain web-only on mobile v1.
- **EloSync-Docs:** Mobile user guide, developer mobile guide, product roadmap, and changelog updated for Analytics delivery.

## EloSync Mobile — Automation module (2026-08-27)

- **EloSync-Mobile:** **Automation** workflow list, search, view, activate/deactivate, manual run, delete (permission-gated), run history list, and run detail with execution logs. API client `lib/api/automation.ts` (`/automation/workflows`, `/automation/runs`). Routes under `app/(app)/(tabs)/automation/`. Visual builder, create/edit workflows, templates, and catalog browsing remain web-only on mobile v1.
- **EloSync-Docs:** Mobile user guide, developer mobile guide, product roadmap, and changelog updated for Automation delivery.

## EloSync Mobile — WhatsApp Cloud module (2026-08-27)

- **EloSync-Mobile:** **WhatsApp Cloud** inbox list, search, thread read, mark read, open chat by phone, send text inside the 24h service window, and send approved templates outside the window (permission-gated). API client `lib/api/whatsapp-cloud.ts` (`/whatsapp/integrations`, `/whatsapp/conversations`, messages, templates). Routes under `app/(app)/(tabs)/whatsapp-cloud/`. OAuth connect, media upload/download, lead linking, assignee changes, template sync, and integration settings remain web-only on mobile v1.
- Docs: [Mobile user guide](/user-guide/elosync-mobile), [product roadmap — Mobile](/getting-started/product-roadmap#elosync-mobile-tenant-app), [developer mobile guide](/developer-guide/mobile-app).

## EloSync Mobile — Team Chat module (2026-08-27)

- **EloSync-Mobile:** **Team Chat** conversation list, search, thread read, join public channels, start DM/group DM, send text messages, and mark read (permission-gated). API clients `lib/api/team-chat.ts` and `lib/api/users.ts` (`/conversations`, `/users`). Routes under `app/(app)/(tabs)/team-chat/`. Realtime (Reverb), attachments, reactions, pins, threads, channel create/settings, message edit/delete, and global message search deferred on mobile v1.
- Docs: [Mobile user guide](/user-guide/elosync-mobile), [product roadmap — Mobile](/getting-started/product-roadmap#elosync-mobile-tenant-app), [developer mobile guide](/developer-guide/mobile-app).

## EloSync Mobile — Help Desk module (2026-08-26)

- **EloSync-Mobile:** **Help Desk** list, search, create, view, edit, delete, close, reopen, add text notes, and status change on edit (permission-gated). API clients `lib/api/help-desk.ts` and `lib/api/help-desk-categories.ts` (`/help-desk`, `/help-desk-categories`). Routes under `app/(app)/(tabs)/help-desk/`; assignee scoping matches web. Attachments, assign, contact/company/KB links, category CRUD, timeline, and trash/restore deferred on mobile v1.
- Docs: [Mobile user guide](/user-guide/elosync-mobile), [product roadmap — Mobile](/getting-started/product-roadmap#elosync-mobile-tenant-app), [developer mobile guide](/developer-guide/mobile-app).

## EloSync Mobile — Knowledge Base module (2026-08-26)

- **EloSync-Mobile:** **Knowledge Base** list, search, create, view, edit, delete (permission-gated). API clients `lib/api/knowledge-base.ts` and `lib/api/knowledge-base-categories.ts` (`/knowledge-base`, `/knowledge-base-categories`). Routes under `app/(app)/(tabs)/knowledge-base/`; plain-text body converted to simple HTML for TipTap storage. Rich editor, attachments, notes, timeline, category CRUD, and trash/restore deferred on mobile v1.
- Docs: [Mobile user guide](/user-guide/elosync-mobile), [product roadmap — Mobile](/getting-started/product-roadmap#elosync-mobile-tenant-app), [developer mobile guide](/developer-guide/mobile-app).

## EloSync Mobile — Documents module (2026-08-26)

- **EloSync-Mobile:** **Documents** list, search, upload, view, edit metadata, delete, and download/share (permission-gated). API clients `lib/api/documents.ts` and `lib/api/document-categories.ts` (`/documents`, `/document-categories`). Routes under `app/(app)/(tabs)/documents/`; file picker upload via `expo-document-picker`; authenticated download via `expo-file-system` + `expo-sharing`. Record links, category CRUD, trash/restore, bulk delete, and file replace deferred on mobile v1.
- Docs: [Mobile user guide](/user-guide/elosync-mobile), [product roadmap — Mobile](/getting-started/product-roadmap#elosync-mobile-tenant-app), [developer mobile guide](/developer-guide/mobile-app).

## EloSync Mobile — Short Links module (2026-08-26)

- **EloSync-Mobile:** **Short Links** list, search, create, view, edit, delete, and share short URL (permission-gated). API client `lib/api/short-links.ts` (`/short-links` CRUD). Routes under `app/(app)/(tabs)/short-links/`; vanity slug on create; basic UTM fields; click analytics and click log deferred on mobile v1.
- Docs: [Mobile user guide](/user-guide/elosync-mobile), [product roadmap — Mobile](/getting-started/product-roadmap#elosync-mobile-tenant-app), [developer mobile guide](/developer-guide/mobile-app).

## EloSync Mobile — Assets module (2026-08-26)

- **EloSync-Mobile:** **Assets** list, search, create, view, edit, delete (permission-gated). API client `lib/api/assets.ts` (`/assets` CRUD). Routes under `app/(app)/(tabs)/assets/`; status, category, purchase, and warranty fields on create/edit; vendor, employee, assign, notes, and timeline deferred on mobile v1.
- Docs: [Mobile user guide](/user-guide/elosync-mobile), [product roadmap — Mobile](/getting-started/product-roadmap#elosync-mobile-tenant-app), [developer mobile guide](/developer-guide/mobile-app).

## EloSync Mobile — Announcements module (2026-08-26)

- **EloSync-Mobile:** **Announcements** inbox for all entitled users; managers with `announcements.update` get admin list/search; create, view, edit, delete, and mark-read (permission-gated). API client `lib/api/announcements.ts`. Routes under `app/(app)/(tabs)/announcements/`; read-tracking list and restore/force-delete deferred on mobile v1.
- Docs: [Mobile user guide](/user-guide/elosync-mobile), [product roadmap — Mobile](/getting-started/product-roadmap#elosync-mobile-tenant-app), [developer mobile guide](/developer-guide/mobile-app).

## EloSync Mobile — Email module (2026-08-26)

- **EloSync-Mobile:** **Email** mailbox browse and read (permission-gated). API client `lib/api/email.ts` (`GET /email/accounts`, folder messages, message detail, mark read). Routes under `app/(app)/(tabs)/email/`; account and folder pickers; inbox/sent/drafts focus on mobile v1; compose, account setup, labels, attachments, templates, and signatures deferred.
- Docs: [Mobile user guide](/user-guide/elosync-mobile), [product roadmap — Mobile](/getting-started/product-roadmap#elosync-mobile-tenant-app), [developer mobile guide](/developer-guide/mobile-app).

## EloSync Mobile — Communication Templates module (2026-08-26)

- **EloSync-Mobile:** **Communication Templates** list, search, create, view, edit, delete (permission-gated). API client `lib/api/communication-templates.ts` (`/communication-templates` CRUD + `/meta/contexts` picker). Routes under `app/(app)/(tabs)/communication-templates/`; WhatsApp channel only on mobile v1; placeholder picker, preview, and render/use deferred.
- Docs: [Mobile user guide](/user-guide/elosync-mobile), [product roadmap — Mobile](/getting-started/product-roadmap#elosync-mobile-tenant-app), [developer mobile guide](/developer-guide/mobile-app).

## EloSync Mobile — Inventory module (2026-08-26)

- **EloSync-Mobile:** **Inventory** stock level list and search, stock adjust (`POST /inventory/stock/adjust`), transfer list/create/view/edit (draft)/dispatch/complete/cancel/delete (permission-gated). API client `lib/api/inventory.ts`. Routes under `app/(app)/(tabs)/inventory/`; product and warehouse pickers when Products/Warehouses are entitled; single-line transfers on mobile v1; movement history deferred.
- Docs: [Mobile user guide](/user-guide/elosync-mobile), [product roadmap — Mobile](/getting-started/product-roadmap#elosync-mobile-tenant-app), [developer mobile guide](/developer-guide/mobile-app).

## EloSync Mobile — Warehouses module (2026-08-26)

- **EloSync-Mobile:** **Warehouses** list, search, create, view, edit, delete (permission-gated). API client `lib/api/warehouses.ts` (`/warehouses` CRUD). Routes under `app/(app)/(tabs)/warehouses/`; active/default toggles on create/edit; notes and timeline deferred on mobile v1.
- Docs: [Mobile user guide](/user-guide/elosync-mobile), [product roadmap — Mobile](/getting-started/product-roadmap#elosync-mobile-tenant-app), [developer mobile guide](/developer-guide/mobile-app).

## EloSync Mobile — Products module (2026-08-26)

- **EloSync-Mobile:** **Products** list, search, create, view, edit, delete (permission-gated). API clients `lib/api/products.ts` (`/products` CRUD + `next-sku`) and `lib/api/product-categories.ts` (`/product-categories` picker). Routes under `app/(app)/(tabs)/products/`; category picker, stock tracking, and pricing fields on create/edit; rich-text description, notes, timeline, and category management deferred on mobile v1.
- Docs: [Mobile user guide](/user-guide/elosync-mobile), [product roadmap — Mobile](/getting-started/product-roadmap#elosync-mobile-tenant-app), [developer mobile guide](/developer-guide/mobile-app).

## EloSync Mobile — Expenses module (2026-08-26)

- **EloSync-Mobile:** **Expenses** list, search, create, view, edit (draft only), submit, approve, reject, pay (when Accounting is not installed), cancel, delete (permission-gated). API clients `lib/api/expenses.ts` (`/expenses` CRUD + workflow actions) and `lib/api/expense-categories.ts` (`/expense-categories` picker). Routes under `app/(app)/(tabs)/expenses/`; category picker on create/edit; receipt upload, vendor/PO links, accounting account pickers, notes, and timeline deferred on mobile v1.
- Docs: [Mobile user guide](/user-guide/elosync-mobile), [product roadmap — Mobile](/getting-started/product-roadmap#elosync-mobile-tenant-app), [developer mobile guide](/developer-guide/mobile-app).

## EloSync Mobile — Estimates module (2026-08-26)

- **EloSync-Mobile:** **Estimates** list, search, create, view, edit (draft only), send, accept, reject, convert to invoice, delete (permission-gated). API client `lib/api/estimates.ts` (`/estimates` CRUD + `send`/`accept`/`status`/`convert`). Routes under `app/(app)/(tabs)/estimates/`; `EstimateLinkPickers` for optional contact, company, quotation, and opportunity links; optional line item on create; email and PDF deferred on mobile v1.
- Docs: [Mobile user guide](/user-guide/elosync-mobile), [product roadmap — Mobile](/getting-started/product-roadmap#elosync-mobile-tenant-app), [developer mobile guide](/developer-guide/mobile-app).

## EloSync Mobile — Credit Notes module (2026-08-26)

- **EloSync-Mobile:** **Credit Notes** list, search, create, view, edit (draft only), issue, apply, void, delete (permission-gated). API client `lib/api/credit-notes.ts` (`/credit-notes` CRUD + `issue`/`apply`/`void`). Routes under `app/(app)/(tabs)/credit-notes/`; required unpaid-invoice picker on create; optional line item; email and PDF deferred on mobile v1.
- Docs: [Mobile user guide](/user-guide/elosync-mobile), [product roadmap — Mobile](/getting-started/product-roadmap#elosync-mobile-tenant-app), [developer mobile guide](/developer-guide/mobile-app).

## EloSync Mobile — Payments module (2026-08-26)

- **EloSync-Mobile:** **Payments** list, search, create, view, edit (draft only), post, void, delete (permission-gated). API client `lib/api/payments.ts` (`/payments` CRUD + `post`/`void`). Routes under `app/(app)/(tabs)/payments/`; `PaymentLinkPickers` for optional contact and company; optional single-invoice allocation when Invoices is entitled; email receipt, PDF, deposit account, and withholding deferred on mobile v1.
- Docs: [Mobile user guide](/user-guide/elosync-mobile), [product roadmap — Mobile](/getting-started/product-roadmap#elosync-mobile-tenant-app), [developer mobile guide](/developer-guide/mobile-app).

## EloSync Mobile — Invoices module (2026-08-26)

- **EloSync-Mobile:** **Invoices** list, search, create, view, edit (draft only), send, void, delete (permission-gated). API client `lib/api/invoices.ts` (`/invoices` CRUD + `send`/`void`). Routes under `app/(app)/(tabs)/invoices/`; `InvoiceLinkPickers` for optional contact, company, and quotation; recurring series, email, and PDF deferred on mobile v1.
- Docs: [Mobile user guide](/user-guide/elosync-mobile), [product roadmap — Mobile](/getting-started/product-roadmap#elosync-mobile-tenant-app), [developer mobile guide](/developer-guide/mobile-app).

## EloSync Mobile — Contracts module (2026-08-26)

- **EloSync-Mobile:** **Contracts** list, search, create, view, edit (draft only), status transitions, delete (permission-gated). API client `lib/api/contracts.ts` (`/contracts` CRUD + `status`). Routes under `app/(app)/(tabs)/contracts/`; `ContractLinkPickers` for opportunity (required) and optional quotation; convert-to-invoice deferred on mobile v1.
- Docs: [Mobile user guide](/user-guide/elosync-mobile), [product roadmap — Mobile](/getting-started/product-roadmap#elosync-mobile-tenant-app), [developer mobile guide](/developer-guide/mobile-app).

## EloSync Mobile — Projects module (2026-08-26)

- **EloSync-Mobile:** **Projects** list, search, create, view, edit, status transitions, delete (permission-gated). API client `lib/api/projects.ts` (`/projects` CRUD + `status`). Routes under `app/(app)/(tabs)/projects/`; `ProjectLinkPickers` for optional CRM links.
- Docs: [Mobile user guide](/user-guide/elosync-mobile), [product roadmap — Mobile](/getting-started/product-roadmap#elosync-mobile-tenant-app), [developer mobile guide](/developer-guide/mobile-app).

## EloSync Mobile — Meetings module (2026-08-26)

- **EloSync-Mobile:** **Meetings** list (60-day range), search, create, view, edit, cancel, complete, delete (permission-gated). API client `lib/api/meetings.ts` (`/meetings` CRUD + `cancel`/`complete`). Routes under `app/(app)/(tabs)/meetings/`; Meetings tab; manual-link meetings with optional guest + reminder on mobile.
- Docs: [Mobile user guide](/user-guide/elosync-mobile), [product roadmap — Mobile](/getting-started/product-roadmap#elosync-mobile-tenant-app), [developer mobile guide](/developer-guide/mobile-app).

## EloSync Mobile — Calendar module (2026-08-26)

- **EloSync-Mobile:** **Calendar** list (60-day range), search, create, view, edit manual events, cancel, delete (permission-gated). API client `lib/api/calendar.ts` (`/calendar/events` CRUD + `cancel`, `/calendar/upcoming`). Routes under `app/(app)/(tabs)/calendar/`; Calendar tab in `config/modules.ts`.
- Docs: [Mobile user guide](/user-guide/elosync-mobile), [product roadmap — Mobile](/getting-started/product-roadmap#elosync-mobile-tenant-app), [developer mobile guide](/developer-guide/mobile-app).

## EloSync Mobile — Quotations module (2026-08-26)

- **EloSync-Mobile:** **Quotations** list, search, create, view, edit, delete, send, accept (permission-gated). API client `lib/api/quotations.ts` (`/quotations` CRUD + `send`/`accept`). Routes under `app/(app)/(tabs)/quotations/`; Quotes tab in `config/modules.ts`; opportunity-linked create with optional line item.
- Docs: [Mobile user guide](/user-guide/elosync-mobile), [product roadmap — Mobile](/getting-started/product-roadmap#elosync-mobile-tenant-app), [developer mobile guide](/developer-guide/mobile-app).

## EloSync Mobile — ToDos module (2026-08-26)

- **EloSync-Mobile:** **ToDos** list, search, create, view, edit, delete, mark complete (permission-gated). API client `lib/api/todos.ts` (`/todos` CRUD; complete via `status: completed`). Routes under `app/(app)/(tabs)/todos/`; ToDos tab in `config/modules.ts`.
- Docs: [Mobile user guide](/user-guide/elosync-mobile), [product roadmap — Mobile](/getting-started/product-roadmap#elosync-mobile-tenant-app), [developer mobile guide](/developer-guide/mobile-app).

## EloSync Mobile — Activities module (2026-08-26)

- **EloSync-Mobile:** **Activities** list, search, create, view, edit, delete, complete (permission-gated). API client `lib/api/activities.ts` (`/activities` CRUD + `complete`). Routes under `app/(app)/(tabs)/activities/`; Log tab; `RelatedEntityPickers` for contact/company/lead links.
- Docs: [Mobile user guide](/user-guide/elosync-mobile), [product roadmap — Mobile](/getting-started/product-roadmap#elosync-mobile-tenant-app), [developer mobile guide](/developer-guide/mobile-app).

## EloSync Mobile — Opportunities module (2026-08-26)

- **EloSync-Mobile:** **Opportunities** list, search, create, view, edit, delete (permission-gated). API client `lib/api/opportunities.ts` with `/opportunities` CRUD + `GET /opportunity-stages`. Routes under `app/(app)/(tabs)/opportunities/`; Pipeline tab in `config/modules.ts`.
- Docs: [Mobile user guide](/user-guide/elosync-mobile), [product roadmap — Mobile](/getting-started/product-roadmap#elosync-mobile-tenant-app), [developer mobile guide](/developer-guide/mobile-app).

## EloSync Mobile — Companies module (2026-08-26)

- **EloSync-Mobile:** **Companies** list, search, create, view, edit, delete (permission-gated). API client `lib/api/companies.ts` mirrors Contacts (`/companies` CRUD). Routes under `app/(app)/(tabs)/companies/`; registered in `config/modules.ts`.
- Docs: [Mobile user guide](/user-guide/elosync-mobile), [product roadmap — Mobile](/getting-started/product-roadmap#elosync-mobile-tenant-app), [developer mobile guide](/developer-guide/mobile-app).

## EloSync Mobile — Contacts module (2026-08-26)

- **EloSync-Mobile:** **Contacts** list, search, create, view, edit, delete (permission-gated). API client `lib/api/contacts.ts` mirrors Leads (`/contacts` CRUD). Routes under `app/(app)/(tabs)/contacts/`; registered in `config/modules.ts`.
- Docs: [Mobile user guide](/user-guide/elosync-mobile), [product roadmap — Mobile](/getting-started/product-roadmap#elosync-mobile-tenant-app), [developer mobile guide](/developer-guide/mobile-app).

## EloSync Mobile — Tasks module (2026-08-26)

- **EloSync-Mobile:** **Tasks** list, search, create, view, edit, delete, complete/reopen (permission-gated). API client `lib/api/tasks.ts` mirrors Leads (`/tasks` CRUD + `complete`/`reopen`). Routes under `app/(app)/(tabs)/tasks/`; registered in `config/modules.ts`.
- Docs: [Mobile user guide](/user-guide/elosync-mobile), [product roadmap — Mobile](/getting-started/product-roadmap#elosync-mobile-tenant-app), [developer mobile guide](/developer-guide/mobile-app).

## EloSync Mobile — platform shell + Leads module (2026-08-26)

- **EloSync-Mobile:** React Query provider, shared screen/list/form components, dynamic module nav (`config/modules.ts`), notifications tab, **Leads** list/search/create/view/edit/delete (permission-gated). Home dashboard links entitled modules.
- Docs: [Mobile user guide](/user-guide/elosync-mobile), [product roadmap — Mobile](/getting-started/product-roadmap#elosync-mobile-tenant-app), [developer mobile guide](/developer-guide/mobile-app).
- **elosync-website:** Roadmap entry for EloSync Mobile (in development).

## Laravel Horizon queue dashboard (2026-08-26)

- **EloSync-Backend:** Laravel Horizon at `/horizon` on the **central domain**, with the same role-only access as Pulse (**superadmin**, **developer**, **tester**). Central SPA users open Horizon via `GET /api/central/v1/horizon/enter` (signed session bridge). Production worker config in `config/horizon.php`: `supervisor-general` (`automations`, `whatsapp-inbound`, `whatsapp-outbound`, `webhooks`, `emails`, `lead-ingest`, `imports`, `default`; max **3** processes) and `supervisor-email-sync` (`email-sync`; max **1** process, 300s timeout). Scheduler runs `horizon:snapshot` every five minutes. Pest: `HorizonAccessTest`.
- **EloSync-Frontend:** Central **Horizon** link (Settings) opens the Horizon dashboard in a **new browser tab** and returns the Central SPA to the dashboard. Playwright: `e2e/tests/horizon/horizon.spec.ts` (`npm run test:e2e:horizon`).
- **Ops:** Replace Forge `queue:work` daemons with a single `php artisan horizon` daemon; deploy script uses `horizon:terminate` after `$ACTIVATE_RELEASE()` instead of `queue:restart`. Keep `pulse:check`, Nightwatch, and Reverb as separate processes.
- Docs: [Laravel Forge — Horizon](/deployment/laravel-forge#15-daemons-queue--reverb), [Installation — monitoring](/getting-started/installation#monitoring), [Central API](/api/central-v1).

## EloSync Mobile — EAS development builds (2026-08-26)

- **EloSync-Mobile:** `expo-dev-client`, `eas.json` profiles (`development`, `development-simulator`, `preview`, `production`), bundle ids `com.diligentcreators.elosync`, location/secure-store config plugins, npm scripts for EAS builds and `start:dev-client`. Replaces App Store Expo Go for SDK 57 device testing.
- Docs: [Mobile app developer guide](/developer-guide/mobile-app).

## EloSync Mobile — tenant auth scaffold (2026-08-25)

- **EloSync-Mobile:** New Expo app (`elosync-mobile`) with tenant-only auth: login (email/password/remember, optional workspace branding), forgot password (workspace + email), email verification gate, SecureStore session, dashboard + profile shell. API client targets `/api/tenant/v1` only.
- Docs: [Mobile app developer guide](/developer-guide/mobile-app).

## Ask EloSync — expanded AI provider catalog (2026-08-25)

- **EloSync-Backend:** Central and tenant AI settings support ten text providers (OpenAI, Anthropic, Gemini, OpenRouter, Groq, Mistral, DeepSeek, xAI, OpenAI-compatible, Ollama) via `App\Support\AiProviderCatalog`. Provider-aware defaults in `AiConfigResolver`, runtime key/URL injection for all Laravel AI drivers, and read-only catalog APIs `GET /system-settings/ai-providers` and `GET /settings/ai-providers`. OpenRouter and self-hosted providers accept custom model IDs; Ollama can omit an API key when a base URL is set. Catalog: `ai` **1.1.0 → 1.2.0**. Pest: `AiProviderCatalogTest`, extended `AiConfigResolverTest`, `AiTestConnectionTest`, `AiProvidersCatalogTest`.
- **EloSync-Frontend:** Settings → AI provider form loads the catalog API (fallback constants), shows base URL for self-hosted providers, and custom model inputs for OpenRouter/Ollama/OpenAI-compatible. Playwright: provider dropdown includes Gemini and OpenRouter.
- Docs: [Central settings](/user-guide/central-settings), [Tenant settings — AI](/user-guide/tenant-settings#ai-ai-assistant-module), [AI Assistant](/user-guide/ai-assistant), [deployment AI](/deployment/ai).

## Ask EloSync — workspace scope + clickable references (2026-08-25)

- **EloSync-Backend:** Ask EloSync now refuses obvious off-topic prompts (for example logo design) without calling the provider. Structured responses normalize reference aliases (`numeric_entity_id` / `relative_url` → `entity_id` / `url`), extract prose when models dump JSON into `answer`, and coerce string suggested actions into labeled objects. Workspace **AI instructions**, industry, and preferred language are injected into trusted chat context. System prompt **2026-08-25.1** tightens workspace-only scope and reference field names. Pest: `AiStructuredResponseNormalizerTest`, `AiWorkspaceScopeGuardTest`, `AiWorkspaceScopeTest`.
- **EloSync-Frontend:** `resolveAiReferenceHref` accepts `numeric_entity_id` and `relative_url` so invoice/lead/task citations render as in-app links.
- Docs: [AI Assistant user guide](/user-guide/ai-assistant).

## Central Pulse access (2026-08-25)

- **EloSync-Backend:** Laravel Pulse at `/pulse` is limited to central roles **superadmin**, **developer**, and **tester** (role-based, not Spatie permissions). Central SPA users open Pulse via `GET /api/central/v1/pulse/enter`, which returns a signed web URL that stores a short-lived session bridge. Pulse uses a dedicated cache store resolver so Laravel 13's `cache.serializable_classes = false` does not break nested `Collection` query caches. Pulse dashboard cards disable Livewire lazy loading so `wire:poll` live updates stay stable. Pulse is enabled by default in production (`config/pulse.php`). Pest: `PulseAccessTest`, `PulseCacheSerializationTest`.
- **EloSync-Frontend:** Central **Pulse** link (Settings) opens the full Laravel Pulse dashboard in a **new browser tab** and returns the Central SPA to the dashboard. Playwright: `e2e/tests/pulse/pulse.spec.ts` (`npm run test:e2e:pulse`).
- Docs: [Installation — monitoring](/getting-started/installation#monitoring), [Central API](/api/central-v1).

## Fix — manual lead create assigns to creator (2026-08-25)

- **EloSync-Backend:** `LeadService::create` now defaults `assigned_to` to the authenticated creator when omitted, matching Contacts, Opportunities, and Projects. Users without `leads.assign` still cannot assign to someone else on create, but their new lead is assigned to them so assignee-scoped lists include it. Inbound webhook/Meta ingest (no actor) is unchanged. Catalog: `leads` **1.3.0 → 1.3.1**. Pest: `LeadTest` creator-default coverage.
- **EloSync-Frontend:** Lead create form defaults assignee to the current user when the actor has `leads.assign`, and injects the signed-in user into assignee options when `users.list` is unavailable (same pattern as Projects).
- Docs: [Leads user guide](/user-guide/leads), [developer guide](/developer-guide/leads), [API](/api/tenant-v1-leads).

## International tax & withholding (2026-08-24)

- **EloSync-Backend:** Tenant **Tax types** catalog (`sales_tax`, `withholding` with payment in/out directions), starter GL accounts `1150` / `2150`, invoice/credit-note tax split to `2100`, `tax_type_id` on billing lines, withholding on customer payment post and expense pay (3-line journals), contact/vendor default withholding types. Catalog: `accounting` **1.7.0 → 1.7.2** (PATCH **1.7.2** fixes tax types list when `direction=asc|desc`), `invoices` **1.8.1**. Pest: `TaxTypeTest`, `PaymentWithholdingTest`, `ExpenseWithholdingTest`, updated invoice accounting tests.
- **EloSync-Frontend:** Tax types list/create/view/edit, billing line tax type picker, payment and expense pay withholding UI, contact/vendor default withholding, workspace tax country/registration in Settings → General. Payment and expense **view** pages show posted withholding. Playwright: `e2e/tests/accounting/tax-types.spec.ts`.
- Docs: [user guide](/user-guide/tax-types), [developer guide](/developer-guide/tax-types), [API](/api/tenant-v1-tax-types), [accounting overview](/user-guide/accounting-overview), [production readiness](/deployment/international-tax-production-readiness).

## Fix — workspace retention settings save (2026-08-24)

- **EloSync-Frontend:** Settings → General **Trash retention** and Settings → Team Chat **Message & file retention** now persist reliably — save payload compares against loaded API values (not only RHF `dirtyFields`), Select changes explicitly mark the form dirty, and the settings query cache updates from the PUT response so a stale refetch cannot revert the UI.
- **EloSync-Backend:** Pest coverage for `team-chat.retention_days` on `PUT /settings` (alongside existing `trash.retention_days` tests).

## Short Links UX — branded 404, vanity slugs, copy icons (2026-08-24)

- **EloSync-Backend:** Branded public 404 page (`resources/views/short-links/unavailable.blade.php`) with EloSync marketing CTAs when links are missing, paused, expired, or deleted. Optional custom vanity `code` on create (3–64 chars, reserved-slug validation). `short_links.code` widened to 64 chars. Catalog MINOR: `short-links` **1.1.0 → 1.2.0**. Pest: branded 404, custom slug, soft-delete redirect tests.
- **EloSync-Frontend:** `CopyableText` component; inline copy icon on list Short URL column and view. Optional **Custom slug** field on create with live preview. Playwright coverage extended.
- Docs: [user guide](/user-guide/short-links), [developer guide](/developer-guide/short-links), [API](/api/tenant-v1-short-links), [production readiness](/deployment/short-links-production-readiness).

## Platform polish lanes A, B, C (2026-08-23)

- **EloSync-Backend:** Expense / Help Desk / KB attachments; document polymorphic links; credit note & purchase order PDF + email; lead import retry guard; projects calendar projection; dashboard widget data; `local:seed-demo --full`; AI write tools + Opportunity Copilot API. Catalog MINOR/PATCH bumps across billing, expenses, help-desk, documents, knowledge-base, projects. Merged to `main` (PR #148).
- **EloSync-Frontend:** Workspace checklist card, Ask EloSync dashboard section, marketplace starter paths, attachment UI, billing email dialogs, Opportunity Copilot, dashboard widgets. E2e + TypeScript production fixes on `main` (PR #143 + follow-up).
- **EloSync-Docs:** API, user/developer guides, changelog; [production readiness audit](/deployment/platform-polish-a-b-c-production-readiness) (**Go** after joint migrate + smoke).
- **Verification:** Pest polish suite green on Backend `main`; Playwright module scripts (documents, expenses, AI, dashboard, help-desk) with cached demo login.

## Documents soft record links — A7 (2026-08-23)

- **EloSync-Backend:** `document_links` polymorphic pivot, `DocumentLink` model, `DocumentLinkService::sync` on create/update, `LinkableAsset` + `LinkableTask` validation rules, `links` on document API resources. Catalog MINOR: `documents` **1.1.0 → 1.3.0**. Pest: link sync, entitlement gating, forbidden link in `DocumentTest`.
- **EloSync-Frontend:** Related-record pickers on document create/edit (module + permission gated); **Related records** section on document view. Playwright: `documents.workflow.spec.ts`.
- Docs: [documents overview](/user-guide/documents-overview), [developer guide](/developer-guide/documents), [API](/api/tenant-v1-documents).

## Platform polish — rich demo, workspace checklist, marketplace starters (2026-08-23)

- **EloSync-Backend:** `local:seed-demo --full` installs `config/local-demo.php` → `demo_modules`, chains `LocalReportsDemoDataService` + `LocalDemoCrossModuleStoryService` (Companies/Contacts linked to Leads, sales→billing chain, Help Desk ticket linked to KB). `--full` defaults off.
- **EloSync-Backend:** Workspace onboarding checklist — `onboarding_checklist` tenant setting, `GET/PATCH /settings/onboarding`, auto-detect for timezone/branding/first lead, mail-test + marketplace visit timestamps. Pest: `WorkspaceOnboardingTest`.
- **EloSync-Frontend:** Dismissible `WorkspaceChecklistCard` on tenant dashboard (owner/admin). Dashboard marketplace upsell widgets when starter modules are missing; Marketplace **Starter paths** section (CRM / Billing / Operations slug bundles).
- **EloSync-Docs:** [Local demo data](/getting-started/local-demo-data) `--full` section; changelog note.

## Platform polish — Knowledge Base attachments + AI tools (2026-08-23)

- **EloSync-Backend (A5):** `knowledge_base_article_attachments` table, model/policy/resource, `KnowledgeBaseArticleService::attachFile` on create/update (multipart `attachment` field), `GET /knowledge-base/attachments/{uuid}/download`, workspace storage `usedBytes()` integration. Catalog MINOR: `knowledge-base` **1.0.0 → 1.1.0**. Pest: `KnowledgeBaseAttachmentTest`.
- **EloSync-Frontend (A5):** Attachment file input on article create/edit; download links on article view.
- **EloSync-Backend (C2):** New AI tools — write: `update_lead_status`, `log_activity` (pending confirmation); read: `get_help_desk_open_tickets`, `get_expense_pending_approval`. Opportunity Copilot endpoints (`/ai/opportunities/{id}/summarize`, `next-action`, `draft-follow-up`). Extended `AiWriteConfirmationTest` + `AiAuthorizationTest`.
- **EloSync-Frontend (C2):** `OpportunityAiCopilotSection` on opportunity view; Ask EloSync starter chips on tenant dashboard (module-entitled prompts); shared `ai-starter-prompts` for panel + dashboard.
- Docs: [AI tools developer guide](/developer-guide/ai-tools).

## Billing docs sync — overview + production readiness (2026-08-23)

- **EloSync-Docs:** User-guide overviews for [Invoices](/user-guide/invoices-overview), [Estimates](/user-guide/estimates-overview), and [Quotations](/user-guide/quotations-overview) now list shipped **Download PDF** + **Email customer** capabilities and catalog versions (**1.8.0** / **1.5.0** / **1.6.0**). Removed stale “e-mail delivery deferred” bullets.
- **EloSync-Docs:** [Invoices production readiness](/deployment/invoices-production-readiness) — customer email marked **Shipped** (1.8.0); API and user guide cross-links.

## Expense receipt attachments (2026-08-23)

- **EloSync-Backend:** `expense_attachments` table, `ExpenseAttachment` model/policy/resource, `ExpenseService::attachReceipt` on create/update (multipart `receipt` field), `GET /expenses/attachments/{uuid}/download`, workspace storage `usedBytes()` integration, POST twin for multipart update. Catalog MINOR: `expenses` **1.2.0 → 1.3.0**.
- **EloSync-Frontend:** Receipt file input on expense create/edit; download links on expense view. Pest: `ExpenseAttachmentTest`.
- **EloSync-Backend:** Help Desk ticket attachments — `help_desk_ticket_attachments`, attach on create (`attachment` field), download route, storage usage. Catalog MINOR: `help-desk` **1.1.0 → 1.2.0**.
- **EloSync-Frontend:** Attachment input on ticket create; download on ticket view. Pest: `HelpDeskAttachmentTest`.
- Docs: developer guides + API snippets for both modules (user guide deferred list updates).

## Branded custom domain — SSL pending status (2026-08-23)

- **EloSync-Backend:** Custom domains track `ssl_provisioned_at` and `hosting_status` (`dns_pending` / `ssl_pending` / `active`). DNS verify leaves SSL pending until operator marks provisioned (`POST /api/central/v1/tenants/{tenant}/branded-domain/mark-ssl-provisioned` or `php artisan branded:mark-ssl-provisioned {hostname}`). Email/deep links use custom host only when SSL is provisioned. Grandfather migration sets `ssl_provisioned_at` for existing verified custom domains.
- **EloSync-Frontend:** Settings → Domain shows **Pending SSL certificate** after DNS verify until hosting is active.
- Docs: Branded user/deployment/API/developer guides; Central API route table.

## Short Links module (2026-08-23)

- **EloSync-Backend:** New free Operations module `short-links` (catalog **1.0.0**, not default-included). CRUD API, click analytics, public redirect `GET /r/{uuid}`, async click recording job, Pest coverage.
- **EloSync-Frontend:** List/create/view/edit pages, KPI strip, analytics section, nav gated by module + `short-links.view`. Playwright `test:e2e:short-links`.
- Docs: [user guide](/user-guide/short-links), [developer guide](/developer-guide/short-links), [API](/api/tenant-v1-short-links).
- **Short Links 1.1.0:** Public URLs use 7-character codes on `SHORT_LINK_BASE_URL` (e.g. `https://go.elosync.com/r/abc1234`). Legacy UUID redirects remain supported. Catalog bump **1.0.0 → 1.1.0**.

## Connected workflow polish — payment receipts + Help Desk ↔ Knowledge Base (2026-08-23)

- **EloSync-Backend:** Posted payments — `GET /payments/{id}/pdf` (receipt PDF) and `POST /payments/{id}/email` (`payments.send`, throttled like invoices). `CustomerPaymentPdfService`, `CustomerPaymentEmailService`, `Emailed` timeline event. Catalog PATCH: `payments` **1.1.0 → 1.2.0**.
- **EloSync-Frontend:** Payment record page — **Download receipt** + **Email receipt** (shared billing email dialog); Playwright coverage in `payments.workflow.spec.ts`.
- **EloSync-Backend:** Soft Help Desk ↔ Knowledge Base M2M (`help_desk_ticket_knowledge_base_article` pivot, `LinkableKnowledgeBaseArticle`, `knowledge_base_article_ids` on create/update, `PUT /help-desk/{id}/articles`, `articles_synced` timeline). Catalog MINOR: `help-desk` **1.0.0 → 1.1.0**.
- **EloSync-Frontend:** KB article multi-select on Help Desk create/edit; **Related articles** on ticket view; **Linked tickets** on article view when Help Desk is entitled; Playwright in `help-desk.workflow.spec.ts`.
- Docs: payments + Help Desk + Knowledge Base user/dev/API/deployment guides; roadmap deferred lists updated.

## Connected workflow polish — document prefixes + billing email (2026-08-23)

- **EloSync-Frontend:** Settings → General → **Document number prefixes** for entitled modules (invoices, payments, credit notes, estimates, purchase orders, expenses, assets, Help Desk). Playwright: `tenant-settings.number-prefixes.spec.ts`, `billing/connected-workflow-polish.spec.ts`.
- **EloSync-Backend:** `POST /invoices|estimates|quotations/{id}/email` — email customers with optional PDF attachment (requires document already sent). Activity timeline `emailed` event; tenant email logs. Queued mailable stores PDF as base64 so the `emails` queue payload serializes correctly.
- Catalog MINOR: `invoices` **1.8.0**, `estimates` **1.5.0**, `quotations` **1.6.0**.
- Docs: user guides, API, developer guides, tenant settings.

## Marketing site runtime config (2026-08-23)

- **elosync-website:** API URL and marketing pixels (`NEXT_PUBLIC_*`) resolve from Forge `/config.js` (`window.env`) at runtime — same model as EloSync-Frontend. Local dev uses `.env.local` with `public/config.js` stub. CI no longer bakes pixel IDs into the static export.
- **Deploy:** Marketing Forge deploy script writes `config.js` from site `.env`; redeploy only (no CI rebuild) to change pixels or API URL.
- Docs: [Marketing pixels](/deployment/marketing-pixels), [Laravel Forge — Marketing](/deployment/laravel-forge#42-deploy-script-marketing).

## Entity search labels — name + company (2026-08-23)

- **EloSync-Frontend:** Shared `src/lib/entity-display.ts` helpers show **name — company** together in module search dropdowns (contacts, leads, opportunities, resellers), billing list Customer columns, invoice pickers, activity related columns, and record view cards — so duplicate person names are distinguishable by company.

## Marketing pixels scaffold (2026-08-22)

- **EloSync-Frontend:** `src/lib/marketing-pixels/` — optional env-gated GTM (existing), Meta Pixel, LinkedIn Insight Tag, and X Pixel; `initMarketingPixels()` + `MarketingPageView` for HashRouter SPA page views; Vitest coverage.
- **elosync-website:** `MarketingScripts` / `MarketingPageView` with `NEXT_PUBLIC_*` vars; client navigations push GTM virtual page views + Meta/X PageView.
- **Deploy:** Forge `config.js` keys `VITE_META_PIXEL_ID`, `VITE_LINKEDIN_PARTNER_ID`, `VITE_X_PIXEL_ID` (alongside `VITE_GTM_ID`). No prod IDs required until operators enable each vendor.
- Docs: [Marketing pixels](/deployment/marketing-pixels).

## Mermaid diagrams on docs site (2026-08-22)

- Enabled [vitepress-plugin-mermaid](https://github.com/emersonbottero/vitepress-plugin-mermaid) so fenced Mermaid blocks render as diagrams (not code fences) across Deployment, Developer Guide, and User Guide pages (e.g. [Laravel Forge](/deployment/laravel-forge) topology chart).
- Dependencies: `mermaid`, `vitepress-plugin-mermaid`. Redeploy Docs from `build-artifacts` after CI rebuilds.

## WhatsApp Cloud media (2026-08-22)

Catalog MINOR: **`whatsapp-cloud` 1.2.0 → 1.3.0**.

- Inbound image/document/audio/video: webhook captures Meta media id; `DownloadWhatsAppMediaJob` stores privately under `tenants/{id}/whatsapp/...` and counts toward Storage quota (soft Storage gate).
- Outbound media inside the 24h window: `POST /whatsapp/conversations/{id}/media`; download via `GET .../attachments/{id}`.
- SPA inbox: attach control + attachment download links.
- Pest: `WhatsAppMediaTest`.
- Production readiness: [WhatsApp Cloud production readiness](/deployment/whatsapp-cloud-production-readiness) — **Go** (inbound MIME/quota gates, attachment IDOR Pest, CatalogSeeder versions, Automation WA trigger e2e).

## WhatsApp Automation triggers (2026-08-22)

Catalog MINOR: **`automation` 1.0.0 → 1.1.0**, **`whatsapp-cloud` 1.1.0 → 1.2.0**.

- Trigger `whatsapp.message_received` (wired; requires `whatsapp-cloud`) via `WhatsAppMessageReceived` → `IntegrationEventDispatcher`.
- Action `send_whatsapp_template` (wired; requires `whatsapp-cloud`) — resolves conversation by `conversation_id` or `lead_id`.
- Pest: `WhatsAppAutomationTest`.

## WhatsApp Lead Source Driver (2026-08-22)

Catalog MINOR: **`whatsapp-cloud` 1.0.0 → 1.1.0**.

- Opt-in connection settings: `auto_create_leads` (default off) + `default_lead_source` (default `WhatsApp`).
- Inbound messages for unlinked conversations create/link Leads via `WhatsAppCloudLeadSourceDriver` (`source_reference = whatsapp_cloud`, `external_id = customer_wa_id`) when Leads is entitled.
- API: `PATCH /whatsapp/integrations`; SPA settings toggle on the WhatsApp page when Leads is installed.
- Pest: auto-create / duplicate link / Leads-not-entitled / settings update cases in `WhatsAppCloudModuleTest`.

## Custom Central path + failed-login alerts (2026-08-22)

- Per-install WHMCS-style Central SPA prefix: `VITE_CENTRAL_PATH_PREFIX` (SPA `config.js`) + matching API `CENTRAL_PATH_PREFIX` for password-reset / verify deep links. Default remains `central`. API stays `/api/central/v1`.
- Failed Central login (and lockout) emails go to the targeted admin and platform `support_email` (throttled for ordinary failures; lockouts always notify).

## Feedback detail page + Feature Board parked (2026-08-22)

- Tenant reporters get a dedicated feedback detail page (`/#/feedback/{uuid}`) with public comments, attachments, and a public status/module activity timeline (never internal notes or triage priority).
- My submissions in Give Feedback links to the detail page; status/public-reply email CTA deep-links to the same page.
- **Feature Board** (shared sanitized ideation across tenants) documented as **Parked** on the product roadmap — distinct from Give Feedback / Help Desk / Central triage; do not open raw cross-tenant feedback lists.
- Docs: Give Feedback user guide, Central Feedback System, Product Roadmap, this changelog.

## Notifications list and filters (2026-08-22)

- Bell dropdown shows **unread only** (up to 20); marking read removes the row so the next unread can fill in.
- Full page `/#/notifications` with status (all / unread / read) and date-from / date-to filters; Mark all read.
- API `GET /notifications` accepts `status`, `date_from`, `date_to`; list responses include standard pagination `meta`.
- Pest: `NotificationIndexFilterTest`. Docs: tenant notifications API + Tenant Application user guide.

## Accounting production readiness (2026-08-22)

Catalog PATCH: **`accounting` 1.6.0 → 1.6.1**, **`financial-reports` 1.1.0 → 1.1.1**.

- Invoice send/void: atomic with accrual journal post/void; period lock checked before status change; unpaid invoices without a JE can be repaired via send.
- Year-end close: zeros revenue/expense into Retained Earnings `3100` (multi-line), idempotent, period lock in the same transaction.
- Aged receivables: historical open balance as of date (payments/credits dated on or before `as_of`).
- Bank reconciliation: book balance as of statement date; excludes previously cleared lines; complete requires cleared = statement.
- GL CSV export: uncapped filtered stream; period unlock requires `accounting.void`; opening balances / bank rec SPA gated by `post` / `create`.

## Bank reconciliation and aged receivables (2026-08-22)

Catalog MINOR: **`accounting` 1.5.0 → 1.6.0**, **`financial-reports` 1.0.1 → 1.1.0**.

- Bank reconciliations API: start against cash/bank, clear lines, complete.
- Aged receivables report: `GET financial-reports/aged-receivables` (+ SPA report kind).

## Fiscal periods and year-end close (2026-08-22)

Catalog MINOR: **`accounting` 1.4.0 → 1.5.0**.

- Setting `fiscal_year_start_month` (1–12) under General.
- Accounting periods CRUD + lock/unlock; journal post/void blocked in locked periods.
- Year-end close posts net income into Retained Earnings `3100` and locks the FY period.
- Balance Sheet Net Income uses fiscal YTD.

## Chart hierarchy, headers, opening trial balance (2026-08-22)

Catalog MINOR: **`accounting` 1.3.0 → 1.4.0**.

- Accounts: `is_header` (non-postable), parent account on create/edit UI; starter CoA adds Tax Payable `2100` and Retained Earnings `3100`; existing workspaces get missing system accounts via `ensureMissingSystemAccounts`.
- Opening balances: `POST /accounts/opening-balances` posts a balanced multi-line journal; SPA `/accounts/opening-balances`.
- Header accounts rejected on journal lines.

## Accrual invoice and credit-note journals (2026-08-22)

Catalog MINOR: **`accounting` 1.2.1 → 1.3.0**. Soft optional deps: invoices → accounting, credit-notes → accounting.

- Invoice **send**: when Accounting entitled, posts Dr AR `1100` / Cr Sales Revenue `4000` for invoice total; stores `journal_entry_id`; cancel voids the JE.
- Credit note **apply**: posts Dr Revenue / Cr AR for credit total; stores `journal_entry_id` (applied remains irreversible).
- Payment post still Dr cash / Cr AR (settles receivable booked on send).
- No historical backfill for invoices issued before entitlement.
- Pest: `CustomerInvoiceAccountingTest`, `CustomerCreditNoteAccountingTest`.

## Accountant format presentation + CSV export (2026-08-22)

Catalog PATCH: **`accounting` 1.2.0 → 1.2.1**, **`financial-reports` 1.0.0 → 1.0.1**.

- Journals: classic Account / Debit / Credit / Memo grid on create/edit/view; list Amount column; currency formatting with blank zero Dr/Cr cells.
- General Ledger: currency columns, journal deep links, **Export CSV**.
- Financial Reports: currency formatting, classic two-pane Balance Sheet with Assets = L+E check, report chrome; **Export CSV** for TB / P&amp;L / BS.
- API: `GET general-ledger/export`, `GET financial-reports/{trial-balance|profit-and-loss|balance-sheet}/export` (streamed CSV).
- Pest: FinancialReportTest export cases.

## Account set balance / opening adjust (2026-08-21)

Catalog MINOR: **`accounting` 1.1.0 → 1.2.0**.

- Cash/bank **Set balance**: enter target + date; system posts delta journal (`ADJ-`) via `CashMovementJournalService`; default offset Owner Equity `3000`.
- First-class `account_balance_adjustments` (voidable history); never edits a stored balance column.
- API: `POST /accounts/{account}/balance-adjustments`, list/show/void under `/account-balance-adjustments`.
- SPA: account view Set balance dialog + Balance adjustments list/void.
- Pest: `AccountBalanceAdjustmentTest`.
- Docs: Accounting user / overview / API / developer guides; this changelog.

## Cash & bank money movements (2026-08-21)

Catalog MINOR bumps: **`accounting` 1.0.0 → 1.1.0**, **`payments` 1.0.1 → 1.1.0**, **`expenses` 1.1.0 → 1.2.0**. Soft optional deps: payments → accounting, expenses → accounting.

- Accounts: `is_cash_bank` (asset only; starter Cash `1000` flagged), current **balance** on list/show, filter `?is_cash_bank=1`.
- Shared `CashMovementJournalService` — create+post / void two-line journals.
- Payments: `deposit_account_id` + auto JE on post (Dr deposit / Cr AR); void voids JE. SPA **Deposit to** picker when Accounting installed.
- Expenses: on pay, `paid_from_account_id` (required with Accounting) + optional `expense_account_id` (default `6000`); JE Dr expense / Cr paid-from. SPA Mark as paid dialog.
- Account transfers (`TRF-`): Finance → Transfers; create posts Dr to / Cr from; void reverses. API `/account-transfers`.
- Pest: `CashBankAccountTest`, `AccountTransferTest`, `CustomerPaymentAccountingTest`, `ExpenseAccountingTest`. Playwright accounting suites include Transfers smoke.
- Docs: Accounting / Payments / Expenses user + API + developer guides; this changelog.

## AI tools depth + Ask EloSync starters (2026-08-21)

Catalog MINOR: **`ai` 1.0.1 → 1.1.0**.

- Read tools: Projects (`search_projects`, `get_project`, `get_overdue_projects`), Opportunities (`search_opportunities`, `get_pipeline_summary`), Invoices (`get_overdue_invoices`, `get_invoice_balance_summary`); tool rows include numeric `id` + `uuid`.
- `ProjectService` list supports `overdue=true` (planned/active/on_hold with `ends_on` before workspace-local today).
- Ask EloSync empty-state starter chips (module **and** view-permission gated); citation hrefs allowlisted via `isSafeRedirectPath` and suppressed for unentitled modules.
- Pest: `tests/Feature/Tenant/Ai/AiReadToolsTest.php` (positive `availableFor` + project module install); Vitest `src/lib/ai-reference-href.test.ts`; Playwright starter chip click.
- Production readiness: [AI Assistant](/deployment/ai-production-readiness) — **Go** (R5/L1–L3 closed).
- Docs: [AI tools](/developer-guide/ai-tools), [User guide](/user-guide/ai-assistant), [Tenant AI API](/api/tenant-v1-ai).

## Tasks assignee picker ignores lead-exclude flag (2026-08-21)

- Task create/edit/view assignee pickers no longer hide users flagged **Exclude from lead assignment** (or workspace owners). That flag remains leads-only.
- SPA: `filterTaskAssigneeOptions` (suspended only); Vitest `src/lib/task-assignees.test.ts`.
- Docs: [Tasks user guide](/user-guide/tasks#assignment), [Tasks developer guide](/developer-guide/tasks), [API](/api/tenant-v1-tasks).

## Tenant API & Webhooks (2026-08-21)

Platform Settings → **Developers** (permission `settings.manage_developers`):

- Integration API tokens: Sanctum PATs (`es_…`, shown once) for `/api/tenant/v1`; create / list / rotate / revoke.
- Outbound event webhooks: subscribe to CRM/Sales/Meeting/Invoice events; signed envelope; delivery ledger; Send test; SSRF-safe POSTs on queue `webhooks`.
- Shared `SignedOutboundHttpClient`; Automation webhook action reuses it (body-only HMAC kept for BC).
- Pest: `tests/Feature/Tenant/Developers/*`, `tests/Unit/Http/SignedOutboundHttpClientTest.php`.
- Playwright: `e2e/tests/settings/tenant-settings.developers.spec.ts` (full one-login workflow; `npm run test:e2e:developers`).
- Docs: [User guide](/user-guide/tenant-settings#developers), [Developer guide](/developer-guide/tenant-api-webhooks), [API](/api/tenant-v1-developers), [Production readiness](/deployment/tenant-api-webhooks-production-readiness) — **Go** (migrate-first).

## AI Test connection empty model fallback (2026-08-21)

- Central/Tenant Test AI no longer sends OpenAI an empty model when Default model is blank; resolver falls back to `gpt-4o-mini` / `gpt-4o`.
- SPA test payloads omit blank provider/model fields.
- Central (and tenant BYOK) Settings → AI: Default / Fast / Advanced models are searchable dropdowns scoped to the selected provider; switching provider resets incompatible models to suggested defaults.

## AI Test connection agent API fix (2026-08-21)

- Fixed Central/Tenant **Test AI connection** calling non-existent `Ai::text()` (laravel/ai v0.10 uses agents). Now uses `AiConnectionTestAgent::prompt()`.
- Pest: `tests/Feature/AiTestConnectionTest.php`.

## AI Assistant production readiness 1.0.1 (2026-08-21)

Catalog PATCH: **`ai` 1.0.0 → 1.0.1**.

- Credit integrity: wallet `lockForUpdate` on burn/grant/rollover; pre-provider credit ceiling + agent `maxTokens` cap; `ensurePeriod()` on chat, Lead Copilot, and credits summary.
- RBAC: Settings AI update/test require `ai.manage`; SPA AI tab gated by module + `ai.manage`.
- Rate limit: `throttle:ai` (30/min) on message send and Lead Copilot routes.
- Production readiness: [AI Assistant](/deployment/ai-production-readiness) — **Go**.

## AI Assistant platform foundation (2026-08-21)

Catalog: billable **`ai`** module v1.0.0 plus prepaid packs `ai-credits-1k`, `ai-credits-5k`, `ai-credits-20k` (depend on `ai`).

- Tenant API: conversations, messages, credit wallet, Lead Copilot, pending write confirmation (`ai.use`, `ai.confirm`, `ai.manage`).
- Platform billing: dual-balance wallet (included monthly + prepaid packs), prorated activation grant, rollover command `ai:rollover-monthly-credits`, HTTP 402 when credits exhausted.
- BYOK + Central provider resolution via `AiConfigResolver`; API keys masked in settings responses.
- Pest: `tests/Feature/Tenant/Ai/*`, `tests/Unit/AI/AiConfigResolverTest.php`.
- Playwright: `npm run test:e2e:ai` — one demo login session covering AI entitlement, Settings → AI validation/save, Ask EloSync send (graceful provider errors), and Lead Copilot summarize.
- Docs: [AI platform](/architecture/ai-platform), [AI tools](/developer-guide/ai-tools), [AI credits](/developer-guide/ai-credits), [Tenant AI API](/api/tenant-v1-ai), [User guide](/user-guide/ai-assistant), [AI deployment](/deployment/ai).

## Form 422 validation visibility (all tenant modules) (2026-08-20)

- Server validation errors (HTTP 422) now always toast the first API message and map onto react-hook-form fields via shared `applyServerValidationErrors` (tenant CRUD forms plus auth, settings, email, users, and related dialogs).
- Assignee pickers filter ineligible users (workspace owners / excluded assignees) and show `assigned_to` field errors; quotation/estimate opportunity auto-fill only copies eligible assignees (fixes silent create failures).
- Vitest covers the shared helper; Playwright dismisses multi-unread announcement inboxes so create actions stay clickable on the shared demo workspace.

## Branded PDF long line-body pagination (2026-08-20)

Catalog PATCH bumps (old → new): **quotations 1.5.1 → 1.5.2**, **estimates 1.4.1 → 1.4.2**, **invoices 1.7.1 → 1.7.2**.

- Dompdf no longer clips long line-item body HTML off-page. Each pricing row stays in a short table; line body is a block-level `.line-body` below so multi-page scope text paginates.
- Same layout fix on quotation, estimate, and invoice PDF Blade templates.
- Pest: long quotation line body asserts more than two `/Type /Page` objects.

## Branded PDF long-notes pagination (2026-08-20)

Catalog PATCH bumps (old → new): **quotations 1.5.0 → 1.5.1**, **estimates 1.4.0 → 1.4.1**, **invoices 1.7.0 → 1.7.1**.

- Dompdf no longer clips long Notes / Terms & Conditions to ~2 pages. Totals stay in a short right-aligned block; memo HTML is rendered as full-width blocks below so multi-page content paginates.
- Same layout fix on quotation, estimate, and invoice PDF Blade templates.
- Pest: long quotation notes assert end-marker text is present and the PDF has more than two `/Type /Page` objects.

## Dedicated record pages UX — production Go (2026-08-20)

- Production readiness: [Dedicated record pages UX](/deployment/dedicated-record-pages-production-readiness) — **Go** (form validation visibility + Playwright hardeners remediated; migrate-first).
- Required-field errors now surface on floating inputs for Employees, Payroll profiles, and Reseller commission rates.
- Playwright: shared-demo authz skips, settings load retry, email empty-state / opt-in IMAP, team-chat settings save/delete hardeners, journal search after create.

## Floating labels, search clear, semantic status badges (2026-08-20)

- Form text fields use **floating labels** (`FloatingInput` / `FloatingTextarea`) on tenant create/edit pages.
- Module list search (`Ctrl/⌘+F`) no longer shows two clear (X) icons — native browser clear is hidden; only the app clear button remains.
- Status badges use semantic colors (paid/posted/accepted → green, unpaid/partial/pending → amber, sent → sky, cancelled/void → red) instead of the tenant brand primary for every “positive” status.

## Local demo login + shared Playwright tenant (2026-08-20)

- Local Vite prefills `/central/login` with `superadmin@saas.com` / `password` and `/login` with `demo@demo.com` / `password` (dev builds only).
- `php artisan migrate:fresh --seed` (`APP_ENV=local`) also runs `local:seed-demo` and creates the **demo-crm** workspace owned by `demo@demo.com`.
- Playwright tenant suites sign in to that shared demo workspace via `E2E_DEMO_*` (see Frontend `.env.e2e.example`).
- Docs: [Installation](/getting-started/installation), [Local Demo Data](/getting-started/local-demo-data).

## Dedicated record pages UX (all tenant CRUD modules) (2026-08-20)

Catalog MINOR bumps (old → new): **leads 1.2.1 → 1.3.0**, **tasks 1.2.0 → 1.3.0**, **invoices 1.6.1 → 1.7.0**, **payments 1.0.1 → 1.1.0**, **quotations 1.4.1 → 1.5.0**, **estimates 1.3.3 → 1.4.0**, **contracts 1.2.1 → 1.3.0**, **products 1.2.0 → 1.3.0**, **expenses 1.1.0 → 1.2.0**, **documents 1.1.0 → 1.2.0**, **opportunities 1.1.1 → 1.2.0**, **todos 1.1.1 → 1.2.0**, **attendance 1.0.1 → 1.1.0**, and **1.0.0 → 1.1.0** for remaining migrated modules (companies, contacts, credit-notes, purchase-orders, projects, meetings, activities, announcements, knowledge-base, help-desk, assets, warehouses, inventory, vendors, employees, departments, leave-management, payroll, accounting, resellers, reseller-payouts).

- Tenant CRUD uses **list + dedicated create/view/edit pages** with stacked cards (`RecordPage` / `RecordSection` / `FormSubmitSplit`). Dialogs remain only for secondary flows (confirm, import, tags/categories).
- Create/edit forms use **separate submit buttons** (no dropdown): **Create** (return to list) and **Create & View**; edit uses **Save**, **Save & View**, and **Save & return to list**. Invoices add **Create & Send** / **Save & Send**; payments add **Post** (save then post).
- Old query deep links (`/invoices?invoice=12`) **redirect** to `/invoices/12`. List **filters** such as `/payments?invoice=` and `/credit-notes?invoice=` are unchanged.
- Notification hrefs and backend task/lead route resolvers emit path URLs (`/tasks/:id`, `/leads/:id`).
- Blueprint: mirror **Leads** pages — [Module Development](/developer-guide/module-development), [Shared Layout](/developer-guide/shared-layout).

## Dedicated record pages: Products, Vendors, HR modules (2026-08-20)

- Products, Vendors, Employees, Departments, Leave requests, and Attendance now use dedicated create, view, and edit pages (same pattern as Expenses) instead of form dialogs and detail sheets. Product categories, leave types, and leave review stay as dialogs.
- Vendor assignment notifications deep-link to `/vendors/:id`. Query-param list redirects (`?product=`, `?vendor=`, `?employee=`, `?department=`, `?request=`, `?record=`) still land on the record page.
- Docs: [Products](/user-guide/products), [Vendors](/user-guide/vendors), [Employees](/user-guide/employees), [Departments](/user-guide/departments), [Leave Management](/user-guide/leave-management), [Attendance](/user-guide/attendance).

## Dedicated record pages for operations modules (2026-08-20)

- Announcements, Knowledge Base, Help Desk, Documents, Assets, and Warehouses now use dedicated create, view, and edit pages (same pattern as Expenses) instead of form dialogs and detail sheets. Category dialogs stay as secondary flows.
- Notification deep links go to `/announcements/:id`, `/help-desk/:id`, and `/assets/:id`. Query-param list redirects (`?announcement=`, `?ticket=`, `?article=`, `?document=`, `?asset=`, `?warehouse=`) still land on the record page.
- Docs: [Announcements](/user-guide/announcements), [Knowledge Base](/user-guide/knowledge-base), [Help Desk](/user-guide/help-desk), [Documents](/user-guide/documents), [Assets](/user-guide/assets), [Warehouses](/user-guide/warehouses).

## Sales document convert integrity hardening (2026-08-19)

Catalog versions: **quotations 1.4.1**, **contracts 1.2.1**, **estimates 1.3.3**, **invoices 1.6.1**.

- Quote/estimate convert uses row locks (`lockForUpdate`) so concurrent converts cannot double-bill.
- Unique nullable `customer_invoices.estimate_id` enforces one-shot estimate convert at the database.
- Estimate convert soft-checks Invoices entitlement (same pattern as quotes/contracts).
- Soft-deleted invoices still block one-shot convert; API errors tell operators to restore or permanently delete.
- Contract progress billing: second and later invoices require `acknowledge_repeat_billing=true` (SPA confirm sends it).
- Go-live: [Sales document convert production readiness](/deployment/sales-document-convert-production-readiness) — **Go**.

## Invoices: auto-fill next recurring date from frequency (2026-08-19)

- Turning on **Recurring invoice** (or changing weekly / monthly / quarterly / semi-annually / yearly) fills **Next invoice date** one period after the issue date (or today). The date stays editable.
- Docs: [Invoices user guide](/user-guide/invoices).

## Sales documents: convert quotations and contracts to invoices (2026-08-18)

Catalog versions: **quotations 1.4.0**, **contracts 1.2.0**, **invoices 1.6.0**, **estimates 1.3.2**.

- **Quotations:** one-shot **Convert to invoice** (sent or accepted) when Invoices is installed. Copies lines, links `quotation_id`, auto-accepts if sent, then hides convert. Soft Invoices entitlement (like PO → expense) — not a Marketplace hard dependency.
- **Contracts:** repeatable **Create invoice** from **Active** contracts. Copies linked quotation lines, or a single line from contract `value`. Sets `customer_invoices.contract_id`. Warns if the linked quotation already has an invoice; the API still allows more contract invoices.
- **Estimates:** convert stays one-shot. Blocked with 422 if the linked quotation is already invoiced (quote convert, prior estimate convert, or a contract invoice that copied `quotation_id`).
- Permissions: `quotations.convert` and `contracts.convert` (admin/manager). `customer_invoices.quotation_id` is **not** unique.
- Docs: [Quotations](/user-guide/quotations), [Contracts](/user-guide/contracts), [Estimates](/user-guide/estimates), [Invoices](/user-guide/invoices); matching API + developer guides; [Module Dependencies](/architecture/module-dependencies).

## Contracts: opportunity auto-fill and rich HTML memos (2026-08-18)

Catalog version: **contracts 1.1.0**.

- Creating a contract: selecting an **Opportunity** auto-fills title (when empty), party name (from contact or company), value, currency, and assignee when those are set on the opportunity.
- **Linked quotation:** auto-selected only when that opportunity has exactly one quotation; with multiple quotations, leave unset for manual choice.
- New **description** field plus existing **notes** use TipTap rich HTML (headings, lists, bold/italic/underline), sanitized on save and display. Timeline comments stay plain text.
- Docs: [Contracts user guide](/user-guide/contracts), [Contracts API](/api/tenant-v1-contracts), [Contracts developer guide](/developer-guide/contracts). Go-live: [Contracts 1.1.0 production readiness](/deployment/contracts-production-readiness) — **Go** (migrate-first).

## Products: auto-generated SKU (2026-08-18)

Catalog version: **products 1.2.0**.

- Creating a product auto-fills the next SKU (`SKU-00001` style). You can override it or click **Generate SKU** to refresh.
- API: `sku` is optional on create; omit/blank to auto-assign. `GET /products/next-sku` returns the preview. Optional tenant setting `products_sku_prefix`.
- Docs: [Products user guide](/user-guide/products), [Products API](/api/tenant-v1-products), [Products developer guide](/developer-guide/products).

## Billing product line picker — production ready (2026-08-18)

Catalog versions: **products 1.1.1**, **quotations 1.3.1**, **estimates 1.3.1**, **invoices 1.5.1**.

- Hardened `LinkableProduct`: requires `products.view` (or superadmin), rejects soft-deleted and inactive products.
- `DocumentHtmlSanitizer` strips inline `style` and neutralizes `data:` / `javascript:` hrefs.
- Billing line picker uses server-side product search with `status=active` (SPA).
- Pest coverage for estimate/invoice entitlement reject, convert + recurring `product_id`, sanitizer cases.
- Playwright: clear product without wiping edited name; picker hidden without Products.
- Canonical audit: [Billing product line picker production readiness](/deployment/billing-product-line-picker-production-readiness) — **Go** (migrate-first).

## Billing product line picker — production readiness draft (2026-08-18)

- Canonical go-live audit draft (superseded by **Go** note above).
- `database.md` quotation / estimate / invoice line schemas updated for `name` / `body` / optional `product_id`.

## Billing documents: product line picker (2026-08-18)

Catalog versions: **quotations 1.3.0**, **estimates 1.3.0**, **invoices 1.5.0**.

- Optional **product** on quotation, estimate, and invoice lines (when Products is installed).
- Selecting a product in the form auto-fills **name**, rich **details** (from product description), and **unit price**; you can still edit those fields afterward.
- Clearing the product link does not wipe edited line text. The API stores the client-sent values plus optional `product_id` (no server-side re-copy from the product catalog on save).
- Docs: [Quotations](/user-guide/quotations), [Estimates](/user-guide/estimates), [Invoices](/user-guide/invoices); matching API + developer guides.

## Products: rich HTML description (2026-08-18)

Catalog version: **products 1.1.0**.

- Product **description** uses TipTap rich HTML (headings, lists, bold/italic/underline), sanitized on save and display.
- Docs: [Products user guide](/user-guide/products), [Products API](/api/tenant-v1-products), [Products developer guide](/developer-guide/products).

## Billing documents: HTML line details & terms (2026-08-18)

Catalog versions: **quotations 1.2.0**, **estimates 1.2.0**, **invoices 1.4.0**.

- Line **body** uses the same TipTap rich HTML editor as document notes (headings, lists, bold/italic/underline).
- New document field **Terms & conditions** (HTML) on quotations, estimates, and invoices — shown on detail overview and branded PDFs under Notes.
- Server sanitizes notes, terms, and line bodies on save; PDFs render sanitized HTML for line details and terms.
- Docs: [Quotations](/user-guide/quotations), [Estimates](/user-guide/estimates), [Invoices](/user-guide/invoices); API + developer guides.

## Estimate create: opportunity auto-fill and quotation pick (2026-08-18)

- Creating an estimate: selecting an **Opportunity** auto-fills Contact, Company, and Assignee when set on the opportunity.
- **Linked quotation:** auto-selected only when that opportunity has exactly one quotation; with multiple quotations, leave unset for manual choice.
- Docs: [Estimates user guide](/user-guide/estimates).

## Quotation create: auto-fill from opportunity (2026-08-18)

- Creating a quotation: selecting an **Opportunity** auto-fills Contact, Company, and Assignee when those fields are set on the opportunity (still editable afterward).
- Docs: [Quotations user guide](/user-guide/quotations).

## Billing documents: line name/body, shared discounts, rich notes, PDFs (2026-08-18)

Catalog versions: **quotations 1.1.0**, **estimates 1.1.0**, **invoices 1.3.0**.

- Line items use short **name** (required) plus optional long **body** under the row (UI + PDF). Former `description` column renamed.
- Shared document `line_discount_type` (`none` \| `percent` \| `fixed`) applies to every line; each line has only `discount_value`. `discount_total` is the sum of line discounts (no separate document-level discount amount). Tax after discounts; `total = subtotal − discount_total + tax_total`.
- Rich HTML notes (headings, lists, bold/italic/underline) on document memos via TipTap; sanitized on display and PDF.
- Downloadable branded PDFs for quotations and estimates (same branding as invoices).
- Invoice PDF: discount rows, payments received table for posted allocations, PARTIAL status chip when partially paid.
- UI: line grid Name | Qty | Unit price | Discount | Tax | Total + body; shared totals panel (subtotal / discount / tax / total; invoices also paid / credits / balance). Invoice list/detail shows **Partial** badge when unpaid with `amount_paid > 0` and `balance_due > 0` (DB status stays `unpaid`).
- Docs: [Quotations user guide](/user-guide/quotations), [Estimates user guide](/user-guide/estimates), [Invoices user guide](/user-guide/invoices); [Quotations API](/api/tenant-v1-quotations), [Estimates API](/api/tenant-v1-estimates), [Invoices API](/api/tenant-v1-invoices); [Quotations developer guide](/developer-guide/quotations), [Estimates developer guide](/developer-guide/estimates), [Invoices developer guide](/developer-guide/invoices).

## Payments allocation picker UX (2026-08-17)

Catalog version: **payments 1.0.1** (PATCH — allocation picker labels + auto-fill).

- Create/edit payment: invoice allocation options show **contact · company · invoice number — balance due**.
- Search allocations by contact name, company name, or invoice number.
- Selecting an invoice auto-fills Contact, Company, and Assignee from that invoice when those fields exist (still editable afterward).
- Docs: [Payments user guide](/user-guide/payments), [Payments developer guide](/developer-guide/payments).

## Module notes and activity newest-first (2026-08-17)

- Show payloads for Leads, Tasks, and other modules with notes/comments and domain activity history return those collections **newest-first** (`created_at`, then `id`).
- Aligns detail-sheet tabs with existing `GET …/timeline` ordering (and Reseller, which already used `latest()`).
- Feedback ticket comments remain oldest-first (conversation thread).
- Playwright: Leads/Tasks detail flows assert newest note/comment first; Lead Import e2e enables the free **Storage** module before CSV upload.
- **Audit residuals remediated:** broader Pest coverage (Contact/Company/Opportunity + all-model relation dataset), API show contract documented newest-first, composite indexes on `*_notes` / lead assignment histories for DESC order (no hard embed limit).
- Production readiness: [Newest-first notes & activity](/deployment/newest-first-notes-activity-production-readiness) — **Go** (L1–L3 remediated).

## Founding Beta invites (2026-08-17)

- Central **Beta Applications** can accept an applicant and send, copy, or resend a time-limited workspace registration invite.
- Accepted applicants register with `invite_token` while public registration remains disabled; tokens are hashed, single-use (via `activated_at`), expiry-checked, and tied to the application email. After activation the hash is retained so the same link shows “already activated”.
- The public beta page can self-resend an eligible invite without revealing whether an application exists.
- General settings add `founding_beta_enabled`, `founding_beta_apply_url`, and `founding_beta_invite_ttl_days`; public bootstrap exposes these non-secret values for registration-closed CTA behavior.
- Playwright: `npm run test:e2e:beta-applications` — one Central admin session covering settings validation, registration-closed CTA, invite issue, invite register validation/activation, and expired + Central resend.
- Production readiness: [Founding Beta invite](/deployment/founding-beta-invite-production-readiness) — **Go** (H1–H3 / M2 / M4 / L1 / L5 remediated).

## Tenant Impersonation history and Audit Logs (2026-08-17)

Central tenant details now surfaces real history instead of empty placeholders:

- **Impersonation** tab: `GET /tenants/{tenant}/impersonation-sessions` (`impersonation.list`) — reason, admin, start/end, duration; **Active** / **Ended** / **Expired** status from `is_active` / `is_expired`.
- **Audit Logs** tab: `GET /tenants/{tenant}/audit-logs` (`tenants.read`) — platform `activity_log` rows for the workspace; list **`properties` allowlisted** (reason, session ids, duration, tenant/actor/ip) with `before` / `after` blobs omitted from API responses.
- Frontend: Central resume after end (`resumeToken` in `sessionStorage` + `skipSessionExpiry` on end); **Impersonation** and **Audit Logs** tabs permission-gated with restricted empty states; **ErrorState** + retry on failed fetches.
- Backend: `ImpersonationSession::isActive()` / `isExpired()` honour `expires_at`; MySQL virtual column + index on `activity_log.properties->tenant_id` for tenant audit list filters.
- Production-readiness residuals **M1 / L1 / L2 / L3 remediated** — [Tenant Audit & Impersonation History](/deployment/tenant-audit-impersonation-production-readiness) — **Go**.

## Central defaults: SalesOS → EloSync (2026-08-17)

- Central `SystemSettingsSeeder` `app_name` / `company_name` defaults are **EloSync** (were still `SalesOS`).
- Idempotent migration renames leftover `SaleOS` / `SalesOS` values only; custom Central branding is unchanged.
- `config('app.name')` fallback is `EloSync` when `APP_NAME` is unset.

## Press-kit brand defaults (2026-08-17)

Platform shell, favicon, web push chrome, and non-Branded email headers use the marketing press-kit **App Store light** icon (`/brand/elosync-app-icon-light.png`) when no Central/tenant branding upload is set. Custom logo/favicon uploads still override. `WEBPUSH_ICON` / `WEBPUSH_BADGE` / `BRAND_DEFAULT_ICON` default to that path relative to `FRONTEND_URL`.

## Documents module 1.1.0 (2026-08-17)

Catalog version: **documents 1.1.0** (MINOR — bulk soft delete + bulk force delete + uploader ownership).

- `POST /documents/bulk-delete` (`documents.delete`) and `POST /documents/bulk-force-delete` (`documents.force.delete`); max 100 ids; returns `processed` / `failed`.
- Force delete (single + bulk) requires the document to already be soft-deleted (Assets parity).
- **Ownership:** delete / force delete only for the uploader (`created_by`) or workspace owner (`superadmin`); permission alone is not enough for another user’s file.
- SPA: row selection on Active / Deleted-only lists with bulk Delete and Delete permanently toolbar actions (selection limited to deletable rows).
- Docs: user / API / developer / deploy notes; production readiness remains Go.

## Documents module 1.0.1 (2026-08-17)

Catalog version: **documents 1.0.1** (PATCH — production-readiness remediations).

- Restore re-checks Storage quota; multipart file replace via `POST /documents/{id}`.
- Soft-deleted documents join workspace trash retention (`TrashPurgeRegistry` + `trash:purge-expired`); `forceDeleting` removes disk objects (API + purge).
- Platform audit: `document_restored`, `document_force_deleted` (plus existing create/update/delete).
- Canonical go-live: [Documents production readiness](/deployment/documents-production-readiness) — **Go**.

## Documents module 1.0.0 (2026-08-16)

Catalog version: **documents 1.0.0** (new free Operations Marketplace opt-in; `is_default_included = false`, `is_billable = false`; **hard** dependency on Storage).

- Flat internal document library: upload, categorize, download, soft delete / restore / force delete.
- Categories are flat (no nested folders); soft/force delete blocked while documents still reference the category.
- Uploads via `FileUploadService`; `WorkspaceStorageService::usedBytes()` includes active `documents.size_bytes` (soft-deleted excluded).
- Permissions: `documents.view|create|update|delete|restore|force.delete` — admin defaults exclude force.delete; manager = view/create/update; staff = view.
- To make billable later: Central → Modules → Documents → set `is_billable` + prices (existing Update Module API; no new Central UI).
- Deferred: soft record links, nested folders, versioning, preview, dashboard widget, Automation triggers.
- Docs: [overview](/user-guide/documents-overview), [user](/user-guide/documents), [developer](/developer-guide/documents), [API](/api/tenant-v1-documents), [deployment](/deployment/documents), [production readiness](/deployment/documents-production-readiness), [roadmap](/getting-started/product-roadmap)

## Product roadmap — Future Expansion tiers (2026-08-16)

Documentation + marketing alignment (no new Marketplace SKU).

- [Product Roadmap](/getting-started/product-roadmap) **Future Expansion** rewritten into **Near-term** (Documents → API & Webhooks → on-demand Customer Portal / Recruitment; WhatsApp post-MVP polish), **Parked** (marketing campaigns, portals/finance depth, AI planning, report builder), and **Out of active scope** (Manufacturing, QA, POS, E-Commerce) unless tenant demand forces them.
- Founding Beta roadmap relationship and Getting Started index updated for Business Operating System framing (not an open-ended ERP ladder).
- Marketing site roadmap / marketplace placeholders aligned: next focus **Documents**; POS and email-campaign cards removed from “planned” marketplace teasers.

## Assets module 1.0.0 (2026-08-16)

Catalog version: **assets 1.0.0** (new free Operations Marketplace opt-in; `is_default_included = false`, `is_billable = false`; **no** hard module dependencies).

- Equipment / fixed-asset register: auto-number (`AST-`), status, category, identity + purchase/warranty fields, free-text location, assignment, notes/timeline.
- Soft optional Vendor / Employee links (`LinkableVendor`, `LinkableEmployee`).
- Assignee eligibility matches CRM lead pool (owners excluded for explicit assign; create still defaults to creator).
- Permission grant migrate hardened against concurrent `role_has_permissions` unique races.
- Deferred: depreciation/Accounting, Products/Inventory/Warehouse FKs, Help Desk maintenance, attachments/barcodes, dashboard widget, Automation triggers.
- Docs: [overview](/user-guide/assets-overview), [user](/user-guide/assets), [developer](/developer-guide/assets), [API](/api/tenant-v1-assets), [deployment](/deployment/assets), [roadmap](/getting-started/product-roadmap)

## WhatsApp Cloud 1.0.0 production readiness — Conditional Go (2026-08-16)

- Audit: staff connection-status access, needs_reauth notify, outbound Queued-only send, OAuth HashRouter callback, headed e2e **6/6**.
- **Conditional Go** pending CI + staging smoke / Forge WhatsApp queues / Meta App setup.
- Canonical page: [WhatsApp Cloud production readiness](/deployment/whatsapp-cloud-production-readiness).

## WhatsApp Cloud module 1.0.0 (2026-08-16)

Catalog version: **whatsapp-cloud 1.0.0** (new billable CRM module, $29 / $290).

- Meta WhatsApp Cloud API: connect WABA/phone, shared inbox, text send/receive, status webhooks, Meta template sync + outside-24h enforcement.
- Soft optional Lead link + timeline activity; Communication Templates `wa.me` remains fallback.
- Deferred: media, Automation triggers, Lead Source WhatsApp Driver.
- Docs: [overview](/user-guide/whatsapp-cloud-overview), [user](/user-guide/whatsapp-cloud), [developer](/developer-guide/whatsapp-cloud-integration), [API](/api/tenant-v1-whatsapp-cloud), [deployment](/deployment/whatsapp-cloud), [production readiness](/deployment/whatsapp-cloud-production-readiness), [roadmap](/getting-started/product-roadmap)

## Reports 1.4.0 production readiness — Go (2026-08-16)

- Closed audit openers: companion PRs Backend [#113](https://github.com/DiligentCreators/EloSync-Backend/pull/113) · Frontend [#109](https://github.com/DiligentCreators/EloSync-Frontend/pull/109) · Docs [#134](https://github.com/DiligentCreators/EloSync-Docs/pull/134) · Website [#28](https://github.com/DiligentCreators/EloSync-Website/pull/28); Backend Laravel Tests + Code Quality Gate **success**; local catalog migrated to **1.4.0**.
- Pest Analytics **23/23**; headed Playwright **14/14**; Frontend / Docs / Website Quality Gates **success**.
- Staging migrate + human smoke (manager Payroll / staff omit) remain ops pre-flight.
- Canonical page: [Analytics production readiness](/deployment/analytics-production-readiness).

## Reports 1.4.0 production readiness — Conditional Go (2026-08-16)

- Audit of `feature/analytics-payroll-people-1-4-0` companions (superseded by Go above after F19/F20 closed).
- Canonical page: [Analytics production readiness](/deployment/analytics-production-readiness).

## Reports People Payroll soft source 1.4.0 (Analytics) (2026-08-16)

Catalog version: **analytics 1.3.1 → 1.4.0**. Display name remains **Reports**.

- People domain soft source **`payroll`**: pay runs overlapping the period, paid net (sum of line `net` for paid runs), payroll profile count, status mix rows (`draft` / `approved` / `paid`).
- Soft gate: Payroll entitled + **`payroll.view`** (stricter than `analytics.view` alone; staff roles omit compensation by default; no self-scope).
- SPA: People copy / nav `anyModules` / donut chart label for Payroll; CSV includes payroll rows when entitled.
- Docs: [overview](/user-guide/analytics-overview), [user guide](/user-guide/analytics), [developer](/developer-guide/analytics), [API](/api/tenant-v1-analytics), [deployment](/deployment/analytics), [roadmap](/getting-started/product-roadmap)

## Reports 1.3.1 production blockers closed — Go (2026-08-16)

- Closed audit blockers before merge: People leave/attendance **self-scope** (F16), catalog bump **SemVer migration order** (F17), People period **whereDate** filters (F18), website PR **Quality Gate** (F15).
- Pest Analytics **21/20+** (includes staff self-scope). Staging migrate through **1.3.1** + smoke remain.
- Canonical page: [Analytics production readiness](/deployment/analytics-production-readiness).

## Reports 1.3.1 / People 1.3.0 production readiness — Go (2026-08-16)

- Audit of `feature/analytics-people-reports-e0a6` companions (Backend [#112](https://github.com/DiligentCreators/EloSync-Backend/pull/112) · Frontend [#108](https://github.com/DiligentCreators/EloSync-Frontend/pull/108) · Docs [#133](https://github.com/DiligentCreators/EloSync-Docs/pull/133) · Website [#27](https://github.com/DiligentCreators/EloSync-Website/pull/27)).
- **Go:** local Pest Analytics green; headed Playwright **14/14**; Docs / Frontend Quality Gates green; Backend Code Quality Gate + Laravel Tests green (dispatched). Staging migrate **1.3.1** + smoke remain.
- Canonical page: [Analytics production readiness](/deployment/analytics-production-readiness).

## Reports chart types 1.3.1 (Analytics) (2026-08-15)

Catalog version: **analytics 1.3.0 → 1.3.1**. Display name remains **Reports**.

- Hub and domain reports pick chart types by context: pie/donut for status mix, horizontal bars for currency, area/line for longer series, vertical bars for simple compares.
- Card badges label chart intent (Share / Mix / Compare / Trend / Series / Bars). Empty periods show a clear placeholder.
- No API contract change; SPA-only Recharts polish on existing overview + domain payloads.
- Docs: [overview](/user-guide/analytics-overview), [developer](/developer-guide/analytics), [API](/api/tenant-v1-analytics)

## Reports People / HR domain 1.3.0 (Analytics) (2026-08-15)

Catalog version: **analytics 1.2.0 → 1.3.0**. Display name remains **Reports**.

- New domain area **`people`**: soft sources Employees, Leave Management, Attendance (entitlement + `{module}.view`).
- KPI cards + per-module charts + breakdown table + CSV export (same contract as CRM/Sales/Billing/Purchasing).
- Period-aware hired/terminated, approved leave overlapping the period, and attendance records in range.
- SPA `/analytics/people`, hub link, sidebar child under Reports.
- Deferred still: Payroll in People report (stricter authz), report builder, saved/scheduled reports, email analytics.
- Docs: [overview](/user-guide/analytics-overview), [user guide](/user-guide/analytics), [developer](/developer-guide/analytics), [API](/api/tenant-v1-analytics), [deployment](/deployment/analytics), [roadmap](/getting-started/product-roadmap)

## Reports 1.2.0 production readiness — Go (2026-08-15)

- Audit findings F6–F7, F9–F12 addressed (refetch/a11y polish, tour length 35, website catalog 1.2.0, Backend CI dispatched, LocalSeed excluded).
- Status **Go** for staging smoke → production after companion CI green.
- Canonical page: [Analytics production readiness](/deployment/analytics-production-readiness).

## Reports: plan People / HR domain (docs) (2026-08-15)

Docs-only future reference (no catalog bump):

- Next Reports domain area: **People / HR** — soft sources Employees, Leave, Attendance first; Payroll later with stricter authz.
- Keep [Department reports](/user-guide/departments) and [Financial Reports](/user-guide/financial-reports-overview) separate from Analytics.
- Likely catalog bump when implemented: **analytics 1.2.0 → 1.3.0**.
- Guides: [overview](/user-guide/analytics-overview), [user guide](/user-guide/analytics), [developer](/developer-guide/analytics), [roadmap](/getting-started/product-roadmap)

## Reports 1.2.0 production readiness re-audit (2026-08-15)

- Re-audited companion PRs Backend [#111](https://github.com/DiligentCreators/EloSync-Backend/pull/111) · Frontend [#107](https://github.com/DiligentCreators/EloSync-Frontend/pull/107) · Docs [#132](https://github.com/DiligentCreators/EloSync-Docs/pull/132) · Website [#26](https://github.com/DiligentCreators/EloSync-Website/pull/26).
- **Conditional Go:** Pest Analytics **17/17** local; Docs CI green; Frontend Quality Gate blocked on module-tour length (**35**); website timeline must show catalog **1.2.0**; Playwright not re-run this audit.
- Canonical page: [Analytics production readiness](/deployment/analytics-production-readiness).

## Reports charts 1.2.0 (Analytics) (2026-08-15)

Catalog version: **analytics 1.1.0 → 1.2.0**. Display name remains **Reports**.

- Hub overview: one bar chart per entitled module (friendly module titles).
- Domain reports (CRM / Sales / Billing / Purchasing): separate charts per source module (e.g. Leads, Invoices); value chart when amounts exist.
- Charts use existing Recharts + theme `--chart-*` tokens; no API contract change.
- Deferred still: People / HR domain report, report builder, saved/scheduled reports, email analytics.
- Docs: [overview](/user-guide/analytics-overview), [user guide](/user-guide/analytics), [developer](/developer-guide/analytics), [API](/api/tenant-v1-analytics), [deployment](/deployment/analytics)

## Reports suite 1.1.0 (Analytics) (2026-08-15)

Catalog version: **analytics 1.0.0 → 1.1.0**. Display name **Reports** (slug remains `analytics`).

- Executive dashboard retained (`GET /analytics/overview`).
- Domain reports: CRM, Sales, Billing, Purchasing — KPI summary + breakdown table + CSV export (`GET /analytics/reports/{area}`, `…/export`).
- Soft sources per area; empty report when none entitled / viewable.
- SPA Overview → Reports hub + domain pages; Playwright covers CRM CSV.
- Deferred still: report builder, saved/scheduled reports, charts, email analytics.
- Docs: [overview](/user-guide/analytics-overview), [user guide](/user-guide/analytics), [developer](/developer-guide/analytics), [API](/api/tenant-v1-analytics), [deployment](/deployment/analytics)

## Analytics module 1.0.0 (2026-08-15)

Free Operations Marketplace module (`analytics` catalog **1.0.0**) — Business Intelligence & Analytics MVP.

- Executive overview API `GET /analytics/overview` with shared period filters (`DashboardPeriod`); soft KPI sections for leads, opportunities, tasks, invoices, help-desk, and projects (omitted without entitlement + view permission).
- Permission `analytics.view` (admin / manager / staff). No hard `module_dependencies`.
- SPA `/analytics` under Overview with period controls and StatCard sections; Playwright `test:e2e:analytics` (modules / authz / workflow).
- Distinct from [Financial Reports](/user-guide/financial-reports-overview) (accounting TB / P&L / BS).
- Deferred: report builder, saved/scheduled reports, CSV export, email analytics.
- Docs: [overview](/user-guide/analytics-overview), [user guide](/user-guide/analytics), [developer](/developer-guide/analytics), [API](/api/tenant-v1-analytics), [deployment](/deployment/analytics), [production readiness](/deployment/analytics-production-readiness)

## Backend CI: pause auto runs + faster Pest (2026-08-15)

- `laravel.yml` and `quality-gate.yml` auto `push`/`pull_request` triggers **paused** — both are `workflow_dispatch` only (Actions → Run workflow) to cut GitHub Actions billing. Re-enable push/PR triggers when required checks should resume.
- When run manually, Pest uses `--parallel --processes=4` on one `ubuntu-latest` runner (`:memory:` SQLite; timeout 15 minutes).

## Invoices status model 1.2.0 (2026-08-15)

Catalog version: **invoices 1.1.1 → 1.2.0**.

- Invoice statuses are now **`draft` / `unpaid` / `paid` / `cancelled`** (replacing `sent` / `partial` / `void`). **Send** moves draft → unpaid; **Cancel** (API still `POST …/void`) moves draft|unpaid → cancelled. Partial payments stay **unpaid** until the balance clears to **paid**.
- Data migration remaps existing rows: `sent`/`partial` → `unpaid`, `void` → `cancelled`.
- SPA filters, KPIs, badges, and Playwright expectations updated; permission slug `invoices.void` unchanged.
- Docs: [user guide](/user-guide/invoices), [overview](/user-guide/invoices-overview), [developer](/developer-guide/invoices), [API](/api/tenant-v1-invoices), [deployment](/deployment/invoices)

## Invoices branded PDF + settings 1.1.1 (2026-08-15)

Catalog version: **invoices 1.1.0 → 1.1.1**.

- Invoice PDF redesigned to a professional layout: logo/header, BILL TO / details, colored line table, notes + totals, balance due bar, optional payment information footer — accent color from workspace **button color**.
- New workspace settings (Settings → Branding): company tagline, address, phone, website, default payment terms, default notes, bank name/account/IBAN/SWIFT. Missing fields stay blank; bank section hides when empty.
- PDF cache key includes a settings fingerprint so branding edits invalidate cached PDFs without waiting for invoice updates.
- Docs: [user guide invoices](/user-guide/invoices), [tenant settings](/user-guide/tenant-settings), [developer invoices](/developer-guide/invoices), [tenant settings](/developer-guide/tenant-settings), [deployment invoices](/deployment/invoices)

## Invoices recurring series + PDF 1.1.0 (2026-08-15)

Catalog version: **invoices 1.0.0 → 1.1.0**.

- Create/edit drafts with **Recurring invoice**, frequency, and a required **Next invoice date** (e.g. invoice on 15 Aug, next draft on 1 Sep; later invoices follow the frequency from that date). Sending the first invoice starts the series; `invoices:generate-recurring` (daily, workspace timezone) creates the next **draft** with copied lines.
- **Stop recurring** on the original invoice ends future generation without changing paid history. Optional checkbox voids the latest unpaid auto-generated draft/sent invoice (same ledger rules as Void).
- **Download PDF** from the invoice sheet and row menu (`GET /invoices/{id}/pdf`, `invoices.view`). Email delivery is still deferred.
- Pest `CustomerInvoiceRecurrenceTest` (catch-up cap, command failure exit, PDF cache, timezone, stop/void, soft-delete skip). Playwright one-session headed workflow (validation, CRUD, Overview memo, PDF sheet + row menu, send/void, generate + stop with optional void, shortcuts, trash). Requires `dompdf/dompdf`.
- Production hardening: generator `chunkById` + per-tenant time budget; catch-up cap default **52**; command **FAILURE** if any tenant series fails; PDF cache + `WarmCustomerInvoicePdfJob` on the default queue; `throttle:invoices-pdf`. Soft-deleted occurrences are treated as already issued for that date.
- Docs: [user guide](/user-guide/invoices), [overview](/user-guide/invoices-overview), [developer](/developer-guide/invoices), [API](/api/tenant-v1-invoices), [deployment](/deployment/invoices), [production readiness](/deployment/invoices-production-readiness)

## Help Desk module v1.0.0 (2026-08-14)

Catalog version: **help-desk 1.0.0** (new Operations SKU).

- Internal workspace ticketing MVP: tickets with status (`open` / `in_progress` / `waiting` / `resolved` / `closed`), priority, tenant-managed categories, assignment, notes/timeline, optional soft Contact/Company links, KPIs, `due_at`, and dashboard widget `help_desk_my_open`
- Free Marketplace opt-in under category `operations` — no hard module dependencies; distinct from Central [Give Feedback](/user-guide/feedback)
- Permissions: `help-desk.view|create|update|delete|restore|force.delete|assign|close|reopen` (admin all except `force.delete`; manager view/create/update/assign/close/reopen; staff view/create/update/close/reopen)
- Tenant setting `help_desk_number_prefix` (default `HD-`); overdue uses workspace timezone convention
- Deferred: SLAs, email ingest/multi-channel, customer portal, Knowledge Base, attachments, `@mentions`, Automation triggers, Communication Template context, Kanban
- Docs: [Help Desk overview](/user-guide/help-desk-overview), [user guide](/user-guide/help-desk), [developer](/developer-guide/help-desk), [API](/api/tenant-v1-help-desk), [database](/developer-guide/database), [deployment](/deployment/help-desk), [Upgrade](/deployment/upgrade)

## Projects 1.0.0 + Tasks 1.2.0 (2026-08-14)

Catalog versions: **projects 1.0.0** (new), **tasks 1.1.2 → 1.2.0**.

- Free Operations Marketplace opt-in **Projects** (`slug: projects`): title, status board (`planned` → `active`/`cancelled`; `active` → `on_hold`/`completed`/`cancelled`; `on_hold` → `active`/`cancelled`), assignee + members, soft Contact/Company/Opportunity links, notes/timeline, stats/board, dashboard widgets `active_projects` / `overdue_projects`.
- Visibility without `projects.assign`: assignee **OR** member **OR** creator. Dates `starts_on`/`ends_on`; overdue uses workspace timezone “today”.
- Soft Task `project_id` (nullable FK, `LinkableProject`) when Projects is entitled.
- Explicitly deferred: Gantt, milestones, task dependencies, workload heatmaps, Calendar projection, Automation `create_project`, tags, `PRJ-` numbers.
- Docs: [Projects overview](/user-guide/projects-overview), [user](/user-guide/projects), [developer](/developer-guide/projects), [API](/api/tenant-v1-projects), [deployment](/deployment/projects), [Tasks](/user-guide/tasks), [module dependencies](/architecture/module-dependencies), [roadmap](/getting-started/product-roadmap)

## Knowledge Base module 1.0.0 (2026-08-14)

Free Operations Marketplace module (`knowledge-base`: not default-included, not billable, catalog **1.0.0**) for **internal** team articles, flat categories, and searchable FAQs. No public/customer portal.

- Articles: title, slug, excerpt, TipTap HTML body, optional category, status `draft` / `published` / `archived`, `published_at` (`UtcDateTime`)
- Permissions: `knowledge-base.view|create|update|delete|restore|force.delete` — admin defaults exclude force.delete; manager = view/create/update; staff = view
- View-only users see published only; editors with update see drafts / archived / trash
- Categories: flat; delete blocked while articles use them
- Notes + domain timeline + Spatie `LogsActivity` + PlatformAuditService; no hard module dependencies
- Tenant API under `/api/tenant/v1/knowledge-base*` and `/knowledge-base-categories*`; SPA `src/pages/knowledge-base/`; tourId `knowledge-base`; Playwright `test:e2e:knowledge-base`
- Deferred: public URLs, Help Desk links, attachments/image upload, nested categories, dashboard widget, Automation triggers, publish fan-out
- Docs: [overview](/user-guide/knowledge-base-overview), [user guide](/user-guide/knowledge-base), [developer](/developer-guide/knowledge-base), [API](/api/tenant-v1-knowledge-base), [deployment](/deployment/knowledge-base)

## Storage module 1.0.0 (2026-08-13)

Catalog versions: **storage** / **storage-10** / **storage-50** / **storage-100** / **storage-500** / **storage-1000** all **1.0.0**.

- Free Marketplace **Storage** unlocks **1 GB** total workspace content storage (chat attachments, feedback screenshots, lead imports). Branding logos/favicons and profile avatars stay on the VPS and do not count.
- Billable capacity packs set **total** allowance: 10 / 50 / 100 / 500 / 1000 GB ($4/$12/$20/$75/$120 monthly; yearly ~10× $40/$120/$200/$750/$1200). Packs require free Storage; only one pack may be active (cancel then buy to change size).
- `WorkspaceStorageService` soft-blocks uploads with `STORAGE_REQUIRED` / `STORAGE_QUOTA_EXCEEDED`; pack install conflicts return `STORAGE_PACK_CONFLICT`.
- Team Chat install companion-installs free Storage; grandfather migrations cover existing workspaces. Settings → **Storage** usage panel; Marketplace pack conflict copy; upload toasts for quota errors.
- Prefer a dedicated Wasabi/S3 bucket for EloSync content. Pest `tests/Feature/Storage/WorkspaceStorageTest.php`; Playwright `test:e2e:storage`.
- Docs: [Storage overview](/user-guide/storage-overview), [user guide](/user-guide/storage), [developer](/developer-guide/storage), [API](/api/tenant-v1-storage), [deployment](/deployment/storage), [production readiness audit](/deployment/storage-production-readiness), [object storage](/developer-guide/object-storage).

## Expenses categories 1.1.0 (2026-08-13)

Catalog version: **expenses 1.0.0 → 1.1.0**.

- Tenant-managed expense categories (`expense_categories`) replace the hardcoded `travel|office|software|utilities|other` enum. CRUD reuses `expenses.*` (same pattern as Product Categories).
- Expenses store `category_id` with embedded `{ id, name, slug }` on the API; list filter is `?category_id=`. Create/PO convert default to seeded **Other**. This is a first-party SPA contract change (MINOR) — **migrate Backend before deploying the SPA**.
- Starter categories (Travel, Office, Software, Utilities, Other) lazy-seed on first list/create/convert. Starter slugs stay stable if renamed. **Other** cannot be deleted. Listing does not restore a deleted Travel/Office/Software/Utilities row; only missing **Other** is restored. Delete is also blocked while expenses still use the category.
- Spatie activity log name `expense-categories` for category CRUD (lazy seed is quiet).
- SPA: **Manage categories** on Expenses (`expenses.create` **or** `update` **or** `delete`); in-dialog create/edit/delete are gated separately. Form/filter/detail use the lookup. Playwright covers creating a custom category and using it on a new expense.
- Docs: [Expenses user guide](/user-guide/expenses), [developer](/developer-guide/expenses), [API](/api/tenant-v1-expenses), [database](/developer-guide/database), [deployment](/deployment/expenses), [Upgrade](/deployment/upgrade)

## Fix — overdue due dates vs workspace timezone (2026-08-13)

Catalog versions: **tasks 1.1.1 → 1.1.2**, **todos 1.1.0 → 1.1.1**, **leads 1.2.0 → 1.2.1**.

- Tasks, ToDos, and lead follow-ups no longer show as **Overdue** when the due time is still upcoming in Settings → General timezone (e.g. Asia/Karachi). SQL was comparing UTC-stored `due_at` to workspace `now()`.
- Due today / this week KPIs and dashboard widgets use workspace calendar day bounds converted to UTC (`App\Support\UtcInstant`).
- Task / ToDo / activity / lead follow-up forms convert `datetime-local` through `appLocalInputToIso` / `isoToAppLocalInput` instead of sending naive strings or slicing UTC ISO.
- Docs: [Workspace timezone](/developer-guide/tenant-settings#timezone-and-scheduled-datetimes), [Tasks](/user-guide/tasks), [ToDos](/user-guide/todos)

## Automation module v1.0.0 (2026-08-10)

Billable marketplace **Automation** SKU (`automation`): cross-module trigger → condition → action workflows with builder UI, templates, runs/logs, queue `automations`, and schedule dispatcher. Wired triggers for Leads, Tasks, Opportunities, Meetings, and Customer Invoices. `NotificationSourceEnum::Workflow` reserved for automation notifications; mentions/DMs use `Mention` / `DirectMessage`.

Hardeners: create always persists inactive then `activate()` (unwired triggers cannot bypass); outbound webhook SSRF + connect timeout; schedule 90s due window + 2-minute dedup + per-workflow cache lock; `ExecuteAutomationRunJob::failed()` + per-run cache lock + 60s timeout; delay_seconds capped at 24h; `AUTOMATION_WEBHOOK_SECRET` in `.env.example`. Docs hubs, Forge/`automations` queue, Meta Lead Ads event note, Playwright create → activate → run, [production readiness](/deployment/automation-production-readiness). Marketing catalog lists Automation as a paid add-on ($29/$290) alongside Branded.

## Lead webhook Copy JSON (2026-08-10)

- Leads → Integrations → Webhooks: **Copy JSON** next to **Copy URL** (also on the one-time secrets panel after create/rotate)
- Clipboard payload is the example POST body for website / Zapier wiring, with that endpoint’s default `source`; extras map under `custom_fields`
- Docs: [Leads user guide](/user-guide/leads), [Custom Lead Webhook](/developer-guide/custom-lead-webhook)

## Email reading pane layout + multi-select bulk actions (2026-08-09)

Catalog version: **email 1.2.0 → 1.3.0**.

- Reading pane: **Right panel** (default, taller viewport, drag-resizable list) or **Full panel**; preference stored in the browser
- Multi-select in each folder/label list with bulk **Mark read/unread**, **Move to**, **Labels** (add/remove), and **Delete** (batch capped at 25 for IMAP timeout safety)
- API: `POST /email/messages/bulk` (owned messages only; up to 25 per request)
- Ops: run `php artisan migrate --force` for the catalog bump (no new tables); keep the standing **`email-sync`** queue worker for mailbox connect/sync (bulk actions run in the HTTP request)
- Docs: [Email user guide](/user-guide/email), [Email developer guide](/developer-guide/email), [Tenant Email API](/api/tenant-v1-email), [Email deployment](/deployment/email)

## Give Feedback — email reporters on Central updates (2026-08-09)

- When Central changes a feedback ticket’s **status**, or posts a **public response**, the submitting workspace user receives a platform-branded email (`FeedbackReporterUpdated`) with the ticket number, title, and update details
- Status emails are delayed ~90 seconds and suppressed if triage moved on (rapid updates only notify for the final status); public replies send immediately
- Mail includes a **View my submissions** CTA (`/#/dashboard?feedback=submissions`) that opens Give Feedback on **My submissions**
- Priority/module-only triage and **internal notes** do not email the reporter; missing/soft-deleted reporters are skipped silently
- Docs: [Central Feedback System](/developer-guide/central-feedback-system), [Give Feedback](/user-guide/feedback)

## CRM digest email visual redesign (2026-08-09)

- Daily CRM (personal + team), task due digest, and department performance digest emails use shared table-based HTML templates: navy header with digest label (`DAILY SUMMARY` / `TASK DIGEST` / `DEPT DIGEST`), tinted metric cards, and card-styled body sections (user CRM cards, task lists, department stats).
- Views live under Backend `resources/views/emails/crm/`; notifications pass data via `CrmDigestMailView` + `BrandedMail::apply()`.
- Docs: [Daily CRM summary](/deployment/daily-crm-summary), notifications API digest notes.

## Daily CRM summary — owner team mail, leads exclusion, mail chrome (2026-08-09)

- **Owners** (`superadmin`) always receive the team (all-users) daily CRM summary; non-owners can still opt in via **Receive all-users daily summary**.
- Personal digests omit the **Leads** block when the user has **Exclude from lead assignment**; leads alone do not trigger a personal send.
- Mail chrome: Branded module → tenant logo/name; otherwise platform (central EloSync) logo/name via `BrandedMail`. Confirm Central Branding logo is set in production.
- First-morning note: expect one team digest per Owner when any member has CRM activity — watch the `emails` queue.
- Docs: daily-crm-summary, branded guides, notifications API, tasks / RBAC user notes.
- Frontend Users dialog help text clarifies Owners already receive the team rollup.

## Give Feedback — required searchable Module + tour tip (2026-08-09)

- Give Feedback: **Module** is required via a searchable picker of installed modules (prefilled from the current page when possible); choose **Other** and enter a required **What area?** when the report is not module-related
- Tenant API: `module_slug` is required on create (`max:100`)
- Module product tours append a shared final step pointing at the avatar menu → **Give Feedback**
- Docs: [Give Feedback](/user-guide/feedback), [Module Tours](/developer-guide/module-tours), [Shared Layout](/user-guide/shared-layout)

## Fix — Team Chat in-pane scroll (2026-08-09)

Catalog version **1.3.1 → 1.3.2**.

- Team Chat fills the remaining viewport height; the **message list** (and conversation sidebar / thread panel) scroll inside the chat chrome instead of growing the page/browser scrollbar
- Message auto-scroll and deep-link highlight scroll within the chat `ScrollArea`, so long history no longer shrinks the browser scrollbar
- Docs: [Team Chat user guide](/user-guide/team-chat)

## Fix — Email delete, HTML view, workspace trash retention (2026-08-09)

- Email: deleting a message already gone from IMAP removes the local EloSync copy; connection/auth failures keep the local copy and error
- Email: reading pane shows sanitized HTML in a sandboxed iframe (popups allowed for links); IMAP body extract walks nested multiparts + charset decode; show re-fetches only when `body_html` is null
- Settings → General: **Trash retention** (`trash.retention_days` — Forever / 30 / 90 / 365, API-validated) with daily `trash:purge-expired` across SoftDeletes modules (`TrashPurgeRegistry`, excludes EmailAccount)

## Fix — @mention composer caret after pick (2026-08-09)

- Tasks comments / Leads notes / Team Chat: after picking an `@` suggestion you can keep typing and Backspace/Delete removes the mention chip
- Root causes: `display:flex` on the contentEditable (Chrome caret stuck next to atomic chips), no Backspace handler for `contentEditable=false` chips, and chip `@Name` text re-triggering autocomplete
- Docs: developer guide Mentions UI notes for Leads / Tasks

## Attendance status badge colors (2026-08-09)

Catalog version: **attendance 1.0.0 → 1.0.1**.

- Status badges in the Attendance table and detail sheet use fixed outline colors: Present (green), Late (red), Absent (slate), Half day (amber), Remote (blue)
- Docs: [Attendance user guide](/user-guide/attendance)

## Pipeline board & table stage colors (2026-08-08)

Catalog versions: **leads 1.1.1 → 1.2.0**, **opportunities 1.0.0 → 1.1.0**, **tasks 1.0.0 → 1.1.0**.

- Leads / Opportunities board: column headers and cards tint from each stage’s stored color; Stage badges in the table and detail drawer use the same soft outline colors
- Tasks board: fixed color per status (To Do, In Progress, Waiting, Completed, Cancelled); Status badges in list and detail match
- Dashboard **Pipeline Board** widget prefers `stage.color` when present (falls back to the previous index palette)
- Docs: user guides for Leads, Opportunities, Tasks, and tenant dashboard overview

## Per-module colored tags — Tasks, ToDos, Opportunities (2026-08-08)

Catalog versions: **tasks 1.1.0 → 1.1.1**, **opportunities 1.1.0 → 1.1.1**, **todos 1.0.0 → 1.1.0**.

- **Tags (Tasks / ToDos / Opportunities):** per-module colored tags (name + color). Create and assign inline from the create/edit dialog (ClickUp-style chips). Filter list/board by tag. Separate catalogs — Tasks tags ≠ ToDos tags ≠ Opportunities tags. Leads keep their existing disposition tags system unchanged.
- Tag catalogs are **create-only** in this MVP (no rename / delete / reorder UI or routes). Detail drawers show tag badges; assignment changes go through the create/edit dialog (or `PUT …/tags` for API clients).
- Docs: user guides, API tag endpoints, developer/database/deployment tables + audit keys

## Central feedback system + Founding Beta intake (2026-08-08)

- Backend: tenant + Central feedback APIs, public beta-application intake, Central permissions (`feedback.*`, `beta-applications.*`), critical-bug mail to System Settings `support_email`
- SPA: Give Feedback dialog (auto page/browser context + My submissions), Central **Platform → Feedback** inbox, **Platform → Beta Applications** triage
- Docs: [Central Feedback System](/developer-guide/central-feedback-system) marked **Implemented**; [Founding Beta](/product/founding-beta) status table updated; user guide [Give Feedback](/user-guide/feedback)
- Marketing site companion (separate repo): Founding Beta homepage funnel, `/beta/`, `/pricing/`, module pages

## Founding Beta program docs + feedback architecture (2026-08-08)

- Document [Founding Beta](/product/founding-beta): objectives, access model, tester expectations, and transition to public launch
- Document [Central Feedback System](/developer-guide/central-feedback-system) architecture (tenant submit / Central manage) — originally Planned; now Implemented (see delivery note above)
- Product Roadmap: Business Operating System positioning note + Founding Beta cross-links
- Marketing site companion work (separate repo): Founding Beta homepage funnel, `/beta/`, `/pricing/`, module pages

## Fix — Lead convert RBAC + meta cleanup (v1.1.1) (2026-08-08)

Catalog version **1.1.0 → 1.1.1**.

- Stub contact backfill that links an existing convert Opportunity now requires `opportunities.update` (same as Opportunities API)
- Clear stale `conversion_meta.company_id` / `company_uuid` when the company cannot be resolved
- Cache-lock company create by tenant + normalized name to reduce concurrent duplicates; document residual race without a unique name constraint
- Pest: stub opportunity backfill + update authz; stale company_id cleanup
- Playwright: convert with company + optional opportunity
- Docs: known limitation + this note

## Leads v1.1.0 — convert creates Company + optional Opportunity (2026-08-08)

Catalog version **1.0.0 → 1.1.0**.

- Convert a lead now creates/links a **Company** when Companies is installed and the lead has a company name (case-insensitive reuse; `companies.create` only when creating)
- Optional **Also create an opportunity** on convert when Opportunities is installed (`create_opportunity` + `opportunity.name`; links lead/contact/company; preserves lead assignee)
- Contact convert behavior unchanged when Contacts is entitled; `conversion_meta` may include `company_id` / `opportunity_id`
- SPA lead drawer: company hint, opportunity checkbox + fields, post-convert View company / View opportunity links
- Pest coverage for company reuse, optional opportunity, validation, and create-permission gates
- Docs: user / developer / API leads (+ contacts convert notes, opportunities overview) + this note

## Fix — Team Chat receive latency on 2 vCPU hosts (2026-08-08)

Catalog version **1.3.0 → 1.3.1**.

- Broadcast `MessageSent` **after** the DB commit and **before** audit/mention side effects so peers see messages as soon as Reverb delivers
- Defer audit + mention/DM notification fan-out until after the HTTP response (`afterResponse`)
- Conversation list: one batched unread query; do not hydrate every `#general` member on each list request (DM members still load for titles)
- SPA: inbound message cache updates use `startTransition`; message rows are memoized

## Team Chat v1.3.0 — channel creator settings (2026-08-08)

Catalog version **1.2.0 → 1.3.0**.

- Channel **creators** can change visibility (public ↔ private), rename, and edit description
- Creators can **permanently delete** a channel and all history (messages, reactions, pins, attachments) after typing the exact channel name
- Workspace **#general** cannot be deleted
- SPA: Channel settings control in the conversation header (creator only)
- Pest coverage for creator authz, confirmation mismatch, #general protection, and slug reuse after delete

## Fix — Team Chat Enter-to-send + snappier UI (2026-08-08)

- Team Chat composer: **Enter** sends, **Shift+Enter** inserts a new line (replaces Ctrl/⌘+Enter)
- Mentions picker still uses Enter to select; lead notes / task comments keep Enter = newline
- Reduced conversation-list refetch storms: send, mark-read, and realtime message events patch the sidebar cache locally instead of invalidating the full list every time
- Debounced mark-read; conversation detail uses list placeholder data while loading for faster channel switches

## Team Chat module (2026-08-08)

Free Collaboration Marketplace module (`team-chat`: not default-included, not billable) for realtime workspace messaging — channels, DMs, mentions, threads, and file sharing.

Catalog versions: registered **1.0.0**, then bumped **1.0.0 → 1.1.0** (threads / reactions / pins / typing), **1.1.0 → 1.2.0** (attachments / search / retention). Shipped through catalog **1.2.0**; see **1.3.0** above for creator channel settings.

- Backend: conversations API under `/api/tenant/v1/conversations` (`module:team-chat` + Spatie permissions), #general auto-provision on install (+ join new users when eligible), Reverb private channel `tenant.{tid}.conversation.{id}` alongside the existing user notification channel, S3 attachments, message search, `team-chat.retention_days` + `team-chat:purge-expired`
- Frontend: SPA route `/team-chat`, unread + notification bell, deep links from mention/DM notifications, authenticated attachment downloads, shortcuts `n` / `mod+f`
- Pest `tests/Feature/Tenant/TeamChat/TeamChatTest.php` (licensing, provision, channels/DMs, mentions, broadcast auth, tenant isolation, authz/privacy, attachments/purge, mention prune) + Playwright `test:e2e:team-chat` (headed multi-user opt-in via `test:e2e:team-chat:headed`)
- Docs: user guide, [Team Chat API](/api/tenant-v1-team-chat), `chat_*` schema in the database guide, tenant settings retention key, module development Reverb + always-on purge schedule note, entitlements/licensing catalog + this note

## Fix — offline banner for real-world disconnects (2026-08-08)

- SPA sticky offline banner is driven by browser `offline`/`online` **and** Axios transport failures (no HTTP response), not only `navigator.onLine`
- Network-error toasts are suppressed while the banner owns connectivity UX (no stacked “Network error. Check your connection.” spam)
- While offline, SPA probes Laravel `/up` on the API origin and marks restored when reachable; successful API responses also clear offline
- Restoring connectivity invalidates React Query so dashboards refetch
- Marketing site: same-origin HEAD probe + visibility/online checks so the banner appears when WAN is down even if Wi‑Fi stays “online”

## Email v1.2.0 — EloSync-only labels (2026-08-08)

Catalog version **1.1.0 → 1.2.0**.

- Per-mailbox **labels** (name + color) stored only in EloSync — not synced to IMAP/Gmail
- Sidebar: IMAP folders, then a **Labels** heading with manage (+) and label filter list
- Apply/remove labels from the reading pane; messages can have many labels while staying in one folder
- Filter message list by label; disconnect removes labels with the mailbox
- Pest: labels create / update / show / duplicate reject / apply / clear / filter / delete / cross-user forbid
- Playwright: labels create / edit / assign / remove / filter / delete (after live mailbox connect)
- Docs: user / developer / API guides + this note

## Docs — module catalog SemVer policy (2026-08-08)

Clarified `modules.version` bumping for all modules:

- **PATCH** (`1.0.1`) for fixes; **MINOR** (`1.1.0`) for additive features; **MAJOR** (`2.0.0`) for large backward-compatible milestones
- Modules ship **without breaking changes**; bumps use `DefaultModuleRegistrar::bumpVersion` data migrations
- Code + catalog version are platform-wide; a bump does **not** auto-install or re-enable modules for workspaces that never entitled them
- Guides: [Module Development Guide — catalog versioning](/developer-guide/module-development-guide#catalog-versioning-modulesversion), [Deployment — module development](/deployment/module-development#bumping-modulesversion-on-module-updates)

## Email v1.1.0 — shared templates + multi-mailbox UX (2026-08-08)

Catalog version **1.0.0 → 1.1.0**.

- Templates: `is_shared` (default **shared** for new templates; existing rows stay private). Teammates can apply shared templates; creator or workspace owner can edit/delete any template.
- Compose template list uses `for_compose=1` (own + shared only). Picker labels show name · creator · Shared/Private (`uuid` remains the identity).
- Multi-mailbox SPA: account switcher, **Add mailbox**, set default / disconnect; compose **From** select among connected accounts.
- Signatures remain personal. Gmail/Outlook still IMAP/SMTP + app passwords (no OAuth).
- Pest coverage for sharing authz + non-default compose From; Playwright asserts shared checkbox default and From/mailbox controls when a mailbox is connected.
- Docs: user / developer / API guides + this note.

## Fix — @mention composer shows name only (2026-08-07)

- Lead notes / Task comments: after picking someone with `@`, the composer shows a name chip (`@Aamir Raza`) instead of the raw `@[Name](user:id)` token
- Stored body (and API payload) still uses `@[Display Name](user:ID)` so mention notifications keep working
- Table/board **Latest note** previews already render `@Name` for saved notes

## Fix — Latest note @mentions show name (2026-08-07)

- Table and board **Latest note** previews (and hover tooltips) render `@Name` instead of the stored `@[Name](user:id)` token
- Applies wherever the shared latest-note component is used (Tasks, Leads, and other modules with notes)

## Announcements module (2026-08-07)

Free Communication Marketplace module (`announcements`: not default-included, not billable) for workspace announcements with read tracking.

- Post-login unread dialog for every signed-in user when the module is installed (**no** `announcements.view` permission)
- Dashboard announcements section after the welcome greeting (**unread only**; hidden when empty or all read)
- Admin CRUD with `create` / `update` / `delete` / `restore` / `force.delete`; readers list via `view_reads` (first/last read + IP)
- Publish fans out in-app notification `type: announcement`
- Pest `AnnouncementTest` (incl. validation + non-UTC expiry) + Playwright `test:e2e:announcements`
- Docs: user / developer / deployment / API + database dictionary
- Production hardening: unread-only dashboard Mark as read, queued publish fan-out, UTC expiry scope, workspace-timezone form helpers

## Connectivity banner — offline / restored (2026-08-07)

- SPA and marketing site show a sticky top banner when connectivity is lost (“You are currently offline”) and a short green “connection was restored” notice when it comes back
- SPA: also triggered by Axios transport failures; health probe via API `/up`; network toasts suppressed in favor of the banner (see 2026-08-08 fix)

## Email — connect SMTP IP note (2026-08-07)

- Connect mailbox dialog and user guide note that the mail provider must allow SMTP from the application server IP (587/465) for Test and send

## Email — security harden + docs honesty (2026-08-06)

- Reading pane sanitizes HTML bodies with DOMPurify before render
- CRM link API authorizes `view` on the target Lead/Contact/Company/Opportunity
- Docs demote attachment download/storage and CRM linking UI (API/schema only in v1)

## Email — per-mailbox sync interval (2026-08-06)

- Each connected mailbox has **Auto-sync interval** (default **5 minutes**; 5 / 10 / 15 / 30 / 60)
- Scheduler runs `email:sync` every minute and only queues jobs for due mailboxes; **Sync** button still forces an immediate sync
- Forge: dedicated `email-sync` queue daemon documented separately from `emails,default`
- Docs: user guide, API, deployment, Laravel Forge

## Email — rich text compose (2026-08-06)

- Compose, Reply, Forward, Templates, and Signatures use a TipTap rich text editor (bold, italic, underline, lists, link, text color)
- Reply/Forward quote the original message as rendered HTML instead of showing source in a raw textarea
- Docs: user guide + developer guide editor notes

## Email — reply, move, trash (2026-08-06)

- Reading pane: **Reply**, **Forward**, and **Move to** folder actions
- Delete moves the message to **Trash** (IMAP) when a trash folder exists; delete again permanently removes it
- Compose sends `in_reply_to` / `thread_key` for replies
- Docs: user guide + tenant API behavior notes

## Email module — personal IMAP/SMTP (2026-08-06)

Free Communication Marketplace module for a **personal** mailbox inside EloSync (Inbox/folders, compose/drafts/sent, templates with `{{variables}}`, signatures). CRM link API and attachment schema are present; SPA linking UI and attachment file sync are deferred.

- Catalog: slug `email`, `is_default_included=false`, `is_billable=false`, prices `$0` (not auto-installed)
- Connect via IMAP/SMTP credentials with Gmail/Outlook **app password** presets — **no OAuth** in v1
- Sync/send jobs on dedicated `email-sync` queue; scheduler `email:sync` every five minutes; requires PHP `ext-imap`
- Fully separate from Settings → Mail / `EmailConfigResolver` (platform transactional mail) and from Communication Templates (WhatsApp plain-text)
- Personal isolation enforced in policies; Spa `/email` + Playwright `test:e2e:email`
- Docs: user, developer, API, and deployment guides

## Phase 1 — Resellers + Reseller Payouts (2026-08-06)

Free Sales Marketplace modules for partner accounts and a two-tier commission ledger on fully **Paid** customer invoices.

- **Resellers** (`resellers`): partner directory with `commission_rate` / `owner_commission_rate`, assignee scoping, soft delete, same-workspace **invite-login** (protected `reseller` role only), Vendor-parity **threaded notes** (`note_entries` / `reseller_notes`) and **domain activity** timeline (`reseller_activities`). Hard dependency on **Payments**. Catalog: `is_default_included=false`, `is_billable=false`, category `sales`, `sort_order=70`.
- **Reseller Payouts** (`reseller-payouts`): `reseller_commission_entries` accrued on `CustomerInvoiceBecamePaid` (not Partial); formula `resellerCut = T×R%`, `ownerCut = (T−resellerCut)×O%`; approve → pay / void. **Pay → void payment → pay again** revives void ledger rows to accrued with refreshed snapshots. Hard dependency on **Resellers**. Catalog: same free Sales flags, `sort_order=80`.
- Invoice link: nullable `customer_invoices.reseller_id` (+ `LinkableReseller`).
- SPA: Resellers list + detail sheet tabs Overview | Notes | Activity | Access; Reseller Payouts ledger workflow.
- **Deferred:** cross-workspace identity (each tenant manages its own reseller logins; no Central multi-tenant reseller person).
- Docs: user/developer/deployment/API guides + module-dependencies + database dictionary.
- Finance ops: voiding a posted payment voids **all** commission rows for that invoice (including already `paid`); re-paying revives them to `accrued`.

## Fix — Leads Ops merge-readiness audit (2026-08-06)

Pre-merge fixes from security/bug audit on `feature/leads-operations`:

- Persist **Receive website leads** on user **update** (`UpdateTenantUserRequest`)
- Snapshot **commission rate** when `assigned_to` changes via `PUT /leads/{id}` (not only `/assign`)
- Import **Update** mode no longer self-matches as a same-day duplicate; Skip/create still notify; preview write-gated
- Department weekly digest week bounds use each tenant’s workspace timezone after `applyRuntimeConfig`
- SPA: refresh `/me` after department save so `is_department_manager` unlocks equal import / reports without reload; edit lead omits forced `lead_type: direct` for legacy null rows
- Docs corrections: eligible assignees vs website flag, digest schedule timezone, `dashboard.view`, current-stage metrics, `lead_commission_rate` / `department_weekly` in database dictionary

## Fix — Leads Playwright coverage for Ops gates (2026-08-05)

Headed `test:e2e:leads` updates for Lead Ops:

- Create-lead helpers target the **Company** textbox exactly so the **Company Lead** system tag does not collide
- Import keep-duplicate flow restored (was referencing an undefined locator)
- Equal-distribute e2e asserts the radio is disabled for non–department-manager owners, and runs a manager path with Departments + a staff member in the managed department
- Integrations waits for webhook endpoints to finish loading before create

Requires a local queue worker on `imports` (and usually `emails`) so import jobs leave `queued`.

## Fix — lead inactivity setting save (2026-08-05)

Settings → Leads **Inactivity alert (working days)** did not persist overrides and did not surface validation errors. The form field used a dotted React Hook Form name (`leads.inactivity_working_days`), which nested into `dirtyFields` / `errors` and skipped the update payload. Renamed the form field to `leads_inactivity_working_days` and map to API key `leads.inactivity_working_days` on save.

## Lead inactivity alerts (2026-08-05)

Assigned open leads (not in Won/Lost stages) trigger daily inactivity alerts when no **meaningful** activity occurs for the configured number of **Mon–Sat working days** (workspace timezone; Sundays excluded). Default threshold: **3** (`leads.inactivity_working_days`). Meaningful types: notes, follow-ups, stage/status changes, CRM activities, tag changes. Assignment/import/create alone do not reset the timer.

- Assignee receives `lead.inactive`; department managers of the assignee receive `lead.inactive_escalation` (workspace owners when no managers).
- Backend: `LeadInactivityService`, `leads:notify-inactive` (daily schedule), `NotificationIdempotency`, Pest `LeadInactiveNotificationTest`
- Frontend: Settings → Leads tab; notification registry entries
- Docs: Leads user + developer guides

## Department performance reports + weekly digest (2026-08-05)

Workspace owners and department managers get an in-app **Department reports** page (`/reports/departments`) with leads open/won/lost and tasks open/completed by department for a selected period. Metrics join assignees via `department_user` membership (plus linked employees and manager). A weekly scheduled command sends database + email digest notifications to owners and managers.

- Backend: `DepartmentPerformanceReportService`, `GET /reports/department-performance`, `reports:send-department-digest`, `DepartmentPerformanceDigestNotification`, Pest authz + metrics + digest tests
- Frontend: HR nav item (owner or `is_department_manager`), period filters, summary cards + table
- Docs: tenant reports API, Departments user + developer guides

## Same-day duplicate leads — notify + Duplicate tag (2026-08-05)

When email or phone matches another lead created the **same workspace calendar day** (Settings → General timezone), EloSync applies the protected **Duplicate** system tag and sends `lead.duplicate_detected` notifications to the existing lead’s assignee, creator, and the actor (importer or manual creator). Import duplicate mode (**Skip** / **Update** / **Keep**) is unchanged; tagging and notifications still run for same-day matches. Inbound ingest skips still tag and notify when the match is same-day.

- Backend: `LeadDuplicateService::findSameDayByContactFields`, `LeadSameDayDuplicateService`, `LeadDuplicateDetected` event + notification, hooks in `LeadService`, `ImportManager`, `LeadIngestionService`, Pest `LeadSameDayDuplicateTest` (non-UTC day boundary)
- Frontend: notification registry entry `lead.duplicate_detected`
- Docs: Leads user + developer guides

## Website lead recipient pool (2026-08-05)

Custom webhook endpoints can **assign to website recipients** after ingest. Users opt in with **Receive website leads** (`receive_website_leads`). Eligible assignees in that pool receive equal distribution; empty pool leaves the lead unassigned and writes a platform audit event. Meta Lead Ads is not part of this pool.

- Backend: migrations, `LeadBulkAssignmentService::eligibleAssigneesForWebsite`, post-create assign in `LeadIngestionService`, `NotificationSourceEnum::Webhook`, Pest `LeadCustomWebhookTest`
- Frontend: user flag toggle; webhook endpoint toggle under Leads → Integrations
- Docs: Users API, Custom Lead Webhook, Leads developer guide

## Lead type Direct / Company (2026-08-05)

Leads now have a first-class **lead type** (`direct` | `company`), required when creating or updating via the API and lead form. Legacy rows may still have a null type until edited.

- System tags **Direct Lead** / **Company Lead** are seeded and kept mutually exclusive with the stored type
- Import mapping adds optional **Lead Type** column (defaults to `direct` when unmapped)
- Table, board cards, and detail drawer show lead type

- Backend: `LeadTypeEnum`, `leads.lead_type` migration, tag sync in `LeadService` / `LeadTagService`, Pest `LeadTypeTest`
- Frontend: lead form select, import field list, list/detail/board display
- Docs: Leads user + developer guides, tenant leads API

## Lead commission rate snapshot (2026-08-05)

Workspace users can have an optional **Default lead commission %** (`users.lead_commission_rate`). When a lead is assigned or reassigned via `POST /leads/{id}/assign`, the assignee’s rate is copied to `leads.commission_rate`; unassign clears it. Display and export only — no payout calculations.

- Backend: migrations, `TenantUserService`, `LeadService::assign`, API resources, CSV/XLSX export column, Pest `LeadCommissionRateTest`
- Frontend: Users create/edit field; read-only commission on lead list (when assigned) and detail drawer
- Docs: Users API, Leads developer + user guides

## Import equal distribute scoped to managed departments (2026-08-05)

Lead import **Automatically distribute** is limited to department managers. Eligible assignees are drawn only from members of active departments where the importer is `manager_id`. Non-managers cannot select the mode (API 422 + SPA disable). Bulk equal distribute is unchanged (org-wide). Login `/me` include `is_department_manager`.

## Lead High Priority dashboard chip (2026-08-05)

Staff with **leads.update** can toggle **High Priority** from the lead detail drawer. The Dashboard **High Priority** widget lists open-pipeline leads with priority **High** only.

**Behavior notes**

- Clearing the chip restores the previous priority when the chip was used to mark High in that browser tab (for example Urgent → High → Urgent). Otherwise clear falls back to Medium.
- **Breaking (dashboard):** Urgent open leads no longer appear on the High Priority widget. Use Leads filters for Urgent, or mark the lead High to surface it on the dashboard card.

- Backend: `high_priority` widget filter + Pest coverage
- Frontend: Overview chip with priority restore; Playwright pipeline flow asserts chip, dashboard card, and Urgent restore
- Docs: Leads / tenant application user guide, [Dashboard API](/api/tenant-v1-dashboard)

## Docs production build unblock (2026-08-05)

Docs CI publish to `build-artifacts` was failing the artifact secret scan on a placeholder FCM PEM example in [Push notifications](/deployment/notifications). The example no longer uses PEM armor headers, and the scanner only flags PEM headers that are followed by real base64 key material.

## Lead tags + Contacts On/Off Boarded (2026-08-05)

Multi-select disposition **tags** on Leads (full catalog CRUD + sort order), seeded defaults (Not Contacted, Contacted, No Response with per-tag auto follow-up days, Invalid Number, Not Interested, Not Applied, Follow Up Later with forced follow-up), badges on board/table/detail/forms, and filter by tag. Tags never change pipeline stage or lead status.

Contacts gain a lifecycle field separate from soft-delete: **On Boarded Clients** / **Off Boarded Clients** (KPIs, filters, form, detail). Lead convert defaults new contacts to on boarded. Trash wording (**Active only**) is unchanged.

- Backend: `lead_tags` + pivot, `PUT /leads/{id}/tags`, tag reorder/CRUD, `contacts.lifecycle_status`, Pest coverage
- Frontend: Manage tags dialog, tag picker + force follow-up UX, contacts lifecycle UI; Playwright `leads.tags.spec.ts`
- Docs: Leads/Contacts user + API + developer guides

## Tenant user impersonation (2026-08-05)

Same-workspace **Login as user** for Owners (permission `users.impersonate`): Users row menu → reason dialog → amber banner → **End impersonation** restores the actor session. Targets cannot be self or workspace Owner; nested impersonation is blocked. Central platform impersonation is unchanged.

Hardening: one active session per actor (prior target PAT revoked), revoke PAT on session delete, reject soft-deleted targets, persist impersonation metadata in `sessionStorage` for refresh/banner restore.

Platform CI note: Laravel 13 `#[AsCommand(name: 'db:seed')]` made stancl/tenancy’s `Seed` command clobber core `db:seed` (missing `--tenants` → Pest suite red). Backend re-registers framework `SeedCommand` after package boot.

- Backend: `user_impersonation_sessions`, `POST /users/{user}/impersonate`, `POST /user-impersonation/{id}/end`, additive permission sync
- Frontend: auth-store modes (`central` / `tenant-user`), Users dialog, AppLayout end routing; Playwright `users.impersonate.spec.ts` (tenant project)
- Docs: [Tenant Users API](/api/tenant-v1-users#user-impersonation-login-as-user), [Authentication](/developer-guide/authentication#impersonation-compatibility), [Tenant RBAC](/user-guide/tenant-rbac)

## Rotating dashboard inspire taglines (2026-08-05)

Central and tenant dashboards show a short curated inspirational line under the welcome greeting. A new line is picked on each visit (session-aware so the same line is not repeated back-to-back).

## Board drag-and-drop auto-saves (2026-08-03)

Kanban drag-and-drop on **Leads**, **Opportunities**, **Tasks**, and **ToDos** now saves the stage/status immediately (same as Calendar reschedule). Dropping a card no longer opens the detail drawer; click still opens it for edits. Cards without update permission remain view-only (non-draggable).

## Role permissions filtered by installed modules (2026-08-03)

Tenant **Roles** edit and the **Permissions matrix** only show core administration permissions plus groups for modules the workspace currently owns. Assigning a permission for an uninstalled module is rejected. Existing grants for a module that was later removed stay in the database (so reinstall can restore prior access) but stay hidden from the UI until the module is installed again.

## Module product tours (Phase 5) (2026-08-03)

Every tenant module list page includes a short product tour (driver.js) explaining how the module works.

- PageHeader help icon (`tourId`) — always re-runnable; first visit auto-prompts once via `localStorage`
- Shared helper + per-module step configs under `EloSync-Frontend/src/tours/` (Leads is the blueprint)
- Wired for nav modules: CRM, sales, billing, purchasing, inventory, accounting, financial reports, and HR (employees, departments, leave, attendance, payroll)
- Docs: [Module Tours](/developer-guide/module-tours); brief note in [Shared Layout](/user-guide/shared-layout)

## Native FCM channel + device tokens (Phase 4b) (2026-08-03)

Additive Firebase Cloud Messaging HTTP v1 delivery for closed/background devices, using the same `PlatformNotificationPayload` mapper as VAPID Web Push. No parallel notification framework; Firebase remains optional for local/dev.

- Backend: `FcmChannel`, `fcm_device_tokens` register/unregister API, env-based service-account credentials (`FCM_*`), graceful skip when unconfigured
- Shared wake trait: existing `SendsWebPushNotification` / `withWebPushChannel()` also enqueues FCM (including mention notifications)
- Frontend: registers an FCM web token when complete `VITE_FIREBASE_*` config is present; VAPID path unchanged
- Docs: deployment secrets + Forge checklist, architecture channels table, tenant API surface

## Web Push hardened (VAPID Phase 4a) (2026-08-03)

Standards browser Web Push is production-hardened for all existing notification types (including mentions).

- Ops: deploy docs require `VAPID_SUBJECT` / `VAPID_PUBLIC_KEY` / `VAPID_PRIVATE_KEY` and a supervised `emails,default` queue worker (Web Push rides the same notification jobs)
- Reliability: expired endpoints (`404`/`410`) pruned; SW registers with `updateViaCache: 'none'`, activates immediately, and re-syncs on `pushsubscriptionchange`; Profile / Notification Center prompt when re-subscribe is needed
- Click → HashRouter deep link via `PlatformNotificationPayloadMapper` `url`
- Channel skips cleanly when VAPID is unconfigured (database + Reverb unaffected)

## @mentions on Lead/Task notes (2026-08-03)

Mention teammates in **Lead notes** and **Task comments** with `@` autocomplete. Stable body syntax `@[Display Name](user:ID)` persists mention rows (`lead_note_mentions` / `task_note_mentions`) and notifies the mentioned user (skip self; idempotent per note+user).

- Types: `lead.mentioned` (database + broadcast + web push) / `task.mentioned` (database + web push)
- Optional mail gated by Settings → Notifications toggles `lead_mentioned` / `task_mentioned` (default off)
- SPA registry routes to the lead/task detail sheet; composer shared on lead Notes and task Comments tabs

## Leave self-service + salary deduction on approve (2026-08-03)

Staff (and managers) submit leave only for their linked active employee; admin/superadmin may create on behalf of others. Managers still approve others’ pending requests. Reject requires `review_notes`. Approve accepts optional `deduct_salary` (default `!leaveType.is_paid`); overriding the default requires notes. Payroll `PayPeriodCalculator` uses `deduct_salary` (legacy null rows fall back to `!is_paid`). Default staff role gains `leave-management.create` + `leave-management.update` (additive sync).

## Leave catalog authz (2026-08-03)

Staff `leave-management.create` / `update` remain for **leave requests** only. Leave **types** and **balances** writes require admin/owner. Staff balance lists are scoped to self; managers may view for review.

## Attendance self-service production hardening (2026-08-03)

- Staff cannot change attendance `status` (manager/admin only); self marks force Present
- Login and `/me` include `employee_id` for self-service UX
- Managers cannot approve their own leave requests
- Self check-in/out uses workspace timezone

## Attendance self-service (2026-08-03)

Staff linked to an active employee can mark their own attendance and check out; managers/admins can mark anyone and correct times/notes. Login auto check-in is unchanged. Staff lists are scoped to their own records. Default staff role gains `attendance.create` + `attendance.update` (additive sync for existing workspaces).

## Profile avatar upload (2026-08-03)

Users can upload a profile picture on **Profile** (Central and Tenant). The photo replaces initials in the topbar user menu and sidebar account chip.

- `POST/DELETE /api/{central|tenant}/v1/me/avatar` (multipart `file`: jpg/png/webp, max 2 MB)
- Login and `/me` payloads include nullable absolute `avatar_url` (API origin `/storage/...`)
- Avatars always store on the `public` disk (`FILESYSTEM_AVATAR_DISK`, default `public`) — never S3, even when `FILESYSTEM_DISK=s3`
- `storage:migrate-to-s3` skips `/avatars/` keys so profile photos stay on local public storage
- Persist `storage/app/public` across zero-downtime deploys (Forge shared storage) so avatars survive releases
- Tenant `users.avatar_path` column added; central already had `avatar_path`
- SPA resolves relative asset URLs against the API host so Vite/dev origins still show the photo

## Compact UI density + keyboard shortcuts (2026-08-03)

**Density**

- Admin shell tightened toward shadcn / Laravel starter density: Inter UI font, narrower sidebar (`w-60`), shorter topbar (`h-14`), smaller page titles, denser nav rows, tighter content padding and control heights.

**Keyboard shortcuts**

| Shortcut | Scope | Action |
|----------|-------|--------|
| `Ctrl/⌘B` | App shell | Collapse / expand sidebar (mobile: open/close drawer) |
| `Ctrl/⌘K` | App shell | Command palette (navigate pages) — unchanged |
| `N` | Active module list | Open **New** create dialog when permitted |
| `Ctrl/⌘F` | Active module list | Focus that module’s search field (not browser Find / not ⌘K) |

**Note:** Chromium reserves `Ctrl/⌘N` for a new browser window — web apps cannot override it. Create uses bare **`N`** when focus is not in an input.

Shortcuts are ignored while typing in inputs. Module pages register via `useModuleShortcuts` (mirror Leads). UI hints use `ShortcutHint` on New buttons and list search fields.

## Departments module (2026-08-03)

Marketplace HR module (`departments`, not default-included) for organizing users and employees:

- One User manager per department; one user may manage many departments
- Many-to-many membership for users and employees
- Admins see all departments; managers see managed departments + performance; staff see memberships
- Performance dashboard aggregates Leads/Tasks for linked users only (unlinked employees stay on the roster)
- Employee forms use multi-select `department_ids` when Departments is installed (legacy string column retained)
- Manager/member pickers include the signed-in user (Users list API omits self) so a solo owner can manage a department
- Security: tenant-scoped Exists for manager/members; org-wide-only manager assignment; `manage_members` required to sync memberships on create/update
- Playwright: `npm run test:e2e:departments`

Docs: [User Guide](/user-guide/departments), [Developer Guide](/developer-guide/departments), [API](/api/tenant-v1-departments), [Deployment](/deployment/departments).

## Create employee from existing user (2026-08-03)

Workspaces that installed **Employees** after creating users can now convert a login into a directory record:

- Users row action **Create employee record** (requires Employees module + `employees.create`)
- `POST /api/tenant/v1/users/{user}/create-employee` (user-row lock; inactive when the user is suspended)
- User list/show/update include nullable `employee_id`
- Race-safe active link via `employees.active_user_id` + unique `(tenant_id, active_user_id)`; soft delete frees the link for re-provision
- Salary remains on Payroll profiles (unchanged)

## Tenant email notification toggles (2026-08-03)

Workspace admins can enable or disable **event emails** under **Settings → Notifications**. Defaults are **all off** to reduce SMTP cost during MVP testing. In-app and web push channels are unchanged. Daily task digests, daily CRM summaries, and auth emails (password reset / verification) always send.

Toggles: task assigned, task completed/reopened, task mentioned, follow-up created, follow-up due/overdue, lead mentioned, meeting events, other module assignments.

## Workspace timezone convention + daily reminder gating (2026-08-03)

**Code**

- Task digest and daily CRM summary emails gated by **Daily Reminder Time** compare against the workspace timezone explicitly (`now($timezone)`), not the server/UTC process clock.
- Tenant `applyRuntimeConfig()` applies timezone before mail overlay and no longer drops workspace timezone when mail provider config fails.

**Docs convention**

- Canonical [Workspace timezone convention](/developer-guide/tenant-settings#timezone-and-scheduled-datetimes): one Settings → General timezone (e.g. `Asia/Karachi`) drives Daily Reminder Time, task dues, lead follow-ups, meetings/calendar, and attendance office hours / login check-in. No per-module timezone.
- Binding for **all current and future modules**: Module Development Standard principle + Definition of Done, Module Development Guide (Date and time), Module Architecture, and Platform Freeze Configuration row.
- User Guide Settings, Attendance, Tasks, Leads, Meetings, and Calendar pages cross-link that rule.

---

## HR user sync, login attendance, and payroll deductions (2026-08-02)

**Users ↔ Employees**

- Creating a workspace user can provision a linked **Employee** when the Employees module is installed (`create_employee`, default on). Suspend sets the linked employee to inactive; name/email updates sync to the employee record.

**Attendance**

- Tenant Settings → **Attendance** (when the module is installed): office start/end, grace minutes, work week days.
- Successful tenant login auto check-in for linked active employees (first login of the day; status `present` or new `late`).
- Attendance status enum adds `late`.
- Login check-in stores **IP** and optional **GPS coordinates** (`check_in_ip` / `check_in_latitude` / `check_in_longitude`); shown on the attendance detail sheet.

**Payroll**

- Pay runs deduct unpaid leave and unexcused absences from base salary using the working-day calendar; line breakdown fields: `working_days`, `unpaid_leave_days`, `absent_days`, `days_present`.

**Verification**

- Pest: attendance settings, login check-in, user→employee provision, pay-period calculator. Docs and UI updated for settings, attendance, payroll, and users.

---

## Phase 7 HR — Employees, Leave Management, Attendance, Payroll (2026-08-01)

**Architecture**

- Shipped four free Marketplace SKUs under category `hr` (sort `70`): **Employees** (`employees`), **Leave Management** (`leave-management`, sort `20`), **Attendance** (`attendance`, sort `30`), and **Payroll** (`payroll`, sort `40`). All are opt-in and non-billable.
- Leave Management, Attendance, and Payroll hard-depend on Employees (`module_dependencies`). Payroll optionally depends on Accounting for pay-run journal posting.
- Roadmap capabilities (directory, leave types/balances/requests, daily attendance, profiles, pay runs) live inside these four SKUs — not separate Marketplace modules.

**Domain**

- Employees directory with employment type/status, optional workspace user link, soft delete, and stats KPIs.
- Leave types, per-year balances, and leave requests with `draft → pending → approved|rejected` (cancel from draft/pending); approve applies days to balances under `lockForUpdate()`.
- Attendance records unique per employee/date with check-in/out and presence status (`present` / `absent` / `half_day` / `remote`).
- Payroll profiles (one per employee) and pay runs that auto-generate lines from active profiles; lifecycle `draft → approved → paid`; optional soft post to a draft Accounting journal (expense debit / liability credit).

**Security & production readiness (2026-08-02)**

- Full security audit: [`/deployment/hr-phase7-security-audit`](/deployment/hr-phase7-security-audit) · ops readiness: [`/deployment/hr-phase7-production-readiness`](/deployment/hr-phase7-production-readiness).
- Leave: balance upsert RBAC, days capped to date range, insufficient-balance reject on approve, approved requests not soft- **or** force-deletable, `remaining` always derived, transition locks.
- Payroll: pay-run approve/pay/post `lockForUpdate`, line gross `min:0`, journal accounts must be expense/liability; default **staff** no longer has `payroll.view`.
- Employees: unique `user_id` link; Attendance: `check_out >= check_in`.
- Re-verification: companion PR CI green (Backend #72 QG+Pest, Frontend #66, Docs #75); headed Playwright Employees/Leave/Attendance/Payroll **6/6 each**; **GO** for opt-in staging → production after staff-role re-sync.

**Frontend & verification**

- HR nav group with Employees / Leave / Attendance / Payroll UI; API clients, query keys, and permissions wired for module pages.
- Playwright: `test:e2e:employees` · `leave-management` · `attendance` · `payroll` (modules + authz). Pest under `tests/Feature/Tenant/Employee`, `Leave`, `Attendance`, and `Payroll`.

**Docs**

- User / developer / deployment / API guides for all four SKUs; roadmap, module-dependencies, and `database.md` HR tables updated; Phase 7 HR security audit + production readiness pages.

---

## Phase 6 Finance — Accounting + Financial Reports (2026-08-01)

**Architecture**

- Shipped two free Marketplace SKUs under category `finance` (sort `60`): **Accounting** (`accounting`, sort `10`) and **Financial Reports** (`financial-reports`, sort `20`). Both are opt-in and non-billable.
- Roadmap capabilities Accounts / Journals / General Ledger live inside **Accounting**; Trial Balance / P&L / Balance Sheet live in **Financial Reports**.
- Financial Reports hard-depends on Accounting (`module_dependencies`).

**Domain**

- Chart of accounts (`accounts`) with starter system CoA on first list; journal headers/lines with balanced debit/credit validation; lifecycle `draft → post → void` (void excluded from GL/reports).
- General ledger inquiry aggregates posted lines (no balance cache), **paginated** (default 100 / max 500) with period opening/closing balances. Manual double-entry only — no auto-post from Billing/Purchasing/Inventory; single currency.
- Production hardeners: journal `post`/`void` use `lockForUpdate()` transactions; system account `code` locked in API; report/GL query dates FormRequest-validated; CoA seed race-safe.

**Frontend & verification**

- Finance nav: Accounts, Journals, General Ledger, Financial Reports; dual module/permission gates.
- Accounts trash/restore/force-delete UX; journal void confirm + optional reason; GL pagination.
- Playwright (per module, headed-ready): shared-session human suites (`accounting.modules` / `financial-reports.modules`), authz/security (`*.authz`), smoke (`*.workflow`); combined `test:e2e:finance` / `test:e2e:finance:headed`.
- Pest: balance/post/void, cross-tenant isolation, double-post/void-draft, GL pagination, FR module gate + date validation.

**Docs**

- User / developer / deployment / API guides for both SKUs; roadmap, module-dependencies, and `database.md` finance tables updated.

---

## Marketplace filters and dependency enable (2026-08-01)

- Tenant Marketplace adds filter chips for **Installed**, **Available**, **Paid**, and **Free** (combinable: install status × pricing).
- Module detail drawer shows required-dependency fee and an **Install** / **Subscribe** action when a hard dependency is missing. Paid dependencies open that module’s subscribe flow (billing cycle + checkout); free dependencies install in place.
- Tenant (and Central) marketplace show payloads enrich `required_modules` / `optional_modules` / `missing_required_modules` with `is_billable`, prices, and install flags.

---

## Tenant currency defaults + Products as services (2026-08-01)

**Currency UX**

- Money forms (invoices, estimates, quotations, opportunities, contracts, payments, expenses, purchase orders) and Products/Vendors currency fields now use the shared searchable currency list from Settings (`currencyOptions`), not a five-code hard-coded dropdown or free-text code.
- Create dialogs default currency to the tenant workspace currency from Settings (fallback `USD`). Edit keeps the record’s existing currency. Credit notes still inherit currency from the selected invoice; their bare create fallback also uses the tenant currency.

**Products as services**

- The Products catalog is documented and labeled for both goods and services. Services use the same catalog with **Track stock** turned off; Inventory continues to manage only stock-tracked items. No new product/service type column.

---

## Phase 5 Inventory (2026-08-01)

**Architecture**

- Shipped three free Marketplace SKUs under the new `inventory` category (category sort `50`): **Products** (`10`), **Warehouses** (`20`), and **Inventory** (`30`). All are opt-in, non-billable, and not default-included; catalog module count increases from **20 to 23**.
- Inventory has a required hard dependency on Products. Warehouses is a soft Inventory integration: its UI CRUD remains module-gated while `ensureDefaultWarehouse()` supplies active default code `MAIN` to operations that omit a location.
- Products provides categories, stock-tracking flags, notes/activity, and nullable `product_id` integration on Purchase Order lines. Warehouses provides locations, notes/activity, and guards against deleting the sole default warehouse.

**Stock and purchasing**

- Added per-product/per-warehouse `stock_levels`, immutable `stock_movements`, and draftable `stock_transfers` with line items. `StockService` is the sole stock mutation boundary, using transactions and `lockForUpdate()` to maintain a non-negative balance and movement ledger.
- Stock adjustment types are `in`, `out`, and `adjust`; transfers follow `draft → in_transit → completed|cancelled` and post paired stock movements only on completion.
- Purchase Order lines now optionally link a Product. A **received** Purchase Order posts stock-in once for linked products with `track_stock=true` when Products and Inventory are entitled; `partially_received` remains acknowledgement-only. Receipt may select `warehouse_id` or use the default.
- PO receive integrity: `POST …/status` with `received` / `partially_received` routes through `receive()` (same stock path as `/receive`); status + stock post share one transaction with `lockForUpdate()` on the PO so concurrent receives cannot double-post and a failed stock post does not leave the PO stuck as received.

**Frontend, verification, and docs**

- Added Products, Warehouses, and Inventory tenant pages using the existing AppLayout, entitlement/permission-gated navigation, services, types, query keys, forms, detail sheets, and shared states.
- Added Pest coverage under `tests/Feature/Tenant/Product`, `Warehouse`, and `Inventory`, plus Playwright commands `test:e2e:products`, `test:e2e:warehouses`, `test:e2e:inventory`, and shared-session `test:e2e:inventory-phase` / `test:e2e:inventory-phase:headed` (Products → Warehouses → Stock → PO receive, with form validation and human-mistake paths under one login).
- Added User, Developer, Deployment, and Tenant API guides; updated module dependencies, database dictionary, Purchase Order receiving documentation, roadmap, changelog, and documentation sidebars.

**Out of scope**

- Serial/lot tracking, inventory valuation, and COGS are not included in Phase 5.

---

## Expenses module + Purchase Order convert (2026-08-01)

**Architecture**

- Third and final Phase 4 (Purchasing) module (backend model `Expense`) — a standalone operational-expense record: single amount (no line items), category, optional links to a Vendor and/or Purchase Order. Flat Laravel, `module:expenses` + Spatie RBAC, mirrors the simplified Estimate/Payment notes/timeline/assignee-scope/status-machine pattern.
- **No hard `module_dependencies`** — Expenses installs standalone. `vendor_id` and `purchase_order_id` are both nullable and validated only at the point of use (`LinkableVendor`, new `LinkablePurchaseOrder` rule) when the corresponding module (`vendors` / `purchase-orders`) is entitled — a **soft** dependency, unlike Purchase Orders' hard dependency on Vendors. **Free Marketplace opt-in** — catalog category `purchasing`, `is_default_included=false` / `is_billable=false`, `sort_order=30` (after Purchase Orders' `20`).
- Status workflow `draft → submitted → approved|rejected`, `approved → paid`, `draft|submitted → cancelled` via `ExpenseStatusEnum::allowedTransitions()`; `rejected`/`paid`/`cancelled` are terminal. Only `draft` expenses can have their fields edited — workflow actions (submit/approve/reject/pay/cancel) remain available regardless.
- **Convert a Purchase Order to an Expense** (`POST /purchase-orders/{id}/convert`) — the deferred Phase 4 Milestone 2 feature, now shipped as part of Milestone 3. One-way, one-time: creates a **draft** `Expense` from a `sent`/`partially_received`/`received` purchase order (`title`, `amount`←`total`, `tax_amount`←`tax_total`, `currency`, `vendor_id`, `assigned_to`, `notes` copied; `category` always `other`). Re-running the conversion is blocked by an existing `Expense` row for that `purchase_order_id` (including soft-deleted). Gated by a new **soft, call-time** entitlement check for the Expenses module inside `PurchaseOrderService::convertToExpense()` — not a `module_dependencies` row — so Purchase Orders keeps working with Expenses uninstalled; only the convert endpoint 422s until Expenses is installed. New permission `purchase-orders.convert`.

**Backend**

- Tables: `expenses`, `expense_notes`, `expense_activities`
- Auto-numbered (`EXP-00001`, prefix from new `expenses_number_prefix` tenant setting, retried on duplicate via the shared `RetriesOnDuplicateNumber` trait)
- Enums: `ExpenseCategoryEnum` (`travel`, `office`, `software`, `utilities`, `other`), `ExpenseStatusEnum` (`draft`, `submitted`, `approved`, `rejected`, `paid`, `cancelled`), `ExpenseActivityTypeEnum` (`Created`, `Updated`, `Assigned`, `StatusChanged`, `NoteAdded`, `Deleted`, `Restored`)
- Permissions: `expenses.view|create|update|delete|restore|force.delete|assign|submit|approve|reject|pay|cancel`
- Model (`Expense`, `BelongsToTenant`, soft deletes, UUID, `LogsActivity`) + factories, controller, form requests, API resources, policy (assignee-scoped view/update/submit/cancel; approve/reject/pay are **not** assignee-scoped), service (`ExpenseService`: numbering, status machine, notes, timeline, assign), events, `AppServiceProvider`-registered event subscriber (audit + assignment notification)
- New `LinkablePurchaseOrder` rule (mirrors `LinkableVendor`) — validates `purchase_order_id` belongs to the tenant and the Purchase Orders module is entitled, only when a value is supplied
- `PurchaseOrderService::convertToExpense()` mirrors `EstimateService::convert()`'s draft-creation pattern but swaps the hard-dependency check for a soft `EntitlementService::hasModule()` check; new `PurchaseOrderActivityTypeEnum::Converted` timeline entry and `PurchaseOrderConverted` event
- Catalog registration (no `module_dependencies` row) via `DefaultModuleRegistrar` migration (migrate-only); permissions + default role map additive migrations for both `expenses.*` and `purchase-orders.convert`
- `expenses_number_prefix` added to `TenantSettingDefinitions` and `UpdateTenantSettingsRequest` validation
- Pest: `tests/Feature/Tenant/Expense/ExpenseTest.php` (CRUD, soft FK validation against module entitlement, status workflow, assignee scoping, module gate), Purchase Order convert coverage added to `PurchaseOrderTest.php` (entitled vs blocked, one-time conversion, status guard)
- Module counts bumped from 19 → 20 across `MarketplaceCatalogTest`, `TenantProvisioningTest`, `TenantAuthTest` fixtures

**Frontend**

- `src/pages/expenses/` — list page (KPIs: total, mine, draft/submitted/approved/rejected/paid, approved & paid value; status/category/vendor/PO/assignee filters, DataTable), create/edit form dialog (category select, amount, tax amount, currency, expense date, notes, optional vendor/purchase order `SearchableSelect` pickers rendered only when the corresponding module is entitled and viewable), detail sheet (overview/notes/timeline tabs; submit/approve/reject/pay/cancel/assign/notes/edit (draft only))
- Added to the existing tenant sidebar **Purchasing** group, after Purchase Orders
- `expenseService`, `QUERY_KEYS.expenses`, `PERMISSIONS.expenses`
- Purchase order detail sheet: new **Convert to expense** action (permission `purchase-orders.convert`, visible only when the PO status is convertible, the Expenses module is entitled, and it hasn't already been converted) with a confirm dialog; shows a link to the resulting expense under "Related records" once converted
- Notification registry: `expense.assigned` → `/expenses?expense={id}`
- Playwright: `e2e/tests/expenses/expenses.workflow.spec.ts` (`npm run test:e2e:expenses`) — enables `vendors` + `purchase-orders` + `expenses`, covers KPI smoke, create/submit/approve/pay workflow, and end-to-end PO → Expense conversion

**Docs**

- [expenses-overview.md](/user-guide/expenses-overview) / [expenses.md](/user-guide/expenses) (+ [developer](/developer-guide/expenses) / [production](/deployment/expenses))
- [api/tenant-v1-expenses.md](/api/tenant-v1-expenses); [api/tenant-v1-purchase-orders.md](/api/tenant-v1-purchase-orders) updated with the convert endpoint
- [purchase-orders-overview.md](/user-guide/purchase-orders-overview) / [purchase-orders.md](/user-guide/purchase-orders) updated — convert-to-expense moved from deferred to shipped
- [Module Dependencies](/architecture/module-dependencies) updated — Expenses' soft dependencies on Vendors/Purchase Orders, and Purchase Orders' soft use of Expenses for convert, both marked shipped
- [Product Roadmap](/getting-started/product-roadmap) — Expenses marked shipped; **Phase 4 — Purchasing goal Achieved**

**Deferred**

- Receipt attachments, reimbursements, GL posting, multi-line expenses (all explicitly out of scope for this MVP)

---

## Purchase Orders module (2026-08-01)

**Architecture**

- Second Phase 4 (Purchasing) module — Milestone 2, header + line-item procurement documents a tenant issues to its own vendors (backend model `PurchaseOrder`). Flat Laravel, `module:purchase-orders` + Spatie RBAC, mirrors the Estimates notes/timeline/assignee-scope/lines/status-machine pattern, swapping Estimates' optional related-record pickers for a single **required** `vendor_id`.
- **Hard dependency on Vendors** — same pattern as Estimates → Invoices; Marketplace blocks installing Purchase Orders until a workspace already has Vendors entitled (every purchase order requires a vendor). **Free Marketplace opt-in** — catalog category `purchasing`, `is_default_included=false` / `is_billable=false`, `sort_order=20` (after Vendors' `10`).
- Status workflow `draft → sent → partially_received|received|cancelled` (also `sent → cancelled`, `partially_received → received|cancelled`); `received`/`cancelled` are terminal. **Receiving is acknowledgement only** — no Inventory stock posting (no Inventory module exists on this platform). Convert-to-expense is deferred to Phase 4 Milestone 3.

**Backend**

- Tables: `purchase_orders`, `purchase_order_lines`, `purchase_order_notes`, `purchase_order_activities`
- Auto-numbered (`PO-00001`, prefix from `purchase_orders_number_prefix` tenant setting, retried on duplicate via the shared `RetriesOnDuplicateNumber` trait)
- Enums: `PurchaseOrderStatusEnum` (`draft`, `sent`, `partially_received`, `received`, `cancelled`), `PurchaseOrderActivityTypeEnum` (`Created`, `Updated`, `Assigned`, `StatusChanged`, `NoteAdded`, `Deleted`, `Restored`)
- Permissions: `purchase-orders.view|create|update|delete|restore|force.delete|assign|send|receive|cancel`
- Model + factories, controller, form requests, API resources, policy (assignee-scoped view/update/send/receive/cancel), service (`PurchaseOrderService`, `syncLines`/`recalculateTotals` like Estimates; `receive()` only accepts `partially_received`/`received`), events, `AppServiceProvider`-registered event subscriber (audit + assignment notification)
- `LinkableVendor` rule — `vendor_id` is required, tenant-scoped, and validates the Vendors module is entitled
- Catalog registration + `module_dependencies` row on `vendors` via `DefaultModuleRegistrar` migrations (migrate-only); permissions + default role map additive migrations
- `purchase_orders_number_prefix` added to `UpdateTenantSettingsRequest` validation (was previously stripped, causing `updateMany` to receive `null`)
- Pest: `tests/Feature/Tenant/PurchaseOrder/PurchaseOrderTest.php`, `tests/Feature/Central/Module/PurchaseOrdersModuleDependencyTest.php`

**Frontend**

- `src/pages/purchase-orders/` — list page (KPIs: total, mine, draft, sent, partially received, received; status/vendor/assignee filters, DataTable), create/edit form dialog (required vendor `SearchableSelect`, currency, order date, expected date, notes, line items editor with live subtotal/tax/total preview), detail sheet (overview/lines/notes/timeline tabs; send/mark partially received/mark received/cancel/assign/notes/edit (draft only))
- Added to the existing tenant sidebar **Purchasing** group, after Vendors
- `purchaseOrderService`, `QUERY_KEYS.purchaseOrders`, `PERMISSIONS.purchaseOrders`
- Notification registry: `purchase-order.assigned` → `/purchase-orders?purchase_order={id}`
- Playwright: `e2e/tests/purchase-orders/purchase-orders.workflow.spec.ts` (`npm run test:e2e:purchase-orders`) — enables both `vendors` and `purchase-orders` modules, creates a vendor, creates a purchase order, verifies status transitions (draft → sent → partially received → received), checks the timeline, then deletes it

**Docs**

- [purchase-orders-overview.md](/user-guide/purchase-orders-overview) / [purchase-orders.md](/user-guide/purchase-orders) (+ [developer](/developer-guide/purchase-orders) / [production](/deployment/purchase-orders))
- [api/tenant-v1-purchase-orders.md](/api/tenant-v1-purchase-orders)
- [Module Dependencies](/architecture/module-dependencies) updated — Purchase Orders → Vendors marked shipped
- [Product Roadmap](/getting-started/product-roadmap) — Purchase Orders marked shipped in Phase 4; Expenses remains Planned

**Deferred**

- Convert a purchase order to an Expense (Phase 4 Milestone 3), Inventory stock posting on receipt, per-line partial receiving, purchase order PDFs / e-mail delivery to vendors, dashboard widgets for Purchase Orders

---

## Vendors module (2026-08-01)

**Architecture**

- First Phase 4 (Purchasing) module and Milestone 1 of that phase — a workspace directory of suppliers (backend model `Vendor`, first-class entity, **no** relationship to Contacts unlike Companies). Flat Laravel, `module:vendors` + Spatie RBAC, mirrors the Companies notes/timeline/assignee-scope pattern.
- Introduces a new Marketplace category: `purchasing` (**Purchasing**), `category_sort_order=40`. **Free Marketplace opt-in** — `is_default_included=false` / `is_billable=false`, `sort_order=10`.
- No `industry`, `source`, `source_meta`, or `contacts` relationship (unlike Companies). Adds `tax_id`, `payment_terms`, `currency` (max 3 chars), and a `status` enum (`active`/`inactive`, default `active`).

**Backend**

- Tables: `vendors`, `vendor_notes`, `vendor_activities`
- Enums: `VendorStatusEnum` (`active`, `inactive`), `VendorActivityTypeEnum` (`Created`, `Updated`, `Assigned`, `NoteAdded`, `Deleted`, `Restored`)
- Permissions: `vendors.view|create|update|delete|restore|force.delete|assign`
- Model + factories, controller, form requests, API resources, policy, service (search includes `tax_id`; stats: `total_vendors`, `my_vendors`, `unassigned`, `active`, `inactive`, `scope`), events, `AppServiceProvider`-registered event subscriber (audit + assignment notification)
- Catalog registration (new `purchasing` category + `vendors` module) via `DefaultModuleRegistrar` migration (migrate-only); permissions + default role map additive migrations
- Pest: `tests/Feature/Tenant/Vendor/VendorTest.php` (mirrors `CompanyTest`, includes module gate coverage)

**Frontend**

- `src/pages/vendors/` — list page (KPIs: total, my vendors, unassigned, active, inactive; status + assignee filters, DataTable), create/edit form dialog (name, email, phone, website, address, tax ID, payment terms, currency, status, assignee), detail sheet (overview/notes/activity tabs)
- New tenant sidebar **Purchasing** group (after Billing), with Vendors (Truck icon)
- `vendorService`, `QUERY_KEYS.vendors`, `PERMISSIONS.vendors`
- Notification registry: `vendor.assigned` → `/vendors?vendor={id}`
- Playwright: `e2e/tests/vendors/vendors.workflow.spec.ts` (`npm run test:e2e:vendors`) — enables the `vendors` module, creates a vendor, verifies KPI cards, notes, and activity timeline, then deletes it

**Docs**

- [vendors-overview.md](/user-guide/vendors-overview) / [vendors.md](/user-guide/vendors) (+ [developer](/developer-guide/vendors) / [production](/deployment/vendors))
- [api/tenant-v1-vendors.md](/api/tenant-v1-vendors)
- [Module Dependencies](/architecture/module-dependencies) updated — Purchase Orders → Vendors (required, design) and Expenses → Vendors (optional, design) documented ahead of those modules shipping
- [Product Roadmap](/getting-started/product-roadmap) — Vendors marked shipped in Phase 4, Purchase Orders and Expenses expanded with designed MVP capability bullets

**Deferred**

- Purchase Orders (Phase 4 Milestone 2), Expenses (Phase 4 Milestone 3), vendor scorecards/performance tracking, vendor portal, vendor import/export, dashboard widgets, communication template placeholders

---

## Phase 3 Billing production hardening (2026-08-01)

**Security / ledger integrity**

- Payment `post()` now requires each allocated invoice to be active Sent/Partial, rejects allocations above `balance_due`, and rejects currency mismatches; soft-deleted invoices cannot be paid.
- Invoice void limited to Draft/Sent with zero `amount_paid` / `amount_credited` (Partial→Void removed).
- Credit note `apply()` requires Sent/Partial invoice and credit total ≤ `balance_due`.
- Unique `(tenant_id, number)` indexes on customer invoices/payments/credit notes and estimates, with create-time duplicate-number retry.

**UX / CI**

- Payments list supports `?invoice=` deep-link (mirrors Credit Notes); invoice detail links through.
- Docs Quality Gate: raised Vite `chunkSizeWarningLimit` and excluded Rollup chunk-size advisories from WARNING grep.
- Pest expectations updated for `todos` as a third default-included module (unblocks Backend CI).

## Estimates module (2026-07-31)

**Architecture**

- Fourth and final Phase 3 (Billing) module — pre-sale cost estimates a tenant issues to its own customers (backend model `Estimate`, no `Customer` prefix — distinct naming from Invoices/Payments/Credit Notes since there's no equivalent Central concept to collide with). Flat Laravel, `module:estimates` + Spatie RBAC, mirrors the Credit Notes/Invoices notes/timeline/assignee-scope/lines pattern, plus a Quotations-shaped status machine.
- **Hard dependency on Invoices** — same pattern as Payments/Credit Notes; Marketplace blocks installing Estimates until a workspace already has Invoices entitled (converting an estimate always creates a `CustomerInvoice`). **Free Marketplace opt-in** — catalog category `billing`, `is_default_included=false` / `is_billable=false`, `sort_order=40` (after Credit Notes' `30`).
- Estimates introduces a **convert-to-invoice** action (`POST /estimates/{id}/convert`) — the first Phase 3 action that creates a row in a *different* module's table. Adds the `customer_invoices.estimate_id` foreign key (the nullable column already existed from the Invoices migration; this module adds the constraint once `estimates` exists).
- Optional soft links to Contacts, Companies, Opportunities, and Quotations — each validated only when that module is entitled, no hard dependency rows for these.

**Backend**

- Tables: `estimates`, `estimate_lines`, `estimate_notes`, `estimate_activities`
- Auto-numbered (`EST-00001`, prefix from `estimates_number_prefix` tenant setting)
- Status workflow `draft → sent → accepted|rejected|expired` (`EstimateStatusEnum`, identical shape to `QuotationStatusEnum`); disallowed transitions return a 422 validation error
- `convertToInvoice()` copies the estimate's lines into a new draft `CustomerInvoice` via `CustomerInvoiceService::create()`, links it back via `estimate_id`, marks the estimate `accepted` if not already, and rejects a second conversion attempt
- Permissions: `estimates.view|create|update|delete|restore|force.delete|assign|send|accept|convert`
- Model + factories, controller, form requests, API resources, policy, service, events (incl. `EstimateConverted`), `AppServiceProvider`-registered event subscriber (audit + assignment notification)
- Catalog registration + `module_dependencies` row via `DefaultModuleRegistrar` migrations (migrate-only); permissions + default role map additive migrations
- Pest: `tests/Feature/Tenant/Estimate/EstimateTest.php`, `tests/Feature/Central/Module/EstimatesModuleDependencyTest.php`
- Fixed a pre-existing MySQL "identifier name too long" bug (index names exceeding the 64-character limit) in the `customer_invoice_activities`, `customer_payment_activities`, and `customer_credit_note_activities` migrations, plus the `customer_payment_allocations` unique constraint and the `customer_credit_note_notes` / `customer_credit_note_lines` indexes — discovered while migrating this batch on real MySQL; all now use explicit shortened index names

**Frontend**

- `src/pages/estimates/` — list page (KPIs incl. Accepted value, Converted badge, filters, DataTable), create/edit form dialog (contact/company pickers, opportunity picker with quotation picker filtered by the selected opportunity, line items editor), detail sheet (overview/lines/notes/timeline tabs; send/accept/reject/**convert to invoice**/assign/notes)
- Added to the existing tenant sidebar **Billing** group, after Credit Notes
- `estimateService`, `QUERY_KEYS.estimates`, `PERMISSIONS.estimates`
- Notification registry: `estimate.assigned` → `/estimates?estimate={id}`
- Playwright: `e2e/tests/estimates/estimates.workflow.spec.ts` (`npm run test:e2e:estimates`) — enables both `invoices` and `estimates` modules, creates an estimate, sends and accepts it, converts it to an invoice, confirms the conversion dialog, and verifies the resulting invoice + estimate timeline via the API

**Docs**

- [estimates-overview.md](/user-guide/estimates-overview) / [estimates.md](/user-guide/estimates) (+ [developer](/developer-guide/estimates) / [production](/deployment/estimates))
- [api/tenant-v1-estimates.md](/api/tenant-v1-estimates)
- [Module Dependencies](/architecture/module-dependencies) updated — Estimates → Invoices marked shipped
- [Product Roadmap](/getting-started/product-roadmap) — Estimates marked shipped in Phase 3, **completing Phase 3 — Billing** (Invoices, Payments, Credit Notes, Estimates all shipped)

**Deferred**

- Estimate PDF export / e-mail delivery, reversing a conversion (one-way, one-time), multi-currency conversion, approval workflow beyond the status enum

---

## Credit Notes module (2026-07-31)

**Architecture**

- Third Phase 3 (Billing) module — credit notes a tenant issues against its own customer invoices (backend model `CustomerCreditNote`, distinct from Central's own platform-billing `credit_notes` ledger). Flat Laravel, `module:credit-notes` + Spatie RBAC, mirrors the Payments/Invoices notes/timeline/assignee-scope pattern.
- **Hard dependency on Invoices** — same pattern as Payments; Marketplace blocks installing Credit Notes until a workspace already has Invoices entitled. **Free Marketplace opt-in** — catalog category `billing`, `is_default_included=false` / `is_billable=false`, `sort_order=30` (after Payments' `20`).
- Credit Notes introduces a first-class **lines** child table (`customer_credit_note_lines`), like Invoices — `subtotal`/`tax_total`/`total` computed server-side from lines.
- **Issuing** a draft credit note locks its content; **applying** an issued credit note adds its `total` to the linked invoice's `amount_credited` and recalculates `balance_due` via `CustomerInvoice::recalculateBalanceFromAmounts()` — unlike Payments, this does **not** drive the invoice `status`. **Voiding** is only reachable from `draft`/`issued` (before any invoice balance has been touched).

**Backend**

- Tables: `customer_credit_notes`, `customer_credit_note_lines`, `customer_credit_note_notes`, `customer_credit_note_activities`
- Auto-numbered (`CN-00001`, prefix from `credit_notes_number_prefix` tenant setting)
- Status workflow `draft → issued → applied`, with `void` from `draft`/`issued` (`CustomerCreditNoteStatusEnum`); disallowed transitions return a 422 validation error
- Permissions: `credit-notes.view|create|update|delete|restore|force.delete|assign|issue|apply|void`
- Model + factories, controller, form requests, API resources, policy, service, events, `AppServiceProvider`-registered event subscriber (audit + assignment notification)
- Catalog registration + `module_dependencies` row via `DefaultModuleRegistrar` migrations (migrate-only); permissions + default role map additive migrations
- Pest: `tests/Feature/Tenant/CustomerCreditNote/CustomerCreditNoteTest.php`, `tests/Feature/Central/Module/CreditNotesModuleDependencyTest.php`

**Frontend**

- `src/pages/credit-notes/` — list page (KPIs incl. Applied total, filters, DataTable), create/edit form dialog (invoice picker driving default currency/contact/company, line items editor), detail sheet (overview/lines/notes/timeline; issue/apply/void/assign/notes)
- Added to the existing tenant sidebar **Billing** group, after Payments — kept separate from Central Billing nav
- `customerCreditNoteService`, `QUERY_KEYS.customerCreditNotes`, `PERMISSIONS.customerCreditNotes`
- Invoice detail sheet: new "Credit notes" link to `/credit-notes?invoice={id}` when Credit Notes is entitled + `credit-notes.view` is granted
- Notification registry: `customer_credit_note.assigned` → `/credit-notes?credit-note={id}`
- Playwright: `e2e/tests/credit-notes/credit-notes.workflow.spec.ts` (`npm run test:e2e:credit-notes`) — enables both `invoices` and `credit-notes` modules, creates and sends an invoice, creates a credit note against it, issues and applies it, and verifies the invoice's `amount_credited`/`balance_due` via the API

**Docs**

- [credit-notes-overview.md](/user-guide/credit-notes-overview) / [credit-notes.md](/user-guide/credit-notes) (+ [developer](/developer-guide/credit-notes) / [production](/deployment/credit-notes))
- [api/tenant-v1-credit-notes.md](/api/tenant-v1-credit-notes)
- [Module Dependencies](/architecture/module-dependencies) updated — Credit Notes → Invoices marked shipped
- [Product Roadmap](/getting-started/product-roadmap) — Credit Notes marked shipped in Phase 3; Estimates remains Planned
- Invoices/Payments docs updated to reflect that `amount_credited`/`balance_due` are now driven by Credit Notes rather than "still planned"

**Deferred**

- Estimates, refunding an already-applied credit note, credit note PDF export / e-mail delivery, standalone credit notes not tied to an invoice, multi-currency conversion

---

## Payments module (2026-07-31)

**Architecture**

- Second Phase 3 (Billing) module — customer payments a tenant receives from its own customers (backend model `CustomerPayment`, distinct from Central platform-billing Payments ledger). Flat Laravel, `module:payments` + Spatie RBAC, mirrors the Invoices notes/timeline/assignee-scope pattern.
- **Hard dependency on Invoices** — the first Phase 3 module to declare a required `module_dependencies` row; Marketplace blocks installing Payments until a workspace already has Invoices entitled. **Free Marketplace opt-in** — catalog category `billing`, `is_default_included=false` / `is_billable=false`, `sort_order=20` (after Invoices' `10`).
- Payments introduces a first-class **allocations** child table (`customer_payment_allocations`) linking a payment to one or more invoices; allocations are stored on draft payments but only applied to invoice balances once **posted**.
- Posting/voiding a payment drives the previously read-only Invoice balance fields: `amount_paid` / `balance_due` and the `sent → partial|paid` status transition (via `CustomerInvoice::recalculateBalanceFromAmounts()`), closing the gap called out in the Invoices changelog entry above.

**Backend**

- Tables: `customer_payments`, `customer_payment_allocations`, `customer_payment_notes`, `customer_payment_activities`
- Auto-numbered (`PAY-00001`, prefix from `payments_number_prefix` tenant setting)
- Status workflow `draft → posted → void` (`CustomerPaymentStatusEnum`); disallowed transitions return a 422 validation error
- Permissions: `payments.view|create|update|delete|restore|force.delete|assign|post|void`
- Model + factories, controller, form requests, API resources, policy, service, events, `AppServiceProvider`-registered event subscriber (audit + assignment notification)
- Catalog registration + `module_dependencies` row via `DefaultModuleRegistrar` migrations (migrate-only); permissions + default role map additive migrations
- Pest: `tests/Feature/Tenant/CustomerPayment/CustomerPaymentTest.php`, `tests/Feature/Central/Module/PaymentsModuleDependencyTest.php`

**Frontend**

- `src/pages/payments/` — list page (KPIs incl. Posted total, filters, DataTable), create/edit form dialog (amount/method/paid-at/reference, contact/company/assignee pickers, allocations editor against invoices), detail sheet (overview/allocations/notes/timeline tabs; post/void/assign/notes)
- Added to the existing tenant sidebar **Billing** group, after Invoices — kept separate from Central Billing nav
- `customerPaymentService`, `QUERY_KEYS.customerPayments`, `PERMISSIONS.customerPayments` — named distinctly from the pre-existing Central `paymentService` / `PERMISSIONS.payments` (platform subscription billing)
- Invoice detail sheet: new "Related payments" link to `/payments` when Payments is entitled + `payments.view` is granted
- Notification registry: `customer_payment.assigned` → `/payments?payment={id}`
- Playwright: `e2e/tests/payments/payments.workflow.spec.ts` (`npm run test:e2e:payments`) — enables both `invoices` and `payments` modules, creates an invoice, records a payment with an allocation, posts it, verifies the invoice balance/status updates, voids it, and verifies the reversal

**Docs**

- [payments-overview.md](/user-guide/payments-overview) / [payments.md](/user-guide/payments) (+ [developer](/developer-guide/payments) / [production](/deployment/payments))
- [api/tenant-v1-payments.md](/api/tenant-v1-payments)
- [Module Dependencies](/architecture/module-dependencies) updated — Payments → Invoices marked shipped (was backend-only)
- [Product Roadmap](/getting-started/product-roadmap) — Payments marked shipped in Phase 3; Credit Notes/Estimates remain Planned
- Invoices docs updated to reflect that `amount_paid`/`balance_due` are now driven by Payments rather than "reserved for a future module"

**Deferred**

- Credit Notes (`amount_credited`), Estimates, partial refunds of a posted payment, online payment-gateway capture, multi-currency conversion

---

## Invoices module (2026-07-31)

**Architecture**

- First Phase 3 (Billing) module — customer invoices a tenant sends to its own customers (backend model `CustomerInvoice`, distinct from Central platform-billing `Invoice`). Flat Laravel, `module:invoices` + Spatie RBAC, mirrors the Quotations notes/timeline/assignee-scope pattern.
- **No hard dependency** — unlike Quotations/Contracts (which require Opportunities), Invoices has no `module_dependencies` row and installs standalone. **Free Marketplace opt-in** — catalog category `billing` (`category_sort_order=30`), `is_default_included=false` / `is_billable=false`, `sort_order=10`.
- **Soft optional links**: `contact_id` / `company_id` only surfaced/validated when Contacts/Companies is entitled; `quotation_id` is a plain tenant-scoped existence check (not gated by a `LinkableQuotation`-style entitlement rule).
- Balance fields (`amount_paid`, `amount_credited`, `balance_due`) are reserved for the still-planned Payments/Credit Notes modules — read-only via this API today.

**Backend**

- Tables: `customer_invoices`, `customer_invoice_lines`, `customer_invoice_notes`, `customer_invoice_activities`
- Line items (`description`, `quantity`, `unit_price`, `tax_rate`) fully replaced on create/update; `subtotal` / `tax_total` / `total` / `balance_due` computed server-side
- Auto-numbered (`INV-00001`, prefix from `invoices_number_prefix` tenant setting)
- Status workflow `draft → sent → partial|paid → void` (`CustomerInvoiceStatusEnum`); disallowed transitions return a 422 validation error
- Permissions: `invoices.view|create|update|delete|restore|force.delete|assign|send|void`
- Model + factories, controller, form requests, API resources, policy, service, events, `AppServiceProvider`-registered event subscriber (audit + assignment notification)
- Catalog registration via `DefaultModuleRegistrar` migration (migrate-only); permissions + default role map additive migrations
- Pest: `tests/Feature/Tenant/CustomerInvoice/CustomerInvoiceTest.php`

**Frontend**

- `src/pages/invoices/` — list page (KPIs incl. Overdue, filters, DataTable), create/edit form dialog (line items editor, contact/company/assignee pickers), detail sheet (overview/lines/notes/timeline tabs; send/void/assign/notes — no accept)
- New tenant sidebar group **Billing** (after Sales) — kept separate from Central Billing nav
- `customerInvoiceService`, `QUERY_KEYS.customerInvoices`, `PERMISSIONS.customerInvoices` — named distinctly from the pre-existing Central `invoiceService` / `PERMISSIONS.invoices` (platform subscription billing)
- Notification registry: `customer_invoice.assigned` → `/invoices?invoice={id}`
- Playwright: `e2e/tests/invoices/invoices.workflow.spec.ts` (`npm run test:e2e:invoices`) — enable module, create, search, send, void, timeline

**Docs**

- [invoices-overview.md](/user-guide/invoices-overview) / [invoices.md](/user-guide/invoices) (+ [developer](/developer-guide/invoices) / [production](/deployment/invoices))
- [api/tenant-v1-invoices.md](/api/tenant-v1-invoices)
- [Module Dependencies](/architecture/module-dependencies) updated (Invoices → Contacts/Companies/Quotations optional; Payments → Invoices required, backend-only for now)
- [Product Roadmap](/getting-started/product-roadmap) — Invoices marked shipped in Phase 3; Payments/Credit Notes/Estimates remain Planned

**Deferred**

- Payments (posting `amount_paid`, auto `partial`/`paid` transitions), Credit Notes (`amount_credited`), Estimates, invoice PDF export / e-mail delivery, multi-currency conversion

---

## Lead import first note (2026-07-31)

Bulk lead import supports an optional **Note** column. When mapped and non-empty, import creates a first note on new leads (and appends a note when updating duplicates). Empty note cells are skipped. Template, wizard field list, Pest, and Playwright import coverage updated.

## Lead import numeric phone cast (2026-07-31)

Bulk lead import no longer fails with “phone must be a string” when Excel/CSV parsers return phone cells as numbers. `LeadImportMapper` casts string fields before validation.

## Overdue filter for Tasks & ToDos (2026-07-31)

List and board APIs accept `overdue=true` for open items with `due_at` in the past. Tasks and ToDos UIs expose an **Overdue** checkbox; Tasks also toggles the filter from the Overdue KPI card.

## ToDos module (2026-07-31)

**Architecture**

- New personal checklist module (`todos`), separate from Tasks. Default-included, non-billable CRM catalog row (`sort_order` 21, icon `list-todo`).
- Creator-scoped visibility via `ScopesToCreator` — users see only their own to-dos; workspace owner (`superadmin`) can view all.
- Creator-only update/delete (owner may view others’ items but cannot mutate them).

**Backend**

- Table `todos`; model, policy, service, board + CRUD API under `module:todos` + `todos.*`.
- Soft-delete route binding (`withTrashed`) and whitelist for list `sort` / `direction`.
- Local demo: `TodosSeeder` + dataset counts in `config/local-demo.php`.
- Permissions: `view` · `create` · `update` · `delete` (admin/manager/staff).
- Pest: `tests/Feature/Tenant/Todo/TodoTest.php` (CRUD, creator/admin scope, owner view-only, sort safety, soft-delete show, module gate, isolation).

**Frontend**

- Board (default) + list; form dialog + detail sheet; nav gated by `module:todos` + `todos.view`.
- Board drag disabled for non-creators (owner view-only cards).
- Playwright: `npm run test:e2e:todos` (workflow + multi-user visibility).

**Docs / Website**

- User / developer / production / API guides; database + roadmap + this note.
- Marketing `MODULES` entry and included-module copy updated for ToDos (including FAQ cancel copy).

## Marketing catalog currency uses modules.currency (2026-07-31)

Public `GET /api/central/v1/public/modules` now labels paid prices with each module’s **catalog currency** (`modules.currency`, typically USD as in Central Modules). It no longer uses `system_settings.currency` (workspace default), which can be PKR/EUR/etc. and mislabeled catalog USD amounts.

## Marketing site public catalog + stats API (2026-07-31)

- Central public endpoints for the EloSync website homepage:
  - `GET /api/central/v1/public/stats` — live Active Workspaces, Modules Installed, Catalog Modules (+ uptime / platform currency)
  - `GET /api/central/v1/public/modules` — marketplace cards with **Available / In Progress / Planned** and **Included / Free / Paid** tags; paid prices always use the central application currency
- Catalog modules gain `availability` (`available` \| `in_progress` \| `planned`) alongside existing commercial `status` / `is_billable` flags
- EloSync-Website Trust + Module Marketplace sections consume these APIs (`NEXT_PUBLIC_API_URL`); CORS supports `MARKETING_URL`
- Pest: `tests/Feature/Central/Public/PublicPlatformTest.php`

## Rebrand SaleOS → EloSync (2026-07-31)

Product name, docs site, and operator examples are now **EloSync** (`docs.elosync.com`, `*.elosync.com`).

**Breaking:** Custom lead webhook HMAC / API-key headers are renamed — `X-SaleOS-Signature` / `X-SaleOS-Timestamp` / `X-SaleOS-Key` → `X-EloSync-Signature` / `X-EloSync-Timestamp` / `X-EloSync-Key`. Update integrators (Zapier, Make, form plugins). Branded-domain DNS defaults are `_elosync-verification` / `elosync-verify-…` (override with `BRANDED_TXT_PREFIX` if needed).

## Marketplace badges, dependents copy, catalog versioning (2026-07-31)

- Tenant Marketplace cards/detail: badges show **Installed** / **Available** / **Billable** / **Pending** (no longer “Included” for free opt-in modules); category tag above module name; long titles no longer overflow the card.
- Detail sheet separates **Dependencies** (modules this one needs) from **Dependents** (installed modules that block remove).
- List API includes `already_installed`, `purchase_pending`, and `version` per row.
- `DefaultModuleRegistrar` accepts create-time `version` and `bumpVersion($slug, $version)` for idempotent catalog bumps; docs require bumping `modules.version` when a module is meaningfully updated.

## Marketplace display currency conversion (2026-07-31)

Tenant Marketplace list/detail now convert catalog module prices from the catalog currency (typically USD) into the workspace currency for **display only**. Checkout still charges the mapped Stripe/gateway Price in the catalog currency. FX rates come from a cached third-party mid-market feed (`CurrencyConversionService` / `CURRENCY_FX_*`). When rates are unavailable, the UI falls back to catalog currency amounts.

## Sales production readiness (2026-07-31)

- `LinkableQuotation` keeps SoftDeletes (only drops `TenantScope`) so soft-deleted quotations cannot be linked.
- `QuotationPolicy::send` / `accept` mirror view/update assignee scoping.
- Contracts: content updates are **draft-only** (`Contract::isEditable()`); assignment uses dedicated `assign()` (mirrors Quotations).
- SPA: Quotation and Contract list/detail **Edit** actions are draft-only.
- Pest: staff assignee scope for Quotations/Contracts; soft-deleted quotation link rejected; non-draft contract edit rejected; send/accept assignee isolation.
- Docs: API index, entitlements catalog, database schema, tenant free-install list, and Playwright Sales suites synced.

## Sales audit remediations (2026-07-31)

- Quotations: content/`lines` updates are **draft-only** (`Quotation::isEditable()`); assignment stays available via `POST …/assign`.
- Quotations: `POST …/status` requires `quotations.send` for `sent` and `quotations.accept` for `accepted` (other transitions still use `quotations.update`).
- Contracts: `LinkableQuotation` requires the quotation’s opportunity to match the contract’s opportunity.
- SPA: Edit quotation action is draft-only; Playwright RequireAccess coverage extended to Sales routes.
- Docs: API + developer guides updated for the above.

## Quotations & Contracts modules (2026-07-31)

**Architecture**

- Two lean Sales modules on top of Opportunities, mirroring its assignee-scope + notes + timeline patterns. Flat Laravel, `module:quotations` / `module:contracts` + Spatie RBAC. **Free Marketplace opt-in** — catalog category `sales`, `is_default_included=false` / `is_billable=false`; `quotations` `sort_order=50`, `contracts` `sort_order=60`.
- **Hard dependency**: both `quotations` and `contracts` require **Opportunities** — Marketplace install blocks until Opportunities is entitled (`module_dependencies` migration, mirrors Meetings → Calendar).
- **Soft optional dependency**: Contracts may link `quotation_id` only when Quotations is also entitled — validated by `LinkableQuotation` (mirrors `LinkableCompanyForOpportunity`).

**Backend — Quotations**

- Tables: `quotations`, `quotation_lines`, `quotation_notes`, `quotation_activities`
- Line items (`description`, `quantity`, `unit_price`, `tax_rate`) fully replaced on create/update; `subtotal` / `tax_total` / `total` computed server-side
- Status workflow `draft → sent → accepted|rejected|expired` (`QuotationStatusEnum`); disallowed transitions — including re-entering the same status — return a 422 validation error
- Permissions: `quotations.view|create|update|delete|restore|force.delete|assign|send|accept`
- Pest: `tests/Feature/Tenant/Quotation/QuotationTest.php`, `tests/Feature/Central/Module/QuotationsModuleDependencyTest.php`

**Backend — Contracts**

- Tables: `contracts`, `contract_notes`, `contract_activities` (no line items — a contract is a single agreement record)
- Status workflow `draft → active → expired|terminated` (`ContractStatusEnum`); same same-status/invalid-transition guard as Quotations
- Permissions: `contracts.view|create|update|delete|restore|force.delete|assign`
- Pest: `tests/Feature/Tenant/Contract/ContractTest.php`, `tests/Feature/Central/Module/ContractsModuleDependencyTest.php`

**Both modules**

- Model + factory, controller, form requests, API resources, policy, service, events, `AppServiceProvider`-registered event subscriber (audit + assignment notification)
- Catalog registration via `DefaultModuleRegistrar` migration (migrate-only); permissions + default role map additive migrations

**Docs**

- [quotations-overview.md](/user-guide/quotations-overview) / [quotations.md](/user-guide/quotations) (+ [developer](/developer-guide/quotations) / [production](/deployment/quotations))
- [contracts-overview.md](/user-guide/contracts-overview) / [contracts.md](/user-guide/contracts) (+ [developer](/developer-guide/contracts) / [production](/deployment/contracts))
- [api/tenant-v1-quotations.md](/api/tenant-v1-quotations), [api/tenant-v1-contracts.md](/api/tenant-v1-contracts)
- [Module Dependencies](/architecture/module-dependencies) updated (Quotations/Contracts → Opportunities now shipped; Contracts → Quotations optional)

**Deferred**

- Quotation PDF export / e-signature, contract renewal reminders, multi-currency conversion, Opportunity → Quotation → Contract conversion wizard

---

## Opportunities module (2026-07-30)

**Architecture**

- Sales deals module with **pipeline stages + Kanban board inside Opportunities** (Sales Pipeline is not a separate Marketplace SKU). Mirrors Leads board patterns and Activities soft related links. Flat Laravel, `module:opportunities` + Spatie RBAC. **Free Marketplace opt-in** — catalog category `sales`, `is_default_included=false` / `is_billable=false` / `sort_order=40`; tenants enable it manually (only Leads + Tasks auto-install).

**Backend**

- Tables: `opportunity_stages`, `opportunities`, `opportunity_notes`, `opportunity_activities`
- Seeded stages: Prospecting → Qualification → Proposal → Negotiation → Won / Lost
- Soft optional FKs: `contact_id` / `company_id` / `lead_id` (entitlement-validated when set)
- Board / stats / stage change / assign / notes / restore / force delete
- Permissions: `opportunities.view|create|update|delete|restore|force.delete|assign`
- Catalog registration via `DefaultModuleRegistrar` migration (migrate-only)
- Pest: `tests/Feature/Tenant/Opportunity/OpportunityTest.php`

**Frontend**

- SPA mirrors Leads (board default + table, form dialog, detail drawer) — ship with Opportunities nav gated by module + permission

**Docs**

- [opportunities-overview.md](/user-guide/opportunities-overview) (+ user / developer / production)
- [api/tenant-v1-opportunities.md](/api/tenant-v1-opportunities)

**Deferred**

- Separate Sales Pipeline SKU, custom stage admin UI, Lead → Opportunity conversion wizard, realtime board sync, export / import

---

## Quotations & Contracts SPA (2026-07-31)

Tenant Application pages for Quotations and Contracts (list, form with line items for quotes, detail sheets with status actions), Sales nav group, Playwright `test:e2e:quotations` / `test:e2e:contracts`, and notification deep-links for assignment.

## Marketing site Forge CI (2026-07-30)

EloSync marketing repo (`EloSync-Website`) publishes a static Next.js export to `build-artifacts` on each push to `main` (same pattern as SPA/Docs). Forge deploys that branch with activate-only script — no Node on the server. See [Laravel Forge](/deployment/laravel-forge) §4 Marketing.

## Marketing catalog pricing sync (2026-07-30)

EloSync marketing site and docs now mirror Central catalog commercial flags: **Included free** (Leads, Tasks), **Free to install** (other CRM modules), **Paid** Branded at **$29/mo · $290/yr**. Entitlements catalog table corrected (opt-in CRM modules are not default-included).

## Tenant Marketplace remove modules (2026-07-30)

Workspace owners (and anyone with `marketplace.purchase`) can **remove** opt-in modules from Marketplace — Install / Subscribe to add, Remove / Cancel subscription to drop access. Core default-included modules (Leads, Tasks) stay non-removable; hard dependents must be removed first (e.g. Meetings before Calendar). Re-installing a previously cancelled module reactivates the same subscription row.

**Fix (same day):** Cancel eligibility follows catalog `is_default_included` (not historical `source=included`). Data migration marks optional CRM modules opt-in and rewrites their included subscriptions to `purchased` so Remove appears for workspaces that had them pre-opt-in.

- API: `POST /api/tenant/v1/marketplace/modules/{module}/cancel`; detail adds `can_cancel`, `blocking_dependents`, `subscription_source`
- UI: Marketplace module detail sheet Remove / Cancel subscription + confirmation
- Docs: [tenant-v1-marketplace](/api/tenant-v1-marketplace), [entitlements](/developer-guide/entitlements)

## Default module policy (2026-07-30)

New workspaces auto-install **Leads** and **Tasks** only. Contacts, Companies, Activities, Opportunities, Calendar, Meetings, and Communication Templates stay **free** (`is_billable=false`) but **opt-in** (`is_default_included=false`) via Marketplace. Existing workspace subscriptions are not removed.

## Activities module (2026-07-30)

**Architecture**

- CRM engagements module; mirrors Contacts/Companies (flat Laravel, `module:activities` + Spatie RBAC). **Free Marketplace opt-in** — catalog `is_default_included=false` / `is_billable=false` / `sort_order=28`; tenants enable it manually (only Leads + Tasks auto-install).

**Backend**

- Tables: `activities`, `activity_notes`, `activity_activities`
- Types: `call` | `email` | `note` | `follow_up` | `other`; complete via `POST /activities/{id}/complete`
- Related FKs: `contact_id` / `company_id` / `lead_id` (at least one required; soft module entitlement)
- Mirrors `crm_activity_logged` / `crm_activity_completed` onto related Contact/Company/Lead timelines
- Permissions: `activities.view|create|update|delete|restore|force.delete|assign|complete` (staff defaults include `view` + `complete`, mirroring Tasks)
- Pest: `tests/Feature/Tenant/Activity/ActivityTest.php` (16 tests)

**Frontend**

- Activities list / form dialog / detail drawer (Overview, Notes, Activity tabs); nav after Meetings
- Tenant dashboard: **Recent Activities** widget + **Log Activity** quick action
- Playwright: `npm run test:e2e:activities` (`e2e/tests/activities/`)

**Docs**

- [activities-overview.md](/user-guide/activities-overview) (+ user / developer / production)
- [api/tenant-v1-activities.md](/api/tenant-v1-activities)

**Deferred**

- Calendar projection, Meetings types, unified system-timeline aggregator, Communication Template placeholders

---

## Companies module (2026-07-30)

**Architecture**

- CRM organizations module; mirrors Contacts/Leads/Tasks (flat Laravel, `module:companies` + Spatie RBAC). **Free Marketplace opt-in** — catalog `is_default_included=false` / `is_billable=false` / `sort_order=12`; tenants enable it manually (only Leads + Tasks auto-install).

**Backend**

- Tables: `companies`, `company_notes`, `company_activities`; `contacts.company_id` FK
- `CompanyService`, events/subscriber (audit + assignment mail), tenant API routes
- Permissions: `companies.view|create|update|delete|restore|force.delete|assign`
- Contact writes sync legacy `company` string from linked Company name when `company_id` is set; resources expose `linked_company`
- Communication Templates placeholder provider for Companies
- Pest: `tests/Feature/Tenant/Company/CompanyTest.php`

**Frontend**

- Companies list / form dialog / detail drawer (Overview, Notes, Activity tabs); nav gated by module + permission, positioned between Leads and Contacts
- Tenant dashboard: **Recent Companies** widget + **Create Company** quick action (gated by `module:companies` + `companies.view`/`companies.create`)
- Contact form company picker when Companies is entitled; list/detail prefer linked company name over legacy string
- Playwright: `npm run test:e2e:companies` (`e2e/tests/companies/`)

**Docs**

- [companies-overview.md](/user-guide/companies-overview) (+ user / developer / production)
- [api/tenant-v1-companies.md](/api/tenant-v1-companies)

**Deferred**

- Lead convert-to-Company, legacy company-string backfill job, Meta invent Companies

---

## Contacts module (2026-07-30)

**Architecture**

- Third product module; mirrors Leads/Tasks (flat Laravel, `module:contacts` + Spatie RBAC). **Free Marketplace opt-in** — catalog `is_default_included=false` / `is_billable=false`; tenants enable it manually (only Leads + Tasks auto-install).

**Backend**

- Tables: `contacts`, `contact_notes`, `contact_activities`; `leads.contact_id` FK
- `ContactService`, events/subscriber (audit + assignment mail), tenant API routes
- Permissions: `contacts.view|create|update|delete|restore|force.delete|assign`
- `LeadService::convert()` creates/links a real Contact when `contacts` is entitled (`conversion_meta.stub = false`); otherwise conversion stays the earlier status-only placeholder
- Convert hardening: transactional + row lock; requires `contacts.create`; preserves lead assignee; `LeadPolicy::convert` matches assignee scope; stub converts can complete once Contacts is installed; assignee eligibility mirrors Leads
- Communication Templates placeholder provider for Contacts
- Pest: `tests/Feature/Tenant/Contact/ContactTest.php` (+ convert authz/backfill cases in LeadTest)

**Frontend**

- Contacts list / form dialog / detail drawer (Overview, Notes, Activity tabs); nav gated by module + permission, positioned between Leads and Tasks
- Tenant dashboard: **Recent Contacts** widget + **Create Contact** quick action (gated by `module:contacts` + `contacts.view`/`contacts.create`); dashboard cache invalidated after contact save / lead convert
- Lead detail drawer shows a **View contact** link after a lead converts to a real contact
- Playwright: `npm run test:e2e:contacts` (`e2e/tests/contacts/`)

**Docs**

- [contacts-overview.md](/user-guide/contacts-overview) (+ user / developer / production)
- [api/tenant-v1-contacts.md](/api/tenant-v1-contacts)

---

## Meeting completion (2026-07-29)

Meetings can be **marked completed** (detail action) or **auto-completed** after `ends_at` via `meetings:auto-complete` (every 5 minutes). Status is now `scheduled` | `completed` | `cancelled`. Completing cancels pending reminders, keeps the Calendar historical event as `scheduled`, and does not delete remote Zoom/Google links. List filter **Past** is replaced by **Completed**. API: `POST /meetings/{id}/complete` (`meetings.update`). Migration adds `completed_at` and backfills already-ended scheduled meetings.

---

## Lead & task restore / force delete (2026-07-28)

Leads and Tasks support trash filtering plus **Restore** and **Delete permanently**. Soft delete is unchanged. Restore is granted to workspace **admin** (and owner); force delete is owner-only by default (`leads.force.delete` / `tasks.force.delete`) and can be assigned on Roles. API: `POST …/restore`, `DELETE …/force`.

---

## Latest note & follow-up previews on Leads/Tasks lists (2026-07-28)

Lead and task **table** and **board** views now show the latest note (and, for leads, the next pending follow-up). Hover the truncated preview to read the full note or follow-up details. List/board API payloads include `latest_note` and (leads) `next_follow_up`.

---

## Meetings create form crash after visiting Settings (2026-07-28)

Fixed an intermittent SPA “Something went wrong” error when opening New Meeting after Settings (or any page that filled the shared tenant-settings React Query cache). The meeting form unwrapped that cache to a bare array and called `.find`, while Settings stored the API envelope — so `.find` ran on an object. Meetings now uses a shared `useTenantSettingsQuery` helper with the same envelope shape (and a defensive normalizer).

---

## Meeting list vs edit timezone mismatch (2026-07-28)

Meetings (and Calendar list columns) now format start/end times with an explicit timezone: workspace Settings when loaded, otherwise the meeting/event `timezone` saved on the record. This fixes the case where the edit form showed the correct Asia/Karachi wall clock (e.g. 4:00 PM) while the list still showed the UTC clock (e.g. 11:00 AM) after a Central settings fallback. Tenant settings bootstrap also refuses to adopt Central’s timezone for an authenticated workspace shell.

---

## Workspace timezone meeting/calendar times (2026-07-28)

Scheduled datetimes (meetings, calendar, task due dates, lead follow-ups) no longer shift when the workspace timezone is not UTC. Eloquent stores those fields as UTC instants (`UtcDateTime` cast); the SPA continues to display and edit them in the workspace timezone from Settings. Meeting create/edit uses the workspace timezone (read-only on the form) instead of a separate picker that did not drive conversion. Meetings/Calendar list UIs now re-render when the workspace timezone loads or changes so times do not stick on UTC after Settings bootstrap.

---

## Web Push Profile false "not supported" (2026-07-27)

Profile Desktop notifications no longer sticks on “This browser does not support Web Push” when notification permission is already granted but no service worker is registered. Status lookup uses `getRegistration()` instead of hanging on `serviceWorker.ready`.

---

## Desktop notification prompt — dismiss once forever (2026-07-27)

The post-login “Enable desktop notifications?” dialog no longer reappears on every login after “Not now”. Dismissal is stored in `localStorage` for that browser; users can still enable later from Profile or the Notification Center.

---

## Meetings host filter crash after visiting Leads/Tasks (2026-07-27)

Fixed an intermittent SPA “Something went wrong” error on Meetings. The Meetings pages unwrapped the shared users React Query cache to a bare array while Leads/Tasks stored the API envelope, so navigating Leads → Meetings called `.map` on an object. Meetings now uses a shared `useWorkspaceUsersQuery` helper with the same envelope shape (and a defensive normalizer).

---

## Password show/hide on all secret fields (2026-07-26)

All password and secret inputs in the SPA now use the shared `PasswordInput` control with an eye toggle (show/hide), including profile, users, tenants, mail settings, payment gateway credentials, and meeting integrations. Auth screens already had this pattern.

---

## Meta App Setup operator guide (2026-07-25)

Docs-only: added [Meta App Setup](/developer-guide/meta-app-setup) — create Meta Developer App (Marketing API use case), App Domains, Lead Ads permissions, OAuth vs webhook URLs, Central `META_LEAD_ADS_*` / integrations API, tenant Connect Meta, production gates, and troubleshooting. Linked from Meta Lead Ads, Leads deployment, installation, user overview, Tenant Leads API, and Developer Guide index.

---

## Platform domain auto-generated on signup / Central create (2026-07-25)

Central tenant create/update and public workspace registration no longer accept a domain field. The platform hostname is always `{slug}.{PLATFORM_DOMAIN_SUFFIXES}` (company name spaces/special characters → hyphens via slug). Custom domains stay Branded self-service (Settings → Domain after purchase). SPA register + Central tenant form hide the domain input; Pest/e2e updated.

---

## Backend `.env.example` production template (2026-07-25)

Backend `.env.example` is production-shaped: `https://api.example.com`, `https://app.example.com`, `reverb.example.com` (443/https), Redis cache/queue required with Reverb, S3 disk, secure session cookies, minimal comments. Secrets stay empty placeholders — never commit real keys. Local install docs override to Herd/`localhost`.

---

## Laravel Forge production deployment guide (2026-07-25)

Docs-only: production-friendly [Laravel Forge Deployment](/deployment/laravel-forge) covering three Forge sites (API / SPA / Docs), production `.env`, deploy scripts, scheduler, queue + Reverb daemons, email, deploy order, and troubleshooting. Installation page, Deployment index, Production Runbook, and Frontend build-artifacts docs now point operators at Forge first for go-live.

---

## Installation guide — local configuration plan (2026-07-25)

Docs-only: new [Installation & Local Configuration](/getting-started/installation) page covering backend (Herd, `.env`, migrate/seed), frontend Vite/`VITE_*`, VitePress docs, Reverb + Echo alignment, email (log/SMTP/Settings), queues/scheduler/Web Push, optional Stripe/storage, terminal layout, and a verify checklist — with pointers to production runbooks.

---

## Lead ingest — Custom Webhook + Meta Lead Ads (2026-07-24)

Inbound lead capture through the Lead Source Driver pipeline:

- Shared `NormalizedLeadData` → `LeadDuplicateService` → `LeadService` (no driver DB writes)
- **Custom webhooks** per tenant: URL + API key / HMAC (`X-EloSync-Timestamp` + signature), editable `default_source`
- **Meta Lead Ads**: OAuth connect, **Page picker UI**, Page subscribe, shared `/webhooks/leads/meta`, queue `lead-ingest`
- Leads UI → **Integrations** panel; permission `leads.manage_integrations`
- Production hardening: module entitlement on ingress, body size limits, per-endpoint throttle, Graph timeouts, auth-only `needs_reauth`, force-delete page reclaim
- Docs: Lead Source Driver Architecture (implemented), Custom Lead Webhook, Meta Lead Ads (shipped)
- Pre-merge hardening: `guzzlehttp/guzzle` → 7.15.1; SPA `postcss` + `react-router` → 8.3.0 (high audit clear); Pest expectations updated for `meetings` / `branded` and platform subdomain domains; Larastan typing cleared (lead ingest + meetings/CRM)

---

## Branded Domain settings UX (2026-07-24)

Settings → **Domain** uses a guided three-step flow (enter address → copy-friendly DNS cards → check connection) instead of raw DNS admin rows, aimed at non-technical workspace admins.

---

## Branded module — custom domains + notification chrome (2026-07-24)

Billable marketplace module `branded` (not default-included) for custom domain mapping and white-label email / web push.

- Tenant self-service **Settings → Domain**: propose hostname (ccTLDs like `myai.com.pk` / `app.domain.co.uk` supported), DNS/IP instructions, verify ownership
- Host resolution ignores unverified or non-entitled custom domains (IP pointing alone cannot hijack a workspace)
- Central / registration auto-generate platform subdomains from slug (no client domain field)
- When branded is active: tenant logo / app name in mail chrome and web push icon/title prefix
- Cancel/deactivate branded clears custom-domain verification
- Production hardening: force-delete on remove/expire (unique reclaim), verify fails closed without `BRANDED_SERVER_IPV4`/`CNAME`, CORS allowlist for verified custom Origins, hourly stale-claim purge
- Pest + Playwright `test:e2e:branded`; docs: user / developer / deployment / API

---

## Daily CRM summary emails (2026-07-23)

At **Daily Reminder Time** (`task_reminder_time`, default `09:00` local), each workspace sends a mail-only CRM snapshot in addition to the existing task due digest.

- Personal summary: open leads by stage (excludes Won/Lost), open tasks by status (excludes completed/cancelled), scheduled meetings (excludes cancelled; host/attendee distinct)
- Users flagged **Receive all-users daily summary** (`receive_all_users_daily_summary`) get a user-wise team email (active users only) instead of a personal summary
- Durable delivery ledger `daily_summary_deliveries` (`personal` / `team`) with stale-queued reclaim (45m) and max 5 attempts
- Aggregations run once per tenant per tick (SQL meeting distinct counts)
- Settings label **Daily Reminder Time**; user create/edit checkbox; Playwright flag toggle
- Tests: Pest `DailyCrmSummaryNotificationTest`, `TenantUserDailySummaryFlagTest`
- Production report: [Daily CRM summary](/deployment/daily-crm-summary)

---

## Tenant session timeout setting (2026-07-23)

Each workspace can set its own session idle/token lifetime, including **never timeout**.

- Tenant Settings → **Security**: `session_lifetime_minutes` (`0` = keep users signed in until they sign out)
- Falls back to Central `session_lifetime_minutes` when unset
- Sanctum tenant tokens use the workspace value (`expires_at` null when `0`); SPA idle logout is skipped when `0`
- Password policy remains Central-only
- Tests: Pest tenant settings + remember-me TTL; Vitest `session-timeout`
- Docs: tenant settings user/developer guides

---

## Lead assignee exclusion (2026-07-22)

Workspace owners and users flagged **Exclude from lead assignment** no longer receive leads via import auto-distribute, bulk equal distribute, or manual assignee pickers.

- Backend: `users.exclude_from_lead_auto_assign`, `User::eligibleLeadAssignees`, `EligibleLeadAssignee` validation on assign/create/update/bulk/import
- Frontend: checkbox on tenant user create/edit; assignee pickers filter ineligible users (keeps current assignee so they can be cleared)
- Docs: User Guide Leads + Tenant RBAC, developer Leads notes, tenant leads API

## Expired session redirects to login (2026-07-22)

Expired or revoked tenant sessions no longer leave the SPA on protected pages toasting **Workspace context is required.**

- Backend: `InitializeTenancy` returns **401 Unauthenticated** when a Bearer token is present but cannot resolve a workspace (pruned/revoked/unknown tokens); anonymous requests without context still return `400 workspace_required`
- Frontend: axios treats `401` and any non-`skipAuth` `400 workspace_required` (with or without a Bearer — covers the idle token-clear race) as session expiry — clears the token and hard-redirects to login without toasting; concurrent errors while redirecting are also suppressed
- Idle timeout hard-redirects immediately, then best-effort logout
- Tests: Pest `TokenExpirationTest`; Vitest `src/api/axios.test.ts`
- Docs: [authentication developer](/developer-guide/authentication), [authentication user guide](/user-guide/authentication)

---

## Meetings module (2026-07-22)

Workspace Meetings marketplace module (CRM, default-included) with Calendar projection, **per-tenant** Zoom/Google Meet OAuth credentials + account connect, and one multi-channel reminder.

- Deploy: create migration is production-safe against a leftover pre-redesign `meetings` table — replaces Meetings-related tables only (preserves other production data), purges `calendar_events` with `source_type=meeting`, then creates the current schema
- Backend: meetings/attendees/reminders/provider connections; permissions (`view`/`create`/`update`/`delete`/`view_all`/`assign_host`/`manage_integrations`); tenant API; migrate-only catalog registration + required Meetings → Calendar dependency
- Providers: each workspace stores its own Zoom/Google OAuth client ID/secret (encrypted); connects a workspace account; manual join URL when provider is `none`; OAuth token refresh; bounded retry job with explicit tenant init; OAuth one-time nonce
- Cancel/delete: remote Zoom/Google delete is best-effort so missing scopes cannot block local cancel; Zoom authorize requests write/read/delete scopes
- Reminders: atomic `pending`→`sending` claim; external guest mail dedupe; `crm:send-due-notifications` delivers in-app + web push + email
- Frontend: Meetings list/form/detail/integrations; provider options gated until connected; cancel confirm; retry sync; Calendar projections open in Meetings (read-only on Calendar)
- Docs: user/developer/deployment/API; webhooks documented as stub until native provider verify
- Pest: `tests/Feature/Tenant/Meeting/*`

---

## Tenant branding bootstrap consistency (2026-07-21)

SPA branding no longer flickers through placeholder product names or stick on Central after soft login.

- Static shell / tab-title fallback standardized on **EloSync** (`index.html`, settings-store defaults, `VITE_APP_NAME`)
- Sidebar and auth layout show empty brand text until public settings are loaded (no `DC SaaS` placeholder)
- Settings re-bootstrap after auth settles so tenant `public/settings` can resolve via Bearer token and optional `X-Tenant-Domain`
- Central fallback on tenant routes only applies on first load — does not overwrite branding after login or settings save
- Unit coverage: `src/store/settings-store.test.ts`
- Docs: [tenant-settings developer](/developer-guide/tenant-settings), [tenant-settings overview](/user-guide/tenant-settings-overview)

---

## Daily task digest emails (2026-07-21)

Due/overdue task alerts no longer email once per task.

- In-app: one `task.due_today` / `task.overdue` database notification per task (unchanged click-through to `/tasks?task={id}`)
- Email: one consolidated daily digest per assignee with task links and a View my tasks CTA
- Workspace setting **Daily task reminder time** (`task_reminder_time`, default `09:00`) in tenant timezone
- Durable delivery ledger `task_digest_deliveries` (queued/sent/failed + retry) so cache flush cannot duplicate and queue failures can retry
- Scheduler: `crm:send-due-notifications` every 5 minutes with `onOneServer` (lead follow-up due emails unchanged)

---

## Calendar module v1 (2026-07-21)

Personal Calendar marketplace module (CRM, default-included).

- Backend: `calendar_events`, permissions (`view`/`create`/`update`/`delete`/`view_all`), tenant API, migrate-only catalog registration
- Frontend: **Week** (default) + **Day** time grids with drag-and-drop reschedule, Month + Agenda, create/edit/cancel/delete, upcoming dashboard widget
- Workspace timezone-aware display/edit; overlapping events laid out side-by-side on Week/Day
- Visibility: staff sees own events; Owner/Admin/Manager with `view_all` see all — **no calendar assignment**
- Platform audit via `CalendarEventSubscriber` (create/update/cancel/delete), mirroring Leads/Tasks
- Docs: user/developer/deployment/API; Pest incl. deploy-migration + audit coverage; Playwright `test:e2e:calendar`
- Meetings / Zoom / Google Meet later projected onto Calendar (shipped 2026-07-22)

---

## WhatsApp Cloud Integration roadmap (2026-07-20)

Documentation-only: official architectural blueprint for a future WhatsApp Cloud API communication platform.

- Added [WhatsApp Cloud Integration](/developer-guide/whatsapp-cloud-integration) under **Future Integrations** (current `wa.me` state vs Cloud API vision, messaging driver architecture, OAuth, multi-tenant WABA/phone ownership, conversations, templates, security, automation, Meta Lead Ads complementarity)
- Cross-linked with [Lead Source Driver Architecture](/developer-guide/lead-source-driver-architecture) and [Meta Lead Ads Integration](/developer-guide/meta-lead-ads-integration)
- Sidebar / Developer Guide index / Product Roadmap updated
- No backend or frontend application code changes

---

## Lead Source Driver Architecture (2026-07-20)

Documentation-only: architectural decision for all future lead ingestion in EloSync.

- Added [Lead Source Driver Architecture](/developer-guide/lead-source-driver-architecture) (`LeadSourceDriverInterface` responsibilities, shared pipeline, `NormalizedLeadData`, driver vs Lead ownership, driver catalog, Open/Closed extensibility)
- Updated [Meta Lead Ads Integration](/developer-guide/meta-lead-ads-integration): `MetaLeadAdsDriver` is the first production implementation of the architecture
- Sidebar / Developer Guide index: Future Integrations cross-links both pages
- Product Roadmap: Phase 1 Planned entry for Lead Source Driver Architecture
- No backend or frontend application code changes

---

## Meta Lead Ads Integration roadmap (2026-07-20)

Documentation-only: official implementation blueprint for a future Meta Lead Ads → Leads integration.

- Added [Meta Lead Ads Integration](/developer-guide/meta-lead-ads-integration) under **Future Integrations** (architecture, OAuth, multi-tenant Page ID resolution, field mapping, `LeadDuplicateService` + `LeadService` gates, security, Meta permissions, error handling, future enhancements)
- Sidebar: Developer Guide → Future Integrations → Meta Lead Ads
- Product Roadmap: Phase 1 Planned entry linking to the blueprint
- No backend or frontend application code changes

---

## Fix: persist Open/Click webhook event settings (2026-07-19)

- Fixed settings save treating `mail_webhook_events` list arrays as `{value:…}` wrappers (Open/Click were stored as null and UI checkboxes cleared after save)
- Default webhook events now include `opened` and `clicked`
- Open webhooks update email log status once events are persisted

## Email open/click tracking on email logs (2026-07-19)

- Open and Click webhooks now set email log status to `opened` / `clicked` (counts also stored in `meta.opens` / `meta.clicks`)
- Email Logs UI shows Opened/Clicked statuses plus open/click counts in the detail panel
- Mail settings no longer wipe Open/Click checkboxes after save/reload
- Postmark setup instructions note that Open tracking and Link tracking must be enabled in Postmark (settings save does not sync the provider UI)

## Email webhooks, body logging, and resend (2026-07-19)

- Provider delivery webhooks for Postmark / Mailgun: `POST /webhooks/email/{provider}` (Central) and `…/{provider}/{tenant}` (Tenant custom mail)
- Configurable event multiselect (`mail_webhook_events`) + signing secret in Central/Tenant Mail settings; `meta.mail_webhook` on settings GET
- Full message body capture (`body_html` / `body_text`) on email logs by default (`EMAIL_LOGS_STORE_BODY=true`) for audit/proof
- One-click resend from email log detail (`email-logs.resend`, `POST …/email-logs/{uuid}/resend`)
- Docs: [Email webhooks](/developer-guide/email-webhooks), updated [Multi-Provider Email](/developer-guide/multi-provider-email)

## v1.1.0 — Platform Stabilization (prepared 2026-07-19)

First official coordinated platform tag. Official record: [v1.1.0](/changelog/v1.1.0).

Git tag: **`v1.1.0`** (clean SemVer — **create only after CI is green on all three repos**). No `-platform` suffix.

Highlights:

- Multi-provider email (SMTP / Postmark / Mailgun) + logs + queue isolation
- Production hardening (migrate-only modules/RBAC, auth≠RBAC, go-live runbooks)
- Notifications + Communication Templates on the frozen foundation
- Larastan level 5 at zero errors; standardized PR Quality Gates (Backend / Frontend / Docs)
- [Documentation Governance](/developer-guide/documentation-governance) — same-PR rule for code + tests + docs
- [Release Process](/deployment/release-process) with branch-protection checklist for admins

Package versions: Frontend & Docs `1.1.0`; Backend tag-only. Legacy docs alias: [v1.1.0-platform](/changelog/v1.1.0-platform).

---

## Multi-Provider Email Delivery — production hardening (2026-07-19)

Production-readiness fixes on top of the multi-provider email implementation:

- Runtime isolation: `EmailManager` clears prior SMTP/Postmark/Mailgun secrets on every apply; queue middleware clears secrets after each mail job
- Central HTTP middleware `central.mail` re-applies Central mail on every Central request
- Tenant system-mode test mail inherits Central; test-mail restores prior runtime config in `finally`
- Provider-conditional save validation; additive `email-logs.*` permission migration; unsupported webhook capabilities no longer advertised
- Upgrade/runbook notes for migrate, `email:migrate-tenant-mail-modes`, composer packages, `queue:restart`

## Multi-Provider Email Delivery implementation (2026-07-19)

Platform infrastructure: provider-agnostic email delivery for Central and Tenant.

- `EmailManager` + driver registry (SMTP, Postmark, Mailgun, log/array/sendmail) with Laravel mailer overlay + `Mail::forgetMailers()`
- Central/Tenant settings: `mail_provider`, encrypted API secrets, `mail_mode` (system|custom), reply-to, timeout
- Queue middleware `ApplyEmailRuntimeConfig` re-applies tenant/central mail config on the `emails` worker
- Structured test-mail responses (draft settings supported); email logs API + UI + weekly prune
- Artisan `email:migrate-tenant-mail-modes` backfills tenant modes from legacy `mail_host`
- Future stubs: webhook capability interface, resend/analytics services, failover config keys
- Developer guide: [Multi-Provider Email](/developer-guide/multi-provider-email)

---

## Multi-Provider Email Delivery roadmap (2026-07-19)

Documentation-only: product roadmap for provider-agnostic email delivery (Central + Tenant).

- Updated [Product Roadmap](/getting-started/product-roadmap): **Multi-Provider Email Delivery** section (`EmailManager` / driver abstraction, Central + tenant providers, logs, queue/retry, optional provider capabilities, analytics, test email, enterprise routing)
- Distinguishes **Planned**, **Future**, and **Enterprise** capabilities; SMTP remains one interchangeable driver
- No application code, schema, API, or settings implementation changes

---

## Clean URL static fallbacks (2026-07-18)

Deep links work on default Forge/Nginx without per-server `$uri.html` rewrites.

- Post-build script `scripts/ensure-clean-url-indexes.mjs` copies each VitePress page to a directory `index.html` so `/path/to/page` resolves via standard `try_files $uri $uri/`
- Wired into `npm run docs:build` (CI publish included)

---

## Modular architecture convention (2026-07-18)

Documentation-only pass establishing the long-term modular architecture standard for all future modules.

- Added [Architecture](/architecture/) section: [Module Architecture](/architecture/module-architecture), [Module Dependencies](/architecture/module-dependencies), [Module Licensing](/architecture/module-licensing)
- Updated [Product Roadmap](/getting-started/product-roadmap): Calendar, Meetings (scheduling, Zoom, Google Meet, email reminders), AI Integration (Planning)
- Documented development convention: self-contained modules, declared dependencies, independent licensing compatibility
- Updated site footer copyright to © 2026 EloSync. All rights reserved.
- No application code, billing, marketplace, schema, or API changes

---

## Documentation sync — migrate-only modules & auth/RBAC separation (2026-07-18)

Docs pass aligning architecture, deployment, RBAC, provisioning, entitlements, database, API, and Communication Templates guides with the final production architecture.

- Production deploy is migration-driven (`migrate --force` + `optimize`); no catalog/permission reseeding
- Authentication has no authorization side effects; workspace RBAC is provisioned explicitly
- Communication Templates documented as a reusable platform module (placeholders, render/preview, WhatsApp)
- Future modules follow the data-migration registration pattern

---

## Authentication / authorization separation (2026-07-18)

Keep login and authenticated requests free of RBAC side effects.

- `TenantAuthorizationProvisioningService` provisions workspace roles during workspace create
- `TenantAuthBootstrapService` only creates owners and issues tokens
- Dashboard, role listing, and user listing no longer repair permissions
- Legacy shared-role isolation remains an explicit `tenants:isolate-roles` maintenance command
- Existing workspaces still receive new permissions through additive data migrations

---

## Communication Templates production deploy hardening (2026-07-17)

Eliminate production `db:seed` for Communication Templates.

- Data migrations register the catalog module and grant permissions additively during `php artisan migrate`
- `DefaultModuleRegistrar` installs the module only for workspaces missing a subscription row (never reactivates cancelled/suspended)
- `TenantPermissionSynchronizer` creates missing permission vocabulary and grants only new permissions without resetting customized roles
- Authentication and dashboard requests no longer mutate roles or permissions
- `TenantAuthorizationProvisioningService` creates default RBAC during workspace provisioning; deploy migrations add future permissions
- CatalogSeeder remains insert-only for fresh/local environments

---

## Communication Templates module (MVP) (2026-07-17)

Catalog module for reusable plain-text templates with a placeholder registry and WhatsApp Web (`wa.me`) from Leads.

- Backend: `communication_templates` table, CRUD + preview/render APIs, Lead/shared placeholder providers, UUID route binding, permissions (`view|create|update|delete|use`), platform audit
- Frontend: Templates admin page with chip inserter, Lead detail WhatsApp picker, module-gated nav
- Docs: developer / user / API / deployment guides; E2E `test:e2e:communication-templates`
- Default-included with Leads and Tasks for new workspaces

---

## In-app notifications production hardening (2026-07-16)

Release hardening for the frozen notification stack (no architecture changes).

- Backend: after-commit queueing, broadcast-after-persist guard, reassignment dedupe keys, Reverb origin pinning
- Frontend: Forge `window.env` Reverb config, Echo reconnect + poll-only-when-disconnected, dead-code cleanup
- Docs: [Notification System deployment runbook](/deployment/notifications), contract/API/runbook links, production checklist + troubleshooting

---

## In-app notifications production stack (2026-07-16)

Phased delivery of the frozen notification architecture (payload v1 → digests → Reverb/Echo → registry → browser → prune).

- Backend: schema_version envelope, route descriptors, NotificationBatch + lead digests, Reverb private channels, `notifications:prune`, unread indexes
- Frontend: Laravel Echo, modular `src/notifications` registry, optimistic bell UX, Web Notification API manager
- Docs: [notification-architecture-contract.md](/developer-guide/notification-architecture-contract), API + roadmap updated
- Lead assigned: database + broadcast only (mail deferred); bulk/import → one digest per assignee

---

## Notification architecture contract frozen (2026-07-16)

In-app notification contracts are frozen before phased implementation (payload v1, route descriptors, NotificationBatch, Reverb/Echo, modular registry).

- Docs: [notification-architecture-contract.md](/developer-guide/notification-architecture-contract)
- Linked from module development standard and tenant notifications API
- No application code in this change; implementation follows Phases 1–8

---

## Branding disk split (local logos/favicons) (2026-07-16)

Logo and favicon can use a dedicated disk while other uploads stay on S3.

- Env: `FILESYSTEM_BRANDING_DISK` (defaults to uploads / `FILESYSTEM_DISK`)
- Production split: `FILESYSTEM_DISK=s3` + `FILESYSTEM_BRANDING_DISK=public` + `php artisan storage:link`
- `FileUploadService` branding helpers; central/tenant branding + workspace logos use the branding disk
- Docs: `developer-guide/object-storage.md`; settings production checklists updated

---

## Lead Import (reusable Import framework) (2026-07-16)

Bulk CSV/XLSX lead import with a reusable framework for future modules.

- Permission: `leads.import` (admin/manager; mirrors export)
- Package: Maatwebsite Laravel Excel; queue: `ProcessLeadImportJob` on `imports`
- API: template, upload, mapping, options, preview, run, history, original/failed/error downloads
- SPA: 5-step wizard + import history beside Export; polls queued progress
- Duplicate modes: skip / update (needs `leads.update`) / keep; unique fields email and/or phone
- Single migration `lead_imports`; row failures as downloadable CSVs (no per-row tables)
- Writes via `LeadService::create()` / `update()`; audit `lead_import_completed` / `lead_import_failed`
- Tests: `LeadImportTest`; Playwright `leads.import.spec.ts`
- Docs: user/developer/API/deployment guides updated (import no longer deferred)

---

## Tenant manual member email verification (2026-07-16)

Workspace owners and admins can help members who never receive the verification email.

- Permission: `users.verify` (owner + admin role map)
- API: `POST /api/tenant/v1/users/{user}/verify-email`, `POST /api/tenant/v1/users/{user}/resend-verification`
- SPA Users row menu: **Resend verification** / **Mark as verified**
- Audit: `tenant_user_email_verified`, `tenant_user_verification_resent`
- Tests: `TenantUserVerifyEmailTest`; Playwright tenant RBAC covers mark-as-verified

---

## Dedicated emails queue (2026-07-15)

All `ShouldQueue` notifications dispatch to the named `emails` queue via `QueuesOnEmails`.

- Worker: `php artisan queue:work --queue=emails --sleep=1 --tries=3 --max-time=3600`
- Optional standby: `--queue=default` for future non-mail jobs
- Docs: production runbook, module-development-developer, backend README Queue Setup

---

## SPA runtime config (multi-client / Forge) (2026-07-15)

Frontend API origin is runtime via Forge-generated `/config.js` (`window.env`), not baked into CI.

- Deploy script sources site `.env` and writes `VITE_API_URL` / `VITE_APP_NAME` / `VITE_API_MODE`
- Same `build-artifacts` artifact for every client; each Forge site owns its `.env`
- No committed `config.js` / `config.example.js` in the SPA repo
- Docs: `architecture/frontend-build-artifacts.md`, production runbook

---

## Frontend production CI/CD (build-artifacts) (2026-07-15)

Automated SPA production builds on merge to `main` without committing `dist/` to source.

- GitHub Actions workflow `frontend-build.yml`: lint, typecheck, Vite production build, validation, secret scan
- Uploads GitHub Actions artifact `frontend-build` (30-day retention)
- Publishes deployment-ready assets to the `build-artifacts` branch with `build-info.json` provenance
- Docs: `architecture/frontend-build-artifacts.md`; production runbook SPA section updated

---

## Object storage migration (Wasabi / S3) (2026-07-15)

All user uploads go through Laravel Storage via `FileUploadService`. Production uses `FILESYSTEM_DISK=s3` (Wasabi or any S3-compatible provider); local uses `FILESYSTEM_DISK=public`.

- `league/flysystem-aws-s3-v3` + full `AWS_*` env (`ENDPOINT` / `URL` for Wasabi)
- Central/tenant branding and admin tenant logos use `FileUploadService` (unique filenames, relative keys, disk-agnostic URLs)
- Tenancy filesystem bootstrapper no longer remaps the shared `public`/uploads disk (prefix isolation via `tenants/{uuid}/…`)
- Artisan `storage:migrate-to-s3` copies existing local objects idempotently
- Docs: `architecture/object-storage.md`; settings production guides updated

---

## Go-live hardening (2026-07-15)

Production readiness audit for Central + Tenant with Leads & Tasks. Billing and security fixes only — no architecture redesign.

**Critical / High**

- Module cancel now calls Stripe/Creem `cancelSubscription` before local entitlement revoke (prevents silent continued charging)
- Failed webhook logs are reclaimed on provider retry (no permanent swallow after a transient 500)
- Recurring `invoice.payment_succeeded` creates a renewal invoice/payment when the provider transaction id is new
- Cashier `/stripe/webhook` handles `invoice.payment_failed`
- Email verification asserts the user belongs to the current tenant
- Boot refuses `APP_DEBUG=true` in production; HTTPS scheme forced in production; `SecureHeaders` + `TrustProxies`
- Lead CSV export escapes formula injection (`=+-@`)
- Checkout merges admin `gateway_metadata` into Stripe/Creem session metadata
- SPA: Leads/Tasks assignee fetches gated on `users.list` (no spurious 403 toast for staff); assignee fields PermissionGated in create/edit dialogs

**Ops / docs**

- CRM due-notification command applies tenant SMTP runtime config
- Production runbook: cache isolation wording, Creem webhook secret, frontend SPA deploy notes
- Tests: cancel-at-gateway, failed-webhook retry, renewal ledger; marketplace Stripe mocks allow `completedCheckoutEvent`

---

## Creem payment gateway (2026-07-14)

Add Creem as a second provider behind the existing `PaymentGatewayInterface` / `GatewayManager` stack. Stripe behavior is unchanged.

- `CreemGateway` + HTTP `CreemClient`, webhook HMAC verification, provider-neutral `tenant_gateway_customers`
- Config: `config/creem.php` (`CREEM_*` env fallbacks); seed + admin enable/disable/default/config
- Webhooks: `POST /webhooks/gateways/creem` (`creem-signature`) → Billing Engine module activation
- Product mapping uses Creem `prod_…` ids; Central UI credential fields + Creem-specific mapping copy
- Return-URL / “Complete subscription” sync via `confirm-checkout` so paid checkouts activate without a second session when webhooks are delayed
- Docs: `billing/creem.md`; tests: `CreemGatewayTest`, `CreemWebhookTest`, `CreemCheckoutConfirmTest`

---

## Provider-agnostic billing (2026-07-14)

Decouple Modules from Stripe. Stripe is one payment driver; catalog pricing stays on Modules.

- Added `payment_gateway_module_prices` (gateway × module × billing cycle → product/price references)
- Migrated existing `modules.stripe_*` IDs into the mapping table, then dropped those columns
- Added `modules.currency` and `workspace_module_subscriptions.payment_gateway_id`
- `BillingEngine` / `StripeGateway` resolve checkout prices from mappings; consolidated billing skips recurring-gateway subscriptions
- Central API + UI: Module form is catalog-only; **Payment Gateways → Product Mapping** manages provider refs
- Docs: `billing/*`, `architecture/database.md`, `api/central-v1.md`, `admin-ui.md`

---

## RC1 — Production Readiness (2026-07-14)

Release Candidate hardening for paying-customer launch. No new business modules. Official notes: [releases/rc1-production-readiness.md](/deployment/rc1-production-readiness). Recommended tag: `v1.2.0-rc.1`.

**Critical / High**

- Revoke Sanctum tokens on user suspend; reject suspended sessions via `not.suspended`
- Webhook unique idempotency + safe payload summaries; Cashier + gateway ingress share claim store
- Registration defaults off; tenant password-reset URLs include `workspace`
- Impersonation limited to workspace owner role
- SPA query-cache cleared on session switches; email-verify URL allowlist; verified gate treats missing timestamp as unverified
- Board APIs cap per-column payload size; drawer query-param history for leads/tasks

**Ops / a11y**

- Health check probes Redis when used; skip-to-content; billing ErrorState; remember-me default off

---

## Production Hardening Pass (2026-07-13)

Security, ops, and SPA hardening for launch readiness. Platform freeze unchanged (no Features/Plans/Limits reintroduced).

**Critical / High security**

- Block assignment of protected `superadmin` (workspace owner) roles via tenant user APIs
- Central role permission sync filtered to `central-api` guard only
- Gateway webhooks verify signatures before persisting payloads; store safe summaries only
- Branding uploads reject SVG (stored XSS)
- Narrowed `User` / `CentralUser` `$fillable` privileged fields
- CORS origins pinned via `FRONTEND_URL` / `CORS_ALLOWED_ORIGINS` (no `*`)
- Payment API redacts raw `gateway_response` / `webhook_payload`
- Webhook + API rate limiting; schedule `withoutOverlapping`
- SPA: safe post-login redirects, route `RequireAccess` gates, ErrorBoundary, query cache clear on logout

**Ops**

- Notifications implement `ShouldQueue`
- Health `/up` verifies database connectivity
- Production runbook: [architecture/platform-production-runbook.md](/deployment/platform-production-runbook)
- `.env.example` production guidance

---

## Sprint 2 — CRM UX (2026-07-13)

Leads/Tasks UX + notifications + tenant dashboard widgets. Platform freeze unchanged.

**Leads**

- `lead_value` (renamed from `estimated_value`); independent status `active|waiting|on_hold|closed|archived`; priority; assignment history
- Kanban (default) + table; DnD opens drawer, save commits stage; KPIs / board / stats APIs
- Follow-up update/reschedule; export CSV/XLSX (filtered); convert stub (`converted_at`, activity, status closed — Contacts deferred)
- Permissions: `view|create|update|delete|assign|export|convert` (no import); assignee scoping without `leads.assign`

**Tasks**

- `waiting` status; UI labels `open` as To Do; board (default) + list; KPIs / board / stats APIs
- Comments + History tabs; `tasks.change_due_date` required to change `due_at` after create
- Assignee scoping via `tasks.assign`

**Notifications & dashboard**

- Historical initial release: database + mail channels; APIs list / unread-count / mark read / mark all; realtime was added in the later notification architecture rollout above
- Hourly `crm:send-due-notifications` for due/overdue follow-ups and tasks
- `GET /dashboard` widget registry gated by module + permission + assignee scope; no calendar widget until Calendar module

**Docs**

- Updated Leads/Tasks guides, database, module-development patterns, tenant UI
- API: [tenant-v1-leads.md](/api/tenant-v1-leads), [tenant-v1-tasks.md](/api/tenant-v1-tasks), [tenant-v1-notifications.md](/api/tenant-v1-notifications), [tenant-v1-dashboard.md](/api/tenant-v1-dashboard)

---

## v1.1.0-platform — Production Ready (2026-07-13)

Platform foundation declared **Production Ready** and **frozen**. No new business modules in this release — hardening only.

Logical freeze notes (never tagged in git). Official first tag: [`v1.1.0`](/changelog/v1.1.0).  
Alias: [v1.1.0-platform](/changelog/v1.1.0-platform)

**Verification**

- Pest: **230/230** pass
- Playwright: **69/69** pass (`--workers=1`, all projects: setup, auth, tenant, chromium)
- Manual Cursor browser happy path: Central + Tenant

**Authentication & SPA**

- Auth matrix expanded: Pest + Playwright coverage for lockout messages (includes minutes remaining), remember-me, email verification, registration validation, tenant login, and wrong-workspace rejection
- `VerifyEmailGate` **Sign out** navigates to the context login page after logout

**Billing & gateways**

- `BillingEngine::resolveTenant` falls back to `payment_id` in event metadata when customer/subscription maps are absent
- Gateway webhook failure/cancel Pest coverage

**Validation & settings**

- Central user and module validation Pest; Lead validation; module deactivate gate after uninstall
- System settings runtime asserts: Sanctum expiration, locale, Cashier currency, date/time formats

**E2E stability**

- Focused auth/tenant/central specs; page-object delete/clone assertions; local Playwright `workers: 1`

---

## Product roadmap documented (2026-07-12)

- Added [product-roadmap.md](/getting-started/product-roadmap): CRM → Sales → Billing → Purchasing → Inventory → Finance → HR → future expansion
- Linked from README and platform-freeze docs
- Phase 1 CRM: Leads + Tasks complete; Contacts / Companies / Calendar / Activities next

---

## Tasks module (2026-07-12)

**Architecture**

- Second product module; mirrors Leads (flat Laravel, `module:tasks` + Spatie RBAC)
- Functional differences only: status/priority/complete vs stages/follow-ups

**Backend**

- Tables: `tasks`, `task_notes`, `task_activities`
- `TaskService`, events/subscriber (audit + assignment mail), tenant API routes
- Permissions: `tasks.view|create|update|delete|assign|complete`
- Pest: `tests/Feature/Tenant/Task/TaskTest.php`

**Frontend**

- Tasks list / form dialog / detail drawer; nav gated by module + permission
- Playwright: `npm run test:e2e:tasks` (`--project=tenant`)

**Docs**

- [modules/tasks.md](/user-guide/tasks-overview) (+ user / developer / production)
- [api/tenant-v1-tasks.md](/api/tenant-v1-tasks)

---

## Leads reference module (2026-07-12)

**Architecture**

- First product module on the frozen foundation; blueprint for Tasks and later modules
- Flat Laravel layout (no Modules package); `module:leads` + Spatie RBAC
- Pipeline-ready domain: stages, status workflow, assignment, notes, follow-ups, timeline

**Backend**

- Tables: `lead_stages`, `leads`, `lead_notes`, `lead_follow_ups`, `lead_activities`
- `LeadService`, events/subscriber (audit + mail notifications), tenant API routes
- Permissions: `leads.view|create|update|delete|assign`
- Auth payload includes `modules[]` for SPA entitlement gating
- Pest: `tests/Feature/Tenant/Lead/LeadTest.php`

**Frontend**

- Leads list / form dialog / detail drawer; nav gated by module + permission
- Playwright: `npm run test:e2e:leads` (`--project=tenant`)

**Docs**

- [modules/leads.md](/user-guide/leads-overview) (+ user / developer / production)
- [api/tenant-v1-leads.md](/api/tenant-v1-leads)

---

## Platform Freeze & Module Development Standard (2026-07-12)

**Architecture**

- Platform foundation locked — no redesign of Auth, Tenancy, RBAC, Billing, Marketplace, Settings, or Gateway architecture except critical security / data-integrity / production bugs
- Official [Module Development Standard](/developer-guide/module-development): flat Laravel layout, catalog + `module:` + Spatie permissions, audit + activity logging, Pest + Playwright, docs DoD
- Cursor rules added in Backend and Frontend (`.cursor/rules/platform-freeze.mdc`, `module-development.mdc`)
- **Leads** designated as the reference business module; future modules must mirror it

**Docs**

- [architecture/platform-freeze.md](/getting-started/platform-freeze)
- [modules/module-development.md](/developer-guide/module-development) (+ developer / production)

---

## Production Hardening (2026-07-12)

**Authentication**

- Shared tenant `/login` with Workspace field (slug/domain); `/central/login` isolated for platform admins
- Server-owned workspace resolution: host → bearer token → `workspace` input; fail-closed without context
- Email verification enforced for Central and Tenant (`verified` middleware + SPA verify pages)
- Sanctum token TTL wired to `session_lifetime_minutes`; Remember Me extends TTL; login lockout after failed attempts
- Removed client tenant persistence (`tenantStorage` / `VITE_DEFAULT_TENANT_DOMAIN`)

**Provisioning & tenancy**

- Central workspace create always requires an Owner; settings defaults and default role permissions seeded
- Suspended/archived workspaces denied at the API edge

**Security, payments, impersonation, audit**

- Tenant setting cache keys namespaced; isolation Pest coverage
- Stripe webhook signature verification + idempotency; payment matching by metadata; PaymentAttempt logging
- Impersonation issues real tenant tokens with timeout, banner, and revoke-on-end
- Broader PlatformAuditService coverage (auth, workspace, users, roles, settings, modules)

**Client / docs**

- Currency, date/time, locale, and timezone formatters consume bootstrap settings; SPA idle logout
- Authentication / tenancy docs updated for hybrid resolution and custom-domain readiness

---

## Manual QA — Production Readiness Fixes (2026-07-12)

**Backend**

- `DomainRule` now accepts platform hostnames including `tenant.localhost` and `tenant.myapp.com` (previously required three labels and rejected local domains)
- Central `RoleService` lists only `central-api` roles (orphaned `tenant-api` rows no longer leak into Central Users/Roles UI)
- Central role create always sets `guard_name=central-api` and scopes uniqueness to that guard
- `InitializeTenancy` re-resolves and switches tenant per request when the domain/header changes
- New `tenant.user` middleware rejects Sanctum tokens used against a different workspace (`EnsureTenantUserBelongsToCurrentTenant`)
- Pest: `DomainRuleTest`, `RoleListIsolationTest`, `TenantTokenIsolationTest`

**Frontend**

- Tenant form shows domain validation errors and uses `tenant.localhost` placeholder
- Timezone options always include `UTC` so the default value displays correctly

---

## Tenant Users, Roles & Permissions (RBAC)

**Backend**

- Per-workspace roles via `roles.tenant_id` (no Spatie teams); permissions remain shared `tenant-api` vocabulary
- Expanded `config/tenant-permissions.php` (users, roles, settings, leads, tasks)
- Tenant User + Role APIs: CRUD, suspend, password change, clone, permissions matrix
- Owner (`superadmin`) bootstrap with full permissions; protected default roles
- Legacy backfill: `php artisan tenants:isolate-roles` (+ lazy ensure on Users/Roles APIs)
- Pest: user/role CRUD, permission assignment, authorization, workspace isolation, legacy backfill

**Frontend**

- Tenant `/users`, `/roles`, `/roles/matrix` reusing Central pages with workspace-aware copy and routes
- Administration nav: Users / Roles (permission-gated)
- Playwright: `npm run test:e2e:tenant-rbac`

**Docs**

- `authorization/tenant-rbac*.md` — architecture, user guide, production security

---

## Tenant Branding & Configuration

**Backend**

- `TenantSettingService` resolves workspace settings with hierarchy: tenant override → tenant profile → Central → system default
- Tenant Settings API: list/update, branding upload, test mail, public bootstrap
- SMTP passwords encrypted; runtime mail uses tenant SMTP when `mail_host` is set, otherwise Central
- Branding assets stored under `tenants/{uuid}/branding/…`
- Permissions: `settings.list`, `settings.update`
- Pest coverage for resolver + API

**Frontend**

- Tenant Settings page (`/settings`) — General, Branding, Mail with searchable selects, color picker, uploads
- Settings store bootstraps resolved tenant branding when a workspace domain is known
- Playwright: `npm run test:e2e:tenant-settings`

**Docs**

- `settings/tenant-settings*.md` — hierarchy, SMTP, storage, security

---

## Tenant Application UI Foundation

**Frontend**

- Tenant protected routes now use the shared `AppLayout` shell (Sidebar, Topbar, Breadcrumbs, Command Palette, User Menu)
- Context-aware navigation: `centralNavigationGroups` vs `tenantNavigationGroups`
- Tenant sidebar: Dashboard, Leads, Tasks, Settings, Profile
- Tenant dashboard redesigned as layout-matched placeholders (welcome, workspace info, modules, activity, quick actions)
- Leads / Tasks / Tenant Settings reserved via `PlaceholderPage`
- Shared Profile page works on both `/profile` and `/central/profile`

**Docs**

- Shared layout developer + tenant user guides
- Architecture note for shared design system / layout reuse

---

## Tenant Authentication Foundation

**Backend**

- Self-service registration creates workspace owner, default roles/permissions, and returns a tenant Sanctum token
- Password reset emails point at SPA routes via `FRONTEND_URL`
- Tenant dashboard placeholder returns workspace + installed modules
- Email verification architecture prepared (`MustVerifyEmail` + signed verify/resend routes)
- Impersonation helper reserved for future tenant token handoff

**Frontend**

- Tenant auth at `/login`, `/register`, `/forgot-password`, `/reset-password/{token}`
- Central auth moved under `/central/*` with isolated token storage
- Tenant dashboard placeholder for auth/impersonation verification

**Docs / tests**

- Authentication developer, user, and production guides
- Pest coverage for tenant auth; Playwright auth suites updated for `/central` + tenant flows

---

## Features layer removed — module licensing + Spatie authorization

Licensing and authorization are fully decoupled.

**Architecture**

- Removed Features catalog (model, API, UI, entitlements `features[]`, `features.*` permissions, `features` table)
- Modules remain pure licensing products via `workspace_module_subscriptions`
- User access stays on Spatie Roles & Permissions
- Tenant gating: `module:{slug}` (licensing) then `can:{permission}` (authorization)
- Entitlements payload is now `{ core, modules }` only
- Default modules unchanged: Leads + Tasks (free, included, non-removable)

**Backend**

- `EnsureModule` middleware replaces `EnsureModuleFeature`
- Catalog seeder no longer creates Feature rows
- Migration drops `features` table

**Frontend**

- Features admin page, nav, API client, and Playwright suite removed
- Marketplace / tenant details no longer show feature badges

---

## Payment Gateway Management

Gateway-agnostic payment provider management for Central Billing.

**Architecture**

- Billing Engine talks only to `PaymentGatewayInterface` via `GatewayManager`
- Stripe/Cashier isolated inside `StripeGateway`; arch tests enforce isolation
- Admin APIs for enable/disable/default/config/mode/test/webhooks/logs/capabilities
- Encrypted gateway credentials; secrets never returned to the frontend
- Generic webhook ingress `POST /webhooks/gateways/{code}` + Cashier Stripe route

**Schema**

- Expanded `payment_gateways` (mode, encrypted config, webhook/test metadata)
- Added `payment_attempts`, `gateway_logs`, `webhook_logs`
- `payment_methods` remains the workspace preferred-method store

**Frontend**

- Top-level **Billing** nav: Dashboard, Invoices, Payments, Transactions, Refunds, Payment Methods, Payment Gateways, Coupons, Taxes, Billing Logs
- Full Payment Gateways management UI (configure Stripe fields, sandbox/live, test connection, logs)

**Docs**

- `billing/payment-gateways.md` (+ developer/user/production/webhooks guides)
- Updated `billing-engine.md` and `stripe-cashier.md`

---

## Central Application Settings refactor

Rebuilt system settings so every key is validated and consumed at runtime.

**Backend**

- Expanded mail/security/branding/localization settings; removed unused placeholders (`primary_color`, feature-flag duplicates, display-only queue/disk keys)
- Runtime config overlay (app name, timezone, locale, session lifetime, mail From/SMTP, Cashier currency)
- Encrypted `mail_password`, branding file uploads, test-mail endpoint
- Public bootstrap + self-service workspace registration gated by `registration_enabled`
- Tenant-only maintenance middleware (`tenant.available`); Central stays fully operational
- Centralized `PasswordRule` / `Password::defaults()` from security settings
- Support email + company name injected into tenant-facing auth emails

**Frontend**

- Settings UI rebuilt with SearchableSelect for timezone/locale/currency/formats
- App title, sidebar, button color CSS vars, favicon/logo from public settings
- App-wide date/time helpers; registration-closed and branded maintenance pages

**Tests / docs**

- Expanded Pest settings suite; Playwright settings coverage for registration-closed + maintenance copy
- Added Settings user / developer / production guides under `settings/`
- Updated API, admin UI, database, and testing docs

---

## Tenant form cleanup

Removed `owner_id` and `address` from the `tenants` schema and admin UI. Timezone, currency, country, and locale are searchable selects. Logo is an image upload (`logo` file field → `logo_path` / `logo_url`).

---

## Central QA stabilization (Playwright)

Stabilized the Central Application with a full Playwright pass before further Tenant Application work.

**Fixed**

- Logout now revokes only the current Sanctum token (was deleting all tokens and breaking parallel E2E sessions)
- Dashboard growth/revenue series API keys aligned to frontend contract (`count`, `amount`) — removed chart `NaN` display
- Settings E2E opens the Billing tab before toggling trial flags
- Auth greeting assertion matches time-based welcome copy
- Roles cleanup searches before deleting the original role after clone

**Added (Playwright)**

- Module suites: marketplace, billing, impersonation, permissions, profile
- Per-module npm scripts (`test:e2e:marketplace`, `test:e2e:billing`, …)
- Smoke coverage for Marketplace route

**Docs**

- Updated `testing/playwright.md` and Frontend `docs/testing/PLAYWRIGHT.md`

---

## Modular foundation complete (Phases 1–6)

Delivered marketplace APIs, Billing Engine, impersonation, and the financial ledger on top of the module-licensing foundation.

**Added**

- Marketplace: `GET /marketplace/modules`, `GET /marketplace/modules/{module}` (published catalog, dependency hints, `?tenant_id=` install state)
- Module subscriptions: `GET /module-subscriptions`, show, `POST …/cancel`, `POST …/deactivate`; `POST /tenants/{tenant}/modules` (install)
- Billing Engine (`BillingEngine`, `GatewayManager`, `ManualGateway`, `StripeGateway`, `ProrationCalculator`)
- Consolidated billing: `php artisan billing:run-consolidated` (scheduled daily); one invoice per workspace billing cycle for all billable active modules
- Financial ledger tables + read APIs: `invoices`, `invoice_items`, `payments`, `payment_transactions`, `payment_gateways`, `payment_methods`, `billing_addresses`, `taxes`, `coupons`, `refunds`, `credit_notes`
- Impersonation: `impersonation_sessions` table; `POST /tenants/{tenant}/impersonate`, `POST /impersonation/{id}/end`
- Permissions: `module-subscriptions.*`, `invoices.*`, `payments.*`, `impersonation.*`

**Admin UI**

- Marketplace browse screen
- Tenant details tabs: Overview | Modules | Billing; impersonate action with reason prompt
- Module catalog form retains marketplace pricing fields

**Unchanged from prior entry**

- Plans removed; Leads + Tasks remain default-included, non-billable
- `workspace_module_subscriptions` is licensing SoT; Cashier/Stripe is a gateway driver only

---

## Module licensing foundation (Plans removed)

Replaced plan-based licensing with workspace module subscriptions.

**Removed**

- Plans, plan modules/features/limits, limit definitions, usage counters
- Plan-based `tenant_subscriptions` / `subscription_events`
- Central API/UI for plans, limits, and tenant-subscriptions
- `default_plan_id` system setting

**Added**

- Module catalog fields: `uuid`, pricing, `trial_days`, `version`, `status`, `is_default_included`, `is_billable`, Stripe price IDs
- `module_categories`, `module_dependencies`
- `workspace_module_subscriptions` + history
- Workspace billing profile: `billing_anchor_day`, `billing_cycle`, `proration_mode`, `next_billing_at`
- `EntitlementService` + `GET /tenants/{tenant}/entitlements`
- `config/core-platform.php` for always-on platform capabilities
- Catalog seed: **Leads** and **Tasks** only (included, non-billable)
- New workspaces auto-install Leads + Tasks (`source=included`, not cancellable by owners)

---

## Prior: Central SaaS Platform completion

See git history for the earlier plan-based Central Platform delivery notes (tenants, users, roles, Cashier scaffolding, dashboard). That licensing model has been superseded.

