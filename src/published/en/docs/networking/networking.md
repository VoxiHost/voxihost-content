---
image: /assets/images/docs/en/networking/og-image.png
title: Networking
description: "Public and private networking on a VPS: primary IPv4 and included IPv6, private network enablement and speed changes."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: networking
locale: en
status: published
section: docs
group: platform
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---

## Public addresses

Every instance receives a public IPv4 address, marked **Primary** and shown in the instance
header and on the **Network** tab. The tab summarises **Public addresses**, **Private
network** status, and **Reachable**, which counts the other instances on this private network
that the instance can reach.

- Select an address to copy it.
- The primary address is marked **Primary**; it is included in the service price and cannot
  be released.
- Additional addresses have **Make primary** and a **Release address** action.
- A newly deployed instance whose address has not finished assigning can show `Pending`.

Changing the primary address affects outbound traffic and anything that relies on the
source IP, including DNS records and remote allowlists. Update those records after the
switch, and check the instance's own network configuration.

## Adding and releasing public addresses

Additional IPv4 and IPv6 addresses are self-service. At deployment you can request extra
addresses; after deployment, open the instance's **Network** tab and use the **Add an
address** tile.

1. Select **Add an address** and choose **IPv4** or **IPv6**.
2. Review the **New monthly total** and the per-hour and per-second rates. The first IPv6
   address on an instance that has none is included; IPv4 additions and further IPv6
   addresses are charged. Nothing is charged up front.
3. Confirm the consent checkbox and select **Add IPv4 address** or **Add IPv6 address**.

A new address is allocated and whitelisted immediately. Cloud-init writes one address per
interface, so configure additional addresses inside the guest. If the instance is running,
reboot it to bring the new address up; otherwise it comes up on the next start.

To remove an additional address, choose **Release address** on its tile, review the warning,
and confirm **Release IPv4 address** or **Release IPv6 address**:

- Time already served is not credited.
- The address returns to the pool immediately and cannot be recovered.
- A running instance keeps the address on its interface until you reboot it.
- The primary address cannot be released.

Address changes can re-price the instance at the current rate card; the sheet shows the new
monthly total before you confirm. For limits and per-address charges, see
[IP addresses](/docs/platform/networking/ip-addressing/).

## Private networking

A private network gives the instance an address on the zone's internal network, without
exposing it publicly. Only your instances in the same zone can reach it; traffic is switched
on the host and never leaves the datacenter. The Private network add-on itself is free, with
**1 Gbps** included; **2.5 Gbps** and **10 Gbps** speed tiers are charged.

If private networking is off (**Not enabled.**):

1. Open the instance and select **Network**.
2. Select **Enable private network**.
3. Choose the private **Address** ending and the **Speed**, review the new monthly total and
   any pro-rata charge, then confirm.
4. Reboot the instance when prompted to bring the private interface up.

If it is on, the tab shows the private address with a copy control, the **On this network**
member list, and **Change address**, **Change speed** and **Disable private network**:

- **Change address** opens **Change private address**. Select **Move private address** to
  pick a new address ending; the network, VLAN and speed stay the same, and the change takes
  effect on the next boot (reboot required).
- **Change speed** opens **Change private network speed**, where you can move between
  **1 Gbps**, **2.5 Gbps** and **10 Gbps**. The sheet shows the new monthly total and any
  charge or credit before you confirm.
- **Disable private network** removes the private interface from the instance.

Everything on the same private network can reach everything else. The firewall and threat
shield cover public addresses only, so restrict access between private instances inside the
guests.

## Locations and network tests

Instances run in a chosen region and zone; the zone is where the hardware sits and where
private networks are shared. To test latency from your location, use the Looking Glass tools
on the website. VoxiHost operates AS211011, its autonomous system number, the network
identity used when troubleshooting routing with your ISP or a remote service.

## When networking looks wrong

- **Address still `Pending`**: wait for the instance to reach `running`, then refresh. If it
  stays pending, open a support ticket with the instance name and zone.
- **Instance unreachable**: verify the firewall and threat shield allow the port, then use
  the console.
- **New address not working**: configure it inside the operating system, then reboot the
  instance so the interface picks it up.
- **Private network not visible**: confirm both instances are in the same zone and that
  private networking is enabled on both. Reboot after enabling if the panel asked you to.
- **Private traffic blocked**: remember the firewall and threat shield do not cover private
  addresses; check the guest's own firewall and services.
- **Routing oddities**: include the source and destination addresses, timestamps and
  `traceroute` output in a support ticket.
