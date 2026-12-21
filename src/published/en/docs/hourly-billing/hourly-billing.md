---
image: /assets/images/docs/en/hourly-billing/og-image.png
title: Hourly billing
description: "How metered (hourly) VPS instances are billed per second against a monthly cap, what happens when Credits run out, and which add-ons hourly instances support."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: hourly-billing
locale: en
status: published
section: docs
group: billing
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---

## What hourly billing is

Hourly instances are prepaid and metered: you configure processors, memory, storage, classes,
bandwidth and add-ons, and pay for the time the instance runs. The deploy form shows a
**Monthly cap** — the ceiling for the configuration — with **Credits per hour**, **Per hour
running**, **Per second running** and **If stopped** estimates. The footer shows **Monthly
total**, and the summary notes **Billed per second, never above the monthly cap.** Billing
starts when the instance boots.

Hourly billing suits short-lived workloads, testing and projects that stay idle for long
periods and can be stopped. Stopping releases CPU and memory; the disk and any public addresses
remain billable.

## How charges accrue

- The rate is based on the resources and add-ons you chose; charges are drawn from the Credit
  balance of the workspace that owns the instance.
- Usage is charged per second while the instance runs. The **Monthly cap** is a ceiling on the
  charge for that configuration for the month, not a prepayment or a fixed charge.
- Each running instance has its own meter. Deleting an instance ends its meter once the
  deletion completes; there is no dormant hourly instance left behind.
- The **If stopped** estimate shows what remains billable while the instance is off: its disk
  and billable public addresses. CPU and memory are not charged while it is stopped.
- The primary IPv4 address and the first IPv6 address are included. Additional public
  addresses are billed per second, capped monthly at the rates shown in the panel.

Resources can be changed after deployment without redeploying; see
[Resizing and add-ons](#resizing-and-add-ons). Disk can only grow, never shrink.

## Resizing and add-ons

A metered instance can be reshaped after deployment from **Overview** → **Shape configuration**
→ **Resize**. The instance must be stopped before the new shape is applied; a resize cannot run
on a live or suspended VM. You can change CPU, memory, CPU and memory classes, disk growth,
disk performance and public bandwidth. Disk can only grow. Changed resources are priced at the
current rate card when the new shape is applied and the monthly cap is recalculated; unchanged
resources keep their locked rate. The page shows the old and new shape before you apply it.

Hourly instances support self-service add-ons from the instance tabs:

- **Backups**: snapshots on demand with **Take snapshot** and bought snapshot slots, kept for
  the slot retention (7 days by default) and billed per second up to a monthly cap. **Weekly
  backups** are a separate weekly archive with 4, 13 or 26 weeks of retention and do not use a
  snapshot slot.
- **Network**: **Enable private network** adds a private interface with the included base
  speed; higher private speeds are available through **Change speed**, are prorated when
  enabled or changed and are billed per second, capped monthly. Private traffic stays inside the
  zone and is not billed as egress.
- **Public addresses**: **Add address** buys extra IPv4 or IPv6 addresses per family, billed
  per second and capped monthly; **Change address** re-points an address and **Release address**
  returns it. The primary IPv4 and first IPv6 are included as described above.

## Balance, suspension and deletion

There is no **Auto-Renew**, **Next Renewal**, **Extend Instance** or **Billing Scheme** on an
hourly instance. It has no fixed renewal date or prepaid expiry: it keeps running while the
workspace balance covers its usage, up to the monthly cap.

- Low-balance emails are sent when the projected balance falls to **3 days** of runway, then
  again at **1 day**. The threshold is remembered per workspace wallet, so a partial top-up does
  not repeat an email already sent.
- If the balance cannot cover a charging segment, the first shortfall gives the instance a
  **48-hour grace** period once per service, during which it keeps running while you top up.
- If a shortfall occurs after that grace has been used, the instance is suspended. A suspended
  instance stops serving traffic. Top up the workspace that owns it and start it again from the
  instance **Overview**; if it stays suspended, open a support ticket.
- A suspended instance is kept for **7 days** and then deleted together with its data.

To stop paying for an hourly instance, delete it from **Danger Zone** with **Delete** (or
**Delete instance** on the delete page). Deleting requires the instance to be stopped and not
reinstalling; you confirm by typing the instance name and selecting **Delete instance**. The
disk, addresses and instance slot are released when the deletion completes, and the metered
copy notes that billing stops then, with no unused paid period to credit. Deletion is permanent:
take any backup, snapshot or export you need elsewhere first.

## Switching billing models

A metered (hourly) instance uses the metered billing model only. It has no **Billing Scheme**
action and no prepaid cycle to change: use **Resize** and the add-ons above to change resources,
or deploy a separate instance with the configuration you need.
