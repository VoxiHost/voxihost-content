---
image: /assets/images/docs/pl/operating-systems/og-image.png
title: Systemy operacyjne
description: "Dostępne szablony systemów, 180-dniowa ewaluacja Windows, reinstalacja instancji i co oznacza niezarządzany VPS."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: operating-systems
locale: pl
status: published
section: docs
group: platform
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---

## Dostępne szablony

Formularze wdrożenia i reinstalacji listują systemy operacyjne według rodziny i wersji.
Lista aktywnych szablonów jest globalna i dostępna w każdej strefie.

Panel jest listą źródłową: szablony i wersje są dodawane i wycofywane z czasem, więc ta
strona celowo nie zamraża listy wersji. Jeśli potrzebnego systemu lub wersji nie ma,
skontaktuj się z supportem zamiast opierać się na starej liście.

## Szablony Windows i licencje

Szablony Windows są udostępniane jako **180-dniowa ocena**. VoxiHost nie sprzedaje ani nie
odnawia licencji Windows i żadna licencja Windows nie jest zawarta w cenie. Po okresie oceny
aktywuj lub przedłuż licencję u Microsoftu albo u swojego resellera.

Obrazy Windows wymagają też zarezerwowanego kształtu: klas **Guaranteed** dla CPU i RAM, co
najmniej **2 vCPU**, **8 GiB RAM** i **100 GB dysku**. Kluczy SSH nie można instalować na
obrazach Windows; użyj hasła roota, konsoli albo RDP.

Jeśli planujesz długotrwałe używanie Windows, zaplanuj koszt licencji osobno. VoxiHost jest
dostawcą infrastruktury i nie weryfikuje licencji klientów; jeśli właściciel praw zgłosi
naruszenie, usługa może zostać zawieszona do czasu wyjaśnienia statusu licencji.

## Reinstalacja systemu operacyjnego

Potrzebujesz zatrzymanej instancji i, jeśli możesz potrzebować obecnych plików, snapshotu.
Reinstalacja to destrukcyjne działanie odtworzeniowe, a nie naprawa:

1. Najpierw zatrzymaj instancję. Reinstalacja jest odrzucana, dopóki działa.
2. Otwórz instancję i wybierz zakładkę **Danger zone**.
3. Wybierz **Reinstall**.
4. Wybierz nową rodzinę i wersję systemu oraz **Access**: nowe hasło roota (formularz może
   je wygenerować) albo klucze SSH, jeśli obraz je obsługuje.
5. Potwierdź ostrzeżenie o utracie danych i wybierz **Wipe and reinstall**.

Instancja przechodzi w `reinstalling`, gdy jej dysk jest zastępowany. Wszystkie pliki, bazy
danych i konfiguracje w istniejącym systemie są usuwane; publiczny adres i rozliczanie
zostają bez zmian. Stosowane są nowe hasło roota i wybrane klucze SSH, a po zakończeniu
provisioningu możesz się połączyć ponownie. Reinstalacja to właściwe narzędzie, gdy chcesz
czysty system lub inną dystrybucję; nie służy do odzyskiwania plików. Jeśli potrzebujesz
obecnych danych, najpierw zrób snapshot: zobacz
[Kopie zapasowe i snapshoty](/docs/platform/client-panel/snapshots/).

## Co oznacza „niezarządzany”

VoxiHost udostępnia instancję i jej sieć. Wewnątrz systemu operacyjnego odpowiadasz za:

- Aktualizacje i uaktualnienia systemu.
- Użytkowników, klucze SSH, sudo i uwierzytelnianie.
- Zainstalowane usługi, ich konfigurację i bezpieczeństwo.
- Kopie zapasowe danych aplikacji (oprócz snapshotów i kopii instancji).
- Reguły zapory dla portów, które wystawiasz.

Nie aktualizujemy ani nie zabezpieczamy oprogramowania wewnątrz Twojego serwera. To Twoje
zadanie. Jeśli usługa zostanie przejęta, instancja jest do odbudowania. Sekcja `/guides/`
omawia wiele z tych zadań, na przykład
[Jak zainstalować Nginx na Ubuntu i Debianie](/guides/install-nginx-ubuntu-debian/) i
[Jak zabezpieczyć SSH na Ubuntu i Debianie](/guides/secure-ssh-ubuntu-debian/).

## Zgodność szablonów

- Ubuntu i Debian mają najszersze pokrycie poradnikami na tej stronie; AlmaLinux, Rocky
  Linux i obrazy zgodne z CentOS zapewniają przepływy zgodne z Red Hat (w stylu RHEL).
- Wydania z długoterminowym wsparciem (LTS) i stabilne są oferowane obok starszych wersji
  dla zgodności.
- Strefy i kształty bez przyszłej pojemności są wyłączone w formularzu wdrożenia; sama lista
  szablonów systemów jest globalna. Obrazy wymagające większego lub Guaranteed kształtu są
  niedostępne na kształtach, które nie mogą ich uruchomić.

Po pierwszym uruchomieniu połącz się przez konsolę, SSH lub RDP. Zobacz
[Konsola, SSH i RDP](/docs/platform/console-access/).
