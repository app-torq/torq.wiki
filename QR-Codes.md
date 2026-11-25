# QR codes

Every vehicle has a QR code that opens it in torq. Print it, stick it on the vehicle (e.g. in the engine bay), and scan it with your phone the next time you work on it: you land on the vehicle with its history and can log new work right away. Available since v1.9.0.

## Getting the code

The vehicle's **Overview** has a **QR code** card with the code and the address it opens.

- **Download PNG** saves the code as an image, e.g. for your own label layout.
- **Print label** opens a label of about 7 cm with the vehicle name, license plate and the code, plus your [shop name and logo](Shop-Name-and-Logo) if they're set. Print it, or save it as PDF from the browser's print dialog.

## The address in the code

The code contains `<address you have torq open under>/vehicles/<id>`. Open torq under the address your phone uses before printing: if it's `localhost` or `127.0.0.1`, the card warns you, because a phone can't reach that. Behind a reverse proxy or a tunnel, use the public address (see [Installation](Installation)).

If the address changes later (new domain, new IP), print the labels again.

## Scanning

- Scanning without being signed in shows the sign-in page, which then opens the vehicle.
- On iPhones, a scanned link opens in Safari rather than in the app added to the home screen, so you need to sign in in Safari once. See [Using torq on your phone](Phone-App).

## A code for the public link

When the vehicle has a [public link](Public-Vehicle-Links), the card can switch the code between **Open in torq** and **Public link**. The public code opens the read-only maintenance record without signing in, e.g. for a workshop or a buyer; the label then reads "Scan to see the maintenance record".
