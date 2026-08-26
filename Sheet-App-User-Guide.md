# Instrukcja użytkowania — Literature Cart Google Sheets App

Niniejszy dokument opisuje krok po kroku, jak zainstalować, skonfigurować i używać aplikacji **Literature Cart Google Sheets App** — dodatku do Google Sheets, który służy do zarządzania dyspozycjami, grafikami, listą osób, wydarzeniami i wysyłką e-mail dla wózków z literaturą.

Aplikacja jest instalowana w arkuszu Google Sheets za pomocą programu **Literature Cart Install Manager** (aplikacja desktopowa dla Windows) lub ręcznie przez `clasp`. Po instalacji działa jako panel boczny wewnątrz arkusza Google Sheets.

---

## Spis treści

1. [Wymagania](#wymagania)
2. [Instalacja aplikacji w arkuszu](#instalacja-aplikacji-w-arkuszu)
3. [Pierwsze uruchomienie i konfiguracja](#pierwsze-uruchomienie-i-konfiguracja)
4. [Interfejs główny](#interfejs-główny)
5. [Dyspozycje](#dyspozycje)
6. [Grafik](#grafik)
7. [Kalkulator](#kalkulator)
8. [Lista osób](#lista-osób)
9. [Wydarzenia](#wydarzenia)
10. [Email](#email)
11. [Archiwum](#archiwum)
12. [Sesje](#sesje)
13. [Ustawienia](#ustawienia)
14. [Narzędzia](#narzędzia)
15. [O programie](#o-programie)
16. [Rozwiązywanie problemów](#rozwiązywanie-problemów)

---

## Wymagania

- Konto Google z dostępem do **Google Sheets** i **Google Drive**
- Arkusz Google Sheets, w którym zostanie zainstalowany skrypt Apps Script
- Zainstalowany **Literature Cart Install Manager** (aplikacja desktopowa dla Windows) — patrz [instrukcja Install Manager](https://github.com/literature-cart/literature-cart-artifactory/wiki/User-Guide)
- Alternatywnie: `clasp` i Node.js do instalacji ręcznej (dla zaawansowanych)
- Przeglądarka internetowa (Chrome, Firefox, Edge, Safari)

Aplikacja działa jako panel boczny wewnątrz arkusza Google Sheets. Nie wymaga instalacji żadnego oprogramowania na komputerze użytkownika końcowego — wystarczy przeglądarka i dostęp do arkusza.

---

## Instalacja aplikacji w arkuszu

### Instalacja przez Install Manager (zalecane)

1. Uruchom aplikację **Literature Cart Install Manager** na komputerze Windows.
2. W zakładce **Instalacje** kliknij **Zainstaluj w arkuszu** i postępuj zgodnie z instrukcjami na ekranie.
3. Install Manager automatycznie wgra skrypt Apps Script do wybranego arkusza Google Sheets przy użyciu `clasp push`.
4. Po zakończeniu instalacji otwórz arkusz w przeglądarce — aplikacja będzie dostępna jako panel boczny.

Szczegółowe instrukcje instalacji znajdują się w [podręczniku użytkowania Install Manager](https://github.com/literature-cart/literature-cart-artifactory/wiki/User-Guide).

### Instalacja ręczna (dla zaawansowanych)

1. Sklonuj repozytorium `literature-cart-google-sheets-app`.
2. Utwórz plik `.clasp.json` z identyfikatorem skryptu (Script ID) z arkusza docelowego.
3. Uruchom `npm run deploy:prod` — skrypt zostanie zbudowany i wgrany do arkusza.

---

## Pierwsze uruchomienie i konfiguracja

Po pierwszym otwarciu aplikacji w arkuszu Google Sheets wyświetli się kreator pierwszej konfiguracji (jeśli aplikacja nie została jeszcze skonfigurowana). Kreator przeprowadzi przez podstawowe ustawienia:

1. **Właściciel arkusza** — imię i nazwisko osoby odpowiedzialnej za arkusz.
2. **Miejsca** — lokalizacje, w których ustawiane są wózki z literaturą (np. Centrum, Dworzec).
3. **Dni tygodnia** — dni, w których wózek jest ustawiany.
4. **Godziny** — godziny ustawienia wózka dla każdego dnia.
5. **Motyw** — wybór wyglądu (jasny, ciemny, systemowy).
6. **Język** — polski lub angielski.

Po ukończeniu kreatora aplikacja jest gotowa do użycia. Wszystkie ustawienia można później zmienić w zakładce **Ustawienia**.

---

## Interfejs główny

Główny interfejs aplikacji składa się z:

- **Paska zakładek** (góra) — 11 zakładek: Dyspozycje, Grafik, Kalkulator, Lista osób, Wydarzenia, Email, Archiwum, Sesje, Ustawienia, Narzędzia, O programie.
- **Menu bocznego** (lewo, wewnątrz aktywnej zakładki) — podstrony i akcje dostępne dla danej zakładki.
- **Paska narzędzi** (prawa strona paska zakładek) — ikony:
  - **Konsola diagnostyczna** (ikona robaka) — otwiera panel z logami aplikacji, przydatny przy rozwiązywaniu problemów.
  - **Skalowanie UI** (ikona lupy) — zmiana skali interfejsu od 50% do 200%.
  - **Język** (ikona globu) — przełącznik między polskim a angielskim.
  - **Wyloguj** (ikona wylogowania) — wylogowanie z bieżącej sesji.
  - **Zamknij** (ikona X) — zamknięcie panelu bocznego.
- **Obszaru treści** (prawo) — breadcrumb na górze oraz karta z zawartością aktywnej podstrony.

Każda zakładka ma własne menu boczne z podstronami i akcjami. Przełączanie między zakładkami odbywa się kliknięciem na nazwę zakładki na górnym pasku.

---

## Dyspozycje

Zakładka **Dyspozycje** służy do tworzenia miesięcznych dyspozycji dla wózków z literaturą — określenia, w których dniach, miejscach i godzinach wózek ma być ustawiany, oraz kto ma go obsługiwać.

Menu boczne zawiera cztery podstrony:

### Utwórz nowe dyspozycje

Kreator składający się z 9 kroków:

![Dyspozycje — kreator, krok 1: Miesiąc i rok](sheet-app-screenshots/instructions-create.png)

1. **Miesiąc i rok** — wybór miesiąca i roku, dla którego tworzone są dyspozycje.
2. **Dni z wózkiem** — zaznaczenie dni, w których wózek będzie ustawiany.
3. **Godziny wózka** — określenie godzin ustawienia dla każdego dnia.
4. **Osoby** — przypisanie osób do obsługi wózka.
5. **Wygląd** — ustawienia kolorów i wyglądu dyspozycji.
6. **Nazewnictwo** — konfiguracja nazw arkuszy i plików.
7. **Dostępność dyspozycji** — określenie, które dyspozycje mają być widoczne.
8. **Podsumowanie** — przegląd wszystkich ustawień przed utworzeniem.
9. **Tworzenie** — generowanie arkuszy dyspozycji.

Po ukończeniu kreatora aplikacja utworzy arkusze z dyspozycjami w bieżącym pliku Google Sheets.

### Podsumowanie

![Dyspozycje — Podsumowanie](sheet-app-screenshots/instructions-summary.png)

Widok podsumowania utworzonych dyspozycji z możliwością przeglądania statystyk i szczegółów.

### Ukryj dni / miejsca / godziny

![Dyspozycje — Ukryj dni / miejsca / godziny](sheet-app-screenshots/instructions-hide.png)

Narzędzie do ukrywania wybranych dni, miejsc lub godzin w arkuszach dyspozycji. Przydatne, gdy niektóre dyspozycje mają być tymczasowo ukryte przed drukiem lub eksportem.

### Drukuj dyspozycje

![Dyspozycje — Drukuj](sheet-app-screenshots/instructions-print.png)

Kreator drukowania dyspozycji z możliwością wyboru arkuszy, konfiguracji układu strony i podglądu przed drukiem.

---

## Grafik

Zakładka **Grafik** służy do tworzenia grafików obsługi wózków na podstawie dyspozycji. Grafik przypisuje konkretne osoby do konkretnych dni, miejsc i godzin.

Menu boczne zawiera cztery podstrony:

### Utwórz nowy grafik

![Grafik — kreator](sheet-app-screenshots/rooster-create.png)

Kreator składający się z 10 kroków:

0. **Wczytaj sesję** — opcjonalne wczytanie poprzedniej sesji grafiku.
1. **Arkusz źródłowy** — wybór arkusza dyspozycji jako źródła danych.
2. **Nazwa sesji** — nadanie nazwy sesji grafiku.
3. **Dni / miejsca / godziny** — konfiguracja dni, miejsc i godzin.
4. **Osoby** — wybór osób do uwzględnienia w grafiku.
5. **Wygląd** — ustawienia kolorów i wyglądu grafiku.
6. **Nazewnictwo** — konfiguracja nazw arkuszy.
7. **Podsumowanie** — przegląd ustawień przed utworzeniem.
8. **Układanie** — ręczne lub automatyczne układanie osób w grafiku.
9. **Tworzenie** — generowanie arkusza grafiku.

### Podsumowanie

![Grafik — Podsumowanie](sheet-app-screenshots/rooster-summary.png)

Widok podsumowania utworzonego grafiku ze statystykami obsługi.

### Ukryj dni / miejsca / godziny

![Grafik — Ukryj](sheet-app-screenshots/rooster-hide.png)

Narzędzie do ukrywania wybranych elementów w arkuszu grafiku.

### Drukuj grafik

![Grafik — Drukuj](sheet-app-screenshots/rooster-print.png)

Kreator drukowania grafiku z wyborem arkuszy i konfiguracją układu.

---

## Kalkulator

Zakładka **Kalkulator** służy do obliczania statystyk par (miejsc) — ile godzin wózek był ustawiony, ile osób obsługiwało, itp.

### Pokaż kalkulator

![Kalkulator — widok główny](sheet-app-screenshots/calculator-view.png)

Główny widok kalkulatora ze statystykami dla wybranych par i okresów.

### Drukuj kalkulator

![Kalkulator — drukowanie](sheet-app-screenshots/calculator-print.png)

Kreator drukowania wyników kalkulatora z konfiguracją układu.

---

## Lista osób

Zakładka **Lista osób** służy do zarządzania osobami przypisanymi do obsługi wózków.

### Pokaż listę osób

![Lista osób — widok główny](sheet-app-screenshots/people-list.png)

Tabela ze wszystkimi osobami w bazie — imię, nazwisko, telefon, e-mail oraz szczegółowe ustawienia każdej osoby (reguły, lata pionierskie, instrukcje).

Kliknięcie na osobę otwiera panel z jej ustawieniami:
- **Instrukcje** — preferencje dotyczące przypisywania do dyspozycji.
- **Pionier** — lata służby pionierskiej i ustawienia.
- **Reguły** — niestandardowe reguły przypisywania.

### Drukuj listę osób

![Lista osób — drukowanie](sheet-app-screenshots/people-print.png)

Kreator drukowania listy osób z wyborem kolumn i konfiguracją układu.

### Eksportuj do CSV

Eksport listy osób do pliku CSV. Otwiera się okno z opcjami eksportu (wybór kolumn, separator, kodowanie).

---

## Wydarzenia

Zakładka **Wydarzenia** wyświetla kalendarz wydarzeń związanych z obsługą wózków.

### Kalendarz

![Wydarzenia — Kalendarz](sheet-app-screenshots/events-calendar.png)

Widok kalendarza z wydarzeniami (dyspozycje, grafiki, sesje). Kliknięcie na wydarzenie otwiera okno szczegółów.

### Podsumowanie

Widok podsumowania wydarzeń z możliwością filtrowania po dacie i typie.

---

## Email

Zakładka **Email** służy do wysyłania powiadomień e-mail do osób obsługiujących wózki oraz śledzenia historii wysyłek.

### Wysyłki

![Email — Wysyłki](sheet-app-screenshots/email-send.png)

Zarządzanie wysyłkami e-mail — tworzenie nowych wysyłek, wybór odbiorców, edycja treści i harmonogramu wysyłki.

### Oś czasu

![Email — Oś czasu](sheet-app-screenshots/email-timeline.png)

Chronologiczny widok historii wysyłek e-mail z możliwością filtrowania i przeglądania szczegółów każdej wysyłki.

---

## Archiwum

Zakładka **Archiwum** służy do archiwizowania starych arkuszy i zarządzania retencją danych.

### Archiwum

![Archiwum — widok główny](sheet-app-screenshots/backup-archive.png)

Archiwizowanie arkuszy dyspozycji i grafików. Archiwizowane arkusze są przenoszone do osobnego folderu i oznaczane jako zarchiwizowane.

### Retencja

![Archiwum — Retencja](sheet-app-screenshots/backup-retention.png)

Konfiguracja automatycznego usuwania starych arkuszy po określonym czasie. Można ustawić różne okresy retencji dla dyspozycji i grafików.

---

## Sesje

![Sesje — widok główny](sheet-app-screenshots/sessions.png)

Zakładka **Sesje** wyświetla historię sesji tworzenia grafików. Każda sesja zawiera informacje o dacie utworzenia, źródłowych danych, ustawieniach i wynikach. Sesje można wczytać ponownie w kreatorze grafiku (krok 0 — Wczytaj sesję).

---

## Ustawienia

Zakładka **Ustawienia** zawiera konfigurację aplikacji podzieloną na kilka sekcji w menu bocznym:

### Właściciel arkusza

![Ustawienia — Właściciel arkusza](sheet-app-screenshots/settings-owner.png)

Imię i nazwisko właściciela arkusza oraz podstawowe informacje o arkuszu.

### Administratorzy

Zarządzanie listą administratorów arkusza — osoby, które mają dostęp do ustawień i narzędzi administracyjnych.

### Dozwolone arkusze

Lista arkuszy dozwolonych do operacji — określenie, które arkusze w pliku mogą być modyfikowane przez aplikację.

### Zachowanie

Ustawienia zachowania aplikacji — automatyczne odświeżanie, potwierdzenia, domyślne wartości.

### Motyw

![Ustawienia — Motyw](sheet-app-screenshots/settings-theme.png)

Wybór motywu wyglądu: jasny, ciemny lub systemowy. Dostępne są również predefiniowane palety kolorów.

### Język

Wybór języka interfejsu: polski lub angielski.

### Skalowanie UI

Ustawienie skali interfejsu od 50% do 200%. Zmiana skali wpływa na rozmiar wszystkich elementów interfejsu.

### Miejsca

![Ustawienia — Miejsca](sheet-app-screenshots/settings-places.png)

Zarządzanie miejscami ustawienia wózków (np. Centrum, Dworzec). Każde miejsce ma swoją nazwę i opcjonalny kolor.

### Dni tygodnia

Konfiguracja dni tygodnia, w których wózek jest ustawiany.

### Godziny

Ustawienie godzin ustawienia wózka dla każdego dnia tygodnia.

### Układanie grafiku

Ustawienia algorytmu układania grafiku — preferencje, ograniczenia i reguły automatycznego przypisywania osób.

### Retencja arkuszy

Konfiguracja automatycznego usuwania starych arkuszy dyspozycji i grafików.

### Wygląd (Dyspozycje / Grafik)

Ustawienia kolorów i wyglądu arkuszy dyspozycji i grafików.

### Nazewnictwo (Dyspozycje / Grafik)

Konfiguracja wzorców nazw arkuszy i plików dla dyspozycji i grafików.

### Zachowanie (Dyspozycje)

Ustawienia zachowania kreatora dyspozycji — domyślne wartości, automatyczne kroki.

### GMail

![Ustawienia — GMail](sheet-app-screenshots/settings-gmail.png)

Integracja z GMail do wysyłania powiadomień e-mail. Konfiguracja konta, szablonów i opcji wysyłki.

### Kalendarz Google

Integracja z Kalendarzem Google do synchronizacji wydarzeń.

### Gemini

Integracja z Google Gemini AI do automatycznego generowania treści.

### Szablony

Zarządzanie szablonami e-mail i dokumentów.

### Hasło główne

![Ustawienia — Hasło główne](sheet-app-screenshots/settings-password.png)

Ustawienie hasła głównego chroniącego dostęp do wrażliwych ustawień i narzędzi administracyjnych.

### Sesja

Konfiguracja wygasania sesji i automatycznego wylogowania.

---

## Narzędzia

![Narzędzia](sheet-app-screenshots/tools.png)

Zakładka **Narzędzia** zawiera funkcje administracyjne i diagnostyczne:

- **Wyczyść cache** — usuwa lokalny cache aplikacji.
- **Diagnostyka** — uruchamia testy diagnostyczne sprawdzające połączenie z Google Sheets, uprawnienia i integralność danych.
- **Eksport ustawień** — eksportuje wszystkie ustawienia aplikacji do pliku JSON.
- **Import ustawień** — importuje ustawienia z pliku JSON.
- **Chronione zakresy** — zarządzanie chronionymi zakresami w arkuszu.
- **Kreator konfiguracji** — ponowne uruchomienie kreatora pierwszej konfiguracji.
- **Test e-mail** — wysłanie testowej wiadomości e-mail w celu sprawdzenia konfiguracji GMail.
- **Wyzwalacze czasowe** — zarządzanie wyzwalaczami Apps Script (automatyczne zadania uruchamiane wg harmonogramu).
- **API Explorer** — przeglądarka metod API aplikacji dla zaawansowanych użytkowników.

---

## O programie

![O programie](sheet-app-screenshots/about.png)

Zakładka **O programie** zawiera:

- **Wersja aplikacji** — numer bieżącej wersji.
- **Dziennik zmian** — historia zmian w kolejnych wersjach.
- **Kod źródłowy** — link do repozytorium GitHub.
- **Diagnostyka** — szczegółowe informacje o środowisku i stanie aplikacji.
- **Akcje pierwszego uruchomienia** — skróty do konfiguracji i kreatora.

---

## Rozwiązywanie problemów

### Aplikacja nie ładuje się w arkuszu

1. Odśwież stronę arkusza w przeglądarce (Ctrl+Shift+R).
2. Sprawdź, czy skrypt Apps Script jest zainstalowany (Extensions → Apps Script).
3. Otwórz konsolę diagnostyczną (ikona robaka w prawym górnym rogu) i sprawdź logi.
4. Jeśli problem persists, użyj narzędzia **Wyczyść cache** w zakładce Narzędzia.

### Błędy uprawnień

1. Otwórz arkusz w przeglądarce.
2. Sprawdź, czy konto Google ma uprawnienia do edycji arkusza.
3. W zakładce Ustawienia → Administratorzy sprawdź, czy Twoje konto jest na liście.
4. W zakładce Ustawienia → Dozwolone arkusze sprawdź, czy arkusz jest na liście dozwolonych.

### E-maile nie są wysyłane

1. W zakładce Ustawienia → GMail sprawdź konfigurację integracji.
2. Użyj narzędzia **Test e-mail** w zakładce Narzędzia, aby wysłać testową wiadomość.
3. Sprawdź w zakładce Email → Oś czasu, czy wysyłki są rejestrowane.
4. Sprawdź wyzwalacze czasowe w Narzędzia → Wyzwalacze czasowe.

### Grafik nie jest generowany

1. Upewnij się, że dyspozycje dla danego miesiąca zostały utworzone w zakładce Dyspozycje.
2. W kreatorze grafiku (krok 1 — Arkusz źródłowy) sprawdź, czy wybrano właściwy arkusz dyspozycji.
3. Sprawdź, czy w zakładce Lista osób są osoby przypisane do obsługi.
4. Otwórz konsolę diagnostyczną i sprawdź logi podczas tworzenia grafiku.

### Zmiana języka nie działa

1. Kliknij ikonę globusa w prawym górnym rogu i wybierz język.
2. Odśwież stronę arkusza.
3. W zakładce Ustawienia → Język sprawdź, czy wybrany język jest zapisany.

### Skalowanie UI jest nieprawidłowe

1. Kliknij ikonę lupy w prawym górnym rogu.
2. Ustaw skalę na 100% (domyślnie).
3. Jeśli problem persists, wyczyść cache w Narzędzia → Wyczyść cache.

---

## Aktualizacja aplikacji

Aplikacja jest aktualizowana przez **Literature Cart Install Manager**. Gdy nowa wersja jest dostępna:

1. Install Manager automatycznie pobierze nową wersję skryptu (jeśli włączono automatyczne aktualizacje).
2. Alternatywnie, uruchom Install Manager i kliknij **Aktualizuj** przy wybranej instalacji.
3. Po aktualizacji odśwież stronę arkusza w przeglądarce.

Wersję aplikacji można sprawdzić w zakładce **O programie**.
