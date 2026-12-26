# Tenant Application — User Guide

The Tenant Application is your workspace home. It uses the same layout as the Central admin console so navigation, headers, and page structure feel familiar.

## Tenant navigation

The left sidebar is grouped by **module category** (CRM, Communication, Sales, Billing, Purchasing, Inventory, Operations, Finance, HR). Each section is a collapsible accordion — the group for the page you are on stays open (even if you had collapsed it) and that module is highlighted. When the list is longer than the sidebar, it scrolls so the current module stays in view. Use **Search pages** (`⌘K` / `Ctrl+K`) to jump without opening a section. Switching pages (for example Leads → Tasks) always shows the top of the new page — filters and pagination on the same list keep your scroll.

| Item | Purpose |
|------|---------|
| **Dashboard** | Workspace overview with module widgets |
| **Leads** | CRM pipeline (Kanban/table, notes, follow-ups). Included in every workspace |
| **Tasks** | Work items (board/list, status, priority, comments). Included in every workspace |
| **ToDos** | Personal checklists (board and list). Included in every workspace |
| **Installed modules** | Every module you install from the Marketplace appears in its sidebar group (CRM, Communication, Sales, Billing, Purchasing, Inventory, Operations, Finance, HR) |
| **Settings** | Workspace preferences (account menu, not the sidebar) |
| **Profile** | Your name, email, password and optional profile photo |

Header actions match Central:

- Collapse / expand the sidebar (`⌘B` / `Ctrl+B`)
- Breadcrumbs
- Search pages (`⌘K` / `Ctrl+K`) — jumps between sidebar pages
- Theme toggle
- **Notifications** — unread inbox in the topbar bell (realtime + polling fallback). Opening an item marks it read and removes it from the bell so newer unread items can appear. Use **View all notifications** (or `/#/notifications`) for history with unread/read and date filters
- Settings shortcut
- Account menu (Profile, Settings, Log out)

### Keyboard shortcuts (modules)

On a module list page (for example Leads or Tasks):

| Shortcut | Action |
|----------|--------|
| `N` | Open **New** (same as the New button; requires create permission). Not `Ctrl+N` — browsers reserve that for a new window. |
| `⌘F` / `Ctrl+F` | Focus that module’s search box (filters the current list, not the whole workspace) |
| `⌘B` / `Ctrl+B` | Toggle the sidebar |
| `⌘K` / `Ctrl+K` | Search and jump to another page |

Shortcuts do not fire while you are typing in a form field.

The sidebar shows the included modules (Leads, Tasks and ToDos) plus any module you've installed from the Marketplace. A newly installed module appears in its group straight away.

## Marketplace (add / remove modules)

Open **Settings → Marketplace → Open Marketplace**, or go to `/#/marketplace` when Marketplace is enabled.

| Action | Who | Notes |
|--------|-----|-------|
| **Install** / **Subscribe** | `marketplace.purchase` | Free modules activate immediately. Paid recurring modules activate immediately and are billed on the workspace invoice in USD. One-time packs still use checkout. |
| **Remove** / **Cancel subscription** | `marketplace.purchase` | Opt-in modules only — not core Leads/Tasks/ToDos. Free or unpaid modules cancel immediately. Paid modules stay available until the paid period ends. Remove **dependents** first when prompted (modules that need this one) |
| **Browse** | `marketplace.view` | Catalog search, filter chips (**Installed** / **Available** / **Paid** / **Free**), and module details. Badges: **Installed**, **Available** (free), **Billable** (paid), or **Pending** |

When a module requires another module that is not installed yet, the detail drawer lists the dependency with its fee (**Free** or subscription price) and an **Install** / **Subscribe** action. Enable required modules first; the parent module’s Install/Subscribe unlocks afterward.

### Catalog tiers

| Tier | Modules |
|------|---------|
| **Included free** | Leads, Tasks, ToDos. On every workspace |
| **Free to install** | Most Marketplace modules, including Contacts, Companies, Calendar, Meetings, Activities, Communication Templates, Opportunities, Quotations, Contracts, Invoices, Payments, Projects, Help Desk, Documents, Knowledge Base, Storage (100 MB), Ask EloSync, the Finance modules and the HR modules |
| **Paid add-ons** | Branded, Automation, WhatsApp Cloud, and other billable catalog modules |
| **Paid usage packs** | Storage capacity packs, one-time AI credit packs, and the $10 BYOK unlock |

Marketplace shows paid prices in **USD**. One-time credit packs and the BYOK unlock show a one-time price. **Workspace billing** lists the monthly invoice, queued pro-rata charges under $1.37, and invoice history for the current workspace only. Commercial flags live on the Central `modules` catalog.

Current prices for paid add-ons are on [elosync.com/pricing](https://elosync.com/pricing/) and in your workspace Marketplace. Full flags: [Entitlements](/developer-guide/entitlements).

## Dashboard overview

`GET /dashboard` returns workspace info plus a **widget registry**. You may see:

- **Pipeline / sources / revenue** — when Leads is installed and you can view leads. The **Pipeline Board** widget tints each stage column and its cards from that stage’s color (falls back to a default palette when a color is missing).
- **High Priority** — open leads with priority **High** only (**not** Urgent; intentional). Mark/clear from the lead drawer; clear restores the prior priority when known.
- **Today’s / overdue follow-ups** and deals closing soon — Leads-scoped
- **Upcoming / overdue tasks** — when Tasks is installed and you can view tasks
- **Upcoming events** — when Calendar is installed and you can view calendar
- **Activity feed**, **notifications** preview, and **quick actions**

Widget data respects module licensing, your permissions, and assignee scope (without assign permission you only see your own leads/tasks; Calendar uses `calendar.view_all` for org vs mine).

### Customize your dashboard

Use **Customize** on the Dashboard to:

1. Apply a **template** (Balanced, Sales rep, Sales manager, Service desk, Project ops, Finance ops, CRM lite). Only widgets you are entitled to appear.
2. **Show or hide** widgets and **drag to reorder** them.
3. **Save layout** — preferences are stored per user on the server (sync across devices).

Templates and personal layouts never grant access. If a module is removed or a permission is revoked, related widgets disappear even if they were pinned. Newly entitled widgets stay hidden until you add them (Customize shows a **new** badge when any are waiting).

## Switching apps

| App | Typical entry |
|-----|----------------|
| Tenant (workspace) | `/login` → `/dashboard` |
| Central (platform admin) | `/central/login` → `/central/dashboard` (customizable path prefix per install) |

Sessions are isolated. Logging into one app does not automatically sign you into the other.
