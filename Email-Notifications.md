# Email notifications

> **Available since:** v1.17.0 · **Settings:** **Settings → Email server** (admin) & **Settings → Email notifications** (user)

torq can send reminders by email through a mail server you already have (SMTP): your mail provider's, your company's, or one in your own network. torq runs no mail server of its own and never receives mail. Email is off until an administrator sets it up, and every user chooses which emails they get.

Email and [webhooks](Notifications-and-Webhooks) are independent: use either, both or neither.

## Setting up the mail server

Administrators open **Settings → Email server**:

| Field | What to enter |
|---|---|
| **SMTP server** | The host name from your provider, e.g. `smtp.example.com` |
| **Encryption** | **STARTTLS** (usually port 587), **SSL/TLS** (usually port 465), or **None** for a server in your own network |
| **Port** | Filled in from the encryption; change it if your provider says otherwise |
| **Username, Password** | From your provider; leave both empty for a server that needs no sign-in. Signing in needs STARTTLS or SSL/TLS |
| **Sender address** | The address emails come from. Many providers only accept their own addresses here |
| **Sender name** | Shown as the sender; empty uses the [shop name](Shop-Name-and-Logo), or "torq" |

Tick **Send email** and save. Then send a **test email** to any address. If it fails, the page says why (wrong username or password, server not reachable, no secure connection, address rejected) and shows the server's reply.

- The password is stored encrypted with the key in the data volume (the same one that protects [authenticator secrets](Two-Factor-Sign-In)) and is never shown again. Leave the field alone to keep it, or use **Change** or **Remove**.
- The server's certificate is always checked. If a connection can't be encrypted as chosen, torq doesn't send rather than falling back to an unencrypted connection.
- The page shows when the last email went out, the last error, and a list of recent emails with their result. Older entries are removed automatically.

### Examples

| Provider | Server | Encryption | Notes |
|---|---|---|---|
| **Your own mail account** | As in your mail app's outgoing server settings | Usually STARTTLS / 587 | Username is usually the full address |
| **Gmail** | `smtp.gmail.com` | STARTTLS / 587 | Needs an app password |
| **Microsoft 365** | `smtp.office365.com` | STARTTLS / 587 | SMTP sign-in must be allowed for the mailbox |
| **Mail relay in your network** (Postfix, a NAS) | Its host name or IP | None / 25 | No username or password |
| **Testing:** [Mailpit](https://mailpit.axllent.org) | `localhost` | None / 1025 | Catches every email and shows it in the browser |

### With environment variables

Instead of the settings page you can set the server in the container's environment. The page then shows it read-only; switching email on and off and test emails still work there.

| Variable | Default | Purpose |
|---|---|---|
| `TORQ_SMTP_HOST` | *(empty)* | SMTP server; setting it switches to environment configuration |
| `TORQ_SMTP_PORT` | By encryption: `587`, `465` or `25` | Port |
| `TORQ_SMTP_SECURITY` | `starttls` | `starttls`, `tls` or `none` |
| `TORQ_SMTP_USERNAME` | *(empty)* | Username |
| `TORQ_SMTP_PASSWORD` | *(empty)* | Password |
| `TORQ_SMTP_PASSWORD_FILE` | *(empty)* | File with the password instead, e.g. a Docker secret |
| `TORQ_SMTP_FROM` | *(empty)* | Sender address (required with `TORQ_SMTP_HOST`) |
| `TORQ_SMTP_FROM_NAME` | *(empty)* | Sender name; empty uses the shop name |

Invalid values stop torq at startup with a message naming the variable.

## Choosing your emails

Every user opens **Settings → Email notifications**, enters an email address and ticks what they want:

- a reminder becomes **due soon**
- a reminder becomes **overdue**
- a **weekly** summary of due reminders
- a **monthly** summary of due reminders

Everything is off until you turn it on. **Send me a test email** checks that emails reach you. Every email says which setting caused it and links to this page, so it can be turned off from there.

Administrators can also add or change a user's address on **Settings → Users** (the user still chooses which emails they get). Each address can belong to one account only.

> [!TIP]
> From v1.18.0, a confirmed address also lets you [reset a forgotten password](Password-Reset). Addresses you enter yourself are confirmed with a link torq sends to them; reminder emails work either way.

## What's in the emails

- **Due soon / overdue:** one email per reminder when it changes, with the vehicle, what's due (date, distance in the vehicle's km or miles, hours), how much is left or overdue, the current reading and a link to the vehicle's reminders.
- **Summaries:** overdue and due-soon reminders grouped, each with a link. They follow the weekly and monthly schedule under **Settings → Instance** (the same as webhook digests). When nothing is due, no summary is sent. A summary you just turned on starts at the next scheduled time.
- Emails come in the user's language and date and number format, with a plain-text and an HTML version.
- Links need `TORQ_BASE_URL` (see [Configuration](Configuration)); without it, emails have no links.

## Who gets what

Emails never show more than the user can see in torq:

- only vehicles the user has access to ([Roles and permissions](Roles-and-Permissions));
- only for roles with **See reminders**;
- the license plate only with **See VIN and license plate**;
- disabled accounts get no email.

## Delivery

Emails are queued when a reminder changes and sent right away. If the mail server is busy or defers an email (greylisting), torq tries again after 1, 5 and 30 minutes. A rejected address isn't retried; the reason is in the list of recent emails. If email is switched off while emails are queued, they aren't sent.

> [!NOTE]
> The [demo](https://demo.torq-app.tech) never sends email; its email settings are locked.

## Privacy

Emails go to your mail server and from there to the recipients; they contain vehicle names, license plates (where allowed) and maintenance items. See [Privacy notes for operators](Privacy-Notes-for-Operators).

---
**Related:** [Password reset](Password-Reset) · [Notifications and webhooks](Notifications-and-Webhooks) · [Configuration](Configuration)
