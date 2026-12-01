# Payments Module

Tenant customer-billing module on the frozen platform — the second Phase 3 (Billing) module, shipped alongside [Invoices](/user-guide/invoices-overview). Records payments a tenant receives from its own customers and allocates them against outstanding [Invoices](/user-guide/invoices-overview), driving the invoice's `amount_paid` / `balance_due` / status forward.

**Hard dependency on Invoices.** Unlike Invoices (which installs standalone), Payments declares a **required** `module_dependencies` row on Invoices — a workspace must have Invoices installed before Payments can be enabled from Marketplace.

> **Naming note:** the backend model is `CustomerPayment` (table `customer_payments`) — distinct from the platform's own **Central Billing → Payments** ledger (subscription payments the platform charges *tenants* for their module licenses). This module records payments a tenant receives *from its own customers*.

## Guides

| Audience | Document |
|----------|----------|
| Operators / workspace users | [payments.md](/user-guide/payments) |
| Engineers | [payments.md](/developer-guide/payments) |
| Production / ops | [payments.md](/deployment/payments) |
| Module Development Standard | [module-development.md](/developer-guide/module-development) |
| Reference blueprint | [invoices-overview.md](/user-guide/invoices-overview) |
| Tenant API | [../api/tenant-v1-payments.md](/api/tenant-v1-payments) |

## Capabilities

- Payment fields: amount, currency, method (`cash`, `bank_transfer`, `cheque`, `card_manual`, `other`), paid-at date, reference, notes, optional contact/company link (gated **New** when entitled + create), optional `deposit_account_id` (Accounting soft dep)
- Auto-numbered (`PAY-00001`; prefix backed by the `payments_number_prefix` tenant setting, default `PAY-` — editable under **Settings → General → Document number prefixes**)
- Allocations — split a payment's amount across one or more invoices (`customer_invoice_id` + `amount` per row); stored on draft but only applied to invoice balances once **posted**
- Status workflow: `draft → posted → void` (`POST /payments/{id}/post`, `.../void`) — posting a payment adds each allocation to its invoice's `amount_paid` and recalculates the invoice balance/status; when Accounting is installed, also posts Dr deposit / Cr AR; voiding reverses allocations and voids the linked journal
- Assignment with assignee scoping via `payments.assign`
- Notes + domain activity timeline (mirrors Invoices)
- **Posted** payments: branded **receipt PDF** (`GET /payments/{id}/pdf`) and **email receipt** (`POST /payments/{id}/email`, `payments.send`) — mirrors invoice/estimate/quotation email; only `posted` status (draft/void → 422)
- Trash filtering plus **Restore** and **Delete permanently**
- Module licensing (`module:payments`) + Spatie permissions — **free Marketplace opt-in** (Billing category), **requires Invoices**; optional soft dep on Accounting
- Audit + activity logging; assignment notification
- Tenant online capture via Customer Portal (**1.6.0**; multi-gateway in Payment Gateways **1.0.0**) — install the free [Payment Gateways](/user-guide/tenant-payment-gateways) module (requires Payments) and Customer Portal; unpaid invoices with a balance show **Pay now** for every ready workspace gateway (Stripe, Creem, or Kelviq). One ready gateway → **Pay now**; several → pick a provider, then **Pay now**. Successful checkout posts a gateway payment and applies it to the invoice. See [Payments — User Guide](/user-guide/payments#online-payments-customer-portal)
- Live Stripe refunds of those card payments (**1.7.0**) — on a posted Stripe payment, **Refund via Stripe** sends the amount back to the card (partial or full, up to the refundable balance) and records the same ledger refund, invoice reversals, and accounting entry as a manual refund. Cash, bank, cheque, and other methods keep **Record refund** (ledger only). A refund created in the Stripe Dashboard is recorded once when `refund.created` arrives. See [Payments — User Guide](/user-guide/payments#online-payments-customer-portal)

## Permissions

`payments.view` · `create` · `update` · `delete` · `restore` · `force.delete` · `assign` · `post` · `void` · `send`

Enable Payments from Marketplace (free) — **Invoices must already be installed**; Marketplace blocks the install otherwise. Catalog: slug `payments`, category `billing`, `is_default_included = false`, `is_billable = false`, `sort_order = 20`. Version **1.3.0**.

## Related modules

**Required:** [Invoices](/user-guide/invoices-overview) — Payments cannot be installed or record allocations without it. **Optional:** Contacts and Companies (customer pickers only appear/validate when entitled); [Accounting](/user-guide/accounting-overview) for deposit accounts + auto-journals; the free [Payment Gateways](/user-guide/tenant-payment-gateways) module (requires Payments) plus [Customer Portal](/user-guide/customer-portal) for **Pay now**. See [Module Dependencies](/architecture/module-dependencies).

## Explicitly deferred

- Multi-currency conversion
