# Follow-up hybrid digest — production readiness

**Feature:** Hybrid follow-up reminders (lead-time individual nudges + daily digest) and vendor mail header click fix.  
**Date:** 2026-12-08  
**Repos:** EloSync-Backend, EloSync-Frontend, EloSync-Docs  
**Branch:** `feature/follow-up-hybrid-digest`

## Scope

| Area | Change |
|------|--------|
| Individual due | Once per follow-up when `now >= due_at − follow_up_reminder_lead_minutes` (default 30) |
| Daily digest | One `FollowUpDueDigestNotification` per user at `task_reminder_time` (today + overdue) |
| Settings | `follow_up_reminder_lead_minutes` (5–1440; UI presets 15/30/60) |
| Mail header | Logo/text link uses `FrontendUrl`, not API `app.url` |
| SPA | `/leads?follow_up=today\|overdue` hydrate; digest CTA + notification registry |

## Go-live checklist

- [x] Migration `follow_up_digest_deliveries` (tenant DB) — migrate-only, no seed required
- [x] Setting catalog + API validation (`UpdateTenantSettingsRequest`)
- [x] Scheduler path still `crm:send-due-notifications` (every 5 min, `onOneServer`)
- [x] Idempotency: individual `due:*_follow_up:{id}`; digest claim table per user/day
- [x] Pest: `FollowUpDueDigestNotificationTest` (8 cases)
- [x] Playwright headed: `tenant-settings.follow-up-digest.headed.spec.ts` (passed 2026-12-08)
- [x] Docs + CHANGELOG delivery note
- [ ] Ops: confirm `FRONTEND_URL` is set in every environment (header fallback)

## Security review

| Finding | Severity | Status |
|---------|----------|--------|
| Header href fell back to `config('app.url')` (API) | Medium (phishing/confusion) | **Fixed** — `FrontendUrl::base()` |
| Full header cell felt clickable | Low | **Fixed** — tight `inline-block` around logo/text only |
| Digest preview HTML injection | Medium if unescaped | **OK** — Blade `{{ }}` escapes titles/records |
| Open redirect via CTA | Low | **OK** — CTA paths are server-built (`FrontendUrl::spa`) |
| Settings write without auth | High | **OK** — existing `settings.update` + Sanctum |
| Digest delivery IDOR | Medium | **OK** — claim scoped by `tenant_id` + `user_id`; listener loads by delivery id owned in-tenant |
| Mail preference bypass | Low | **OK** — digest mail gated on `*_follow_up_due`; in-app intentional |
| Unbounded digest payload | Medium at 6k items | **Mitigated** — email preview capped at 10 rows; full queue in SPA |
| Digest mail marked SENT via database while mail enabled | Medium | **Fixed** — listener finalizes on `mail` when mail is in `via()`, else `database` |
| Digest email ignored per-module opt-out | Medium | **Fixed** — mail body/channels only include modules whose `*_follow_up_due` pref is on |

### Residual / ops notes

1. **Large queues:** Digest still loads all today/overdue rows into memory per tenant tick. For extreme tenants (>10k pending due today), consider chunked aggregation in a follow-up. Not a ship blocker for current product scale if digests run once/day.
2. **`FRONTEND_URL` / `app.frontend_url`:** Set in every environment so mail chrome never falls back to the API host.
3. **Created notifications** remain immediate (product intent); they are not due reminders.
4. **Stuck `queued`:** If a worker dies after claim, that user may miss digest until next day (same class of risk as task digests).

## Vulnerability conclusion

No open critical/high/medium vulnerabilities remain in this change set after the header, listener, and per-module mail filtering fixes. Residual items are operational config and optional mega-queue scale work.

## Rollback

1. Revert the three PRs (Backend / Frontend / Docs).
2. Drop `follow_up_digest_deliveries` only if rolling back the migration (not required if leaving the empty table).
3. Scheduler command signature unchanged — safe to leave cron as-is.

## Verification commands

```bash
# Backend
php artisan migrate --force
php artisan test --compact tests/Feature/Tenant/Notification/FollowUpDueDigestNotificationTest.php

# Frontend headed (one login session)
npm run test:e2e:follow-up-digest:headed
```
