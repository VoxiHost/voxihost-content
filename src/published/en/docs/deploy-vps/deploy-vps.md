---
image: /assets/images/docs/en/deploy-vps/og-image.png
title: Deploying a VPS
description: "Every VPS deploy option explained - region and zone, shape and classes, operating system, access, add-ons and errors."
date: '2026-10-27'
updated: '2026-12-30'
translationKey: deploy-vps
locale: en
status: published
section: docs
group: platform
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---

## Before you deploy

VoxiHost VPS instances are metered: you are billed per second, never above the monthly cap
shown in the deploy form. Nothing is charged up front. The form reserves a **1-hour hold**
from your Credit balance while the instance is created. If the balance is short, it shows
**Short X Credits** and offers **Add Credits**. The order is refused if the balance cannot
cover the hold.

You need enough Credits for that hold, a password manager, and optionally an SSH client.
The browser console works without one.

Stopping an instance does not stop all billing: the disk and public IPv4 address continue to
be charged while it is stopped. Deleting the instance ends its billing.

## Start, shape and classes

The deploy wizard runs through **Start**, **Size**, **Shape**, **Image and access**,
**Placement**, **Add-ons** and **Review**. You can start from a ready-made plan
(**Cost-Optimized**, **Regular Performance** or **Dedicated**) or set the shape
yourself.

Every shape has a CPU class and a RAM class:

- **Cost-Optimized** guarantees 25% of memory and pooled CPU. It is reclaimed first when the
  host needs room, with two minutes' notice.
- **Regular Performance** guarantees 50% of memory and keeps its CPU share. It is never
  reclaimed.
- **Dedicated** guarantees 100% of memory and a dedicated core. It is never reclaimed.

Disk performance is chosen separately: **Standard** is included, while **High** and
**Extreme** are charged upgrades. Every disk includes **1 GB swap** inside the allocated
size, so a 40 GB disk shows 40 GB in total with 1 GB used for swap. Swap is not billed
separately. The price is fixed at deployment, but the shape is not: CPU, memory,
bandwidth, classes and add-ons can be changed afterwards. Disk can only grow, never
shrink.

## Region and Zone

Pick a **Region** first, then a **Zone** inside it. A zone is where the instance physically
runs. The panel also uses it for capacity and for private networking.

- Zones and locations without capacity are greyed out or locked with an explanation.
- If the selected zone runs out of room for the chosen shape, the form reports that there
  is no capacity left instead of accepting the order.
- Regions and zones are added over time. The form is the authoritative list: this page
  deliberately does not freeze names that change.

## Operating system and access

Choose an OS family and then a **Version** from the active templates. The template list is
global and available in every zone. The panel is authoritative as versions are added and
retired.

The deploy form lets you set a root password or install existing SSH keys from your account.
SSH keys are written to the default user's `authorized_keys` at first boot. The root
password remains the fallback credential. If you use SSH keys, select at least one before
continuing.

Windows templates have extra rules:

- A Windows deployment starts with a **180-day evaluation**. VoxiHost does not sell or
  include Windows licences. Activate or extend the licence with Microsoft or your reseller.
- The shape must use the **Dedicated** CPU and RAM classes, with at least **2 vCPU**,
  **8 GiB RAM** and **100 GB disk**.
- SSH keys are disabled for Windows images. Set the root password and use the console or
  RDP instead.

See [Operating systems](/docs/platform/operating-systems/) for reinstallation and Windows
licensing details.

## Hostname and password

- **Hostname**: 3 to 63 characters using lowercase letters, numbers and hyphens. It must
  start and end with a letter or number. The name must be unique within your workspace. It
  becomes the instance name in the panel and the default system hostname. There is no random
  generator. Choose a name you will recognise. When deploying several instances, the
  hostname is used as a prefix and instances are numbered `-01`, `-02`, and so on, so keep it
  to 60 characters or fewer in that case.
- **Root Password**: at least 12 characters with uppercase and lowercase letters, a number
  and a symbol, and it must not appear in known breach data. The form shows a strength
  indicator and can generate a strong password. Copy it before deploying. The same
  credentials are stored in **Instance credentials** on the Console tab afterwards.

Use a password manager. A weak root password is the most common way an unmanaged server gets
compromised.

## Add-ons

Add-ons are ordered at deployment and can be changed later on the instance.

| Add-on | What you get | Billing |
|---|---|---|
| **Private network** | A private address on the zone's internal network. **1 Gbps** is included | Free to enable. **2.5 Gbps** and **10 Gbps** speed tiers are charged |
| **Extra IPv4 addresses** | Up to 5 additional public IPv4 addresses beyond the included primary IPv4 | Charged per address |
| **Extra IPv6 addresses** | At deploy, **0** adds no IPv6. Choosing **1–5** adds the included first IPv6 plus that many extra addresses | First IPv6 included. Extra addresses charged |
| **Snapshots** | On-demand snapshot slots in bundles of 1, 3 or 5. Each slot holds one snapshot for 7 days | 1% of the instance price per slot, billed per second |
| **Weekly backups** | Automatic weekly backup with **4**, **13** or **26-week** retention | 20%, 30% or 50% of the instance price |
| **Virtual TPM 2.0** | Virtual TPM state for the guest | Included |

All add-ons are metered and billed per second. The review shows the resulting monthly cap.
Private networking, extra addresses, snapshot slots and weekly backups can all be managed
after deployment from the instance's **Network** and **Backups** tabs. See
[IP addresses](/docs/platform/networking/ip-addressing/),
[Networking](/docs/platform/networking/) and
[Backups & snapshots](/docs/platform/client-panel/snapshots/).

## Review and deploy

The **Review** step lists the shape, image and access, placement, add-ons and the billing
figures:

- **Monthly cap**: the most a full month can cost.
- **Per hour running** and **Per second running**: the actual metered rate.
- **If stopped**: the continuing disk and IPv4 charge.

The panel reminds you that billing is per second and never exceeds the monthly cap. The
balance box shows the **1-hour hold**. Resolve any shortfall with **Add Credits** before
continuing.

Select **Deploy instance** and, in the **Before you deploy** dialog, accept the Terms of
Service checkbox. Select **Accept and deploy** to submit. The button changes to
**Deploying...** while the request runs. There is no promo code field in the deploy wizard.

## After deployment

Successful deployments return you to **VPS Instances**. The new instance starts as `queue`,
moves to `installing`, and finally to `running`. The list refreshes automatically. You can
open it immediately and watch its state.

If the instance stays in `queue` or ends in `error`, open a support ticket with the instance
name, zone and the status you see.

## Deploy errors

| Message or state | Meaning | What to do |
|---|---|---|
| Insufficient balance | Your Credits do not cover the 1-hour hold | Add Credits, then try again |
| Duplicate hostname | Another instance in your workspace already uses that name | Choose a unique hostname |
| Workspace or resource limit | The shape or quantity exceeds the limit for your workspace | Reduce the shape or quantity, or contact support about your limit |
| No capacity | The chosen shape cannot be placed in the selected zone | Choose another zone or region |
| Invalid hostname / password | The hostname format or password does not meet the rules | Use a valid hostname and a 12+ character password with mixed case, a number and a symbol, not found in breach data |
| Windows Server needs Dedicated classes | The image requires Dedicated CPU and RAM, 2 vCPU, 8 GiB RAM and 100 GB disk | Adjust the shape or choose another image |
| Invalid operating system or option | The template is unavailable or the option is not supported for that image (for example SSH keys on Windows) | Choose another image or access method |
| Pricing is temporarily unavailable | The rate card could not be read | Try again shortly |
