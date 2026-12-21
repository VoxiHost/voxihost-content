---
image: /assets/images/docs/en/client-panel/og-image.png
title: Managing your VPS instances
description: "Find your VPS instances, read their statuses, use power controls and work with the Overview, Settings and Danger Zone tabs."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: client-panel
locale: en
status: published
section: docs
group: platform
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---

## Dashboard overview

The Overview page is the panel home. It answers three questions at a glance:

- **Monthly total**: the combined monthly cap of all your services, with the equivalent
  **Credits/h** and **Credits/s, billed per second** shown underneath.
- **Running**: how many instances are running out of your total.
- **Next renewal**: the next date and amount due, `Nothing due`, or an `Expired`
  renewal.

The KPIs and the services list belong to the **active workspace**, whose name sits in the top
bar, and at the top of the sidebar on wide screens. A personal account starts with one Personal
workspace. A company or a school can add its own, each with a separate wallet and its own
members. The Recommendations card concerns your account rather than the workspace. See
[Workspaces](/docs/account/workspaces/) for switching, inviting people and what each role may
do.

Below the KPIs, the **Services** card lists your **VPS Instances**. Databases, Kubernetes,
Docker, Object Storage, Load Balancers and Domains are marked **Coming soon**. The
**Recommendations** card suggests next steps such as adding a sign-in provider, completing
your profile, enabling 2FA, and claiming welcome Credits (granted after completing your profile
and linking a sign-in provider, or after identity verification, subject to eligibility checks).

If a legal document version is waiting for your acceptance, the panel opens the confirmation
page instead of this one until you accept it. See
[Legal documents & acceptance](/docs/account/legal/).

## Your VPS list

Open **VPS Instances** in the sidebar. One list, headed **Your VPS Instances**, shows all
your VPS instances. Each card shows the status, the instance name,
CPU/RAM/disk utilisation, public IPv4 (or `Pending` while it is being assigned), the
plan specifications and the power buttons **Start Instance**, **Restart Instance** and
**Stop Instance**. Select a card or its name to open the instance. The list refreshes
automatically, so status changes appear without reloading.

The empty tile **Deploy a VPS Instance** opens the deploy form described in
[Deploying a VPS](/docs/platform/deploy-vps/).

## Instance status reference

| Status | Meaning |
|---|---|
| `queue` | The deploy request is accepted and waiting for a host |
| `installing` | The operating system is being installed |
| `running` | The instance is up and reachable |
| `stopped` | The instance is powered off |
| `reinstalling` | The OS is being reinstalled. All data is replaced |
| `restoring` | A backup is being restored. The instance is stopped and data is overwritten |
| `error` | The last operation failed. Open the instance or contact support |
| `suspended` | Billing or policy action. Contact support if unexpected |
| `deleted` | The instance is being removed |

Long-lived `queue`, `installing` or `error` states usually mean a capacity or host problem.
For `error`, open the instance and note the status text and zone. For `suspended`, check
[prepaid rules and suspension](/docs/billing/payments/) first. If the top-up is already
paid, open a ticket with the instance name and the time it stopped.

## Power controls

Start, restart and stop are available on the instance header and on the list cards.

- **Start** powers on a stopped instance.
- **Restart** reboots it. A confirmation is required because the instance loses uptime.
- **Stop** opens two options on the instance header: **Soft stop** asks the guest operating
  system to shut down safely, and billing continues until it stops. **Hard stop** forces the
  power off and may lose unsaved data. Both require confirmation.

Power actions are unavailable while an operation such as `installing` or `restoring` is
in progress. Stopping an instance stops the CPU and memory charges. Its disk and billable
addresses stay charged as described in [Metered billing](/docs/billing/hourly/).

## Instance overview

The **Overview** tab is the instance home:

- **Run rate** for metered instances: the hourly rate, the **Credits/s, billed per second**
  figure and the monthly cap. A prepaid term shows **Billing**, **Prepaid** and the date the
  term is paid through.
- **CPU**, **RAM** and **Disk**: current usage against the instance's allocation.
- **General information**: status, region, availability zone, launch time, operating system
  and instance ID.
- **Protection**: backup and snapshot status, firewall posture and virtual TPM (vTPM).
- **Shape configuration**: vCPU, memory, availability, uptime and volume, with a **Resize**
  link for metered instances when your role allows creating services.

Other tabs are covered separately: [Console, SSH & RDP](/docs/platform/console-access/),
[Metrics](/docs/platform/metrics/), [Networking](/docs/platform/networking/),
[Firewall rules](/docs/security/firewall-rules/), and
[Backups & snapshots](/docs/platform/client-panel/snapshots/).

## Settings

The **Settings** tab contains the **Hostname** card with one field, **Instance name**.
Select **Save** to apply it. It also updates the hostname shown in the panel. Operating
system changes are in the Danger Zone, not here.

## Danger Zone

The **Danger Zone** contains irreversible actions:

- **Reinstall Operating System**: select **Reinstall**, choose a new OS family and version
  and set a new root password. All data on the instance is erased. See
  [Operating systems](/docs/platform/operating-systems/).
- **Delete instance**: select **Delete**. The instance must be stopped first, and you must
  type the instance name to confirm. Deleting stops the meter and releases the disk,
  addresses and instance slot. If your role has billing access and the unused paid period is
  eligible, that time is credited back to the workspace. Otherwise the remaining paid time
  is forfeited.

Deletion is permanent. Take a backup first if you might need the data. If your role lacks
permission to delete services, the action is locked.
