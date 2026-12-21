---
image: /assets/images/docs/pl/payment-methods/og-image.png
title: Doładowywanie kredytów
description: "Płać przez Stripe lub kryptowaluty, sprawdź dostępne metody i monety, zobacz potwierdzenie płatności lub fakturę i poznaj zasady zwrotów."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: payment-methods
locale: pl
status: published
section: docs
group: billing
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---


## Płatności Stripe

Stripe to domyślny operator płatności kartowych i lokalnych. W **Add Credits** karta operatora
pokazuje **Stripe** i podpis **Cards, BLIK & Local**.

Dostępne metody zależą od waluty preferowanej pakietu:

| Waluta | Metody |
|---|---|
| **PLN** | Karty, BLIK, Przelewy24, Klarna, Link, Revolut Pay, PayPal |
| **EUR** | Karty, Klarna, Link, Revolut Pay, EPS, Bancontact, MobilePay, MB WAY, TWINT, Przelewy24, PayPal, iDEAL, Bizum |
| **USD** | Karty, Link, PayPal |

Przyciski portfeli, takie jak **Apple Pay** i **Google Pay**, mogą pojawić się w Stripe Checkout,
gdy urządzenie, przeglądarka i karta je obsługują; **Link** działa podobnie dla zapisanych
danych płatności Stripe.

1. W **Add Credits** wybierz pakiet.
2. Wybierz operatora **Stripe** i przejdź dalej.
3. Wybierz przestrzeń, sprawdź zamówienie i zaakceptuj regulamin oraz zgodę dotyczącą
   odstąpienia.
4. Wybierz **Pay** i dokończ płatność w kasie Stripe.
5. Wróć do Billing: **Payment successful** oznacza doładowanie salda, które może pojawić się po
   chwili.

Gdy bank nadal weryfikuje płatność kartą, po powrocie widnieje **Confirming your payment**;
saldo zmienia się po rozliczeniu, a płatność, której nie można zweryfikować, nic nie pobiera.
Anulowanie kasy pokazuje **Payment cancelled** i nie dodaje kredytów. Jeśli operator odrzuci
płatność, wracasz bez kredytów; spróbuj ponownie lub wybierz inną metodę. Danymi karty zarządza
Stripe; VoxiHost nie przechowuje numeru karty.

## Płatności kryptowalutowe

Kryptowaluty obsługuje **NOWPayments**. W **Add Credits** karta operatora pokazuje **Crypto
Currency** z podpisem „Choose your coin on checkout”. Pakiet poniżej minimum nie pozwala go
wybrać i pokazuje **Value too low · min** z kwotą i walutą.

| Waluta preferowana | Minimum |
|---|---|
| PLN | 40,00 |
| EUR | 10,00 |
| USD | 11,00 |

1. Wybierz operatora **Crypto Currency** i potwierdź kwotę.
2. Na fakturze NOWPayments wybierz monetę i sieć płatności. Widoczne są waluty włączone na
   koncie operatora: najczęściej Bitcoin (BTC), Ethereum (ETH), Litecoin (LTC), TRON (TRX),
   Tether (USDT), TrueUSD na TRON (TUSD), Dogecoin (DOGE), Monero (XMR) i Solana (SOL).
   USDT można wysłać sieciami m.in. TRON, Ethereum, BNB Smart Chain, Avalanche C-Chain,
   Polygon, Optimism, Arbitrum, Celo, TON, Solana i opBNB.
3. Zapłać dokładną kwotę i zachowaj link do transakcji do czasu potwierdzenia.

Po powrocie z faktury hostowanej widnieje **Confirming your payment**. Doładowanie jest
zapisywane jako oczekujące, dopóki NOWPayments nie potwierdzi transakcji sieciowej; kredyty są
dodawane po jej rozliczeniu. Oczekujące doładowania kryptowalutowe pojawiają się na górze
**Payments** przez 2 dni, przygaszone i z akcją **Continue**. Wybranie wiersza lub **Continue**
otwiera stronę płatności w nowej karcie, żeby dokończyć płatność. Jeśli sieć potwierdzi
płatność, zostanie rozliczona nawet bez ponownego otwierania wiersza.

## Potwierdzenie prywatne a faktura firmowa

Przestrzeń doładowania decyduje o dokumencie wystawianym przy rozliczeniu:

| Przestrzeń | Dokument | Wymagania |
|---|---|---|
| Prywatna | **Payment confirmation** | Imię i nazwisko w profilu |
| Firmowa | **Invoice request for this workspace** | Kompletne dane prawne B2B w Workspaces: nazwa prawna, NIP, adres, miasto, kod pocztowy i kraj |

Doładowanie prywatne nie wymaga adresu rozliczeniowego do **Payment confirmation**; panel
opisuje dokument jako „Proves this payment was made. Not a VAT invoice.” Przestrzeń firmowa z
niekompletnymi danymi prawnymi nie przyjmie doładowania i pokazuje **Add legal details in
Workspaces first**. W rejestrze **Payments** kolumna **Document** pokazuje kropkę statusu i
etykietę — **Requested**, **Rejected**, numer faktury lub **Confirmation** — a panel szczegółów
transakcji wymienia dokumenty z **Download PDF** i numerem KSeF po wystawieniu faktury.
Faktury są wystawiane przez KSeF; dane prawne przestrzeni są zapisywane w dokumencie, więc
utrzymuj je w aktualnym stanie przed płatnością. Zobacz
[Płatności i portfel](/pl/docs/billing/payments/).

## Waluta i przeliczenia

- Kredyty są denominowane w PLN: **1 kredyt = 1,00 PLN**.
- Waluta preferowana (PLN, EUR lub USD) określa wyświetlane ceny, dostępne metody płatności
  i walutę obciążenia przy doładowaniach; nie zmienia wartości kredytu w PLN.
- Dokładna kwota do zapłaty jest zawsze widoczna przed potwierdzeniem. Karta jest obciążana w
  walucie kasy pokazanej podczas płatności; bank może przeliczyć kwotę.

## Prawo odstąpienia i zwroty

Przed płatnością trzeba zaakceptować regulamin oraz zgodę na natychmiastową aktywację kredytów
wraz z potwierdzeniem informacji o **14-dniowym prawie odstąpienia**. Ta zgoda nie zrzeka się
tego prawa: kredyty są aktywowane natychmiast, żeby można było z nich korzystać, a przy
odstąpieniu w ciągu 14 dni płacisz tylko za faktycznie wykorzystane usługi i zwracana jest
reszta.

- **Zwroty kartą** są realizowane przez support przez Stripe na oryginalną kartę. Kredyty
  przyznane za zwróconą kwotę są usuwane z salda przestrzeni, z wpisem **Payment Refunded** w
  historii i notą kredytową, gdy jest wymagana.
- **Zwroty kryptowalutowe** są rejestrowane, gdy NOWPayments zgłosi płatność ze statusem
  `refunded`. NOWPayments nie obsługuje częściowych zwrotów przez API, więc zwrot
  kryptowalutowy dotyczy całej płatności; przyznane kredyty są usuwane i zapisywany jest
  **Payment Refunded**. Support nie może wystawić zwrotu kryptowalutowego z panelu.
- **Usługi przedpłacone** z niewykorzystanym opłaconym czasem można czasem zwrócić ze strony
  usunięcia, która pokazuje kwotę; Twoja rola musi mieć uprawnienie do zwrotów. Produkty
  firmowe i zewnętrzne mogą podlegać innym zasadom zwrotów zgodnie z regulaminem.
- Aby zakwestionować obciążenie lub poprosić o zwrot, otwórz zgłoszenie. Sprawy rozliczeniowe
  korzystają z kategorii **Billing & payments**, a formalna reklamacja z **Complaint
  (reklamacja)**. Uznana reklamacja może skutkować zwrotem kredytów, przedłużeniem usługi lub
  innym uzgodnionym rozwiązaniem. Niewykorzystane kredyty nie są wypłacane w gotówce i podlegają
  regulaminowi.
