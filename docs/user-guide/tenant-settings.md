# Tenant Settings — User Guide

Workspace **Settings** lets each tenant customize identity and mail without affecting other workspaces or the Central Application.

## Open Settings

In the Tenant Application sidebar, open **Settings**.

You need permission to view/update settings (workspace owners have this by default).

## Workspace timezone

**Timezone** under General is the single clock for the whole workspace. When it is set to e.g. `Asia/Karachi`, every date and time in the Tenant Application follows that zone — not the server’s UTC clock and not the browser’s local zone alone:

- Daily Reminder Time (task digest + follow-up digest + daily CRM summary emails)
- Follow-up reminder lead time (individual due nudges before `due_at`)
- Contract renewal notice window (in-app alerts for Active contracts nearing end date)
- Task due dates and lead follow-up due times
- Meeting and calendar start/end times (and meeting reminders)
- Attendance “today”, office start/end + late grace (on-site and remote), and optional login auto check-in when enabled

There is no separate attendance or meeting timezone. Change **Timezone** once; all of the above move with it. The same rule applies to every current module and any future module that shows dates, due times, schedules, or office hours.

## General

| Field | Behavior |
|-------|----------|
| **Workspace Name** | Display name for the workspace. Also used as the browser/app title unless you set Application Name. |
| **Application Name** | Optional title override. Leave blank to use Workspace Name. |
| **Company Name** | Used in emails and documents. |
| **Timezone** | Workspace wall-clock zone for reminders, due dates, meetings, calendar, and attendance. Inherit from Central when not customized. |
| **Locale / Currency** | Workspace defaults. Inherit from Central when not customized. |
| **Daily Reminder Time** | Local workspace time (default `09:00`) in **Timezone** — not server UTC — for the daily CRM summary email, the consolidated task due digest, and the **daily follow-up digest**. Assignees still get in-app alerts per due/overdue task. |
| **Follow-up reminder lead time** | Minutes before each follow-up’s due time to send the individual due nudge (default **30**; presets **15 / 30 / 60**). In-app always; email only if the matching follow-up due toggle is on. |
| **Contract renewal notice (days)** | How many days before an **Active** contract’s end date to show an in-app renewal reminder (`contract_renewal_notice_days`, default **30**, range 1–365). Requires the Contracts module. |
| **Require phone on contract accept** | When on, public contract sign links require a mobile number (`contracts.acceptance_require_phone`, default **off**). Requires Contracts. |
| **Require signature image on contract accept** | When on, customers must draw or upload a signature image (`contracts.acceptance_require_signature_image`, default **off**). Requires Contracts; enabling requires Storage (Settings switch disabled / API 422 without it). |
| **Require ID document on contract accept** | When on, customers must upload a national ID or passport as proof (`contracts.acceptance_require_id_document`, default **off**). Requires Contracts; enabling requires Storage (Settings switch disabled / API 422 without it). |
| **Require phone on quotation accept** | When on, guest quotation client links require a mobile number (`quotations.acceptance_require_phone`, default **off**). Requires Quotations. |
| **Require signature image on quotation accept** | When on, customers must draw or upload a signature image (`quotations.acceptance_require_signature_image`, default **off**). Requires Quotations; enabling requires Storage (Settings switch disabled / API 422 without it). |
| **Require ID document on quotation accept** | When on, customers must upload a national ID or passport as proof (`quotations.acceptance_require_id_document`, default **off**). Requires Quotations; enabling requires Storage (Settings switch disabled / API 422 without it). |
| **Default meeting provider** | Preselects None / Google Meet / Zoom on the Meetings schedule form (`meetings_default_provider`). Connecting providers is done under Meetings → Integrations. |
| **Trash retention** | How long soft-deleted items stay in Trash before automatic permanent purge (`trash.retention_days`). Choose **30**, **90**, or **365** days, or **Forever**. Applies to leads, tasks, contacts, companies, invoices, and other SoftDeletes modules (not Team Chat messages — see Team Chat retention; not Email mailboxes — disconnect those separately; not IMAP Email Trash folders). Purge is irreversible. |
| **Document number prefixes** | When entitled modules are installed, customize auto-number prefixes (for example `INV-`, `PAY-`, `PO-`, `HD-`) for invoices, payments, credit notes, estimates, purchase orders, expenses, assets, and Help Desk tickets. |

## Notifications

**Settings → Notifications** controls which **event emails** the workspace sends. Defaults are **off** for every toggle. In-app notifications and browser push are not affected.

| Toggle | When email is sent (if enabled) |
|--------|----------------------------------|
| **Task assigned** | A task is assigned to someone |
| **Task completed / reopened** | A task is completed or reopened |
| **Mentioned in a task comment** | Someone @mentions you in a task comment |
| **Follow-up created** | A lead follow-up is created |
| **Follow-up due / daily digest** | Lead follow-up due nudge (before due time) and inclusion in the daily follow-up digest email |
| **Mentioned in a lead note** | Someone @mentions you in a lead note |
| **Mentioned in a help desk note** | Someone @mentions you in an internal help desk note |
| **Mentioned in … note** (per module) | Someone @mentions you in a staff note on that record (company, contact, invoice, quotation, estimate, and other note-capable modules). Each module has its own toggle; defaults are off. |
| **Meeting events** | Meeting invite, update, cancel, or reminder |
| **Other module assignments** | Contact, company, opportunity, invoice, and similar assignment emails |

Type `@` in a record’s Notes (full page or list peek) to mention a teammate. They get an in-app notification; email only if the matching toggle above is on.

Always sent (not toggleable here):

- Daily task due digest and daily CRM summary (at **Daily Reminder Time**)
- Auth emails (password reset, email verification)

Follow-up digests (at **Daily Reminder Time**) honor the follow-up due email toggles above. In-app digest and individual due nudges still fire when those toggles are off.

## Team Chat

Shown when the **Team Chat** module is installed.

| Field | Behavior |
|-------|----------|
| **Message & file retention** | How long Team Chat keeps messages and attachments (`team-chat.retention_days`). Choose **30**, **90**, or **365** days, or **Forever**. Forever keeps history indefinitely; otherwise older messages (and their files) are permanently purged on a schedule. |

See [Team Chat](/user-guide/team-chat).

## Live Chat

Shown when the **Live Chat** module is installed and you have `live-chat.manage`.

Configure the website widget (greeting, branding, embed snippet, business hours, offline mode), departments, and canned replies. These settings save on the Live Chat APIs (not the workspace **Save settings** button). Open the agent inbox from **Communication → Live Chat**.

Deep link: `/settings?tab=live-chat`.

See [Live Chat](/user-guide/live-chat).

## Attendance

Shown when the **Attendance** module is installed.

| Field | Behavior |
|-------|----------|
| **Office start / end time** | Local workspace office hours (**Timezone** above) used for on-site late classification (self check-in and manual records). Separate from Daily Reminder Time. |
| **Grace period (minutes)** | On-site check-ins after start time plus grace are marked **Late** (default `15`). |
| **Remote office start / grace** | Separate late threshold when staff check in as **Remote**. |
| **Show check-in / check-out** | When off, self-service Check in / Check out buttons are hidden (default on). |
| **Require late check-in reason** | When late, staff must pick a catalog reason (**Other** needs a written note). Default on. |
| **Auto check-in on login** | Off by default. When on, first login of the day may create an on-site check-in if the user is **not** late, or if late reasons are not required. When late **and** late reasons are required, login does **not** check in — staff must use **Check in** on Attendance. |
| **Daily late report email** | Off by default. When on, Owners/Admins receive a company-wide email after the configured local time listing who checked in late and who has not checked in yet (past office start + grace). Department managers receive the same report scoped to their team only. |
| **Late report send time** | Workspace-local `H:i` (default `09:30`). Uses **Timezone** above. |
| **Yesterday’s attendance email** | Off by default. Morning digest of yesterday’s late arrivals and missing check-outs. Owners/Admins receive the company digest; department managers receive their department employees only. |
| **Yesterday report send time** | Workspace-local `H:i` (default `08:00`). |
| **Work week days** | Weekdays that count as working days for payroll calendars (default Mon–Fri), using workspace-local dates. |
| **Deduct salary for absences / unpaid leave** | When on (default), pay runs reduce net for unexcused absences and approved unpaid leave. |
| **Deduct salary for offs/holidays next to absences** | Off by default. When on, absence or unpaid leave on the working day before or after a weekly off or holiday also deducts those days. Paid leave does not bridge. |
| **Deduct salary for late check-ins** | Off by default; optional late ladder converts late counts into day-salary deductions. |

See [Attendance](/user-guide/attendance).

## Security

| Field | Behavior |
|-------|----------|
| **Session timeout (minutes)** | How long a signed-in user may stay idle before the app signs them out (`1`–`43200`). Inherits the Central platform default when not customized. Never-expire (`0`) is no longer available. |

Password length / uppercase / special-character rules stay under Central Settings.

## Branding

| Field | Behavior |
|-------|----------|
| **Button color** | Primary buttons, accents, and invoice PDF chrome for this workspace. |
| **Support email** | Shown in tenant-facing emails and on invoice PDFs when set. |
| **App logo** | Square mark shown as a circle on the sidebar and customer portal after login. Requires **Branded**. Leave unset to inherit Central. |
| **Auth logo** | Horizontal mark allowed. Used on staff auth, portal auth, maintenance, registration-closed, and quotation / contract accept pages. Requires **Branded**. |
| **Email logo** | Horizontal mark allowed. Used in tenant mail chrome. Requires **Branded**. |
| **Invoice / PDF logo** | Used on invoice / quotation / estimate PDFs and guest share pages. Available with **Branded** or **FBR Invoicing**. Invoice PDFs omit the logo until you upload one. An FBR-only invoice logo is not reused as the sidebar, auth, or mail mark. |
| **Favicon** | Browser tab icon. Requires **Branded**. |

Empty App / Auth / Email logos fall back to Central, then the invoice logo, then the EloSync default icon. Logo upload is web-only.

### Invoice company profile

Used on customer invoice PDFs (header and footer):

| Field | Notes |
|-------|-------|
| **Tagline** | Short line under the company name |
| **Address / Phone / Website** | Contact block |
| **Default payment terms** | e.g. Net 15 Days — used when issue/due dates cannot derive Net X days |
| **Default invoice notes** | Printed when the invoice memo is empty |

### Invoice payment details

Bank name, account name/number, IBAN, and SWIFT/BIC. If any field is set, the PDF shows a **Payment Information** section; leave all blank to hide it.

Hints under fields show when a value is still inheriting the Central default (branding color/email) or is unset.

With the **Branded** marketplace module, the email logo (or invoice logo fallback) and application name are also used in email chrome. Web push uses the App logo, then favicon, then invoice logo. See [Branded](/user-guide/branded).

## Marketplace

When Marketplace is enabled for the platform, **Settings → Marketplace** links to the catalog and to **Workspace billing**. From there you can **Install** free modules, **Subscribe** to paid ones, and **Remove** / **Cancel subscription** for opt-in modules you no longer need. A paid cancel keeps the module until the paid period ends. Core modules (Leads, Tasks) cannot be removed. Workspace billing shows the monthly USD invoice, queued pro-rata charges under $1.37, and invoice history for the current workspace. See [Tenant Application](/user-guide/tenant-application#marketplace-add--remove-modules).

## Leads

Shown when the **Leads** module is installed (**Settings → Leads**).

| Field | Behavior |
|-------|----------|
| **Inactivity alert (working days)** | First digest when an assigned lead has no meaningful activity for this many Mon–Sat days (`leads.inactivity_working_days`, default **3**). Set **0** to disable. |
| **Active leads only** | When on (default), only status **Active** is included. Won/Lost stages are never included (`leads.inactivity_active_only`). |
| **Skip leads with a scheduled follow-up** | When on (default), skip leads that already have a future pending follow-up (`leads.inactivity_skip_pending_follow_up`). |
| **Email managers a daily table** | When on (default), department managers (or workspace owners) get one email with clickable lead name, phone, and email. Leads stay assigned (`leads.inactivity_manager_email`). |
| **Notify assignees in-app** | When on (default), each assignee gets one bell/push digest instead of one alert per lead (`leads.inactivity_assignee_notify`). |
| **Remind again after (working days)** | How often to resend while the lead stays idle (`leads.inactivity_reminder_working_days`, default **7**). **0** sends only the first alert until someone logs activity. |
| **Require opportunity when converting** | When on, converting a lead must create an opportunity (`leads.convert_require_opportunity`, default **off**). Requires the Opportunities module (switch disabled / API 422 without it). |
| **Minimum opportunity amount** | When creating an opportunity on convert, the amount (or lead value fallback) must be at least this value (`leads.convert_min_opportunity_amount`, default **0**). |

See [Leads](/user-guide/leads#convert).

## Storage

When **Storage** is installed, **Settings → Storage** shows used / allowance bytes, the usage breakdown, the current pack (or the free base for that workspace), and a link to upgrade in Marketplace. A paid pack replaces the free base. New workspaces start at 100 MB; grandfathered workspaces keep 1 GB until cutover. Workspace admins with **`storage.manage`** can also set **Upload limits** (allowed file types and separate max sizes for images, videos, and other files). See [Storage](/user-guide/storage).

## Domain (Branded module)

When **Branded** is installed, **Settings → Domain** walks you through a three-step flow: enter your website address, copy DNS records into your domain provider, then check the connection. See [Branded](/user-guide/branded).

## Mail

Choose **Use system provider** to inherit Central Application mail, or **Use custom provider** for workspace-specific SMTP / Postmark / Mailgun.

- Password and API token fields never show the stored secret; leave blank to keep the existing value.
- With a custom Postmark/Mailgun provider, copy the workspace **Webhook URL**, set the signing secret, and select delivery events to process.
- Use **Send test** to verify delivery (uses the form values, including unsaved changes when supported).
- Delivery history is available under **Email logs** — open a message to view the full body and **Resend** when permitted.

## AI (AI Assistant module)

Shown when the **AI Assistant** module is installed and you have **`ai.manage`**.

| Field | Behavior |
|-------|----------|
| **Billing mode** | **Platform** uses Central’s provider and burns workspace credits, or **BYOK** with your own key. |
| **Provider** | Same catalog as Central: OpenAI, Anthropic, Gemini, OpenRouter, Groq, Mistral, DeepSeek, xAI, OpenAI-compatible, Ollama. |
| **API key / base URL** | Required for most providers; Ollama can use base URL only. Leave the key blank to keep the stored secret. |
| **Default model** | Curated suggestions per provider; OpenRouter and self-hosted providers accept custom model IDs. |
| **Assistant toggles** | Enable Ask EloSync and optional write suggestions. |
| **Workspace instructions** | Trusted tone/policy hints included in chat context. |

See [AI Assistant](/user-guide/ai-assistant).

## Developers

Requires permission `settings.manage_developers` (workspace owners and admins by default).

**Settings → Developers** is the workspace-wide integration surface (not a Marketplace module):

| Section | What it does |
|---------|----------------|
| **API tokens** | Create long-lived Bearer tokens (`es_…`) for calling `/api/tenant/v1`. The plaintext secret is shown **once** on create/rotate. Tokens act as the creating user — prefer a dedicated integration user with least privilege. |
| **Outbound webhooks** | Subscribe to domain events (`lead.created`, `customer_payment.posted`, Help Desk events, …). EloSync POSTs a signed JSON envelope to your HTTPS URL. Signing secret shown once. Use **Edit** (name / URL / events), **Send test**, **Enable/Disable**, and review **Recent deliveries**. Rotate/delete ask for confirmation. |

This is separate from **Leads → Integrations** (inbound lead ingest) and Automation’s per-workflow webhook action.

See [Tenant API & Webhooks](/developer-guide/tenant-api-webhooks) and [Tenant Developers API](/api/tenant-v1-developers).

## What you cannot change

Platform registration, maintenance mode, password policy, and billing defaults stay under Central Settings.
