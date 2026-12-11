# Zlecenie 79: klikalne kafelki specjalności, bez „Następnej strony w dziale”, bez powrotów na dole stron (11.12.2026) — WYKONANE

*Wykonał Claude Code 11.12.2026, razem ze zleceniami 78 i 80 (decyzja właściciela: dokumentacja, zrzuty i push raz, po całości). Wcześniejsza wersja tego zlecenia (same kafelki, gałąź `praca/79-kafelki-specjalnosci`) została zastąpiona tą. Raport: wpis „78-infrastruktura-poprawki-makieta, 79-kafelki-nawigacja, 80-nawigacja-bez-nastepnej-i-powrotow” w `dziennik.md`.*

Masz zgodę właściciela na push na `main` w Web-Core i w repozytoriach treści, które zmienisz (to jest słowo „push”). Pushuj dopiero, gdy wszystkie testy przejdą.

## Decyzje właściciela (11.12.2026)
1. Kafelki specjalności (`:::specjalnosci`, np. `/studia/matematyka`) mają być klikalne w całości, z delikatnym podświetleniem, jak wiersze tabeli kont z zlecenia 78.
2. **Bez „Następnej strony w dziale”** na całej stronie. „Zgłoś błąd na tej stronie” zostaje.
3. **Bez powrotów na poziom wyżej na dole stron.** Powrót jest już w banerze („← Dział”). Dotyczy linków dodanych w treści (np. `[← Infrastruktura informatyczna](…)`) i w kodzie (np. „Wszystkie sylwetki →” pod sylwetką).

## Krok 0
1. Folder `C:\Users\Szymek\Documents\GitHub\IM Strona\`: `Web-Core` (z `.przekazanie`), `main`, `git pull --ff-only`. Jeśli zlecenie 78 nie jest jeszcze wypchnięte, najpierw je dokończ.
2. Repozytoria treści sklonuj (pełnym klonem, do „IM Strona”) dopiero wtedy, gdy punkt C znajdzie w nich coś do zmiany. W każdym: `main`, `git pull --ff-only`, baza = HEAD.
3. Web-Core: lokalna gałąź `praca/79-kafelki-nawigacja`. Budowa testowa jak zwykle (`pobierz_tresci.py`, `--zrodlo` dla zmienionych repozytoriów treści).

## A. Kafelki specjalności (Web-Core)
- Dotyczy kafelków `.kier-spec` (`rehype-bloki.mjs`, `kind === 'specjalnosci'`). Użyj istniejącego wzoru `.spec-link` / `.os-link` (`global.css`), nie pisz nowego.
- **Kafelek, którego tytuł jest linkiem:**
  - link tytułu rozciągnięty na cały kafelek (`::after`, `inset: 0`), rączka na całym polu;
  - pozostałe linki w kafelku (np. „Zakład: …”) leżą nad nim i działają osobno, jak e-mail w `.os-link`;
  - po najechaniu: delikatne tło w odcieniu działu (`--tint` Studiów, jak w `.spec-link`), tytuł w kolorze akcentu działu, strzałka przy tytule lekko w prawo (jak `.spec-link .link-arrow`); `prefers-reduced-motion` bez ruchu;
  - **gdy kursor stoi na linku zakładu**, podświetlenie kafelka i kolor tytułu gasną (`:has(...)`), a podświetla się tylko link zakładu. Zawsze ma być widać, dokąd prowadzi kliknięcie;
  - fokus z klawiatury widoczny na całym kafelku.
- **Kafelek bez linku w tytule** (np. „Matematyka w ekonomii”, wygaszana): bez podświetlenia i bez rączki, jak dziś.
- Telefon i tryb ciemny: to samo zachowanie, bez zmiany układu. Treść kafelków w Web-Studia bez zmian.

## B. Bez „Następnej strony w dziale” (Web-Core)
- `src/components/zal/NastepnaStrona.astro`: usuń link „Następna strona w dziale →” / „Next page in this section →”. Pasek z „Zgłoś błąd na tej stronie” (i datą aktualizacji, gdy będzie) zostaje na tych samych stronach co dziś, bez pustego miejsca po lewej.
- Usuń zbędny kod (`nast`, `BEZ_NASTEPNEJ`, style `.z-nast-link`) i popraw komentarze w `NastepnaStrona.astro`, `Podstrona.astro`, `Baza.astro`, `middleware.ts` oraz dokumentację, która wspomina „Następną stronę w dziale”.
- **Nie ruszaj** „Nowszy / Starszy wpis” w Aktualnościach ani „starszy / nowszy wykaz” w Publikacjach: to nawigacja po kolejnych wpisach, nie po dziale. Wymień je w raporcie, gdyby właściciel chciał je też usunąć.

## C. Bez powrotów na dole stron
- **Web-Core:**
  - `src/views/SylwetkaWW.astro`: usuń „Wszystkie sylwetki →” / „All profiles →” pod „Inne sylwetki”. Sekcja „Inne sylwetki” zostaje;
  - przeszukaj pozostałe widoki (`src/views`, `src/components`) w poszukiwaniu linków na dole strony prowadzących do strony nadrzędnej („← …”, „Wszystkie …”, „Powrót …”), która jest już w banerze jako „← Dział”. Usuń je. Linki w banerze zostają.
- **Treści:** przeszukaj wszystkie repozytoria z `tresci.json` (wystarczy `git grep` na płytkich klonach w katalogu tymczasowym) w poszukiwaniu linków powrotu na końcu treści, PL i `tresc_en`, np. linia `[← Infrastruktura informatyczna](/instytut/infrastruktura-informatyczna)`.
  - Na dziś na pewno: Web-Instytut, 6 podstron Infrastruktury (`im-home`, `pracownie`, `eduroam`, `dla-pracownikow`, `licencje`, `regulamin`), PL i EN.
  - Usuń tylko linki powrotu do strony nadrzędnej na końcu treści. Linki w środku tekstu zostają.
  - Repozytoria z trafieniami sklonuj pełnym klonem do „IM Strona” i zmień tam.
- Jeśli `dok/jawny-markdown.md`, ściągawka edytora albo opisy pól w `.pages.yml` zalecają link powrotu na końcu strony, zmień to na: „Powrót do strony nadrzędnej jest w banerze, nie dopisuj go na końcu treści.”

## Sprawdzenie przed pushem
- `npx astro check` (0 błędów), `npm run test:jawne` (dopisz przypadek kafelka z linkiem w tytule i bez), testy Pythona, `skrypty/sprawdz_pola_cms.py` w zmienionych repozytoriach, `npm run build`.
- W całym `dist`: zero wystąpień „Następna strona w dziale” i „Next page in this section”. „Zgłoś błąd na tej stronie” jest dalej na podstronach z menu działu.
- Wypisz w raporcie wszystkie usunięte linki powrotu (plik i linia albo widok).
- **Kafelki:** na stronie kierunku Matematyka (PL i EN) kliknięcie w dowolne miejsce kafelka otwiera specjalność, kliknięcie w „Zakład: …” otwiera zakład, a podświetlenie przechodzi z kafelka na link zakładu. Kafelek wygaszany nie reaguje. Klawiatura: Tab i Enter działają.
- Zrzuty (katalog tymczasowy, bez commitowania), komputer 1440 px i telefon 390 px, tryb jasny i ciemny: kafelki (zwykły, najechany, z kursorem na zakładzie), dół podstrony działu (bez „Następnej strony”), dół podstrony Infrastruktury i sylwetki.
- Porównaj HTML pozostałych stron przed i po. Zmiany tylko z powodu A, B i C.

## Push (zgodnie ze sztuką)
- Kolejność: Web-Core (gałąź robocza scalona lokalnie do `main`), potem repozytoria treści. Jedno repozytorium to osobny commit.
- Przed każdym pushem: `git fetch`, sprawdź zapisy redaktorów od bazy, potem `git pull --rebase`. Nigdy force-push. Gałęzi roboczych nie wypychaj.
- Commity z dopiskiem `Co-Authored-By`.

## Dziennik
- Wpis w `.przekazanie\dziennik.md`. Zlecenie zapisz jako `.przekazanie\zlecenia\79-kafelki-nawigacja.md` z „WYKONANE” w tytule. Commit i push `.przekazanie`.
- Na koniec podaj mi: commity (repozytorium + SHA), wyniki testów, listę usuniętych powrotów, odstępstwa i pytania.
