---
image: /assets/images/docs/pl/getting-started/og-image.png
title: Pierwsze kroki
description: Załóż konto w VoxiHost, doładuj kredyty, wdróż pierwszy VPS i połącz się przez SSH lub konsolę.
date: '2026-10-27'
updated: '2026-12-30'
translationKey: getting-started
locale: pl
status: published
section: docs
group: start
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---


## Zanim zaczniesz

VoxiHost działa w modelu przedpłaconym. Doładowujesz kredyty na portfel, a usługi są
opłacane z tego salda. **1 kredyt = 1,00 PLN**. Panel pokazuje przybliżoną wartość
w wybranej walucie. Wdrożenie i odnowienia są pobierane z góry, a instancja zostaje
zawieszona, gdy wygaśnie, a saldo nie pokryje odnowienia.

Potrzebujesz:

- Adresu e-mail, do którego masz dostęp: trafi tam kod rejestracyjny i powiadomienia.
- Metody płatności obsługiwanej przez Stripe albo portfela kryptowalutowego.
- Dodatniego salda kredytów przed wdrożeniem.
- Menedżera haseł na hasło roota oraz, jeśli chcesz łączyć się z własnego komputera, klienta
  SSH. **SSH** to tekstowy sposób sterowania serwerem. Konsola w przeglądarce działa bez
  instalacji.

## Załóż konto

1. Otwórz stronę rejestracji i podaj adres e-mail oraz datę urodzenia. Musisz mieć co
   najmniej 16 lat. Daty urodzenia nie da się później zmienić. Wybierz **Continue**.
2. Ustaw hasło i potwierdź je, a następnie wybierz **Create account**. Możesz też założyć
   konto przez Google, GitHub, Discord lub Fluxer. U tych dostawców panel poprosi
   o ustawienie hasła przyciskiem **Set password** po zalogowaniu u dostawcy.
3. Panel przejdzie do widoku **Check your inbox** i wyśle 6-cyfrowy kod. Wpisz go,
   zaakceptuj Terms of Service, Privacy Policy, SLA i Fair Usage Policy, a następnie
   wybierz **Verify email**. Konta w wieku 16–17 lat zaznaczają też zgodę rodzica lub
   opiekuna.
4. Jeśli kod nie dotarł, użyj **Didn't get the code? Resend** po odczekaniu limitu. Jeśli
   podałeś zły adres, wybierz **Wrong email? Change address** i zacznij od nowa.
5. Przejdź przez onboarding: **Tell us about you** (imię, nazwisko i numer telefonu. Data
   urodzenia z kroku 1 jest tylko do odczytu), **Where should we bill you?** (adres
   rozliczeniowy), **Preferences** (powiadomienia i preferowana waluta), a na końcu
   **Done**. Jeśli przerwiesz przed końcem, kolejne zalogowanie wróci do onboardingu.
6. Część kont musi przy pierwszym logowaniu zaakceptować wymagany regulamin. Strona
   potwierdzenia opisuje politykę: wybierz przycisk potwierdzenia widoczny na stronie, aby
   wejść do panelu, albo **Log Out**, jeśli nie akceptujesz.

Kolejne metody logowania podłączysz później w **Account → Security**.

## Doładuj portfel

1. Zaloguj się i otwórz **Billing**.
2. Wybierz **Add Credits**.
3. Wybierz pakiet kredytów.
4. Wybierz operatora płatności: **Stripe** (Cards, BLIK & Local) albo **Crypto Currency**.
   Płatności kryptowalutowe mają kwotę minimalną zależną od preferowanej waluty: 40 PLN,
   10 EUR lub 11 USD.
5. Wybierz przestrzeń, którą chcesz zasilić. Przestrzeń Personal daje potwierdzenie
   płatności, a przestrzeń Business z kompletnymi danymi prawnymi: prośbę o fakturę.
   Jeśli przestrzeń nie ma jeszcze danych prawnych, panel ją wyłącza i kieruje najpierw do
   **Workspaces**.
6. Sprawdź Order Summary, wpisz kod promocyjny, jeśli go masz, zaakceptuj regulamin
   i zrzeczenie się prawa odstąpienia (TOS 4.3), a następnie wybierz **Pay**.

Po powrocie z operatora płatności baner w Billing informuje o wyniku: **Payment
successful**, **Confirming your payment** dla płatności kartą oczekujących na weryfikację
banku albo **Payment cancelled**. Płatności kryptowalutowe wracają z banerem sukcesu
i pozostają oczekujące do potwierdzenia. Oczekujące doładowania kryptowalutowe zostają
w tabeli transakcji z akcją **Continue** lub **Pending**. Wybierz **Continue**, aby wrócić
do płatności, gdy link jest dostępny.

Więcej: [Płatności i portfel](/pl/docs/billing/payments/).

## Wdróż pierwszy VPS

1. Wybierz **Deploy New** w menu bocznym albo **+** na górnym pasku.
2. Wybierz klasę (**Cost-Optimized**, **Regular Performance** lub **Dedicated**)
   albo skonfiguruj kształt samodzielnie. Prowadzone kroki to Start, Size, Shape, Image
   and access, Placement, Add-ons i Review.
3. Wybierz rodzinę i wersję systemu operacyjnego. Szablony Windows wymagają klas
   **Dedicated** dla CPU i RAM, co najmniej **2 vCPU**, **8 GiB RAM** i **100 GB dysku**,
   i korzystają z 180-dniowej licencji ewaluacyjnej. VoxiHost nie sprzedaje licencji
   Windows.
4. Podaj **Instance name** (staje się hostname) i **Root password** albo wygeneruj hasło
   lub użyj klucza SSH, jeśli obraz obsługuje SSH.
5. Wybierz region i strefę dostępności. Strefy bez wolnych miejsc są wyszarzone.
6. Opcjonalnie dodaj dodatki, takie jak sieć prywatna, dodatkowe adresy IPv4 lub IPv6,
   automatyczne kopie zapasowe, snapshoty na żądanie albo wirtualny TPM 2.0.
7. Sprawdź podsumowanie zamówienia, w tym **Monthly cap** oraz stawkę za godzinę i sekundę
   działania. Wybierz **Deploy instance**, zaakceptuj Terms of Service w **Before you
   deploy** i wybierz **Accept and deploy**.

Nowa instancja pojawia się w **VPS Instances** ze statusem `queue`, potem `installing`,
a na końcu `running`. Instalacja zwykle kończy się w kilka minut. Pełny opis opcji
i komunikatów błędów: [Wdrażanie VPS](/pl/docs/platform/deploy-vps/).

## Połącz się z serwerem

- **Console**: otwórz instancję, przejdź do **Console** i wybierz **Connect to console**,
  aby dostać sesję VNC, gdy instancja działa. Ta sama zakładka pokazuje **Default user**
  i **Default password** (albo **Fallback password**, gdy zainstalowano klucze SSH).
- **SSH**: szablony linuksowe przyjmują `ssh <default user>@<public-ip>` z hasłem roota
  lub hasłem zapasowym. Dokładne polecenie jest widoczne w zakładce Console razem
  z publicznym adresem IP.
- **RDP**: gdy szablon obsługuje Remote Desktop, zakładka Console pokazuje adres IPv4
  w wierszu RDP. Połącz się danymi widocznymi w tej samej zakładce.

## Zabezpiecz serwer

- Włącz uwierzytelnianie dwuskładnikowe w **Account → Security**.
- Dodaj reguły przychodzące w zakładce **Firewall** instancji. VoxiShield chroni sieć, ale
  o tym, jakie porty są wystawione, decydujesz Ty.
- Włącz Automatic Backups albo zrób ręczny snapshot przed większymi zmianami.
- Utwardź system operacyjny: poradniki SSH i firewalla znajdziesz na
  [/pl/guides/](/pl/guides/), na przykład
  [Jak zabezpieczyć SSH na Ubuntu i Debian](/pl/guides/jak-zabezpieczyc-ssh-ubuntu-debian/).
