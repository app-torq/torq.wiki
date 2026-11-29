# API and apps

The web app and any other client use the same JSON API under `/api/v1`.

- **Contract**: [`openapi.yaml`](https://github.com/app-torq/torq/blob/main/openapi.yaml) (OpenAPI 3.1). Every release has the matching file attached, so a client can pin the exact contract of a server version.
- **Guide**: [`docs/api.md`](https://github.com/app-torq/torq/blob/main/docs/api.md) explains sign-in, errors, units and the compatibility rules.

## Signing in

Browsers use a session cookie. Apps and scripts sign in with `"token": true` and send `Authorization: Bearer <token>`. Tokens, like browser sessions, expire after 30 days without use. `GET /api/v1/instance` tells a client which server it's talking to before sign-in, including the API level (`api_version`) for feature detection.

**Settings → Devices** lists every browser and app signed in to your account, with last activity and IP address. Sign out a single device (e.g. a lost phone) or all others at once.

## Compatibility

Within `/api/v1`, changes are additive only: nothing is renamed or removed, and no request field becomes required. `api_version` rises with every release that adds something. Clients should ignore unknown fields and handle new values in fields whose description lists the possible values.

## API levels

| Level | Release | Adds |
|---|---|---|
| 4 | v1.5.0 | Displacement and power units per vehicle |
| 5 | v1.6.0 | Project tags |
| 6 | v1.7.0 | Hour meters, hours on entries and reminders, cost per hour |
| 7 | v1.8.0 | Instance name, logo and contact details (`branding`) |
| 8 | v1.8.0 | Vehicle types, the catalog filter by type, motorcycle spec fields, service categories per vehicle type |
| 9 | v1.10.0 | Public vehicle links (`/vehicles/{id}/share`, the public record at `/shared/{token}`, the admin list and switch) |
| 10 | v1.11.0 | [Roles and permissions](Roles-and-Permissions): `/roles`, vehicle access, `permissions` on the signed-in user and on vehicles, `x-torq-permission` in the contract |
| 11 | v1.12.0 | [Two-factor sign-in and passkeys](Two-Factor-Sign-In): the second sign-in step, passkey sign-in, `/me/mfa` and friends, `mfa_*` on users, `require_mfa` on roles |
| 12 | v1.13.0 | [What a role sees](Roles-and-Permissions#what-a-role-sees): eight `*.view` permissions (scope `view`), `x-torq-see` in the contract, hidden values `null`/empty, an optional `id` on service entry items |
| 13 | v1.14.0 | [Users share their own vehicles](Roles-and-Permissions#users-share-their-own-vehicles): `vehicle_access.share`, `/vehicles/{id}/shared-with`, `sharing.refused`, `origin` and `granted_by` on assignments, `shared_by` on vehicles |
| 14 | v1.15.0 | [Legal links](Legal-Notice-and-Privacy): `legal` on the instance information and instance settings, `demo.legal_locked` |
| 15 | v1.16.0 | [Accessories](Accessories): `/vehicles/{id}/accessories`, `/accessories/{id}` (+ attachments), `accessories.view`/`.write`/`.delete`, `by_source.accessories_cents`, `accessories` in the history export and public record, `include_accessories` on share links |
| 16 | v1.17.0 | [Email](Email-Notifications): `/me/email` (+ test), `/settings/email` (+ test, deliveries), `email` on users, `email_available` on the instance information, `demo.email_locked` |
| 17 | v1.18.0 | [Password reset](Password-Reset): `POST /auth/password-reset` (+ `/complete`), `POST /auth/email/confirm`, `POST /me/email/confirmation`, `password_reset` on the instance information, `confirmed` on `/me/email`, `email_confirmed` on users, `password_reset_enabled`/`password_reset_available`/`base_url_configured` in the email settings, `auth.link_invalid`, `email.reset_unavailable`, `email.link_expired` |

## Units

The API is always metric (`*_km`, `*_ml`, Nm, bar, cm³, `power_w`). A vehicle's distances should be shown in its `odometer_unit`; everything else in the signed-in user's unit preferences from `GET /auth/me`. See [Units and formats](Units-and-Formats).

> [!WARNING]
> Don't add CORS headers, in torq or in a proxy in front of it. Bearer requests skip the CSRF header because browsers can't send them cross-site without CORS; adding CORS would make that unsafe.
