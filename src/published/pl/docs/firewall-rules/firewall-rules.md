---
image: /assets/images/docs/pl/firewall-rules/og-image.png
title: Reguły firewalla
description: "Steruj ruchem przychodzącym, wychodzącym i globalnym na instancji, z limitami, filtrami GeoIP i analizatorem blokad."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: firewall-rules
locale: pl
status: published
section: docs
group: security
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---


## Zanim zaczniesz

Wiedz, które porty są potrzebne Twojej aplikacji. Reszta może pozostać zamknięta. Zdjęcie
blokady portu 25 wymaga weryfikacji tożsamości.

## Otwórz zakładkę Firewall

Otwórz instancję i wybierz **Firewall**. Zakładka steruje firewallem instancji przez usługę
firewalla. Selektor **Target IP** na górze wybiera publiczny adres IPv4, którego dotyczą
reguły. Instancja z dodatkowymi adresami IPv4 ma osobny zestaw reguł dla każdego adresu.

Podzakładki:

- **Overview**: wskazówki startowe i wyjaśnienie dwóch warstw.
- **Edge protection**: telemetria warstwy 1 i dedykowane filtry brzegowe.
- **Inbound rules**: co instancja przyjmuje.
- **Outbound control**: co instancja może wysyłać.
- **Blocked IPs**: analizator per adres i audyt polityki bezpieczeństwa.
- **Global inbound**: polityka domyślna, GeoIP, ASN, Threat Shield i limit pakietów.

## Firewall chwilowo niedostępny

Jeśli ustawień firewalla nie da się wczytać, zakładka pokazuje **Firewall settings could not
be loaded.** z przyciskiem **Retry settings**.

Jeśli ustawienia się wczytują, ale sprawdzenie agenta lub metryk zawodzi, zakładka pokazuje
**VoxiShield connection failure**. Agent firewalla na węźle jest nieosiągalny, ustawienia są
tylko do odczytu, a istniejące reguły i limity nadal działają. Poczekaj i odśwież. Jeśli
stan utrzymuje się dłużej niż 15 minut, skontaktuj się z supportem, podając nazwę instancji
i czas pierwszego wystąpienia.

Jeśli agent stanie się niedostępny w trakcie zapisywania zmiany, zmiana jest odrzucana i
wycofywana, aby panel i węzeł się nie rozjechały. Zapisane reguły pozostają aktywne i nie
zostają utracone.

## Ochrona brzegowa

**Edge protection** pokazuje warstwę 1 dla wybranego adresu: **Passed traffic**, **Dropped
traffic** i **Attacks tracked** dla wybranego zakresu, wykres **Passed and dropped** oraz
selektor **Range** z okresami **10M**, **1H**, **1D** i **1W**.

**Edge filters** lista dedykowane filtry warstwy 1 dla znanych aplikacji i własnych portów.
**Add rule** tworzy filtr **Application** albo **Custom rule** dla TCP lub UDP. Podaj jeden
port na filtr (1-65535), a ten sam port dodaj osobno dla TCP i UDP. Reguły własne przyjmują
opcjonalne parametry dostrajania. Usunięcie filtra nie blokuje portu. Usuwa tylko jego
dedykowane dostrojenie. Filtry brzegowe są oddzielone od sekcji firewalla węzła w tej
zakładce, a ruch odrzucony na brzegu nie pojawia się w **Blocked IPs**.

## Reguły przychodzące

Reguły są przetwarzane według priorytetu od góry do dołu i możesz je przenosić w górę lub
w dół. Ruch przychodzący trafia do serwera, a wychodzący go opuszcza. Każdy wiersz ma
przełącznik włączania, akcje edycji i usunięcia oraz informacje o trafieniach na żywo.

Aby dodać regułę:

1. Wybierz **Add rule**.
2. Podaj **Rule Name** i opcjonalny **Description**. Trzymaj oba krótkie.
3. Zbuduj **Match Expression**: opis poniżej.
4. Wybierz akcję: **Allow** lub **Drop**.
5. Zapisz. Panel potwierdza wysłanie reguły do VoxiShield.

Adres może mieć najwyżej **50 reguł przychodzących** (i 50 wychodzących). Duplikaty są
odrzucane, więc identycznej reguły z tymi samymi warunkami i akcją nie da się dodać drugi
raz.

### Wyrażenie dopasowania

Reguła to jedna lub więcej warunków połączonych **IF / AND / OR**. Dostępne pola to adres
źródłowy, protokół, port TCP/UDP, flagi TCP i rozmiar pakietu. Inspekcja zawartości pakietów
nie jest dostępna. Możesz dodać do **10 warunków** w regule.

Kreator waliduje wartości na bieżąco: protokół to `tcp`, `udp` lub `icmp`. Port TCP/UDP to
jeden port od 1 do 65535, rozmiar pakietu to 20-65535 bajtów, a adres to adres IPv4 lub CIDR
z maską od 0 do 32. **OR** działa tylko między warunkami tego samego pola. Aby połączyć różne
pola, utwórz osobne reguły.

Zacznij od konkretnego ruchu, którego potrzebujesz (`protokół` + `port` + `źródło`), i go
dozwól, a potem ustaw domyślną blokadę reszty. Reguły „dowolne źródło” na wrażliwych portach
to najczęstsza przyczyna zgłoszeń o nadużycia.

### Limity

Sekcja **Rate limiting** dodaje limity per port przyciskiem **Add limit**:

- **Limiter Name** i opcjonalny **Description**.
- **Target Port**: jeden port, lista oddzielona przecinkami lub zakres (1-65535).
- **Max Packets** (1-100,000) na **Time Window** (1-86,400 sekund) oraz **Ban Duration**
  (1-604,800 sekund).
- Lista pokazuje próg każdego limitu, czas bana i liczbę adresów obecnie zbanowanych.

Limity można włączać, wyłączać i usuwać, ale nie da się ich edytować po utworzeniu. Adres
może mieć najwyżej **20 limitów**, a limitu dla tego samego portu lub zakresu nie da się dodać
dwukrotnie. Limity dotyczą tylko ruchu dopuszczonego regułami Allow, gdy domyślna polityka
przychodząca to Drop.

Limity chronią przed brute force i zalewami żądań. Ustawiaj progi powyżej normalnych skoków,
zbyt niski limit banuje legalnych użytkowników.

Każde pole, akcja i wartość domyślna są opisane w
[Dokumentacji reguł](/pl/docs/security/firewall-rules/rule-reference/).

## Kontrola wychodząca

Reguły wychodzące dotyczą ruchu opuszczającego instancję:

- **SMTP mail block (port 25)**: port 25 jest domyślnie blokowany, aby zapobiegać spamowi.
  Usunięcie blokady wymaga weryfikacji tożsamości. Panel informuje, że odblokowanie wymaga
  **KYC identity verification**. Zobacz [Weryfikacja (KYC)](/pl/docs/account/verification/).
- **Restrict all outgoing**: blokuje cały ruch wychodzący. Własne reguły wychodzące są
  nieaktywne, dopóki ta opcja jest wyłączona.
- **Outbound custom rules**: przy włączonym **Restrict all outgoing** przycisk **Add rule**
  tworzy wyjątki **Allow**. Tabela obsługuje akcje **Allow** i **Drop** oraz pozwala
  włączać i usuwać każdą regułę.

Formularz wyjątku pyta o **Exception Name**, opcjonalny **Description**, **Protocol** (TCP,
UDP, ICMP lub ALL), **Target Port** (jeden port 1-65535, wyłączony dla ICMP i ALL) oraz
opcjonalny **Destination IP / CIDR**. Pozostaw cel pusty lub wpisz `any`, aby zezwolić na
wszystkie cele.

Jeśli aplikacja nie wysyła poczty, najpierw sprawdź port 25. Relay na portach przesyłania
(587/465) nie jest objęty tą blokadą.

## Blocked IPs

Podzakładka **Blocked IPs** ma jeden analizator. Wpisz adres IPv4 i wybierz **Analyze IP
State**. Panel wyników **Security policy audit** pokazuje, czy adres jest **BLOCKED** czy
**ALLOWED**, i rozkłada na cztery warstwy filtrów warstwy 2:

- **Connection rate limiter**: aktywny ban, jego port docelowy i wygaśnięcie, z przyciskiem
  **Release now**, który zdejmuje blokadę.
- **GeoIP country filter**: czy kraj jest dozwolony lub zablokowany w aktywnej polityce.
- **Threat Shield**: czy adres pasuje do włączonej kategorii zagrożeń.
- **ASN filter**: czy sieć jest dozwolona lub zablokowana w aktywnej polityce.

Analizator przyjmuje tylko adresy IPv4 i sprawdza warstwę 2. Ruch odrzucony w warstwie 1
widać w **Edge protection**, nie tutaj.

Użyj analizatora, zanim napiszesz do supportu o zablokowanym kliencie lub partnerze.

## Global inbound

Ustawienia globalne dotyczą całego adresu:

- **Default packet policy**: co dzieje się z ruchem bez dopasowanej reguły. Domyślnie jest
  to **Accept**. Do utwardzonej konfiguracji ustaw **Drop**.
- **GeoIP country filter**: zezwalanie lub blokowanie według kraju, do 260 krajów.
- **ASN network filter**: zezwalanie lub blokowanie gości według sieci, do której należy ich
  adres (ich dostawca internetu lub firma hostingowa), do 500 sieci.
- **Threat Shield**: filtrowanie reputacyjne, domyślnie wyłączone. Kategorie to Tor & Open
  Proxies, High Abuse IPs, Anonymous VPNs, Risky IPs & IoT Nodes i Security Scanners.
- **Packet rate limiting**: limit pakietów na sekundę per źródłowy adres IP, domyślnie
  wyłączony. Presety to **Relaxed** (2000 PPS), **Standard** (1000 PPS), **Strict** (300 PPS)
  i **Paranoid** (50 PPS). **Custom** przyjmuje 1-10,000 PPS.

Filtry kraju i ASN są skuteczne, ale mało precyzyjne: blokada kraju odcina legalnych
użytkowników i roboty z tego kraju. Włączaj je świadomie i sprawdzaj wynik w analizatorze
**Blocked IPs**.
