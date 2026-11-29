# Two-factor sign-in and passkeys

> **Available since:** v1.12.0 · **Settings:** **Settings → Sign-in & security**

A second factor protects your account when a password is guessed or leaked: after the password, torq also asks for a code from your phone or a passkey. Passkeys can replace the password altogether.

| Method | Role in sign-in | Needs `TORQ_BASE_URL`? | Notes |
|---|---|---|---|
| **Authenticator app (TOTP)** | 2nd step after password | No | 6-digit codes every 30 s; works offline |
| **Passkey** | Passwordless (both factors) or 2nd step | Yes | Fingerprint, face or device PIN; bound to server address |
| **Recovery codes** | One-time backup for 2nd step | No | 10 single-use codes generated on first setup |

```mermaid
flowchart TD
    S["Sign-in page"] --> P{"Choose method"}
    P -->|"Passkey (with PIN/biometrics)"| OK["Signed in (counts as both factors)"]
    P -->|"Username + Password"| MFA{"2FA enabled?"}
    MFA -->|"No"| OK2["Signed in"]
    MFA -->|"Yes"| STEP2["2nd step (5 min / 5 attempts)"]
    STEP2 --> TOTP["6-digit authenticator code"]
    STEP2 --> PK2["Passkey"]
    STEP2 --> RC["One-time recovery code"]
    TOTP --> OK2
    PK2 --> OK2
    RC --> OK2
```

## Authenticator app

1. Click **Set up**.
2. Scan the QR code with an authenticator app (Aegis, 2FAS, Google Authenticator, Microsoft Authenticator, or the one in your password manager), or type the setup key.
3. Enter the 6-digit code the app shows and click **Turn on**.

From now on, sign-in asks for a code after your password. Codes change every 30 seconds and each one works only once. If codes are refused, check that the time on your phone is set automatically.

**Turn off authenticator app** removes it again.

## Recovery codes

When you set up your first second factor, torq shows ten recovery codes, **once**. Copy or print them and keep them somewhere safe, e.g. in your password manager.

- On the sign-in page choose **Use a recovery code** if you don't have your phone. Each code works once.
- The security page shows how many are left. **Generate new codes** replaces the whole set; the old codes stop working.

## Passkeys

A passkey lives on your phone, laptop or security key and is unlocked with your fingerprint, face or device PIN.

- **Add passkey**, give it a name (e.g. "iPhone") and confirm in the browser. You can add several, rename and remove them.
- **Sign in with a passkey** on the sign-in page: no username, no password. This counts as both factors.
- If you also sign in with your password, a passkey works as the second step instead of a code.

> [!IMPORTANT]
> Passkeys are bound to the server's address, so they need [`TORQ_BASE_URL`](Configuration) to be set (e.g. `https://torq.example.com`; `http://localhost:…` for development). Without it, the security page says passkeys are unavailable, and authenticator apps still work. If the address changes later, existing passkeys stop working; sign in with your password and add them again.

A passkey on a security key without a PIN can be the second step after the password, but can't replace the password.

## Requiring two-factor sign-in

Administrators can require a second factor:

- **For a role**: **Settings → Roles**, edit the role, tick **Require two-factor sign-in** (also possible for the Administrator role).
- **For a user**: **Settings → Users** → **Require 2FA**.

Users affected who haven't set one up can still sign in with their password, but then see only the security page until they've added an authenticator app or a passkey. They can't remove their last method while it is required.

If you require it for your own role and have no second factor yet, you'll land on the setup right after saving.

## Lost phone

*(Forgot your password instead? See [Password reset](Password-Reset); it keeps your second factor in place.)*

- **With a recovery code:** sign in with it, then set up the authenticator app again (turn it off and on) or add a new passkey.
- **Without one:** an administrator opens **Settings → Users** and chooses **Reset two-factor sign-in**. This removes the user's authenticator app, passkeys and recovery codes and signs them out everywhere. They then sign in with their password.

<details>
<summary><strong>Emergency recovery for the last administrator without a recovery code</strong></summary>

Stop torq, back up the data directory, and remove the second factors of that account directly in the database with the `sqlite3` tool on the host (replace `/data/torq.db` and `'marek'` with your path and username):

```sh
sqlite3 /data/torq.db "DELETE FROM user_totp WHERE user_id = (SELECT id FROM users WHERE username = 'marek');
  DELETE FROM user_passkeys WHERE user_id = (SELECT id FROM users WHERE username = 'marek');
  DELETE FROM user_recovery_codes WHERE user_id = (SELECT id FROM users WHERE username = 'marek');"
```

</details>

## Good to know

> [!WARNING]
> Authenticator secrets are encrypted with `secret.key` in the data directory. Back up the whole directory (see [Data and backups](Data-and-Backups)); without the key, codes from the app stop working and users need a recovery code.

- Recovery codes are stored only as hashes and passkeys only as public keys.
- Wrong codes are slowed down like wrong passwords. A sign-in waiting for its second step expires after 5 minutes or 5 wrong codes.
- The mobile app signs in with codes and recovery codes; older app versions show an error for accounts with two-factor sign-in.
- In the demo, two-factor sign-in can't be set up.

---
**Related:** [Password reset](Password-Reset) · [Roles and permissions](Roles-and-Permissions) · [Data and backups](Data-and-Backups)
