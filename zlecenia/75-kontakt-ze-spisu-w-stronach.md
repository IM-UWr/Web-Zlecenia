# Zlecenie 75: kontakt ze spisu pracowników w Stronach + porządki po Infrastrukturze informatycznej (11.12.2026) — WYKONANE

*Wykonał Claude Code 11.12.2026. Raport: wpis „75-kontakt-ze-spisu-w-stronach” w `dziennik.md`. Dwa uzupełnienia właściciela z tego samego dnia są na końcu pliku.*

Masz zgodę właściciela na push na `main` we wszystkich repozytoriach z tego zlecenia (to jest słowo „push”). Pushuj dopiero, gdy wszystkie testy przejdą.

## Kontekst: co zrobiono dziś w czacie claude.ai
- Web-Instytut 7df00c4 (PR #2) i 692f4b1: nowa redakcja działu `/instytut/infrastruktura-informatyczna`. Strona działu plus podstrony `labgate`, `pracownie`, `eduroam`, `dla-pracownikow`, `licencje`, `regulamin` (PL i EN). Usunięte stare podstrony (`siec-studencka`, `siec-bezprzewodowa`, `regulamin-sieci` itd.), bez przekierowań.
- Web-Studia 5acf205: `studia/pierwszy-rok.md` linkuje do `eduroam` i `labgate` zamiast starych adresów.
- Na stronie działu kontakt to dziś tekst z linkiem do `/pracownicy#zp-administracja`. Właściciel chce wybrać osobę ze spisu (Dominik Burszowski) tak, żeby jej dane aktualizowały się same.

## Krok 0: aktualna wersja (nowy folder „IM Strona”)
Pracujemy w nowym folderze `C:\Users\Szymek\Documents\GitHub\IM Strona\`. Nazwa ma spację, więc ścieżki zawsze bierz w cudzysłów.

1. Utwórz folder `C:\Users\Szymek\Documents\GitHub\IM Strona\`, jeśli go nie ma.
2. Sklonuj do niego pełnym klonem (bez `--depth`) każde repozytorium do folderu o jego nazwie:
   - `Web-Core`;
   - `Web-Zlecenia`, ale do folderu `Web-Core\.przekazanie`, tak jak opisuje CLAUDE.md w Web-Core;
   - `Web-Instytut`;
   - `Web-Nauka`;
   - każde inne repozytorium treści z `Web-Core\tresci.json`, które ma w `.pages.yml` jednocześnie kolekcje `strony` i `katalog-pracownikow`. Sprawdź to po sklonowaniu Web-Core.
   Polecenie: `git clone https://github.com/IM-UWr/<Repo>.git "C:\Users\Szymek\Documents\GitHub\IM Strona\<Repo>"`.
3. Jeśli któreś z tych repozytoriów jest już gdzie indziej na dysku (np. `Documents\GitHub\Web-Core`), nie ruszaj tamtej kopii i pracuj tylko w „IM Strona”. Jeśli stara kopia ma niewypchnięte commity albo niezacommitowane zmiany, napisz o tym w raporcie.
4. W każdym sklonowanym repozytorium sprawdź, czy jesteś na `main` i czy jest aktualne (`git pull --ff-only`).
5. Przeczytaj `.przekazanie\zlecenia\zasady.md` i `.przekazanie\zlecenia\42-osoby-z-listy-pracownikow.md` (wzór wyboru osób ze spisu i reguły dla osób, które odeszły). Ścieżka `C:\Users\Szymek\Documents\GitHub\Web-Core` w `zasady.md` jest nieaktualna. Obowiązuje folder „IM Strona”.
6. Web-Core: pracuj na lokalnej gałęzi `praca/75-kontakt-ze-spisu`. W repozytoriach treści wystarczą lokalne commity na `main`. Gałęzi roboczych nie wypychaj.
7. Zanotuj HEAD każdego repozytorium treści jako bazę (potrzebna do ochrony zmian redaktorów przed pushem).
8. W Web-Core zrób `npm ci`.
9. Do budowy testowej nałóż treści w samym Web-Core w „IM Strona”. To świeży klon bez lokalnych tekstów, więc zakaz z `zasady.md` (nadpisanie nakładki) tu nie dotyczy:
   `python skrypty/pobierz_tresci.py --zrodlo "Web-Instytut=C:\Users\Szymek\Documents\GitHub\IM Strona\Web-Instytut" --zrodlo "Web-Nauka=C:\Users\Szymek\Documents\GitHub\IM Strona\Web-Nauka"`
   Dodaj `--zrodlo` dla każdego innego zmienionego repozytorium; pozostałe skrypt pobierze z GitHuba. Po każdej zmianie w repozytorium treści uruchom to polecenie jeszcze raz, przed budową.

## A. Pole „Osoby ze spisu” i wstawka `::kontakt` w Stronach (Web-Core + CMS)
- **Schemat** (`src/content.config.ts`, kolekcja `strony`): opcjonalne pole `osoby_ze_spisu`, czyli lista ścieżek z katalogu `katalog-pracownikow`. Ten sam zapis co `sekretariat.osoby_ze_spisu` we władzach (`src/lib/widoki/wladze.ts`: `idZeSciezki`, `osobaPoId`, `aktywny`, `brakOsoby`). Użyj tych funkcji, nie pisz nowych.
- **Wstawka `::kontakt`** w jawnym Markdownie Stron (PL i `tresc_en`). W miejscu wstawki pokaż blok w wyglądzie `.kontakty`:
  - dla każdej wybranej osoby: funkcja ze spisu (`funkcja` / `funkcja_en`), imię i nazwisko, e-mail, telefon, pokój;
  - bez wstawki nic się nie dopisuje (jak `::opiekun`);
  - wstawka może wystąpić raz na stronę.
- **Osoby, które odeszły** (reguła ze zlecenia 42 dla funkcji bieżących):
  - osoba z `pracuje: false` albo pusta lista: na Podglądzie znacznik „nie przypisano osoby — uzupełnij w CMS”;
  - na stronie publicznej pozycja znika.
- **CMS:**
  - pole „Osoby ze spisu (kontakt)” dodaj w `.pages.yml` kolekcji `strony` każdego repozytorium treści, które ma kolekcję `katalog-pracownikow`; co najmniej w Web-Instytut i Web-Nauka;
  - typ `reference`, `multiple: true`, `value: "{path}"`, `label: "{etykieta}"`, opis taki jak w sekretariacie władz;
  - w opisie pola Treść dopisz `::kontakt`;
  - `skrypty/sprawdz_pola_cms.py` musi przejść.
- **Dokumentacja:** wiersz `::kontakt` w tabeli w `dok/jawny-markdown.md` i nowe pole w `.przekazanie\pola-do-cms.md`.
- **Testy:** dopisz przypadki do testów jawnego Markdownu (`npm run test:jawne`): wstawka z osobą, z osobą, która odeszła, i bez wstawki.

## B. Infrastruktura informatyczna (Web-Instytut)
- W `src/content/strony/instytut/infrastruktura-informatyczna.md` ustaw `osoby_ze_spisu` na Dominika Burszowskiego (plik katalogu `_cms/pracownicy/dominik-burszowski.yml`).
- Pierwszy akapit (PL i EN) zastąp wstawką `::kontakt` i zdaniem:
  - PL: „Sprawy techniczne można zgłaszać na adres [admin@math.uni.wroc.pl](mailto:admin@math.uni.wroc.pl) lub w pokoju 402.”
  - EN: „Technical matters: [admin@math.uni.wroc.pl](mailto:admin@math.uni.wroc.pl) or room 402.”
- Link do spisu pracowników usuń. Reszty strony nie zmieniaj.

## C. Porządki po dzisiejszej zmianie
- Web-Core: w `skrypty/test-stanu-budowy.mjs` (`POSREDNIO`) i `skrypty/szerokosci/pomiar.cjs` (`instytut-infra-siec`) zmień adres `/instytut/infrastruktura-informatyczna/siec-studencka/` na `/instytut/infrastruktura-informatyczna/labgate/`. Zmień też nazwę wpisu w `pomiar.cjs`, jeśli zależy od niej coś innego.
- Web-Instytut: usuń zdalną gałąź po PR #2: `git push origin --delete infrastruktura-informatyczna-redakcja`.

## Sprawdzenie przed pushem
- `npx astro check` (0 błędów), `npm run test:jawne`, testy Pythona, `npm run build`.
- Zrzuty `/instytut/infrastruktura-informatyczna/` i `/en/instytut/infrastruktura-informatyczna/` na komputerze (1280 px) i telefonie (390 px), w trybie jasnym i ciemnym. Blok kontaktu ma pokazywać aktualne dane ze spisu: funkcja „Laboratorium komputerowe”, Dominik Burszowski, e-mail, telefon, pokój 402. Zrzuty rób w katalogu tymczasowym (nie przechowujemy ich), a w raporcie opisz, co pokazały.
- Test znacznika: tymczasowo ustaw `pracuje: false` u tej osoby w nałożonej treści (nie commituj tego). Na Podglądzie ma być znacznik, w budowie publicznej bloku ma nie być. Potem przywróć treść poleceniem z kroku 0.9.
- Porównaj HTML pozostałych Stron przed i po. Różnice dopuszczalne tylko tam, gdzie jest wstawka.

## Push (zgodnie ze sztuką)
- Kolejność: najpierw Web-Core (gałąź robocza scalona lokalnie do `main`), potem repozytoria treści. Jedno repozytorium to osobny commit.
- Przed każdym pushem:
  - `git fetch`;
  - sprawdź zapisy redaktorów od bazy (`git log <baza>..origin/main`). Jeśli są, nanieś swoje zmiany na ich wersję (sekcja „Ochrona zmian redaktorów” w zleceniu 42);
  - potem `git pull --rebase`.
- Nigdy force-push, nigdy `reset` na zdalnym `main`.
- Commity z dopiskiem `Co-Authored-By`, jak dotąd.
- Po pushu sprawdź, że Podgląd się przebudował, a strona Infrastruktury informatycznej pokazuje blok kontaktu.

## Dziennik i historia
- W `.przekazanie\dziennik.md` dopisz dwa wpisy:
  1. dzisiejsza praca w czacie: commity Web-Instytut 7df00c4 i 692f4b1, Web-Studia 5acf205; decyzje: krótkie adresy, bez przekierowań, regulamin z paczki wdrożeniowej, Azure for Students;
  2. to zlecenie, w formacie z `zasady.md`.
- Zapisz to zlecenie jako `.przekazanie\zlecenia\75-kontakt-ze-spisu-w-stronach.md` z „WYKONANE” w tytule. Zrób commit i push `.przekazanie`.
- Na koniec podaj mi: listę commitów (repozytorium + SHA), wyniki testów, odstępstwa i pytania.

## Uzupełnienie 1 (właściciel, 11.12.2026, w trakcie pracy): porządki w gałęziach
- Web-Core: gałąź `linki/nowa-karta` jest już w `main` jako PR #12 (91f640e, squash). Zgodnie z konwencją archiwum zrób znacznik `archiwum/linki-nowa-karta` na jej ostatnim commicie (e1130cc), wypchnij znacznik i usuń gałąź.
- Nie ruszaj gałęzi `serwer` (Web-Core) ani `zbudowana` (Web-Podglad): są potrzebne.
- Gałęzi `dependabot/*` nie usuwaj ręcznie. Wypisz w raporcie otwarte PR-y Dependabota z krótką oceną (scalić / zamknąć), decyzja należy do mnie.
- Na koniec sprawdź `git ls-remote --heads` we wszystkich repozytoriach z `tresci.json` oraz w Web-Core, Web-Podglad i Web-Zlecenia. W raporcie ma być lista gałęzi poza `main`.

„I potem push”.

## Uzupełnienie 2 (właściciel, 11.12.2026, w trakcie pracy, z dwoma zrzutami ekranu)
„Dobra jeszcze 2 rzeczy. Tutaj Ten IM home bardziej wyróżnij i wyśrodkuj. Możesz zrobić ładniejszy, może kafelek. I dlaeczego piszemy 2 razy to samo drugi screen. Daj tylko 1. I potem push”

- Zrzut 1: akapit strony Infrastruktury informatycznej „Usługi Instytutu, w tym zdalny dostęp do pracowni, są dostępne przez portal usług IM Home: im-math.pl”.
- Zrzut 2: sekcja „Logowanie” na podstronie LabGate z wierszami „Portal IM Home — im-math.pl” i „LabGate bezpośrednio — labgate.im-math.pl”.

## Uzupełnienie 3 (właściciel, 11.12.2026, po raporcie)
Na pytanie z raportu „Dopisać ::kontakt i :::kafelek do ściągawki edytora i odświeżyć PDF?” właściciel odpowiedział: „Tak, dopisz”.
