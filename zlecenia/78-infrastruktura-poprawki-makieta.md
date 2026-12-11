# Zlecenie 78: Infrastruktura informatyczna — poprawki po makiecie: dłuższy opis, klikalna tabela kont z pytaniem, bez średników, bez podwójnych kresek (11.12.2026) — WYKONANE

*Wykonał Claude Code 11.12.2026, razem ze zleceniami 79 i 80 (decyzja właściciela: dokumentacja, zrzuty i push raz, po całości). Raport: wpis „78-infrastruktura-poprawki-makieta, 79-kafelki-nawigacja, 80-nawigacja-bez-nastepnej-i-powrotow” w `dziennik.md`.*

Masz zgodę właściciela na push na `main` w Web-Core i Web-Instytut (to jest słowo „push”). Pushuj dopiero, gdy wszystkie testy przejdą.

Zlecenia 76 i 77 są wykonane (Web-Instytut 0d91429, Web-Core 68595cc i 6458d8a). To zlecenie zawiera tylko decyzje podjęte później. Wzór: makieta https://claude.ai/artifact/KtTDqTued31YFG1mSfeCZq, plik `project/Main.dc.html`. Wszystkie teksty są niżej.

## Zasady właściciela (od teraz stałe)
- **Bez średników w tekstach strony** (PL i EN). Zamiast nich przecinek, kropka albo dwukropek. Dopisz tę zasadę do `.przekazanie\zlecenia\zasady.md`, w części o tekstach.
- **Pierwszy akapit strony bez wyróżnienia.** Opis na górze to zwykły akapit w wyglądzie z Web-Core. Nie dodawaj mu stylów.
- **Bez podwójnych kresek** (punkt A2).

## Krok 0
1. Folder `C:\Users\Szymek\Documents\GitHub\IM Strona\`: `Web-Core` (z `.przekazanie`) i `Web-Instytut`. W obu `main` i `git pull --ff-only`. Niezacommitowane zmiany albo lokalne commity: zatrzymaj się i zapytaj.
2. Przeczytaj `.przekazanie\zlecenia\zasady.md`. Web-Core: lokalna gałąź `praca/78-infrastruktura-poprawki`. Zanotuj HEAD Web-Instytut jako bazę.
3. Budowa testowa jak w zleceniu 76 (`pobierz_tresci.py` z `--zrodlo` dla Web-Instytut).

## A. Web-Core

### A1. `:::tabela` z klikalnymi wierszami i pytaniem na końcu
Rozszerz istniejący blok `:::tabela` (`rehype-bloki.mjs`, `kind === 'tabela'`) o opcję `:::tabela{klikalne}`. Inna nazwa jest dopuszczalna, jeśli lepiej pasuje do konwencji; opisz ją w raporcie.
- **Klikalne wiersze:**
  - gdy pierwsza komórka wiersza to jeden link, cały wiersz jest klikalny: link rozciągnięty na wiersz (`::after` z `inset: 0`), bez zagnieżdżonych linków;
  - po najechaniu wiersz delikatnie podświetla się tłem `#FAEFE1` (w trybie ciemnym odpowiednik), a nazwa w pierwszej kolumnie zmienia kolor na akcent działu;
  - nazwa w pierwszej kolumnie pogrubiona (600), w kolorze nagłówków; link zewnętrzny ma ↗;
  - pierwsza kolumna ma wcięcie ~12 px, żeby podświetlenie nie zaczynało się równo z tekstem;
  - fokus z klawiatury widoczny na całym wierszu.
- **Pytanie jako ostatni wiersz** (opcjonalne): po tabeli, w tym samym bloku, nagłówek `###` z odpowiedzią pod nim, tak jak w `:::pytania`. Pokaż go jako ostatni wiersz tabeli na całą szerokość (`colspan`):
  - zwijany (`details`/`summary`), w stylu nazw z pierwszej kolumny: ten sam rozmiar, pogrubienie (600) i kolor, strzałka w kolorze tekstu (`currentColor`), obraca się po rozwinięciu;
  - po najechaniu to samo podświetlenie co pozostałe wiersze, a tekst pytania w kolorze akcentu;
  - odpowiedź zwykłym tekstem (400), lista z punktorami jak w treści;
  - **bez dolnej kreski**: pod tabelą zostaje tylko kreska oddzielająca sekcje. Kreska między ostatnim wierszem z kontem a pytaniem zostaje, jak między innymi wierszami.
- Na telefonie tabela przewija się poziomo jak dziś, a wiersz z pytaniem zawija tekst.
- Błędy zapisu (np. więcej niż jedno pytanie, pytanie bez tabeli) zgłaszaj przez `fail(...)`.

### A2. Bez podwójnych kresek (cała strona)
Gdy blok z własną dolną linią (`:::pytania`, tabela, inne) stoi na końcu sekcji, tuż przed kreską oddzielającą sekcje, jego dolna linia znika. Rolę zamknięcia przejmuje kreska sekcji. Właściciel widzi ten problem przy seminariach.
- Znajdź wszystkie takie miejsca w całym `dist` i wypisz je w raporcie.
- Zrób zrzuty przed i po, co najmniej dla seminarium i dla Infrastruktury.

### A3. Testy i dokumentacja
- Testy jawnego Markdownu: `:::tabela{klikalne}` z linkami i bez, z pytaniem i bez, błędny zapis; przypadek z A2.
- `dok/jawny-markdown.md` (wiersz `:::tabela` i zasada z A2), ściągawka edytora (PDF jak w zleceniu 75), opis pola Treść w `.pages.yml`, jeśli wymienia tabelę.

## B. Web-Instytut

### B1. Strona działu (`src/content/strony/instytut/infrastruktura-informatyczna.md`, PL i `tresc_en`)
1. **Opis na górze:** zastąp obecny akapit „Instytut ma własną sieć komputerową, pracownie i portal usług IM Home. Na tej stronie: …”.
   - PL: „Instytut Matematyczny ma własną sieć komputerową, pracownie komputerowe w salach 410, 411, 416, 417 i 711 oraz portal usług IM Home. Aktywni studenci i pracownicy dostają konto w sieci Instytutu: logują się nim na komputerach w pracowniach i w IM Home, przez który z komputerów Instytutu można korzystać zdalnie, w przeglądarce, o każdej porze. Obok niego działają konta Microsoft 365 (konto UWr: eduroam, pakiet Office) i Google (adres @math.uni.wroc.pl: Gmail, Drive, strony domowe). Na tej stronie: którym kontem logować się do której usługi, jak pracować zdalnie, jak połączyć się z Wi-Fi i gdzie zgłaszać problemy.”
   - EN: „The Mathematical Institute runs its own computer network, computer labs in rooms 410, 411, 416, 417 and 711, and the IM Home service portal. Active students and staff get an Institute network account. They use it to sign in on the lab computers and in IM Home, which gives remote access to the Institute computers in a web browser at any time. Alongside it there are Microsoft 365 accounts (University of Wrocław account: eduroam, Office) and Google accounts (@math.uni.wroc.pl address: Gmail, Drive, personal web pages). This page explains which account to use for which service, how to work remotely, how to connect to Wi-Fi and where to report problems.”
2. **`## Które konto do czego {#konta}`:** zamień zwykłą tabelę na `:::tabela{klikalne}`:

   | Konto | Do czego | Logowanie |
   | --- | --- | --- |
   | [Konto w sieci Instytutu](https://im-math.pl) | komputery w pracowniach i portal IM Home (LabGate, Liczydło, FileBrowser) | login i hasło z sieci Instytutu, a w IM Home dodatkowo kod z aplikacji |
   | [Konto uczelniane UWr (Microsoft 365)](https://www.microsoft365.com) | eduroam, Microsoft 365, Azure for Students | `numer_indeksu@uwr.edu.pl` (studenci), `imie.nazwisko@uwr.edu.pl` (pracownicy) |
   | [Konto `@math.uni.wroc.pl` (Google)](https://accounts.google.com) | Gmail, Google Drive, strony domowe (pracownicy i doktoranci) | adres `@math.uni.wroc.pl` |

   „Do czego” ma się mieścić w dwóch liniach na komputerze. Link w wierszu Google to celowo ogólna strona logowania Google, nie Gmail.

   Pytanie na końcu: `### Masz w przeglądarce prywatne konto Google albo Microsoft?`, a pod nim:
   - „Linki z tabeli otwierają konto, na które przeglądarka jest już zalogowana, czyli czasem prywatne. Konto Instytutu lub uczelni można dodać obok prywatnego:”
   - lista:
     - „**Google:** kliknąć zdjęcie profilowe lub inicjał w prawym górnym rogu, wybrać „Dodaj konto” i zalogować się adresem `@math.uni.wroc.pl`.”
     - „**Microsoft 365:** kliknąć zdjęcie profilowe lub inicjały w prawym górnym rogu i zalogować się na drugie konto adresem `@uwr.edu.pl`.”
   - „Między kontami przełącza się w tym samym menu.”

   EN:
   - tabela: „Institute network account” | „lab computers and the IM Home portal (LabGate, Liczydło, FileBrowser)” | „Institute network login and password, plus an authenticator code in IM Home”; „University of Wrocław account (Microsoft 365)” | „eduroam, Microsoft 365, Azure for Students” | „`student_ID_number@uwr.edu.pl` (students), `firstname.lastname@uwr.edu.pl` (staff)”; „`@math.uni.wroc.pl` account (Google)” | „Gmail, Google Drive, personal web pages (staff and PhD students)” | „your `@math.uni.wroc.pl` address”, z tymi samymi linkami;
   - pytanie: „Signed in to a personal Google or Microsoft account in your browser?”;
   - odpowiedź: „The links in the table open the account your browser is already signed in to, which may be a personal one. You can add your Institute or University account next to it:” / „**Google:** click your profile picture or initial in the top right corner, choose “Add account” and sign in with your `@math.uni.wroc.pl` address.” / „**Microsoft 365:** click your profile picture or initials in the top right corner and sign in to a second account with your `@uwr.edu.pl` address.” / „You switch between accounts in the same menu.”
   - Nad blokiem dodaj komentarz dla redaktora: jak działa `:::tabela{klikalne}` i pytanie `###`.
3. Reszta strony bez zmian.

### B2. Bez średników (wszystkie strony Infrastruktury, PL i EN)
- `regulamin.md` (9 średników):
  - punkty 1–2 podstaw prawnych kończą się przecinkiem zamiast średnika;
  - pkt 4 postanowień ogólnych: „…zapisani na te zajęcia. Inne osoby tylko za zgodą prowadzącego.”;
  - w EN podobnie, także pkt 3 i 4: kropka zamiast średnika.
  Treść regulaminu bez zmian, tylko interpunkcja.
- Na koniec `grep` po `src/content/strony/instytut/infrastruktura-informatyczna*`: w widocznym tekście nie może zostać żaden średnik. Komentarze HTML i kod się nie liczą.

## Sprawdzenie przed pushem
- `npx astro check` (0 błędów), `npm run test:jawne`, testy Pythona, `skrypty/sprawdz_pola_cms.py`, `npm run build`.
- **Zrzuty** (katalog tymczasowy, bez commitowania), komputer 1440 px i telefon 390 px, tryb jasny i ciemny:
  - strona działu PL i EN: najechanie na wiersz tabeli, zwinięte i rozwinięte pytanie, opis na górze w zwykłym rozmiarze;
  - miejsca z A2 przed i po.
- Klawiatura: Tab przechodzi przez trzy wiersze i pytanie, Enter otwiera link albo rozwija pytanie.
- Porównaj HTML pozostałych stron przed i po. Różnice dopuszczalne tylko z powodu A1 i A2. Wypisz je w raporcie.

## Push (zgodnie ze sztuką)
- Kolejność: Web-Core (gałąź robocza scalona lokalnie do `main`), potem Web-Instytut.
- Przed każdym pushem: `git fetch`, sprawdź zapisy redaktorów od bazy, potem `git pull --rebase`. Nigdy force-push. Gałęzi roboczych nie wypychaj.
- Commity z dopiskiem `Co-Authored-By`, jak dotąd.
- Po pushu sprawdź stronę działu i miejsca z A2 na Podglądzie.

## Dziennik
- Wpis w `.przekazanie\dziennik.md`. Zlecenie zapisz jako `.przekazanie\zlecenia\78-infrastruktura-poprawki-makieta.md` z „WYKONANE” w tytule. Commit i push `.przekazanie`.
- Na koniec podaj mi: listę commitów (repozytorium + SHA), wyniki testów, listę miejsc z A2, odstępstwa od makiety i pytania.
