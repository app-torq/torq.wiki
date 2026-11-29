# Privacy notes for operators

This page lists what torq stores and sends, as input for your own privacy policy if other people use your instance.

> [!IMPORTANT]
> **This is not legal advice.** What you have to write depends on your country, on who uses your torq and on how you run it (hosting, reverse proxy, backups, logs of other software). Link your policy under [Legal notice and privacy policy](Legal-Notice-and-Privacy).

## What torq stores

Everything lives in the data volume (SQLite database and uploads), see [Data and backups](Data-and-Backups).

| Data | Details |
|---|---|
| **Accounts** | Username, display name, password hash (argon2id), role, language, format and unit preferences, the email address, whether and when it was confirmed, and email choices if entered, when the account was created or disabled |
| **Second factors** | Authenticator secrets (encrypted with a key in the data volume), hashed recovery codes, passkey public keys and their names |
| **Sessions** | For every signed-in browser or app: a hashed token, when it started and was last used, when it expires (30 days without use), the IP address and the browser's user agent, and the device name an app sends. Users see these under **Settings → Devices** and can sign sessions out; they are deleted when they expire or the user signs out |
| **Vehicle data** | Vehicles (including VIN and license plate if entered), service entries, projects, parts, costs, reminders, notes, tags, and which account created them |
| **Uploads** | Photos and documents attached to vehicles, service entries and projects, the vehicle pictures and the instance logo |
| **Public vehicle links** | The link's token, what it includes, who turned it on and when it was last opened (no visitor data) |
| **Webhook deliveries** | The message, status and the receiver's answer, for the delivery log |
| **Sent emails** | Recipient address, subject and content, status and the mail server's answer, for the list of recent emails (the newest 500 are kept) |
| **Reset and confirmation links** | A hash of each open link, the address it was sent to and when it expires; deleted when used, replaced or expired. The emails in the list of recent emails don't contain the links |
| **Mail server settings** | Server, sign-in name and the password (encrypted with the key in the data volume) |

Sign-in attempts are counted per IP address and per account in memory to slow down guessing; nothing of that is written to disk. The server log lists each API request with method, path, status and duration, but no IP address, user or request content; public link tokens are masked. Your reverse proxy may log more.

## In the browser

- **One cookie:** `torq_session`, which keeps a user signed in. It's needed for the app to work, `HttpOnly`, `SameSite=Lax`, and expires after 30 days without use. No other cookies.
- **Local storage:** two settings that stay on the device (whether the install hint was dismissed, the sort order of the project board). The installable app keeps a copy of the app's own files for offline start, never any data.
- **No tracking, no analytics, no ads.** The browser loads nothing from other servers: fonts, icons and scripts come from your torq. The legal links and links users enter themselves (e.g. a part's supplier) are only opened when someone clicks them.

## What leaves the server

Only these, and only when an administrator sets them up:

- **[Webhooks](Notifications-and-Webhooks):** reminder and digest messages to the addresses an administrator enters (ntfy, Gotify, Discord, your own receiver). They contain vehicle names and maintenance items, and the instance name.
- **[Email](Email-Notifications):** reminder emails and summaries to the users who turned them on, through the mail server an administrator sets up. They contain the recipient's address, vehicle names, license plates (only for roles that may see them), maintenance items and the instance name. Your mail provider processes them like any other email.
- **[Catalog update](Vehicle-Catalog):** when an administrator starts it, the server downloads public vehicle data from the German KBA, GitHub and the Dutch RDW. Nothing about your users or vehicles is sent.
- **[Spec sheet auto-fill](Spec-Sheet-Auto-Fill):** only with `TAVILY_API_KEY` and `GEMINI_API_KEY`, and only when a user asks for it: the vehicle's make, model, chassis code, year and engine details are sent to Tavily (web search) and Google Gemini. No personal data.

torq doesn't check for updates, report usage or contact any other service. Pulling new container images is up to you.

## Users' rights

- **Access and export:** users see their sessions under **Settings → Devices**. Vehicle data can be exported per vehicle as JSON or CSV.
- **Deletion:** an administrator deletes an account under **Settings → Users**; its sessions and second factors go with it. Vehicles and entries belong to the garage, not to an account, so deleting a user keeps them and only removes the link to the account.
- **Backups:** deleted data stays in your backups until they're rotated.

---
**Related:** [Legal notice and privacy policy](Legal-Notice-and-Privacy) · [Data and backups](Data-and-Backups) · [Roles and permissions](Roles-and-Permissions)
