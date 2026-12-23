# Client Outreach

Central operators can email onboarded workspace owners from **Platform → Client Outreach**. This is a Central feature, not a tenant module. Staff accounts never receive these messages.

Mail uses the Central mail provider already configured under **Settings → Mail** (Postmark, Mailgun, or SMTP). Delivery, open, and click events come from the same email webhooks as Central email logs.

## Who receives mail

The audience picker lists workspaces that are **active**, **suspended**, or **cancelled**. You choose the statuses, search, and manually select owners.

- Only the workspace owner (`superadmin`) email is used.
- Workspaces with no owner email cannot be selected.
- Owners who unsubscribed from product updates cannot be selected.

Each message includes an unsubscribe link and a `List-Unsubscribe` header. Unsubscribing stops outreach and check-in mail. Account, billing, and security mail still send.

## Create and send

1. Open **Platform → Client Outreach** and choose **New campaign**.
2. Enter a campaign name.
3. Choose **One-time campaign** or **Drip sequence**.
4. Write the subject and body. Merge tags: `{{owner_name}}`, `{{owner_email}}`, `{{workspace_name}}`, `{{company_name}}`, `{{workspace_slug}}`.
5. Filter workspace status and select the owners to include.
6. **Save draft**, then on the campaign page **Send test**, **Schedule**, or **Send now**.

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
