# Shop name and logo

> **Available since:** v1.8.0 · **Settings:** **Settings → Instance → Name and logo**

An administrator can give the instance a name, a logo and contact details, for example a workshop's or a garage's.

## Setting them

Under **Settings → Instance → Name and logo**:

- **Logo:** PNG, JPEG or SVG, up to 512 KB. Upload, replace or remove it there.
- **Name:** shown next to the logo. Leave it empty if your logo already contains the name.
- **Contact details:** address, phone, email and website.

> [!NOTE]
> All of them are optional. In a [public demo](Configuration) (`TORQ_DEMO_MODE=true`), they can't be changed.

## Where they appear

| Where | What |
|---|---|
| **Header and sign-in page** | The logo replaces the torq mark and the name the "torq" lettering. A logo without a name shows on its own; without either, nothing changes |
| **Browser tab** | `Name · torq` |
| **Printed vehicle history** | Name, logo and contact details at the top |
| **JSON and CSV exports** | The name (`instance.name` in JSON, a leading `instance` row in CSV) |
| **Webhooks** | Discord posts use the name as the sender, ntfy and Gotify titles start with it, and the generic JSON payload has `instance.name`. See [Notifications and webhooks](Notifications-and-Webhooks) |

## Good to know

- Anyone who can reach your server sees the **name and logo** on the sign-in page. The **contact details** are only shown to signed-in users.
- SVG logos are only ever shown as images, and the server serves them in a sandbox, so they can't run scripts.
- The installed app icon stays the torq icon; it's part of the app, not of the settings.
- The logo is stored in the database, so it's part of every backup of the data volume.

---
**Related:** [Legal notice and privacy policy](Legal-Notice-and-Privacy) · [Public vehicle links](Public-Vehicle-Links) · [QR codes](QR-Codes)
