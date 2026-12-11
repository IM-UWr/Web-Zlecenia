# Zlecenie 82: strona „Kontakt i dojazd” w Instytucie (11.12.2026) — WYKONANE

*Wykonał Claude Code 11.12.2026. Raport: wpis „82-kontakt-i-dojazd” w `dziennik.md`. Web-Core 91d0f44c, Web-Ustawienia 860473f, Web-Pracownicy 1d7475a (po rebase na zapis redaktora), Web-Instytut 9a26848. Do uzupełnienia w CMS: godziny trzech sekretariatów i pokój Sekretariatu Instytutu.*

Masz zgodę właściciela na push na `main` w Web-Core i w repozytoriach treści z tego zlecenia (to jest słowo „push”). Pushuj dopiero, gdy wszystkie testy przejdą.

## Decyzje właściciela (11.12.2026, makieta w czacie claude.ai)
1. Strona `/instytut/kontakt` ma tytuł **„Kontakt i dojazd”** (EN „Contact and directions”). Hasło w banerze zostaje: „pl. Grunwaldzki 2, Wrocław”.
2. Na górze treści, **bez nagłówka sekcji**, stoi ten sam blok co „Kontakt i dojazd” na stronie `/instytut`. Po lewej nazwa Instytutu i wiersze Adres, Telefon, E-mail (oraz Godziny, gdy są). Po prawej pole mapy Google ładowanej po kliknięciu. Link „Pokaż na mapie ↗” stoi pod mapą, wyrównany do prawej. Linku „Wszystkie dane kontaktowe” tu nie ma, bo to ta sama strona.
3. Sekcja **„Sekretariaty, dziekanat i laboratorium”** ma karty w kolejności: Dziekanat WMI, Sekretariat Instytutu, Sekretariat dydaktyczny, Sekretariat szkoły doktorskiej, Laboratorium komputerowe.
4. Osoby w kartach pochodzą ze spisu pracowników, więc ich e-mail, telefon i pokój zmieniają się same.
5. **Brakujące dane:** na Podglądzie stoi pomarańczowy znacznik „DO UZUPEŁNIENIA”, a na stronie publicznej cały wiersz znika. To ta sama reguła co przy `::kontakt` (zlecenie 75).
6. Na końcu są sekcje „Dane formalne” (NIP i REGON Uniwersytetu) i „Instytut w sieci” (Facebook, YouTube, IM Home).
7. Ze strony znika „Zobacz też”. Nie powstają sekcje „Kto w jakiej sprawie” ani „Jak dojechać”.
8. „Kolegium Doktorskie Matematyki” to oficjalna nazwa jednostki Szkoły Doktorskiej UWr, a nie zgromadzenie. Karta Ewy Lamch ma więc tytuł „Sekretariat szkoły doktorskiej”, a nazwa kolegium jest jej etykietą.

## Krok 0
1. Folder „IM Strona” (ścieżka z `zasady.md`): `Web-Core` (z `.przekazanie`), `main`, `git pull --ff-only`. `git -C .przekazanie pull --ff-only`. Niezacommitowane zmiany albo lokalne commity: zatrzymaj się i zapytaj.
2. Repozytoria treści: Web-Instytut, Web-Pracownicy i Web-Ustawienia. Jeśli któregoś nie ma w „IM Strona”, sklonuj je pełnym klonem. W każdym: `main`, `git pull --ff-only`, zanotuj HEAD jako bazę.
3. Web-Core: lokalna gałąź `praca/82-kontakt-i-dojazd`. Budowa testowa jak zwykle (`pobierz_tresci.py` z `--zrodlo` dla trzech zmienionych repozytoriów).
4. Zapisz to zlecenie jako `.przekazanie\zlecenia\82-kontakt-i-dojazd.md`, commit i push w `.przekazanie`.

## A. Wstawka `::kontakt-instytutu` (Web-Core)
- Nowa wstawka w jawnym Markdownie zwykłych Stron (Treść i Treść EN). Może wystąpić raz na stronę. Rysuje komponent `src/components/zal/dzial/Kontakt.astro` z tymi samymi danymi co na `/instytut`: `ustawienia.kontakt`, `kontakt_godziny` działu, `mapa` i `mapaEmbed`.
- Liczenie `mapa` i `mapaEmbed` (dziś w `src/lib/widoki/dzialInstytut.ts`) przenieś do jednej wspólnej funkcji, żeby obie strony miały te same adresy Google Maps.
- Komponent dostaje tryb strony kontaktu (np. prop `naStronieKontaktu`):
  - bez wiersza z nagłówkiem „Kontakt i dojazd” i bez linku „Wszystkie dane kontaktowe”,
  - link „Pokaż na mapie ↗” pod polem mapy, wyrównany do prawej, w kolorze akcentu działu,
  - reszta wyglądu bez zmian: dwie kolumny, nazwa w Brygadzie 22 px, wiersze `dt`/`dd` z kreską, pole mapy 250 px z przyciskiem „Pokaż mapę Google”, zgoda pod tym samym kluczem `mapa-google`.
- **Telefon (≤ 760 px):** na `/instytut` blok jest dziś ukryty. Na stronie kontaktu dane muszą być widoczne: najpierw nazwa i wiersze, pod nimi link „Pokaż na mapie ↗”. Pole mapy na telefonie może zostać ukryte jak dziś. Tryb ciemny jak w reszcie treści.
- **Drugi numer Instytutu:** w Web-Ustawienia, w obiekcie `kontakt`, opcjonalne pole `telefon_2` = „+48 71 328 07 17”. Komponent pokazuje je pod `telefon` w tym samym wierszu Telefon, na obu stronach. Pole w `.pages.yml` Web-Ustawienia i w `.przekazanie\pola-do-cms.md`.
- Na `/instytut` poza drugim numerem nic się nie zmienia. Porównaj HTML przed i po.

## B. Karty kontaktu z osobami ze spisu: `:::kontakty{szerokie}` (Web-Core)
Rozszerz blok `:::kontakty` o wariant `{szerokie}` i o dwie rzeczy w pozycji: osoby ze spisu i pary. Dotychczasowe bloki `:::kontakty` (bez wariantu) mają się renderować identycznie, łącznie z siatką przy `::kontakt` z zlecenia 76. Sprawdź HTML stron: `isim`, `matematyka`, `siad`, `szkola-doktorska`, `infrastruktura-informatyczna`.

Zapis jednej pozycji (pełna treść strony jest w punkcie D):

```
- *Etykieta* **Tytuł karty**

  ze spisu: Imię Nazwisko, Imię Nazwisko

  - **sprawy:** …
  - **godziny:**

  [Link →](/adres)
```

- **`ze spisu:`** to linia z imionami i nazwiskami osób wybranych w polu strony „Osoby ze spisu (kontakt)” (`osoby_ze_spisu`). Dopasowanie po imieniu i nazwisku z katalogu (`etykieta` / `imie_nazwisko`). To słowo kluczowe jest takie samo w Treści i w Treści EN. Dla każdej osoby rysuj: imię i nazwisko (Manrope 15 px, 600, kolor tekstu), pod nim e-mail jako link i „tel. …” ze spisu.
- **Osoba nie z pola, której nie ma w spisie albo z `pracuje: false`:** reguła z `::kontakt`. Na Podglądzie stoi znacznik „nie przypisano osoby — uzupełnij w CMS” i wiersz w plakietce stanu budowy. Na stronie publicznej osoba znika, a karta zostaje, jeśli ma inne dane.
- **Pary** `- **etykieta:** treść` w pozycji: dwie kolumny (etykieta 70 px, szara, 600, treść obok), 15 px, odstęp 4 px, bez kresek. Na telefonie bez zmian, bo mieszczą się w kolumnie.
- **Pokój:** gdy karta ma osoby ze spisu i redaktor nie wpisał pary `pokój`, pierwszy wiersz par to „pokój” ze spisu:
  - wszystkie osoby karty mają ten sam pokój: jeden wiersz,
  - różne pokoje: pokój przy każdej osobie, pod telefonem,
  - żadna nie ma pokoju: wiersz „pokój” z pustą treścią (reguła pustej pary niżej).
  - Karta bez osób ze spisu nie dostaje wiersza „pokój”.
- **Pusta para** (`- **godziny:**` bez treści), także w `:::pary`:
  - Podgląd: w miejscu treści znacznik „DO UZUPEŁNIENIA” / „TO BE COMPLETED” (tło `#FBE7C6`, kolor `#6B4300`, 13.5 px, odstęp 1 px 6 px) i wiersz w plakietce stanu budowy,
  - strona publiczna: cały wiersz znika.
  - W całym `dist` budowy publicznej ma być zero „DO UZUPEŁNIENIA” i „TO BE COMPLETED”.
- **Ostatnia linia z samym linkiem** to link akcji (`.akcja`), jak dziś.
- **Wygląd wariantu `{szerokie}`:** dwie kolumny przy kolumnie treści 948 px (`repeat(auto-fit, minmax(400px, 1fr))`), odstęp 40 px w obu kierunkach. Każda karta ma kreskę 2 px u góry i 16 px odstępu nad etykietą. Etykieta 13 px, 700, w kolorze akcentu działu. Tytuł w Brygadzie 21 px, 500, odstęp 4 px nad i 10 px pod. Na telefonie jedna kolumna, odstęp 20 px między kartami. Nieparzysta liczba kart zostawia puste miejsce po prawej, tak ma być.
- Jeśli któregoś zapisu nie da się czysto obsłużyć w parserze, zaproponuj najbliższy i opisz go w dzienniku. Nie zmieniaj przy tym działania istniejących bloków.

## C. Wstawka `::w-sieci` (Web-Core)
- Linki z Web-Ustawienia: `facebook` („Facebook ↗”), `youtube` („YouTube ↗”), `portal` („{etykieta}: {opis} ↗”, czyli „IM Home: portal usług ↗”, EN „IM Home: Institute services portal ↗”). Linki otwierają się w nowej karcie.
- Facebook i YouTube z ikoną 20 px (SVG obrysowy, `currentColor`). Linki w jednym wierszu z zawijaniem, odstęp 12 px 28 px, 16 px, 600, kolor akcentu działu, wysokość co najmniej 44 px.
- Brak pola w ustawieniach: ten link się nie pokazuje. Raz na stronę, tylko zwykłe Strony.

## D. Treść strony (Web-Instytut, `src/content/strony/instytut/kontakt.md`)
Front matter: zmień `tytul`, `opis`, `tytul_en`, `opis_en`, dodaj `osoby_ze_spisu`. Pola `haslo`, `haslo_en`, `opublikowany`, `pasek_boczny`, `format_tresci` zostają.

```
tytul: "Kontakt i dojazd"
opis: "Adres i mapa Instytutu Matematycznego, dziekanat, sekretariaty, laboratorium komputerowe i dane formalne Uniwersytetu."
tytul_en: "Contact and directions"
opis_en: "Address and map of the Mathematical Institute, the Faculty Office, the Institute offices, the computer laboratory and the University's formal details."
osoby_ze_spisu:
  - "_cms/pracownicy/ilona-ciechanowska.yml"
  - "_cms/pracownicy/alicja-dabrowa-ferfecka.yml"
  - "_cms/pracownicy/justyna-jedrzejewska-idczak.yml"
  - "_cms/pracownicy/ewa-lamch.yml"
  - "_cms/pracownicy/dominik-burszowski.yml"
```

Treść PL (pod komentarzem UKŁAD JAWNY dodaj komentarze dla redaktora przy wstawkach i bloku, w stylu istniejących):

```
::kontakt-instytutu

## Sekretariaty, dziekanat i laboratorium {#sekretariaty}

:::kontakty{szerokie}

- *Wydział Matematyki i Informatyki* **Dziekanat WMI**

  - **adres:** ul. Joliot-Curie 15, 50-383 Wrocław (budynek Instytutu Informatyki)
  - **tel.:** +48 71 375 7890, +48 71 375 7895
  - **e-mail:** [dziekanat.wmi@uwr.edu.pl](mailto:dziekanat.wmi@uwr.edu.pl)
  - **godziny:** pon.–czw. 11:00–14:00, w piątki nieczynny

  [Otwórz na mapie ↗](https://www.google.com/maps/search/?api=1&query=Wydzia%C5%82%20Matematyki%20i%20Informatyki%20Uniwersytetu%20Wroc%C5%82awskiego%2C%20ul.%20Joliot-Curie%2015%2C%2050-383%20Wroc%C5%82aw)

- *Sekretariat* **Sekretariat Instytutu**

  ze spisu: Ilona Ciechanowska, Alicja Dąbrowa-Ferfecka

  - **godziny:**

- *Studia* **Sekretariat dydaktyczny**

  ze spisu: Justyna Jędrzejewska-Idczak

  - **sprawy:** zapisy i wypisy z zajęć, plan zajęć, deklaracje specjalności i promotora
  - **godziny:**

- *Kolegium Doktorskie Matematyki* **Sekretariat szkoły doktorskiej**

  ze spisu: Ewa Lamch

  - **sprawy:** sprawy formalne doktorantów, rekrutacja do szkoły doktorskiej, studia podyplomowe
  - **godziny:**

  [Szkoła doktorska →](/studia/szkola-doktorska)

- *Infrastruktura informatyczna* **Laboratorium komputerowe**

  ze spisu: Dominik Burszowski

  - **zgłoszenia:** [admin@math.uni.wroc.pl](mailto:admin@math.uni.wroc.pl)
  - **sprawy:** konta, logowanie, sieć, pracownie, programy na zajęcia

  [Infrastruktura informatyczna →](/instytut/infrastruktura-informatyczna)

:::

## Dane formalne {#dane-formalne}

:::pary

- **Uczelnia:** Uniwersytet Wrocławski
- **Adres:** pl. Uniwersytecki 1, 50-137 Wrocław
- **NIP:** 896-000-54-08
- **REGON:** 000001301

:::

## Instytut w sieci {#w-sieci}

::w-sieci
```

Treść EN (`tresc_en`), ta sama budowa:
- nagłówki: „Offices and laboratory”, „Formal details”, „The Institute online” (te same `{#id}`),
- karty (etykieta, tytuł):
  - „Faculty of Mathematics and Computer Science”, „Faculty Office (Dziekanat)”: address „ul. Joliot-Curie 15, 50-383 Wrocław (Institute of Computer Science building)”, phone, e-mail, hours „Mon–Thu 11:00–14:00, closed on Fridays”, link „Open in maps ↗” (ten sam adres),
  - „Office”, „Institute Office”: `ze spisu:` jak w PL, hours puste,
  - „Studies”, „Teaching Office”: matters „course registration and withdrawal, timetable, choice of specialisation and supervisor”, hours puste,
  - „Doctoral College of Mathematics”, „Doctoral School Office”: matters „formal matters of doctoral students, doctoral school admissions, postgraduate studies”, hours puste, link „Doctoral school →”,
  - „IT infrastructure”, „Computer laboratory”: requests `admin@math.uni.wroc.pl`, matters „accounts, sign-in, network, computer labs, software for classes”, link „IT infrastructure →”,
- dane formalne: University „University of Wrocław”, Address, NIP, REGON (bez zmian w liczbach).

Sekcję „Zobacz też” usuń w PL i EN. Sprawdź w repozytoriach z `tresci.json` (`git grep`), czy ktoś linkuje do `/instytut/kontakt#instytut-matematyczny` albo `#dziekanat-wydziału-matematyki-i-informatyki`. Jeśli tak, zmień te linki na `/instytut/kontakt` albo `#sekretariaty`.

## E. Spis pracowników (Web-Pracownicy)
- Ewa Lamch: dopisz `pokoj: "303"`. Źródło: Web-Studia, `strony/studia/szkola-doktorska/rekrutacja.md` (sekretarz Szkoły Doktorskiej w Instytucie, pokój 303).
- Innych osób nie zmieniaj. Ilona Ciechanowska i Alicja Dąbrowa-Ferfecka nie mają pokoju w spisie. To ma dać znacznik na Podglądzie, nie zgaduj numeru.

## F. Dokumentacja
- `dok/jawny-markdown.md`: wiersze `::kontakt-instytutu` i `::w-sieci`, opis `:::kontakty{szerokie}` (`ze spisu:`, pary, pokój ze spisu, pusta para i znacznik). Ściągawka edytora i opisy pól Treść w `.pages.yml` (tam, gdzie wymieniają wstawki).
- `.przekazanie\pola-do-cms.md`: `telefon_2` w Web-Ustawienia.

## Sprawdzenie przed pushem
- `npx astro check` (0 błędów), `npm run test:jawne`, testy Pythona, `skrypty/sprawdz_pola_cms.py` w zmienionych repozytoriach, `npm run build`, `node skrypty/sprawdz-uklad-podstron.mjs`.
- Nowe przypadki w `test:jawne`:
  - karta z jedną osobą, z dwiema i z osobą, która odeszła,
  - pokój wspólny, różny i brak,
  - pusta para na Podglądzie i w budowie publicznej,
  - `::kontakt-instytutu` i `::w-sieci`, także bez pól w ustawieniach.
- Zrzuty `/instytut/kontakt/` i `/en/instytut/kontakt/`: komputer 1280 px i telefon 390 px, na telefonie w trybie jasnym i ciemnym. Raz z Podglądu (znaczniki widoczne), raz z budowy publicznej (bez pustych wierszy). Kolejność kart jak w decyzji 3.
- Na Podglądzie oczekiwane znaczniki „DO UZUPEŁNIENIA”: Sekretariat Instytutu (pokój, godziny), Sekretariat dydaktyczny (godziny), Sekretariat szkoły doktorskiej (godziny).
- HTML `/instytut` przed i po: jedyna różnica to drugi numer telefonu. HTML stron z dawnymi `:::kontakty` bez zmian.
- Bez średników w nowych tekstach PL i EN.

## Push (zgodnie ze sztuką)
- Kolejność: najpierw Web-Core (gałąź robocza scalona lokalnie do `main`), potem Web-Ustawienia, Web-Pracownicy i Web-Instytut. Jedno repozytorium to osobny commit.
- Przed każdym pushem: `git fetch`, zapisy redaktorów od bazy (`git log <baza>..origin/main`). Jeśli są, nanieś swoje zmiany na ich wersję (zlecenie 42, „Ochrona zmian redaktorów”), potem `git pull --rebase`.
- Nigdy force-push, nigdy `reset` na zdalnym `main`. Gałęzi roboczych nie wypychaj. Commity z dopiskiem `Co-Authored-By`, jak dotąd.
- Po pushu sprawdź, że Podgląd się przebudował i strona „Kontakt i dojazd” wygląda jak na zrzutach.

## Dziennik
Wpis w `.przekazanie\dziennik.md` w formacie z `zasady.md`. W tytule zlecenia w `.przekazanie\zlecenia\82-kontakt-i-dojazd.md` dopisz „— WYKONANE” i krótką notkę, jak w poprzednich zleceniach. Commit i push w `.przekazanie`.
