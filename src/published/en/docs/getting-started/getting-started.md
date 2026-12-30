---
image: /assets/images/docs/en/getting-started/og-image.png
title: Getting started
description: Create your VoxiHost account, add Credits, deploy your first VPS and connect to it over SSH or the console.
date: '2026-10-27'
updated: '2026-12-30'
translationKey: getting-started
locale: en
status: published
section: docs
group: start
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---

## Before you start

VoxiHost is prepaid. You add Credits to your wallet and services are paid from that
balance. **1 Credit = 1.00 PLN**. The panel shows an approximate value in your preferred
currency. Deployment and renewals are charged before they run, and an instance is suspended
when it expires and the balance cannot cover the renewal.

You need:

- An email address you can access: it receives your sign-up code and account notices.
- A payment method supported by Stripe, or a crypto wallet if you prefer crypto top-ups.
- A positive Credit balance before you deploy.
- A password manager for the root password, and an SSH client if you want to connect from
  your own computer. **SSH** is a text-only way to control the server. The browser console
  works without installing anything.

## Create your account

1. Open the sign-up page and enter your email address and date of birth. You must be at
   least 16 years old. The date of birth cannot be changed later. Select **Continue**.
2. Choose a password and confirm it, then select **Create account**. You can also sign up
   with Google, GitHub, Discord or Fluxer. With those providers the panel asks you to set a
   password with **Set password** after the provider sign-in.
3. The panel switches to **Check your inbox** and emails you a 6-digit code. Enter it,
   accept the Terms of Service, Privacy Policy, SLA and Fair Usage Policy, and select
   **Verify email**. Accounts aged 16–17 also tick the parent or guardian consent box.
4. If the code does not arrive, use **Didn't get the code? Resend** after the cooldown. If
   you typed the wrong address, select **Wrong email? Change address** and start again.
5. Continue onboarding: **Tell us about you** (first name, last name and phone number. The
   date of birth from step 1 is read-only), **Where should we bill you?** (billing
   address), **Preferences** (notifications and preferred currency), then **Done**. If you
   leave before finishing, signing in again resumes onboarding.
6. Some accounts must accept a required policy on first sign-in. The confirmation page
   explains the policy. Select the confirmation button shown on the page to reach the
   panel, or **Log Out** if you do not accept.

You can link more sign-in methods later in **Account → Security**.

## Add Credits to your wallet

1. Sign in and open **Billing**.
2. Select **Add Credits**.
3. Choose a Credits package.
4. Choose a payment provider: **Stripe** (Cards, BLIK & Local) or **Crypto Currency**.
   Crypto has a minimum amount that depends on your preferred currency: 40 PLN, 10 EUR or
   11 USD.
5. Choose the workspace to credit. A Personal workspace produces a payment confirmation. A
   Business workspace with complete legal details produces an invoice request. If the
   workspace has no legal details yet, the panel disables it and points you to
   **Workspaces** first.
6. Review the Order Summary, enter a promo code if you have one, accept the terms and the
   withdrawal waiver (TOS 4.3), then select **Pay**.

After the payment provider returns you to Billing, the banner tells you what happened:
**Payment successful**, **Confirming your payment** for card payments awaiting bank
verification, or **Payment cancelled**. Crypto payments return with the success banner and
stay pending until confirmed. Pending crypto top-ups remain in the transactions table with
a **Continue** or **Pending** action. Select **Continue** to reopen the payment when a link
is available.

More detail: [Billing & wallet](/docs/billing/payments/).

## Deploy your first VPS

1. Select **Deploy New** in the sidebar, or the **+** button in the top bar.
2. Pick a class (**Cost-Optimized**, **Regular Performance** or **Dedicated**) or
   configure the shape yourself. The guided steps are Start, Size, Shape, Image and access,
   Placement, Add-ons and Review.
3. Choose an operating system family and version. Windows templates require the
   **Dedicated** CPU and RAM classes, at least **2 vCPU**, **8 GiB RAM** and **100 GB disk**,
   and use a 180-day evaluation licence. VoxiHost does not sell Windows licences.
4. Set an **Instance name** (it becomes the hostname) and a **Root password**, or
   generate the password or use an SSH key where the image supports SSH.
5. Pick a region and availability zone. Sold-out zones are greyed out.
6. Optionally add add-ons such as a private network, extra IPv4 or IPv6 addresses,
   automatic backups, on-demand snapshots or a virtual TPM 2.0.
7. Review the order summary, including the **Monthly cap** and the per-hour and per-second
   running rate. Select **Deploy instance**, accept the Terms of Service in **Before you
   deploy**, and select **Accept and deploy**.

The new instance appears in **VPS Instances** with the status `queue`, then `installing`,
then `running`. Installation usually completes within a few minutes. Full option-by-option
detail and error messages: [Deploying a VPS](/docs/platform/deploy-vps/).

## Connect to your server

- **Console**: open the instance, switch to **Console** and select **Connect to console**
  for a VNC session when the instance is running. The same tab shows the **Default user**
  and **Default password** (or **Fallback password** when SSH keys are installed).
- **SSH**: Linux templates accept `ssh <default user>@<public-ip>` with the root or
  fallback password. The exact command is shown in the Console tab together with the public
  IP.
- **RDP**: when the template supports Remote Desktop, the Console tab shows the IPv4
  address in the RDP row. Connect with the credentials shown in the same tab.

## Secure it next

- Enable two-factor authentication in **Account → Security**.
- Add inbound firewall rules in the instance's **Firewall** tab. VoxiShield protects the
  network, but the ports you expose are your decision.
- Enable Automatic Backups or take a manual snapshot before making large changes.
- Harden the operating system itself: see the SSH and firewall guides on
  [/guides/](/guides/), for example
  [How to Secure SSH on Ubuntu & Debian](/guides/secure-ssh-ubuntu-debian/).
