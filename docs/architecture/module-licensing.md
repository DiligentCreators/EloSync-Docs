# Module Licensing

Every module is designed to support **independent licensing**.

This page documents the **architectural convention** for how modules should be designed over the long term. It is not a claim that every planned module is already sold, priced, or enforced separately in production. For the current entitlements model and middleware behavior, see [Entitlements](/developer-guide/entitlements).

> **Important**
>
> This is documentation of the licensing *convention*. It does **not** change billing code, marketplace implementation, pricing, or catalog rows.

## Licensing postures

A module may be:

| Posture | Meaning |
|---------|---------|
| **Included by default** | Installed automatically for workspaces (typically `is_default_included`) |
| **Free** | Available without charge, but not necessarily auto-included for every workspace |
| **Billable** | Offered as a paid marketplace module |

These postures can change over product releases without redesigning the module’s internal architecture.

### Current free opt-in categories (examples)

| Category | Example modules | Notes |
|----------|-----------------|-------|
| CRM | Contacts, Companies, Calendar, Meetings, Activities, Communication Templates | Standard Marketplace (`$2` / `$20`) |
| CRM | WhatsApp Cloud (`whatsapp-cloud`) | Heavy Marketplace (`$4` / `$40`, catalog **1.0.0**; Cloud API inbox MVP) |
| Sales | Opportunities, Reseller Payouts | Standard Marketplace; Resellers is Mid (`$3` / `$30`). Sales Pipeline is **not** a separate SKU |
| Collaboration | Team Chat | Mid Marketplace (`$3` / `$30`, catalog **1.3.2**) |
| Communication | Live Chat | Heavy Marketplace (`$4` / `$40`, catalog **1.0.1**; website widget + agent inbox) |
| Operations | Help Desk | Mid Marketplace (`$3` / `$30`; internal ticketing) |
| Operations | Customer Portal | Standard Marketplace (`$2` / `$20`; invite-only Contact hub; **hard dep** Contacts) |
| Billing | Payment Gateways | Standard Marketplace (`payment-gateways` **1.0.0**; workspace Stripe/Creem/Kelviq; **hard dep** Payments; optional Customer Portal) |
| Operations | Knowledge Base, Assets | Standard Marketplace; Projects and Documents are Mid |
| Storage | Storage (+ packs) | Included `storage` unlocks 100 MB for new workspaces (existing workspaces keep 1 GB until cutover); billable packs `storage-10` … `storage-1000` set total allowance (mutually exclusive). 500 GB and 1 TB have a 3-month minimum term |

Default-included today: **Leads**, **Tasks**, **ToDos**, and **Storage**. Ask EloSync is `$0`. See [Entitlements](/developer-guide/entitlements).

## Long-term rules

Documented product and engineering expectations:

1. **Some modules may always remain free** — for example core CRM capabilities the platform chooses to keep included or non-billable.
2. **Some modules may become billable in future releases** — schema and catalog fields already anticipate `is_billable`, pricing, and subscription `source` without requiring a redesign.
3. **Future modules must be designed to support independent licensing** — do not hard-code assumptions that Module A is always free, always included, or always bundled with Module B.
4. **This is an architectural convention** — teams should design modules as independently licensable even when the first release ships them as default-included or free.

## Design implications for engineers

When building a module:

- Gate routes and UI with `module:{slug}` **and** Spatie permissions — never fold licensing into role permissions.
- Keep the module installable on its own (aside from declared [dependencies](./module-dependencies)).
- Avoid embedding “always available” assumptions for sibling modules.
- Prefer catalog + subscription + middleware patterns already used by Leads and Tasks.
- Treat Marketplace activation and workspace subscriptions as the licensing surface; do not invent a parallel plan/feature/limit system (forbidden under [platform freeze](/getting-started/platform-freeze)).

## Relationship to dependencies

Module dependencies and module licensing are related but distinct:

| Concern | Question |
|---------|----------|
| Dependency | Does this module need another module’s capability to work? |
| Licensing | Is this module included, free, or billable for a workspace? |

A required dependency may itself be free or billable. Optional integrations must degrade gracefully when the optional module is not licensed/installed.

## Related

- [Module Architecture](./module-architecture)
- [Module Dependencies](./module-dependencies)
- [Entitlements](/developer-guide/entitlements)
- [Billing Engine](/developer-guide/billing-engine)
- [Platform Freeze](/getting-started/platform-freeze)
