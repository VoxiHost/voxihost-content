---
image: /assets/images/docs/en/payment-methods/og-image.png
title: Adding credits
description: "Pay with Stripe or crypto, see which methods and coins are available, see your payment confirmation or invoice, and understand refund rules."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: payment-methods
locale: en
status: published
section: docs
group: billing
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---

## Stripe payments

Stripe is the default provider for cards and local payment methods. In **Add Credits** the
provider card reads **Stripe** with **Cards, BLIK & Local** beneath it.

Which methods appear depends on the preferred currency of the package:

| Currency | Methods offered |
|---|---|
| **PLN** | Cards, BLIK, Przelewy24, Klarna, Link, Revolut Pay, PayPal |
| **EUR** | Cards, Klarna, Link, Revolut Pay, EPS, Bancontact, MobilePay, MB WAY, TWINT, Przelewy24, PayPal, iDEAL, Bizum |
| **USD** | Cards, Link, PayPal |

Wallet buttons such as **Apple Pay** and **Google Pay** may appear in Stripe Checkout when your
device, browser and card support them; **Link** works the same way for saved Stripe payment
details.

1. In **Add Credits**, choose a package.
2. Select the **Stripe** provider and continue.
3. Choose the workspace, review the order and accept the terms and the withdrawal consent.
4. Select **Pay** and complete the payment in Stripe's checkout.
5. Return to Billing: **Payment successful** means the balance has been topped up and may take a
   few moments to reflect.

If the bank is still verifying a card payment, return shows **Confirming your payment**; the
balance updates when it clears, and a payment that cannot be verified charges nothing. If you
cancel the checkout, the banner reads **Payment cancelled** and adds no Credits. If the provider
declines the payment, you return without Credits; retry or choose another method. Stripe handles
card data; VoxiHost never stores your card number.

## Crypto payments

Crypto is handled by **NOWPayments**. In **Add Credits** the provider card reads **Crypto
Currency**, with “Choose your coin on checkout”. A package below the minimum cannot select it
and shows **Value too low · min** with the amount and currency.

| Preferred currency | Minimum |
|---|---|
| PLN | 40.00 |
| EUR | 10.00 |
| USD | 11.00 |

1. Choose the **Crypto Currency** provider and confirm the amount.
2. On the NOWPayments invoice, choose the coin and network you want to pay with. The
   currencies shown are the ones enabled on the provider's account: commonly Bitcoin (BTC),
   Ethereum (ETH), Litecoin (LTC), TRON (TRX), Tether (USDT), TrueUSD on TRON (TUSD),
   Dogecoin (DOGE), Monero (XMR) and Solana (SOL). USDT can be sent over networks including
   TRON, Ethereum, BNB Smart Chain, Avalanche C-Chain, Polygon, Optimism, Arbitrum, Celo, TON,
   Solana and opBNB.
3. Pay the exact amount shown and keep the transaction link while it confirms.

Returning from the hosted invoice shows **Confirming your payment**. The top-up is recorded as
pending until NOWPayments confirms the network transaction; Credits are added when it clears.
Pending crypto top-ups appear at the top of **Payments** for 2 days, dimmed and marked with
**Continue**. Selecting the row or **Continue** reopens the hosted payment page in a new tab so
you can finish paying. If the network confirms a payment, it settles even if the row was not
opened again.

## Personal confirmation vs company invoice

The workspace you top up determines which document is issued at settlement:

| Workspace | Document | Requirements |
|---|---|---|
| Personal | **Payment confirmation** | Name and surname in your profile |
| Business | **Invoice request for this workspace** | Complete B2B legal details in Workspaces: legal name, tax ID (NIP), address, city, postal code and country |

A personal top-up does not need a billing address for its **Payment confirmation**; the panel
describes it as “Proves this payment was made. Not a VAT invoice.” A business workspace with
incomplete legal details cannot be topped up and shows **Add legal details in Workspaces
first**. In the **Payments** ledger, the **Document** column shows a status dot and label —
**Requested**, **Rejected**, an invoice number or **Confirmation** — and the transaction detail
sheet lists documents with **Download PDF** and the KSeF number once an invoice is issued.
Invoices are issued through KSeF; the legal details of the workspace are snapshotted for the
document, so keep them current before paying. See [Billing & wallet](/docs/billing/payments/).

## Currency and conversion

- Credits are denominated in PLN: **1 Credit = 1.00 PLN**.
- The preferred currency (PLN, EUR or USD) determines the prices shown, the available payment
  methods and the currency charged for top-ups; it does not change the PLN value of a Credit.
- The exact amount due is always shown before you confirm the payment. The card is charged in
  the checkout currency shown during payment; your bank may convert it.

## Right of withdrawal and refunds

Before paying, the checkout requires accepting the terms and a consent to immediate activation
of your Credits together with acknowledgement of the information about your **14-day right of
withdrawal**. This consent does not waive that right: Credits are activated instantly so you
can use them right away, and if you withdraw within 14 days you pay only for the services you
actually used and the rest is returned.

- **Card refunds** are issued by support staff through Stripe to the original card. Credits
  awarded by the refunded amount are removed from the workspace balance, with a **Payment
  Refunded** entry in the history and a credit note where applicable.
- **Crypto refunds** are recorded when NOWPayments reports a `refunded` payment. NOWPayments
  does not support partial refunds through its API, so a crypto refund returns the whole
  payment; the awarded Credits are removed and **Payment Refunded** is recorded. Support cannot
  issue a crypto refund from the panel.
- **Prepaid services** with unused paid time can sometimes be refunded from the delete page,
  which shows the amount; your role needs refund permission. Business and third-party products
  may follow different refund policies under the Terms.
- To dispute a charge or request a refund, open a support ticket. Billing issues use the
  **Billing & payments** category; a formal complaint uses **Complaint (reklamacja)**. A
  recognized complaint may return Credits, extend the service or apply another agreed remedy.
  Unused Credits are not paid out in cash and are handled under the Terms.
