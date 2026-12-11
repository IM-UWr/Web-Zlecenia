# Zlecenie 76: Infrastruktura informatyczna — nowy układ (wariant A z makiety), IM Home jako jedyne wejście (11.12.2026) — WYKONANE

*Wykonał Claude Code 11.12.2026. Raport: wpis „76-infrastruktura-uklad-im-home” w `dziennik.md`. Zlecenie przyszło w dwóch wklejkach; przykład zapisu z punktu A (między „Zapis w jawnym Markdownie…:” a „Etykieta `*…*` i lista usług są opcjonalne”) nie dotarł. Przyjęty zapis jest niżej, w nawiasie kwadratowym.*

Masz zgodę właściciela na push na `main` we wszystkich repozytoriach z tego zlecenia (to jest słowo „push”). Pushuj dopiero, gdy wszystkie testy przejdą.

## Decyzje właściciela (11.12.2026, czat claude.ai)
- Strona działu `/instytut/infrastruktura-informatyczna` dostaje układ z makiety, wariant A. Makieta: https://claude.ai/artifact/KtTDqTued31YFG1mSfeCZq, plik `project/Main.dc.html`. Jeśli masz narzędzia artefaktów, przeczytaj go; jeśli nie, wystarczy opis niżej.
- **IM Home (im-math.pl) to jedyne wejście** do zdalnego dostępu. LabGate, Liczydło i FileBrowser mają wspólne logowanie przez IM Home, więc nigdzie nie wyróżniamy ich osobno i nie podajemy adresu labgate.im-math.pl.
- Na górze strony krótki opis, kontakt (Dominik Burszowski) na dole w sekcji „Kontakt”.
- Podstrona `labgate` zostaje zastąpiona podstroną `im-home`. Bez przekierowania: strona nie jest jeszcze publiczna, a linki poprawiamy wszędzie.

## Krok 0: aktualna wersja
1. Pracujemy w `C:\Users\Szymek\Documents\GitHub\IM Strona\`. Nazwa ma spację, więc ścieżki bierz w cudzysłów.
2. Potrzebne repozytoria: `Web-Core` (z `Web-Core\.przekazanie` = Web-Zlecenia), `Web-Instytut`, `Web-Studia`.
   - Których brakuje, sklonuj pełnym klonem: `git clone https://github.com/IM-UWr/<Repo>.git "C:\Users\Szymek\Documents\GitHub\IM Strona\<Repo>"`.
   - W każdym: `main` i `git pull --ff-only`. Niezacommitowane zmiany albo lokalne commity: zatrzymaj się i zapytaj.
3. Przeczytaj `.przekazanie\zlecenia\zasady.md`, `75-kontakt-ze-spisu-w-stronach.md` i sekcję „Ochrona zmian redaktorów” w `42-osoby-z-listy-pracownikow.md`.
4. Web-Core: lokalna gałąź `praca/76-infrastruktura-uklad`, nie wypychaj jej. Zanotuj HEAD repozytoriów treści jako bazę.
5. Budowa testowa jak w zleceniu 75: `python skrypty/pobierz_tresci.py --zrodlo "Web-Instytut=…\IM Strona\Web-Instytut" --zrodlo "Web-Studia=…\IM Strona\Web-Studia"`, po każdej zmianie treści jeszcze raz.

## A. Web-Core: nowy wygląd `:::kafelek` (szeroki pasek)
`:::kafelek` jest dziś użyty tylko na tej stronie (sprawdź `grep`). Zmień jego wygląd i zapis zamiast dodawać nowy blok.
- **Wygląd** (makieta):
  - pasek na całą szerokość kolumny treści, tło `#FAEFE1` (jak dziś), zaokrąglenie jak dziś;
  - po lewej: mała etykieta w kolorze akcentu działu, tytuł szeryfowy (~34 px), zdanie opisu, pod nim usługi w jednym wierszu z zawijaniem (`**Nazwa** — opis`, odstęp między pozycjami);
  - po prawej: przycisk główny (wypełniony, kolor akcentu działu), pod nim link tekstowy „… →”;
  - na telefonie kolumny jedna pod drugą, przycisk pod opisem; cel dotyku ≥ 44 px;
  - tryb ciemny: te same zasady co reszta bloków.
- **Zapis w jawnym Markdownie** (dopasuj do konwencji `:::kontakty`, gdzie `*Rola* **Osoba**`):

  [Fragment z przykładem nie dotarł. Przyjęty zapis, zgodny z opisem niżej i z tekstami makiety; właściciel potwierdził go po raporcie (Uzupełnienie 1):]

  ```markdown
  :::kafelek

  - *Zdalny dostęp i usługi Instytutu* **IM Home**

    Jedno logowanie kontem Instytutu (z kodem z aplikacji) do wszystkich usług:

    - **LabGate** — zdalny pulpit w pracowniach
    - **Liczydło** — klaster obliczeniowy
    - **FileBrowser** — pliki na klastrze

    [Zaloguj się: im-math.pl](https://im-math.pl)

    [Jak to działa](/instytut/infrastruktura-informatyczna/im-home)

  :::
  ```

  Etykieta `*…*` i lista usług są opcjonalne. Pierwszy samodzielny link to przycisk główny, drugi (opcjonalny) to link tekstowy ze strzałką. Błędy zapisu zgłaszaj jak w innych blokach (`fail(...)` w `rehype-bloki.mjs`).
- **Testy:** zaktualizuj przypadki `kafelek` w testach jawnego Markdownu i dopisz nowe: z etykietą i bez, z listą usług i bez, z jednym i dwoma linkami.
- **Dokumentacja:** wiersz `:::kafelek` w `dok/jawny-markdown.md`, ściągawka edytora (PDF jak w zleceniu 75), opis pola Treść w `.pages.yml` Web-Instytut, jeśli wymienia kafelek.
- **`:::linki` z trzema pozycjami:** w makiecie sekcja „Pracownie i sieć” ma trzy linki obok siebie. Jeśli `:::linki` da się łatwo nauczyć trzech kolumn przy dokładnie trzech pozycjach na szerokim ekranie, zrób to. Jeśli nie, zostaw dwie kolumny i napisz to w raporcie. Nie dodawaj osobnego bloku tylko dla tego.
- `skrypty/test-stanu-budowy.mjs` (`POSREDNIO`) i `skrypty/szerokosci/pomiar.cjs` (`instytut-infra-labgate`): adres `…/labgate/` zmień na `…/im-home/`, a nazwę wpisu na `instytut-infra-im-home`.

## B. Web-Instytut: strona działu (`src/content/strony/instytut/infrastruktura-informatyczna.md`, PL i `tresc_en`)
Kolejność sekcji jak w makiecie. Zachowaj nagłówek-komentarz „UKŁAD JAWNY”, pole `osoby_ze_spisu` i resztę frontmattera.
1. **Opis** (bez nagłówka):
   - PL: „Instytut ma własną sieć komputerową, pracownie i portal usług IM Home. Na tej stronie: którym kontem się logować, jak pracować zdalnie na komputerach z pracowni i gdzie zgłaszać problemy.”
   - EN: „The Institute runs its own computer network, computer labs and the IM Home service portal. This page explains which account to use, how to work remotely on the lab computers and where to report problems.”
2. **`:::kafelek` IM Home** — dokładnie jak w przykładzie z punktu A. EN: etykieta „Remote access and Institute services”, opis „One sign-in with your Institute account (plus an authenticator code) for all services:”, usługi „remote desktop in the labs”, „computing cluster”, „files on the cluster”, przycisk „Sign in: im-math.pl”, link „How it works”.
3. **`## Pracownie i sieć {#pracownie-i-sieć}`** (EN „Labs and network”), `:::linki` z trzema pozycjami:
   - Pracownie komputerowe — sale 410, 411, 416, 417 i 711, systemy operacyjne i oprogramowanie;
   - Wi-Fi (eduroam) — logowanie do sieci bezprzewodowej i konfiguracja urządzeń;
   - Dla pracowników i doktorantów — strony domowe WWW, VPN, konfiguracja sprzętu.
   Usuń dotychczasową sekcję „Dostęp i pracownie” z linkiem do LabGate.
4. **`## Które konto do czego {#konta}`** — tabela bez zmian poza pierwszym wierszem:
   - „Do czego”: „komputery w pracowniach (Linux i Windows) i portal IM Home: LabGate, Liczydło, FileBrowser”;
   - „Logowanie”: „login i hasło z sieci Instytutu; w IM Home dodatkowo kod z aplikacji uwierzytelniającej”;
   - EN odpowiednio.
5. **`## Licencje i zasady {#licencje-i-zasady}`** — bez zmian.
6. **`## Kontakt {#kontakt}`** na końcu: `::kontakt` (Dominik Burszowski ze spisu) i obok, w tym samym wyglądzie co blok kontaktu, pozycja „Zgłoszenia techniczne”:
   - adres admin@math.uni.wroc.pl;
   - zdanie „Konta, logowanie, awarie sprzętu i sieci, programy na zajęcia. Osobiście: pokój 402.”;
   - EN: „Technical requests”, „Accounts, sign-in, hardware and network failures, software for classes. In person: room 402.”
   W makiecie są to dwie kolumny obok siebie, na telefonie jedna pod drugą. Najlepiej bez nowego bloku, np. `::kontakt` i `:::kontakty` z jedną pozycją w jednej siatce. Jeśli to wymaga zmiany w Web-Core, zrób ją w części A.
   Usuń z góry strony dotychczasowe `::kontakt` i akapit „Sprawy techniczne…”.

## C. Web-Instytut: podstrona `im-home` zamiast `labgate`
- `git mv` z `infrastruktura-informatyczna/labgate.md` na `infrastruktura-informatyczna/im-home.md`. Tytuł: „IM Home — zdalny dostęp”, EN „IM Home — remote access”. `opis` i `opis_en` napisz od nowa.
- **Sekcje** (PL i EN), treść weź z dotychczasowej podstrony:
  - opis na górze: IM Home to portal usług Instytutu; jedno logowanie do LabGate, Liczydła i FileBrowsera; z komputerów Instytutu poza zajęciami korzysta się zdalnie przez IM Home;
  - `## Logowanie {#logowanie}`, w bloku `:::pary`: adres [im-math.pl](https://im-math.pl), konto (login i hasło z sieci Instytutu), drugi składnik (kod TOTP z aplikacji). Komentarz `DO POTWIERDZENIA` o aplikacji TOTP zostaje. **Bez** adresu labgate.im-math.pl;
  - `## Usługi {#usługi}`, `:::pary`: LabGate (zdalny pulpit komputerów w pracowniach, całą dobę), Liczydło (klaster obliczeniowy), FileBrowser (pliki w katalogu domowym na klastrze). Dodaj komentarz `<!-- DO POTWIERDZENIA: kto ma dostęp do Liczydła i FileBrowsera (wszyscy studenci czy tylko pracownicy i doktoranci). -->`;
  - `## Praca w LabGate {#sesja}`: punkty o plikach, klawiaturze i wylogowaniu oraz zdanie o monitorowaniu i regulaminie, bez zmian;
  - `## Konta w sieci Instytutu {#konta}` i `## Problemy z logowaniem {#problemy}`: bez zmian.
- **Linki do starej podstrony** zmień na `/instytut/infrastruktura-informatyczna/im-home`:
  - `pracownie.md`: „zdalny dostęp LabGate” → „zdalny dostęp przez IM Home”;
  - `dla-pracownikow.md`: sekcja „Dostęp zdalny” kieruje do IM Home, bez osobnego linku do LabGate;
  - EN w obu plikach.
- Na koniec `grep` po całym repozytorium: ani `infrastruktura-informatyczna/labgate`, ani `labgate.im-math.pl` nie mogą zostać.

## D. Web-Studia
- W `src/content/strony/studia/pierwszy-rok.md` (PL i EN) link `…/infrastruktura-informatyczna/labgate` zmień na `…/im-home`.
- Na koniec `grep` jak wyżej.

## Sprawdzenie przed pushem
- `npx astro check` (0 błędów), `npm run test:jawne`, testy Pythona, `skrypty/sprawdz_pola_cms.py`, `npm run build`.
- W całym `dist`: zero odnośników do `/infrastruktura-informatyczna/labgate` i do `labgate.im-math.pl`.
- Zrzuty (w katalogu tymczasowym, nie commituj) strony działu i `im-home`, PL i EN, komputer 1440 px i telefon 390 px, tryb jasny i ciemny. Porównaj stronę działu z makietą: kolejność sekcji, pasek IM Home z przyciskiem i linkiem, kontakt na dole w dwóch kolumnach.
- Porównaj HTML pozostałych stron przed i po. Różnice dopuszczalne tylko na stronach z `:::kafelek` (tylko ta) i, jeśli zmienisz `:::linki`, na stronach z dokładnie trzema linkami. Te wypisz w raporcie.

## Push (zgodnie ze sztuką)
- Kolejność: najpierw Web-Core (gałąź robocza scalona lokalnie do `main`), potem Web-Instytut, potem Web-Studia. Jedno repozytorium to osobny commit.
- Przed każdym pushem:
  - `git fetch`;
  - sprawdź zapisy redaktorów od bazy (`git log <baza>..origin/main`). Jeśli są, nanieś swoje zmiany na ich wersję;
  - potem `git pull --rebase`.
- Nigdy force-push ani `reset` na zdalnym `main`. Gałęzi roboczych nie wypychaj.
- Commity z dopiskiem `Co-Authored-By`, jak dotąd.
- Po pushu sprawdź na Podglądzie, że strona działu i `im-home` wyglądają jak na zrzutach.

## Dziennik i historia
- Wpis w `.przekazanie\dziennik.md` w formacie z `zasady.md`.
- To zlecenie zapisz jako `.przekazanie\zlecenia\76-infrastruktura-uklad-im-home.md` z „WYKONANE” w tytule. Zrób commit i push `.przekazanie`.
- Na koniec podaj mi: listę commitów (repozytorium + SHA), wyniki testów, odstępstwa od makiety i pytania.

## Uzupełnienie 1 (właściciel, 11.12.2026, po raporcie)
Na pytanie z raportu „Czy przyjęty zapis :::kafelek jest tym, o który chodziło w przykładzie?” właściciel odpowiedział: „Tak, zostaje”. Zapis z punktu A obowiązuje bez zmian.
