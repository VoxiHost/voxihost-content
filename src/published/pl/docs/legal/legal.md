---
image: /assets/images/docs/pl/legal/og-image.png
title: "Dokumenty prawne i akceptacja"
description: "Które dokumenty dotyczą Twojego konta, jak dociera do Ciebie nowa wersja i co panel zapisuje przy akceptacji."
date: '2026-11-10'
updated: '2026-12-21'
translationKey: legal
locale: pl
status: published
section: docs
group: account
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---

## Które dokumenty obowiązują

Korzystanie z VoxiHost oznacza akceptację czterech dokumentów:

| Dokument | Czego dotyczy |
|---|---|
| Regulamin świadczenia usług | Umowa o świadczenie usługi |
| Polityka prywatności | Jakie dane osobowe przetwarzamy i po co |
| Umowa SLA | Zobowiązania dostępności i rekompensaty |
| Polityka uczciwego korzystania | Do czego współdzielony host może, a do czego nie może służyć |

Przestrzeń firmowa akceptuje dodatkowo Umowę powierzenia przetwarzania danych
(DPA), bo gdy przetwarzamy dane firmy jako podmiot przetwarzający, potrzebne są
odrębne warunki. DPA dotyczy każdej przestrzeni firmowej, w której jesteś aktywnym
członkiem z rolą **Owner**, raz na przestrzeń.

Każdy dokument ma numer wersji w formacie `YYYY.MM`, czyli miesiąc zmiany
opublikowanego tekstu. Opublikowane dokumenty są podlinkowane w stopce każdej
strony serwisu.

## Akceptacja nowej wersji

Gdy wersja obowiązującego dokumentu zostanie opublikowana z datą wejścia w życie,
panel prosi o jej akceptację, zanim wrócisz do panelu:

1. Zaloguj się jak zwykle.
2. Jeśli czeka wersja do przyjęcia, trafisz na stronę potwierdzenia o tytule
   **Confirmation Required | VoxiHost Panel** zamiast do panelu. Strona pokazuje
   etykietę **Action Required**, tytuł dokumentu, tekst wersji oraz, dla dokumentu
   przestrzeni, przestrzeń, której dotyczy.
3. Potwierdź przyciskiem potwierdzenia dokumentu. Przycisk zwykle ma napis
   **Confirm and Continue**; dokument może ustawić własną etykietę, np. **Accept and
   Continue**. Pod przyciskiem jest opcja **Do not wish to accept? Log Out**.
4. Pokazuje się następny oczekujący dokument, jeśli jest; w przeciwnym razie panel się
   otwiera i działa jak zwykle.

Oczekująca akceptacja nie zawiesza usługi i nie wstrzymuje odnowienia; blokuje
tylko panel. Gdy dokument oczekuje, każda strona panelu przekierowuje na stronę
potwierdzenia, a narzędzia połączone przez API otrzymują HTTP 403 z komunikatem
`Pending acceptance required.` do czasu zapisania akceptacji. Wylogowanie jest
wyłączone z blokady, więc możesz odmówić, wylogowując się.

Akceptacja jest idempotentna. Ponowne wysłanie tego samego potwierdzenia — podwójny
klik, odświeżenie albo nieaktualna strona — niczego nie zapisuje drugi raz i zwraca
`Already accepted or not required.`

## Co zapisuje akceptacja

Dla każdej akceptacji panel przechowuje:

- dokument i jego wersję,
- datę i godzinę,
- przestrzeń, gdy dokumentem jest DPA,
- Twój adres IP i identyfikator przeglądarki (user agent).

Adres IP i identyfikator przeglądarki są zapisywane zaszyfrowane. Istnieją po to, by spór można było
rozstrzygnąć tym samym dowodem dla obu stron: jaki tekst, jaka wersja, kiedy.

Akceptacja późniejszej wersji nigdy nie nadpisuje zapisu wcześniejszej. Każda
wersja jest zapisana osobno, więc historię można odczytać po kolei.

## Jak dociera do Ciebie nowa wersja

O zmianie informujemy co najmniej 30 dni przed jej wejściem w życie, żeby było
czas ją przeczytać. Objęci nią klienci otrzymują powiadomienie w panelu oraz e-mail
z nazwą dokumentu i datą, od której jest wiążący.

Wersja, którą akceptujesz, jest wersją zapisaną.

## Jak sprawdzić, co zaakceptowałeś

Dokładny zestaw z wersjami i datami jest częścią eksportu danych opisanego w
[Profil i preferencje](/pl/docs/account/settings/).

## Dokumenty firmowe

Prośba o fakturę kopiuje dane przestrzeni zapisane w tej chwili, więc popraw dane
prawne i adres do faktur przed jej złożeniem. Wystawionej faktury nie przepisujemy:
korekta powstaje jako odrębny dokument.

## Gdy dokument jest nieczytelny

Opublikowane dokumenty są podlinkowane w stopce serwisu. Jeśli link zwraca brak
strony, podaj obsłudze dokument i wersję ze strony potwierdzenia, zamiast
akceptować w ciemno, bo wersja, którą akceptujesz, jest wersją zapisaną.
