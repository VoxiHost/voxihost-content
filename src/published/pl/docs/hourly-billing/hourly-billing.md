---
image: /assets/images/docs/pl/hourly-billing/og-image.png
title: Rozliczenie za użycie
description: "Jak instancje VPS rozliczane za użycie są naliczane za sekundę z miesięcznym limitem, co się dzieje, gdy skończą się kredyty, i jakie dodatki obsługują."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: hourly-billing
locale: pl
status: published
section: docs
group: billing
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---


## Czym jest rozliczenie za użycie

Instancje rozliczane za użycie są przedpłacone: konfigurujesz procesory, pamięć,
dysk, klasy, przepustowość i dodatki, a płacisz za czas działania instancji. Formularz wdrożenia
pokazuje **Monthly cap** — górny limit konfiguracji — oraz wyceny **Credits per hour**, **Per
hour running**, **Per second running** i **If stopped**. W stopce widnieje **Monthly total**, a
podsumowanie przypomina **Billed per second, never above the monthly cap.** Rozliczanie zaczyna
się w chwili uruchomienia instancji.

Rozliczenie za użycie przydaje się do krótkich zadań, testów i projektów, które długo
pozostają bezczynne i można je zatrzymać. Zatrzymanie zwalnia CPU i pamięć; dysk i ewentualne
publiczne adresy pozostają płatne.

## Jak naliczane są opłaty

- Stawka wynika z wybranych zasobów i dodatków; opłaty są pobierane z salda kredytów przestrzeni,
  do której należy instancja.
- Zużycie jest naliczane za sekundę działania. **Monthly cap** to górny limit opłaty za tę
  konfigurację w miesiącu, a nie przedpłata ani stała opłata.
- Każda działająca instancja ma własny licznik. Usunięcie instancji kończy licznik po
  zakończeniu operacji usunięcia; nie pozostaje uśpiona instancja rozliczana za
  użycie.
- Wycena **If stopped** pokazuje, co pozostaje płatne, gdy instancja jest zatrzymana: jej dysk
  i płatne publiczne adresy. CPU i pamięć nie są naliczane w czasie postoju.
- Pierwszy adres IPv4 i pierwszy adres IPv6 są wliczone. Dodatkowe publiczne adresy są
  rozliczane za sekundę z miesięcznym limitem według stawek w panelu.

Zasoby można zmieniać po wdrożeniu bez ponownego tworzenia instancji; zobacz
[Zmiana zasobów i dodatki](#zmiana-zasobow-i-dodatki). Dysk może tylko rosnąć, nigdy się
zmniejszyć.

## Zmiana zasobów i dodatki

Instancję rozliczaną za użycie można zmienić po wdrożeniu w **Overview** → **Shape configuration**
→ **Resize**. Instancja musi być zatrzymana przed zastosowaniem nowego kształtu; zmiana nie
działa na żywej ani zawieszonej maszynie. Możesz zmienić CPU, pamięć, klasy CPU i pamięci,
powiększyć dysk, zmienić wydajność dysku i przepustowość publiczną. Dysk może tylko rosnąć.
Zmienione zasoby są wyceniane według bieżącej karty stawek w chwili zastosowania, a miesięczny
limit jest przeliczany; niezmienione zasoby zachowują zablokowaną stawkę. Strona pokazuje stary
i nowy kształt przed zastosowaniem.

Instancje rozliczane za użycie obsługują dodatki samoobsługowe w zakładkach instancji:

- **Backups**: migawki na żądanie przez **Take snapshot** i kupowane sloty migawek, przechowywane
  przez okres retencji slotu (domyślnie 7 dni) i rozliczane za sekundę do miesięcznego limitu.
  **Weekly backups** to osobne tygodniowe archiwum z retencją 4, 13 lub 26 tygodni; nie zużywa
  slotu migawki.
- **Network**: **Enable private network** dodaje prywatny interfejs z wliczoną podstawową
  prędkością; wyższe prędkości prywatne wybiera się przez **Change speed**, są proporcjonalnie
  naliczane przy włączeniu lub zmianie i rozliczane za sekundę do miesięcznego limitu. Ruch
  prywatny zostaje w strefie i nie jest naliczany jako egress.
- **Public addresses**: **Add address** kupuje dodatkowe adresy IPv4 lub IPv6 według rodziny,
  rozliczane za sekundę do miesięcznego limitu; **Change address** przepina adres, a **Release
  address** go zwalnia. Pierwszy adres IPv4 i pierwszy IPv6 są wliczone zgodnie z powyższym
  opisem.

## Saldo, zawieszenie i usunięcie

Instancja rozliczana za użycie nie ma **Auto-Renew**, **Next Renewal**, **Extend Instance** ani **Billing
Scheme**. Nie ma stałej daty odnowienia ani przedpłaconego terminu ważności: działa, dopóki saldo
przestrzeni pokrywa jej zużycie, do wysokości miesięcznego limitu.

- E-maile o niskim saldzie są wysyłane, gdy przewidywany zapas spadnie do **3 dni**, a potem
  ponownie do **1 dnia**. Próg jest zapamiętywany na portfelu przestrzeni, więc częściowe
  doładowanie nie powtarza już wysłanego e-maila.
- Gdy saldo nie pokrywa segmentu rozliczeniowego, pierwszy niedobór daje raz na usługę
  **48-godziny okres łaski**, w którym instancja działa dalej, żeby zdążyć doładować.
- Jeśli niedobór wystąpi po wykorzystaniu okresu łaski, instancja zostaje zawieszona. Zawieszona
  instancja przestaje obsługiwać ruch. Doładuj przestrzeń, do której należy, i uruchom ją
  ponownie z zakładki **Overview**; jeśli nadal jest zawieszona, otwórz zgłoszenie.
- Zawieszona instancja jest przechowywana przez **7 dni**, a potem usuwana wraz z danymi.

Aby przestać płacić za instancję rozliczaną za użycie, usuń ją z **Danger Zone** przez **Delete** (lub
**Delete instance** na stronie usunięcia). Usunięcie wymaga zatrzymanej instancji i braku
trwającej reinstalacji; potwierdzasz je wpisaniem nazwy instancji i wybraniem **Delete
instance**. Dysk, adresy i slot instancji są zwalniane po zakończeniu usunięcia, a komunikat dla
instancji rozliczanej za użycie informuje, że rozliczanie wtedy się kończy i nie ma
niewykorzystanego opłaconego okresu do zwrotu. Usunięcie jest trwałe: najpierw zrób kopię,
migawkę lub eksport we własnym zakresie.

## Zmiana modelu rozliczenia

Instancja rozliczana za użycie korzysta wyłącznie z modelu rozliczania za zużycie. Nie ma akcji
**Billing Scheme** ani przedpłaconego cyklu do zmiany: zasoby zmieniasz przez **Resize** i
dodatki powyżej albo wdrażasz osobną instancję z potrzebną konfiguracją.
