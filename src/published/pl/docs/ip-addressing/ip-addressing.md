---
image: /assets/images/docs/pl/ip-addressing/og-image.png
title: Adresy IP
description: "IPv4 i IPv6 w VoxiHost: wliczone adresy, limity i opłaty za dodatkowe adresy, ustawianie adresu głównego i zwalnianie adresu."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: ip-addressing
locale: pl
status: published
section: docs
group: platform
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---

## IPv4 i IPv6 w VoxiHost

Każda instancja otrzymuje główny publiczny adres IPv4 zawarty w cenie usługi. Pierwszy
adres IPv6 również jest zawarty w cenie usługi, gdy IPv6 jest obecne. Dodatkowe adresy są
dostępne przy wdrożeniu i w zakładce **Network** instancji, a opłata za nie jest naliczana
za adres według aktualnego cennika. Adresy prywatne to osobna funkcja: zobacz
[Sieć](/docs/platform/networking/).

Adresy są przypisane do instancji, a nie do Twojego konta.

## Limity i rozliczanie

Poniższa tabela pokazuje, co jest zawarte w cenie i jak naliczana jest opłata za każdy adres.

| Pozycja | Limit | Opłata |
|---|---|---|
| Główny IPv4 | 1 na instancję | Zawarty w cenie usługi |
| Dodatkowe IPv4 | Do 5 dodatkowych na instancję (6 IPv4 łącznie z głównym) | Za adres, rozliczane za sekundę |
| Pierwszy IPv6 | 1 na instancję | Zawarty w cenie usługi, gdy IPv6 jest obecne |
| Dodatkowe IPv6 | Do 5 dodatkowych ponad pierwszy adres w cenie (6 IPv6 łącznie) | Za adres, rozliczane za sekundę |
| Adres sieci prywatnej | 1 na instancję | Zawarty przy 1 Gbps. Szybsze poziomy są płatne |

Przy wdrożeniu selektor **Extra IPv4 addresses** oferuje 0–5 dodatkowych adresów ponad
główny adres w cenie. Selektor **Extra IPv6 addresses** ustawiony na **0** nie dodaje IPv6.
Wybór **1–5** dodaje pierwszy adres IPv6 w cenie plus tyle dodatkowych adresów, a płatne są
wyłącznie dodatkowe.

Limity workspace ograniczają też dodatkowe adresy IPv4: domyślnie **Business** pozwala na
5 dodatkowych na instancję i 10 w całym workspace, a **Education** na 5 na instancję i 5 w
całym workspace. Inne typy workspace mogą mieć inne limity. Panel egzekwuje limity
obowiązujące w bieżącym workspace.

## Dodawanie adresów

Dodatkowe adresy można dodać przy wdrożeniu albo po nim:

1. Otwórz instancję i wybierz **Network**.
2. Wybierz **Add an address** i wybierz **IPv4** albo **IPv6**.
3. Sprawdź **New monthly total** oraz stawki za godzinę i za sekundę. Pierwszy adres IPv6
   jest w cenie, gdy instancja go nie ma. Z góry nic nie jest pobierane, a opłata za adres
   jest naliczana za sekundę do miesięcznego limitu.
4. Zaznacz zgodę, jeśli dodanie jest płatne, a następnie wybierz **Add IPv4 address** albo
   **Add IPv6 address**.

Adres jest przydzielony i dopisany do listy dozwolonych od razu. Cloud-init zapisuje jeden
adres na interfejs, więc dodatkowe adresy trzeba skonfigurować w systemie operacyjnym.
Zrestartuj działającą instancję, aby nowy adres się pojawił. W przeciwnym razie pojawi się
przy następnym uruchomieniu.

## Zwalnianie adresów

Głównego adresu nie można zwolnić. Aby usunąć dodatkowy adres, wybierz **Release address** na
jego kafelku i potwierdź **Release IPv4 address** albo **Release IPv6 address**.

- Czas już wykorzystany nie jest zaliczany.
- Adres wraca do puli natychmiast i nie można go odzyskać.
- Działająca instancja utrzymuje adres na interfejsie do restartu.

## Ustawianie adresu głównego

Zakładka **Network** oznacza główny adres znacznikiem **Primary**. Na dodatkowym adresie
tej samej rodziny wybierz **Make primary**, aby go awansować. Stary główny staje się
dodatkowym.

Główny adres to domyślny adres źródłowy ruchu wychodzącego. Zmieniaj go ostrożnie:

- Zaktualizuj rekordy DNS wskazujące na stary adres.
- Zaktualizuj listy dozwolonych w zdalnych usługach.
- Sprawdź konfigurację poczty, jeśli instancja wysyła e-maile.
- Sprawdź reguły zapory i każdą usługę powiązaną ze starym adresem.

## Konfiguracja adresów w systemie

Panel przypisuje adresy do instancji. System operacyjny i tak musi być skonfigurowany, aby
korzystać z dodatkowych adresów. Zwykle oznacza to dodanie ich do interfejsu sieciowego lub
konfiguracji usługi, a potem restart, aby interfejs został odbudowany. Jeśli nie jesteś
pewien, kieruj się dokumentacją sieciową swojej dystrybucji i trzymaj otwartą konsolę na
wypadek, gdy zmiana zerwie połączenie.

## Kiedy kontaktować się z supportem

- Pula adresów zgłasza brak dostępnego adresu danej rodziny na hoście.
- Adres zaginął lub utknął na `Pending`, gdy instancja jest `running` i została odświeżona.
- Uważasz, że adres jest na liście blokad: dołącz adres, usługę, która go zgłasza, oraz
  dokładny komunikat.
- Potrzebujesz przenieść adres między instancjami: robi to support, nie panel.
- Potrzebujesz wyższego limitu adresów w workspace niż pokazany w panelu.
