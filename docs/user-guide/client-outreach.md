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

Each message uses the shared email header and footer. Open **Templates** to save reusable subjects and bodies. Open **Header & footer** on Client Outreach, to the right of **Templates**, and design that chrome once. The same header and footer are used on outreach mail and on system mail, including invoices. A campaign can include or omit the default header and the default footer. Outreach mail still shows the unsubscribe link when the footer is omitted. Campaign, template, header, and footer bodies use the drag-and-drop email builder. Use **Desktop** or **Mobile** to preview the canvas. The Email HTML field shows the compiled body. A blank body cannot be saved. The header canvas shows the current logo, and saving the header and footer keeps the logo and website placeholders. Older HTML drafts still open as a single HTML block. Designed table layouts keep their own colors. Plain text bodies still send in a dark readable color. Each message also includes a `List-Unsubscribe` header. Unsubscribing stops outreach and check-in mail. Account, billing, and security mail still send.

Placeholders in the header and footer: `{{logo_url}}`, `{{brand_name}}`, `{{company_name}}`, `{{website_url}}`, `{{website_label}}`, and `{{unsubscribe_block}}`. Keep `{{unsubscribe_block}}` in the footer. Saving the header and footer needs `system-settings.update`. Images in the builder must be uploaded to Central public storage, the same disk used for branding logos. Double-click an image, upload a JPG, PNG, WEBP, or GIF up to 2 MB, and the selected image updates on the canvas. Reopening a saved template or campaign keeps that hosted image. When the campaign is sent, EloSync embeds that stored image in the message, so the recipient does not have to download it from this server. Email log preview and resend keep that embedded image. An image URL that is not stored here stays a remote link. The builder warns when a design approaches Gmail's clip size.

## Import a design from a ZIP

Templates, campaign emails, the header, and the footer each have **Copy all placeholders** and **Upload ZIP** above the builder.

1. Choose **Copy all placeholders**. The copied text lists the placeholders for that email part and the rules below, so you can paste it into any AI tool.
2. Choose **Upload ZIP** and select the file. The header and footer are uploaded separately.
3. Check the preview and any warnings, then save. Uploading replaces the design in the form, but nothing is saved until you save.

The same ZIP rules apply everywhere:

```text
any-name.zip
├── any-name.html     exactly one HTML file, with any name
└── images/           optional JPG, PNG, WEBP, or GIF images
```

- The ZIP can be up to 10 MB with up to 100 files. The HTML can be up to 500 KB and each image up to 2 MB. Other file types, including SVG, are rejected.
- Use images as `<img src="images/file-name.png">`. An image that is missing from the ZIP stops the import.
- Put CSS in a `<style>` tag or in style attributes. It is converted to inline CSS. Media queries, CSS background images, web fonts, linked stylesheets, and scripts are removed.
- Build the layout with tables. EloSync places the design inside an outer table, but it does not rebuild flex, grid, or floated layouts as tables. It shows a warning instead.
- A footer must contain `{{unsubscribe_block}}`. An email body needs some text, not only images.

Images are saved on the same public storage as builder images. An unchanged image is reused. A changed image is saved as a new file even when its name is the same, so emails and campaigns that already use the old image keep it.

An imported design opens as a preview with its HTML, not in the drag-and-drop builder. Use **Replace ZIP** to upload a new version, or **Start over in builder** to return to an empty builder.

## Create and send

1. Open **Platform → Client Outreach**. Use **Templates** to create, edit, duplicate, or delete reusable emails. Use **Header & footer** when you want to change the shared email HTML.
2. Choose **New campaign** and enter a campaign name.
3. Choose **Start from template** when a saved template should fill the first email subject and body. Later template edits do not change campaigns that already copied it.
4. Choose **One-time campaign** or **Drip sequence**.
5. Write the subject and design the body. Use heading, text, image, button, divider, spacer, and one- or two-column blocks, then preview Desktop or Mobile. Click a merge tag above the body to insert it: `{{owner_name}}`, `{{owner_email}}`, `{{workspace_name}}`, `{{company_name}}`, `{{workspace_slug}}`.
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
