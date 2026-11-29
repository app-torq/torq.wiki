# Password reset

> **Available since:** v1.18.0 · **Requires:** [Email notifications](Email-Notifications) + `TORQ_BASE_URL`

Users who forgot their password can choose a new one with a link sent by email, without asking an administrator.

```mermaid
flowchart LR
    A["Forgot password?"] --> B["Enter username or email"]
    B --> C{"Confirmed email\non account?"}
    C -->|"Yes"| D["Send one-time link\n(valid 30 min)"]
    C -->|"No"| E["Same generic message\n(no email sent)"]
    D --> F["Set new password twice"]
    F --> G["All devices signed out\n+ confirmation email"]
```

## Forgot password?

1. On the sign-in page, click **Forgot password?**.
2. Enter your username or email address and click **Send link**.
3. Open the email and click **Choose a new password**. The link works once and for 30 minutes.
4. Enter the new password twice. torq signs you out on all devices, including the mobile app, and sends you an email saying the password was changed.
5. Sign in with the new password.

The page always shows the same message, whether or not an account matched, so nobody can use it to find out who has an account. The email goes only to the address saved on the account, and only if that address is confirmed (see below). Asking again replaces the previous link.

> [!TIP]
> **No email arrived?** Check the spam folder, check that your address is confirmed under **Settings → Email notifications**, or ask an administrator to set a new password under **Settings → Users** as before.

### Two-factor sign-in

The link only sets a new password. If your account uses [two-factor sign-in](Two-Factor-Sign-In), torq still asks for your authenticator code or passkey when you sign in afterwards. If you also lost your second factor, use a recovery code or ask an administrator to reset two-factor sign-in.

## Confirming your address

A reset link goes only to a confirmed address, so that someone who briefly had access to your account can't enter their own address and take it over.

- An address you enter yourself under **Settings → Email notifications** starts as **Not confirmed**. torq sends a confirmation email to it; open the link and click **Confirm address**. The link is valid for 24 hours; **Send confirmation email** sends a new one.
- An address an administrator enters for you on **Settings → Users** counts as confirmed. An administrator's own address needs confirming like everyone's.
- Addresses saved before v1.18.0 start as not confirmed; confirm them once.
- Changing a confirmed address sends a notice to the old address (without the new one), and links sent before stop working.
- Reminder emails don't need a confirmed address.

Administrators see **Not confirmed** next to such addresses on **Settings → Users**.

## For administrators

Password reset is available when:

- email is set up and switched on under **Settings → Email server**,
- `TORQ_BASE_URL` is set (see [Configuration](Configuration)): the links in the emails point there, and torq never builds them from the address a request came in on,
- **Allow password reset by email** is ticked on the Email server page (on by default).

The page says what's missing. Untick the switch if you prefer to hand out passwords yourself; **Forgot password?** then disappears from the sign-in page.

### Limits and safety

| Safeguard | Behaviour |
|---|---|
| **Rate limits** | At most 3 reset emails per account and hour, and 10 per device per hour; guessing links is slowed down like failed sign-ins |
| **Token storage** | Links are stored only as hashes and never appear in the recent emails list; before sending, links live only in memory (a restart expires them as `"link expired"`) |
| **Invalidation** | A new request, any password change, an address change, or disabling the account ends open links |
| **Exclusions** | Disabled accounts and accounts without a confirmed address get no email |
| **Audit log** | The list of recent emails shows reset, confirmation and notice emails with their result |

> [!NOTE]
> The [demo](https://demo.torq-app.tech) doesn't offer password reset.

---
**Related:** [Email notifications](Email-Notifications) · [Two-factor sign-in and passkeys](Two-Factor-Sign-In) · [Configuration](Configuration)
