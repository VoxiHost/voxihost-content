---
image: /assets/images/docs/pl/account-security/og-image.png
title: "Logowanie i bezpieczeństwo"
description: "Zaloguj się hasłem lub przez OAuth, zresetuj hasło, włącz 2FA, przeglądaj sesje i zarządzaj wymaganymi regulaminami."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: account-security
locale: pl
status: published
section: docs
group: account
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---


## Logowanie

Strona logowania przyjmuje adres e-mail i hasło albo szybkie logowanie przez Google, GitHub,
Discord lub Fluxer. Użyj opcji pokaż/ukryj, jeśli wpisujesz hasło na współdzielonym
urządzeniu, i pozostaw **Keep me signed in** wyłączone, chyba że urządzenie jest Twoje.

Zalogowana sesja kończy się sama po godzinie bez aktywności, nawet z włączonym **Keep me
signed in**. Kolejne żądanie wraca na stronę logowania z komunikatem, a zapamiętane urządzenie
jest unieważniane razem z sesją, więc trzeba zalogować się ponownie. **Keep me signed in**
oszczędza hasło tylko przy *nowej* sesji; nie przedłuża bezczynnej.

Jeśli konto ma włączone uwierzytelnianie dwuskładnikowe, ekran **2-Step Verification** poprosi
o kod po hasle. Wpisz kod dla włączonej metody (aplikacja uwierzytelniająca albo e-mail) lub
użyj kodu odzyskiwania, a następnie wybierz **Verify and sign in**. Przy kodach e-mail możesz
poprosić o nowy kod po odczekaniu limitu wysyłki.

## Założenie konta

1. Podaj adres e-mail i datę urodzenia. Musisz mieć co najmniej 16 lat; daty urodzenia nie da
   się później zmienić. Wybierz **Continue**.
2. Ustaw hasło i potwierdź je. Przy rejestracji przez Google, GitHub, Discord lub Fluxer
   ustawiasz hasło przyciskiem **Set password** po zalogowaniu u dostawcy.
3. Przy standardowej rejestracji **Check your inbox** prosi o 6-cyfrowy kod z e-maila,
   zaakceptowanie Terms of Service, Privacy Policy, SLA i Fair Usage Policy oraz wybranie
   **Verify email**. Konta w wieku 16–17 lat potwierdzają też zgodę rodzica lub opiekuna.
4. Jeśli kod nie dotarł, użyj **Didn't get the code? Resend** po odczekaniu limitu. Przy złym
   adresie wybierz **Wrong email? Change address**.
5. Onboarding pyta następnie o dane profilu (data urodzenia z kroku 1 jest tylko do odczytu),
   adres rozliczeniowy i Preferences, a kończy się przyciskiem **Done**. Jeśli przerwiesz,
   kolejne zalogowanie wróci do onboardingu.

Część kont musi przy pierwszym logowaniu zaakceptować wymagany regulamin. Strona go wyjaśnia
i oferuje przycisk potwierdzenia (zwykle **Confirm and Continue**); jeśli nie akceptujesz,
wybierz **Log Out**.

## Reset hasła

1. Na stronie logowania otwórz link resetowania hasła.
2. Podaj adres e-mail i wybierz **Send reset link**.
3. Otwórz wiadomość i skorzystaj z linku.
4. Wpisz dwukrotnie nowe hasło i wyślij.

Linki resetowania są jednorazowe i wygasają po godzinie. Nieprawidłowy lub wygasły link
pokazuje **Link expired or invalid** z akcją **Try again**. Reset hasła wylogowuje wszystkie
inne urządzenia i unieważnia zapamiętane logowania wszędzie; zaloguj się ponownie nowym hasłem.
Reset zmienia tylko hasło; logowanie OAuth i ustawienia 2FA pozostają bez zmian.

Nowe hasło musi mieć co najmniej 12 znaków i łączyć wielkie i małe litery, cyfrę oraz znak
specjalny. Jest też sprawdzane w znanych wyciekach i odrzucane, jeśli już się w nich pojawiło.

## Uwierzytelnianie dwuskładnikowe

Włącz 2FA w **Account → Security**:

1. Znajdź **Two-Factor Authentication** i otwórz je.
2. Wybierz **Authenticator app** albo **Email codes**. W danej chwili może być aktywna tylko
   jedna metoda.
3. Przy aplikacji uwierzytelniającej przejdź kroki konfiguracji (kod QR lub sekret) i zachowaj
   dane odzyskiwania w bezpiecznym miejscu.

Po włączeniu każde nowe logowanie wymaga kodu. Aby wyłączyć metodę, otwórz kartę i wybierz
ponownie aktywną metodę. Jeśli stracisz dostęp do aplikacji, najpierw wypróbuj opcje
odzyskiwania pokazane podczas konfiguracji. Gdy żadna nie działa, skontaktuj się z supportem
z e-mailem konta i dowodem własności; odzyskanie nie jest możliwe z poziomu panelu.

## Aktywne sesje

Zakładka Security zawiera **Sessions & activity**:

- **Active sessions** otwiera panel z listą zalogowanych urządzeń wraz z urządzeniem
  i przeglądarką, adresem IP i ostatnią aktywnością. Bieżąca sesja jest oznaczona **Current**
  i nie można jej tam odwołać; wybierz unieważnienie na innej sesji, aby zakończyć ją od razu.
  Kolejne żądanie z tego urządzenia wymaga ponownego logowania.
- **Sign-in history** otwiera osobny panel z udanymi i nieudanymi próbami logowania oraz
  wpisami kodów 2FA, z adresem IP, czasem i przeglądarką.
- Jeśli widzisz nieznaną sesję, najpierw zmień hasło, potem ją unieważnij.

## Szybkie logowanie (OAuth)

Wiersz **Quick Login (OAuth)** otwiera okno z dostawcami w kolejności Google, GitHub, Discord
i Fluxer. Podłączaj i odłączaj ich tam. Odłączenie usuwa metodę logowania; upewnij się, że
pozostaje inne hasło lub metoda, zanim to zrobisz.

## Jeśli logowanie się nie udaje

| Objaw | Co zrobić |
|---|---|
| Błędne hasło | Użyj linku resetowania na stronie logowania |
| Link resetowania wygasł | Poproś o nowy link i użyj go od razu |
| Logowanie dostawcą odrzucone | E-mail należy już do konta: zaloguj się hasłem i podłącz dostawcę w **Account → Security** |
| Kod 2FA odrzucany | Sprawdź automatyczne ustawienie zegara, poproś o nowy kod lub użyj drugiej włączonej metody |

## Wiadomości marketingowe i wypisanie

Link wypisania w wiadomościach marketingowych zatrzymuje wyłącznie komunikację marketingową.
Wiadomości o koncie, bezpieczeństwie, płatnościach i usługach pozostają bez zmian. Kategorie
powiadomień ustawisz w preferencjach profilu; włączenie **Promotions & Updates** wymaga
potwierdzenia linkiem z e-maila. Zobacz [Profil i preferencje](/pl/docs/account/settings/).
