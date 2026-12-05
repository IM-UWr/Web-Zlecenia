# Zlecenie 70 (5.12.2026): Web-Core na serwer UWr — budowa na gałąź `serwer`, lustro na GitHub Pages, skrypt aktualizacji, strażnik — WYKONANE

*Wersja 2 (5.12, 13:25): dodane lustro na GitHub Pages, niewidoczne dla Google (decyzja właściciela 13:21, punkt A8). Zmienia ustalenie z 23.11 „bez GitHub Pages”.*

**Skąd to zlecenie.** 23.11 właściciel ustalił z czatem, jak strona trafi na serwer uczelni (rozmowa „Sprawdzanie nowej wersji”). 5.12 napisał: „przygotowuję się do wdrożenia strony, uruchamiamy Web-Core”. To zlecenie zamienia te ustalenia w kod.

**Ustalenia z 23.11 (decyzje właściciela, nie zmieniać bez pytania):**
- **Web-Core to strona publiczna.** Pokazuje tylko wpisy opublikowane (`TYLKO_OPUBLIKOWANE=1`). Budowany jest na serwer, z bazą `/`. Podgląd (`IM-UWr/Web-Podglad`) zostaje na GitHubie dla redaktorów, bez zmian.
- **Serwer UWr** dostał roboczy adres `dev.math.uni.wroc.pl`, widoczny z internetu. Właściwy adres (`math.uni.wroc.pl`) przyjdzie później. Admini uczelni wstawią na serwer skrypt i ustawią harmonogram. Właściciel ma do serwera tylko FTP.
- **Do serwera nic nie wypychamy.** Na GitHubie gotowa strona trafia na gałąź `serwer` w `IM-UWr/Web-Core`, a serwer sam ją pobiera. Na serwerze nie ma żadnych haseł ani kluczy, bo repozytorium jest publiczne.
- **Skrypt co 10 minut** (`*/10 * * * *`) sprawdza, czy jest nowa wersja. Jeśli jest, pobiera całą paczkę `.tar.gz` przez `codeload.github.com` (curl i tar, bez gita) i sprawdza, czy jest kompletna. Dopiero wtedy podmienia pliki, a poprzednią wersję zostawia obok. **Nocą o 4:00** działa pełne porównanie.
- **`noindex` na adresie roboczym**, dopóki strona nie przejdzie na właściwy adres. Adres strony stoi w jednej zmiennej, więc przejście na właściwy adres to zmiana zmiennych, a nie kodu.
- **Lustro (decyzja 5.12, 13:21: „Tak”).** Ta sama strona publiczna jest też pod `im-uwr.github.io/Web-Core`, jako kopia zapasowa i podgląd wersji publicznej, zanim ruszy serwer. Właściciel: lustra Google ma nie widzieć, a strona na serwerze ma być widoczna. Lustro ma więc zawsze `noindex`, niezależnie od zmiennej `INDEKSOWANIE`, która dotyczy tylko serwera.
- **Strażnik na GitHubie** raz dziennie czyta `wersja.txt` z serwera. Gdy serwer jest w tyle albo nie odpowiada, przebieg kończy się błędem, więc właściciel dostaje maila. Strażnik otwiera też jedno zgłoszenie (Issue), które zamyka się samo, gdy wszystko wróci do normy.

## Zasady pracy
- Jak w `.przekazanie/zlecenia/zasady.md`: lokalna gałąź robocza (np. `praca/70-serwer`), na `main` wypychasz dopiero po „push” właściciela, po `git pull --rebase`.
- **Repozytoria treści bez zmian.** Zmieniasz tylko Web-Core. Web-Podglad zmieniasz tylko wtedy, gdy któryś punkt wprost tego wymaga.
- **Bez haseł i danych dostępowych.** Web-Zlecenia i Web-Core są publiczne. Danych FTP serwera nie ma w tym zleceniu i nie wolno ich nigdzie zapisać: ani w kodzie, ani w dzienniku, ani w raporcie. Skrypt ich nie potrzebuje.
- Raport: `.przekazanie/raporty/RAPORT-ZLECENIE-70.md`, wpis w dzienniku, commit i push w `.przekazanie` po każdym zapisie.
- **Numer:** jeśli 70 jest już zajęte, weź pierwszy wolny numer i zmień nazwę pliku.
- Gdy coś jest niejasne albo wymaga decyzji, wpisz to w „Pytania do właściciela” i rób dalej resztę. Nie zgaduj w sprawach bezpieczeństwa danych na serwerze (punkt B4).

## Stan dziś (sprawdzone przez czat 5.12)
- **`deploy.yml`** („Budowanie i publikacja strony”) jest wyłączony od 7.11. Budował z `actions/configure-pages` i publikował na GitHub Pages Web-Core. Pod `im-uwr.github.io/Web-Core` stoi zamrożona wersja z początku listopada.
- **`podglad-przekaznik.yml`** przekazuje sygnały `tresc-zmieniona` i `przebuduj` do Web-Podglad. Przy każdym przebiegu włącza też ponownie harmonogramy wyłączone przez GitHub po 60 dniach: `plan-zajec.yml` i `podglad.yml`.
- **`podglad.yml` (Web-Podglad)** to wzór dla budowy na serwer:
  - równoległe płytkie klony treści i `pobierz_tresci.py --lokalnie`;
  - `npm ci` z pamięcią npm i pamięć zoptymalizowanych zdjęć;
  - przerywanie budowy w toku przy nowym sygnale;
  - kopia `dist` na gałęzi `zbudowana` (orphan, force-push).
- **Flaga `TYLKO_OPUBLIKOWANE=1`** działa od zlecenia 33 (`src/lib/szkice.ts`, `middleware.ts`, `osobySpisu.ts`). Budowa bez `PODGLAD=1` nie ma plakietki stanu budowy.
- **`noindex`** jest dziś tylko wtedy, gdy adres strony kończy się na `github.io` (`testowa` w `src/layouts/Baza.astro`). Na `dev.math.uni.wroc.pl` strona byłaby indeksowana. `src/pages/robots.txt.ts` zawsze daje `Allow: /`.
- **Adres `im-uwr.github.io/Web-Core` jest wpisany na sztywno** w:
  - `skrypty/powiadomienia/Code.gs` (`KANAL: '…/Web-Core/seminaria/powiadomienia.json'`);
  - `README.md`;
  - `dok/start-strony.md` (stara procedura z gałęzią `wyglad/zlecenie-16`, nieaktualna).
- **Rozmiar:** repozytoria treści mają razem ok. 200 MB, w tym ok. 735 PDF-ów, głównie Web-Studia (96 MB) i Web-Aktualnosci (62 MB). Największy plik ma poniżej 20 MB. Gotowa strona ma 359 MB (7665 plików, 953 strony HTML), a paczka `.tar.gz` 244 MB, bo PDF-y i zdjęcia się nie kompresują (próba czatu, niżej).
- **Próbna budowa czatu 5.12** (`TYLKO_OPUBLIKOWANE=1`, `BASE_PATH=/`, `SITE_URL=https://dev.math.uni.wroc.pl`): wynik w sekcji „Znaleziska próbnej budowy” na końcu.

## A. Budowa na serwer (Web-Core, GitHub Actions)

**A1. Nowy workflow `.github/workflows/serwer.yml`, „Strona na serwer”.** `deploy.yml` usuń; jego historia zostaje w gicie. Nowy plik ma osobną nazwę, żeby nie dziedziczył stanu „wyłączony ręcznie”.
- **Zdarzenia:**
  - `push` na `main` z tym samym filtrem ścieżek co przekaźnik (bez samych `*.md` poza `src/`);
  - `repository_dispatch` typów `tresc-zmieniona`, `przebuduj`, `seminaria` (jak w `deploy.yml`);
  - `workflow_dispatch`;
  - harmonogram: tuż po północy czasu polskiego i w południe (`5 23 * * *`, `5 11 * * *`), bo listy z datami („Nadchodzące wydarzenia”, „w tym tygodniu”) zmieniają się z upływem czasu.
- **Budowa jak w `podglad.yml`:** klony treści z `main`, `pobierz_tresci.py --lokalnie`, kontrola `sprawdz_tresci.py` z adnotacjami jak w `deploy.yml`, `npm ci` (lockfile już jest), pamięć zdjęć. Nowy sygnał przerywa budowę w toku (`concurrency`, `cancel-in-progress: true`).
- **Zmienne budowy:**
  - `TYLKO_OPUBLIKOWANE=1`;
  - `BASE_PATH=/`;
  - `SITE_URL=${{ vars.ADRES_STRONY }}`;
  - `INDEKSOWANIE=${{ vars.INDEKSOWANIE }}`.
  - Bez `PODGLAD`.
  - Gdy `ADRES_STRONY` jest pusty, przebieg kończy się czytelnym błędem po polsku („Ustaw zmienną ADRES_STRONY w Settings → Secrets and variables → Actions → Variables”).
- **Nieudana budowa nie publikuje niczego** (`pipefail`), więc serwer zostaje przy poprzedniej wersji. Błędy treści trafiają do adnotacji, tak jak w Podglądzie (`bledy_budowy.py`).

**A2. Plik `wersja.txt` w katalogu głównym gotowej strony.** Format `klucz: wartość`, po jednym w linii:
- `wersja` (numer przebiegu, np. `412.1`) i `zbudowano` (czas UTC, ISO 8601);
- `web-core` (pełny SHA);
- dla każdego repozytorium treści linia `<repozytorium>: <SHA>`. To spełnia punkt z audytu 30.10: „zapisywać wersje repozytoriów treści przy każdej publikacji”;
- `pliki` (liczba plików bez `wersja.txt` i `pliki.sha256`) i `bajty` (suma rozmiarów).

Obok leży **`pliki.sha256`**: wynik `sha256sum` wszystkich plików strony poza tymi dwoma, ze ścieżkami względnymi. Z niego skrypt sprawdza kompletność paczki i robi nocne porównanie.

**A3. Publikacja na gałąź `serwer`:**
- osobne zadanie po budowie, które nigdy nie jest przerywane (`concurrency` z `cancel-in-progress: false`);
- jeden commit bez historii (orphan) i force-push, jak `zbudowana` w Web-Podglad;
- **wszystkie pliki**, także PDF-y (inaczej niż w `zbudowana`);
- przed wypchnięciem kontrola, że żaden plik nie przekracza 95 MB; jeśli przekracza, czytelny błąd z nazwą pliku;
- commit z opisem `Strona <wersja> — <czas> (web-core <krótki SHA>)`.

**Bez zbędnych pobrań.** Jeśli `pliki.sha256` nowej budowy jest identyczny z plikiem na gałęzi `serwer`, nie wypychaj, tylko zostaw notkę w przebiegu. Wtedy serwer nie pobiera niepotrzebnie całej paczki. Jeśli budowa wpisuje do stron czas budowy i przez to każda wersja się różni, opisz w raporcie gdzie, ale niczego nie usuwaj bez pytania.

**A4. Indeksowanie w jednej zmiennej (tylko budowa na serwer; lustro: A8).** Gdy `INDEKSOWANIE` nie jest równe `tak`:
- każda strona dostaje `<meta name="robots" content="noindex, nofollow">`, także przy adresie innym niż `github.io`;
- `robots.txt` ma `Disallow: /`.

Gdy `INDEKSOWANIE=tak`, wszystko jak dziś (canonical, hreflang, `Allow: /`, sitemap). Podgląd nie ustawia tej zmiennej, więc dostanie `Disallow: /` w `robots.txt`. To zamierzone, bo Podgląd też nie powinien trafiać do wyszukiwarek; jego strony i tak mają już `noindex` (`github.io`). Pagefind indeksuje strony tak jak dotąd, bo to wyszukiwarka wewnętrzna.

**A5. `public/.htaccess` dla serwera Apache.** Wszystko w `<IfModule>`, żeby brak modułu nie wywracał serwera:
- `AddDefaultCharset UTF-8` i `AddCharset utf-8` dla `.html .css .js .mjs .json .xml .txt .ics .svg .webmanifest`;
- typy MIME dla `.mjs`, `.woff2`, `.webmanifest`, `.ics`, `.avif`, `.webp`;
- `ErrorDocument 404 /404.html` (ścieżka z bazy, nie na sztywno, jeśli to możliwe);
- `Options -Indexes`;
- długi cache (`immutable`, rok) dla `/_astro/`, a krótki albo `no-cache` dla HTML, `wersja.txt`, `pliki.sha256` i `pagefind/`.

W instrukcji dla adminów (B6) daj odpowiednik dla nginx, na wypadek gdyby serwer nie był Apache'em.

**A6. Porządek z adresem `im-uwr.github.io/Web-Core`:**
- **`Code.gs`:** adres kanału powiadomień ma brać adres strony z jednej stałej (dziś `ADRES_STRONY`), np. `ADRES + '/seminaria/powiadomienia.json'`. Skrypt Google Apps nie aktualizuje się sam z repozytorium, więc w raporcie opisz krok dla właściciela: skąd skopiować i gdzie wkleić. Sprawdź też, czy powiadomienia w ogóle już działają (24.11 jeszcze nie działały) i napisz w raporcie, co trzeba jeszcze zrobić, żeby ruszyły.
- **`README.md`:** adresy Podglądu, strony na serwerze i lustra oraz krótki opis, jak strona trafia na serwer i do lustra.
- **`dok/start-strony.md`:** przepisz na aktualną procedurę: dev → właściwy adres. Lista kontrolna przy przejściu:
  - zmienne `ADRES_STRONY` i `INDEKSOWANIE`;
  - przebudowa;
  - kontrola, że `noindex` zniknął;
  - sitemap;
  - `KANAL` w Apps Script;
  - link „Archiwum starej strony” w stopce;
  - przekierowania starych adresów (tylko jako lista spraw dla adminów, bez kodu).

  Starą procedurę z gałęzią `wyglad/zlecenie-16` usuń z pliku; zostaje w historii gita.

**A7. Harmonogramy przed wyłączeniem po 60 dniach.** Dopisz `serwer.yml` i `straznik-serwera.yml` (punkt C) do kroku „Harmonogramy” w `podglad-przekaznik.yml` (funkcja `wlacz`). Skutek wyłączenia opisz po polsku jak przy pozostałych workflowach.

**A8. Lustro na GitHub Pages (`im-uwr.github.io/Web-Core`).**
- **Druga budowa w `serwer.yml`, równoległa do budowy na serwer.** Na przykład `matrix` z dwoma celami albo osobne zadanie na tych samych klonach treści. Zmienne: `TYLKO_OPUBLIKOWANE=1`, `BASE_PATH=/Web-Core/`, `SITE_URL=https://im-uwr.github.io` i nowa flaga `LUSTRO=1`. Publikacja przez `actions/upload-pages-artifact` i `actions/deploy-pages`, jak w dawnym `deploy.yml`.
- **Niezależność:** nieudana budowa lub publikacja lustra nie wstrzymuje gałęzi `serwer` i odwrotnie. Przerywanie przy nowym sygnale działa dla obu celów.
- **Google nie widzi lustra, niezależnie od `INDEKSOWANIE`:**
  - każda strona lustra ma `<meta name="robots" content="noindex, nofollow">`. Ten znacznik działa, nawet gdy `robots.txt` lustra jest pomijany: plik w podkatalogu `/Web-Core/` nie jest dla wyszukiwarek plikiem domeny, więc nie polegaj na nim;
  - `canonical` i `hreflang` wskazują tę samą stronę pod `ADRES_STRONY` (ścieżka bez `/Web-Core/`), a nie adres na `github.io`;
  - lustro nie ma `sitemap.xml` albo jego sitemap ma adresy z `ADRES_STRONY`. Wybierz prostsze i opisz to w raporcie.
- Flaga `LUSTRO` nie wpływa na nic poza tymi znacznikami. Treść i wygląd jak na serwerze, bez plakietki Podglądu i bez szkiców.
- **Ustawienia Pages:** źródło Pages w Web-Core to „GitHub Actions”. Środowisko `github-pages` zostaje.

## B. Skrypt na serwerze: `serwer/aktualizuj-strone.sh`
Katalog `serwer/` w Web-Core nie trafia na stronę. Skrypt i instrukcja to jedyne, co właściciel wyśle adminom.

**B1. Ustawienia.** Plik `aktualizuj-strone.conf` obok skryptu jest opcjonalny, a domyślne wartości stoją na górze skryptu. Dzięki temu nowa wersja skryptu nie nadpisze ustawień adminów.
- `KATALOG_STRONY`: katalog, z którego serwer WWW podaje stronę.
- `KATALOG_ROBOCZY`: poza katalogiem strony. Trzyma poprzednią wersję, pobraną paczkę, log, blokadę i SHA wdrożonej wersji.
- `REPOZYTORIUM=IM-UWr/Web-Core`, `GALAZ=serwer`.
- Opcjonalnie `HTTPS_PROXY`.
- Do testów: możliwość podmiany adresów pobierania, także na `file://`.

**B2. Narzędzia i kontrola na starcie.**
- Wymagane: `bash`, `curl`, `tar`, `gzip`, `sha256sum`, `flock`, `rsync`, `mktemp`.
- Na starcie skrypt sprawdza: narzędzia, istnienie katalogów i prawo zapisu, połączenie HTTPS z `github.com` i `codeload.github.com`.
- Jeśli czegoś brakuje, wypisuje **po polsku**, czego brakuje i co z tym zrobić (np. „brak rsync — zainstaluj pakiet rsync”), kończy kodem ≠ 0 i niczego nie zmienia.

**B3. Zwykły przebieg (co 10 minut):**
1. **Blokada (`flock`).** Gdy poprzedni przebieg jeszcze trwa, ten kończy się po cichu z kodem 0 (tylko linia w logu).
2. **Czy jest nowa wersja.** SHA gałęzi `serwer` odczytany bez limitów API, np. z `https://github.com/<repo>.git/info/refs?service=git-upload-pack`. Gdy ta droga zawiedzie, zapasowo `api.github.com`. Jeśli SHA jest taki jak wdrożony, przebieg się kończy. Żadnego pobierania.
3. **Pobranie paczki po SHA, nie po nazwie gałęzi** (`https://codeload.github.com/<repo>/tar.gz/<SHA>`), żeby pliki i wersja zawsze się zgadzały. Limity czasu, ponowienia, plik tymczasowy w `KATALOG_ROBOCZY`.
4. **Rozpakowanie do katalogu tymczasowego i kontrola kompletności.** Są `index.html`, `404.html`, `en/index.html`, `wersja.txt` i `pliki.sha256`. `sha256sum -c` przechodzi dla wszystkich plików. Liczba plików zgadza się z `wersja.txt`. Przy niepowodzeniu: wpis w logu, kod ≠ 0, strona bez zmian.
5. **Podmiana:**
   - kopia obecnej strony do `KATALOG_ROBOCZY/poprzednia/`;
   - pliki `_astro/` z poprzedniej wersji dokładane do nowej bez nadpisywania. To jedno pokolenie wstecz, jak w Podglądzie: strona otwarta w przeglądarce przed podmianą nie traci stylów;
   - `rsync -a --delete --delay-updates` nowej wersji do `KATALOG_STRONY`;
   - uprawnienia czytelne dla serwera WWW (pliki 644, katalogi 755).
6. **Zapis SHA wdrożonej wersji i jedna linia w logu:** wersja, SHA, liczba plików, czas trwania.

**B4. Bezpieczeństwo katalogu strony.** Skrypt nigdy nie usuwa niczego poza `KATALOG_STRONY` i `KATALOG_ROBOCZY`. Za pierwszym razem `KATALOG_STRONY` musi być pusty albo mieć `wersja.txt` z tego systemu. W innym razie skrypt kończy się komunikatem, co tam leży, i podpowiada opcję `--pierwsze-uruchomienie`. Ta opcja przenosi dotychczasową zawartość do `KATALOG_ROBOCZY/przed-pierwszym-uruchomieniem/`, a nie kasuje jej.

**B5. Tryby dodatkowe:**
- **`--pelna`** (nocą o 4:00): sprawdza `KATALOG_STRONY` względem jego `pliki.sha256`, czyli brakujące, zmienione i nadmiarowe pliki (poza `_astro` z poprzedniego pokolenia). Gdy coś się nie zgadza, pobiera bieżącą wersję i wdraża ją od nowa, nawet przy tym samym SHA. W logu zapisuje, co było nie tak.
- **`--przywroc`**: przywraca `poprzednia/` i zapisuje to w logu. Następny zwykły przebieg nie wdroży ponownie tej samej wersji, przed którą się cofnięto, aż pojawi się nowsza. Opisz, jak to zdjąć.
- **`--sprawdz`**: sama diagnostyka (narzędzia, katalogi, sieć, wersja wdrożona i wersja na GitHubie), bez zmian.
- **Log:** `KATALOG_ROBOCZY/aktualizuj-strone.log`, najwyżej ok. 1 MB, potem obrót na `.1`.
- Przy sukcesie skrypt nic nie wypisuje na standardowe wyjście, więc cron nie wysyła maili. Błędy idą na stderr.

**B6. `serwer/INSTRUKCJA-dla-administratorow.md`.** Po polsku, krótko, najwyżej 1–2 strony:
- co robi skrypt;
- czego wymaga (narzędzia, wyjście HTTPS do `github.com` i `codeload.github.com`, ok. 1,5 GB miejsca w `KATALOG_ROBOCZY`: poprzednia wersja, rozpakowana nowa i paczka, przy stronie ok. 360 MB);
- co wpisać w `.conf`;
- pierwsze uruchomienie (`--sprawdz`, potem zwykłe);
- dwie linie crona (`*/10 * * * * …` i `0 4 * * * … --pelna`);
- jak przywrócić poprzednią wersję;
- konfiguracja serwera WWW: kodowanie UTF-8, typy MIME, strona 404, `.htaccess` (`AllowOverride`) albo odpowiednik dla nginx.

Bez danych dostępowych i bez nazwisk.

**B7. Test skryptu (kryterium odbioru).**
- Nowy workflow `.github/workflows/test-skryptu-serwera.yml`. Uruchamia się przy zmianie `serwer/**` i ręcznie.
- Na Ubuntu: `shellcheck` bez błędów, potem scenariusze na katalogach tymczasowych i paczkach przygotowanych w teście (adresy `file://` albo lokalny serwer HTTP):
  - pierwsze uruchomienie na pustym katalogu;
  - przebieg bez nowej wersji (brak pobrania);
  - nowa wersja (podmiana, `poprzednia/`, stare `_astro` zostają);
  - paczka uszkodzona: brak `index.html`, zła suma, przerwane pobieranie (strona bez zmian, kod ≠ 0);
  - dwa przebiegi naraz (drugi wychodzi przez blokadę);
  - `--przywroc`;
  - `--pelna` po ręcznym uszkodzeniu (usunięty, zmieniony i dodatkowy plik);
  - odmowa przy niepustym obcym katalogu i `--pierwsze-uruchomienie`.
- Po pushu i pierwszej budowie `serwer.yml` dodatkowo jeden przebieg na prawdziwej gałęzi `serwer` z GitHuba.

## C. Strażnik: `.github/workflows/straznik-serwera.yml`
- **Raz dziennie** (np. `17 7 * * *`) i ręcznie.
- **Działa dopiero po włączeniu:** gdy zmienna `STRAZNIK` nie jest równa `tak`, kończy się notką „strażnik wyłączony” i sukcesem. Właściciel włączy go po instalacji skryptu u adminów, żeby nie dostawać maili wcześniej.
- **Sprawdza:**
  - `<ADRES_STRONY>/wersja.txt` (limit czasu, przekierowania) wobec `wersja.txt` na gałęzi `serwer`;
  - stronę główną: 200 i nagłówek `charset=utf-8`;
  - jeden plik `.js` z `_astro`: typ JavaScript;
  - jeden `.woff2`: typ czcionki;
  - nieistniejący adres: 404 z naszą stroną 404.
- **Sytuacje, każda z własnym komunikatem po polsku** (w podsumowaniu przebiegu i `::error`):
  - **serwer w tyle:** wersja inna niż na gałęzi, a gałąź ma ponad 2 godziny. Komunikat podaje obie wersje z datami i wskazówkę „najpewniej nie działa harmonogram albo skrypt — napisz do adminów”;
  - **strona nie odpowiada:** błąd HTTP albo przekroczony czas;
  - **brak albo nieczytelny `wersja.txt`;**
  - **konfiguracja serwera WWW:** zły charset, zły typ MIME albo brak 404.
- **Zgłoszenie:** przy błędzie strażnik otwiera albo uzupełnia komentarzem jedno zgłoszenie „Awaria: strona na serwerze” (etykieta `serwer-awaria`). Gdy wszystko w porządku, zamyka je komentarzem. Uprawnienia: `issues: write`, `contents: read`.
- **W raporcie dla właściciela:** mail o nieudanym przebiegu przychodzi do osoby, która ostatnio zmieniła harmonogram workflowu. Trzeba mieć włączone powiadomienia (GitHub → Settings → Notifications → Actions → „Only notify for failed workflows”).

## D. Porównanie z Podglądem (raport; w kodzie tylko poprawki znalezionych błędów)
Zbuduj lokalnie Core dokładnie jak `serwer.yml` (`TYLKO_OPUBLIKOWANE=1`, `BASE_PATH=/`, `SITE_URL` roboczy, `INDEKSOWANIE` puste) i Podgląd (bez flagi). W raporcie:
1. **Strony, których w Core nie ma** (są w Podglądzie): lista z powodem, czyli który wpis jest szkicem.
2. **Linki wewnętrzne w Core:** każdy `href`/`src` do strony albo pliku istnieje w `dist`. Zero zepsutych. Linki do stron-szkiców wymień osobno.
3. **W `dist` budowy na serwer zero wystąpień** `Web-Podglad`, `github.io/Web-Core` i ścieżek zaczynających się od `/Web-Core/`. W lustrze zero wystąpień `Web-Podglad`, a sprawdzenie linków (punkt 2) przechodzi także dla lustra z bazą `/Web-Core/`. Dozwolone są linki do `im-uwr.github.io/Obrony-Archiwum` (archiwum obron, decyzja 22.11).
4. **Puste miejsca w Core:** grupy menu, kolumny Szybkiego dostępu, kafelki i listy, które w Podglądzie mają pozycje, a w Core są puste.
5. **`noindex` na każdej stronie i `Disallow: /` w `robots.txt`.** Po ustawieniu `INDEKSOWANIE=tak` w próbnej budowie: na serwerze brak `noindex` i adresy w sitemap z `SITE_URL`, a w lustrze dalej `noindex` na każdej stronie i `canonical` na `ADRES_STRONY`.
6. **Rozmiar:** `dist`, paczka `.tar.gz`, liczba plików i 10 największych plików. Jeśli paczka przekracza 500 MB, napisz to wyraźnie w pytaniach.
7. **Zrzuty Core i Podglądu obok siebie** przy 1920 i 390 px: strona główna (okładka i Szybki dostęp), Instytut, Aktualności, jedno seminarium, Pracownicy, Kalendarz, strona główna EN. Różnice opisz; oczekiwane są tylko brak plakietki i brak szkiców. Zrzutów nie zapisuj w repozytoriach.
8. **Jeśli masz Dockera albo WSL:** `dist` z `.htaccess` na Apache'u (`httpd`) i kontrola tego, co sprawdza strażnik (charset, MIME, 404, adres bez końcowego `/`). Bez Dockera opisz, czego nie sprawdzono.

## E. Drobne poprawki znalezione przy okazji
1. **Link do adresu e-mail bez `mailto:`.** W Web-Popularyzacja, `strony/popularyzacja/organizatorzy.md`, jest link `[Fundacji Matematyków Wrocławskich](fwm@math.uni.wroc.pl)`. Strona robi z niego plik `/pliki/popularyzacja/fwm@math.uni.wroc.pl`, czyli 404, a `pobierz_tresci.py` zgłasza „BRAK PLIKU”. Zgodnie z zasadą „redaktor nie musi znać kodu” cel linku, który jest samym adresem e-mail, ma automatycznie dostawać `mailto:`, w miejscu, gdzie dziś działa reguła krótkich adresów plików. Wpisu w repozytorium treści nie zmieniaj. Dodaj test.
2. (Miejsce na znaleziska z części D. Popraw tylko oczywiste błędy, a resztę wpisz do pytań.)

## Kryteria odbioru
1. **`serwer.yml` po pushu** buduje stronę z `TYLKO_OPUBLIKOWANE=1` i bazą `/`. Na gałęzi `serwer` jest kompletna strona z `wersja.txt` i `pliki.sha256`. Zapis w CMS (dowolne repozytorium treści) daje w ciągu kilku minut nową wersję na gałęzi. Seria zapisów daje jedną budowę.
2. **Bez zmian w plikach strony** nowy commit na `serwer` nie powstaje.
3. **`deploy.yml` usunięty**, a przekaźnik pilnuje harmonogramów `serwer.yml` i `straznik-serwera.yml`.
3a. **Lustro:** pod `im-uwr.github.io/Web-Core` działa ta sama strona publiczna (menu, wyszukiwarka, zdjęcia, PDF-y, EN), aktualizowana z każdą budową. Każda jej strona ma `noindex`, także przy `INDEKSOWANIE=tak`. `canonical` wskazuje `ADRES_STRONY`. Przy `INDEKSOWANIE=tak` strony budowy na serwer nie mają `noindex`.
4. **`noindex` i `robots.txt`** zachowują się według `INDEKSOWANIE` (A4). Podgląd jest bajt w bajt taki jak przed zmianą, poza `robots.txt` (`Disallow: /`) i tym, co wprost wynika z punktu E1. Sprawdź diffem `dist` Podglądu przed i po.
5. **`test-skryptu-serwera.yml` jest zielony:** wszystkie scenariusze z B7 i `shellcheck`. Skrypt przeszedł raz na prawdziwej gałęzi `serwer`.
6. **Strażnik z `STRAZNIK` ≠ `tak`** kończy się sukcesem z notką. Na próbę z adresem, który nie odpowiada, daje błąd z właściwym komunikatem i otwiera zgłoszenie. Po powrocie do normy zgłoszenie samo się zamyka (test np. z podmienionym adresem w `workflow_dispatch`). Zgłoszenie testowe zamknij.
7. **Raport z części D** z punktami 1–8. Zero zepsutych linków wewnętrznych i zero adresów `Web-Podglad` / `Web-Core` w `dist` Core.
8. **E1 działa:** link z adresem e-mail daje `mailto:` i test przechodzi.
9. **W żadnym repozytorium, dzienniku ani raporcie** nie ma danych dostępowych do serwera.
10. **`INSTRUKCJA-dla-administratorow.md` jest gotowa do wysłania.** W raporcie jest krótka lista „Do zrobienia przez właściciela”, niżej.

## Do zrobienia przez właściciela (wpisz do raportu jako listę kontrolną, z dokładnymi miejscami w ustawieniach)
1. **Przed pushem:** zmienne w Web-Core (Settings → Secrets and variables → Actions → Variables): `ADRES_STRONY` (np. `https://dev.math.uni.wroc.pl`; jeśli HTTPS na dev nie działa, `http://…`, sprawdź `curl -I`), `INDEKSOWANIE` puste albo `nie`, `STRAZNIK` = `nie`. Jeśli masz `gh` z uprawnieniami, możesz je ustawić Ty po zgodzie właściciela.
2. **Po pierwszej zielonej budowie `serwer.yml`:** sprawdzić, że pod `im-uwr.github.io/Web-Core` stoi nowa wersja (lustro), a nie zamrożona kopia z listopada. GitHub Pages w Web-Core **zostaje włączone**.
3. **Wysłanie adminom** skryptu i instrukcji oraz odpowiedzi na ich pytania: ścieżka katalogu strony, miejsce na `KATALOG_ROBOCZY`, curl/tar/rsync, HTTPS do GitHuba.
4. **Po instalacji u adminów:** `--sprawdz` (zrobią admini), kontrola strony na dev na komputerze i telefonie, potem `STRAZNIK` = `tak` i ręczne uruchomienie strażnika.
5. **Apps Script powiadomień:** nowy `KANAL` (A6).

## Znaleziska próbnej budowy czatu (5.12, 11:45)
**Ustawienia próby:**
- treści z `main` wszystkich 17 repozytoriów, kod Web-Core `93a1f54`;
- `TYLKO_OPUBLIKOWANE=1`, `BASE_PATH=/`, `SITE_URL=https://dev.math.uni.wroc.pl`.

**Wyniki:**
- **Budowa:** przeszła, 953 strony HTML. Ostrzeżenia te same co zwykle: puste katalogi `kierunki-baner` i `specjalnosci-baner` oraz 7 ostrzeżeń KaTeX o znakach `’` i `†`.
- **Rozmiar:** `dist` ma 359 MB i 7665 plików, a paczka `tar.gz` 244 MB. Największy plik to PDF 7,3 MB (`pliki/studia/skrypty/marcinkowska-analiza-1.pdf`).
- **Lista stron identyczna z Podglądem** (gałąź `zbudowana`, 953 strony). Dziś żaden szkic nie ukrywa całej strony.
- **Linki wewnętrzne:** 69 550, z tego **1 zepsuty**: e-mail Fundacji z punktu E1.
- **Zero wystąpień** `Web-Podglad`, `github.io/Web-Core` i ścieżek `/Web-Core/` w `dist`.
- **`noindex`** ma tylko 25 stron (te oznaczone jako poza indeksem). `robots.txt` daje `Allow: /`. Dlatego potrzebny jest punkt A4.
- **W stronach HTML nie ma czasu budowy** (szukano dzisiejszych znaczników ISO), więc pomijanie niezmienionych wersji (A3) powinno działać. Sprawdź jeszcze `rss.xml` i `sitemap.xml`.
