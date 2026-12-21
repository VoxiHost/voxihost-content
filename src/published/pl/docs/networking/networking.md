---
image: /assets/images/docs/pl/networking/og-image.png
title: Sieć
description: "Sieć publiczna i prywatna VPS: główny adres IPv4 i wliczony IPv6, włączanie sieci prywatnej i zmiana prędkości."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: networking
locale: pl
status: published
section: docs
group: platform
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---

## Adresy publiczne

Każda instancja otrzymuje publiczny adres IPv4 oznaczony **Primary**, widoczny w nagłówku
instancji i w zakładce **Network**. Zakładka podsumowuje **Public addresses**, status
**Private network** oraz **Reachable**, czyli liczbę innych instancji w tej sieci prywatnej,
do których instancja ma dostęp.

- Wybierz adres, aby go skopiować.
- Główny adres jest oznaczony **Primary**. Jest zawarty w cenie usługi i nie można go zwolnić.
- Dodatkowe adresy mają **Make primary** i akcję **Release address**.
- Świeżo wdrożona instancja, której adres nie został jeszcze przypisany, może pokazywać
  `Pending`.

Zmiana głównego adresu wpływa na ruch wychodzący i wszystko, co polega na źródłowym IP, w
tym rekordy DNS i listy dozwolonych zdalnych usług. Po zmianie zaktualizuj te rekordy i
sprawdź konfigurację sieci w instancji.

## Dodawanie i zwalnianie publicznych adresów

Dodatkowe adresy IPv4 i IPv6 są samoobsługowe. Przy wdrożeniu możesz poprosić o dodatkowe
adresy. Po wdrożeniu otwórz zakładkę **Network** instancji i użyj kafelka **Add an address**.

1. Wybierz **Add an address** i wybierz **IPv4** albo **IPv6**.
2. Sprawdź **New monthly total** oraz stawki za godzinę i za sekundę. Pierwszy adres IPv6 na
   instancji, która go nie ma, jest w cenie. Dodanie IPv4 i kolejnych adresów IPv6 jest
   płatne. Z góry nic nie jest pobierane.
3. Zaznacz zgodę i wybierz **Add IPv4 address** albo **Add IPv6 address**.

Nowy adres jest przydzielony i dopisany do listy dozwolonych od razu. Cloud-init zapisuje
jeden adres na interfejs, więc dodatkowe adresy skonfiguruj wewnątrz gościa. Jeśli instancja
działa, zrestartuj ją, aby nowy adres się pojawił. W przeciwnym razie pojawi się przy
następnym uruchomieniu.

Aby usunąć dodatkowy adres, wybierz **Release address** na jego kafelku, przejrzyj
ostrzeżenie i potwierdź **Release IPv4 address** albo **Release IPv6 address**:

- Czas już wykorzystany nie jest zaliczany.
- Adres wraca do puli natychmiast i nie można go odzyskać.
- Działająca instancja utrzymuje adres na interfejsie do restartu.
- Głównego adresu nie można zwolnić.

Zmiany adresów mogą przeliczyć instancję według aktualnego cennika. Okno pokazuje nową
miesięczną sumę przed potwierdzeniem. Limity i opłaty za adresy znajdziesz w
[Adresy IP](/docs/platform/networking/ip-addressing/).

## Sieć prywatna

Sieć prywatna daje instancji adres w wewnętrznej sieci strefy, bez wystawiania go publicznie.
Dostęp mają tylko Twoje instancje w tej samej strefie. Ruch jest przełączany na hoście i
nigdy nie opuszcza centrum danych. Sam dodatek Private network jest bezpłatny, z **1 Gbps**
w cenie. Płatne są poziomy **2.5 Gbps** i **10 Gbps**.

Jeśli sieć prywatna jest wyłączona (**Not enabled.**):

1. Otwórz instancję i wybierz **Network**.
2. Wybierz **Enable private network**.
3. Wybierz końcówkę prywatnego **Address** i **Speed**, sprawdź nową miesięczną sumę i
   ewentualną opłatę proporcjonalną, a potem potwierdź.
4. Po pojawieniu się prośby zrestartuj instancję, aby interfejs prywatny się pojawił.

Jeśli jest włączona, zakładka pokazuje prywatny adres z kontrolką kopiowania, listę
członków **On this network** oraz **Change address**, **Change speed** i **Disable private
network**:

- **Change address** otwiera **Change private address**. Wybierz **Move private address**,
  aby wybrać nową końcówkę adresu. Sieć, VLAN i prędkość pozostają bez zmian, a zmiana
  zadziała przy następnym starcie (wymagany restart).
- **Change speed** otwiera **Change private network speed**, gdzie można przełączać się
  między **1 Gbps**, **2.5 Gbps** i **10 Gbps**. Okno pokazuje nową miesięczną sumę oraz
  opłatę lub zwrot przed potwierdzeniem.
- **Disable private network** usuwa interfejs prywatny z instancji.

Wszystko w tej samej sieci prywatnej widzi wszystko inne. Zapora i threat shield obejmują
tylko publiczne adresy, więc ogranicz dostęp między prywatnymi instancjami wewnątrz gościa.

## Lokalizacje i testy sieci

Instancje działają w wybranym regionie i strefie. Strefa to miejsce, gdzie stoi sprzęt i
gdzie współdzielone są sieci prywatne. Aby przetestować opóźnienie ze swojej lokalizacji,
użyj narzędzi Looking Glass na stronie. VoxiHost operuje AS211011, swoim numerem systemu
autonomicznego, czyli tożsamością sieciową używaną przy diagnozowaniu routingu z ISP lub
usługą zdalną.

## Gdy sieć działa nieprawidłowo

- **Adres nadal `Pending`**: poczekaj, aż instancja osiągnie `running`, i odśwież. Jeśli
  nadal jest oczekujący, otwórz zgłoszenie do supportu z nazwą instancji i strefą.
- **Instancja nieosiągalna**: sprawdź, czy zapora i threat shield przepuszczają port, a
  potem użyj konsoli.
- **Nowy adres nie działa**: skonfiguruj go w systemie operacyjnym, a następnie zrestartuj
  instancję, aby interfejs go przejął.
- **Sieć prywatna niewidoczna**: sprawdź, czy obie instancje są w tej samej strefie i czy
  sieć prywatna jest włączona na obu. Zrestartuj po włączeniu, jeśli panel o to prosił.
- **Ruch prywatny zablokowany**: pamiętaj, że zapora i threat shield nie obejmują adresów
  prywatnych. Sprawdź zaporę i usługi wewnątrz gościa.
- **Dziwności routingu**: dołącz adres źródłowy i docelowy, znaczniki czasu oraz wynik
  `traceroute` w zgłoszeniu do supportu.
