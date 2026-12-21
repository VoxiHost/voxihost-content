---
image: /assets/images/docs/en/kyc-verification/og-image.png
title: "Identity verification (KYC)"
description: "Verify your identity with DiDit, understand what is stored and deleted, and see which features require verification."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: kyc-verification
locale: en
status: published
section: docs
group: account
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---

## Why verification is required

Identity verification (KYC) is optional for everyday use: browsing, deploying and using
standard services work without it. It unlocks features that carry legal or abuse risk:

- **Outbound SMTP (port 25)**: lifting the port 25 mail block on an instance.
- **Welcome bonus**: the one-off welcome Credits, once per account. The usual route is
  finishing your profile during onboarding or linking a sign-in provider; if that offer was
  not made, verification is the alternative route, subject to eligibility checks.
- **Amnesty**: recovering a suspended service instead of losing it.
- **High-risk services and trials**: anything else that needs a confirmed identity.

Verification also locks your first and last name in the profile, so the identity behind the
account cannot be changed. Your date of birth is set once at registration and is read-only
regardless of verification.

## Start verification with DiDit

1. Open **Account → Verification**.
2. Under **Start verification**, tick both consent boxes: one for identity verification by
   DiDit and processing of your identity document data, and one for biometric face
   matching and liveness checks. Both are required. You can refuse the biometric check and
   ask support for a non-biometric alternative.
3. Select **Continue to DiDit** and follow the DiDit flow: photograph a government ID and
   complete a short selfie and liveness check. You must be 16 or older. The decision usually
   takes under a minute.
4. Return to the panel. The status becomes **Verified** once the decision is approved, or
   **In review** while DiDit finishes the review.

A start counts even if you close the page. An unfinished check expires after 24 hours, and
the account allows two failed checks and four starts in total; the remaining count is shown
as **Attempts left**.

Verification is handled by DiDit, not by VoxiHost support. The panel only receives the
decision and the consent records you give at the start.

## What is stored and what is deleted

DiDit processes your identity document, selfie and liveness check. VoxiHost keeps your legal
name, date of birth, and a consent record with the time, IP address and browser you used.

VoxiHost does not store identity documents, selfies or biometric data. After the decision,
the panel immediately deletes the DiDit profile and session; DiDit keeps nothing after the
decision, and the ID photos and biometric data are deleted.

Account-data retention otherwise follows the Privacy Policy. Do not send identity documents
to support by email; use the Verification tab.

## Verification status and locked fields

The Verification tab shows one of these statuses. The Profile header summarises it as
**KYC Verified**, **KYC Pending** or **Unverified**.

| Status | Meaning | What you can do |
|---|---|---|
| **Verified** | Identity document approved | Use the unlocked features; first and last name are locked |
| **In review** | DiDit is reviewing the submission; usually under a minute | Wait; the panel emails the result. Select **Refresh status** to check again |
| **Unavailable** | Verification is unavailable on this account | Contact support; your cloud services are unaffected |
| **Not verified** | No verification yet, the last check did not pass, or no attempts remain; the line underneath says which | Start verification when attempts remain; if both attempts were used, contact support |

When the status is **In review**, the page says you do not need to do anything and emails the
result when DiDit finishes; **Refresh status** reloads the page. When the status is
**Unavailable**, this can happen when a document was reported lost or stolen or when the
identity is linked to a blocked account; contact support and your cloud services stay
unaffected. When both attempts were used, support can review the submission and reset the
counter if it is justified. In those last two states the **Start verification** card is not
offered.

Once verified, first and last name in the profile cannot be edited (the field says the name
is secured by KYC verification). If they are wrong, contact support instead of creating a
second account. Date of birth remains read-only from registration; contact support if it is
wrong. Phone number and address stay editable.

## Features that require KYC

- **Outbound SMTP (port 25)**: in the instance's **Firewall → Outbound control**, the
  **SMTP mail block (port 25)** keeps outgoing port 25 blocked by default to stop compromised
  instances sending spam. For an unverified account the toggle is disabled and the panel
  says it requires KYC verification; selecting it shows `Unblocking SMTP Port 25 requires
  KYC identity verification.` Once the account shows **Verified**, you can switch the block
  off on the instance. See [Firewall rules](/docs/security/firewall-rules/).
- **Welcome bonus**: the one-off welcome Credits, once per account. The usual route is
  completing your profile during onboarding or linking a sign-in provider; if that did not
  produce the offer, verification is the alternative route. Eligibility checks still apply.
  Claim the offer with **Claim** on the dashboard; the 30-day term starts when you claim.
- **Amnesty**: recover a suspended service instead of losing it.
- **High-risk services and trials**: anything else that needs a confirmed identity.

## Troubleshooting

| Problem | What to do |
|---|---|
| Status stays **In review** | Wait; the panel emails the result. Select **Refresh status**. If it stays in review unusually long, open a ticket |
| Status is **Unavailable** | Contact support; this can happen after a document was reported lost or stolen or when the identity is linked to a blocked account. Cloud services are unaffected |
| **Not verified** with no attempts left | Contact support; they can review the submission and reset the counter if it is justified |
| Last check failed and attempts remain | Select **Start verification** again with a clear, well-lit document photo. Each start counts, even if you close the page |
| Name locked and wrong | Contact support with the correct details and proof |
| Date of birth wrong | Contact support; date of birth is set once at registration |
| Port 25 still blocked after approval | Open the instance's **Firewall → Outbound control** and turn **SMTP mail block (port 25)** off; the toggle stays disabled until the status is **Verified** |
| Welcome bonus not offered | Confirm the status is **Verified**, reload the dashboard and select **Claim** on the offer; eligibility checks still apply |
