# Accessories

> **Available since:** v1.16.0 · **Where:** Vehicle → **Accessories** tab

Parts and extensions fitted to a vehicle after purchase: a tow bar, auxiliary lights, a roof rack, a radio, a winch, retrofitted electronics, wheels or suspension parts. They aren't maintenance and aren't a repair project, so they have their own tab, with everything you need when you sell the vehicle.

## Recording an accessory

Open the vehicle, go to **Accessories** and choose **Add accessory**.

| Field | Notes |
|---|---|
| **Name** | Required, e.g. "Tow bar" |
| **Manufacturer, model, part number** | Optional |
| **Dealer or supplier** | Optional; never shown on public links |
| **Purchased on** | Optional; not after the installation date |
| **Fitted on** | Required; not in the future |
| **Odometer / hours when fitted** | Optional; the odometer for vehicles with one, the hour meter's hours if the vehicle has a meter. Kept with the accessory only; the vehicle's odometer doesn't change |
| **Warranty until** | Optional; may lie in the future |
| **Removed on** | Optional; see below |
| **Part cost, installation cost** | Optional |
| **Notes** | Optional |

After saving, the accessory's page takes **documents and photos**: invoices, manuals, approval documents (PDF) and photos of the part and its installation, with captions, like on service entries.

## The tab

- The **total cost** of all accessories, removed ones included.
- **Fitted**: what's on the vehicle now, newest installation first, with the date, the reading, the cost and the warranty end.
- **Removed**: accessories with a removal date.

A warranty that has ended is marked "Warranty ended" (by the server's date).

> [!TIP]
> **Removing instead of deleting:** wheels you sold or a tow bar you took off get a **removal date** and stay in the history. **Delete** removes an accessory with its documents and photos for good.

## Elsewhere

- **Cost report**: accessories are their own share next to routine service and self-repair projects, dated by the purchase date, or the installation date if there's none. In the breakdown by type, the part cost counts as parts and the installation cost as other.
- **Printed history and export** (JSON and CSV) include the accessories, with costs and notes as the options and your role allow.
- **[Public link](Public-Vehicle-Links)**: tick **Accessories** under "Also show" to list them, without costs, dealer, notes or files.

## Roles

Three [permissions](Roles-and-Permissions): **See accessories**, **Add and edit accessories** (including documents and photos) and **Delete accessories**. With the update to v1.16.0, every role got them exactly where it had the matching service logbook permission. Costs, notes and files follow **See costs**, **See notes** and **See attachments**.

## API

See [API and apps](API-and-Apps) and `docs/api.md` (API level 15).

---
**Related:** [Public vehicle links](Public-Vehicle-Links) · [Roles and permissions](Roles-and-Permissions) · [API and apps](API-and-Apps)
