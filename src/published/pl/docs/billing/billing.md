---
image: /assets/images/docs/pl/billing/og-image.png
title: "Płatności i portfel"
description: "Kredyty, doładowania, historia transakcji, dokumenty, auto-doładowanie i to, jak rozliczenie za użycie utrzymuje usługi w działaniu."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: billing
locale: pl
status: published
section: docs
group: billing
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---


## Portfel i kredyty

VoxiHost działa w modelu przedpłaconym. Portfel przechowuje **Credits**; **1 kredyt =
1,00 PLN**. Panel pokazuje też przybliżoną wartość w wybranej walucie, przeliczoną kursami NBP
(kursy walutowe Narodowego Banku Polskiego).

- Wdrożenie, działanie i zmiana usługi pobierają kredyty z salda.
- Usługi są rozliczane za użycie i działają, dopóki saldo pokrywa ich zużycie; zobacz
  [Zasady przedpłaty i zawieszenie](#zasady-przedplaty-i-zawieszenie).

Portfel należy do **aktywnej przestrzeni**, a nie do całego konta, więc firma i przestrzeń
prywatna mają osobne salda. Przełączenie przestrzeni zmienia pokazywane saldo, a opłaty zawsze
pobiera portfel tej przestrzeni, do której należy usługa. Opisuje to strona
[Przestrzenie robocze](/pl/docs/account/workspaces/).

Otwórz **Billing**, aby zobaczyć saldo, akcję **Add Credits**, wydatki, dokumenty i auto-doładowanie.
Strona dzieli się na zakładki: **Overview**, **Payments**, **Credit activity**, **Services** i
**Auto top-up**. Billing mogą otworzyć właściciel przestrzeni, administratorzy i członkowie
rozliczeniowi; dodanie kredytów wymaga dodatkowo uprawnienia do doładowania wybranej przestrzeni.

## Doładuj kredyty

1. W **Billing** wybierz **Add Credits**.
2. Wybierz pakiet i przejdź dalej.
3. Wybierz operatora płatności: **Stripe** (karty i metody lokalne) albo **Crypto**. Metody i
   kwoty minimalne opisuje [Doładowywanie kredytów](/pl/docs/billing/payments/payment-methods/).
4. Wybierz przestrzeń, do której należy doładowanie. Przestrzeń z niekompletnymi danymi prawnymi
   jest niedostępna i pokazuje **Add legal details in Workspaces first**. Przestrzeń prywatna
   pokazuje **Payment confirmation for this workspace**, a przestrzeń firmowa z kompletnymi
   danymi prawnymi — **Invoice request for this workspace**.
5. Sprawdź **Order Summary** — **You Receive**, **Credited to**, **Payment Provider** i
   **Total to Pay** — i opcjonalnie wpisz **Promo code**. Pasujący kod dodaje kredyty do tego
   doładowania; kod cashback otwiera okno nagrody dla przestrzeni.
6. Zaakceptuj regulamin, a następnie zaznacz zgodę na natychmiastową aktywację kredytów i
   potwierdź informację o **14-dniowym prawie odstąpienia**. Kredyty działają od razu, żeby można
   było z nich korzystać. Ta zgoda nie odbiera prawa odstąpienia: przy odstąpieniu w ciągu 14 dni
   płacisz tylko za faktycznie wykorzystane usługi, a reszta zostaje zwrócona.
7. Dokończ płatność u operatora. Kasa odrzuca też płatność, gdy wybrany kraj rozliczeniowy jest
   objęty sankcjami.

Po powrocie od operatora baner informuje o wyniku:

- **Payment successful** — saldo zostało doładowane; zmiana może pojawić się po chwili.
- **Confirming your payment** — płatność kartą jest weryfikowana przez bank albo płatność
  kryptowalutowa wróciła z faktury hostowanej. Saldo zmienia się po potwierdzeniu; płatność
  kartą, której nie da się zweryfikować, nic nie pobiera.
- **Payment cancelled** — nie pobrano środków ani nie dodano kredytów.

Doładowania kryptowalutowe pozostają oczekujące do potwierdzenia transakcji sieciowej przez
NOWPayments; wtedy kredyty są dodawane.

## Transakcje

**Payments** i **Credit activity** pokazują jeden rejestr podzielony według rodzaju. **Payments**
wymienia doładowania i zwroty środków, z sumami **Top-ups**, **Paid back** i **Documents**.
**Credit activity** wymienia rozliczane zużycie i inne obciążenia kredytami, z sumami
**Credits spent** i **Credits added**.

- Otwórz **Filters** i wybierz **30 days**, **90 days** albo **All time**; kontrolka pokazuje
  **Last 30 days**, **Last 90 days** lub **All time**.
- Kolumny to **Transaction**, **Date**, **Method**, **Amount** oraz w **Payments** **Document**.
  Kliknij nagłówek kolumny, aby sortować, i użyj **Load older**, aby wczytać wcześniejsze wiersze
  spoza pierwszej strony.
- Rozliczane obciążenia są grupowane według usługi i dnia i mają odznakę, np. **3 charges**.
  Wybierz wiersz, aby otworzyć panel szczegółów i wczytać pojedyncze obciążenia.
- Oczekujące doładowania kryptowalutowe są przygaszone i pokazują **Continue**. Wybierz wiersz,
  aby otworzyć stronę płatności w nowej karcie i dokończyć płatność.
- Wybierz inny wiersz, aby otworzyć panel szczegółów z kwotą (**Credited** lub **Charged**),
  statusem, **Description**, **Date**, **Method**, **Amount paid**, **Reference** i **Documents**.
- Puste listy pokazują **No payments in this period**, **No Credit activity in this period** lub
  **No transactions in this period**.

## Dokumenty i faktury

Każde rozliczone doładowanie ma dokument w panelu transakcji:

- Przestrzeń prywatna tworzy **Payment confirmation** z opisem „Proves this payment was made. Not a
  VAT invoice.” Dokument używa imienia i nazwiska z profilu.
- Przestrzeń firmowa tworzy żądanie faktury w chwili rozliczenia płatności i używa nazwy prawnej
  firmy, NIP, adresu, miasta, kodu pocztowego i kraju z Workspaces. Kasa płatności opisuje je jako
  **Invoice request for this workspace**.

W sekcji **Documents** płatności:

- Faktura oczekująca na wystawienie pokazuje **Requested. Usually issued within 15 days.** oraz
  etykietę **Requested**.
- Odrzucone żądanie pokazuje **Rejected**.
- Gdy żądania nie ma, **Request invoice** jest dostępne dla doładowania prywatnego w ciągu
  3 miesięcy od końca miesiąca płatności; termin widnieje obok akcji. Płatność z kompletnym
  profilem firmowym tworzy żądanie przy rozliczeniu. Płatność niekwalifikująca się jest tak
  opisana.
- Wystawiona faktura pokazuje numer KSeF i oferuje **Download PDF**; obok faktury widnieje
  możliwość pobrania z KSeF.
- Wiersze **Credit note** pojawiają się, gdy wystawiono notę kredytową.

Dokumenty pokazują sprzedawcę, nabywcę, metodę płatności i pozycje. Przed płatnością utrzymuj dane
prawne przestrzeni firmowej w Workspaces w aktualnym stanie: są one zapisywane w dokumencie. Jeśli
dane na istniejącym dokumencie są błędne, popraw najpierw przestrzeń, a potem zapytaj support
o ponowne wystawienie dokumentów historycznych.

## Przegląd rozliczeń i waluta preferowana

Zakładka **Overview** pokazuje saldo, jego zapas (np. **About 12 days of runway** albo **Over a
year of runway**), ewentualne kredyty bonusowe (wydawane przed kredytami opłaconymi, z datą
wygaśnięcia, jeśli jest ustawiona) oraz wskaźniki:

- **Monthly total** — bieżące miesięczne tempo kosztu przy obecnym zużyciu, z **At current
  usage** i odpowiednikami **Credits/h · Credits/s**.
- **Added** — kredyty dodane **This month**.
- **Spent** — kredyty wydane **This month**.

Wykres **Spending** pokazuje kredyty wydane w pełnych miesiącach, bieżącym miesiącu i prognozę na
kolejne miesiące według ostatniej średniej lub bieżącego tempa.

Walutę preferowaną (PLN, EUR lub USD) ustawia się w preferencjach profilu; określa ona wyświetlane
ceny, dostępne metody płatności i walutę obciążenia przy doładowaniach. Kredyty pozostają
denominowane w PLN.

Zakładka **Services** pokazuje **Charged in <month>**, **Monthly total** i **Lifetime** oraz
pogrupowaną tabelę aktywnych i zarchiwizowanych usług z kolumnami **Service**, **Status**,
**Monthly total** i **Charged**. Akcja szczegółów pokazuje rozbicie dla usługi.

## Auto-doładowanie

Auto-doładowanie zasila portfel z zapisanej karty. Przy konfiguracji nic nie jest pobierane,
a funkcję można w każdej chwili wyłączyć. Kartę zapisuje Stripe, nigdy VoxiHost.

1. Otwórz zakładkę **Auto top-up** i wybierz **Set up auto top-up**.
2. Wybierz wyzwalacz: **Low balance**, **Below a value** albo **On a schedule**.
3. Wybierz **What to buy** — pakiet, za który płaci karta — i ustaw maksymalną liczbę pakietów
   w miesiącu kalendarzowym. Karta nigdy nie zostanie obciążona ponad ten miesięczny limit.
4. Potwierdź zgodę na obciążanie zapisanej karty i wybierz **Continue to card**. Dokończ stronę
   karty w Stripe.

Po powrocie **Card received** potwierdza zapisanie karty; **No card saved** oznacza, że
konfiguracja się nie zakończyła. Aktywna reguła pokazuje **Change rule**, zapisaną kartę (lub
**No card saved**), wyzwalacz, pakiet i limit oraz akcję **Turn off**. Gdy wyzwalacz zadziała,
zapisana karta jest obciążana ceną pakietu bez dodatkowego potwierdzenia. Dwie nieudane płatności
z rzędu wstrzymują regułę i wysyłają e-mail; strona Billing pokazuje wtedy **Auto top-up is
paused**, a szczegóły nieudanej płatności mówią **The charge did not go through**. Wyłączenie
auto-doładowania zatrzymuje automatyczne uzupełnianie i zapomina zapisaną kartę; usługi działają
dalej.

Karta jest obciążana w walucie pokazanej podczas konfiguracji, która może się różnić od waluty
preferowanej do wyświetlania; bank może przeliczyć kwotę.

## Zasady przedpłaty i zawieszenie

- Nie ma auto-renew, **Extend Instance**, **Next Renewal** ani **Billing Scheme**. Usługi
  rozliczane za użycie są opłacane za sekundę działania, a **Monthly cap** jest górnym limitem, nie
  opłatą. Usunięcie usługi kończy jej licznik.
- Zatrzymanie instancji rozliczanej za użycie zatrzymuje opłaty za CPU i pamięć; dysk i ewentualne
  płatne publiczne adresy pozostają płatne. Pierwszy adres IPv4 i pierwszy adres IPv6 są wliczone.
- E-maile o niskim saldzie są wysyłane, gdy przewidywany zapas spadnie do **3 dni**, a potem
  ponownie do **1 dnia**. Próg jest zapamiętywany na portfelu przestrzeni, więc częściowe
  doładowanie nie powtarza już wysłanego ostrzeżenia.
- Gdy saldo nie pokrywa segmentu rozliczeniowego, pierwszy niedobór daje **48-godziny okresu
  łaski**: instancja działa dalej, żeby zdążyć doładować. Łaska przysługuje raz na usługę;
  kolejny niedobór zawiesza instancję. Zawieszona instancja przestaje obsługiwać ruch.
- Instancja pozostawiona w zawieszeniu zostaje usunięta wraz z danymi po **7 dniach**. Doładuj
  przestrzeń, do której należy usługa, i przywróć ją z zakładki Overview instancji; jeśli nadal
  jest zawieszona, otwórz zgłoszenie. Zobacz [Rozliczenie za użycie](/pl/docs/billing/hourly/).

## Gdy coś wygląda źle

- **Doładowanie opłacone, ale brak kredytów**: sprawdź **Payments**. Kryptowaluty pozostają
  oczekujące do potwierdzenia w sieci; użyj **Continue**, aby otworzyć fakturę. Jeśli wiersz jest
  zakończony, a saldo się nie zmieniło, otwórz zgłoszenie z datą transakcji, kwotą, referencją
  i numerem dokumentu.
- **Instancja zawieszona po doładowaniu**: sprawdź, czy doładowanie trafiło do przestrzeni, do
  której należy instancja. Przestrzeń z niekompletnymi danymi prawnymi nie przyjmie doładowania,
  a rola bez uprawnienia do doładowania nie zapłaci. Następnie przywróć instancję i otwórz
  zgłoszenie z nazwą instancji, jeśli nadal jest zawieszona.
- **Błędne dane firmy na dokumencie**: popraw dane prawne w przestrzeni firmowej w Workspaces,
  a potem zapytaj support o ponowne wystawienie dokumentów historycznych.

## FAQ rozliczeń

**Jak przeliczana jest waluta?**
Ceny i doładowania używają wybranej waluty (PLN, EUR lub USD). Panel pokazuje przybliżone
wartości według kursów NBP i zapisuje odpowiednik w PLN do rozliczeń.

**Dlaczego usługa została zawieszona?**
Portfel nie pokrył segmentu rozliczeniowego. Pierwszy niedobór ma 48-godziny okres łaski, potem
instancja zostaje zawieszona. Doładuj przestrzeń, do której należy instancja, i przywróć usługę.

**Czy wystawiacie faktury firmowe?**
Tak. Uzupełnij przestrzeń firmową nazwą prawną, NIP-em, adresem, miastem, kodem pocztowym i
krajem, a potem doładuj z wybraną przestrzenią. Doładowanie prywatne może zamówić fakturę w ciągu
3 miesięcy od końca miesiąca płatności.

**Jaki operator obsługuje płatności?**
Stripe dla kart i metod lokalnych oraz NOWPayments dla kryptowalut, jeśli są oferowane. Zobacz
[Doładowywanie kredytów](/pl/docs/billing/payments/payment-methods/).

**Czy mogę otrzymać zwrot?**
Zachowujesz 14-dniowe prawo odstąpienia opisane przy kasie; odstąpienie oznacza płatność tylko za
faktycznie wykorzystane usługi i zwrot reszty. Support może zwrócić doładowanie kartą przez Stripe,
a zwrot kryptowalutowy jest rejestrowany, gdy zgłosi go NOWPayments (zwrot całej płatności).
Kredyty przyznane za zwróconą kwotę są usuwane. Niewykorzystany opłacony czas kwalifikującej się
usługi przedpłaconej można odzyskać z jej strony usunięcia; pokazuje ona kwotę, a Twoja rola musi
mieć uprawnienie do zwrotów — w przeciwnym razie poproś najpierw członka rozliczeniowego. Reklamacje
rozliczeniowe składasz przez support (kategoria **Complaint (reklamacja)**); uznana reklamacja może
skutkować zwrotem kredytów, przedłużeniem usługi lub innym uzgodnionym rozwiązaniem. Niewykorzystane
kredyty nie są wypłacane w gotówce: przy zakończeniu konta mogą zostać wydane jako bezterminowy kod
promocyjny zgodnie z regulaminem.
