---
image: /assets/images/docs/en/firewall-rules/og-image.png
title: Firewall rules
description: "Control inbound, outbound and global firewall behaviour on an instance, with rate limits, GeoIP filters and the block analyzer."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: firewall-rules
locale: en
status: published
section: docs
group: security
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---

## Before you start

Know which ports your application needs. Everything else can stay closed. Lifting the port 25
mail block requires identity verification.

## Open the Firewall tab

Open the instance and select **Firewall**. The tab controls the instance firewall through the
firewall service. A **Target IP** selector at the top chooses which public IPv4 address the
rules apply to: an instance with extra IPv4 addresses keeps a separate ruleset per address.

Sub-tabs:

- **Overview**: onboarding guidance and the two-layer explanation.
- **Edge protection**: Layer 1 telemetry and dedicated edge filters.
- **Inbound rules**: what the instance accepts.
- **Outbound control**: what the instance may send.
- **Blocked IPs**: per-IP analyzer and security policy audit.
- **Global inbound**: default policy, GeoIP, ASN, Threat Shield and packet rate limiting.

## Firewall service unavailable

If the firewall settings cannot be loaded, the tab shows **Firewall settings could not be
loaded.** with a **Retry settings** button.

If the settings load but the agent or metrics check fails, the tab shows **VoxiShield
connection failure**. The firewall agent on the node is unreachable, settings are read-only,
and existing rules and limits keep running. Wait and reload. If the failure persists for
more than 15 minutes, contact support with the instance name and the time you first saw it.

If the agent goes offline while you save a change, the change is rejected and rolled back so
the panel and the node do not diverge. Saved rules stay active and are not lost.

## Edge protection

**Edge protection** shows Layer 1 for the selected address: **Passed traffic**, **Dropped
traffic** and **Attacks tracked** for the chosen range, a **Passed and dropped** chart, and a
**Range** selector with **10M**, **1H**, **1D** and **1W** periods.

**Edge filters** lists dedicated Layer 1 filters for known applications and custom ports.
**Add rule** creates an **Application** or **Custom rule** filter for TCP or UDP. Enter one
port per filter (1-65535), and add the same port separately for TCP and UDP. Custom rules
accept optional tuning limits. Removing a filter does not block the port. It only drops that
filter's dedicated tuning. Edge filters are separate from the node firewall sections in this
tab, and traffic dropped at the edge does not appear under **Blocked IPs**.

## Inbound rules

**Inbound** traffic comes to your server, and **outbound** traffic leaves it. Rules are processed
in priority order from top to bottom, and you can move a rule up or down. Each row has an
enable/disable toggle, edit and delete actions, and shows live hit information.

To add a rule:

1. Select **Add rule**.
2. Enter a **Rule Name** and an optional **Description**. Keep both short.
3. Build the **Match Expression**: see below.
4. Choose the action: **Allow** or **Drop**.
5. Save. The panel confirms the rule was pushed to VoxiShield.

An address can hold at most **50 inbound rules** (and 50 outbound rules). Duplicate rules are
rejected, so an identical rule with the same conditions and action cannot be added twice.

### Match expression

A rule is one or more conditions joined by **IF / AND / OR**. Available fields are source IP,
protocol, TCP/UDP port, TCP flags and packet size. Deep packet inspection is not available.
You can add up to **10 conditions** per rule.

The builder validates values as you enter them: protocol is `tcp`, `udp` or `icmp`. The
TCP/UDP port is a single port from 1 to 65535, packet size is 20-65535 bytes, and an address
is an IPv4 address or CIDR with a mask from 0 to 32. **OR** works only between conditions on
the same field. To combine different fields, create separate rules.

Start with the specific traffic you need (`protocol` + `port` + `source`) and allow it,
then make the default policy deny everything else. Rules that allow "any source" on
sensitive ports are the usual cause of abuse reports.

### Rate limiting

The **Rate limiting** section adds per-port limits with the **Add limit** button:

- **Limiter Name** and an optional **Description**.
- **Target Port**: a single port, a comma-separated list, or a range (1-65535).
- **Max Packets** (1-100,000) per **Time Window** (1-86,400 seconds), and **Ban Duration**
  (1-604,800 seconds).
- The list shows each limit's threshold, ban duration and how many addresses are currently
  banned by it.

Limits can be enabled, disabled or deleted, but not edited after creation. An address can
hold at most **20 limits**, and a limit for the same port or range cannot be added twice.
Limits apply only to traffic permitted by Allow rules when the default inbound policy is
Drop.

Rate limits protect against brute force and request floods. Set thresholds above normal
bursts: a limit that is too low bans legitimate users.

Every field, action and default is described in
[Rule reference](/docs/security/firewall-rules/rule-reference/).

## Outbound control

Outbound rules govern traffic leaving the instance:

- **SMTP mail block (port 25)**: port 25 is blocked by default to prevent spam. Lifting
  the block requires identity verification. The panel reports that unblocking needs **KYC
  identity verification**. See [Verification (KYC)](/docs/account/verification/).
- **Restrict all outgoing**: blocks all outbound traffic. Custom outbound rules are inactive
  while this is off.
- **Outbound custom rules**: with **Restrict all outgoing** on, **Add rule** creates **Allow**
  exceptions. The table supports both **Allow** and **Drop** actions and lets you toggle or
  delete each rule.

The exception form asks for an **Exception Name**, an optional **Description**, a **Protocol**
(TCP, UDP, ICMP or ALL), a **Target Port** (single port 1-65535, disabled for ICMP and ALL)
and an optional **Destination IP / CIDR**. Leave the destination empty or enter `any` to
allow all destinations.

If your application cannot send mail, check port 25 first. Relays on submission ports
(587/465) are unaffected by this block.

## Blocked IPs

The **Blocked IPs** sub-tab has one analyzer. Enter an IPv4 address and select **Analyze IP
State**. The results panel, **Security policy audit**, shows whether the address is
**BLOCKED** or **ALLOWED** and breaks down the four Layer 2 filter layers:

- **Connection rate limiter**: an active ban, its target port and expiry, with **Release now**
  to unban the address.
- **GeoIP country filter**: whether the country is permitted or blocked under the active
  policy.
- **Threat Shield**: whether the address matches an enabled threat category.
- **ASN filter**: whether the network is permitted or blocked under the active policy.

The analyzer accepts IPv4 addresses only and checks Layer 2. Traffic dropped at Layer 1 is
shown in **Edge protection**, not here.

Use the analyzer before contacting support about a blocked customer or partner.

## Global inbound

Global settings apply to the whole address:

- **Default packet policy**: what happens to traffic that matches no rule. The default is
  **Accept**. Set **Drop** for a hardened posture.
- **GeoIP country filter**: allow or block by country, up to 260 countries.
- **ASN network filter**: allow or block visitors by the network that owns their address
  (their internet provider or hosting company), up to 500 networks.
- **Threat Shield**: reputation-based filtering, off by default. Its categories are Tor &
  Open Proxies, High Abuse IPs, Anonymous VPNs, Risky IPs & IoT Nodes and Security Scanners.
- **Packet rate limiting**: a per-source-IP packet-rate ceiling, off by default. Presets are
  **Relaxed** (2000 PPS), **Standard** (1000 PPS), **Strict** (300 PPS) and **Paranoid**
  (50 PPS). **Custom** accepts 1-10,000 PPS.

Country and ASN filters are powerful and blunt: blocking a country blocks legitimate users
and crawlers from it. Enable them only with a clear reason and check the result in the
**Blocked IPs** analyzer afterwards.
