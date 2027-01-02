# Client Outreach ZIP import: Production Readiness Audit

| Field | Value |
|-------|--------|
| **Date** | 2027-01-02 |
| **Status** | **Ready**, once the two server settings under [Upgrade](#upgrade) are confirmed |
| **Scope** | Central Client Outreach: ZIP upload and **Copy all placeholders** for templates, campaigns, the header, and the footer |
| **Catalog** | No bump, no migration |
| **Companion** | [Client Outreach user guide](/user-guide/client-outreach) · [Central API](/api/central-v1) · [Playwright guide](/developer-guide/playwright) · [CHANGELOG](/changelog/) |

---

## Tests

| Gate | Result |
|------|--------|
| Backend Pest: Client Outreach, email chrome, Pulse, passkeys, billing email, and invoice PDF | **Pass** (129 tests, after F3). The full suite was started but stopped before it finished, and Backend CI runs only when started manually |
| Backend Pint, PHPStan on the importer, controller, and `EmailChrome` | **Pass** |
| Backend `composer audit` | **Pass**, no advisories after F3 |
| Frontend lint, typecheck, production build | **Pass** |
| Frontend unit tests | **Pass** (672 tests) |
| Headed Playwright in Chrome, one Central login | **Pass**, ZIP import spec rerun after F2; the rest of the Client Outreach folder passed after F1 |

The headed run covered every invalid ZIP message, template import, save, and reopen, a campaign from an import with a test send, the mobile preview, **Start over in builder**, and saving the header and footer before restoring the originals. The local mailer was `log`, so delivery to a real inbox was not tested.

---

## Security

| Control | Status |
|---------|--------|
| Body import needs `client-campaigns.create` or `.update`; header and footer need `system-settings.update` | Pass |
| ZIP is read in memory and never extracted to disk | Pass |
| Limits on ZIP size, file count, HTML size, image size, and total uncompressed size | Pass |
| Only JPG, PNG, WEBP, and GIF images are accepted; SVG is rejected | Pass |
| HTML goes through the existing campaign sanitizer; scripts are removed | Pass |
| Images are stored by content hash, so an import cannot replace an image used by an earlier email | Pass |
| Endpoint is throttled at 20 per minute | Pass |

---

## Findings

| ID | Severity | File | Finding | Disposition |
|----|----------|------|---------|-------------|
| **F1** | High | `routes/central/v1.php` | ZIP uploads used the same throttle counter as **Send test**, so a few uploads made test sends return 429 | **Fixed**: separate counter and regression test |
| **F2** | Medium | `EmailZipImportController.php` | A rejected body or footer had already stored its images | **Fixed**: content is checked before any image is stored |
| **F3** | Critical | `composer.lock` | Nine advisories in six packages that were already installed, including remote code execution in Livewire (used by Pulse) | **Fixed**: updated only those six packages within their current constraints |
| **I1** | Low | `package-lock.json` | `npm audit` lists low-severity `@grpc/grpc-js` advisories about its server | **Accepted**: below the CI threshold, and npm offers only a breaking upgrade |
| **I2** | Low | `EmailZipImporter.php` | Images from an import that is never saved stay in storage | **Accepted**: there is no automatic cleanup |

---

## Upgrade

1. Confirm that PHP `upload_max_filesize` is at least 10 MB, and that PHP `post_max_size` and the web server body limit are slightly above 10 MB.
2. Confirm `FILESYSTEM_BRANDING_DISK=public`, so images are stored on the application server.
3. Deploy Backend first with `composer install`, then deploy Frontend. No migration is needed.
4. Smoke test: import a template ZIP, send a test to a real inbox, and check the images on desktop and mobile.
