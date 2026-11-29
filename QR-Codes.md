# QR codes

> **Available since:** v1.9.0 · **Where:** Vehicle **Overview → QR code** card

Every vehicle has a QR code that opens it in torq. Print it, stick it on the vehicle (e.g. in the engine bay), and scan it with your phone the next time you work on it: you land on the vehicle with its history and can log new work right away.

## Getting the code

The vehicle's **Overview** has a **QR code** card with the code and the address it opens.

| Action | Output |
|---|---|
| **Download PNG** | Saves the code as an image, e.g. for your own label layout |
| **Print label** | Opens a ~7 cm label with the vehicle name, license plate, code, and your [shop name and logo](Shop-Name-and-Logo) if set (print or save as PDF) |

## The address in the code

The code contains `<address you have torq open under>/vehicles/<id>`.

> [!WARNING]
> Open torq under the address your phone uses before printing: if it's `localhost` or `127.0.0.1`, the card warns you, because a phone can't reach that. Behind a reverse proxy or a tunnel, use the public address (see [Installation](Installation)).

If the address changes later (new domain, new IP), print the labels again.

## Scanning

- Scanning without being signed in shows the sign-in page, which then opens the vehicle.
- On iPhones, a scanned link opens in Safari rather than in the app added to the home screen, so you need to sign in in Safari once. See [Using torq on your phone](Phone-App).

## A code for the public link

When the vehicle has a [public link](Public-Vehicle-Links), the card can switch the code between **Open in torq** and **Public link**. The public code opens the read-only maintenance record without signing in, e.g. for a workshop or a buyer; the label then reads "Scan to see the maintenance record".

---
**Related:** [Public vehicle links](Public-Vehicle-Links) · [Using torq on your phone](Phone-App) · [Shop name and logo](Shop-Name-and-Logo)
