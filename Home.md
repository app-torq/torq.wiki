# torq wiki

torq is a self-hosted maintenance logbook and DIY repair tracker for people who work on their own cars and motorcycles. It runs as one small Docker container with an embedded SQLite database.

## Start here

- **[Installation](Installation)**: run torq with Docker or Docker Compose and create the first account.
- **[Configuration](Configuration)**: every environment variable.
- **[Deployment](Deployment)**: run torq on a VPS with automatic deployments, HTTPS and your own domain.

## Using torq

- **[Units and formats](Units-and-Formats)**: metric, US or UK units, odometer unit per vehicle, date and time formats.
- **[Motorcycles](Motorcycles)**: the vehicle type, the motorcycle catalog, spec sheet fields and service categories.
- **[Hour meters](Hour-Meters)**: operating hours for tractors, machinery or a generator, with reminders by hours.
- **[Reminders](Reminders)**: by distance, hours or time, due-soon windows, and work that was never done.
- **[Accessories](Accessories)**: what was fitted after purchase, with costs, warranty, invoices and photos.
- **[Project priorities](Project-Priorities)**: your own priority list to sort and filter repair projects.
- **[Project tags](Project-Tags)**: free-form tags to filter and search repair projects.
- **[QR codes](QR-Codes)**: a printable QR code per vehicle that opens it in torq.
- **[Public vehicle links](Public-Vehicle-Links)**: a read-only maintenance record per vehicle for a workshop or a buyer, without an account.
- **[Roles and permissions](Roles-and-Permissions)**: what each user may change, which vehicles they see and what they see on them; users can share their own vehicles.
- **[Two-factor sign-in and passkeys](Two-Factor-Sign-In)**: authenticator apps, recovery codes and passkeys, required per role or user.
- **[Shop name and logo](Shop-Name-and-Logo)**: your own name, logo and contact details in the app and on the printed history.
- **[Legal notice and privacy policy](Legal-Notice-and-Privacy)**: link your Impressum and privacy policy from every page.
- **[Using torq on your phone](Phone-App)**: install it as an app from the browser.
- **[Notifications and webhooks](Notifications-and-Webhooks)**: Discord, ntfy, Gotify, Home Assistant and the generic JSON payload.
- **[Email notifications](Email-Notifications)**: reminders and summaries by email through your own mail server, chosen by each user.
- **[Password reset](Password-Reset)**: users with a confirmed email address choose a new password with a link, without an administrator.
- **[Vehicle catalog](Vehicle-Catalog)**: HSN/TSN quick-fill, make → model → chassis code → engine (or version for motorcycles), online catalog updates, and the data sources and their licenses.
- **[Spec sheet auto-fill](Spec-Sheet-Auto-Fill)**: look up fluids, capacities, lug torque and tyre pressure on the web, with sources.

## Operating torq

- **[Data and backups](Data-and-Backups)**: what is stored where, backups, upgrades and rollbacks.
- **[Privacy notes for operators](Privacy-Notes-for-Operators)**: what torq stores and sends, as input for your privacy policy.
- **[API and apps](API-and-Apps)**: the REST API, token sign-in and the Devices list.
- **[Development](Development)**: build, test and contribute.

> [!NOTE]
> The project rules (single dark theme, metric storage, webhook-only notifications, offline vehicle lookups) are deliberate. Feature requests are welcome; they are checked against these rules.
