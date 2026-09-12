# Personal settings

Your personal settings control how you appear in Radd, how sign-in works for
your account, and your personal API tokens. Open them from **Settings →
Profile** and **Settings → API tokens**.

## Profile

The Profile page holds your name, avatar, and timezone.

| Setting | What it does | Default |
|---|---|---|
| Display name | The name shown on your comments, assignments, and mentions. | Your account name |
| Avatar emoji | An emoji shown instead of your initials. | None |
| Avatar color | The background color behind your initials or emoji. | A color derived from your account |
| Timezone | Stored on your account and shown on your profile. | Browser default |

To change your name, avatar, or timezone, edit the fields and click **Save
profile**.

Radd stores your timezone but does not yet use it to display dates and
times. Every date and time in the interface follows your browser's clock,
not the timezone on your profile.

![The Profile settings page: avatar preview, display name, avatar emoji and color pickers, a timezone select showing "Browser default (Asia/Amman)", and a Save profile button, followed by Appearance controls for theme and density](images/f02eab62-36a2-4a53-a56b-a0ecfb73cc02.png)

*The top of the Profile page. The Leave, Notifications, AI assistance,
Two-factor authentication, and API tokens sections continue below.*

## Sign-in security

### Two-factor authentication

Two-factor authentication adds a one-time code from an authenticator app to
sign-in. It applies only to sign-in with an email and password. An account
that signs in through SSO or a directory keeps its provider's own
multi-factor check instead.

![The Two-factor authentication section on the Profile page, showing the off state: "Two-factor authentication is off — sign-in only asks for your password" with an Enable button](images/149931a2-8de0-4e68-86d1-feb641f2d574.png)

Radd has no recovery code for two-factor authentication. If you lose your
authenticator device after you turn it on, you cannot remove the code
yourself. Contact whoever administers your Radd server — they can clear
the setting for you outside the product.

To turn on two-factor authentication:

1. Click **Enable**.
2. Add the secret, or the full otpauth URI, to an authenticator app (Google
   Authenticator, 1Password, Aegis, or a similar app) as a time-based (TOTP)
   entry.
3. Enter the 6-digit code the app generates.
4. Click **Confirm and enable**.

At your next sign-in with your email and password, Radd asks for a code
from your authenticator app after your password. Enter the current code to
finish signing in.

Radd requires a current code to turn two-factor authentication off, so a
stolen session cannot remove it silently. To turn it off, click
**Disable…**, enter a current code, then click **Confirm disable**.

## Appearance

Appearance holds your **theme** (Dark or Light) and **density** (Normal or
Compact). Click a button to switch immediately.

Radd stores theme and density in your browser, not on your account. They do
not follow you to another browser or another machine — each one keeps its
own choice.

## Notifications

The Notifications section on the Profile page sets which events reach your
inbox, and which of those also reach you by email.

Each event type has two boxes: **Inbox** and **Email**. Email needs the
inbox box checked — a muted event never reaches your inbox, so there is
nothing to email. If you uncheck Inbox for an event, Radd also unchecks
Email for it.

An **Email digest of unread notifications** checkbox at the bottom sends a
digest that includes anything you were not emailed about individually.

## API tokens

An API token is a personal credential for scripts and integrations. Radd
sends it as an HTTP header: `Authorization: Bearer radd_pat_…`. A token
acts with your own permissions — it can do anything you can do, and nothing
more.

The interface does not offer a way to narrow a token to fewer permissions
than your account. Every token you create carries your full access.

![The API tokens page: a table of two existing tokens (Claude, Clade2) with masked token prefixes, created/expires/last-used dates, and Revoke links, followed by a New token form with a name field, an optional expiry date, and a Create token button](images/817e1f90-193d-462b-b7f1-0289cade122e.png)

Radd shows the full token text once, right after you create it. You cannot
see the full text again after that. Copy it before you dismiss that
message.

To create a token:

1. Open **Settings → API tokens**.
2. Type a name under **New token**.
3. Optionally set an expiry date. Leave it empty for a token that never
   expires.
4. Click **Create token**.
5. Copy the token text shown, then dismiss the message.

If you lose a token's text, you cannot recover it. Revoke the token, then
create a new one.

You cannot undo a revoke, and a revoked token stops working immediately.
To revoke a token, click **Revoke** on its row, then click
**Confirm revoke**.

> TODO(verify): whether there is a limit on how many personal tokens one
> account can hold.

---
*Mirrored from [project.radd-hq.com](https://project.radd-hq.com) on 2026-09-12. Documentation is written there; this copy is regenerated by `scripts/publish_wiki.py` and hand edits do not survive it.*
