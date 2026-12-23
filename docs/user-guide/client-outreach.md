# Client Outreach

Central operators can email onboarded workspace owners from **Platform → Client Outreach**. This is a Central feature, not a tenant module. Staff accounts never receive these messages.

Mail uses the Central mail provider already configured under **Settings → Mail** (Postmark, Mailgun, or SMTP). Delivery, open, and click events come from the same email webhooks as Central email logs.

## Who receives mail

The audience picker lists workspaces that are **active**, **suspended**, or **cancelled**. You choose the statuses, search, and manually select owners.

You can also filter by module and country:

- Select one or more modules, then choose **Using any of the selected modules** or **Not using any of the selected modules**.
- **Using any** includes a workspace when at least one selected module is on an active or trial entitlement that has not ended.
- **Not using any** includes a workspace that has none of the selected modules entitled.
- Select one or more countries, and optionally include workspaces with no country set.

The picker shows how many owners match the current filters. **Select all matching** selects every selectable owner in that filtered list.

- Only the workspace owner (`superadmin`) email is used.
- Workspaces with no owner email cannot be selected.
- Owners who unsubscribed from product updates cannot be selected.

Each message uses the shared email header and footer. Open **Templates** to save reusable subjects and bodies. Open **Header & footer** on Client Outreach, to the right of **Templates**, and update that HTML once. The same header and footer are used on outreach mail and on system mail, including invoices. A campaign can include or omit the default header and the default footer. Outreach mail still shows the unsubscribe link when the footer is omitted. Body text is sent in a dark readable color so inbox clients such as Outlook and Gmail do not show the campaign copy in grey. Each message also includes a `List-Unsubscribe` header. Unsubscribing stops outreach and check-in mail. Account, billing, and security mail still send.

Placeholders in the header and footer HTML: `{{logo_url}}`, `{{brand_name}}`, `{{company_name}}`, `{{website_url}}`, `{{website_label}}`, and `{{unsubscribe_block}}`. Saving the header and footer needs `system-settings.update`.

## Create and send

1. Open **Platform → Client Outreach**. Use **Templates** to create, edit, duplicate, or delete reusable emails. Use **Header & footer** when you want to change the shared email HTML.
2. Choose **New campaign** and enter a campaign name.
3. Choose **Start from template** when a saved template should fill the first email subject and body. Later template edits do not change campaigns that already copied it.
4. Choose **One-time campaign** or **Drip sequence**.
5. Write the subject and body. Click a merge tag above the body to insert it at the cursor: `{{owner_name}}`, `{{owner_email}}`, `{{workspace_name}}`, `{{company_name}}`, `{{workspace_slug}}`.
6. Tick **Include default header** and **Include default footer** when this campaign should use the shared template.
7. Filter workspace status, modules, and country, then select the owners to include.
8. **Save draft**, then on the campaign page **Send test**, **Schedule**, or **Send now**.

A drip sequence needs at least two emails. Each later email waits the configured number of days after the previous send. You can pause, resume, or cancel an active drip.

You decide the cadence. EloSync does not auto-send weekly or monthly mail unless you schedule or send it.

Use one-time campaigns for check-ins, Eid or New Year greetings, module announcements, and offers. After a campaign is sent, create a follow-up draft for everyone mailed, owners who did not open, owners who opened, owners who clicked, or failed deliveries.

## Tracking

The campaign page shows owners, delivered, opened, and clicked counts. Before a send, Owners is the number of selected workspaces. The recipient table lists each owner email, delivery status, opens, clicks, and sent time. While a send is in progress, the page refreshes until the campaign leaves the sending state.

Opens and clicks depend on Central mail webhook events being enabled.

## Permissions

| Permission | Use |
|------------|-----|
| `client-campaigns.list` | See the campaign list |
| `client-campaigns.read` | Open a campaign and its recipients |
| `client-campaigns.create` | Create drafts and follow-ups |
| `client-campaigns.update` | Edit drafts |
| `client-campaigns.delete` | Delete drafts |
| `client-campaigns.send` | Send, schedule, test, pause, resume, and cancel |

See [Admin UI](/user-guide/admin-ui) and [Central API](/api/central-v1).
