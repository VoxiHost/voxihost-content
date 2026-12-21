---
image: /assets/images/docs/pl/kyc-verification/og-image.png
title: "Weryfikacja tożsamości (KYC)"
description: "Zweryfikuj tożsamość przez DiDit, zrozum, co jest przechowywane i usuwane, oraz sprawdź, które funkcje wymagają weryfikacji."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: kyc-verification
locale: pl
status: published
section: docs
group: account
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---


## Dlaczego weryfikacja jest wymagana

Weryfikacja tożsamości (KYC) jest opcjonalna w codziennym użytkowaniu: przeglądanie,
wdrażanie i korzystanie ze standardowych usług działa bez niej. Odblokowuje funkcje
związane z ryzykiem prawnym lub nadużyciami:

- **Outbound SMTP (port 25)**: zdjęcie blokady poczty na porcie 25 dla instancji.
- **Welcome bonus**: jednorazowe kredyty powitalne, raz na konto. Standardową drogą jest
  ukończenie profilu podczas onboardingu lub podłączenie dostawcy logowania. Jeśli ta
  oferta nie została złożona, weryfikacja jest drogą alternatywną, zależną od kontroli
  kwalifikowalności.
- **Amnesty**: odzyskanie zawieszonej usługi zamiast jej utraty.
- **High-risk services and trials**: wszystko inne, co wymaga potwierdzonej tożsamości.

Weryfikacja blokuje też imię i nazwisko w profilu, żeby nie można było zmienić tożsamości
kryjącej się za kontem. Data urodzenia jest ustawiana raz przy rejestracji i pozostaje
tylko do odczytu niezależnie od weryfikacji.

## Rozpocznij weryfikację w DiDit

1. Otwórz **Account → Verification**.
2. W karcie **Start verification** zaznacz oba pola zgody: jedno na weryfikację tożsamości
   przez DiDit i przetwarzanie danych dokumentu tożsamości, drugie na biometryczne
   dopasowanie twarzy i kontrolę żywotności. Oba są wymagane. Możesz odmówić kontroli
   biometrycznej i poprosić support o alternatywę niebiometryczną.
3. Wybierz **Continue to DiDit** i przejdź proces DiDit: zrób zdjęcie dokumentu rządowego,
   a potem krótkie selfie i kontrolę żywotności. Musisz mieć co najmniej 16 lat. Decyzja
   zwykle zapada w mniej niż minutę.
4. Wróć do panelu. Status zmienia się na **Verified** po zatwierdzeniu decyzji albo na
   **In review**, dopóki DiDit kończy analizę.

Rozpoczęcie liczy się nawet po zamknięciu strony. Nieukończona kontrola wygasa po 24
godzinach, a konto ma łącznie dwie nieudane kontrole i cztery rozpoczęcia. Pozostała liczba
jest widoczna jako **Attempts left**.

Weryfikację prowadzi DiDit, nie support VoxiHost. Panel otrzymuje tylko decyzję oraz zapisy
zgód, których udzielasz na starcie.

## Co jest przechowywane, a co usuwane

DiDit przetwarza Twój dokument tożsamości, selfie i kontrolę żywotności. VoxiHost
przechowuje Twoje imię i nazwisko, datę urodzenia oraz zapis zgody z czasem, adresem IP
i przeglądarką, których użyłeś.

VoxiHost nie przechowuje dokumentów tożsamości, selfie ani danych biometrycznych. Po
decyzji panel natychmiast usuwa profil i sesję DiDit. DiDit nie przechowuje nic po decyzji,
a zdjęcia dokumentu i dane biometryczne są usuwane.

Retencja danych konta w pozostałym zakresie wynika z Polityki Prywatności. Nie wysyłaj
dokumentów tożsamości do supportu e-mailem. Używaj zakładki Verification.

## Status weryfikacji i blokowane pola

Zakładka Verification pokazuje jeden z tych statusów. Nagłówek profilu podsumowuje go jako
**KYC Verified**, **KYC Pending** lub **Unverified**.

| Status | Znaczenie | Co możesz zrobić |
|---|---|---|
| **Verified** | Dokument tożsamości zatwierdzony | Korzystaj z odblokowanych funkcji. Imię i nazwisko są zablokowane |
| **In review** | DiDit analizuje zgłoszenie, zwykle mniej niż minuta | Poczekaj. Panel wyśle wynik e-mailem. Wybierz **Refresh status**, aby sprawdzić ponownie |
| **Unavailable** | Weryfikacja jest niedostępna dla tego konta | Skontaktuj się z supportem. Twoje usługi w chmurze pozostają bez zmian |
| **Not verified** | Brak weryfikacji, ostatnia kontrola nie przeszła albo nie ma już prób. Linijka pod spodem mówi która | Rozpocznij weryfikację, gdy zostały próby. Jeśli zużyto obie, skontaktuj się z supportem |

Gdy status to **In review**, strona informuje, że nie musisz nic robić, i wyśle wynik
e-mailem, gdy DiDit zakończy analizę. **Refresh status** przeładowuje stronę. Gdy status to
**Unavailable**, może to oznaczać, że dokument zgłoszono jako zgubiony lub skradziony albo
że tożsamość jest powiązana z zablokowanym kontem. Skontaktuj się z supportem, a usługi
w chmurze pozostaną bez zmian. Gdy zużyto obie próby, support może przejrzeć zgłoszenie
i zresetować licznik, jeśli jest to uzasadnione. W tych dwóch ostatnich stanach karta
**Start verification** nie jest proponowana.

Po weryfikacji imię i nazwisko w profilu nie podlegają edycji (pole informuje, że
nazwisko jest zabezpieczone weryfikacją KYC). Jeśli są błędne, skontaktuj się z supportem,
zamiast tworzyć drugie konto. Data urodzenia pozostaje tylko do odczytu od rejestracji.
Skontaktuj się z supportem, jeśli jest błędna. Numer telefonu i adres nadal można edytować.

## Funkcje wymagające KYC

- **Outbound SMTP (port 25)**: w zakładce instancji **Firewall → Outbound control**
  przełącznik **SMTP mail block (port 25)** domyślnie blokuje wychodzący port 25, żeby
  przejęte instancje nie rozsyłały spamu. Dla niezweryfikowanego konta przełącznik jest
  wyłączony, a panel informuje, że wymaga weryfikacji KYC. Wybranie go pokazuje
  `Unblocking SMTP Port 25 requires KYC identity verification.` Gdy konto ma status
  **Verified**, możesz wyłączyć blokadę dla instancji. Zobacz
  [Reguły firewalla](/pl/docs/security/firewall-rules/).
- **Welcome bonus**: jednorazowe kredyty powitalne, raz na konto. Standardową drogą jest
  ukończenie profilu podczas onboardingu lub podłączenie dostawcy logowania. Jeśli to nie
  złożyło oferty, weryfikacja jest drogą alternatywną. Kontrole kwalifikowalności nadal
  obowiązują. Odbierz ofertę przyciskiem **Claim** na pulpicie. 30-dniowy termin liczy się
  od odebrania.
- **Amnesty**: odzyskanie zawieszonej usługi zamiast jej utraty.
- **High-risk services and trials**: wszystko inne, co wymaga potwierdzonej tożsamości.

## Rozwiązywanie problemów

| Problem | Co zrobić |
|---|---|
| Status długo pozostaje **In review** | Poczekaj. Panel wyśle wynik e-mailem. Wybierz **Refresh status**. Jeśli analiza trwa nietypowo długo, otwórz zgłoszenie |
| Status to **Unavailable** | Skontaktuj się z supportem. Może to nastąpić po zgłoszeniu dokumentu jako zgubionego lub skradzionego albo gdy tożsamość jest powiązana z zablokowanym kontem. Usługi w chmurze są bez zmian |
| **Not verified** bez pozostałych prób | Skontaktuj się z supportem. Może przejrzeć zgłoszenie i zresetować licznik, jeśli jest to uzasadnione |
| Ostatnia kontrola nie przeszła, a próby zostały | Wybierz **Start verification** ponownie z wyraźnym, dobrze oświetlonym zdjęciem dokumentu. Każde rozpoczęcie liczy się nawet po zamknięciu strony |
| Imię lub nazwisko zablokowane i błędne | Skontaktuj się z supportem z poprawnymi danymi i dowodem |
| Błędna data urodzenia | Skontaktuj się z supportem. Data urodzenia jest ustawiana raz przy rejestracji |
| Port 25 nadal zablokowany po zatwierdzeniu | Otwórz **Firewall → Outbound control** instancji i wyłącz **SMTP mail block (port 25)**. Przełącznik pozostaje wyłączony, dopóki status nie jest **Verified** |
| Brak oferty Welcome bonus | Sprawdź, czy status to **Verified**, odśwież pulpit i wybierz **Claim** przy ofercie. Kontrole kwalifikowalności nadal obowiązują |
