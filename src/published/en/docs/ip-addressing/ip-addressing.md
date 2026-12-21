---
image: /assets/images/docs/en/ip-addressing/og-image.png
title: IP addresses
description: "IPv4 and IPv6 on VoxiHost: included addresses, extra address limits and charges, making an address primary and releasing an address."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: ip-addressing
locale: en
status: published
section: docs
group: platform
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---

## IPv4 and IPv6 on VoxiHost

Each instance receives a primary public IPv4 address, included in the service price. The
first IPv6 address is also included in the service price when IPv6 is present. Additional
addresses are available at deployment and from the instance's **Network** tab, and are
charged per address at the current rate card. Private addresses are a separate feature: see
[Networking](/docs/platform/networking/).

Addresses are assigned to the instance, not to your account.

## Limits and billing

The table below lists what is included and how each address is charged.

| Item | Limit | Charged |
|---|---|---|
| Primary IPv4 | 1 per instance | Included in the service price |
| Extra IPv4 | Up to 5 extras per instance (6 IPv4 total including the primary) | Per address, billed per second |
| First IPv6 | 1 per instance | Included in the service price when IPv6 is present |
| Extra IPv6 | Up to 5 extras beyond the included first address (6 IPv6 total) | Per address, billed per second |
| Private network address | 1 per instance | Included at 1 Gbps; faster speed tiers are charged |

At deployment, the **Extra IPv4 addresses** selector offers 0–5 extras beyond the included
primary. The **Extra IPv6 addresses** selector at **0** adds no IPv6; choosing **1–5** adds
the included first IPv6 address plus that many extra addresses, and only the extras are
charged.

Workspace limits also cap extra IPv4 addresses: by default, **Business** allows 5 extras per
instance and 10 across the workspace, while **Education** allows 5 per instance and 5 across
the workspace. Other workspace types may have different limits; the panel enforces the
limits that apply to the current workspace.

## Adding addresses

Additional addresses can be added at deployment or after deployment:

1. Open the instance and select **Network**.
2. Select **Add an address** and choose **IPv4** or **IPv6**.
3. Review the **New monthly total**, per-hour and per-second rates. The first IPv6 address
   is included when the instance has none; nothing is charged up front and billing for the
   address is per second up to the monthly cap.
4. Confirm the consent checkbox if the addition is paid, then select **Add IPv4 address**
   or **Add IPv6 address**.

The address is allocated and whitelisted immediately. Cloud-init writes one address per
interface, so additional addresses must be configured inside the operating system. Reboot a
running instance to bring a new address up; otherwise it comes up on the next start.

## Releasing addresses

The primary address cannot be released. To remove an extra address, select **Release
address** on its tile and confirm **Release IPv4 address** or **Release IPv6 address**.

- Time already served is not credited.
- The address returns to the pool immediately and cannot be recovered.
- A running instance keeps the address on its interface until you reboot it.

## Making an address primary

The **Network** tab marks the primary address with a **Primary** marker. On an additional
address of the same family, select **Make primary** to promote it; the old primary becomes
an additional address.

The primary address is the default source address for outbound traffic. Change it with care:

- Update DNS records pointing at the old address.
- Update allowlists on remote services.
- Re-check mail configuration if the instance sends email.
- Re-check firewall rules and any service bound to the old address.

## Assigning addresses inside the OS

The panel assigns addresses to the instance; the operating system must still be configured
to use extra addresses. That usually means adding them to the network interface or to the
service configuration, then rebooting so the interface is rebuilt. If you are unsure, follow
your distribution's networking documentation and keep the console open in case a change cuts
your connection.

## When to contact support

- The address pool reports that no address of that family is available on the host.
- An address is missing or stuck on `Pending` after the instance is `running` and has been
  refreshed.
- You believe an address is blocklisted: include the address, the service that reports it
  and the exact message.
- You need an address moved between instances: this is handled by support, not by the panel.
- You need a higher workspace address limit than the one shown in the panel.
