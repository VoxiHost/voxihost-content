---
image: /assets/images/docs/en/account-security/og-image.png
title: "Signing in & account security"
description: "Sign in with a password or OAuth, reset a password, enable 2FA, review active sessions and manage required policies."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: account-security
locale: en
status: published
section: docs
group: account
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---

## Sign in

The sign-in page accepts an email address and password, or a quick login with Google,
GitHub, Discord or Fluxer. Those quick logins use OAuth, which means signing in with an
account you already have at that provider. Use the show/hide control if you are typing on a shared device,
and leave **Keep me signed in** off unless the device is yours.

A signed-in session ends by itself after one hour without activity, even with **Keep me
signed in** on. The next request returns you to the sign-in page with a notice, and the
remembered device is revoked with it, so signing in again is required. **Keep me signed in**
only spares you the password on a *new* session; it does not extend an idle one.

If the account has two-factor authentication enabled, the **2-Step Verification** prompt asks
for the code after the password step. Enter the code for the method you enabled
(authenticator app or email), or use a recovery code, then select **Verify and sign in**. With
email codes you can request a new code after the resend cooldown.

## Create an account

1. Enter an email address and date of birth. You must be at least 16; the date of birth
   cannot be changed later. Select **Continue**.
2. Set a password and confirm it. With Google, GitHub, Discord or Fluxer sign-up, you set a
   password with **Set password** after the provider sign-in.
3. For a standard sign-up, **Check your inbox** asks for the 6-digit code from your email,
   the Terms of Service, Privacy Policy, SLA and Fair Usage Policy, and **Verify email**.
   Accounts aged 16–17 also confirm parent or guardian consent.
4. If the code does not arrive, use **Didn't get the code? Resend** after the cooldown. If the
   address is wrong, select **Wrong email? Change address**.
5. Onboarding then asks for your profile details (the date of birth from step 1 is read-only),
   billing address and Preferences, then finishes with **Done**. If you leave early, the next
   sign-in resumes onboarding.

Some accounts must accept a required policy on first sign-in. The page explains it and offers
the confirmation button (usually **Confirm and Continue**); if you do not accept, select
**Log Out**.

## Reset your password

1. On the sign-in page, open the password reset link.
2. Enter your email address and select **Send reset link**.
3. Open the email and follow the link.
4. Enter the new password twice and submit.

Reset links are single-use and expire after one hour. An invalid or expired link shows
**Link expired or invalid** with a **Try again** action. Resetting the password signs out every
other device and revokes remembered logins everywhere; sign back in with the new password.
Reset changes only the password; OAuth logins and 2FA settings stay as they are.

A new password must be at least 12 characters and mix upper case, lower case, a digit and a
symbol. It is also checked against known data breaches and refused if it has appeared in one.

## Two-factor authentication

Enable 2FA in **Account → Security**:

1. Find **Two-Factor Authentication** and open it.
2. Choose **Authenticator app** or **Email codes**. Only one method can be active at a time.
3. For an authenticator app, follow the setup steps (QR code or secret) and store the recovery
   information in a safe place.

Once enabled, every new sign-in asks for a code. To turn a method off, open the card and select
the active method again. If you lose access to the authenticator, first try the recovery
options shown during setup. If none work, contact support with your account email and proof of
ownership; recovery cannot be done from the panel.

## Active sessions

The Security tab lists **Sessions & activity**:

- **Active sessions** opens a sheet listing devices signed in, with device and browser, IP
  address and last activity. The current session is marked **Current** and cannot be revoked
  there; select revoke on any other session to end it immediately. The next request from that
  device requires a new sign-in.
- **Sign-in history** opens a separate sheet of successful and failed sign-in attempts and 2FA
  code entries, with IP address, time and browser.
- If you see an unfamiliar session, change your password first, then revoke it.

## Quick login (OAuth)

The **Quick Login (OAuth)** row opens a dialog listing Google, GitHub, Discord and Fluxer in
that order. Connect or disconnect each provider there. Disconnecting removes the login method;
make sure another method or a password remains available before you do.

## If sign-in fails

| Symptom | What to try |
|---|---|
| Wrong password | Use the reset link on the sign-in page |
| Reset link expired | Request a new link and use it promptly |
| Provider login refused | The email already belongs to an account: sign in with your password, then link the provider in **Account → Security** |
| 2FA code rejected | Check the device clock is automatic, then request a new code or use the other enabled method |

## Marketing email and unsubscribe

The unsubscribe link in promotional email stops marketing messages only. Account,
security, billing and service messages are not affected. Notification categories are
controlled in the profile preferences; turning **Promotions & Updates** on requires confirming
the email link. See [Profile & preferences](/docs/account/settings/).
