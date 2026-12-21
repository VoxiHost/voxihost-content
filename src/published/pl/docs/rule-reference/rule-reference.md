---
image: /assets/images/docs/pl/rule-reference/og-image.png
title: Dokumentacja reguł firewalla
description: "Wszystkie pola firewalla: warunki dopasowania, akcje, limity, polityki globalne, filtry GeoIP/ASN i wyniki analizatora."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: rule-reference
locale: pl
status: published
section: docs
group: security
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---

## Anatomia reguły

Ta strona to dokumentacja dla administratorów firewalla. Jeśli chcesz tylko otworzyć port,
zacznij od [Reguł firewalla](/pl/docs/security/firewall-rules/).

Każda reguła przychodząca ma te same części:

| Część | Wymagane | Cel |
|---|---|---|
| **Rule Name** | Tak | Czytelna nazwa w tabeli reguł |
| **Description** | Nie | Dlaczego reguła istnieje: przydatne po miesiącach |
| **Match Expression** | Tak | Warunki wybierające ruch |
| **Action** | Tak | **Allow** lub **Drop** |

Reguły są oceniane w kolejności w tabeli. Kontrolki w górę i w dół zmieniają priorytet.
Pierwsza dopasowana reguła decyduje o wyniku. Ruch bez dopasowania trafia do globalnej
polityki domyślnej. Regułę możesz wyłączyć bez usuwania: to bezpieczniejsze niż edycja w
trakcie incydentu.

Nazwy i opisy reguł trzymaj krótkie. Limity na jednym adresie IP:

- Najwyżej **50 reguł przychodzących** i **50 wychodzących**.
- Najwyżej **10 warunków** w regule.
- Duplikaty (te same warunki i akcja) są odrzucane.

## Warunki dopasowania

Wyrażenie łączy do **10 warunków** operatorami **IF / AND / OR**.

| Pole | Co dopasowuje | Typowe użycie |
|---|---|---|
| **Source IP** | Adres IPv4 lub sieć CIDR (maska 0-32) | Dopuść tylko biuro lub VPN |
| **Protocol** | `tcp`, `udp` lub `icmp` | TCP dla serwera WWW, UDP dla gry |
| **TCP/UDP Port** | Jeden port od 1 do 65535 | Otwórz 443 lub 22 |
| **TCP Flags** | Kombinacja flag TCP (SYN, ACK, SYN,ACK, RST, FIN, PSH) | Zaawansowane filtrowanie (np. SYN) |
| **Packet Size** | Długość pakietu od 20 do 65535 bajtów | Odrzucanie nietypowo dużych lub małych pakietów |

Wskazówki:

- Preferuj protokół + port + źródło. Szerokie „dowolne źródło, dowolny port” niweczy sens.
- **AND** zawęża. **OR** działa tylko między warunkami tego samego pola. Aby połączyć różne
  pola, utwórz osobne reguły.
- Inspekcja zawartości pakietów nie jest dostępna: reguły dopasowują adresy, protokoły, porty,
  flagi TCP i rozmiar pakietu, a nie zawartość pakietu. Dopasowywanie ładunku, hexu i wyrażeń
  regularnych nie jest oferowane.
- Zakres portów należy do **Target Port** limitu, a nie do warunku portu przychodzącego.
- Trzymaj reguły małe i nazwane. Dziesięć warunków w jednej regule trudno zweryfikować.

Kreator waliduje wartości na bieżąco. Jeśli wartość jest odrzucana, formularz podaje
akceptowany format pola.

## Akcje przychodzące

| Akcja | Efekt |
|---|---|
| **Allow** | Przepuszcza pasujący ruch |
| **Drop** | Po cichu odrzuca ruch |

Preferuj **Drop**: nadawca niczego się nie dowiaduje, co jest właściwym domyślnym zachowaniem
dla wystawionych usług.

## Pola limitów

Limity definiuje się dla zestawu portów docelowych:

| Pole | Znaczenie |
|---|---|
| **Limiter Name** | Nazwa widoczna na liście limitów |
| **Description** | Opcjonalna notatka wewnętrzna o limicie |
| **Target Port** | Jeden port, lista oddzielona przecinkami lub zakres, każdy 1-65535 |
| **Max Packets** | Liczba pakietów w oknie uruchamiająca limit (1-100,000) |
| **Time Window** | Długość okna w sekundach (1-86,400) |
| **Ban Duration** | Jak długo adres sprawcy pozostaje zablokowany (1-604,800 sekund) |
| **Banned now** | Tylko do odczytu: liczba aktualnie zbanowanych adresów |

Adres może mieć najwyżej **20 limitów**, a limitu dla tego samego portu lub zakresu nie da
się dodać dwukrotnie. Limitów nie można edytować po utworzeniu. Można je włączać, wyłączać
i usuwać. Limity dotyczą tylko ruchu dopuszczonego regułami **Allow**, gdy domyślna polityka
przychodząca to **Drop**.

Ustaw próg powyżej normalnych skoków, w tym legalnych ponowień i testów kondycji. Ban łapiący
prawdziwych użytkowników widać potem jako zablokowany legalny ruch w analizatorze.

## Kontrola wychodząca

| Ustawienie | Efekt |
|---|---|
| **SMTP Mail Block (Port 25)** | Blokuje wychodzący port 25 do czasu zatwierdzenia weryfikacji |
| **Restrict All Outgoing** | Blokuje ruch wychodzący. Własne reguły wychodzące są nieaktywne, dopóki opcja jest wyłączona |
| **Outbound Custom Rules** | Reguły per cel z akcjami **Allow** lub **Drop**, zarządzane przy włączonym **Restrict All Outgoing** |

Wyjątki wychodzące mają prostszy formularz niż reguły przychodzące: **Exception Name**,
opcjonalny **Description**, **Protocol** (TCP, UDP, ICMP lub ALL), **Target Port** (jeden port
od 1 do 65535, wyłączony dla ICMP i ALL) oraz opcjonalny **Destination IP / CIDR** (puste lub
`any` oznacza wszystkie cele). **Add rule** tworzy wyjątki **Allow**. Każdą istniejącą regułę
można włączyć, wyłączyć lub usunąć, a tabela pokazuje jej akcję **Allow** albo **Drop**. Nie
używa się do nich edytora warunków przychodzących.

## Pola globalne

| Ustawienie | Znaczenie | Domyślnie / bezpieczny start |
|---|---|---|
| **Default Packet Policy** | Wynik dla ruchu bez dopasowanej reguły | Domyślnie **Accept**. Do utwardzonej konfiguracji ustaw **Drop** |
| **GeoIP Country Filter** | Zezwalanie lub blokowanie całych krajów, do 260 | Wyłączone, dopóki nie ma powodu |
| **ASN Network Filter** | Zezwalanie lub blokowanie sieci według ASN, do 500 | Wyłączone. Dla znanych sieci nadużyć |
| **Threat Shield** | Blokowanie źródeł o złej reputacji | Domyślnie wyłączone. Włączaj tylko wybrane kategorie |
| **Packet Rate Limiting** | Limit pakietów na sekundę per źródłowy adres IP | Domyślnie wyłączone. Ustaw go powyżej normalnego szczytu, jeśli potrzebny |

Kategorie Threat Shield to **Tor & Open Proxies**, **High Abuse IPs**, **Anonymous VPNs**,
**Risky IPs & IoT Nodes** i **Security Scanners**. Presety limitu pakietów to **Relaxed**
(2000 PPS), **Standard** (1000 PPS), **Strict** (300 PPS), **Paranoid** (50 PPS) i **Custom**
(1-10,000 PPS), egzekwowane per źródłowy adres IP.

Blokada kraju lub ASN dotyczy każdego użytkownika z tej sieci, w tym własnego monitoringu
i partnerów. Po zmianie sprawdź wynik w analizatorze **Blocked IPs**.

## Kolejność i wartości domyślne

1. Najpierw działa ochrona brzegowa warstwy 1. Jej odrzucenia widać w **Edge protection**,
   a nie w analizatorze **Blocked IPs**.
2. Reguły przychodzące są sprawdzane w kolejności tabeli. Pierwsze dopasowanie wygrywa.
3. Jeśli nic nie pasuje, decyduje **Default Packet Policy**.
4. Limity dotyczą ruchu dopuszczonego regułami **Allow**, gdy domyślna polityka przychodząca
   to **Drop**, i mogą zbanować adres nawet przy regule Allow.
5. Kontrola wychodząca jest niezależna od reguł przychodzących.
6. GeoIP, ASN, Threat Shield i limit pakietów działają poza Twoimi regułami, więc pakiet może
   zostać odrzucony, zanim dotrze do reguły Allow.

## Firewall Block Analyzer

Wpisz adres IPv4 i wybierz **Analyze IP State**. Analizator przyjmuje tylko adresy IPv4 i
sprawdza cztery warstwy filtrów warstwy 2. Wyniki pojawiają się w panelu **Security Policy
Audit**:

| Wynik | Znaczenie |
|---|---|
| **Connection rate limiter** | Limit zbanował adres. Pokazuje port docelowy i wygaśnięcie oraz **Release now** do zdjęcia blokady |
| **GeoIP country filter** | Kraj jest dozwolony lub zablokowany w aktywnej polityce |
| **ASN filter** | Sieć jest dozwolona lub zablokowana w aktywnej polityce |
| **Threat Shield** | Adres pasuje do włączonej kategorii zagrożeń albo nie ma żadnej |

Użyj analizatora przed otwarciem zgłoszenia. Jeśli żadna z tych warstw nie wyjaśnia blokady,
sprawdź **Edge protection** pod kątem odrzucenia warstwy 1 i otwórz zgłoszenie z adresem i
czasem testu.

## Security Policy Audit

**Security policy audit** to panel wyników tej samej akcji **Analyze IP State**, a nie
osobne narzędzie. Dla jednego adresu pokazuje ogólny werdykt **BLOCKED** lub **ALLOWED** z
krajem pochodzenia i ASN, a potem rozkład warstw: limit połączeń, GeoIP, Threat Shield i ASN.
Służy do potwierdzenia przyczyny dla konkretnego użytkownika, a nie do skanowania
konfiguracji.
