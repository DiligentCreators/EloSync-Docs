# Billing Engine

Gateway-agnostic billing orchestration. Business licensing remains `workspace_module_subscriptions`; the engine handles purchase settlement, consolidated invoicing, and payment ledger writes.

See also: [Payment Gateway Architecture](/developer-guide/payment-gateways-overview).

## Components

| Piece | Role |
|-------|------|
| `BillingEngine` | Orchestrates install → invoice → payment → activation |
| `WorkspaceLicensingService` | Complimentary / trial / cost-SKU rules for install and Marketplace |
| `WorkspaceComplimentaryService` | Central complimentary toggle, tenant trial override, unpaid waive, trial expiry conversion |
| `WorkspaceBillingService` | Builds the monthly workspace invoice, queues sub-$1.37 pro-rata lines, and collects invoice totals |
| `GatewayManager` | Resolves `PaymentGatewayInterface` drivers (`manual`, `stripe`, `kelviq`, …) |
| `ManualGateway` | Synchronous settle (admin/manual payments) |
| `StripeGateway` | Checkout + webhook normalization to `GatewayEvent` (**only** Cashier/Stripe touchpoint) |
| `ProrationCalculator` | Mid-cycle purchase amount from workspace `proration_mode` |
| `InvoiceService` / `PaymentService` | Ledger CRUD |
| `PaymentGatewayService` | Admin gateway management |
| `GatewayModulePriceService` | Per-gateway module product/price mappings (`payment_gateway_module_prices`) |

Drivers implement `PaymentGatewayInterface`. Cashier tables are a Stripe mirror only — not the licensing or invoice SoT. `BillingEngine` must never import Stripe or Cashier. Modules never store provider price IDs.

## Proration modes

Set per workspace (`tenants.proration_mode`) or default via system setting.

| Mode | Mid-cycle purchase charge |
|------|---------------------------|
| `prorated` | Remaining days in current period ÷ period length × module price |
| `free_until_next` | `0` until next consolidated invoice |
| `none` | Full period price immediately |

## Purchase sequence (`purchaseModule`)

```
POST /tenants/{tenant}/modules  →  ModuleSubscriptionService::install
  ├─ non-billable / included → status=active immediately
  ├─ recurring billable → activate immediately
  │    ├─ pro-rata ≥ $1.37 (or yearly full price) → open invoice and collect the invoice total
  │    └─ pro-rata < $1.37 → queue on `billing_pending_charges` for the next monthly invoice
  └─ one-time billable → status=pending until payment
       ├─ persist payment_gateway_id on the subscription
       ├─ manual gateway → draft invoice → open → mark payment succeeded → activate
       └─ other gateway → assert gateway price mapping when required → createCheckout → webhook activates on success
```

Queued lines wait for the monthly invoice even if several small charges later sum to $1.37 or more.

## Consolidated billing sequence

Command: `php artisan billing:run-consolidated` (scheduled daily in `routes/console.php`).

Before charging, the command converts expired workspace trials: `source=trial` and `is_billable=false` rows become purchased/billable at the catalog price. Complimentary workspaces stay non-billable. Then:

```
For each tenant where next_billing_at <= now:
  1. Finalize paid cancellations whose `ends_at` has passed
  2. Collect every active billable recurring subscription, due yearly renewal, and queued pro-rata line
  3. Skip subscriptions that still have a legacy `provider_subscription_id` so they are not billed twice
  4. Create one draft invoice for the billing period, then open it
  5. Collect the invoice total: Manual settles immediately; Stripe uses payment-mode Checkout or a saved payment method; Kelviq leaves the invoice open because checkout is plan-identifier only
  6. Advance next_billing_at by one month (anchor day 1–28)
```

Failed collection marks the workspace `billing_status=past_due` and emails the owner. Free core modules stay entitled. Yearly `renews_at` advances only after the renewal invoice is paid. The daily billing command also finalizes paid cancellations whose `ends_at` has passed. Manual settlement still marks the invoice paid immediately so existing demo and offline workspaces keep working.

Legacy rows that still have `provider_subscription_id` stay off the consolidated invoice. `pricing:migrate-provider-subscriptions` (scheduled daily) cancels those provider subscriptions at period end, then clears the provider id while keeping the module active so the next consolidated invoice can bill it once. If the gateway later sends a subscription-cancelled webhook for a scheduled migration, the module stays active and moves onto the consolidated invoice instead of being removed.

## Webhooks

- `POST /webhooks/gateways/{code}` → driver `parseWebhook` → `BillingEngine::handleGatewayEvent`
- `POST /stripe/webhook` → Cashier handlers + same Billing Engine dispatch

Tenant resolution (provider-agnostic; no Stripe/Cashier columns in the engine):

1. `GatewayEvent.tenantId` (set by the driver when the customer map resolves)
2. `providerSubscriptionId` → `workspace_module_subscriptions`
3. `meta.payment_id` → `payments` (covers `payment_failed` when no customer → tenant map exists)

## Default gateway

`default_payment_gateway` system setting → `payment_gateways.is_default` → `manual` (see `config/core-platform.php`).
