# Zlecenie 71 (5.12.2026): Pages CMS 3.0 — pełny przegląd i naprawa konfiguracji formularzy (tylko CMS) — WYKONANE

**Skąd to zlecenie.** Ok. 1.12.2026 darmowa wersja online Pages CMS (`app.pagescms.org`) przeszła na wersję 3.0, przepisaną od nowa. Wieczorem 5.12 redaktorzy zgłosili, że nie mogą edytować. W Nauce CMS pokazuje „Configuration: Invalid”, pusty panel i podkreśla na czerwono całe sekcje. Treści i strona są nietknięte; zepsuło się tylko odczytywanie naszych plików `.pages.yml` przez nową wersję.

**Polecenie właściciela (5.12, 20:55):** „to musi być porządnie (…) niech dokładnie przeskanuje repozytoria, znajdzie problemy, naprawi i upewni się, że wszystko jest tak jak wcześniej dla edytorów i treści dalej takie same”.

**Zakres: tylko CMS.** Zmieniasz wyłącznie pliki `.pages.yml` w repozytoriach treści. Treści, kod Web-Core i strona zostają bez zmian. Nowe adresy CMS w mapie i na Podglądzie oraz alarm to osobne zlecenie 72.

## Co już wiadomo (czat, 5.12)
- **Ścisła walidacja.** Pages CMS 3.0 sprawdza `.pages.yml` schematem zod z `.strict()` (plik `src/shared/configuration-schema.ts` w `hunvreus/pagescms`, wersja `3.0.1`, commit `ece5549` z 2.12). Nieznany klucz albo zły typ wartości unieważnia cały plik. Wersja 2 takie rzeczy pomijała.
- **Ręczny przegląd czatu** według tego schematu znalazł 10 miejsc w 3 repozytoriach. Pozostałe 14 repozytoriów z `tresci.json` i 5 dawnych `Web-Spec-*` przeszło ten przegląd. To przegląd ręczny; oficjalnego walidatora czat nie mógł uruchomić, więc nie traktuj go jako pewnika.
  - **`view.sort` jako tekst** zamiast listy oraz **`view.order`** (w 3.0 niedozwolone; kolejność domyślna jest w `view.default`). Miejsca:
    - Web-Instytut: `zaklady` (sort `kolejnosc`), `ww_sylwetki` (`tytul`), `ww_nagrody` (`kolejnosc`), `ww_historie` (`karta.rok`);
    - Web-Nauka: `granty` (`rok_od` malejąco), `publikacje-wykazy` (`rok` malejąco);
    - Web-Pracownicy: `pracownicy` (`imie_nazwisko`).
  - **Rozbita etykieta w Web-Nauka.** W linii 469–470 (pole `uwagi` w `publikacje-wykazy` → `grupy` → `prace`) etykieta rozpadła się na dwie linie przy migracji 29.10:
    ```
            label: Uwagi (np. język
            „w druku”): null
    ```
    Druga linia to nieznany klucz.
  - **Wzór poprawnego sortowania** już jest w konferencjach Web-Nauka:
    ```
        sort: [poczatek]
        default:
          sort: poczatek
          order: desc
    ```
- **Zostawione do Twojej weryfikacji.** Opcje pól (`options`) są w schemacie 3.0 luźne (`.loose()`). Opcja, której 3.0 już nie zna, nie da błędu, ale może po cichu przestać działać, np. pusta lista wyboru albo brak godziny w dacie. To trzeba sprawdzić w kodzie pól 3.0, a nie walidatorem (punkt C).
- **Czat ma gotowe poprawki 10 miejsc** jako niewypchnięte commity w swoich klonach. Nie opieraj się na nich. Zrób wszystko sam od świeżego `main`; lista czatu służy tylko do porównania.

## Zasady pracy
- Jak w `.przekazanie/zlecenia/zasady.md`. Na `main` repozytoriów treści wypychasz dopiero po „push” właściciela. Redaktorzy stoją, więc gdy kryteria A–F są spełnione, od razu zapytaj o push.
- **Ochrona zmian redaktorów:**
  - zawsze od świeżego `main`, zwykły commit, nigdy force-push;
  - jeden commit na repozytorium, zmieniający tylko `.pages.yml`;
  - przy odrzuconym pushu `pull --rebase` i ponowienie. Właściciel mógł coś poprawić ręcznie w CMS.
- **Komentarze `#` w `.pages.yml`** zostają, a ich treść poprawiaj tylko tam, gdzie opisuje zmieniane ustawienie. Zachowaj formatowanie pliku (wcięcia, kolejność kluczy). Zmieniaj tylko to, co konieczne.
- **Zlecenia 72 i 70 czekają.** Najpierw to zlecenie.
- Raport: `.przekazanie/raporty/RAPORT-ZLECENIE-71.md`, wpis w dzienniku.

## A. Inwentarz
- Repozytoria: wszystkie z `tresci.json` (17) oraz każde inne w organizacji IM-UWr z `.pages.yml`. Dziś to 5 dawnych `Web-Spec-*`, które nie zasilają strony, ale CMS je widzi.
- Dla każdego: świeży klon `main`, SHA przed zmianą, lista formularzy (`content`, także w grupach `type: group`), `media`, `settings`.

## B. Oficjalna walidacja
- Uruchom walidator Pages CMS 3.0 (`validateConfigurationSource` z `src/shared/configuration-source.ts`) na każdym `.pages.yml`, w dwóch wersjach:
  - znacznik `3.0.1`;
  - aktualna gałąź `main` projektu `hunvreus/pagescms`, bo wersja online bywa przed wydaniem.
- **Jak uruchomić:** klon źródła, `pnpm install --frozen-lockfile --ignore-scripts`, a potem najprościej przez ich konfigurację vitest/vite. `configuration-schema.ts` importuje moduł wirtualny `#pagescms/deployment/client`, więc zwykły import w node może nie zadziałać. Opisz w raporcie, jak to zrobiłeś, bo zlecenie 72 użyje tego w alarmie.
- **W raporcie:** pełna lista błędów i ostrzeżeń przed poprawkami (repozytorium, linia, komunikat).

## C. Czy każde ustawienie działa w 3.0 tak jak w 2.x
Walidator mówi tylko, czy plik się wczyta. Właściciel chce, żeby dla redaktora wszystko działało jak wcześniej. Sprawdź w kodzie i dokumentacji 3.0 (`src/fields/…`, komponenty pól, `docs/` w repozytorium Pages CMS) każde ustawienie, którego używamy, i zrób tabelę: **ustawienie → jak działało w 2.x → jak działa w 3.0 → co robimy**.

Stan na 5.12 (czat policzył wystąpienia we wszystkich 17 plikach):
- **Typy pól:**
  - `string` 467, `boolean` 106, `object` 53, `code` 85, `text` 54, `select` 42, `date` 34, `file` 17, `reference` 16, `number` 10, `image` 7;
  - pytanie przy `code`: czy w 3.0 to dalej zwykłe pole tekstowe z kolorowaniem Markdownu, czy edytor „rich text” zmieniający tekst przy zapisie.
- **Opcje pól:**
  - `date`: `format` (30), `time` (10);
  - `select`: `values` (42), `multiple` (2);
  - `code`: `format: markdown` (85);
  - `image` i `file`: `media`, `path`;
  - `reference`: `collection`, `value`, `label`, `search`, `multiple`. To wybór osób z katalogu `_cms/pracownicy`, zlecenie 42; sprawdź szczególnie.
- **Inne klucze pól:** `list` (jako `true` i jako obiekt z `min`/`max`/`collapsible`), `default`, `required`, `hidden` (90; ukryte pola z treścią, których Pages CMS nie może kasować przy zapisie), `readonly` (48), `pattern`, `description` (czy opis dalej jest widoczny pod polem).
- **Formularze:** `filename` (`{primary}.md`, `{primary}.yml`, `{fields.rok}.json`), `subfolders`, `operations`, `format` (`yaml-frontmatter`, `json`), `view.fields` ze ścieżkami zagnieżdżonymi (np. `karta.rok`), `view.primary`, grupy `type: group`.
- **`media`:** `name`, `label`, `input`, `output`, `rename: safe`. Do tego linki do plików z Media w treści, zasada z 22.11 („sama nazwa z Media”).
- **`settings.commit.identity: user`:** zapis redaktora ma dalej być commitem podpisanym jego adresem e-mail.

Każde ustawienie, które 3.0 pomija albo rozumie inaczej, przestaw na odpowiednik 3.0 o tym samym działaniu. Jeśli odpowiednika nie ma, wpisz to do pytań z propozycją i nie zgaduj.

## D. Zapis wpisu nie może zmieniać treści
- Weź kod Pages CMS 3.0, który wczytuje i zapisuje wpis (np. `src/shared/content-serialization.ts` i to, czego używa edytor przy zapisie). Dla każdego formularza przepuść przez cykl „odczyt → zapis bez zmian” wszystkie pliki treści albo co najmniej 10 na formularz, w tym najbardziej rozbudowane. Robisz to na nowym `.pages.yml`.
- **Porównanie z oryginałem.** Interesuje nas, czy zapis:
  - usuwa pola spoza formularza;
  - zmienia daty, listy albo cudzysłowy;
  - zmienia końce linii;
  - przestawia kolejność kluczy;
  - zmienia tekst Markdownu w polach `code`;
  - zmienia JSON (wcięcia, kolejność).
- **Sprawdź `settings.content.merge`** (nowe w 3.0) i podobne ustawienia. Jeśli któreś zachowuje pola i formatowanie lepiej niż domyślne, a nie zmienia niczego innego, zaproponuj je w pytaniach z wynikiem próby przed i po. Włącz je tylko wtedy, gdy różnice bez niego zmieniają dane, a nie tylko formatowanie.
- **W raporcie:** tabela formularz → plików sprawdzonych → różnic (z przykładami).

## E. Poprawki
- Popraw wszystko, co wyszło z B, C i D, minimalnymi zmianami. Działanie ma zostać takie samo: ta sama kolejność list, te same pola, etykiety, opisy, domyślne wartości i ukrycia.
- **Sortowanie:** `sort: X` z `order: O` → `sort: [X]` i `default: { sort: X, order: O }`. Bez `order` zostaje `asc`, tak jak było. Sprawdź jeszcze w kodzie 2.x (`hunvreus/pagescms`, znacznik `2.1.8`), jak wersja 2 rozumiała `sort` zapisane jako tekst. Jeśli w 2.x lista nie była przez to sortowana albo sortowała się inaczej, wpisz to do raportu. Przyjmij jednak zapisany w konfiguracji zamiar: kolejność i kierunek.
- **Web-Nauka `uwagi`:** jedna linia `label: 'Uwagi (np. język, „w druku”)'`.

## F. Sprawdzenie, że dla redaktorów i treści nic się nie zmieniło
1. **Walidator (B) po poprawkach:** 0 błędów we wszystkich repozytoriach z inwentarza, w obu wersjach Pages CMS.
2. **Porównanie znaczeniowe starego i nowego `.pages.yml`.** Oba pliki wczytaj jako dane. Formy równoważne sprowadź do jednej, np. stare `sort`/`order` do `default`. Potem porównaj: lista formularzy i ich kolejność, pola i ich kolejność, nazwy, etykiety, opisy, typy, `default`, `required`/`hidden`/`readonly`, `list`, opcje, `filename`, `media`, `settings`. Dozwolone różnice to tylko zamierzone poprawki z E, każda wymieniona w raporcie.
3. **Treści bez zmian:** `git diff --stat` każdego repozytorium pokazuje wyłącznie `.pages.yml`.
4. **Web-Core:**
   - `python skrypty/sprawdz_pola_cms.py` przechodzi bez nowych zastrzeżeń; skrypt czyta `.pages.yml`;
   - `skrypty/pobierz_tresci.py --lokalnie` i budowa Podglądu przechodzą;
   - `dist` przed i po jest identyczny poza znacznikami czasu.
5. **Zapis bez zmian treści (D):** cykl odczyt–zapis po poprawkach nie zmienia danych w żadnym sprawdzonym pliku. Różnice samego formatowania są wymienione w raporcie.
6. **Lista kontrolna dla właściciela po pushu,** jeden wiersz na repozytorium. W każdym wierszu link `https://app.pagescms.org/github/IM-UWr/<Repozytorium>/main` i co kliknąć:
   - „Configuration” bez „Invalid”;
   - jedna lista otwiera się w tej samej kolejności co dawniej (podaj którą i jakiej kolejności oczekiwać);
   - jeden formularz z wyborem osoby i jeden z listą wyboru pokazują wartości;
   - zapisanie wpisu bez zmian nie tworzy commita albo tworzy commit bez zmian w treści.
   - **Dodatkowo** w jednym repozytorium zakładka „Collaborators”: czy zaproszenia redaktorów przeszły do 3.0.

## Kryteria odbioru
1. Inwentarz (A) i lista błędów przed poprawkami (B) są w raporcie.
2. Tabela ustawień (C) obejmuje każde używane ustawienie, każde z oceną „działa tak samo” albo z poprawką lub pytaniem.
3. Wynik cyklu odczyt–zapis (D) dla każdego formularza.
4. Walidator 3.0.1 i `main`: 0 błędów we wszystkich `.pages.yml`.
5. Porównanie znaczeniowe (F2): tylko zamierzone różnice.
6. W repozytoriach treści zmienione wyłącznie `.pages.yml`, jeden commit na repozytorium.
7. `sprawdz_pola_cms.py` i budowa Podglądu przechodzą, a `dist` jest bez zmian.
8. Lista kontrolna dla właściciela (F6) jest gotowa. Po „push” wypchnięte, a w raporcie są SHA commitów.
