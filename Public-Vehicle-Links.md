# Public vehicle links

> **Available since:** v1.10.0 · **Default:** Off for every vehicle · **Access:** Read-only, no sign-in required

A vehicle can have a public link that shows its maintenance record to anyone who has it, without signing in: for a workshop before a service, or for a buyer who wants to see that the car was looked after.

## What the page shows

| Visibility | Included data |
|---|---|
| **Always shown** | Make, model, year, vehicle data (chassis and engine code, displacement, power, fuel), current odometer or hours; **Upcoming maintenance** (overdue, due-soon and upcoming reminders with what's left); **Service history** (date, reading, category, brand, specification, quantity and part numbers); **Specifications** (from spec sheet and your own entries); your [shop name and logo](Shop-Name-and-Logo) if set |
| **Only when you tick them** | Costs, license plate, VIN, **Accessories** (since v1.16.0: name, manufacturer, model, part number, installation/removal date, warranty end, reading when fitted) |
| **Never shown** | Notes, attachments and photos, repair projects, user names, and the costs and dealer of accessories |

The page follows the visitor's browser language (English or German) and shows values in the instance's default units and formats (**Settings → Instance**). It prints cleanly from the browser.

## Turning it on

On the vehicle's **Overview**, the [QR code](QR-Codes) card has a **Public link** section.

1. **Turn on** creates the link. It's off for every vehicle until you do this.
2. **Copy** the address, or switch the QR code above to **Public link**: **Download PNG** and **Print label** then use the public link, and the label reads "Scan to see the maintenance record".
3. Under **Also show**, tick costs, license plate, VIN or accessories. Changes apply right away; the address stays the same.

Users whose [role](Roles-and-Permissions) allows **Manage the public link** on the vehicle can manage it; others see the address but can't change it.

## Renewing and turning off

- **Renew link** gives the vehicle a new address. The old one, and printed codes with it, stop working at once.
- **Turn off** ends the link. Turning it on again creates a new address.
- **Archiving** the vehicle pauses its link; restoring it makes the same link work again. Deleting the vehicle deletes its link.

A link that doesn't exist, was renewed, turned off or paused shows "Link not found". The page doesn't say which.

## For administrators

**Settings → Instance → Public links** lists every vehicle with a link: when and by whom it was turned on and when it was last opened, with **Turn off** for each. **Allow public links** switches the feature off for the whole server: all links answer "Link not found" and none can be turned on. Switching it back on makes the existing links work again.

> [!NOTE]
> In the demo, links can't be turned on or renewed.

## Security

- The address contains a random 43-character token; it can't be guessed or derived from the vehicle.
- After 10 failed attempts from one address, torq answers "too many attempts" for a while.
- The page asks search engines not to index it, isn't stored by browsers or proxies, and doesn't pass its address on to sites it links to. Tokens don't appear in torq's logs.

> [!TIP]
> Anyone who has the link can open it, and links can be forwarded. Use **Renew link** if a link reached someone it shouldn't have.

Apps and scripts: see [API and apps](API-and-Apps) (API level 9).

---
**Related:** [QR codes](QR-Codes) · [Shop name and logo](Shop-Name-and-Logo) · [Roles and permissions](Roles-and-Permissions)
