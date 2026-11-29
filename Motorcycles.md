# Motorcycles

> **Available since:** v1.8.0

Every vehicle is a **car** or a **motorcycle**. Motorcycles get their own catalog, spec sheet fields and service categories.

## Vehicle type

Choose the type at the top of the vehicle form. You can change it later at any time: nothing is deleted, fields that don't apply are only hidden and come back when you switch back. Vehicles from before v1.8.0 are cars. Motorcycles show a motorbike icon where no photo is set.

## Adding a motorcycle

- **Make → model → version:** the catalog suggests only motorcycle makes and models. Motorcycles have no generations; the step after the model lists its **versions**, e.g. "821 cm³ · 82 kW · 2015–2020", in your displacement and power units. Picking one fills displacement, power and fuel type. Restricted versions (A2, 35 kW) are versions of their model.
- **HSN/TSN:** the German registration lookup works for motorcycles too.
- **Your own values:** every field accepts free text, as for cars. The chassis code field takes a frame code, e.g. `RC46`.

See [Vehicle catalog](Vehicle-Catalog) for where the data comes from.

## Spec sheet

Next to engine oil, brake fluid, coolant and tyre pressure, a motorcycle's spec sheet has:

| Group | Fields |
|---|---|
| **Drivetrain** | Final drive (chain, belt or shaft); sprocket teeth front and rear, chain size (e.g. "525 X-ring") and number of links, for chain drive |
| **Fork oil** | Type and quantity **per fork leg**, in your volume unit |
| **Valve clearance** | Intake and exhaust, each a range in mm (e.g. `0.10–0.15 mm`) |

Shaft-driven motorcycles show the **final drive oil** instead of the chain data. The wheel lug nut torque is left out. The [auto-fill](Spec-Sheet-Auto-Fill) fills the shared fields only, not the motorcycle ones.

The printable history and the exports include the motorcycle values. Valve clearance is shown in mm for everyone.

## Service categories

Motorcycles get these built-in categories, with general default intervals you can change per reminder:

| Category | Default interval |
|---|---|
| **Chain: clean, lube, adjust** | `1,000 km` |
| **Chain and sprockets** | *(none)* |
| **Valve clearance check** | `24,000 km` |
| **Fork oil** | `24 months` |
| **Final drive oil** | `24 months` |
| **Drive belt** | *(none)* |

Service entries and reminders offer the categories that fit the vehicle: categories for all types (engine oil, brake fluid, spark plugs, timing belt, …), the ones for its type, and your own categories. The cabin filter and the differential stay with cars; motorcycle categories stay with motorcycles. **Settings → Service categories** shows which built-ins belong to one type. An entry keeps its category if the vehicle's type changes later.

## Not yet included

> [!NOTE]
> Tyre sizes and model-specific service intervals may follow; the discussion is in [#28](https://github.com/app-torq/torq/issues/28).

---
**Related:** [Vehicle catalog](Vehicle-Catalog) · [Spec sheet auto-fill](Spec-Sheet-Auto-Fill) · [Reminders](Reminders)
