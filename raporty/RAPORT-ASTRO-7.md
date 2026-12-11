# Raport: Web-Core na Astro 7 (gałąź `praca/astro-7`)

Data: 11.12.2026, 20:55–23:10. Prośba właściciela w rozmowie claude.ai: przejście na Astro 7 na osobnej gałęzi, bez ruszania strony, potem sprawdzanie punkt po punkcie, czy jest identycznie. Gałąź wypchnięta na prośbę właściciela („push”). `main`, Podgląd i serwer nietknięte: push na inną gałąź nie uruchamia żadnego wdrożenia (reaguje tylko `plan-zajec.yml`, i to tylko na `skrypty/plan/**`). `gh run list` po pushu: brak przebiegów z tej gałęzi.

Pracowałem w chmurze (Claude, nie Claude Code na komputerze właściciela), na świeżych klonach Web-Core i 17 repozytoriów treści. Treści nakładał `pobierz_tresci.py --lokalnie` jak w CI (w czystym klonie nie ma lokalnej nakładki do nadpisania).

## Krótko
- **Buduje się** na Astro 7.5.1 (Vite 8 z Rolldownem, kompilator `.astro` w Ruście, Zod 4). 925 stron publicznych, 953 Podglądu, bez błędów i bez nowych ostrzeżeń.
- **HTML:** 915 z 925 stron ma identyczne drzewo HTML (po pominięciu rzeczy, które niczego nie zmieniają, lista w punkcie 9). Pozostałe 10: losowe `uid` wysp React (6), „Dyżur: po…” (2, punkt 1), położenie `<script>` na Tutorni (2, punkt 2).
- **CSS:** identyczny znaczeniowo na wszystkich stronach (oba przepuszczone przez ten sam minifikator lightningcss). Na 12 stronach różnica to tylko spacja po przecinku w wartości `transition`.
- **Wygląd:** 2772 zrzuty (każda strona przy 1440×900, 1100×800 i 390×844, obie wersje): 2736 identycznych piksel w piksel. Reszta to punkty 1, 4 i 6 niżej.
- **Zasada treści** (`skrypty/sprawdz-uklad-podstron.mjs`, 1440 i 1100 px): 0 różnic względem Astro 5. Mój pomiar `data-tresc`/`data-pole` i nadmiaru szerokości przy 1440, 1100 i 390 px: też 0.
- **Działanie skryptów:** 21 stron × 2 okna, 279 kliknięć (tryb ciemny, menu, rozwijane listy, zakładki, galeria z wyspą React, wyszukiwarka Pagefind, strona kontaktu ze zlecenia 82): 0 różnic, 0 błędów w konsoli w obu wersjach.
- **Pozostałe pliki** (2337: PDF-y, .ics, sitemap, RSS, robots, .htaccess, pliki z `public/pliki`): identyczne poza datą wygenerowania (DTSTAMP w 1437 plikach .ics, pole `wygenerowano` w `seminaria/powiadomienia.json`).
- **Testy:** `astro check` 0 błędów (5 podpowiedzi, jak na `main`), `test:jawne` 123/123, `test-jawny-markdown-ui.mjs` OK (124 widoki), `test_adresy_plikow.py` OK.
- **Czas budowy** (2 rdzenie, od zera): Astro 5 6 min 02 s, Astro 7 5 min 59 s. Większość to zdjęcia. Same strony: 32,8 s → 23,4 s.

## Commity (Web-Core, gałąź `praca/astro-7`)
| Commit | Co |
|---|---|
| `8f2e1cd` | Astro 7: wersje pakietów, `astro.config.mjs`, Zod, dwie poprawki (niżej) |
| `d1af7d2` | Scalenie `main` (zlecenie 82, `105ee33`), które weszło w trakcie pracy. Zwykły merge zamiast rebase, bez nadpisywania historii gałęzi. Wszystkie porównania niżej są zrobione po tym scaleniu. |

Zmienione pliki (6):
- `package.json`, `package-lock.json`: `astro` ^7.5.1, `@astrojs/react` ^7.1.10, `@astrojs/markdown-remark` ^7.4.0, `@astrojs/rss` ^4.0.20, `engines.node` >=22.23.4 (wymóg Astro 7.5). W locku też nowszy `@astrojs/language-server` (stary nie działał z nowymi pakietami, `astro check` się wysypywał).
- `astro.config.mjs`:
  - `markdown.processor: unified({ remarkPlugins, rehypePlugins })`. Astro 7 domyślnie przetwarza Markdown nowym silnikiem Sätteri, który nie obsługuje wtyczek remark/rehype. Nasze wtyczki (KaTeX, bloki, limity, linki, bezpieczny HTML) zostają w potoku unified, bez przepisywania.
  - `compressHTML: true`. Nowa wartość domyślna `'jsx'` usuwa spację przed elementem w nowej linii: sprawdziłem, wtedy np. „EN” przy fladze traci spację na 908 stronach. `true` daje wynik najbliższy Astro 5.
- `src/content.config.ts`: `z` z `astro/zod` (Zod 4), `z.ZodType` zamiast przestarzałego `z.ZodTypeAny`. Reszta schematu bez zmian. Dane wychodzą te same (dowód: identyczny HTML 915 stron, w tym wszystkich list i wpisów).
- `src/views/Grant.astro`: kierownicy grantu w jednej linii fragmentu (punkt 3).
- `src/styles/grafik.css`: akapit pod planem Tutorni (punkt 2).

`src/lib/markdown.ts` i `skrypty/jawny-markdown-repo.mjs` używają `createMarkdownProcessor` z `@astrojs/markdown-remark`. W wersji 7.4 ta funkcja dalej istnieje i dalej działa na unified, więc nie wymagały zmian.

## Do sprawdzenia punkt po punkcie
| # | Co | Gdzie | Stan |
|---|---|---|---|
| 1 | **Spacja po „Dyżur:”.** Astro 5 ją gubił („Dyżur:po wcześniejszym umówieniu się”), choć w kodzie jest (`OsobaZ.astro`: `{T('Dyżur:', 'Office hours:')} {o.dyzur}`). Astro 7 ją pokazuje. Przy 1440 px u prof. Buraczewskiego linia zawija się teraz na dwie, więc strona jest o 21 px dłuższa. | `/instytut/wladze`, `/en/instytut/wladze` | zmiana na lepsze, do akceptacji |
| 2 | **Zdanie pod planem dyżurów Tutorni** („Przy nazwiskach są przedmioty…”) było duże zamiast małego szarego. Od Astro 6 `<script>` z `Plan.astro` stoi w HTML tuż za siatką (kolejność ze źródła), więc `.tu-grafik + p` przestało pasować. Poprawione selektorem `:is(.tu-grafik, .tu-grafik + script) + p`. | `/studia/tutornia`, `/en/studia/tutornia` | poprawione, zrzuty identyczne |
| 3 | **Przecinek między kierownikami grantu.** Nowy kompilator zostawiał spację z podziału linii przed przecinkiem: „prof. dr hab. Piotr Biler , …”. | `/nauka/granty/2009-ph-d-programme-mathematical-methods-in-natural-sciences` (i EN) | poprawione, HTML identyczny |
| 4 | **Zdjęcia o 1 px.** Nowy sharp zaokrągla wysokość miniatur inaczej: 183 z 3284 plików ma 1 px więcej albo mniej (szerokość ta sama). Widać to tylko jako przesunięcie treści pod zdjęciem o 1 px. Pliki zdjęć są kodowane od nowa (inne bajty, ten sam wygląd i te same adresy w HTML). | np. `/aktualnosci/2024-05-29-blazej-wrobel-profesorem` przy 390 i 1100 px | bez zmian, do akceptacji |
| 5 | **Spacje między znacznikami**, których Astro 5 nie wstawiał: między zdjęciem zastępczym a właściwym w nagłówku podstrony (`span.z-foto-obr`, ok. 900 stron), przed podpisem patrona (`span.z-podpis-maly`), w pasku „Zgłoś błąd” (`p.z-nast-meta`) i w kilku pojedynczych miejscach. Na zrzutach przy trzech szerokościach niewidoczne. | cała strona | bez zmian (można wyczyścić w `ZdjecieZ.astro` i `Szkic.astro`, gdyby kiedyś przeszkadzały) |
| 6 | **Losowe elementy** różnią się przy każdym wejściu, więc też na zrzutach: „Inne sylwetki” (4 losowe), „Warto wiedzieć” na stronie głównej. Portrety w kartach sylwetek bywały na zrzucie całej strony niezaładowane w jednej z wersji. Zrzut samego portretu w obu wersjach jest identyczny. | `/instytut/warto-wiedziec/*`, `/` | nie jest zmianą |
| 7 | **Podgląd:** `data-skrot` (skrót strony do dymka „Nowa wersja gotowa”) zmieni się na wszystkich stronach przy pierwszej budowie na Astro 7. Kto będzie miał otwarty Podgląd, zobaczy dymek raz. Poza tym Podgląd (953 strony, porównany przed scaleniem zlecenia 82) ma te same różnice co strona publiczna. | Web-Podglad | do wiadomości |
| 8 | **Pierwsza budowa w CI:** klucz pamięci zdjęć zawiera wersję Astro, więc zdjęcia liczą się od zera. U mnie cała budowa od zera trwała 6 min na obu wersjach, limit `budowa-strony` to 40 min. | Actions | do wiadomości |
| 9 | **Niewidoczne zmiany w HTML**, pominięte w porównaniu: nazwy zakresów `data-astro-cid-*`, nazwy paczek CSS (`index.css` → `Baza.css`, `Strona.css`…), CSS minifikowany przez lightningcss (kolejność deklaracji, `#fff6` zamiast `rgb(255 255 255 / .4)`), JS przez Rolldown, brak `fetchpriority="auto"` (to wartość domyślna), losowe `uid` wysp React, `<script>` w kolejności ze źródła. Astro 7 nie kopiuje też do `_astro` 97 nieużywanych oryginałów zdjęć (żadna strona do nich nie linkuje). | cała strona | do wiadomości |

## Jak obejrzeć u siebie
1. `node -v` — potrzebny Node 22.23.4 lub nowszy (Astro 7.5 odmówi startu na starszym). CI (`setup-node` 22) bierze najnowsze 22.x, więc tam nic nie trzeba zmieniać.
2. W Web-Core: `git fetch origin praca/astro-7`, `git switch praca/astro-7`, `npm ci`, `npm run dev`. Nakładka treści zostaje, bo jest w `.gitignore`.
3. Powrót: `git switch main`, `npm ci`.

## Jak sprawdzałem
- Obie wersje z tych samych treści (17 repozytoriów, `main` z 11.12 ok. 22:10) i z tymi samymi zmiennymi co cel „serwer” (`TYLKO_OPUBLIKOWANE=1`, `SITE_URL=https://dev.math.uni.wroc.pl`, `BASE_PATH=/`). Podgląd osobno (`PODGLAD=1`, baza `/Web-Podglad/`).
- Najpierw wszystkie 156 plików `.astro` przez sam kompilator Astro 7 (`@astrojs/compiler-rs`): 0 błędów (nowy kompilator odrzuca niezamknięte tagi). Po scaleniu zlecenia 82: 157 plików, 0 błędów.
- HTML: drzewo DOM (parse5) bez białych znaków między znacznikami i bez kodu JS/CSS. Osobno lista miejsc, gdzie białe znaki są tylko w jednej wersji, z podziałem na elementy blokowe i liniowe (w liniowych spacja bywa widoczna, punkt 5).
- CSS: arkusze z każdej strony w kolejności dokumentu, obie wersje przez lightningcss.
- Zrzuty: Chrome 158, wyłączony ruch (`prefers-reduced-motion`), ziarno dla `Math.random`, wszystkie zdjęcia wczytane od razu i zaczernione (nowe kodowanie zdjęć dawałoby szum, a czarny prostokąt zostawia położenie i wymiary). Każda różnica obejrzana.
- `compressHTML: 'jsx'` (domyślne w Astro 7) też zbudowane i porównane: tylko 17 stron z identycznym DOM-em, więc odrzucone.
- Narzędzia porównania są poza repozytoriami (chmura), zrzutów nie przechowuję (zasady).

## Czego nie robiłem
- Nie przenosiłem wtyczek Markdowna na Sätteri. Działają w unified, a przepisywanie nie dałoby nic widocznego.
- Nie scalałem gałęzi z `main`. To decyzja po sprawdzeniu punktów 1–9. Po scaleniu Podgląd i serwer zbudują się już na Astro 7.

## Pytania do właściciela
1. Punkty 1 i 4 akceptujesz tak, jak są?
2. Wyczyścić spacje z punktu 5, żeby HTML był jeszcze bliższy Astro 5? Na wygląd nie wpływają.
3. Scalić `praca/astro-7` z `main` po Twoim sprawdzeniu, a potem usunąć gałąź (CMS pokazuje redaktorom wszystkie gałęzie)?
