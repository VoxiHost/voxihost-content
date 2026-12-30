---
image: /assets/images/docs/pl/deploy-vps/og-image.png
title: Wdrażanie VPS
description: "Wszystkie opcje wdrożenia VPS - region i strefa, kształt i klasy, system operacyjny, dostęp, dodatki i błędy."
date: '2026-10-27'
updated: '2026-12-30'
translationKey: deploy-vps
locale: pl
status: published
section: docs
group: platform
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---

## Zanim wdrożysz

Instancje VPS VoxiHost są rozliczane za sekundę, nigdy powyżej miesięcznego limitu
pokazanego w formularzu wdrożenia. Nic nie jest pobierane z góry. Formularz rezerwuje
**1-hour hold** z Twojego salda kredytów na czas tworzenia instancji. Jeśli saldo jest za
małe, pokazuje **Short X Credits** i proponuje **Add Credits**. Zamówienie jest odrzucane,
gdy saldo nie pokrywa rezerwacji.

Potrzebujesz środków na tę rezerwację, menedżera haseł i opcjonalnie klienta SSH. Konsola w
przeglądarce działa bez niego.

Zatrzymanie instancji nie kończy wszystkich opłat: dysk i publiczny adres IPv4 są dalej
rozliczane, dopóki instancja jest zatrzymana. Usunięcie instancji kończy jej rozliczanie.

## Start, kształt i klasy

Kreator wdrożenia przechodzi przez kroki **Start**, **Size**, **Shape**, **Image and
access**, **Placement**, **Add-ons** i **Review**. Możesz zacząć od gotowego planu
(**Cost-Optimized**, **Regular Performance** lub **Dedicated**) albo ustawić kształt
samodzielnie.

Każdy kształt ma klasę CPU i klasę RAM:

- **Cost-Optimized** gwarantuje 25% pamięci i współdzielony CPU. Host odzyskuje ją jako
  pierwszą, gdy potrzebuje miejsca, z dwuminutowym powiadomieniem.
- **Regular Performance** gwarantuje 50% pamięci i zachowuje swoją część CPU. Nigdy nie jest
  odzyskiwana.
- **Dedicated** gwarantuje 100% pamięci i dedykowany rdzeń. Nigdy nie jest odzyskiwana.

Wydajność dysku wybiera się osobno: **Standard** jest w cenie, a **High** i **Extreme** to
płatne ulepszenia. Każdy dysk zawiera **1 GB swap** w ramach przydzielonego rozmiaru, więc
dysk 40 GB pokazuje łącznie 40 GB, z czego 1 GB zajmuje swap. Swap nie jest rozliczany
osobno. Cena jest ustalana przy wdrożeniu, ale kształt nie: CPU, pamięć,
przepustowość, klasy i dodatki można zmieniać później. Dysk można tylko powiększać, nigdy
zmniejszać.

## Region i strefa

Najpierw wybierz **Region**, a potem **Zone** w jego obrębie. Strefa to miejsce, w którym
fizycznie działa instancja. Panel używa jej też do pojemności i sieci prywatnej.

- Strefy i lokalizacje bez pojemności są wyszarzone lub zablokowane z wyjaśnieniem.
- Jeśli wybrana strefa nie ma miejsca na wybrany kształt, formularz zgłasza brak pojemności
  zamiast przyjąć zamówienie.
- Regiony i strefy są dodawane z czasem. Formularz jest listą źródłową: ta strona celowo nie
  wymienia nazw, które się zmieniają.

## System operacyjny i dostęp

Wybierz rodzinę systemu, a następnie **Version** z aktywnych szablonów. Lista szablonów jest
globalna i dostępna w każdej strefie. Panel jest źródłem prawdy, ponieważ wersje są dodawane
i wycofywane.

Formularz wdrożenia pozwala ustawić hasło roota albo zainstalować istniejące klucze SSH z
konta. Klucze SSH są zapisywane w `authorized_keys` domyślnego użytkownika przy pierwszym
uruchomieniu. Hasło roota pozostaje awaryjnym sposobem logowania. Jeśli używasz kluczy SSH,
wybierz co najmniej jeden przed przejściem dalej.

Szablony Windows mają dodatkowe zasady:

- Wdrożenie Windows zaczyna się od **180-dniowej oceny**. VoxiHost nie sprzedaje ani nie
  dołącza licencji Windows. Aktywuj lub przedłuż licencję u Microsoftu albo u swojego
  resellera.
- Kształt musi używać klas **Dedicated** dla CPU i RAM, z co najmniej **2 vCPU**, **8 GiB
  RAM** i **100 GB dysku**.
- Klucze SSH są wyłączone dla obrazów Windows. Ustaw hasło roota i użyj konsoli lub RDP.

Szczegóły reinstalacji i licencjonowania Windows znajdziesz w
[Systemy operacyjne](/docs/platform/operating-systems/).

## Nazwa hosta i hasło

- **Hostname**: od 3 do 63 znaków z małych liter, cyfr i myślników. Musi zaczynać się i
  kończyć literą lub cyfrą. Nazwa musi być unikalna w Twoim workspace. Staje się nazwą
  instancji w panelu i domyślną nazwą hosta w systemie. Nie ma generatora losowego. Wybierz
  nazwę, którą rozpoznasz. Przy wdrażaniu kilku instancji nazwa hosta jest prefiksem, a
  instancje są numerowane `-01`, `-02` itd., więc wtedy zostaw maksymalnie 60 znaków.
- **Root Password**: co najmniej 12 znaków z wielkimi i małymi literami, cyfrą i symbolem.
  Nie może występować w znanych wyciekach danych. Formularz pokazuje wskaźnik siły i może
  wygenerować silne hasło. Skopiuj je przed wdrożeniem. Te same dane dostępowe są potem
  przechowywane w **Instance credentials** w zakładce Console.

Użyj menedżera haseł. Słabe hasło roota to najczęstsza droga do przejęcia niezarządzanego
serwera.

## Dodatki

Dodatki zamawia się przy wdrożeniu i można je zmieniać później na instancji.

| Dodatek | Co otrzymujesz | Rozliczanie |
|---|---|---|
| **Private network** | Prywatny adres w wewnętrznej sieci strefy. **1 Gbps** jest w cenie | Włączenie bezpłatne. Płatne są poziomy **2.5 Gbps** i **10 Gbps** |
| **Extra IPv4 addresses** | Do 5 dodatkowych publicznych adresów IPv4 ponad główny adres IPv4 w cenie | Opłata za adres |
| **Extra IPv6 addresses** | Przy wdrożeniu **0** nie dodaje IPv6. Wybór **1–5** dodaje pierwszy adres IPv6 w cenie plus tyle dodatkowych adresów | Pierwszy IPv6 w cenie. Dodatkowe adresy płatne |
| **Snapshots** | Miejsca na snapshoty na żądanie w pakietach 1, 3 lub 5. Każde miejsce mieści jeden snapshot przez 7 dni | 1% ceny instancji za miejsce, rozliczane za sekundę |
| **Weekly backups** | Automatyczna kopia zapasowa co tydzień z retencją **4**, **13** lub **26 tygodni** | 20%, 30% albo 50% ceny instancji |
| **Virtual TPM 2.0** | Wirtualny stan TPM dla gościa | W cenie |

Wszystkie dodatki są rozliczane za sekundę. Podsumowanie pokazuje wynikowy miesięczny limit.
Sieć prywatną, dodatkowe adresy, miejsca na snapshoty i cotygodniowe kopie można zarządzać po
wdrożeniu w zakładkach **Network** i **Backups** instancji. Zobacz
[Adresy IP](/docs/platform/networking/ip-addressing/),
[Sieć](/docs/platform/networking/) i
[Kopie zapasowe i snapshoty](/docs/platform/client-panel/snapshots/).

## Podsumowanie i wdrożenie

Krok **Review** pokazuje kształt, obraz i dostęp, lokalizację, dodatki oraz kwoty
rozliczeniowe:

- **Monthly cap**: maksymalny koszt pełnego miesiąca.
- **Per hour running** i **Per second running**: faktyczna stawka rozliczana za sekundę.
- **If stopped**: dalsza opłata za dysk i IPv4.

Panel przypomina, że rozliczanie jest za sekundę i nigdy nie przekracza miesięcznego limitu.
Pole salda pokazuje **1-hour hold**. Pokryj ewentualny brak przez **Add Credits** przed
przejściem dalej.

Wybierz **Deploy instance**, a w oknie **Before you deploy** zaznacz zgodę z regulaminem.
Kliknij **Accept and deploy**, aby wysłać. Przycisk zmienia się w **Deploying...** w trakcie
przetwarzania. W kreatorze wdrożenia nie ma pola kodu promocyjnego.

## Po wdrożeniu

Udane wdrożenia wracają do **VPS Instances**. Nowa instancja zaczyna od `queue`, przechodzi
do `installing`, a na końcu do `running`. Lista odświeża się automatycznie. Możesz ją od razu
otworzyć i obserwować stan.

Jeśli instancja zostaje w `queue` albo kończy w `error`, otwórz zgłoszenie do supportu z
nazwą instancji, strefą i widocznym statusem.

## Błędy wdrożenia

| Komunikat lub stan | Znaczenie | Co zrobić |
|---|---|---|
| Insufficient balance | Kredyty nie pokrywają rezerwacji na godzinę | Dodaj kredyty i spróbuj ponownie |
| Duplicate hostname | Inna instancja w Twoim workspace używa już tej nazwy | Wybierz unikalną nazwę hosta |
| Workspace or resource limit | Kształt lub liczba przekracza limit workspace | Zmniejsz kształt lub liczbę albo skontaktuj się z supportem w sprawie limitu |
| No capacity | Wybranego kształtu nie da się umieścić w wybranej strefie | Wybierz inną strefę lub region |
| Invalid hostname / password | Format nazwy hosta lub hasło nie spełnia zasad | Użyj poprawnej nazwy hosta i hasła od 12 znaków z mieszaną wielkością liter, cyfrą i symbolem, którego nie ma w wyciekach danych |
| Windows Server needs Dedicated classes | Obraz wymaga klas Dedicated dla CPU i RAM, 2 vCPU, 8 GiB RAM i 100 GB dysku | Dostosuj kształt lub wybierz inny obraz |
| Invalid operating system or option | Szablon jest niedostępny lub opcja nie jest obsługiwana dla tego obrazu (np. klucze SSH w Windows) | Wybierz inny obraz lub sposób dostępu |
| Pricing is temporarily unavailable | Nie udało się odczytać cennika | Spróbuj ponownie za chwilę |
