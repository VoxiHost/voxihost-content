---
image: /assets/images/docs/en/billing/og-image.png
title: "Billing & wallet"
description: "Credits, top-ups, transaction history, documents, auto top-up, and how metered billing keeps your services running."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: billing
locale: en
status: published
section: docs
group: billing
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---

## Wallet and Credits

VoxiHost is prepaid. Your wallet holds **Credits**; **1 Credit = 1.00 PLN**. The panel also shows an approximate value in your preferred currency, converted using NBP
rates (the Polish central bank's exchange rates).

- Deploying, running and changing a service draw Credits from the balance.
- Services are metered and run while the balance covers their usage; see [Prepaid rules and suspension](#prepaid-rules-and-suspension).

The wallet belongs to the **active workspace**, not to the account as a whole, so a company
and a private workspace keep separate balances. Switching workspaces changes the balance shown,
and charges are always drawn from the workspace that owns the service. See
[Workspaces](/docs/account/workspaces/).

Open **Billing** to see the balance, the **Add Credits** action, spending, documents and auto top-up.
The page is split into tabs: **Overview**, **Payments**, **Credit activity**, **Services** and
**Auto top-up**. The workspace owner, admins and billing members can open Billing; adding Credits
also needs the top-up permission for the chosen workspace.

## Add Credits

1. On **Billing**, select **Add Credits**.
2. Choose a package and continue.
3. Choose the payment provider: **Stripe** for cards and local methods, or **Crypto**. See
   [Adding credits](/docs/billing/payments/payment-methods/) for the methods and minimum amounts.
4. Choose the workspace this top-up belongs to. A workspace with incomplete legal details is
   unavailable and shows **Add legal details in Workspaces first**. A personal workspace shows
   **Payment confirmation for this workspace**; a business workspace with complete legal details
   shows **Invoice request for this workspace**.
5. Review **Order Summary** — **You Receive**, **Credited to**, **Payment Provider** and
   **Total to Pay** — and optionally enter a **Promo code**. A matching code adds Credits to this
   top-up; a cashback code opens a reward window for the workspace.
6. Accept the Terms of Service, then tick the consent to immediate activation of your Credits and
   acknowledgement of the information about your **14-day right of withdrawal**. Credits start
   immediately so you can use them right away. This consent does not remove your 14-day right: if
   you withdraw within 14 days, you pay only for the services you actually used and the rest is
   returned.
7. Complete the payment with the provider. Checkout also refuses a payment when the selected
   billing country is blocked by sanctions.

On return from the provider, the banner reports the outcome:

- **Payment successful** — the balance has been topped up; it may take a few moments to reflect.
- **Confirming your payment** — the card payment is being verified with your bank, or a crypto
  payment has returned from the hosted invoice. The balance updates once it clears; a card payment
  that cannot be verified charges nothing.
- **Payment cancelled** — no funds were charged and no Credits were added.

Crypto top-ups stay pending until NOWPayments confirms the network transaction, then the Credits
are added.

## Transactions

**Payments** and **Credit activity** show one ledger split by type. **Payments** lists top-ups and
money paid back, with totals for **Top-ups**, **Paid back** and **Documents**. **Credit activity**
lists metered usage and other Credit charges, with totals for **Credits spent** and
**Credits added**.

- Open **Filters** and choose **30 days**, **90 days** or **All time**; the control reads
  **Last 30 days**, **Last 90 days** or **All time**.
- Columns are **Transaction**, **Date**, **Method**, **Amount** and, on **Payments**, **Document**.
  Click a column heading to sort, and use **Load older** for earlier rows beyond the first page.
- Metered charges are grouped per service and day and show a badge such as **3 charges**. Select
  the row to open its detail sheet and load the individual charges.
- Pending crypto top-ups are dimmed and show **Continue**. Select the row to reopen the hosted
  payment page in a new tab and finish paying.
- Select any other row to open its detail sheet with the amount (**Credited** or **Charged**),
  status, **Description**, **Date**, **Method**, **Amount paid**, **Reference** and **Documents**.
- Empty lists read **No payments in this period**, **No Credit activity in this period** or
  **No transactions in this period**.

## Documents and invoices

Every settled top-up has a document in its transaction sheet:

- A personal workspace produces a **Payment confirmation**, described as "Proves this payment was
  made. Not a VAT invoice." It uses the name and surname in your profile.
- A business workspace produces an invoice request when the payment settles, using the company's
  legal name, tax ID (NIP), address, city, postal code and country from Workspaces. The payment
  checkout labels it **Invoice request for this workspace**.

In the **Documents** section of a payment:

- An invoice awaiting issue shows **Requested. Usually issued within 15 days.** and a **Requested**
  pill.
- A rejected request shows **Rejected**.
- When no request exists, **Request invoice** is available for a personal top-up within 3 months
  from the end of the payment month; the deadline is shown beside the action. Paying with a full
  business profile creates the request at settlement. A payment that is not eligible says so.
- An issued invoice shows its KSeF number and offers **Download PDF**; KSeF collection is shown
  alongside the invoice.
- **Credit note** rows appear when a credit note has been issued.

Documents show the seller, buyer, payment method and line items. Keep the legal details of the
company workspace up to date in Workspaces before paying: they are snapshotted for the document.
If details on an existing document are wrong, correct the workspace first, then ask support about
reissuing historical documents.

## Billing overview and preferred currency

The **Overview** tab shows your balance, its runway (for example **About 12 days of runway** or
**Over a year of runway**), any bonus Credits (spent before paid credit, with their expiry date
when set) and the billing KPIs:

- **Monthly total** — the current monthly run rate at present usage, with **At current usage**
  and **Credits/h · Credits/s** equivalents.
- **Added** — Credits added **This month**.
- **Spent** — Credits spent **This month**.

The **Spending** chart plots Credits spent per complete month, the current month and forecast
months at your recent average or current run rate.

The preferred currency (PLN, EUR or USD) is set in the profile preferences and determines the
prices shown, the available payment methods and the currency charged for top-ups; Credits remain
denominated in PLN.

The **Services** tab shows **Charged in <month>**, **Monthly total** and **Lifetime**, plus a
grouped table of active and archived services with **Service**, **Status**, **Monthly total** and
**Charged** columns. Use its details action for the per-service breakdown.

## Auto top-up

Auto top-up refills the wallet from a saved card. Nothing is charged when you set it up, and you
can turn it off at any time. A card is saved by Stripe, never by VoxiHost.

1. Open the **Auto top-up** tab and select **Set up auto top-up**.
2. Choose the trigger: **Low balance**, **Below a value** or **On a schedule**.
3. Choose **What to buy** — the package the card pays for — and set the maximum number of
   packages in a calendar month. The card is never charged more than that monthly cap.
4. Acknowledge the saved-card mandate and select **Continue to card**. Complete the card page
   with Stripe.

When you return, **Card received** confirms the card was saved; **No card saved** means setup did
not finish. An active rule shows **Change rule**, its saved card (or **No card saved**), the
trigger, package and cap, and a **Turn off** action. When the trigger fires, the saved card is
charged the package price without another confirmation step. Two failed charges in a row pause
the rule and send an email; the Billing page then shows **Auto top-up is paused**, and the failed
charge detail says **The charge did not go through**. Turning off auto top-up stops automatic
refills and forgets the saved card; your services keep running.

The card is charged in the currency shown during setup, which may differ from your preferred
display currency; your bank may convert it.

## Prepaid rules and suspension

- There is no auto-renew, **Extend Instance**, **Next Renewal** or **Billing Scheme**. Metered
  services are billed per second while they run, with the **Monthly cap** as a ceiling rather than
  a charge. Deleting a service ends its meter.
- Stopping a metered instance stops CPU and memory charges; its disk and any billable public
  addresses remain billable. The first IPv4 address and the first IPv6 address are included.
- Low-balance emails are sent when the projected balance falls to **3 days** of runway, then again
  at **1 day**. The threshold is remembered per workspace wallet, so a partial top-up does not
  repeat a warning already sent.
- If the balance cannot cover a charging segment, the first shortfall gives a **48-hour grace**
  period: the instance keeps running while you top up. The grace applies once per service; a later
  shortfall suspends the instance. A suspended instance stops serving traffic.
- An instance kept suspended is deleted with its data after **7 days**. Top up the workspace that
  owns the service and restore it from the instance Overview; if it stays suspended, open a
  support ticket. See [Metered billing](/docs/billing/hourly/).

## If something looks wrong

- **Top-up paid but Credits are missing**: check **Payments**. Crypto stays pending until the
  network confirms; use **Continue** to reopen the invoice. If the row is completed and the
  balance is unchanged, open a ticket with the transaction date, amount, reference and document
  number.
- **Instance suspended after topping up**: check that the top-up went to the workspace that owns
  the instance. A workspace with incomplete legal details cannot be topped up, and a role without
  top-up permission cannot pay. Then restore the instance and open a ticket with the instance name
  if it stays suspended.
- **Wrong company details on a document**: fix the legal details in the company workspace under
  Workspaces, then ask support about reissuing historical documents.

## Billing FAQ

**How is the currency converted?**
Prices and top-up charges use your preferred currency (PLN, EUR or USD). The panel shows
approximate values using NBP rates and records the PLN equivalent for accounting.

**Why was my service suspended?**
The wallet could not cover a metered charging segment. The first shortfall has a 48-hour grace
period; after that the instance is suspended. Top up the owning workspace and restore the
instance.

**Do you support business invoices?**
Yes. Complete the company workspace with its legal name, tax ID (NIP), address, city, postal code
and country, then top up with that workspace selected. A personal top-up can request an invoice
within 3 months from the end of the payment month.

**Which processor handles payments?**
Stripe for cards and local methods, and NOWPayments for crypto where offered. See
[Adding credits](/docs/billing/payments/payment-methods/).

**Can I get a refund?**
You keep the 14-day right of withdrawal described at checkout; withdrawing means paying only for
services actually used and having the rest returned. Support can refund a card top-up through
Stripe, and a crypto refund is recorded when NOWPayments reports it (a whole-payment refund).
Credits awarded by a refunded amount are removed. Unused paid time on an eligible prepaid service
can be credited back from its delete page; the delete page shows the amount and your role needs
refund permission, otherwise ask a billing member to refund it first. Billing complaints go
through support (category **Complaint (reklamacja)**); a recognized complaint may return Credits,
extend the service or apply another agreed remedy. Unused Credits are not paid out in cash: on
account termination they may be issued as a non-expiring promo code under the Terms.
