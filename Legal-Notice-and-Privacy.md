# Legal notice and privacy policy

> **Available since:** v1.15.0 · **Settings:** **Settings → Instance → Legal notice and privacy**

If customers, club members or other people outside your household sign in to your torq, you may have to show a legal notice (Impressum) and a privacy policy (Datenschutzerklärung). torq links to the pages on your own website; it doesn't host any texts.

## Setting them

Under **Settings → Instance → Legal notice and privacy**:

- **Show the links:** off by default. Turning it off hides the links but keeps what you entered.
- **Legal notice** and **Privacy policy:** full addresses starting with `https://` (or `http://`). Both are optional.
- **More links:** up to five, each with a label and an address, for example terms or a contact page. The label is shown as you enter it.

> [!NOTE]
> Only administrators can change them. In a [public demo](Configuration) (`TORQ_DEMO_MODE=true`) they can't be changed, and the demo shows the project's own pages.

## Where they appear

| Where | What |
|---|---|
| **Sign-in page, setup and second-factor screens** | Below the form |
| **Every page once signed in** | In a small footer at the bottom |
| **[Public vehicle links](Public-Vehicle-Links)** | At the bottom, also when a link is no longer valid; left out when printed |
| **Apps** | Through the server information, see [API and apps](API-and-Apps) |

The two standard links are labelled in the visitor's language ("Legal notice" / "Impressum", "Privacy policy" / "Datenschutzerklärung"). All links open in a new tab.

For what to put into your privacy policy, see [Privacy notes for operators](Privacy-Notes-for-Operators).

---
**Related:** [Privacy notes for operators](Privacy-Notes-for-Operators) · [Shop name and logo](Shop-Name-and-Logo) · [Public vehicle links](Public-Vehicle-Links)
