---
image: /assets/images/docs/pl/account-settings/og-image.png
title: "Profil i preferencje"
description: "Zarządzaj danymi osobowymi, adresem rozliczeniowym, danymi firmy do faktur, powiadomieniami, walutą i eksportem danych."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: account-settings
locale: pl
status: published
section: docs
group: account
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---


## Dane osobowe

Otwórz **Account** na górnym pasku. Nagłówek pokazuje awatar, imię i nazwisko oraz e-mail.

Zakładka **Profile** zawiera:

- **Awatar**: wybierz obraz.
- **Personal Information**: imię i nazwisko, numer telefonu z wyborem kraju oraz datę urodzenia.
- **Billing Address**: wyszukiwanie adresu, ulica, miasto, kod pocztowy i kraj.

Data urodzenia jest ustawiana raz przy rejestracji i jest tylko do odczytu. Jeśli jest błędna,
napisz do supportu. Imię i nazwisko są blokowane po weryfikacji tożsamości. Jeśli wymagają
poprawy, skontaktuj się z supportem, zamiast tworzyć duplikat danych.

Adres rozliczeniowy trafia na potwierdzenia płatności i faktury, więc utrzymuj go aktualnym.

## Firma / B2B

Danych firmy nie edytuje się na stronie profilu. Przestrzeń **Business** przechowuje swoją
tożsamość prawną w zakładce **Company**: nazwę prawną, NIP, adres do faktur i e-mail do
powiadomień. Otwórz **Workspaces**, wybierz przestrzeń firmową i edytuj tam **Company**.
Zobacz [Przestrzenie robocze](/pl/docs/account/workspaces/).

Przy doładowaniu kredytów wybierz tę przestrzeń firmową w oknie doładowania, aby zamiast
potwierdzenia płatności zamówić fakturę. Utrzymuj dane zgodne z rejestrem podatkowym: faktury
muszą się zgadzać.

## Preferencje

Zakładka **Preferences** steruje:

- **System Notifications**: alerty o stanie instancji, aktualizacjach bezpieczeństwa i ważnych zdarzeniach konta.
- **Promotions & Updates**: marketing i ogłoszenia produktowe. Włączenie wymaga podwójnego potwierdzenia:
  panel wysyła e-mailem link potwierdzający ważny 7 dni, a Promotions pozostają wyłączone,
  dopóki go nie otworzysz. Wyłączenie działa od razu.
- **Billing Currency**: preferowana waluta (PLN, EUR lub USD), ustawiana przez
  **Preferred Currency**.

Preferowana waluta zmienia wyświetlane ceny i walutę obciążenia przy doładowaniach. Pakiety są
wyceniane w PLN, EUR i USD. Kredyt nadal ma wartość 1,00 PLN. Wiadomości o bezpieczeństwie
i płatnościach nie dają się całkowicie wyłączyć.

## Eksport danych RODO

Zakładka **Danger** zawiera **Export Account Data** z przyciskiem **Export**. Eksport wymaga
hasła i kodu bezpieczeństwa. Panel pobiera zabezpieczony PIN-em plik ZIP i wysyła PIN e-mailem.
Użyj go, aby otworzyć archiwum.

Eksport służy do uzyskania kopii danych konta. Nie jest kopią zapasową serwerów. Dane
instancji należą do Twoich własnych kopii.

## Usunięcie konta

Otwórz zakładkę **Danger** w **Account**, znajdź **Delete Account** i wybierz **Delete**. Świeże
konta bez aktywności (młodsze niż 48 godzin i bez usług, płatności, transakcji ani zgłoszeń) są
usuwane od razu. Starsze konta potwierdzają tożsamość (hasło i kod 2FA, jeśli włączone)
i otrzymują e-mailem jednorazowy link potwierdzający ważny 24 godziny. Otwórz go, aby zaplanować
usunięcie.

Przed usunięciem:

- Anuluj lub pozwól wygasnąć wszystkim usługom.
- Zakończ lub anuluj każdą otwartą prośbę o zwrot albo wypłatę.
- Usuń członków z każdej współdzielonej przestrzeni, której jesteś właścicielem.
- Poczekaj na zakończenie otwartego zgłoszenia `Data return (B2B)`.
- Pobierz potrzebne faktury i potwierdzenia płatności oraz wyeksportuj dane konta, jeśli chcesz zachować kopię.

Dane konta są usuwane w ciągu **30 dni** od usunięcia. Faktury i zapisy transakcji pozostają
zgodnie z wymogami prawa. Niewykorzystane kredyty służą tylko usługom i nie są wypłacane.

Konta, które nie logowały się przez **36 miesięcy**, nie mają aktywnych usług, otwartych
prośb o zwrot lub wypłatę ani otwartego zgłoszenia o zwrot danych, otrzymują **60 dni**
wcześniej ostrzeżenie w panelu i e-mailem, a następnie są usuwane zgodnie z regulaminem.
Niewykorzystane kredyty nie są wypłacane.
