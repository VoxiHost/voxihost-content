---
image: /assets/images/docs/pl/console-access/og-image.png
title: "Konsola, SSH i RDP"
description: "Połącz się z VPS przez konsolę VNC, SSH lub Remote Desktop i znajdź dane dostępowe ustawione przy wdrożeniu."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: console-access
locale: pl
status: published
section: docs
group: platform
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---

## Przed połączeniem

- Instancja musi być `running`. Panel wyłącza połączenie z konsolą, gdy jest zatrzymana
  albo gdy trwa akcja zasilania.
- Potrzebujesz danych dostępowych ustawionych przy wdrożeniu: domyślnego użytkownika
  szablonu i hasła roota albo klucza SSH zainstalowanego przy pierwszym uruchomieniu.
- Do SSH potrzebujesz terminala: Terminal na macOS/Linux, PuTTY lub Windows Terminal w
  Windows. **SSH** to tekstowy sposób sterowania serwerem z Twojego komputera.

## Konsola VNC

VNC to zdalny ekran w przeglądarce: pokazuje wyświetlacz serwera i wysyła Twoje wejście z
klawiatury, jak zdalne sterowanie jego monitorem.

Zakładka **Console** daje ekran i klawiaturę nawet wtedy, gdy sieć lub SSH jest niedostępne.

1. Otwórz instancję i wybierz **Console**.
2. W **Instance console** wybierz **Connect to console**. Podczas startu sesji panel pokazuje
   **Connecting...** i **Requesting console access ticket.**
3. Pracuj w **VNC session** (oznaczonej jako **Connected**). Użyj przycisku pełnego ekranu,
   aby powiększyć widok, oraz menu **Controls** dla **Paste to console**, **Ctrl + Alt +
   Del**, **Windows key**, **Quality** (**High**, **Medium**, **Low**), **Local cursor** i
   **Virtual keyboard** na urządzeniach dotykowych.
4. Wybierz **Disconnect**, gdy skończysz.

Konsola łączy się tylko wtedy, gdy instancja jest `running`. Jeśli jest zatrzymana, najpierw
ją uruchom. Konsola to ścieżka odtworzenia przy błędnej regule zapory lub nieudanej
konfiguracji SSH: nie wymaga, by stos sieciowy serwera był osiągalny.

## Dane dostępowe instancji

Zakładka Console pokazuje też **Instance credentials**: **Default user** oraz hasło ustawione
przy wdrożeniu. Domyślny użytkownik pochodzi z szablonu systemu i nie zawsze to `root`.

- Wiersz hasła jest zwykle opisany **Default password**.
- Jeśli przy pierwszym uruchomieniu zainstalowano klucze SSH, wiersz ma etykietę **Fallback
  password**, bo klucze są głównym sposobem logowania, a hasło pozostaje zapasowym.
- Użyj kontrolek pokazywania i kopiowania, aby uniknąć błędów przepisywania.

Jeśli zmieniłeś hasło w systemie operacyjnym, kopia w panelu jest nieaktualna. Przechowuj
własne dane dostępowe w menedżerze haseł.

## Dostęp SSH

Panel **Access methods** w zakładce Console pokazuje dokładne polecenie dla domyślnego
użytkownika szablonu i publicznego adresu IPv4 z przyciskiem kopiowania:

```bash
ssh <defaultUser>@<public-ipv4>
```

Jeśli wybrany obraz nie obsługuje SSH, wiersz mówi **Not available**. Uwierzytelnij się
hasłem z wdrożenia albo kluczem zainstalowanym przy pierwszym uruchomieniu.

Wiersz **SSH keys** pokazuje **None** (password only), gdy nie ma kluczy, albo liczbę
zainstalowanych kluczy. Wybierz go, aby otworzyć **Assigned SSH keys**. Klucze są zapisywane
w `authorized_keys` domyślnego użytkownika przy pierwszym uruchomieniu. Usunięcie klucza z
konta nie usuwa go z działającej instancji.

Zalecane praktyki:

- Utwórz nie-rootowego użytkownika z sudo i wyłącz logowanie hasłem, gdy klucze działają.
- Trzymaj konsolę pod ręką do potwierdzenia dostępu kluczem.
- Zezwól na port 22 tylko z adresów, których używasz. Zobacz
  [Reguły zapory](/docs/security/firewall-rules/).
- Konfigurację kluczy omawiają
  [Jak zabezpieczyć SSH na Ubuntu i Debianie](/guides/secure-ssh-ubuntu-debian/) oraz
  [Jak zabezpieczyć SSH na CentOS i RHEL](/guides/secure-ssh-centos-rhel/).

## Dostęp RDP

Instancje Windows obsługujące Remote Desktop pokazują publiczny adres IPv4 w wierszu **RDP**
w **Access methods** z przyciskiem kopiowania. W przeciwnym razie wiersz mówi **Not
available**. Zaloguj się domyślnym użytkownikiem i danymi dostępowymi z **Instance
credentials**. Sprawdź, czy zapora Windows przepuszcza RDP, i ogranicz adresy źródłowe w
zaporze instancji.

## Rozwiązywanie problemów z dostępem

| Objaw | Co sprawdzić |
|---|---|
| Przycisk konsoli jest wyłączony | Potwierdź, że instancja jest `running` i nie trwa akcja zasilania |
| Konsola wisi na **Connecting...** | Potwierdź, że instancja jest `running`. Zamknij i otwórz kartę. Spróbuj innej przeglądarki. Jeśli trwa, użyj SSH lub otwórz zgłoszenie |
| SSH odrzuca połączenie | Instancja działa, publiczny adres IP jest przypisany, port 22 jest dozwolony w zaporze |
| Uwierzytelnianie SSH nie działa | Użyj danych z wdrożenia albo sprawdź, czy klucz SSH został zainstalowany przy pierwszym uruchomieniu |
| RDP pokazuje **Not available** | Obraz nie obsługuje RDP. Użyj konsoli lub SSH, jeśli są dostępne |
| Konsola się łączy, ale system się nie uruchamia | Zainstaluj system ponownie z Danger zone albo przywróć snapshot |
| Brak dostępu po zmianie zapory | Użyj konsoli albo popraw regułę w zakładce Firewall |

Jeśli żadne z tych rozwiązań nie przywróci dostępu, otwórz zgłoszenie do supportu z nazwą
instancji, publicznym adresem IP, dokładnym błędem i czasem jego wystąpienia.
