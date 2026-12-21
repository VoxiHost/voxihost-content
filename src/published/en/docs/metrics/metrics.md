---
image: /assets/images/docs/en/metrics/og-image.png
title: "Metrics & monitoring"
description: "Read CPU, memory, disk, network and uptime charts for an instance across every time range the panel offers."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: metrics
locale: en
status: published
section: docs
group: platform
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---

## Time ranges

The **Metrics** tab has a **Range** control with five buttons: **1H**, **24H**, **48H**, **7D**
and **30D**. The selected range is shown as **Live (1H)**, **24 hours**, **48 hours**, **7 days**
or **30 days**.

| Button | Selected label | Use it for |
|---|---|---|
| **1H** | **Live (1H)** | Watching the effect of a change right now |
| **24H** | **24 hours** | Daily patterns and recent incidents |
| **48H** | **48 hours** | Comparing today with yesterday |
| **7D** | **7 days** | Weekly load patterns |
| **30D** | **30 days** | Capacity planning and long-term trends |

The live view carries the note **Live samples, refreshed every 10 seconds.** and refreshes as it
runs. Longer ranges carry **Stored samples for the last …** and are drawn from history. Stored
history is kept for at most **30 days** and the panel has no export.

## Summary cards and metric groups

The tab shows two KPI cards:

- **Uptime** — total uptime over the selected range, with **% up over this range** showing the
  availability percentage (the share of the range the instance was running; 0 while it is fully
  stopped).
- **Disk space** — an estimate such as **~12 days left** or **over 10 years**, based on the last
  7 days of disk usage growth. It shows a dash when the estimate is unavailable.

Below the cards:

- **Resources**: **CPU usage**, **Memory usage**, **Disk space** (used and total capacity) and
  **Disk I/O** (read and write).
- **Network**: **Public network** (traffic in and out), **Public packets** (packet rates),
  **Private network** and **Private packets**. The two private charts appear only when the
  instance has a private address; they measure traffic between your own instances inside the
  zone, which stays there and is not billed.

Live values and legends appear for the live range; longer ranges draw the stored series. Charts
draw through gaps between samples instead of marking them separately, so use the **Uptime**
availability percentage to judge downtime rather than the line alone.

## Data sources and qemu-guest-agent

Most metrics — CPU, memory, network, disk I/O and uptime/availability — are collected by
VoxiHost at the Proxmox host level and need nothing installed inside the instance. **Disk
space** usage and total are different: they are read from **qemu-guest-agent** inside the
instance (including filesystem mounts). Keep `qemu-guest-agent` installed and running in the
instance for disk space readings; without it, the disk space series and estimate are not
reported. Disk I/O counters still come from the host.

The panel measures the instance, not your application. It cannot show per-process usage,
request latency, query times or business metrics. When an instance is stopped or suspended, live
updates pause and the tab shows **Live metrics are paused while the instance is stopped or
suspended.**; stored history remains available. An instance still being provisioned shows
**Metrics begin after provisioning finishes.** Other messages include **No samples yet for this
range.**, **Metrics are temporarily unavailable.**, **Some metrics are temporarily unavailable.**,
**Could not load live metrics.** and **Could not load metrics history.**

## Limits and next steps

- There is no alerting in the panel. If you need notifications, run a monitoring service on the
  instance or outside it; [/guides/](/guides/) covers options such as Netdata and Uptime Kuma.
- There is no metrics export; history is kept for **30 days**, so save anything older yourself.
- For firewall and network-level events, use the Firewall tab and the
  [Firewall rules](/docs/security/firewall-rules/) documentation. For host-level incidents,
  open a support ticket with the time window and the chart range you were looking at.
