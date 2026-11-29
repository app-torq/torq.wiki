# Notifications and webhooks

torq notifies you through outbound webhooks, and from v1.17.0 also by [email](Email-Notifications). Administrators add endpoints under **Settings → Webhooks**. Each endpoint sends in the language and formats of the user who created it.

```mermaid
flowchart LR
    E["Reminder state change\nor Digest schedule"] --> Q["Delivery queue\n(retries: 30s, 2m, 10m)"]
    Q --> D["Discord"]
    Q --> N["ntfy"]
    Q --> G["Gotify"]
    Q --> H["Home Assistant"]
    Q --> J["Generic JSON\n(torq.notification/v1)"]
```

## Events

| Event | When | Severity |
|---|---|---|
| `reminder_due_soon` | A reminder enters its "due soon" window | `warning` |
| `reminder_overdue` | A reminder becomes overdue | `critical` |
| `digest_weekly` | Weekly summary of overdue and due-soon reminders | `info` |
| `digest_monthly` | Monthly summary | `info` |
| `test` | The **Send test** button | `info` |

Each endpoint chooses which events it receives. Digest days and hours are set under **Settings → Instance**. Reminders are re-checked with every odometer update and service entry.

## Presets

| Preset | URL to enter | Notes |
|---|---|---|
| **Discord** | Channel webhook URL | Rich embeds, coloured by severity |
| **ntfy** | Topic URL, e.g. `https://ntfy.example/torq` | Add `Authorization: Bearer …` for protected topics |
| **Gotify** | `https://gotify.example/message` | Add the app token as header `X-Gotify-Key` |
| **Home Assistant** | Webhook trigger URL `…/api/webhook/<id>` | Use `trigger.json.title`, `trigger.json.reminder.state` and so on in automations |
| **Generic JSON** | Any URL | The `torq.notification/v1` payload below |

If the instance has a [name](Shop-Name-and-Logo), Discord posts use it as the sender name, ntfy and Gotify titles start with it ("Garage Nord · Overdue: …"), and the JSON payload has an `instance` field. Without a name, nothing changes.

Custom headers can be added to every endpoint. Header values are write-only: torq never shows or returns them after saving.

> [!TIP]
> Use **Send test** after saving an endpoint. The delivery log on the endpoint shows the status code and response of every attempt.

## Delivery and retries

Failed deliveries are retried after 30 seconds, 2 minutes and 10 minutes. Every attempt appears in the endpoint's delivery log.

## Generic JSON payload

`Content-Type: application/json`, schema `torq.notification/v1`. Example for an overdue reminder:

```json
{
  "schema": "torq.notification/v1",
  "event": "reminder_overdue",
  "severity": "critical",
  "title": "Overdue: Engine Oil & Filter — Mercedes-Benz C 220 CDI",
  "message": "-350 km",
  "url": "https://torq.example/vehicles/1/reminders",
  "sent_at": "2026-10-30T08:00:00Z",
  "reminder": {
    "id": 7,
    "name": "Engine Oil & Filter",
    "state": "overdue",
    "trigger": "km",
    "next_due_km": 225000,
    "next_due_date": "2027-10-15",
    "remaining_km": -350,
    "remaining_days": 350
  },
  "vehicle": {
    "id": 1,
    "name": "Mercedes-Benz C 220 CDI",
    "license_plate": "B-TQ 646",
    "current_odometer_km": 225350,
    "odometer_unit": "km"
  }
}
```

| Field | Meaning |
|---|---|
| `schema` | Always `torq.notification/v1` |
| `event` | One of the events above |
| `severity` | `info`, `warning` or `critical` |
| `title`, `message` | Human-readable text in the endpoint owner's language; distances use the vehicle's odometer unit ("559 mi left") |
| `url` | Link into torq; only present when `TORQ_BASE_URL` is set |
| `sent_at` | RFC 3339 timestamp |
| `reminder.state` | `due_soon` or `overdue` |
| `reminder.trigger` | Which limit caused the state: `km`, `time` or `hours` |
| `reminder.remaining_km`, `remaining_days` | Negative when overdue. Distances in JSON are always km |
| `reminder.hour_meter`, `next_due_hours`, `remaining_hours` | For reminders by [operating hours](Hour-Meters): the meter's name and the hours; `null` otherwise |
| `instance.name` | The instance name; only present when one is set |
| `vehicle.odometer_unit` | `km` or `mi`: the unit to show the vehicle's distances in |
| `vehicle` | The vehicle; absent in digests (each digest item carries its own `vehicle`) |

<details>
<summary><strong>Digest JSON payload example</strong> (<code>digest_weekly</code> / <code>digest_monthly</code>)</summary>

Digests replace `reminder` and `vehicle` with a `digest` object:

```json
{
  "schema": "torq.notification/v1",
  "event": "digest_weekly",
  "severity": "info",
  "title": "Weekly maintenance digest",
  "message": "25",
  "digest": {
    "period": "weekly",
    "overdue": [ { "id": 7, "name": "Engine Oil & Filter", "state": "overdue", "vehicle": { "id": 1, "name": "…" } } ],
    "due_soon": []
  }
}
```

</details>

---
**Related:** [Email notifications](Email-Notifications) · [Reminders](Reminders) · [Hour meters](Hour-Meters)
