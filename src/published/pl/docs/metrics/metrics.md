---
image: /assets/images/docs/pl/metrics/og-image.png
title: "Metryki i monitorowanie"
description: "Odczytuj wykresy CPU, pamięci, dysku, sieci i uptime instancji dla wszystkich zakresów czasu dostępnych w panelu."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: metrics
locale: pl
status: published
section: docs
group: platform
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---

## Zakresy czasu

Zakładka **Metrics** ma kontrolkę **Range** z pięcioma przyciskami: **1H**, **24H**, **48H**,
**7D** i **30D**. Wybrany zakres jest pokazywany jako **Live (1H)**, **24 hours**, **48 hours**,
**7 days** albo **30 days**.

| Przycisk | Pokazywana etykieta | Do czego służy |
|---|---|---|
| **1H** | **Live (1H)** | Obserwacja efektu zmiany w tej chwili |
| **24H** | **24 hours** | Dzienne wzorce i ostatnie incydenty |
| **48H** | **48 hours** | Porównanie dnia dzisiejszego z wczorajszym |
| **7D** | **7 days** | Tygodniowe wzorce obciążenia |
| **30D** | **30 days** | Planowanie pojemności i trendy długoterminowe |

Widok live ma notę **Live samples, refreshed every 10 seconds.** i odświeża się na bieżąco.
Dłuższe zakresy mają **Stored samples for the last …** i pochodzą z historii. Historia jest
przechowywana najwyżej **30 dni**, a panel nie ma eksportu.

## Karty podsumowania i grupy metryk

Zakładka pokazuje dwie karty KPI:

- **Uptime** — łączny czas działania w wybranym zakresie, z **% up over this range**
  pokazującym procent dostępności (udział zakresu, w którym instancja działała; 0, gdy jest
  całkowicie zatrzymana).
- **Disk space** — szacunek w rodzaju **~12 days left** lub **over 10 years**, oparty na
  wzroście zajętości dysku z ostatnich 7 dni. Pokazuje myślnik, gdy szacunek jest niedostępny.

Poniżej kart:

- **Resources**: **CPU usage**, **Memory usage**, **Disk space** (zajętość i pojemność) oraz
  **Disk I/O** (odczyt i zapis).
- **Network**: **Public network** (ruch przychodzący i wychodzący), **Public packets** (liczba
  pakietów), **Private network** i **Private packets**. Dwa wykresy prywatne pojawiają się tylko,
  gdy instancja ma prywatny adres; mierzą ruch między Twoimi instancjami wewnątrz strefy, który
  tam zostaje i nie jest naliczany.

Dla zakresu live widnieją bieżące wartości i legendy; dłuższe zakresy rysują zapisane serie.
Wykresy łączą luki między próbkami zamiast oznaczać je osobno, więc do oceny przestojów używaj
procentu dostępności **Uptime**, a nie samej linii.

## Źródła danych i qemu-guest-agent

Większość metryk — CPU, pamięć, sieć, Disk I/O oraz uptime/availability — VoxiHost zbiera na
poziomie hosta Proxmox i nie wymaga niczego instalować w instancji. **Disk space** to inny
przypadek: zajętość i pojemność są czytane przez **qemu-guest-agent** wewnątrz instancji
(włącznie z punktami montowania systemów plików). Utrzymuj `qemu-guest-agent` zainstalowany i
uruchomiony w instancji, żeby mieć odczyty Disk space; bez niego seria i szacunek dysku nie są
raportowane. Liczniki Disk I/O nadal pochodzą z hosta.

Panel mierzy instancję, nie aplikację. Nie pokaże zużycia per proces, opóźnień żądań, czasów
zapytań ani metryk biznesowych. Gdy instancja jest zatrzymana lub zawieszona, aktualizacje live
są wstrzymane i zakładka pokazuje **Live metrics are paused while the instance is stopped or
suspended.**; historia pozostaje dostępna. Instancja, która dopiero się tworzy, pokazuje
**Metrics begin after provisioning finishes.** Inne komunikaty to **No samples yet for this
range.**, **Metrics are temporarily unavailable.**, **Some metrics are temporarily
unavailable.**, **Could not load live metrics.** oraz **Could not load metrics history.**

## Ograniczenia i dalsze kroki

- W panelu nie ma alertów. Jeśli potrzebujesz powiadomień, uruchom monitoring na instancji lub
  poza nią; [/pl/guides/](/pl/guides/) opisuje m.in. Netdata i Uptime Kuma.
- Nie ma eksportu metryk; historia jest przechowywana przez **30 dni**, więc starsze dane zapisz
  samodzielnie.
- Zdarzenia sieciowe i firewall sprawdzisz w zakładce Firewall oraz w
  [Regułach firewalla](/pl/docs/security/firewall-rules/). Przy incydencie hosta otwórz
  zgłoszenie z oknem czasu i zakresem wykresu, który analizowałeś.
