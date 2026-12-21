---
image: /assets/images/docs/pl/voxishield/og-image.png
title: "VoxiShield: zapora sieciowa w panelu"
description: "Jak działa dwuwarstwowa ochrona DDoS VoxiShield, jak łączy się z regułami firewalla i co robić w trakcie ataku."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: voxishield
locale: pl
status: published
section: docs
group: security
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---


## Co chroni VoxiShield

VoxiShield to ochrona sieciowa działająca przed instancjami. Filtruje złośliwy ruch, zanim
dotrze do serwera, więc ataki wolumenowe i protokołowe nie zużywają pasma ani CPU instancji.

Działa zawsze. Nie włączasz jej per instancja i nic nie trzeba instalować w serwerze.

## Jak działają dwie warstwy

Panel opisuje VoxiShield jako dwie warstwy:

- **Warstwa 1: sieć brzegowa.** Ruch jest analizowany i czyszczony na brzegu sieci, na
  brzegu PletX, zanim dotrze do instancji. To zatrzymuje duże zalewy, które w innym wypadku
  przeciążyłyby łącze. Ochrona brzegowa mierzy ten ruch i pozwala zarządzać filtrami na
  brzegu.
- **Warstwa 2: firewall na węźle.** Firewall, którym sterujesz w zakładce **Firewall**,
  działa na węźle instancji: reguły przychodzące, kontrola wychodząca, filtry GeoIP/ASN,
  Threat Shield i limity.

Warstwa 1 chroni sieć. Warstwa 2 decyduje, jaki ruch instancja przyjmuje. Uzupełniają się:
czyszczenie na brzegu nie wie, że powinny być otwarte trzy porty, a reguły portów nie
pochłoną bardzo dużego zalewu.

## Ochrona brzegowa

Podzakładka **Edge protection** pokazuje warstwę 1 dla wybranego adresu:

- Trzy wskaźniki u góry: **Passed traffic**, **Dropped traffic** i **Attacks tracked** dla
  wybranego zakresu.
- Selektor **Range** z okresami **10M**, **1H**, **1D** i **1W** oraz przycisk odświeżania
  telemetrii brzegu.
- Wykres **Passed and dropped** za wybrany okres. Jeśli próbek jest jeszcze za mało, wykres
  to sygnalizuje.
- **Edge filters**: dedykowane filtry warstwy 1 dla znanych aplikacji i własnych portów na
  adresie. PletX uczy się filtrów z ruchu, a własne możesz dodać przyciskiem **Add rule**.
  Wybierz **Application** dla znanego profilu albo **Custom rule** dla ogólnego filtra TCP
  lub UDP; podaj jeden port na filtr (1-65535), a ten sam port dodaj osobno dla TCP i UDP.
  Reguły własne przyjmują opcjonalne parametry dostrajania; puste pola używają wartości
  domyślnych brzegu.

Usunięcie filtra brzegowego nie blokuje portu. Usuwa tylko jego dedykowane dostrojenie.
Filtry brzegowe są oddzielone od sekcji firewalla węzła w tej samej zakładce.

Ruch zatrzymany w warstwie 1 nie pojawia się w **Blocked IPs**. Jeśli legalny gość zostaje
odrzucony na brzegu, przyczyną jest filtr brzegowy albo sama ochrona brzegu, a nie reguły
warstwy 2.

## Ochrona w każdej usłudze

VoxiShield jest częścią każdej usługi: nie ma osobnego planu ochrony DDoS do dokupienia,
a każda klasa zasobów otrzymuje te same dwie warstwy i te same mechanizmy firewalla.
Przepustowość i ewentualne rozszerzenia opisuje strona produktu VoxiShield. Jeśli
spodziewasz się bardzo dużego ataku, potwierdź wolumen z supportem przed wdrożeniem.

## VoxiShield a firewall instancji

VoxiShield nie zastępuje reguł firewalla. Otwarte porty nadal są Twoją decyzją:

- Reguły przychodzące decydują, które źródła i porty docierają do instancji.
- Globalna polityka przychodząca ustawia domyślne zachowanie dla ruchu bez dopasowanej reguły.
- Kontrola wychodząca ogranicza ruch z instancji: w tym blokadę portu SMTP 25, którą
  zdejmuje się po weryfikacji KYC.

Zacznij od domyślnego blokowania i otwieraj tylko rzeczywiście obsługiwane porty. Zobacz
[Reguły firewalla](/pl/docs/security/firewall-rules/) i
[Dokumentację reguł](/pl/docs/security/firewall-rules/rule-reference/).

## W trakcie ataku

1. Potwierdź objaw: opóźnienia, utrata pakietów lub niedostępność dotykająca instancję, ale
   nie panel.
2. Zanotuj czas rozpoczęcia, docelowy adres IP i wzorzec ruchu, jeśli widzisz go
   w monitoringu.
3. Otwórz zgłoszenie z tymi danymi i nazwą instancji.
4. Nie wyłączaj reguł firewalla w panice. Sprawdź **Edge protection** dla ruchu zatrzymanego
   w warstwie 1; ruch odrzucony w warstwie 2 pojawia się w **Blocked IPs**, gdzie **Analyze
   IP State** wyjaśnia przyczynę.

## Fałszywe alarmy

Jeśli legalni użytkownicy są blokowani:

- Najpierw sprawdź **Edge protection** pod kątem odrzuceń warstwy 1: nie pojawiają się
  w **Blocked IPs**.
- Dla warstwy 2 otwórz **Blocked IPs**, wpisz adres IPv4 i wybierz **Analyze IP State**.
  Wynik **Security policy audit** pokazuje, czy wpływ miał limit połączeń, GeoIP, ASN czy
  Threat Shield, i pozwala zdjąć ban limitu przyciskiem **Release now**.
- Przejrzyj filtry GeoIP i ASN: filtr kraju lub sieci może być zbyt szeroki.
- Przejrzyj limity; zbyt niski próg może banować normalne skoki ruchu.
- Jeśli blokada pochodzi z brzegu sieci, a nie z Twoich reguł, otwórz zgłoszenie z adresem
  źródłowym i oknem czasu.
