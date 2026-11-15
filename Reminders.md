# Reminders

Reminders tell you when routine work is due, by distance, by time, or whichever comes first. They are re-checked with every odometer update and service entry, and every 15 minutes for time-based limits.

## Two kinds

- **Service category** (oil, brake fluid, filters, …): resets automatically when you log a service entry with that category.
- **Standalone check** (e.g. "Inspect CV boots"): resets with **Mark done**, which also records the odometer.

Choosing a category fills in its default interval. For vehicles in miles, defaults are rounded to the nearest 500 mi.

## States

| State | When |
|---|---|
| Upcoming | Not yet within the "due soon" window |
| Due soon | Within the warning distance or days (defaults: 1,000 km and 30 days) |
| Overdue | The distance or date is reached |

Webhooks fire when a reminder becomes due soon or overdue, once per state change. Paused reminders and reminders of archived vehicles never notify.

## Last done, or never done

A reminder counts from when the work was **last done**:

- If you know it, enter the date and odometer. Left empty, torq counts from today and the current odometer.
- If the work was **never done or you don't know when**, tick **Never done / unknown**. The reminder is then due right away (shown as "Due now") until you log the service or mark it done. You can tick or clear it later when editing.

Once a matching service entry exists, it always takes precedence over these fields.
