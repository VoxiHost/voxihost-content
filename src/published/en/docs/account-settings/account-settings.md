---
image: /assets/images/docs/en/account-settings/og-image.png
title: "Profile & preferences"
description: "Manage personal details, billing address, company data for invoices, notifications, currency and account data export."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: account-settings
locale: en
status: published
section: docs
group: account
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---

## Personal information

Open **Account** from the top bar. The header shows your avatar, name and email.

The **Profile** tab contains:

- **Avatar**: choose an image.
- **Personal Information**: first and last name, phone number with country picker, and
  date of birth.
- **Billing Address**: address search, street, city, postal code and country.

Date of birth is set once at registration and is read-only; contact support if it is wrong.
First and last name are locked after identity verification. If they need correcting, contact
support rather than creating duplicate details.

The billing address feeds payment confirmations and invoices, so keep it current.

## Company / B2B

Company details are not edited on the profile page. A **Business** workspace keeps its legal
identity on its **Company** tab: legal name, tax ID (NIP, the Polish tax number), invoicing
address and notification e-mail. Open **Workspaces**, select the business workspace and edit
**Company** there; see [Workspaces](/docs/account/workspaces/).

When you add Credits, choose that business workspace in the top-up dialog to request an
invoice instead of a payment confirmation. Keep the details accurate: invoices must match the
tax records.

## Preferences

The **Preferences** tab controls:

- **System Notifications**: alerts about instance status, security updates and critical
  account events.
- **Promotions & Updates**: marketing and product announcements. Turning it on is a double
  opt-in: the panel emails a confirmation link valid for 7 days, and Promotions stay off
  until you open it. Turning it off applies immediately.
- **Billing Currency**: preferred currency (PLN, EUR or USD), set through
  **Preferred Currency**.

Preferred currency changes the prices shown and the currency charged for top-ups; packages are
priced in PLN, EUR and USD. A Credit is still worth 1.00 PLN. Security and billing messages
cannot be switched off entirely.

## GDPR data export

The **Danger** tab contains **Export Account Data** with an **Export** button. The export
requires your password and a security code. The panel downloads a PIN-protected ZIP and emails
you the PIN; use it to open the archive.

Use the export when you need a copy of your account data; it is not a backup of your
servers. Instance data belongs in your own backups.

## Delete account

Open the **Danger** tab in **Account** and find **Delete Account**; select **Delete**. Fresh
accounts with no activity (under 48 hours old and without services, payments, transactions or
tickets) are deleted immediately. Older accounts verify your identity (password and 2FA code
if enabled) and receive a single-use confirmation link by email that expires after 24 hours;
open it to schedule deletion.

Before deleting:

- Cancel or let all services expire.
- Finish or cancel any open refund or withdrawal request.
- Remove members from any shared workspace you own.
- Wait for any open `Data return (B2B)` support request to finish.
- Download invoices and payment confirmations you need and export your account data if you want a copy.

Account data is removed within **30 days** of deletion; invoices and transaction records are
retained as required by law. Unused Credits are service-only and are not paid out.

Accounts not logged in for **36 months** with no active services, no open refund or
withdrawal request and no open data-return request are warned **60 days** in advance in the
panel and by email and then deleted under the Terms; unused Credits are not paid out.
