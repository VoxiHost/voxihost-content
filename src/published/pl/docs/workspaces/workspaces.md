---
image: /assets/images/docs/pl/workspaces/og-image.png
title: Przestrzenie robocze
description: "Prowadź usługi dla siebie, firmy lub szkoły w osobnych przestrzeniach, zapraszaj współpracowników i decyduj, co każdy z nich może robić."
date: '2026-11-10'
updated: '2026-12-21'
translationKey: workspaces
locale: pl
status: published
section: docs
group: account
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---

## Czym jest przestrzeń robocza

Przestrzeń robocza (workspace) przechowuje usługi, portfel oraz osoby, które mogą
z nich korzystać. Każde konto zaczyna od jednej przestrzeni **Personal**, która jest
domyślna, prywatna i nie da się jej usunąć. Gdy usługi należą do firmy lub szkoły, a nie do
Ciebie jako osoby, dodaj przestrzeń **Business** albo **Education**.

Rozdzielenie ich ma znaczenie z trzech powodów:

- **Pieniądze**: każda przestrzeń ma własne saldo kredytów. Doładowanie w jednej
  nie zasila drugiej.
- **Dokumenty**: faktury i potwierdzenia płatności zawierają dane nabywcy tej przestrzeni, która
  zapłaciła, więc faktura firmowa nie trafi pod zakup prywatny.
- **Reżim prawny**: przestrzeń firmowa przyjmuje Umowę powierzenia przetwarzania danych
  (DPA). Przestrzenie Personal i Education jej nie przyjmują.

Przestrzeń, w której pracujesz, jest widoczna na górnym pasku, a na szerokich
ekranach na górze paska bocznego. Na telefonie otwórz pasek boczny. Od niej zależy
wszystko dalej: lista usług, portfel, faktury i członkowie.

## Przełączanie przestrzeni

Wybierz nazwę przestrzeni na górnym pasku lub w pasku bocznym i wskaż inną z listy.
**Manage workspaces** otwiera pełną stronę przestrzeni. Na stronie **Workspaces** możesz
też wybrać kartę innej przestrzeni, żeby się do niej przełączyć, albo otworzyć ikonę
koła zębatego, żeby zarządzać przestrzenią bez zmiany aktywnej.

Wybór obowiązuje w bieżącej sesji logowania i jest sprawdzany przy każdym żądaniu. Jeśli
członkostwo zostanie odebrane albo przestrzeń nie jest już dostępna, panel od razu przestaje
jej używać i wraca do Twojej przestrzeni Personal.

## Tworzenie przestrzeni

Otwórz przełącznik przestrzeni, wybierz **Manage workspaces**, a następnie **New
workspace** (widoczne, dopóki nie osiągniesz limitu). Wskaż **Business** albo **Education**,
nadaj przestrzeni nazwę i potwierdź przyciskiem **Create workspace**. Nowa przestrzeń
zaczyna z pustym portfelem, bez usług, z Tobą jako właścicielem.

Przestrzeń **Business** i **Education** powstaje zablokowana: panel przenosi do jej strony
weryfikacji, a przestrzeń pozostaje zablokowana do zatwierdzenia weryfikacji firmy lub
studenta. W czasie blokady strona przestrzeni pokazuje **Workspace locked**, a karta
ustawień mówi, które części pozostają zamknięte: dane firmy, rozliczenia i członkowie dla
przestrzeni Business. Członkowie i ustawienia przestrzeni dla przestrzeni Education.
Użyj **Continue verification**, gdy przestrzeń jest aktywna, albo **Switch and verify**,
gdy nie jest.

Przestrzeń edukacyjna zawsze nosi nazwę **Education** i nie można jej zmienić. Instytucja
jest częścią weryfikacji, nie nazwy.

## Członkowie i role

Przestrzenią, którą posiadasz jako **Business**, możesz się dzielić. Otwórz ją, przejdź do
**Members** i wybierz **Invite member**. Zaproszenie wymaga adresu, który ma już konto
VoxiHost, a wiersz pojawia się od razu z etykietą **Invited** do momentu przyjęcia.
Zaproszenie jest ważne siedem dni. Przestrzenie Personal są prywatne, a przestrzenie
Education należą do jednego zweryfikowanego studenta. Żadna z nich nie przyjmuje zaproszeń.

Każdy członek ma rolę, a dodatkowo zestaw **uprawnień**. Rola to punkt wyjścia.
Właściciel decyduje, co dana osoba naprawdę może robić.

| Rola | Podstawa |
|---|---|
| Viewer | Zgłoszenia supportu: tylko podgląd |
| Member | Zgłoszenia supportu: podgląd, otwieranie i odpowiadanie |
| Billing | Portfel i faktury oraz support |
| Admin | Usługi, rozliczenia, członkowie i ustawienia, bez usuwania przestrzeni |
| Owner | Wszystko, łącznie z usunięciem przestrzeni |

Uprawnienia, które możesz przyznać lub odebrać każdemu członkowi:

| Uprawnienie | Co pozwala |
|---|---|
| Create services | Wdrażanie nowych usług w tej przestrzeni |
| Power | Uruchamianie, zatrzymywanie i restart usług |
| Destroy | Trwałe usuwanie usług |
| View billing | Wgląd w portfel, płatności i faktury |
| Add funds | Zasilenie portfela przestrzeni |
| Request invoices | Prośba o fakturę VAT |
| Request refunds | Prośba o zwrot za usługę |
| Manage members | Zapraszanie, zmiana ról i usuwanie członków |
| Edit settings | Nazwa, dane prawne i adres do powiadomień |
| Delete workspace | Trwałe usunięcie przestrzeni |
| View tickets | Czytanie zgłoszeń w tej przestrzeni |
| Open tickets | Zakładanie nowego zgłoszenia |
| Reply and close | Odpowiadanie, zamykanie i ponowne otwieranie zgłoszeń |

Właściciel zachowuje wszystkie uprawnienia. Rola nigdy nie daje czegoś, czego
właściciel odebrał, a odebranie uprawnienia działa od razu dla tej osoby. Nikt nie może
nadać roli wyższej niż własna, a członka, który ma w przestrzeni usługi, nie można usunąć,
dopóki te usługi nie zostaną skasowane.

Członek, który nie jest właścicielem, może opuścić przestrzeń przez **Danger zone** →
**Leave workspace**, ale tylko wtedy, gdy nie ma w niej już żadnych usług. Opuszczenie
odbiera mu dostęp do usług, faktur i historii supportu tej przestrzeni. Właściciel nie może
wyjść. Przestrzeń trzeba wtedy usunąć.

## Portfel przestrzeni

Kredyty należą do przestrzeni, nie do osoby, która je dodała. Strona **Billing**
pokazuje saldo aktywnej przestrzeni. Tam trafiają doładowania, kredyty bonusowe i
zwroty. Po przełączeniu przestrzeni saldo zmienia się razem z nią.

Automatyczne odnowienia są pobierane z portfela przestrzeni, do której należy
usługa, więc usługa nigdy nie odnowi się ze środków innej przestrzeni.

## Dane firmy

Przestrzeń firmowa ma zakładkę **Company** z danymi prawnymi, adresem do faktur i
adresem e-mail do powiadomień. Nazwa prawna, NIP i adres są zapisywane zaszyfrowane.
Widzą je członkowie przestrzeni, którzy otworzą zakładkę, a nasz zespół tylko w
zakresie potrzebnym do obsługi konta.

Dane firmy są zablokowane do edycji w trakcie analizy weryfikacji i po jej zatwierdzeniu.
Po weryfikacji poproś support o ich zmianę. Utrzymuj je aktualne: prośba o fakturę kopiuje
dane zapisane w tej chwili, a późniejsza poprawka nie przepisuje już wystawionego dokumentu.

Adres powiadomień może być adresem konta albo osobnym adresem przestrzeni. Osobny adres
zaczyna działać dopiero po wpisaniu 6-cyfrowego kodu wysłanego na niego (kod wygasa po 15
minutach). Do tego czasu używany jest adres konta.

## Nagrody

Przestrzeń edukacyjna ma zakładkę **Rewards** z saldem **Bonus balance**, najbliższym
wygaśnięciem, kwotą **Earned this year** i podstawą **Monthly base**. Zadania (questy)
odblokowują się po zatwierdzeniu weryfikacji studenta, a zadanie może złożyć tylko
administrator przestrzeni przyciskiem **Submit a quest**. Przestrzenie Business i Personal
nie mają zakładki Rewards. Ich kredyty bonusowe są widoczne w **Billing**.

Kredyty bonusowe są oddzielone od płatnych i mogą wygasać. Przy obciążeniu są
zużywane przed płatnymi, więc bonus nie czeka niewykorzystany do wygaśnięcia.

## Strefa niebezpieczna

Zakładka **Danger zone** usuwa przestrzeń albo pozwala członkowi, który nie jest
właścicielem, z niej wyjść. Akcja **Delete workspace** jest dostępna dla właściciela
przestrzeni oraz dla członka, któremu przyznano uprawnienie **Delete workspace**
(właściciel może przekazać je administratorowi). Panel blokuje usunięcie, dopóki przestrzeń
ma:

- innego aktywnego lub zaproszonego członka,
- jakąkolwiek usługę, aktywną lub wygasłą,
- otwartą usługę rozliczaną z licznika,
- niezwolnione obciążenie rozliczeniowe (hold),
- saldo lub zarezerwowane saldo większe od zera,
- otwartą prośbę o fakturę albo
- nierozstrzygniętą prośbę o zwrot (oczekującą lub zatwierdzoną).

Panel wskazuje przeszkodę i co zrobić: usuń pozostałych członków, usuń usługi, pozwól
rozliczeniom się zakończyć, wydaj pozostałe saldo albo poczekaj na rozstrzygnięcie prośby
o fakturę lub zwrot.

Usunięcie przestrzeni jest trwałe: członkowie tracą dostęp, a ustawienia, portfel i
członkostwa są usuwane. Zgłoszenia supportu i powiadomienia przechodzą do przestrzeni
Personal właściciela. Przestrzeń Personal nigdy nie ma zakładki Danger zone i nie można jej
usunąć.

## Limity

Każde konto ma jedną przestrzeń Personal i do pięciu dodatkowych przestrzeni (Business lub
Education) łącznie. Po osiągnięciu limitu **New workspace** nie jest już wyświetlane. Próba
utworzenia kolejnej kończy się odmową `You have reached the limit of 5 additional
workspaces.` Konto może mieć tylko jedną przestrzeń Education: opcja Education jest
wyłączona w oknie tworzenia, a panel komunikuje `Your account already has an education
workspace. Re-verify it instead of creating another.`
