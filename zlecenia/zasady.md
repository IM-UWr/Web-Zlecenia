# Zasady wspólne dla zleceń 01–07 (strona IM UWr, wersja na telefon)

> **Uwaga (5.11.2026, 10:20): od zlecenia 10 pierwszeństwo ma nagłówek zlecenia.** Ten plik powstał dla zleceń 01–07 (telefon).
> Przy zleceniach 10 i dalszych **nie obowiązują** z niego: gałąź `agent-nauka-podglad` i stan wyjściowy, „nie commituj” (zlecenie samo mówi, czy commitować; od 11.12.2026 pushujesz sam, bez słowa „push”, zob. „Jedna gałąź `main`”), „zmiany tylko na telefonie / na komputerze nic się nie zmienia”, „ciemny motyw tylko na telefonie”, zasady akcentu bursztynowego i granic rysunków telefonu.
> **Nadal obowiązują:** nie uruchamiaj `skrypty/pobierz_tresci.py`; każdy nowy tekst ma wersję PL i EN; nowe pola CMS dopisuj do `.przekazanie\pola-do-cms.md`; w `.przekazanie\` zmieniaj tylko `dziennik.md`, `pola-do-cms.md` i zapisy z sekcji „Historia zleceń w repozytorium Web-Zlecenia” (wykonane zlecenia, raporty); dziennik po każdym zleceniu (format niżej); prototypy przenoś porządnie, bez paneli prototypu.

Przeczytaj ten plik przed każdym zleceniem z folderu `.przekazanie\zlecenia\`. Zlecenia przygotowała rozmowa w claude.ai; tam użytkownik omawia koncepcje i akceptuje prototypy. Kod zmieniasz Ty (Claude Code) na komputerze użytkownika.

## Projekt
- Folder roboczy (poprawione 11.12.2026): `Documents\GitHub\IM Strona\` w profilu bieżącego użytkownika Windows, dziś `C:\Users\Szymon\Documents\Github\IM Strona\`. W zleceniach bywa stara ścieżka `C:\Users\Szymek\…`, której na tym komputerze nie ma. W folderze jest `Web-Core` (z `.przekazanie\` w środku), a obok potrzebne repozytoria treści (`Web-Ustawienia`, `Web-Instytut`…; brakujące klonuj pełnym klonem). Ścieżka musi być krótka: w głębszym katalogu `pobierz_tresci.py` na Windows przekracza limit 260 znaków.
- Gałąź: `main`, praca na lokalnej gałęzi `praca/NN-nazwa` (sekcja „Jedna gałąź `main`” niżej). Strona jest w Astro 5 z React i jest generowana statycznie.
- Użytkownik ma zwykle uruchomione `npm run dev`.
- Do zlecenia 09 pracowano na gałęzi `agent-nauka-podglad` (8 lokalnych commitów 94bea530 … 235ac2c1). Dziś to tylko historia, w znaczniku `archiwum/agent-nauka-podglad`.
- `src/data` i `src/content` to lokalna nakładka treści (pliki w `.gitignore`, pochodzą z repozytoriów treści IM-UWr/Web-*).

## Czego nie robić
- **Nie commituj i nie pushuj.** Zmiany zostają w drzewie roboczym. O commitach decyduje użytkownik.
- Nie uruchamiaj `skrypty/pobierz_tresci.py`, bo nadpisze lokalne teksty w nakładce.
- Nie dodawaj zależności npm bez potrzeby. Jeśli jakaś jest niezbędna, opisz ją w dzienniku.
- W folderze `.przekazanie\` zmieniaj tylko `dziennik.md`, `pola-do-cms.md` oraz wykonane zlecenia i raporty (sekcja „Historia zleceń w repozytorium Web-Zlecenia”).

## Telefon i komputer
- Zmiany dotyczą **telefonu (≤ 760 px)**. Do rozdzielania służą klasy `.tylko-telefon` i `.tylko-komputer` oraz media query `max-width: 760px` (style telefonu są w `src/styles/telefon.css`, `portal.css` i `uklad-portal.css`).
- **Na komputerze (≥ 761 px) nic się nie zmienia**, chyba że zlecenie mówi inaczej. To jest kryterium odbioru każdego zlecenia: porównaj HTML i style stron przed zmianą i po niej, albo zrzuty przy 1280 px, jeśli masz jak je zrobić.
- **Jeden bursztynowy akcent na ekran.**
  - Na telefonie akcentem jest krótkie hasło pod tytułem banera (`.ph-haslo`, kolor `var(--accent)`). Rysunek w banerze jest na telefonie szaro-biały i słabo widoczny.
  - Na komputerze akcentem jest rysunek w banerze.
- Strona ma tryb jasny i ciemny. Ciemny („stalowy granat”, tokeny `--znacznik*`) działa tylko na telefonie. Baner jest zawsze granatowy.

## Teksty i dane
- Strona ma wersję PL i EN. Każdy nowy tekst musi mieć wersję angielską: pola `*_en` albo `T('…', '…')` / `i18n.ts`. Tłumaczenie może być robocze; użytkownik poprawi je później.
- Liczby w banerach liczą się **automatycznie przy budowie** z danych strony. Rzeczownik ma poprawną odmianę po liczebniku (`odmiana()` w `src/lib/i18n.ts`), a jednoliterowe wyrazy są sklejone twardą spacją (`bezSierotek()`). Pozycje z zerem się pomija, jak w `src/components/LiczbyBanera.astro`. Liczby nie są klikalne.
- **Hasła są robocze** i muszą być w danych, nie w kodzie, żeby redaktorzy mogli je zmienić w Pages CMS:
  - pole `haslo` / `haslo_en` w pliku danych strony, w nakładce `src/data` albo we front matter w `src/content`;
  - każde nowe pole dopisz do `.przekazanie\pola-do-cms.md` (plik, repozytorium treści, pole, przykład). Przy „push” rozmowa dopisze je do `.pages.yml`.
- Obsługa braku pola: gdy `haslo` jest puste, obowiązuje reguła podana w zleceniu (np. nazwa zakładu). Bez reguły zostaje dzisiejszy wygląd.
- **Bez średników w tekstach strony** (PL i EN; decyzja właściciela 11.12.2026, zlecenie 78). Zamiast średnika przecinek, kropka albo dwukropek. Nie dotyczy komentarzy HTML i kodu.
- **Pierwszy akapit strony bez wyróżnienia** (11.12.2026, zlecenie 78). Opis na górze strony to zwykły akapit w wyglądzie z Web-Core, bez własnych stylów.
- **Bez podwójnych kresek** (11.12.2026, zlecenie 78). Blok z własną dolną linią na końcu sekcji, tuż nad kreską oddzielającą sekcje, nie ma tej linii. Robi to styl `src/styles/zal-tresc.css`, a nowy blok albo lista z kreską pod każdą pozycją musi tę regułę spełniać.
- **Bez powrotów na dole stron i bez „Następnej strony w dziale”** (11.12.2026, zlecenia 79 i 80). Powrót do strony nadrzędnej jest w banerze („← Dział”), więc nie dopisuj go na końcu treści ani w widoku.

## Prototypy
- Źródła prototypów są w `.przekazanie\prototypy\` jako samodzielne pliki HTML. Otwórz je w przeglądarce, żeby zobaczyć zachowanie, i czytaj ich kod: logika rysunków jest w `<script>`, a obrazy i krój są wpisane jako data URI.
- Prototypy są wzorem wyglądu i ruchu. Kod przenieś porządnie: bez przełączników i panelu prototypu, w strukturze projektu.

## Dziennik (obowiązkowy)
Po każdym zleceniu dopisz na końcu `.przekazanie\dziennik.md` (utwórz plik, jeśli go nie ma) sekcję:

```
## NN-nazwa — RRRR-MM-DD GG:MM
Status: zrobione | częściowo | wstrzymane (dlaczego)
Zmienione pliki: (lista ścieżek; nowe pliki oznacz „nowy”)
Kryteria odbioru: (każde kryterium ze zlecenia: spełnione / niespełnione + jak sprawdzone)
Odstępstwa od zlecenia i powody:
Pytania do użytkownika:
```

Pisz po polsku, zwięźle. Wynik sprawdzi potem rozmowa w claude.ai: przeczyta dziennik i zmiany w repozytorium, zbuduje stronę w chmurze i zrobi zrzuty.

## Kolejność
**01 i 02 w dowolnej kolejności, ale nie jednocześnie** (oba zmieniają `NaglowekStrony.astro`). **03, 04 i 05 dopiero po obu**, w dowolnej kolejności, bo potrzebują nowych banerów podstron (01) i silnika animacji (02). Strony głównej nie zmieniaj w zleceniach 01–05. **Zlecenie 06 (strona główna B2)** to wyjątek (decyzja użytkownika 31.10, 23:36): rób je po 01, nie równolegle z innym zleceniem. **Zlecenie 07 (granice rysunków)** rób po 01, a przed 03–05.

## Granice rysunków w banerach (od zlecenia 07, decyzja 31.10, 23:52)
Każdy rysunek w banerze telefonu mieści się w polu `y0`–`y1` z silnika: od dołu paska menu + 6 px do **połowy wysokości hasła**. Nie wchodzi między linie tekstu (link, nadtytuł, tytuł i hasło tworzą jedną bryłę) ani pod hasło. Prototypy 03–05 rysowano w starym polu, do kreski nad liczbami. Przy przenoszeniu motyw najpierw przesuń w górę, a jeśli to nie wystarczy, lekko go zmniejsz (kształty proporcjonalnie, wykresy wolno spłaszczyć w pionie). Nie polegaj na ucinaniu przez maskę.

## Teksty stron (od zlecenia 30, decyzja właściciela 7.11)
Nowy tekst strony — także strony działu i tekst nad listą (Seminaria, Konferencje, Aktualności…) — trafia do kolekcji **„Strony”** repozytorium działu, z którego pochodzi treść tej strony, pod adresem strony (reguła „adres = ścieżka pliku”; strona działu: wpis „Strona działu …” w tym repozytorium). **Web-Ustawienia** służy tylko właścicielowi: strona główna, menu, „Na skróty”, stopka, strony prawne i lista kierunków. Nie dopisuj tam pól z tekstami stron.

## Jedna gałąź `main` (od 7.11.2026, decyzja właściciela)
Od 7.11 repozytoria treści i Web-Core mają jedną gałąź `main`, a Web-Podglad buduje się z `main`. **Każdy push na `main` od razu zmienia Podgląd**, a redaktorzy pracują w CMS na `main`. Dlatego: pracuj na lokalnej gałęzi roboczej (np. `praca/NN-nazwa`), commituj lokalnie, a na `main` wypychaj sam, bez czekania na słowo „push” (decyzja właściciela 11.12.2026), gdy przejdą wszystkie testy, chyba że zlecenie mówi inaczej. Przed pushem zawsze `git pull --rebase` (redaktorzy mogli w tym czasie zapisać zmiany). Gałęzi roboczych nie wypychaj na GitHuba, bo CMS pokazuje redaktorom wszystkie gałęzie, chyba że właściciel o to poprosi. Budowa Core (workflow „Budowanie i publikacja strony”) jest wyłączona; nie włączaj jej bez polecenia.

## Historia zleceń w repozytorium Web-Zlecenia (od 23.11.2026, decyzja właściciela)
Folder `.przekazanie/` jest klonem publicznego repozytorium https://github.com/IM-UWr/Web-Zlecenia. Jego treść nie trafia na stronę.
- **Repozytorium jest publiczne:** nie zapisuj w nim haseł, tokenów ani prywatnych danych.
- **Na początku pracy:** `git -C .przekazanie pull --ff-only`. Nowe zlecenia mogą przyjść prosto na GitHub.
- **Po każdym zapisie** zrób od razu commit i push w `.przekazanie`. Zapisem jest:
  - zlecenie, także wykonane, zapisane jako changelog z „WYKONANE” w tytule;
  - wpis w `dziennik.md`;
  - raport.
- **Raporty** (`RAPORT-*.md`, `PYTANIA.md`) zapisuj w `.przekazanie/raporty/`, nie w katalogu głównym Web-Core.
- **Zrzuty z testów** nie są przechowywane. Rób je w katalogu tymczasowym, a w raporcie opisz, co pokazały.
- Do Web-Core nie trafia nic z tej historii: `.gitignore` pomija `.przekazanie/` i `RAPORT-*.md`, więc nie dodawaj ich przez `git add -f`.

Do 22.11 raporty i zrzuty były tylko lokalnie (zlecenie 38). Dawne raporty i zrzuty (do 18.11.2026) oraz pierwsza wersja strony są w znaczniku `archiwum/pierwsza-wersja`, a stare gałęzie wszystkich repozytoriów w znacznikach `archiwum/<nazwa>`. W repozytoriach zostaje tylko `main` (w Web-Podglad także `zbudowana`).
