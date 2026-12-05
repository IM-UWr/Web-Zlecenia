# Zlecenie 72 (5.12.2026): Pages CMS 3.0 — nowe adresy (mapa, Podgląd, README) i alarm „Kontrola CMS” — WYKONANE

*Przenumerowane 5.12, ok. 21:00 (wcześniej 71). Konfiguracje formularzy przeszły do zlecenia 71 („Pages CMS 3.0 — pełny przegląd i naprawa konfiguracji formularzy”), które idzie najpierw.*

**Skąd to zlecenie.** Ok. 1.12.2026 darmowa wersja online Pages CMS (`app.pagescms.org`) przeszła na wersję 3.0, przepisaną od nowa. 5.12 wieczorem redaktorzy zgłosili, że nie mogą edytować. Czat sprawdził przyczyny:
- **Nowe adresy.** Stare linki `app.pagescms.org/IM-UWr/<repozytorium>` (z `/main` i bez) dają „Page not found”. W kodzie aplikacji trasy repozytorium mają teraz postać `/github/$owner/$repo/$branch/…`, a w tym:
  - `…/collection/$name`;
  - `…/collection/$name/entry/$` i `…/collection/$name_/edit/$`;
  - `…/collection/$name_/new`;
  - `…/file/$name`;
  - `…/media/$name`;
  - `…/configuration`, `…/collaborators`.

  Nowy link bez logowania przekierowuje na `/sign-in?redirect=…`, a po zalogowaniu wraca do repozytorium. Sprawdzone 5.12 w przeglądarce dla Web-Studia i Web-Aktualnosci.
- **Ostrzejsze sprawdzanie `.pages.yml`.** Pages CMS 3.0 odrzuca cały plik z nieznanym kluczem, a wersja 2 takie klucze pomijała. W Web-Nauka (linie 469–470, pole `uwagi` w `publikacje-wykazy`) etykieta rozpadła się na dwie linie przy migracji 29.10:
  ```
          label: Uwagi (np. język
          „w druku”): null
  ```
  CMS pokazuje przez to „Configuration: Invalid” i pusty panel. Treści i strona są nietknięte. Ręczny przegląd czatu nie znalazł podobnych błędów w pozostałych 16 repozytoriach.
- **Mapa CMS** (`dok/dla-redaktorow/mapa-cms.html` i PDF) oraz linki „Popraw w CMS” na Podglądzie mają stary format.
- **Decyzja właściciela 5.12, 20:44:** „Alarm dopisz do zlecenia”. Pages CMS będzie się dalej zmieniał bez uprzedzenia, więc ma przychodzić ostrzeżenie, zanim zauważą to redaktorzy.

## Zasady pracy
- Jak w `.przekazanie/zlecenia/zasady.md`: lokalna gałąź robocza, na `main` dopiero po „push” właściciela, po `git pull --rebase`.
- **Repozytoria treści:** tylko pliki `README.md` (punkt 3); `.pages.yml` zmienia zlecenie 71. Zawsze od świeżego `main`, zwykły commit, bez force-push.
- **Zlecenie 70** (Web-Core na serwer) czeka w kolejce i zmienia te same pliki: `podglad-przekaznik.yml` (lista `wlacz`) i `dok/start-strony.md`. **Kolejność: 71 (konfiguracje), potem to zlecenie, potem 70.** 70 zrobi rebase i przy przepisywaniu `start-strony.md` zachowa nowy format linków CMS.
- **Numer:** jeśli 72 jest zajęte, weź pierwszy wolny numer.
- Raport: `.przekazanie/raporty/RAPORT-ZLECENIE-72.md` i wpis w dzienniku.

## 1. Mapa CMS
- **Łatka:** nałóż `zlecenia/72-zalaczniki/mapa-cms.patch` (`git am` albo `git apply`). Zmienia tylko `dok/dla-redaktorow/mapa-cms.html`:
  - 17 linków „CMS ↗” w formacie `https://app.pagescms.org/github/IM-UWr/<Repozytorium>/main`;
  - „stan na 5 grudnia 2026”;
  - ramka „1. Logowanie”: wejście przez app.pagescms.org (z zakładek), „Continue with email”, adres z zaproszenia; gdy link nie działa, wejść tą drogą.

  **Jeśli `origin/main` ma już commit „Mapa CMS: nowe adresy Pages CMS 3.0…”** (czat mógł go wypchnąć po „push”), pomiń łatkę.
- **PDF na Windowsie:** wygeneruj go zwykłym skryptem `node skrypty/pdf-dla-redaktorow.mjs` (Edge, Segoe UI). Czat zrobił w chmurze wersję z krojem Selawik; jeśli jest już na `main`, podmień ją wersją z Windowsa.
  - Commituj tylko `Mapa-CMS-IM-UWr.pdf`. Skrypt robi też ściągawkę, która różniłaby się tylko datą w nagłówku; jej nie commituj, chyba że zmieniło się źródło.
  - Mapa ma 2 strony, a skrypt kończy się bez błędu.

## 2. Linki „Popraw w CMS” na Podglądzie
- **`formularzWCms()`** w `src/lib/podglad.ts`: dziś `https://app.pagescms.org/${organizacja.toLowerCase()}/${repo.toLowerCase()}/main/…`. Ma być `https://app.pagescms.org/github/<Organizacja>/<Repozytorium>/main/…`, z wielkością liter jak w `tresci.json`. Nie wiadomo, czy 3.0 rozróżnia wielkość liter, więc bezpieczniej dokładnie.
- **Trasa do edycji istniejącego wpisu:** ustal w źródle Pages CMS 3.0 (`hunvreus/pagescms`, gałąź `main` / znacznik `3.0.1`, pliki tras). Chodzi o to, czy to `collection/<nazwa>/entry/<ścieżka>`, czy `collection/<nazwa>/edit/<ścieżka>`, i jak kodowana jest ścieżka pliku (`encodeURIComponent` czy zwykłe `/`). To samo dla formularzy jednego pliku (`file/<nazwa>`). W raporcie wpisz, skąd to wiesz.
- **Testy:** zaktualizuj oczekiwane adresy w `skrypty/test-stanu-budowy.mjs` (linie z `app.pagescms.org`) i uruchom test.
- **Sprawdzenie w przeglądarce bez logowania:** każdy rodzaj linku (kolekcja z wpisem, formularz jednego pliku, referat seminarium) ma przekierować na `/sign-in?redirect=…` z pełną ścieżką, a nie pokazać „Page not found”. Właścicielowi daj w raporcie 3 przykładowe linki do kliknięcia po zalogowaniu.

## 3. Pozostałe stare linki
- Przeszukaj Web-Core (bez `node_modules`, `dist`, `.tresci`), Web-Podglad i 17 repozytoriów treści pod kątem `app.pagescms.org/`, po którym nie ma `github/`. Popraw wszystkie, m.in.:
  - `README.md` w Web-Core. Linia 19 każe dziś logować się „kontem GitHub (albo przez link z zaproszenia…)”; ma być jak w mapie: redaktor przez „Continue with email”, administrator przez GitHub;
  - `dok/start-strony.md` (linie 95 i 116);
  - `README.md` w repozytoriach treści (dziś 10 plików).
- Historia w Web-Zlecenia zostaje bez zmian.

## 4. Konfiguracje formularzy
Zrobione w zleceniu 71. Tu tylko sprawdź, że walidator z punktu 5A nie zgłasza błędów.

## 5. Alarm: `.github/workflows/kontrola-cms.yml` („Kontrola CMS”)
**Kiedy:** raz w tygodniu (np. poniedziałek `23 5 * * 1`) i ręcznie (`workflow_dispatch`). Dopisz go do listy `wlacz` w `podglad-przekaznik.yml` (ochrona przed wyłączeniem po 60 dniach).

**A. Konfiguracje formularzy.**
- `.pages.yml` każdego repozytorium z `tresci.json` (z `main`) sprawdzony walidatorem Pages CMS w dwóch wersjach:
  - najnowszy znacznik wydania;
  - gałąź `main` projektu `hunvreus/pagescms`, bo wersja online bywa przed wydaniem.
- **Sposób:** użyj sposobu uruchomienia walidatora opisanego w raporcie zlecenia 71. Wybierz najprostszy działający i opisz go w raporcie:
  - oficjalna komenda walidacji z pakietu npm `pagescms`, jeśli istnieje;
  - w przeciwnym razie klon źródła w danej wersji, `pnpm install --frozen-lockfile --ignore-scripts` i wywołanie `validateConfigurationSource` z `src/shared/configuration-source.ts`. Uwaga: `configuration-schema.ts` importuje moduł wirtualny `#pagescms/deployment/client`, więc zwykły import w node może nie zadziałać. Wtedy przez ich konfigurację vitest/vite.
- **Wynik:** repozytorium, linia, komunikat. Ostrzeżenia (`warning`) tylko w podsumowaniu, błędy (`error`) uruchamiają alarm.

**B. Linki do CMS.**
- Playwright (Chromium) otwiera bez logowania:
  - każdy link „CMS ↗” z `mapa-cms.html`;
  - po jednym przykładzie linku z `formularzWCms()` dla kolekcji, formularza jednego pliku i referatu.
- **Wynik:** poprawny link kończy się na `/sign-in?redirect=…`. Jako błąd liczy się:
  - tekst „Page not found”;
  - tekst „Could not start the app”;
  - brak odpowiedzi.

**C. Nowa wersja Pages CMS (informacja, nie błąd).**
- Najnowszy znacznik wydania porównany z wersją zapisaną w `dok/pagescms-wersja.txt` (nowy plik, dziś `3.0.1`).
- Przy różnicy osobne zgłoszenie „Nowa wersja Pages CMS X.Y.Z — przejrzyj zmiany” (etykieta `cms-wersja`) z linkiem do opisu wydania. Zamyka się samo, gdy plik ma już nową wersję.
- Bot nie commituje do `main`. Plik aktualizuje człowiek albo Code przy przeglądzie.

**Alarm:**
- przy błędzie z A albo B przebieg kończy się niepowodzeniem, więc przychodzi mail z GitHuba;
- otwiera się albo dostaje komentarz jedno zgłoszenie „Alarm: Pages CMS” (etykieta `cms-alarm`) z listą problemów po polsku i podpowiedzią, co zrobić:
  - zły link → nowy format adresów w mapie i `podglad.ts`;
  - błąd konfiguracji → poprawić `.pages.yml` (repozytorium, linia);
- gdy wszystko wróci do normy, zgłoszenie zamyka się samo z komentarzem. Uprawnienia: `issues: write`, `contents: read`.

**Test alarmu:**
- ręczny przebieg na stanie po poprawkach daje sukces;
- przebieg z celowo zepsutym wejściem (np. parametr `workflow_dispatch` wskazujący kopię Web-Nauka `.pages.yml` sprzed poprawki i jeden link w starym formacie) otwiera zgłoszenie z oboma problemami;
- kolejny przebieg na zwykłym stanie je zamyka. Zgłoszenie testowe zamknij.

## Kryteria odbioru
1. **Mapa:** w `Mapa-CMS-IM-UWr.pdf` (2 strony, wygenerowany na Windowsie) wszystkie linki CMS mają format `/github/IM-UWr/<Repozytorium>/main`. W źródle i PDF-ie nie ma starego formatu.
2. **Podgląd:** `formularzWCms()` daje nowy format. `test-stanu-budowy.mjs` przechodzi, a 3 rodzaje linków bez logowania prowadzą do `/sign-in?redirect=…`.
3. **Zero starych linków:** w Web-Core, Web-Podglad i repozytoriach treści nie ma `app.pagescms.org/` bez `github/` (poza historią w Web-Zlecenia).
4. **Konfiguracje** (po zleceniu 71): walidator w alarmie nie zgłasza błędów w żadnym `.pages.yml`.
5. **`kontrola-cms.yml`:** jest w przekaźniku i przeszedł test alarmu (otwarcie i samo zamknięcie zgłoszenia). Plik `dok/pagescms-wersja.txt` istnieje.
6. **Raport:**
   - jak działa walidacja (punkt 5A);
   - ustalona trasa edycji wpisu (punkt 2);
   - 3 linki dla właściciela do sprawdzenia po zalogowaniu.

## Uwagi dla właściciela (do raportu)
- **„Could not start the app”** u kogoś z redaktorów oznacza zwykle stare pliki Pages CMS w pamięci przeglądarki. Pomaga Ctrl+F5 albo okno prywatne.
- **Zaproszenia redaktorów** powinny były przejść do 3.0 automatycznie, ale czat nie mógł tego sprawdzić. Właściciel sprawdza zakładkę Collaborators w jednym repozytorium: `https://app.pagescms.org/github/IM-UWr/Web-Aktualnosci/main/collaborators`.
