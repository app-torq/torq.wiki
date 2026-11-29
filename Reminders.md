# Reminders

Reminders tell you when routine work is due, by distance, by time, by operating hours, or whichever comes first. They are re-checked with every odometer or hours update and service entry, and every 15 minutes for time-based limits.

## Two kinds

| Kind | Examples | How it resets |
|---|---|---|
| **Service category** | Oil, brake fluid, filters, … | Resets automatically when you log a service entry with that category |
| **Standalone check** | "Inspect CV boots", … | Resets with **Mark done**, which also records the odometer |

Choosing a category fills in its default interval. For vehicles in miles, defaults are rounded to the nearest 500 mi. The category list offers the categories that fit the vehicle: motorcycles get their own (chain, valve clearance, fork oil, …) and don't see car-only ones such as the cabin filter; see [Motorcycles](Motorcycles).

## Hours

For a vehicle with an [hour meter](Hour-Meters), a reminder can also have an hours interval, e.g. engine oil every 250 h or 12 months. The early warning in hours defaults to a tenth of the interval. Hours, distance and time combine freely; whichever is reached first counts.

## States

| State | When |
|---|---|
| **Upcoming** | Not yet within the "due soon" window |
| **Due soon** | Within the warning distance, hours or days (defaults: `1,000 km`, a tenth of the hours interval, `30 days`) |
| **Overdue** | The distance, hours or date is reached |

Webhooks and emails fire when a reminder becomes due soon or overdue, once per state change. Paused reminders and reminders of archived vehicles never notify.

## Last done, or never done

A reminder counts from when the work was **last done**:

- If you know it, enter the date and odometer. Left empty, torq counts from today and the current odometer.
- If the work was **never done or you don't know when**, tick **Never done / unknown**. The reminder is then due right away (shown as "Due now") until you log the service or mark it done. You can tick or clear it later when editing.

> [!NOTE]
> Once a matching service entry exists, it always takes precedence over these fields.

---
**Related:** [Hour meters](Hour-Meters) · [Notifications and webhooks](Notifications-and-Webhooks) · [Email notifications](Email-Notifications)
