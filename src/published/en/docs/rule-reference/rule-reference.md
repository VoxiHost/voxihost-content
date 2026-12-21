---
image: /assets/images/docs/en/rule-reference/og-image.png
title: Firewall rule reference
description: "Every firewall field explained: match conditions, actions, rate limits, global policies, GeoIP/ASN filters and analyzer results."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: rule-reference
locale: en
status: published
section: docs
group: security
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---

## Rule anatomy

This page is a reference for firewall administrators. If you only want to open a port, start
with [Firewall rules](/docs/security/firewall-rules/).

Every inbound rule has the same parts:

| Part | Required | Purpose |
|---|---|---|
| **Rule Name** | Yes | Human-readable label in the rules table |
| **Description** | No | Why the rule exists: useful months later |
| **Match Expression** | Yes | Conditions that select traffic |
| **Action** | Yes | **Allow** or **Drop** |

Rules are evaluated in the order shown in the table. Use the up and down controls to change
priority. The first matching rule decides the outcome. Traffic that matches nothing falls to
the global default packet policy. You can enable or disable a rule without deleting it, which
is safer than editing it during an incident.

Keep rule names and descriptions short. Limits on one IP address:

- At most **50 inbound rules** and **50 outbound rules**.
- At most **10 conditions** per rule.
- Duplicate rules (same conditions and action) are rejected.

## Match conditions

A match expression joins up to **10 conditions** with **IF / AND / OR**.

| Field | What it matches | Typical use |
|---|---|---|
| **Source IP** | An IPv4 address or CIDR network (mask 0-32) | Allow only your office or VPN range |
| **Protocol** | `tcp`, `udp` or `icmp` | Allow TCP for a web server, UDP for a game |
| **TCP/UDP Port** | A single port from 1 to 65535 | Open 443 or 22 |
| **TCP Flags** | TCP flag combination (SYN, ACK, SYN,ACK, RST, FIN, PSH) | Advanced filtering (for example, SYN handling) |
| **Packet Size** | Packet length from 20 to 65535 bytes | Drop abnormally large or small packets |

Guidance:

- Prefer protocol + port + source. Broad "any source, any port" allows defeat the point.
- Combine conditions with **AND** to narrow. **OR** works only between conditions on the same
  field. To combine different fields, create separate rules.
- Deep packet inspection is not available: rules match addresses, protocols, ports, TCP flags
  and packet size, not payload contents. Payload, hex and regex matching are not offered.
- A port range belongs to a rate limit's **Target Port**, not to an inbound port condition.
- Keep rules small and named. Ten conditions in one rule are hard to review.

The rule builder validates values as you enter them. If a value is rejected, the form states
the accepted format for that field.

## Inbound actions

| Action | Effect |
|---|---|
| **Allow** | Accept the matching traffic |
| **Drop** | Silently discard it |

Prefer **Drop**: the sender learns nothing, which is the correct default for exposed
services.

## Rate limiting fields

Rate limits are defined per target port set:

| Field | Meaning |
|---|---|
| **Limiter Name** | Label shown in the limits list |
| **Description** | Optional internal note explaining the limit |
| **Target Port** | A single port, comma-separated list or range, each 1-65535 |
| **Max Packets** | Packets per window that trigger the limit (1-100,000) |
| **Time Window** | Window length in seconds (1-86,400) |
| **Ban Duration** | How long an offending address stays banned (1-604,800 seconds) |
| **Banned now** | Read-only count of addresses currently banned by the limit |

An address can hold at most **20 limits**, and a limit for the same port or range cannot be
added twice. Limits cannot be edited after creation. Enable, disable or delete them instead.
Limits apply only to traffic permitted by **Allow** rules when the default inbound policy is
**Drop**.

Set the threshold above normal bursts, including legitimate retries and health checks. A
ban that catches real users shows up as blocked legitimate traffic in the analyzer.

## Outbound control

| Control | Effect |
|---|---|
| **SMTP Mail Block (Port 25)** | Blocks outbound port 25 until identity verification is approved |
| **Restrict All Outgoing** | Blocks outbound traffic. Custom outbound rules are inactive while this is off |
| **Outbound Custom Rules** | Per-destination rules with **Allow** or **Drop** actions, managed with **Restrict All Outgoing** on |

Outbound exceptions use a simpler form than inbound rules: an **Exception Name**, optional
**Description**, **Protocol** (TCP, UDP, ICMP or ALL), **Target Port** (a single port from
1 to 65535, disabled for ICMP and ALL) and an optional **Destination IP / CIDR** (leave empty
or enter `any` to allow all destinations). **Add rule** creates **Allow** exceptions. Each
existing rule can be enabled, disabled or deleted, and the table shows its **Allow** or
**Drop** action. They are not built with the inbound condition editor.

## Global inbound fields

| Setting | Meaning | Default / safe starting point |
|---|---|---|
| **Default Packet Policy** | Outcome for traffic that matches no rule | Default **Accept**. Set **Drop** for a hardened posture |
| **GeoIP Country Filter** | Allow or block whole countries, up to 260 | Off until you have a reason |
| **ASN Network Filter** | Allow or block networks by ASN, up to 500 | Off. Use for known abusive hosting ranges |
| **Threat Shield** | Reputation-based blocking of known bad sources | Off by default. Enable only the categories you want |
| **Packet Rate Limiting** | Per-source-IP packet-per-second ceiling | Off by default. Set it above your normal peak if you need it |

Threat Shield categories are **Tor & Open Proxies**, **High Abuse IPs**, **Anonymous VPNs**,
**Risky IPs & IoT Nodes** and **Security Scanners**. Packet rate limiting presets are
**Relaxed** (2000 PPS), **Standard** (1000 PPS), **Strict** (300 PPS), **Paranoid** (50 PPS)
and **Custom** (1-10,000 PPS), enforced per source IP.

Enabling a country or ASN block affects every visitor from that network, including your
own monitoring or partners. Check the result in the **Blocked IPs** analyzer after any
change.

## Precedence and defaults

1. Layer 1 edge protection runs first. Its drops are shown under **Edge protection**, not in
   the **Blocked IPs** analyzer.
2. Inbound rules are checked in table order. The first match wins.
3. If no rule matches, the **Default Packet Policy** decides.
4. Rate limits apply to traffic permitted by **Allow** rules when the default inbound policy
   is **Drop**, and can ban an address even when a rule allows it.
5. Outbound control is separate from inbound rules.
6. GeoIP, ASN, Threat Shield and packet rate limiting are applied by the platform around
   your rules, so a packet can be dropped before reaching an allow rule.

## Firewall Block Analyzer

Enter an IPv4 address and select **Analyze IP State**. The analyzer accepts IPv4 addresses
only and checks the four Layer 2 filter layers. Its results appear in the **Security Policy
Audit** panel:

| Output | Meaning |
|---|---|
| **Connection rate limiter** | A rate limiter banned the address. It shows the target port and expiry, with **Release now** to unban it |
| **GeoIP country filter** | The country is permitted or blocked under the active policy |
| **ASN filter** | The network is permitted or blocked under the active policy |
| **Threat Shield** | The address matches an enabled threat category, or has none |

Use it before opening a ticket. If none of these explains the block, check **Edge protection**
for a Layer 1 drop and open a ticket with the address and the time you tested.

## Security Policy Audit

**Security policy audit** is the results panel of the same **Analyze IP State** action, not a
separate tool. For one address it shows an overall **BLOCKED** or **ALLOWED** verdict with the
address origin and ASN, then the per-layer breakdown for the connection rate limiter, GeoIP,
Threat Shield and ASN. Use it to confirm why a specific visitor is affected, not as a
configuration scan.
