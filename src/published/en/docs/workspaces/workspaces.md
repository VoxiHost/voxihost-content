---
image: /assets/images/docs/en/workspaces/og-image.png
title: Workspaces
description: "Run services for yourself, a company or a school in separate workspaces, invite teammates and decide what each of them can do."
date: '2026-11-10'
updated: '2026-12-21'
translationKey: workspaces
locale: en
status: published
section: docs
group: account
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---

## What a workspace is

A workspace holds services, a wallet and the people who may use them. Every account starts
with one **Personal** workspace, which is the default, private and cannot be deleted. You
can add a **Business** or an **Education** workspace when the services belong to a company
or a school rather than to you as a person.

Keeping them apart matters for three reasons:

- **Money**: each workspace has its own credit balance. A top-up in one does not fund the
  other.
- **Documents**: invoices and payment confirmations carry the buyer details of the workspace that paid,
  so a company invoice does not end up under a private purchase.
- **Legal regime**: a business workspace accepts the Data Processing Agreement (DPA);
  Personal and Education workspaces do not.

The workspace you are working in is shown in the top bar, and at the top of the sidebar on
wide screens; on a phone, open the sidebar to reach it. Everything that follows depends on
it: the services list, the wallet, the invoices and the members.

## Switching workspaces

Select the workspace name in the top bar or sidebar, then choose another one from the list;
**Manage workspaces** opens the full workspaces page. On **Workspaces** you can also select
another workspace card to switch to it, or open the gear to manage a workspace without
changing the active one.

Your choice lasts for the current sign-in session and is re-checked on every request. If a
membership is removed or the workspace is no longer available, the panel stops using it
immediately and falls back to your Personal workspace.

## Creating a workspace

Open the workspace switcher and select **Manage workspaces**, then **New workspace** (shown
while you are below the limit). Choose **Business** or **Education**, give the workspace a
name and confirm with **Create workspace**. A new workspace starts with an empty wallet, no
services and you as its owner.

A **Business** or **Education** workspace starts locked: you are taken to its verification
page, and the workspace stays locked until company or student verification is approved.
While locked, the workspace page shows **Workspace locked** and the settings card says which
parts stay closed: company details, billing and members for a Business workspace; members
and workspace settings for an Education workspace. Use **Continue verification** when the
workspace is active, or **Switch and verify** when it is not.

An Education workspace is always named **Education** and cannot be renamed; the institution
is part of the verification, not of the name.

## Members and roles

A workspace you own as **Business** can be shared. Open the workspace, go to **Members** and
select **Invite member**. The invitation needs an address that already has a VoxiHost
account, and the row appears immediately with an **Invited** pill until it is accepted. An
invitation lasts seven days. Personal workspaces are private, and Education workspaces
belong to one verified student; neither accepts invites.

Each member has a role and, on top of it, a set of **capabilities**. The role is a starting
point; the owner decides what the person can actually do.

| Role | Baseline |
|---|---|
| Viewer | Support tickets: view only |
| Member | Support tickets: view, open and reply |
| Billing | Wallet and invoices, plus support |
| Admin | Services, billing, members and settings, but not deleting the workspace |
| Owner | Everything, including deleting the workspace |

Capabilities you can grant or withhold per member:

| Capability | What it allows |
|---|---|
| Create services | Deploy new services in this workspace |
| Power | Start, stop and restart services |
| Destroy | Permanently delete services |
| View billing | See the wallet, payments and invoices |
| Add funds | Top up the workspace wallet |
| Request invoices | Ask for a VAT invoice |
| Request refunds | Ask for a service refund |
| Manage members | Invite, change roles and remove members |
| Edit settings | Rename, legal details and notification email |
| Delete workspace | Permanently remove the workspace |
| View tickets | Read support tickets in this workspace |
| Open tickets | Start a new support request |
| Reply and close | Answer, close and reopen tickets |

The owner keeps every capability. A role never grants something the owner has withheld, and
withdrawing a capability takes effect for that person at once. Nobody can grant a role above
their own, and a member who still has services in the workspace cannot be removed until
those services are deleted.

A member who is not the owner can leave from **Danger zone** → **Leave workspace**, but only
when they have no services left in the workspace. Leaving removes their access to the
workspace's services, invoices and support history. The owner cannot leave; the workspace
has to be deleted instead.

## The workspace wallet

Credits belong to the workspace, not to the person who added them. The
**Billing** page shows the balance of the active workspace; top-ups, bonus credits
and refunds land there. When you switch workspaces the balance changes with it.

Automatic renewals are charged to the wallet of the workspace that owns the
service, so a service never renews from another workspace's funds.

## Company details

A business workspace has a **Company** tab with the legal identity, the invoicing address
and the notification e-mail used for invoices and notices. The legal name, the tax ID and
the address are stored encrypted; workspace members who open the tab see them, and our team
sees them only as far as servicing your account requires.

Company details are locked for editing while verification is under review and after it is
approved; once verified, ask support to change them. Keep them current: an invoice request
copies the details stored at that moment, and correcting them afterwards does not rewrite a
document that was already issued.

The notification e-mail can be your account address or a separate address for the
workspace. A separate address only takes effect after you enter the 6-digit code sent to it
(the code expires after 15 minutes); until then the account address is used.

## Rewards

An Education workspace has a **Rewards** tab with **Bonus balance**, its nearest expiry,
**Earned this year** and **Monthly base**. Quests unlock after student verification is
approved, and only a workspace admin can submit one with **Submit a quest**. Business and
Personal workspaces have no Rewards tab; their bonus credits are listed in **Billing**
instead.

Bonus credits are separate from paid credits and can expire. When a charge is made
they are used before the paid ones, so a bonus does not sit unused until it lapses.

## Danger zone

The **Danger zone** tab deletes the workspace or lets a non-owner member leave. The
**Delete workspace** action is available to the workspace owner and to any member granted
the **Delete workspace** capability (the owner can give it to an admin); the panel blocks
deletion while the workspace has:

- another active or invited member,
- any service, active or expired,
- a metered service still open,
- a billing hold not released,
- a balance or held balance above zero,
- an invoice request still open, or
- a refund request still pending or approved.

The panel names the blocker and what to do: remove the other members, remove the services,
let billing settle, spend the remaining balance, or wait for the invoice or refund request
to resolve.

Deleting a workspace is permanent: its members lose access, and its settings, wallet and
memberships are removed. Support tickets and notifications move to the owner's Personal
workspace. The Personal workspace never has a Danger zone tab and cannot be deleted.

## Limits

Every account holds one Personal workspace and up to five additional workspaces (Business
or Education) in total. Once you reach the limit, **New workspace** is no longer shown; an
attempt to create another is refused with `You have reached the limit of 5 additional
workspaces.` An account can have only one Education workspace: the Education option is
disabled in the create dialog and the panel says `Your account already has an education
workspace. Re-verify it instead of creating another.`
