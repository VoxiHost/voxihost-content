---
image: /assets/images/docs/en/operating-systems/og-image.png
title: Operating systems
description: "Available OS templates, the Windows 180-day evaluation, reinstalling an instance and what running an unmanaged VPS actually means."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: operating-systems
locale: en
status: published
section: docs
group: platform
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---

## Available templates

The deploy and reinstall forms list operating systems by family and version. The active
template list is global and available in every zone.

The panel is the authoritative list: templates and versions are added and retired over
time, so this page deliberately does not freeze a version list. If a system or version you
need is not offered, contact support rather than relying on an old list.

## Windows templates and licences

Windows templates are provided as a **180-day evaluation**. VoxiHost does not sell or renew
Windows licences, and no Windows licence is included in the price. After the evaluation
period, activate or extend the licence with Microsoft or your reseller.

Windows images also require a reserved shape: **Guaranteed** CPU and RAM classes, at least
**2 vCPU**, **8 GiB RAM** and **100 GB disk**. SSH keys cannot be installed on Windows
images. Use the root password, console or RDP instead.

If you plan to run Windows long-term, budget for the licence separately. VoxiHost is an
infrastructure provider and does not verify customer licences. If a rights holder reports a
violation, the service may be suspended until the licence status is clarified.

## Reinstall the operating system

You need the instance stopped and, if you may need the current files, a snapshot. Reinstalling
is a destructive recovery action, not a repair:

1. Stop the instance first. Reinstall is refused while it is running.
2. Open the instance and select the **Danger zone** tab.
3. Select **Reinstall**.
4. Choose the new OS family and version and set the **Access**: a new root password (the
   form can generate one) or SSH keys where the image supports them.
5. Confirm the data-loss warning and select **Wipe and reinstall**.

The instance moves to `reinstalling` while its disk is replaced. Every file, database and
configuration on the existing system is deleted. The public address and billing stay as
they are. The new root password and selected SSH keys are applied, and you can connect again
when provisioning finishes. Reinstall is the right tool when you want a clean system or a
different distribution. It is not a way to recover files. If you need the current data, take
a snapshot first: see
[Backups & snapshots](/docs/platform/client-panel/snapshots/).

## What "unmanaged" means

VoxiHost provides the instance and its network. Inside the operating system, you own:

- OS updates and upgrades.
- Users, SSH keys, sudo and authentication.
- Installed services, their configuration and their security.
- Backups of application data (in addition to instance snapshots and backups).
- Firewall rules for the ports you expose.

We do not update or secure the software inside your server. That is your job. If a service
is compromised, the instance is yours to rebuild. The `/guides/` section covers many of these
tasks, for example
[How to Install Nginx on Ubuntu & Debian](/guides/install-nginx-ubuntu-debian/) and
[How to Secure SSH on Ubuntu & Debian](/guides/secure-ssh-ubuntu-debian/).

## Template compatibility

- Ubuntu and Debian have the widest guide coverage on this site. AlmaLinux, Rocky Linux and
  CentOS-compatible images provide Red Hat-compatible (RHEL-style) workflows.
- Long-term-support (LTS) and stable releases are offered alongside older versions for
  compatibility.
- Zones and shapes without future capacity are disabled in the deploy form. The OS template
  list itself is global. Images that need a larger or Guaranteed shape are unavailable on
  shapes that cannot run them.

After the first boot, connect over the console, SSH or RDP. See
[Console, SSH & RDP](/docs/platform/console-access/).
