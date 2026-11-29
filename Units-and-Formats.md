# Units and formats

torq shows and accepts metric, US or UK units. Values are always **stored in metric** (km, mL, Nm, bar, cm³, W), so switching units only changes how they look. Nothing in your data is converted.

## Odometer unit per vehicle

Each vehicle has an **odometer unit**, km or mi, set in the vehicle form. It's a property of the car, not of the person looking at it: a JDM import with a km odometer and a US car with miles can share one garage.

Everything that belongs to the vehicle uses its unit: the odometer and quick update, service and repair entries, reminder intervals and "due soon" distances, remaining distance, cost per distance in reports, the timeline and the printable history.

A new vehicle starts with the distance unit of the user who creates it. Changing the unit later only changes the display; the stored km stay the same.

## Displacement and power per vehicle

> **Available since:** v1.5.0

A vehicle can also show its displacement and power in its own units, whatever each user's preference says: pick **cm³, L or ci** and **kW, PS or hp** in the vehicle form, or leave **My preference**. The overview, the spec sheet and the printable history use the vehicle's units. Changing the unit in the form converts the number you typed, so `321 hp` becomes `325 PS` rather than `321 PS`.

## Hours and motorcycle values

- **Operating hours** are never converted; see [Hour meters](Hour-Meters).
- A motorcycle's **fork oil** follows your fluid unit; **valve clearance** is shown in mm for everyone. See [Motorcycles](Motorcycles).

## Your units

Under **Settings → Preferences**, each user chooses:

| Quantity | Choices |
|---|---|
| **Distance** (new vehicles, category defaults) | `km`, `mi` |
| **Fluids** | `L` / `mL`, or `US qt` / `gal` / `fl oz` |
| **Torque** | `Nm`, `lb-ft` |
| **Tire pressure** | `bar`, `psi`, `kPa` |
| **Displacement** | `cm³`, `L`, `ci` |
| **Power** | `kW`, `PS`, `hp` (the other unit is shown in brackets) |

The **Metric**, **US** and **UK** buttons set all of them at once (UK: `mi`, `L`, `Nm`, `psi`, `cm³`, `hp`). The same page has the date format (`YYYY-MM-DD`, `DD.MM.YYYY`, `MM/DD/YYYY`), a 24- or 12-hour clock, the number format and the currency.

Service entries remember the unit an amount was typed in, so "5 qt" shows as `5 qt` to everyone.

## Defaults for new users

Administrators set the formats and units new accounts start with under **Settings → Instance → Defaults for new users**. Existing users keep theirs. During first-time setup, torq asks for the units; the choice becomes both the administrator's preference and the default.

## Where values stay metric

- The **API** always sends metric values (`*_km`, `*_ml`, `power_w`, …), plus `odometer_unit` and the user's preferences so clients can convert. See [API and apps](API-and-Apps).
- **Exports**: CSV is always metric. JSON is metric and includes the vehicle's `odometer_unit`.
- **Webhooks**: the text uses the vehicle's unit ("559 mi left"); the JSON fields stay in km. See [Notifications and webhooks](Notifications-and-Webhooks).

> [!NOTE]
> Rounding never changes data you didn't edit: a `1998 cm³` engine shown as "2.0 L" is saved back as `1998 cm³` unless you change the field. Whole miles, cubic inches and horsepower round-trip exactly.

---
**Related:** [Hour meters](Hour-Meters) · [Motorcycles](Motorcycles) · [API and apps](API-and-Apps)
