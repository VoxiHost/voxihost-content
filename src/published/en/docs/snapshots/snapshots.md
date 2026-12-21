---
image: /assets/images/docs/en/snapshots/og-image.png
title: "Backups & snapshots"
description: "Create, restore and delete instance snapshots, and understand the weekly backups add-on and emergency recovery."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: snapshots
locale: en
status: published
section: docs
group: platform
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---

## How backups work

Backups are managed per instance on the **Backups** tab. There are two self-service
features, plus a support-only emergency copy:

- **Snapshots** are on-demand restore points kept on the instance's own storage. Each one
  uses a purchased snapshot slot and is deleted automatically after **7 days**.
- **Weekly backups** are a separate metered add-on that writes an automatic backup archive
  to VoxiHost's backup infrastructure every week.
- **Emergency recovery** is a daily disaster-recovery copy kept for 2 days and available
  only through support.

A restore always stops the instance and overwrites its current disk with the snapshot.
Backups cover the whole instance, not individual files, and do not replace application-level
exports. Snapshots and weekly backups are available on metered instances; they do not
depend on a separate hourly or monthly plan.

## Snapshot slots and charges

On-demand snapshots require snapshot slots. Slots are sold in bundles of **1**, **3** or
**5**, and there is also an **Off** choice. Each slot costs **1% of the instance price** and
is billed per second, capped at the monthly amount shown in the dialog. One slot holds one
snapshot.

When no slots are active, the **Snapshots** section says **Snapshot slots are off** and
offers **Add snapshot slots**. With slots active, its footer shows **N snapshot slots**,
how many are in use, and **Change slots**. You cannot reduce the slot count below the
number of snapshots currently stored; delete snapshots first.

Adding or changing slots uses a **Choose** / **Review** flow:

- The dialog shows the new monthly total and **Charged now 0.00**; the fee is metered from
  that point, not charged up front.
- Time already served is not credited or refunded when you change the slot count.
- Setting slots to **Off** stops new snapshot billing from that point. Existing snapshots
  stay until they expire; new ones cannot be taken.

## Create a snapshot

1. Open the instance and select **Backups**.
2. In the **Snapshots** section, select **Take snapshot**. The button shows **Creating...**
   while the snapshot is taken and is disabled when all slots are in use.
3. The new row appears with its timestamp, **Ready to restore**, and **Deletes in N days**
   or **Deletes today**.

Taking a snapshot does not stop the instance. Each snapshot consumes one slot and is
automatically deleted 7 days after it is taken.

Every snapshot listed is ready to use: there is no separate pending or verification state,
and **Ready to restore** is shown for all of them.

## Restore a snapshot

1. Use the restore control on the snapshot row (title **Restore snapshot**).
2. Confirm the warning: the instance is stopped and **all current data is overwritten**.
3. The instance moves to `restoring` while the disk is written back. When the restore
   finishes, start the instance again.

Restoring is destructive. If you need data from the current state, take a snapshot first.

## Delete a snapshot

Use the delete control on the snapshot row (title **Delete snapshot**) and confirm.
Deletion is permanent and frees the slot immediately.

## Weekly backups

Weekly backups are a separate metered add-on. When enabled, an automatic backup archive is
written to the backup infrastructure every week. Retention is **4**, **13** or **26 weeks**,
priced at **20%**, **30%** or **50%** of the instance price respectively and billed per
second. Weekly backups do not use snapshot slots and are not listed in the **Snapshots**
section.

When the add-on is off, the section shows **Weekly backups are off** with **Enable weekly
backups**. When it is active, you can select **Change retention** or turn it off. Turning it
off stops future automatic backups, but backups already taken are kept until their retention
period ends; snapshot slots are separate and are not affected.

## Emergency recovery

VoxiHost also keeps a daily disaster-recovery copy for **2 days**, separate from snapshots
and weekly backups. It cannot be enabled or browsed from the dashboard. Open a support
ticket describing what happened; support can restore from it if the situation qualifies.
We reserve the right to decline requests that are not emergencies caused by factors outside
your instance and your control.

## What protects what

| Feature | What it is | Retention | How it is provided |
|---|---|---|---|
| **Snapshots** | On-demand snapshot on the instance's own storage | 7 days | Self-service; 1% of instance price per slot, billed per second |
| **Weekly backups** | Weekly automatic backup archive on backup infrastructure | 4, 13 or 26 weeks | Self-service add-on; 20%, 30% or 50% of instance price |
| **Emergency recovery** | Daily disaster-recovery copy | 2 days | Support only; cannot be enabled or browsed in the dashboard |

Backups protect the instance disk. They do not protect your VoxiHost account, so keep 2FA
enabled and keep separate copies of anything irreplaceable.
