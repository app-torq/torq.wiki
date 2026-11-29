<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/app-torq/torq/main/docs/assets/torq-logo-w-title-dark.svg">
  <img alt="torq" src="https://raw.githubusercontent.com/app-torq/torq/main/docs/assets/torq-logo-w-title-light.svg" width="260">
</picture>

**Self-hosted maintenance logbook and DIY repair tracker for cars and motorcycles.**

One small Docker container · Embedded SQLite database · Your data stays on your server

[![Release](https://img.shields.io/github/v/release/app-torq/torq?sort=semver&display_name=tag)](https://github.com/app-torq/torq/releases)
[![Container](https://img.shields.io/badge/container-ghcr.io-2496ED?logo=docker&logoColor=white)](https://github.com/app-torq/torq/pkgs/container/torq)
[![License: MIT](https://img.shields.io/github/license/app-torq/torq)](https://github.com/app-torq/torq/blob/main/LICENSE)
[![Languages](https://img.shields.io/badge/i18n-English%20%7C%20Deutsch-informational)](#)
[![Demo](https://img.shields.io/badge/Live%20Demo-demo.torq--app.tech-2ea44f)](https://demo.torq-app.tech)

[Installation](Installation) · [Configuration](Configuration) · [Live Demo](https://demo.torq-app.tech) · [Repository](https://github.com/app-torq/torq) · [API & Apps](API-and-Apps)

</div>

<p align="center">
  <img src="https://raw.githubusercontent.com/app-torq/torq/main/docs/assets/screenshot-vehicle.png" alt="Vehicle overview with details and odometer history" width="49%">
  <img src="https://raw.githubusercontent.com/app-torq/torq/main/docs/assets/screenshot-repairs.png" alt="Self-repair projects on a board from planned to completed" width="49%">
</p>

> [!TIP]
> **Try it in 30 seconds:**
> ```bash
> docker run -d --name torq --restart unless-stopped -p 8080:8080 -v torq-data:/data -e TZ=Europe/Berlin ghcr.io/app-torq/torq:latest
> ```
> Open `http://localhost:8080` and create the administrator account right away. See [Installation](Installation) for Docker Compose and reverse-proxy setup.

---

## 🚀 Start here

| Page | What you'll find |
|---|---|
| **[Installation](Installation)** | Run torq with Docker or Docker Compose and create the first account |
| **[Configuration](Configuration)** | Every environment variable, defaults, and where to put settings |
| **[Deployment](Deployment)** | Run torq on a VPS with automatic deployments, HTTPS, and your own domain |

## 🚗 Garage & maintenance

| Page | What you'll find |
|---|---|
| **[Units and formats](Units-and-Formats)** | Metric, US or UK units, odometer unit per vehicle, date and time formats |
| **[Vehicle catalog](Vehicle-Catalog)** | HSN/TSN quick-fill, make → model → chassis code → engine (or version for motorcycles), online catalog updates, and data sources & licenses |
| **[Motorcycles](Motorcycles)** | The vehicle type, motorcycle catalog, spec sheet fields, and service categories |
| **[Spec sheet auto-fill](Spec-Sheet-Auto-Fill)** | Look up fluids, capacities, lug torque, and tyre pressure on the web, with sources |
| **[Hour meters](Hour-Meters)** | Operating hours for tractors, machinery, or a generator, with reminders by hours |
| **[Reminders](Reminders)** | By distance, hours, or time, due-soon windows, and work that was never done |
| **[Accessories](Accessories)** | What was fitted after purchase, with costs, warranty, invoices, and photos |

## 🔧 Repair projects & sharing

| Page | What you'll find |
|---|---|
| **[Project priorities](Project-Priorities)** | Your own priority list to sort and filter repair projects |
| **[Project tags](Project-Tags)** | Free-form tags to filter and search repair projects |
| **[QR codes](QR-Codes)** | A printable QR code per vehicle that opens it in torq |
| **[Public vehicle links](Public-Vehicle-Links)** | A read-only maintenance record per vehicle for a workshop or a buyer, without an account |

## 👥 Team, security & branding

| Page | What you'll find |
|---|---|
| **[Roles and permissions](Roles-and-Permissions)** | What each user may change, which vehicles they see, what they see on them, and sharing own vehicles |
| **[Two-factor sign-in and passkeys](Two-Factor-Sign-In)** | Authenticator apps, recovery codes, and passkeys, required per role or user |
| **[Password reset](Password-Reset)** | Users with a confirmed email address choose a new password with a link, without an administrator |
| **[Shop name and logo](Shop-Name-and-Logo)** | Your own name, logo, and contact details in the app and on the printed history |
| **[Legal notice and privacy policy](Legal-Notice-and-Privacy)** | Link your Impressum and privacy policy from every page |

## 🔔 Notifications & operations

| Page | What you'll find |
|---|---|
| **[Notifications and webhooks](Notifications-and-Webhooks)** | Discord, ntfy, Gotify, Home Assistant, and the generic JSON payload |
| **[Email notifications](Email-Notifications)** | Reminders and summaries by email through your own mail server, chosen by each user |
| **[Using torq on your phone](Phone-App)** | Install it as an app from the browser (PWA) |
| **[Data and backups](Data-and-Backups)** | What is stored where, backups, upgrades, and rollbacks |
| **[Privacy notes for operators](Privacy-Notes-for-Operators)** | What torq stores and sends, as input for your privacy policy |
| **[API and apps](API-and-Apps)** | The REST API, token sign-in, compatibility, and the Devices list |
| **[Development](Development)** | Build, test, and contribute |

---

> [!NOTE]
> The project rules (single dark theme, metric storage, webhook-only/SMTP notifications, offline vehicle lookups) are deliberate. Feature requests are welcome; they are checked against these rules.
