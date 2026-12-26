# Troubleshooting

**I cannot create a workspace.**
Open [Start free](https://app.elosync.com/#/register). If the page says registration is closed, an operator has turned public sign-up off.

**My old Founding Beta invite link expired or never arrived.**
On [elosync.com/beta](https://elosync.com/beta/), use **Already accepted?**, enter the email you applied with, and choose **Resend invite**. The new link replaces the old one. Invite links expire after 14 days by default.

**Registration fails with my invite.**
Register with the same email address you applied with.

**A teammate never got the verification email.**
An Owner or Admin opens **Administration → Users**, then the row menu, and chooses **Resend verification** or **Mark as verified**.

**Sign-in says "Too many failed login attempts."**
The account is temporarily locked after repeated wrong passwords. Wait for the countdown, or ask an admin with **Clear login lockout** to open **Users**, find the **Locked** row, and clear the lockout (Central **Users** for platform admins; workspace **Administration → Users** for tenant accounts). A Central operator with `tenants.update` can also open the tenant detail page, choose **Clear login lockout**, and enter the locked user’s email (workspace contact email is often different from the Owner email).

**A module won't install.**
It probably needs another module first. See [Module dependencies](/user-guide/module-dependencies).

**I can't see a module or a menu item.**
Your workspace must have the module installed, and your role must include its permission. Ask your Owner or Admin.

**"Delete permanently" is missing.**
It needs a separate force-delete permission, which most default roles don't have.

**I can't upload a file.**
Uploads need the Storage module and remaining storage space.
