# torq wiki

torq is a self-hosted maintenance logbook and DIY repair tracker for people who work on their own cars. It runs as one small Docker container with an embedded SQLite database.

## Start here

- **[Installation](Installation)**: run torq with Docker or Docker Compose and create the first account.
- **[Configuration](Configuration)**: every environment variable.
- **[Deployment](Deployment)**: run torq on a VPS with automatic deployments, HTTPS and your own domain.

## Using torq

- **[Units and formats](Units-and-Formats)**: metric, US or UK units, odometer unit per vehicle, date and time formats.
- **[Reminders](Reminders)**: by distance or time, due-soon windows, and work that was never done.
- **[Project priorities](Project-Priorities)**: your own priority list to sort and filter repair projects.
- **[Using torq on your phone](Phone-App)**: install it as an app from the browser.
- **[Notifications and webhooks](Notifications-and-Webhooks)**: Discord, ntfy, Gotify, Home Assistant and the generic JSON payload.
- **[Vehicle catalog](Vehicle-Catalog)**: HSN/TSN quick-fill, make → model → chassis code → engine, and online catalog updates.
- **[Spec sheet auto-fill](Spec-Sheet-Auto-Fill)**: look up fluids, capacities, lug torque and tyre pressure on the web, with sources.

## Operating torq

- **[Data and backups](Data-and-Backups)**: what is stored where, backups, upgrades and rollbacks.
- **[API and apps](API-and-Apps)**: the REST API, token sign-in and the Devices list.
- **[Development](Development)**: build, test and contribute.

> [!NOTE]
> The project rules (single dark theme, metric storage, webhook-only notifications, offline vehicle lookups) are deliberate. Feature requests are welcome; they are checked against these rules.
