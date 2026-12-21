---
image: /assets/images/docs/en/console-access/og-image.png
title: "Console, SSH & RDP"
description: "Connect to your VPS through the VNC console, SSH or Remote Desktop, and find the credentials you set at deploy."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: console-access
locale: en
status: published
section: docs
group: platform
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---

## Before you connect

- The instance must be `running`. The panel disables console connection while it is stopped
  or a power action is pending.
- You need the credentials set at deployment: the template's default user and root password,
  or an SSH key installed at first boot.
- For SSH you need a terminal: Terminal on macOS/Linux, PuTTY or Windows Terminal on
  Windows. **SSH** is a text-only way to control the server from your own computer.

## VNC console

VNC is a remote screen in your browser: it shows the server's display and sends your
keyboard input, like remote-controlling its monitor.

The **Console** tab gives you a screen and keyboard even when the network or SSH is
unavailable.

1. Open the instance and select **Console**.
2. In **Instance console**, select **Connect to console**. While the session starts, the
   panel shows **Connecting...** and **Requesting console access ticket.**
3. Work inside the **VNC session** (shown as **Connected**). Use the fullscreen button for a
   larger view and the **Controls** menu for **Paste to console**, **Ctrl + Alt + Del**,
   **Windows key**, **Quality** (**High**, **Medium**, **Low**), **Local cursor**, and
   **Virtual keyboard** on touch devices.
4. Select **Disconnect** when you are finished.

The console only connects while the instance is `running`. If it is stopped, start it
first. The console is the recovery path for a broken firewall rule or a failed SSH
configuration: it does not depend on the server's network stack being reachable.

## Instance credentials

The Console tab also shows **Instance credentials**: the **Default user** and the password
set during deployment. The default user comes from the OS template and is not always `root`.

- The password row is labelled **Default password** normally.
- If SSH keys were installed at first boot, the row is labelled **Fallback password**
  instead, because the keys are the primary login method and the password remains a fallback.
- Use the reveal and copy controls to avoid transcription errors.

If you changed the password inside the OS, the panel copy is out of date. Store your own
credentials in a password manager.

## SSH access

The **Access methods** panel in the Console tab shows the exact command for the template's
default user and public IPv4 address with a copy button:

```bash
ssh <defaultUser>@<public-ipv4>
```

If the selected image does not support SSH, the row says **Not available**. Authenticate
with the password from deployment, or with a key installed at first boot.

The **SSH keys** row shows **None** (password only) when no keys are installed, or the number
of installed keys. Select it to open **Assigned SSH keys**. Keys are written to the default
user's `authorized_keys` at first boot. Removing a key from your account does not remove it
from a running instance.

Recommended practices:

- Create a non-root sudo user and disable password logins once keys work.
- Keep the console available until key access is confirmed.
- Allow port 22 only from the addresses you use. See
  [Firewall rules](/docs/security/firewall-rules/).
- For key setup, follow [How to Secure SSH on Ubuntu & Debian](/guides/secure-ssh-ubuntu-debian/)
  or [How to Secure SSH on CentOS & RHEL](/guides/secure-ssh-centos-rhel/).

## RDP access

Windows instances that support Remote Desktop show the public IPv4 address in the **RDP**
row of **Access methods**, with a copy button. Otherwise the row says **Not available**.
Sign in with the default user and credentials shown in **Instance credentials**. Confirm the
Windows firewall allows RDP and restrict the source addresses in the instance firewall.

## Troubleshooting access

| Symptom | Check |
|---|---|
| Console button is disabled | Confirm the instance is `running` and no power action is still pending |
| Console sticks on **Connecting...** | Confirm the instance is `running`. Close and reopen the tab. Try another browser. If it persists, use SSH or open a ticket |
| SSH connection refused | Instance running, public IP assigned, port 22 allowed by the firewall |
| SSH authentication failed | Use the deployment credentials, or verify the SSH key was installed at first boot |
| RDP shows **Not available** | The image does not support RDP. Use the console or SSH if available |
| Console connects but the OS does not boot | Reinstall the OS from Danger zone, or restore a snapshot |
| Locked out after a firewall change | Use the console, or fix the rule from the Firewall tab |

If none of these restore access, open a support ticket with the instance name, public IP,
the exact error and the time it started.
