# Hour meters

Vehicles can track **operating hours** next to their odometer or instead of it: tractors, machinery and other equipment without an odometer, or equipment on a vehicle that has one, such as a motorhome's generator. Available since v1.7.0.

## Tracking by hours

When adding a vehicle, **Track by** chooses the odometer, hours only, or both. An existing vehicle gets an hour meter on its page. Give the meter a name, such as "Engine hours" or "Generator". One hour meter per vehicle for now.

Vehicles tracked by hours only never show a distance in torq.

## Updating hours

Hours work like the odometer: update them from the vehicle page, the dashboard or the quick actions, with a reading history. For a vehicle tracked by both, the dashboard and the quick actions offer both inputs (since v1.9.0). torq asks before saving a lower value or an unusually large jump. Hours have one decimal, like most hour meters (1,250.4 h), and are never converted.

## Service entries and repairs

Service entries and repair completions record the hours. For vehicles tracked by hours only they replace the odometer; otherwise they are optional.

## Reminders by hours

Reminders use hours, time and distance in any combination, whichever comes first: e.g. engine oil every 250 h or 12 months, with an early warning in hours (a tenth of the interval by default). Notifications mention the hours. See [Reminders](Reminders).

## History, exports and costs

The printed history, the timeline and the JSON and CSV exports include the hours. Vehicles tracked by hours only get a **cost per hour** in the cost report.

> [!NOTE]
> Older versions of the mobile app show vehicles tracked by hours only with 0 km but keep working.
