# Raport — zlecenie 72: Pages CMS 3.0 — nowe adresy (mapa, Podgląd, README) i alarm „Kontrola CMS”

Data: 5.12.2026. Pracowałem w osobnym worktree Web-Core od świeżego `origin/main` (`165bd5a1`, po zleceniu 70), bo w głównym folderze są niezatwierdzone zmiany innej sesji. Kolejność 71 → 70 → 72 była narzucona w poleceniu z 5.12, więc 72 idzie po 70 (inaczej niż w samym zleceniu). Przy przepisywaniu w 70 `dok/start-strony.md` nie dostał żadnych linków do CMS, więc nie było czego zachowywać.

Push na `main` (Web-Core i 17 repozytoriów treści) zrobiłem na podstawie zgody właściciela z 5.12 („wypychaj sam, gdy dane zlecenie spełnia swoje kryteria odbioru”). Za każdym razem `git pull --rebase`, zwykły commit, bez force-push. W repozytoriach treści zmieniłem tylko `README.md`.

## Krótko
- **Mapa CMS:** łatka nałożona (`git am`), PDF wygenerowany na Windowsie (Edge, Segoe UI): 2 strony, 17 linków CMS, wszystkie w formacie `/github/IM-UWr/<Repozytorium>/main`. Ściągawki nie commitowałem (różniłaby się tylko datą).
- **Linki „Popraw w CMS” na Podglądzie** (`formularzWCms()` w `src/lib/podglad.ts`) i adresy w błędach budowy (`skrypty/bledy_budowy.py`) mają nowy format: wpis kolekcji `…/collection/<nazwa>/entry/<ścieżka pliku>` ze zwykłymi `/`, formularz jednego pliku `…/file/<nazwa>`. `test-stanu-budowy.mjs`: 81 OK, 0 problemów, 0 błędów w konsoli.
- **Bez logowania** wszystkie 20 linków (17 z mapy i 3 rodzaje z Podglądu) kończą się na `/sign-in?redirect=<pełna ścieżka>`. Link w starym formacie daje „Page not found”.
- **Zero starych linków** w Web-Core, Web-Podglad i 17 repozytoriach treści. README Web-Core i README wszystkich 17 repozytoriów treści opisują logowanie jak mapa: redaktor przez „Continue with email”, administrator przez GitHub.
- **Konfiguracje:** walidator Pages CMS 3.0.1 i `main` — 17 plików `.pages.yml`, 0 błędów, 0 ostrzeżeń.
- **Alarm „Kontrola CMS”** działa: przebieg z zepsutym wejściem otworzył [zgłoszenie #8](https://github.com/IM-UWr/Web-Core/issues/8) z oboma problemami, a zwykły przebieg zamknął je sam z komentarzem. Workflow jest w przekaźniku (stan `active`, `enable` → 204).

## Wypchnięte commity
| Repozytorium | Commit | Co |
|---|---|---|
| Web-Core | `7608c9a6` | Mapa CMS: nowe adresy Pages CMS 3.0 i logowanie przez „Continue with email” (łatka ze zlecenia, `git am`) |
| Web-Core | `9945d6a3` | `public/dla-redaktorow/Mapa-CMS-IM-UWr.pdf` z Windowsa |
| Web-Core | `d11c6791` | `formularzWCms`, `bledy_budowy.py`, testy, README, `kontrola-cms.yml`, `skrypty/kontrola-cms/`, `dok/pagescms-wersja.txt`, przekaźnik |
| Web-Core | `d9a73b49` | jaśniejsze zdanie w podpowiedzi alarmu (przed przebiegiem zamykającym) |
| Web-Aktualnosci | `c1935734` | README |
| Web-Instytut | `13bdf829` | README |
| Web-Nauka | `7a81ab3a` | README |
| Web-Popularyzacja | `ef95eef9` | README |
| Web-Pracownicy | `fc74c94e` | README |
| Web-Sem-Analiza-Harmoniczna | `41389a56` | README |
| Web-Sem-Dydaktyka | `1ee5a4f0` | README |
| Web-Sem-Dyskretna-Analiza-Harmoniczna | `560816e6` | README |
| Web-Sem-Geometria | `6fa921d7` | README |
| Web-Sem-Prawdopodobienstwo | `deac21c1` | README |
| Web-Sem-Rownania-Rozniczkowe | `164f7136` | README |
| Web-Sem-Statystyka | `dddc9af0` | README |
| Web-Sem-Teoria-Modeli | `014f9aa0` | README |
| Web-Sem-Topologia | `e4c98ccc` | README |
| Web-Studia | `6af88e13` | README |
| Web-Tutornia | `ed99406d` | README |
| Web-Ustawienia | `da9de54d` | README |

Każdy commit w repozytoriach treści zmienia tylko `README.md` (sprawdzone `git show --name-only`).

## 1. Mapa CMS
- `origin/main` nie miał commita „Mapa CMS: nowe adresy Pages CMS 3.0…”, więc nałożyłem `zlecenia/72-zalaczniki/mapa-cms.patch` przez `git am` (`7608c9a6`). Zmienia tylko `dok/dla-redaktorow/mapa-cms.html`: 17 linków „CMS ↗”, „stan na 5 grudnia 2026”, ramka „1. Logowanie”.
- PDF: `node skrypty/pdf-dla-redaktorow.mjs` na Windowsie, skrypt bez błędu. Sprawdzone w pliku:
  - 2 strony;
  - 17 adresów CMS, wszystkie `https://app.pagescms.org/github/IM-UWr/<Repozytorium>/main`, żadnego starego;
  - kroje SegoeUI, SegoeUI-Bold, Consolas (nie Selawik).
- Ściągawki nie commitowałem: jej źródło się nie zmieniło.

## 2. Linki „Popraw w CMS” na Podglądzie
### Ustalona trasa edycji wpisu (źródło: `hunvreus/pagescms`, znacznik `3.0.1` = `main` = `ece5549`, 2.12.2026)
- **Wpis kolekcji: `…/collection/<nazwa>/entry/<ścieżka pliku>`.** Plik trasy `src/routes/github.$owner.$repo.$branch.collection.$name_.entry.$.tsx`. Ścieżka to parametr „splat” (`$` na końcu), więc idzie ze zwykłymi `/`, bez `encodeURIComponent` całości. Tak samo linkuje sama aplikacja: tabela wpisów, `src/features/collections/collection-table.tsx`, linie 402 i 461 (`params={{ ...repository, _splat: entry.path }}`).
- **Stara postać `…/collection/<nazwa>/edit/<ścieżka>` też istnieje** (`…collection.$name_.edit.$.tsx`), ale tylko przekierowuje na `…/entry/…`. Używam od razu `entry`.
- **Formularz jednego pliku: `…/file/<nazwa>`** (`src/routes/github.$owner.$repo.$branch.file.$name.tsx`), bez zmian poza prefiksem `/github/…`.
- **Bez sesji:** trasa repozytorium `src/routes/github.$owner.$repo.$branch.tsx` (linie 75–103) przekierowuje na `getSignInUrl(…)` z `src/lib/auth-redirect.ts` (linie 24–28), czyli `/sign-in?redirect=<encodeURIComponent(ścieżka)>`. Po zalogowaniu CMS wraca pod tę ścieżkę. W tej samej trasie `canonicalRepositoryHref` poprawia wielkość liter właściciela i repozytorium; linki i tak mają wielkość liter jak w `tresci.json`.

### Zmiany
- `formularzWCms()` (`src/lib/podglad.ts`): `https://app.pagescms.org/github/${organizacja}/${repo}/main` (wielkość liter jak w `tresci.json`; nazwa repozytorium z `.tresci/pochodzenie.json`, który `podglad.yml` zapisuje z tych samych nazw). Ścieżka pliku: każdy segment przez `encodeURIComponent`, segmenty łączone `/` (polskie znaki i spacje zakodowane, ukośniki zostają).
- `skrypty/bledy_budowy.py` (adres w adnotacji „Błąd treści” na plakietce): ten sam format.
- Oczekiwane adresy: `skrypty/test-stanu-budowy.mjs` (13 miejsc) i `src/lib/stanBudowy/test-stany.json` (2 błędy testowe).

### Testy
- `formularzWCms` sprawdzony osobno (zbudowany esbuildem) na 10 przypadkach z testu plakietki, także ze ścieżką z `\` (Windows) i z polskimi znakami: wszystkie zgodne.
- `npm run test:jawne`: 84 testy, 0 błędów. `py_compile` dla `bledy_budowy.py`: bez błędów.
- **`node skrypty/test-stanu-budowy.mjs` na lokalnej budowie Podglądu** (`PODGLAD=1` bez numeru przebiegu, treści z `main` wszystkich 17 repozytoriów; szkice testowe z nagłówka testu ustawione tylko w lokalnej nakładce, w repozytoriach nic): **81 OK, 0 problemów, 0 błędów w konsoli.** Wszystkie wiersze szkicu mają linki w nowym formacie.
  - Za pierwszym razem 2 × ŹLE: „etykieta przy tytule referatu”. Etykieta była, ale test szukał jej w `h3`, a referat testowy z 25.11 jest już miniony i jego tytuł stoi w `h4` (lata minione). Poprawiłem selektor w teście na `:is(h3, h4)`; strona bez zmian.
- **W przeglądarce bez logowania** (Playwright, Chromium, `skrypty/kontrola-cms/linki.mjs`): 17 linków z mapy i trzy rodzaje z Podglądu kończą się na `/sign-in?redirect=…` z pełną ścieżką, np. `https://app.pagescms.org/sign-in?redirect=%2Fgithub%2FIM-UWr%2FWeb-Sem-Statystyka%2Fmain%2Fcollection%2Freferaty%2Fentry%2Fsrc%2Fcontent%2Freferaty%2Fstatystyka%2F2026-11-17-wu.md`. Stary adres repozytorium (bez `/github/`) daje „Page not found”.

### 3 linki do sprawdzenia po zalogowaniu (właściciel)
Po kliknięciu i zalogowaniu ma się otworzyć formularz tego wpisu (nie lista i nie „Page not found”):
1. wpis kolekcji (Aktualności): <https://app.pagescms.org/github/IM-UWr/Web-Aktualnosci/main/collection/aktualnosci/entry/src/content/aktualnosci/2026-11-18-wyklad-popularnonaukowy-z-cyklu-misiu.md>
2. formularz jednego pliku (opis seminarium): <https://app.pagescms.org/github/IM-UWr/Web-Sem-Prawdopodobienstwo/main/file/seminarium>
3. referat seminarium: <https://app.pagescms.org/github/IM-UWr/Web-Sem-Statystyka/main/collection/referaty/entry/src/content/referaty/statystyka/2026-11-17-wu.md>

**Potwierdzone przez właściciela 6.12:** 3 linki po zalogowaniu, zakładka Collaborators i „Configuration” bez „Invalid” działają.

## 3. Pozostałe stare linki
Szukałem `app.pagescms.org/`, po którym nie ma `github/`:
- **Web-Core** (pliki w repozytorium, bez `node_modules`, `dist`, `.tresci`): stare linki były tylko w `podglad.ts`, `bledy_budowy.py` i testach (punkt 2). `dok/start-strony.md` po zleceniu 70 nie ma linków do CMS. W README (sekcja „Dla redaktorów”) poprawiłem logowanie: redaktor „Continue with email” i adres z zaproszenia (konto GitHub niepotrzebne), administrator „Continue with GitHub”, a gdy link nie działa, wejście przez app.pagescms.org. Do tego nowy format adresu repozytorium z przykładem i zdanie o „Could not start the app” (Ctrl+F5 albo okno prywatne).
- **Web-Podglad:** żadnej wzmianki o Pages CMS.
- **17 repozytoriów treści:** żaden README nie miał linku z `/` po `app.pagescms.org`. Wszystkie 17 (nie 10) miały jednak w linii 5 stary opis logowania („konto GitHub albo link z zaproszenia e-mailowego”). Poprawiłem go we wszystkich 17. Linia 5 ma teraz bezpośredni link `https://app.pagescms.org/github/IM-UWr/<to repozytorium>/main` i logowanie jak w mapie. Pozostałych plików nie ruszałem.
- **Poza listą `tresci.json`:** 5 repozytoriów `Web-Spec-*` (nie zasilają strony, raport 71) też nie ma linków w starym formacie, ale ich README ma w linii 5 ten sam stary opis logowania. Nie zmieniałem ich, bo zlecenie obejmuje 17 repozytoriów treści (pytanie 2).
- **Po zmianach:** 0 wystąpień w Web-Core (łącznie z nowymi plikami), Web-Podglad, README repozytoriów treści i PDF-ie mapy. Historia w Web-Zlecenia bez zmian.

## 4. Konfiguracje formularzy
Walidator z punktu 5A na `.pages.yml` z `main` (po zleceniu 71): 17 repozytoriów, Pages CMS 3.0.1 i `main`: **0 błędów, 0 ostrzeżeń** (lokalnie i w obu przebiegach „Kontroli CMS” na GitHubie).

## 5. Alarm „Kontrola CMS” (`.github/workflows/kontrola-cms.yml`)
**Kiedy:** poniedziałek 05:23 UTC (`23 5 * * 1`) i ręcznie. Dopisany do `wlacz` w `podglad-przekaznik.yml`. Przebieg trwa ok. 1 minuty. Uprawnienia: `contents: read`, `issues: write`.

### A. Jak działa walidacja
- Pakietu npm z komendą walidacji nie ma. Zwykły import `validateConfigurationSource` w node nie działa przez moduł wirtualny `#pagescms/deployment/client`. Działa sposób z raportu zlecenia 71:
  1. klon `hunvreus/pagescms` w danej wersji (`git clone --depth 1 --branch <wersja>`);
  2. `npx -y <packageManager z ich package.json> install --frozen-lockfile --ignore-scripts` (dziś `pnpm@10.17.1`; Node 22 z `setup-node`, wymagane ≥ 22.19);
  3. nasz test `skrypty/kontrola-cms/walidacja-pages-yml.test.mjs` skopiowany do katalogu głównego klonu i uruchomiony ich vitestem (`npx vitest run walidacja-pages-yml.test.mjs`). Vitest bierze ich konfigurację z aliasami `#/…` i modułem wirtualnym, więc w kodzie Pages CMS nic się nie zmienia.
- Plik testu ma rozszerzenie `.mjs`, nie `.ts`, bo `tsconfig` Web-Core obejmuje wszystkie pliki, a importów Pages CMS nie da się w Web-Core rozwiązać (`astro check` zgłaszałby błąd).
- Wersje: najnowsze wydanie (`gh release view`, zapasowo najwyższy znacznik) i gałąź `main`. Pliki: `.pages.yml` z `main` każdego repozytorium z `tresci.json` (surowy plik z GitHuba).
- Wynik: repozytorium, linia, komunikat. Błędy (`error`) uruchamiają alarm, a ostrzeżenia (`warning`) idą tylko do podsumowania przebiegu. Jeśli walidator się nie uruchomi (np. Pages CMS zmieni budowę źródeł) albo nie da się pobrać `.pages.yml`, to też jest problem w alarmie („Sama kontrola”), żeby kontrola nie zamilkła po cichu.

### B. Linki
- `skrypty/kontrola-cms/linki.mjs`, Playwright z Chromium (`npx playwright install --only-shell chromium`). Sprawdza każdy `href` do app.pagescms.org z `mapa-cms.html` i 3 przykłady prosto z `formularzWCms()` (`src/lib/podglad.ts` zbudowany esbuildem, więc zmiana w kodzie Podglądu od razu trafia do kontroli): wpis kolekcji, formularz jednego pliku, referat.
- Dobry link kończy się na `/sign-in?redirect=…`, a `redirect` musi wskazywać ścieżkę tego linku. Błąd: „Page not found”, „Could not start the app”, brak odpowiedzi albo po 30 s żaden z tych końców. Link z błędem jest sprawdzany drugi raz, żeby chwilowy problem sieci nie dał alarmu.

### C. Nowa wersja Pages CMS
- `dok/pagescms-wersja.txt` = `3.0.1`. Przy innym najnowszym wydaniu powstaje zgłoszenie „Nowa wersja Pages CMS X.Y.Z — przejrzyj zmiany” (etykieta `cms-wersja`). W zgłoszeniu: link do opisu wydania, porównanie zmian i lista, co przejrzeć (trasy, schemat konfiguracji, logowanie i zaproszenia). Zamyka się samo, gdy plik ma już tę wersję. Starsze zgłoszenie zamyka się z odesłaniem do nowego. Bot nie commituje.
- Sprawdzone na sucho lokalnie (udawane wydanie 3.0.2: wpis w podsumowaniu, zgłoszenie do utworzenia). Na GitHubie wydanie = plik, więc zgłoszenia nie ma; etykieta `cms-wersja` została założona.

### Alarm
- `skrypty/kontrola-cms/alarm.py` zbiera A, B i C, pisze podsumowanie przebiegu (tabela repozytoriów × wersje, linki, wersja) i adnotacje `::error`.
- Przy problemie z A albo B: jedno zgłoszenie „Alarm: Pages CMS” (etykieta `cms-alarm`). Otwiera się z listą po polsku i podpowiedziami, a przy kolejnym przebiegu z problemami dostaje komentarz. Podpowiedzi: zły link → nowe trasy w `src/routes` Pages CMS, mapa + PDF i `formularzWCms` / `bledy_budowy.py` / test; błąd konfiguracji → poprawić `.pages.yml` w podanym repozytorium i linii. Przebieg kończy się błędem, więc GitHub wysyła maila.
- Gdy wszystko wróci do normy: komentarz i zamknięcie.

### Test alarmu
1. [Przebieg 47575483906](https://github.com/IM-UWr/Web-Core/actions/runs/47575483906), ręczny, z zepsutym wejściem: `pages_yml` = `https://raw.githubusercontent.com/IM-UWr/Web-Nauka/c7c9f11031a1/.pages.yml` (Web-Nauka sprzed poprawki z 71) i `link` = adres Web-Nauka w starym formacie (bez `/github/`). **Wynik: czerwony; otwarte [zgłoszenie #8](https://github.com/IM-UWr/Web-Core/issues/8) z oboma problemami:**
   - 6 błędów konfiguracji (`sort`, `type`, `items` w liniach 195–210 i 387–398, w 3.0.1 i `main`). Rozbita etykieta w liniach 469–470 to dla walidatora tylko ostrzeżenie („Property '„w druku”)' isn't valid”), tak jak w raporcie 71;
   - zły link: „Page not found”.
2. [Przebieg 47575668093](https://github.com/IM-UWr/Web-Core/actions/runs/47575668093), ręczny, bez parametrów: **zielony**, 17 × „bez uwag” w obu wersjach, 20 z 20 linków do logowania. **Zgłoszenie #8 zamknięte samo** z komentarzem „Wszystko wróciło do normy…”. Testowego zgłoszenia nie trzeba zamykać ręcznie.
- Przekaźnik po pushu: `IM-UWr/Web-Core/kontrola-cms.yml: active; PUT enable → HTTP/2.0 204`.

## Kryteria odbioru
| # | Kryterium | Stan |
|---|---|---|
| 1 | Mapa: PDF 2 strony z Windowsa, linki `/github/IM-UWr/<Repozytorium>/main`, bez starego formatu w źródle i PDF-ie | spełnione |
| 2 | `formularzWCms()` w nowym formacie, `test-stanu-budowy.mjs` przechodzi, 3 rodzaje linków → `/sign-in?redirect=…` | spełnione (81 OK; 3 × logowanie) |
| 3 | Zero starych linków w Web-Core, Web-Podglad i repozytoriach treści | spełnione |
| 4 | Walidator bez błędów w żadnym `.pages.yml` | spełnione (17 × 2 wersje) |
| 5 | `kontrola-cms.yml` w przekaźniku, test alarmu (otwarcie i samo zamknięcie), `dok/pagescms-wersja.txt` | spełnione |
| 6 | Raport: walidacja, trasa edycji, 3 linki | ten plik |

## Uwagi dla właściciela
- **„Could not start the app”** u kogoś z redaktorów oznacza zwykle stare pliki Pages CMS w pamięci przeglądarki. Pomaga Ctrl+F5 albo okno prywatne. To samo zdanie jest teraz w README Web-Core.
- **Zaproszenia redaktorów** powinny były przejść do 3.0 same, ale tego nie da się sprawdzić bez logowania. Sprawdź zakładkę Collaborators w jednym repozytorium: <https://app.pagescms.org/github/IM-UWr/Web-Aktualnosci/main/collaborators>. Sprawdzone przez właściciela 6.12: w porządku.
- **Maile z alarmu** (ustawienie potwierdzone przez właściciela 6.12) przychodzą do osoby, która ostatnio zmieniła harmonogram w `kontrola-cms.yml`, czyli do konta, z którego był push (konto właściciela), przy ustawieniu GitHub → Settings → Notifications → Actions → „Only notify for failed workflows” (jak przy strażniku, raport 70, punkt 5). Niezależnie od maila jest zgłoszenie „Alarm: Pages CMS” w [Issues Web-Core](https://github.com/IM-UWr/Web-Core/issues?q=label%3Acms-alarm).
- **Przy nowym wydaniu Pages CMS** przyjdzie zgłoszenie `cms-wersja`. Po przejrzeniu zmian wpisz numer w `dok/pagescms-wersja.txt` (albo poproś o to Code).
- **Druga sesja w głównym folderze Web-Core** ma niezatwierdzone zmiany w `skrypty/bledy_budowy.py` (inne miejsca pliku niż moje) i nowy test `skrypty/test_bledy_budowy.py` z przykładowym adresem CMS w starym formacie (test sprawdza tylko początek adresu, więc przejdzie). Przy jej commicie warto zrobić rebase na `d11c6791` i poprawić przykład na nowy format.

## Pytania
1. **README repozytoriów treści, akapit „Uwaga”:** zdanie „Wpis jest widoczny na stronie od razu po zapisaniu (nie ma wersji roboczych)” jest nieaktualne od zleceń 33 i 48, bo jest przełącznik „Opublikowane”. Zlecenie pozwalało zmienić tylko linki i logowanie, więc go nie ruszałem. Poprawić je przy okazji?
2. **README 5 repozytoriów `Web-Spec-*`** (Aktuarialno-Finansowa, Analiza-Danych, Nauczycielska, Stosowana, Teoretyczna): poprawić linię 5 tak jak w 17 repozytoriach treści (link `/github/IM-UWr/<repo>/main` i logowanie jak w mapie)? Gdy zapadnie decyzja, zajmie to kilka minut.
