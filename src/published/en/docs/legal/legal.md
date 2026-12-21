---
image: /assets/images/docs/en/legal/og-image.png
title: "Legal documents & acceptance"
description: "Which documents apply to your account, how a new version reaches you, and what the panel records when you accept one."
date: '2026-11-10'
updated: '2026-12-21'
translationKey: legal
locale: en
status: published
section: docs
group: account
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---

## Which documents apply

Using VoxiHost means accepting four documents:

| Document | Covers |
|---|---|
| Terms of Service | The contract for the service |
| Privacy Policy | What personal data we process and why |
| Service Level Agreement | Availability commitments and compensation |
| Fair Usage Policy | What a shared host may and may not be used for |

A business workspace accepts the Data Processing Agreement (DPA) as well, because
processing company data as a processor needs its own terms. The DPA is prompted for
each business workspace where you are an active member with the **Owner** role, once
per workspace.

Each document carries a version number in the form `YYYY.MM`, the month its
published text changed. The published documents are linked in the footer of every
page on the website.

## Accepting a new version

When a version of an applicable document is published with an effective date, the
panel asks you to accept it before you use the dashboard again:

1. Sign in as usual.
2. If a version is waiting for acceptance, you land on a confirmation page titled
   **Confirmation Required | VoxiHost Panel** instead of the dashboard. The page shows
   an **Action Required** badge, the document title, the text of the version and, for a
   workspace document, the workspace it applies to.
3. Confirm with the document's confirmation button. The button normally reads
   **Confirm and Continue**; a document may set its own label, such as **Accept and
   Continue**. Below the button is the option **Do not wish to accept? Log Out**.
4. The next pending document, if any, is shown; otherwise the dashboard opens and the
   panel works as usual.

A pending acceptance does not suspend a service and does not stop a renewal; it
holds the panel, nothing else. While a document is pending, every dashboard page
redirects to the confirmation page, and tools connected through the API receive HTTP
403 with `Pending acceptance required.` until the acceptance is recorded. Signing out
is exempt, so you can decline by logging out.

Acceptance is idempotent. Submitting the same confirmation again — a double click, a
reload or an outdated page — records nothing twice and answers `Already accepted or
not required.`

## What your acceptance records

For each acceptance the panel stores:

- the document and its version,
- the date and time,
- the workspace, when the document is the DPA,
- your IP address and browser user agent.

The IP address and the browser user agent are stored encrypted. They exist so a dispute
can be answered with the same evidence for both sides: which text, which version,
when.

Accepting a later version never overwrites the record of an earlier one. Each
version is recorded separately, so the history can be read in order.

## How a new version reaches you

We announce a change at least 30 days before it takes effect, so there is time to
read it. Affected customers receive an in-app notification and an e-mail naming the
document and the date it becomes binding.

The version you accept is the version recorded.

## Checking what you accepted

The exact set, with versions and dates, is part of the data export described in
[Profile & preferences](/docs/account/settings/).

## Business documents

An invoice request copies the workspace details stored at that moment, so correct
the legal identity and invoicing address before requesting a document. An invoice
that was already issued is not rewritten: a correction is issued as a separate
document.

## If a document is not readable

The published documents are linked in the site footer. If a link returns a missing
page, tell support which document and version the confirmation page names, instead
of accepting blind, because the version you accept is the version recorded.
