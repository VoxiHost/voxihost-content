---
image: /assets/images/docs/en/voxishield/og-image.png
title: VoxiShield
description: "How VoxiShield's two-layer DDoS protection works, how it relates to your firewall rules, and what to do during an attack."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: voxishield
locale: en
status: published
section: docs
group: security
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---

## What VoxiShield protects

VoxiShield is the network-level protection in front of your instances. It filters malicious
traffic before it reaches your server, so volumetric and protocol attacks do not consume the
instance's bandwidth or CPU.

It is always on. You do not enable it per instance, and nothing needs to be installed inside
your server.

## How the two layers work

VoxiShield is described in the panel as two layers:

- **Layer 1: edge network.** Traffic is inspected and cleaned at the network edge, on the
  PletX edge, before it reaches your instance. This stops large floods that would otherwise
  saturate the link. Edge protection measures this traffic and lets you manage edge filters.
- **Layer 2: node firewall.** The firewall you control from the instance's **Firewall** tab
  runs on the instance's node: inbound rules, outbound control, GeoIP/ASN filters, Threat
  Shield and rate limits.

Layer 1 protects the network. Layer 2 decides which traffic the instance accepts. They
complement each other: edge scrubbing cannot know that only three ports should be open,
and port rules cannot absorb a very large flood.

## Edge protection

The **Edge protection** sub-tab shows Layer 1 for the selected address:

- Three indicators at the top: **Passed traffic**, **Dropped traffic** and **Attacks
  tracked** for the chosen range.
- A **Range** selector with **10M**, **1H**, **1D** and **1W** periods, plus a refresh
  button for edge telemetry.
- A **Passed and dropped** chart over the selected period. If there are not enough samples
  yet, the chart says so.
- **Edge filters**: dedicated Layer 1 filters for known applications and custom ports on
  the address. PletX learns filters from traffic, and you can add your own with **Add
  rule**. Choose **Application** for a known profile or **Custom rule** for a generic TCP
  or UDP port filter; enter one port per filter (1-65535), and add the same port separately
  for TCP and UDP. Custom rules accept optional tuning limits; empty fields use the edge
  defaults.

Removing an edge filter does not block the port. It only drops that filter's dedicated
tuning. Edge filters are separate from the node firewall sections in the same tab.

Traffic stopped at Layer 1 does not appear under **Blocked IPs**. If a legitimate visitor
is dropped at the edge, the cause is an edge filter or the edge's own protection, not your
Layer 2 rules.

## Protection on every service

VoxiShield is included with every service: there is no separate DDoS protection tier to
buy, and every resource class gets the same two layers and the same firewall controls.
Traffic capacity and any optional upgrades are listed on the VoxiShield product page. If you
expect a very large attack, confirm the volume with support before deploying.

## VoxiShield and the instance firewall

VoxiShield does not replace firewall rules. Open ports are still your decision:

- Inbound rules decide which sources and ports reach the instance.
- Global inbound policy sets the default for everything not explicitly allowed.
- Outbound control limits what the instance can send: including the SMTP port 25 block
  that requires KYC verification to lift.

Start from a default-deny posture and allow only the ports you actually serve. See
[Firewall rules](/docs/security/firewall-rules/) and
[Rule reference](/docs/security/firewall-rules/rule-reference/).

## During an attack

1. Confirm the symptom: latency, packet loss or unreachability that affects the instance
   but not the panel.
2. Note the start time, the target IP and the traffic pattern if you can see it (for example
   from your own monitoring).
3. Open a support ticket with those details and the instance name.
4. Do not disable firewall rules in panic. Check **Edge protection** for traffic stopped at
   Layer 1; traffic dropped by Layer 2 appears under **Blocked IPs**, where **Analyze IP
   State** explains the cause.

## False positives

If legitimate users are blocked:

- Check **Edge protection** first for Layer 1 drops: they do not appear under **Blocked
  IPs**.
- For Layer 2, open **Blocked IPs**, enter the IPv4 address and select **Analyze IP
  State**. The **Security policy audit** result shows whether the connection rate limiter,
  GeoIP, ASN or Threat Shield affected it, and lets you release a rate-limit ban with
  **Release now**.
- Review GeoIP and ASN filters: a country or network filter can be too broad.
- Review rate limits; a low threshold can ban normal bursts.
- If the block originates at the edge rather than from your rules, open a ticket with the
  source address and the time window.
