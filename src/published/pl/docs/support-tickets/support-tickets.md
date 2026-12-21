---
image: /assets/images/docs/pl/support-tickets/og-image.png
title: Zgłoszenia do supportu
description: "Kontakt z supportem VoxiHost: utwórz zgłoszenie, wybierz dział i priorytet, odpowiadaj z załącznikami i śledź status."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: support-tickets
locale: pl
status: published
section: docs
group: account
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---


## Godziny supportu

Zespół jest dostępny **12:00-20:00 CET**, a wsparcie best-effort działa 24/7. Zgłoszenia są
obsługiwanym kanałem dla spraw konta, płatności i techniki; dołącz wystarczająco dużo
szczegółów, aby uniknąć dodatkowej rundy.

Dostęp kontrolują role przestrzeni roboczej: wyświetlenie strony Support wymaga
`support.view`, otwarcie zgłoszenia `support.create`, a odpowiedź `support.reply`.

## Utwórz zgłoszenie

1. Otwórz **Support** w menu bocznym.
2. Wybierz **Open New Ticket**.
3. Wybierz **Topic**: Technical support, Billing & payments, Account & security, Sales, Legal
   & privacy lub Something else.
4. Jeśli wybierzesz **Legal & privacy**, wybierz **Request type**: Complaint (reklamacja),
   Automated decision explanation, Privacy / DPA request, DPA signed copy, DPA audit request,
   Subprocessor objection, Data return before deletion (B2B) lub Amnesty data deletion
   request. Formalne wnioski obsługiwane są w terminach ustawowych.
5. Opcjonalnie wybierz **Service**. Lista zawiera Twoje usługi albo **Not service-specific**.
6. Wybierz **Priority**: Low, Medium, High lub Emergency. Emergency używaj tylko przy awariach
   lub incydentach bezpieczeństwa.
7. Podaj **Subject** (5-255 znaków) i **Message** (10-20,000 znaków).
8. Wybierz **Submit Ticket**.

Zgłoszenie dostaje numer w formacie `VX-XXXXXX` i pojawia się w zakładce **Active**; otwórz je
z listy. Możesz otworzyć dwa zgłoszenia na pięć minut. Formularz tworzenia nie ma pola
załączników: pliki dołącz przy odpowiedzi na stronie zgłoszenia.

## Statusy zgłoszeń

| Status | Znaczenie | Kto działa dalej |
|---|---|---|
| **Open** | Nowe zgłoszenie, brak odpowiedzi | Support |
| **Customer-Reply** | Ty odpowiedziałeś, support jeszcze nie | Support |
| **Answered** | Support odpowiedział | Ty |
| **Closed** | Zgłoszenie zakończone, tylko do odczytu dla Ciebie | Otwórz nowe albo czekaj na odpowiedź supportu |

Zamknięte zgłoszenie jest tylko do odczytu dla klienta, ale obsługa nadal może na nie
odpowiedzieć, co otwiera je ponownie jako **Answered**. Plakietka w menu bocznym liczy
zgłoszenia wymagające Twojej uwagi; zamknięte zgłoszenia można też ocenić.

## Odpowiedź i załączniki

Otwórz zgłoszenie, aby zobaczyć wątek rozmowy. Wpisz odpowiedź i wyślij ją; **Enter** wysyła
wiadomość, a **Shift+Enter** przechodzi do nowej linii. Między odpowiedziami obowiązuje
3-sekundowa przerwa. Spinacz pozwala dołączyć zrzuty ekranu lub logi.

Załączniki są przyjmowane tylko na stronie odpowiedzi, nie w formularzu tworzenia. Limity:

- Do **5 plików na wiadomość**, **5 MB każdy** i **256 MB** załączników na konto.
- Dozwolone typy: obrazy (jpg, jpeg, png, gif, webp, bmp), dokumenty (pdf, txt, log, md, csv,
  json, xml, yaml, yml), konfiguracje i diagnostyka (conf, cfg, ini, sql, pcap) oraz archiwa
  (zip, gz, tgz, tar, 7z, rar).
- Pliki wykonywalne, skrypty, HTML i SVG są odrzucane.

Załączniki powinny być istotne i wolne od sekretów. Nigdy nie dołączaj dokumentów tożsamości,
haseł, kluczy API ani pełnych numerów kart; support poprosi o nie bezpiecznym kanałem.

## Terminy odpowiedzi i ocena

Pierwsza odpowiedź obsługi zatrzymuje zegar odpowiedzi i jest oznaczana jako pierwsza
odpowiedź zgłoszenia. Terminy:

- **48 godzin** na pierwszą odpowiedź domyślnie.
- **Complaint**: 14 dni dla konsumentów, 30 dni dla kont biznesowych.
- **Automated decision explanation**: 14 dni.
- **Privacy / DPA request**, **DPA signed copy**, **DPA audit request**,
  **Subprocessor objection**, **Data return before deletion (B2B)** i **Amnesty data deletion
  request**: 30 dni.

Po zamknięciu zgłoszenia możesz jednorazowo ocenić obsługę jako **good**, **neutral** lub
**bad** przez link w wiadomości lub potwierdzenie na stronie Support. Oceny nie można zmienić
po wysłaniu.

## Zamknij zgłoszenie i pobierz transkrypt

- **Close Ticket** kończy wątek i jest widoczny, dopóki zgłoszenie nie jest **Closed**.
  Zamknięte zgłoszenie jest tylko do odczytu dla Ciebie.
- **Download Transcript** zapisuje całą rozmowę do archiwum. Pojawia się, gdy zgłoszenie jest
  **Closed**.

Jeśli problem wróci, otwórz nowe zgłoszenie i wskaż numer poprzedniego.

## Co dołączyć

Dobre zgłoszenia dostają szybsze odpowiedzi. Dołącz:

- Nazwę instancji i publiczny adres IP albo e-mail konta.
- Dokładny komunikat błędu lub treść statusu.
- Kiedy problem się zaczął i co wtedy się zmieniło.
- Przeglądarkę lub klienta, jeśli problem dotyczy samego panelu.
- Istotne zrzuty ekranu lub fragmenty logów.

Przy problemach z płatnościami dodaj datę transakcji, kwotę i numer dokumentu. Przy problemach
z firewallem podaj adres źródłowy i sprawdź, czy **Analyze IP State** w **Blocked IPs**
wskazuje przyczynę.
