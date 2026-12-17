# User ↔ employee status sync — production readiness

**Feature:** Bidirectional sync between tenant user login suspension and linked employee employment status (including required termination date).  
**Date:** 2026-12-17  
**Repos:** EloSync-Backend, EloSync-Frontend, EloSync-Docs  
**Branch:** `fix/user-employee-status-sync`

## Scope

| Area | Change |
|------|--------|
| User suspend | Linked **active** employee → `inactive` (terminated rows untouched) |
| User unsuspend | Linked employee → `active`; clears `termination_date` |
| Employee inactive / terminated | Linked user suspended; Sanctum tokens revoked |
| Employee active | Linked user unsuspended |
| Terminate validation | `termination_date` required when `status=terminated` (API + SPA + import) |
| Guards | Cannot suspend last owner / any owner / self via the employee status path |

## Go-live checklist

- [x] `UserEmployeeStatusSync` with reentrancy guard (no recursive loops)
- [x] Wired into `TenantUserService::suspend` / `unsuspend` (incl. bulk) and `EmployeeService::create` / `update` / bulk status
- [x] Form requests + employee form Zod require termination date
- [x] Pest: `UserEmployeeStatusSyncTest` (+ provision suite) — 20 passed
- [x] Playwright headed shared session: `employees.user-status-sync.headed.spec.ts` (5/5 passed 2026-12-17)
- [x] Docs: changelog + Users / Employees user-guide notes
- [ ] Ops: no migration — deploy code only; run existing migrate for unrelated pending columns if any

## Security review

| Finding | Severity | Status |
|---------|----------|--------|
| Infinite suspend ↔ inactive recursion | Medium (DoS / stack) | **Fixed** — syncing reentrancy flag |
| Employee inactive suspending last owner / owner / self | High (lock out workspace) | **Fixed** — `assertCanSuspendLinkedUser`; employee update rolls back in DB transaction |
| Half-synced state on failed user suspend | Medium | **Fixed** — employee create/update wrap status sync in `DB::transaction` |
| Privilege escalation via `employees.update` suspending arbitrary users | Medium | **Accepted by design** — structural owner/self guards only; intentional so HR status drives login without requiring `users.suspend`. Document for operators. |
| Token not revoked when employee inactivates user | High (session linger) | **Fixed** — token delete on suspend path from employee |
| Mass assignment of status without auth | High | **OK** — existing `employees.update` / Gate + FormRequest |
| Cross-tenant employee/user link | High | **OK** — tenancy scoped queries; `user_id` exists rule tenant-scoped |
| Terminated → unsuspend clears history date | Low (audit trail) | **Accepted** — product choice so rehire is attendance-ready; analytics use `termination_date` when present |
| Import terminate without date | Medium | **Fixed** — `EmployeeImportValidator` requires `termination_date` when status terminated |

### Residual / ops notes

1. **HR without `users.suspend`:** Staff with `employees.update` can suspend a linked non-owner login by setting inactive/terminated. Matches the bidirectional product requirement; owners remain protected.
2. **Unlinked employees:** No user side effect when `user_id` is null.
3. **Central users:** Out of scope (no employee records).

## Vulnerability conclusion

No open critical/high vulnerabilities remain in this change set after owner/self guards, transactional sync, token revoke, and termination-date validation. The intentional medium finding (employee update can suspend a linked non-owner without `users.suspend`) is documented product behavior.

## Rollback

1. Revert Backend / Frontend / Docs PRs.
2. No schema rollback required.

## Verification commands

```bash
# Backend
php artisan test --compact tests/Feature/Tenant/User/UserEmployeeStatusSyncTest.php

# Frontend headed (one login session)
npx playwright test e2e/tests/employees/employees.user-status-sync.headed.spec.ts --project=tenant --headed --workers=1
```
