---
image: /assets/images/docs/pl/snapshots/og-image.png
title: "Kopie zapasowe i snapshoty"
description: "Twórz, przywracaj i usuwaj snapshoty instancji oraz sprawdź, co obejmuje dodatek cotygodniowych kopii zapasowych."
date: '2026-10-27'
updated: '2026-12-21'
translationKey: snapshots
locale: pl
status: published
section: docs
group: platform
author:
  name: VoxiHost Team
  link: https://voxihost.pl/
---

## Jak działają kopie

Kopie są zarządzane dla każdej instancji w zakładce **Backups**. Istnieją dwie funkcje
samoobsługowe oraz kopia awaryjna dostępna tylko przez support:

- **Snapshots** to punkty przywracania na żądanie przechowywane na dysku instancji. Każdy
  używa wykupionego miejsca na snapshot i jest usuwany automatycznie po **7 dniach**.
- **Weekly backups** to osobny dodatek rozliczany za sekundę, który co tydzień zapisuje
  automatyczną kopię zapasową w infrastrukturze kopii VoxiHost.
- **Emergency recovery** to codzienna kopia disaster-recovery przechowywana przez 2 dni i
  dostępna wyłącznie przez support.

Przywracanie zawsze zatrzymuje instancję i zastępuje jej bieżący dysk snapshotem. Kopie
obejmują całą instancję, a nie pojedyncze pliki, i nie zastępują eksportów na poziomie
aplikacji. Snapshoty i cotygodniowe kopie są dostępne na instancjach rozliczanych za
sekundę; nie zależą od osobnego planu godzinowego ani miesięcznego.

## Miejsca na snapshoty i opłaty

Snapshoty na żądanie wymagają miejsc na snapshoty. Miejsca są sprzedawane w pakietach po
**1**, **3** lub **5**, dostępna jest też opcja **Off**. Każde miejsce kosztuje **1% ceny
instancji** i jest rozliczane za sekundę, z ograniczeniem do miesięcznej kwoty pokazanej w
oknie. Jedno miejsce mieści jeden snapshot.

Gdy żadne miejsca nie są aktywne, sekcja **Snapshots** mówi **Snapshot slots are off** i
oferuje **Add snapshot slots**. Przy aktywnych miejscach stopka pokazuje **N snapshot
slots**, ile jest zajętych, oraz **Change slots**. Nie można zmniejszyć liczby miejsc poniżej
liczby obecnie przechowywanych snapshotów; najpierw usuń snapshoty.

Dodawanie lub zmiana miejsc używa przepływu **Choose** / **Review**:

- Okno pokazuje nową miesięczną sumę i **Charged now 0.00**; opłata jest rozliczana od tego
  momentu, nie pobierana z góry.
- Czas już wykorzystany nie jest zaliczany ani zwracany przy zmianie liczby miejsc.
- Ustawienie miejsc na **Off** zatrzymuje rozliczanie nowych snapshotów od tego momentu.
  Istniejące snapshoty zostają do wygaśnięcia; nowych nie można robić.

## Tworzenie snapshotu

1. Otwórz instancję i wybierz **Backups**.
2. W sekcji **Snapshots** wybierz **Take snapshot**. Przycisk pokazuje **Creating...** w
   trakcie tworzenia i jest wyłączony, gdy wszystkie miejsca są zajęte.
3. Nowy wiersz pojawia się ze znacznikiem czasu, **Ready to restore** oraz **Deletes in N
   days** albo **Deletes today**.

Robienie snapshotu nie zatrzymuje instancji. Każdy snapshot zajmuje jedno miejsce i jest
automatycznie usuwany 7 dni po utworzeniu.

Każdy wymieniony snapshot jest gotowy do użycia: nie ma osobnego stanu oczekiwania ani
weryfikacji, a **Ready to restore** jest pokazywane przy każdym z nich.

## Przywracanie snapshotu

1. Użyj kontrolki przywracania w wierszu snapshotu (tytuł **Restore snapshot**).
2. Potwierdź ostrzeżenie: instancja jest zatrzymywana i **wszystkie bieżące dane są
   nadpisywane**.
3. Instancja przechodzi w `restoring`, gdy dysk jest zapisywany z powrotem. Po zakończeniu
   przywracania uruchom instancję ponownie.

Przywracanie jest destrukcyjne. Jeśli potrzebujesz danych z bieżącego stanu, najpierw zrób
snapshot.

## Usuwanie snapshotu

Użyj kontrolki usuwania w wierszu snapshotu (tytuł **Delete snapshot**) i potwierdź. Usunięcie
jest trwałe i od razu zwalnia miejsce.

## Cotygodniowe kopie zapasowe

Cotygodniowe kopie to osobny dodatek rozliczany za sekundę. Po włączeniu co tydzień w
infrastrukturze kopii zapisywana jest automatyczna kopia zapasowa. Retencja wynosi **4**,
**13** lub **26 tygodni**, w cenie odpowiednio **20%**, **30%** albo **50%** ceny instancji,
rozliczanych za sekundę. Cotygodniowe kopie nie używają miejsc na snapshoty i nie są
wymienione w sekcji **Snapshots**.

Gdy dodatek jest wyłączony, sekcja pokazuje **Weekly backups are off** z **Enable weekly
backups**. Gdy jest aktywny, możesz wybrać **Change retention** albo go wyłączyć. Wyłączenie
zatrzymuje przyszłe automatyczne kopie, ale już wykonane kopie są przechowywane do końca
swojej retencji; miejsca na snapshoty są osobne i nie są tym dotknięte.

## Emergency recovery

VoxiHost przechowuje też codzienną kopię disaster-recovery przez **2 dni**, oddzielnie od
snapshotów i cotygodniowych kopii. Nie można jej włączyć ani przeglądać z panelu. Otwórz
zgłoszenie do supportu opisujące, co się stało; support może z niej przywrócić, jeśli
sytuacja się kwalifikuje. Zastrzegamy prawo odrzucenia zgłoszeń, które nie są nagłymi
przypadkami spowodowanymi czynnikami poza instancją i Twoją kontrolą.

## Co chroni co

| Funkcja | Czym jest | Retencja | Jak jest udostępniana |
|---|---|---|---|
| **Snapshots** | Snapshot na żądanie na dysku instancji | 7 dni | Samoobsługowo; 1% ceny instancji za miejsce, rozliczane za sekundę |
| **Weekly backups** | Cotygodniowa automatyczna kopia w infrastrukturze kopii | 4, 13 lub 26 tygodni | Samoobsługowy dodatek; 20%, 30% albo 50% ceny instancji |
| **Emergency recovery** | Codzienna kopia disaster-recovery | 2 dni | Tylko przez support; nie można jej włączyć ani przeglądać w panelu |

Kopie chronią dysk instancji. Nie chronią Twojego konta VoxiHost, więc włącz 2FA i trzymaj
osobne kopie wszystkiego, czego nie da się odtworzyć.
