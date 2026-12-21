---
image: /assets/images/docs/en/support-tickets/og-image.png
title: Support tickets
description: "Contact VoxiHost support: create a ticket, choose department and priority, reply with attachments, and follow its status."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: support-tickets
locale: en
status: published
section: docs
group: account
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---

## Support hours

The team is available **12:00-20:00 CET**, with best-effort support 24/7. Tickets are the
supported channel for account, billing and technical issues; include enough detail to avoid
a round trip.

Workspace roles control access: viewing the Support page needs `support.view`, opening a
ticket needs `support.create`, and replying needs `support.reply`.

## Create a ticket

1. Open **Support** in the sidebar.
2. Select **Open New Ticket**.
3. Choose a **Topic**: Technical support, Billing & payments, Account & security, Sales,
   Legal & privacy, or Something else.
4. If you chose **Legal & privacy**, choose a **Request type**: Complaint (reklamacja),
   Automated decision explanation, Privacy / DPA request, DPA signed copy, DPA audit request,
   Subprocessor objection, Data return before deletion (B2B), or Amnesty data deletion
   request. Formal requests follow their statutory deadline.
5. Optionally choose a **Service**. The picker lists your services or **Not service-specific**.
6. Choose a **Priority**: Low, Medium, High or Emergency. Use Emergency only for outages or
   security incidents.
7. Enter a **Subject** (5-255 characters) and a **Message** (10-20,000 characters).
8. Select **Submit Ticket**.

The ticket gets a number in the form `VX-XXXXXX` and appears under **Active**; open it from
the list. You can open two tickets per five minutes. The create form has no attachment field:
attach files when replying from the ticket page.

## Ticket statuses

| Status | Meaning | Who acts next |
|---|---|---|
| **Open** | New ticket, no reply yet | Support |
| **Customer-Reply** | You replied and support has not answered yet | Support |
| **Answered** | Support answered | You |
| **Closed** | The ticket is finished and read-only for you | Open a new ticket, or wait for a reply from support |

A closed ticket is read-only for the customer, but staff can still reply to it, which reopens
it as **Answered**. The sidebar badge counts tickets that need your attention; tickets can
also be rated after closing.

## Reply and attachments

Open the ticket to see the conversation timeline. Type in the reply box and select send;
**Enter** sends the message and **Shift+Enter** starts a new line. Replies have a 3-second
cooldown. Use the paperclip to attach screenshots or logs.

Attachments are accepted on the reply page only, not in the create form. Limits:

- Up to **5 files per message**, **5 MB each**, and **256 MB** of attachments per account.
- Allowed types: images (jpg, jpeg, png, gif, webp, bmp), documents (pdf, txt, log, md, csv,
  json, xml, yaml, yml), configs and diagnostics (conf, cfg, ini, sql, pcap) and archives
  (zip, gz, tgz, tar, 7z, rar).
- Executables, scripts, HTML and SVG files are rejected.

Attachments should be relevant and free of secrets. Never attach identity documents,
passwords, API keys or full card numbers; support will ask through a secure channel if it
needs them.

## Response deadlines and rating

The first staff reply stops the response clock and is stamped as the ticket's first response.
Deadlines:

- **48 hours** for the first response by default.
- **Complaint**: 14 days for consumers, 30 days for business accounts.
- **Automated decision explanation**: 14 days.
- **Privacy / DPA request**, **DPA signed copy**, **DPA audit request**,
  **Subprocessor objection**, **Data return before deletion (B2B)** and **Amnesty data
  deletion request**: 30 days.

After a ticket is closed you can rate the experience once as **good**, **neutral** or **bad**
through the feedback link or the confirmation prompt on the Support page. A rating cannot be
changed once submitted.

## Close a ticket and download the transcript

- **Close Ticket** ends the thread; it is shown while the ticket is not **Closed**. A closed
  ticket becomes read-only for you.
- **Download Transcript** saves the full conversation for your records. It appears once the
  ticket is **Closed**.

If the issue returns, open a new ticket and reference the old number.

## What to include

Good tickets get faster answers. Include:

- The instance name and public IP, or the account email.
- The exact error message or status text.
- When the problem started and whether anything changed at that time.
- Which browser or client you used, if the panel itself misbehaves.
- Relevant screenshots or log excerpts.

For billing issues, add the transaction date, amount and document number. For firewall
issues, state the source address and whether **Analyze IP State** under **Blocked IPs** shows
a cause.
