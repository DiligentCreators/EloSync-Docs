# Tenant Users API

Workspace user administration under `/api/tenant/v1/users` (Sanctum `tenant-api`, tenancy middleware, permission gates).

## List filters

`GET /users` supports:

| Query | Effect |
|-------|--------|
| `status=active` | `is_suspended = false` |
| `status=suspended` | `is_suspended = true` |
| `verified=1` (truthy) | `email_verified_at` is not null |

Assignee / host pickers should pass `status=active&verified=1`. Eligible assignee validation (`User::isEligibleAssignee`) also requires a verified, non-suspended user.

## Employee link field

Returned on list/show:

| Field | Type | Notes |
|-------|------|-------|
| `employee_id` | integer \| null | Id of the linked Employees directory row when one exists; otherwise `null`. |

## Create employee from user

### `POST /users/{user}/create-employee`

Creates a linked Employees directory record for a user that does not already have one (retrofit after installing the Employees module).

| Middleware | Value |
|------------|-------|
| Module | `module:employees` |
| Permission | `can:employees.create` |
| Policy | Actor must be able to `view` the user |

Defaults: next `EMP-####` number, name split from `user.name`, `email` from the user, hire date = today in the workspace timezone, `employment_type = full_time`, `status = active` (or `inactive` if the user is suspended). Concurrent calls are serialized with a user-row lock. Soft-deleted employees keep historical `user_id` but clear `active_user_id`, so re-provision is allowed.

| Status | When |
|--------|------|
| `201` | Employee created (body uses Employee resource) |
| `404` | User soft-deleted |
| `403` | Module not installed or missing `employees.create` |
| `422` | User already has an active linked employee |

Also: create user accepts optional `create_employee` (boolean, default `true` when Employees is installed).

## CRM preference fields

Returned on list/show and accepted on create/update:

| Field | Type | Default | Notes |
|-------|------|---------|-------|
| `exclude_from_lead_auto_assign` | boolean | `false` | When `true`, user is omitted from lead assignee pickers and equal-distribution import/bulk. Workspace owners are typically `true`. |
| `receive_website_leads` | boolean | `false` | When `true`, user may receive custom webhook leads when an endpoint has `assign_to_website_recipients` enabled. Must also pass `eligibleLeadAssignees`. |
| `receive_all_users_daily_summary` | boolean | `false` | When `true`, at **Daily Reminder Time** the user receives the **team** (user-wise) CRM summary email and **not** a personal summary. Workspace **Owners** (`superadmin`) always receive the team digest regardless of this flag. Prefer Admin/manager for non-owner grants. |
| `lead_commission_rate` | number \| null | `null` | Optional default commission percentage (0–100). Snapshotted onto `leads.commission_rate` when this user is assigned via the assign endpoint. Reporting/display only — not used for payouts. |

Example create payload fragment:

```json
{
  "name": "Sales Manager",
  "email": "manager@example.com",
  "password": "Password1!",
  "role": ["manager"],
  "exclude_from_lead_auto_assign": false,
  "receive_all_users_daily_summary": true,
  "lead_commission_rate": 12.5
}
```

These columns are not mass-assignable on the `User` model; `TenantUserService` applies them via `forceFill` after validation.

## Clear login lockout

### `POST /users/{user}/clear-lockout`

Clears persisted failed-login lockout fields (`failed_login_attempts`, `locked_until`) so the user can sign in without waiting for the lockout window.

| Middleware / policy | Value |
|---------------------|-------|
| Permission | `users.clear-lockout` |
| Throttle | `throttle:10,1` |
| Audit | `tenant_user_lockout_cleared` |
| Policy | `TenantUserPolicy::clearLockout` — denies self; **allows** workspace owners (unlike suspend) |

List/show include `is_login_locked`, `locked_until`, and `failed_login_attempts`.

## Privilege ceiling (roles & users)

Workspace **Owners** (`superadmin`) may grant any installed-module permission and assign any non-protected role. Other actors:

| Surface | Rule |
|---------|------|
| `PUT /roles/{role}` permissions | May grant only permissions they already hold (module-installed check still applies) |
| `POST /roles/{role}/clone` | Cannot clone protected roles (`superadmin`); cannot use reserved names; cannot clone a role whose permissions exceed theirs |
| `POST/PUT /users` `role` | Cannot assign a role that contains permissions they do not hold; protected Owner role remains API-blocked |
| `PUT /users/{user}` email | Denied (`422` on `email`) when the target holds permissions the actor does not |
| `POST /users/{user}/change-password` | Always revokes the target’s Sanctum tokens; audits `tenant_user_password_reset` |

## User impersonation (login as user)

Same-workspace support handoff. Not a marketplace module; gated by Spatie permission only.

### `POST /users/{user}/impersonate`

| Middleware | Value |
|------------|-------|
| Permission | `can:users.impersonate` |
| Policy | `TenantUserPolicy::impersonate` — denies self and workspace Owner (`superadmin`) |

Body:

| Field | Rules |
|-------|-------|
| `reason` | required, string, 5–1000 chars |

Behavior:

- Mints a Sanctum token named `user-impersonation` for the target (TTL 1 hour)
- Creates a `user_impersonation_sessions` row (actor, target, reason, IP, user agent, PAT id)
- Audits `user_impersonation_started`
- Rejects nested impersonation when the current bearer token is named `impersonation` (Central) or `user-impersonation`
- Rejects suspended targets (`422` on `user`)
- Rejects workspace Owner targets (`403`) even if the actor was granted `users.impersonate`

Response `201` includes session fields plus `target_token` and `expires_at`.

### `POST /user-impersonation/{userImpersonation}/end`

Authorizes when the current Sanctum PAT matches the session’s `personal_access_token_id`, or the actor still holds `users.impersonate` and owns the session. Ends the session, revokes the target PAT, audits `user_impersonation_ended`.

### `POST /user-impersonation/{userImpersonation}/return`

Authenticated by the active target impersonation PAT. Ends the session, revokes the target PAT, and returns a fresh `actor_token` so the SPA never needs to stash the actor bearer in browser storage.

Central platform impersonation (`POST /api/central/v1/tenants/{tenant}/impersonate`) remains a separate product surface.

## Related

- [Tenant Employees API](/api/tenant-v1-employees)
- [Tenant notifications — daily CRM summary](/api/tenant-v1-notifications#scheduled-due-digests)
- [Daily CRM summary production](/deployment/daily-crm-summary)
- [Tenant RBAC user guide](/user-guide/tenant-rbac)
- [Authentication (developer)](/developer-guide/authentication#impersonation-compatibility)
