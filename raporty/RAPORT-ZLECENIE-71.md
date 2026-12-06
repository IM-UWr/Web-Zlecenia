# Raport — zlecenie 71: Pages CMS 3.0, przegląd i naprawa konfiguracji formularzy

Data: 5.12.2026. Pracowałem na świeżych klonach `main` wszystkich 22 repozytoriów z `.pages.yml`: 17 z `tresci.json` i 5 dawnych `Web-Spec-*`. Innych repozytoriów z `.pages.yml` w organizacji IM-UWr nie ma. Klony leżały w katalogu roboczym poza Web-Core. Budowy kontrolne robiłem w osobnym worktree Web-Core (`origin/main`), bo w głównym folderze są niezatwierdzone zmiany innej sesji.

Kod Pages CMS: `hunvreus/pagescms`, znacznik `3.0.1` i gałąź `main`. Oba wskazują dziś ten sam commit `ece5549` (2.12.2026), więc wyniki dla obu wersji są identyczne. Punkt C (tabela ustawień) zrobił agent pomocniczy: czytał kod 2.1.8 i 3.0.1 i robił próby w vitest na kodzie 3.0.1. Jedno sporne miejsce (sortowanie list w 2.x) sprawdziłem sam w kodzie 2.1.8.

Push na `main` trzech repozytoriów treści zrobiłem na podstawie zgody właściciela z 5.12 („wypychaj sam, gdy dane zlecenie spełnia swoje kryteria odbioru”). Przed pushem: `pull --rebase` (na GitHubie nie było nowych commitów), zwykły commit, bez force-push.

## Krótko
- **Przyczyna „Configuration: Invalid”.** 7 list miało `view.sort` zapisane jako tekst: Web-Instytut 4, Web-Nauka 2, Web-Pracownicy 1. W 3.0 to błąd typu, który unieważnia cały plik. Do tego w Web-Nauka dwa razy `view.order` i rozbita etykieta pola `uwagi` (oba tylko ostrzeżenia). Pozostałe 19 plików przechodzi walidator bez błędów i ostrzeżeń. Lista czatu (10 miejsc) zgadza się z wynikiem walidatora.
- **Poprawione i wypchnięte** po jednym commicie na repozytorium, zmieniony tylko `.pages.yml`: Web-Instytut `fe99595`, Web-Nauka `20fb715`, Web-Pracownicy `28ac70c`.
- **Walidator po poprawkach** (3.0.1 i `main`): 22 pliki, 0 błędów, 0 ostrzeżeń.
- **Porównanie znaczeniowe** starego i nowego `.pages.yml`: 3 różnice, wszystkie zamierzone (lista w F2).
- **Web-Core:**
  - `sprawdz_pola_cms.py`: 0 problemów przed i po, wynik identyczny;
  - budowa Podglądu przed i po: `dist` identyczny (7737 plików) poza znacznikami czasu.
- **Zapis wpisu bez zmian w 3.0** (3502 pliki): dane zmieniają się tylko tak, że strona czyta je tak samo, z jednym wyjątkiem. Zapis formularza „Menu” w Web-Ustawienia usuwa pustą listę `linki: []` z grupy „Studia”, a wtedy budowa strony się wywraca. Według kodu 2.1.8 wersja 2 robiła to samo, więc to nie nowość 3.0, ale do naprawy (pytanie 1).
- **Zapis zablokowany przez 3.0** w 188 plikach, bo 3.0 sprawdza to, czego 2.x nie sprawdzał:
  - 50 obron i 3 nagrody: plik spoza biblioteki mediów;
  - 5 aktualności: załącznik spoza biblioteki mediów;
  - 130 referatów: data bez godziny.

  Redaktor zobaczy błąd, nic nie zginie po cichu (pytania 3–5).
- **`settings.content.merge` nie włączam.** Bez niego dane zmieniają się tylko w sposób równoważny dla strony (wyjątek: Menu). Z nim zapis dopisuje puste pola: 1781 plików z różnicami zamiast 628.
- **Sortowanie list** zrobiłem dokładnie według punktu E (`sort: [X]` + `default`). W 3.0 `sort` to jednak lista kolumn, po których redaktor może sortować kliknięciem. W 2.x `sort` nie był w ogóle czytany i sortować można było po każdej kolumnie. Kierunek domyślny jest taki, jak zapisany w konfiguracji, ale część list ma inną kolejność niż faktycznie w 2.x (tabela w E). Pytanie 2.

## Wypchnięte commity
| Repozytorium | `main` przed | Commit (push 5.12) | Zmiana |
|---|---|---|---|
| [Web-Instytut](https://github.com/IM-UWr/Web-Instytut/commit/fe995955b451745aab98e70ca03a9fa56dcaf6df) | `1dd5806cf792` | `fe995955b451745aab98e70ca03a9fa56dcaf6df` | Zakłady, Sylwetki, Nagrody, Historie: `sort: [X]` + `default` (asc); w Zakładach kolumna `kolejnosc` dopisana do `view.fields` |
| [Web-Nauka](https://github.com/IM-UWr/Web-Nauka/commit/20fb7158d2e114c12ec96c3070808750576dc6d9) | `c7c9f11031a1` | `20fb7158d2e114c12ec96c3070808750576dc6d9` | Granty, Publikacje — wykazy: `sort: [X]` + `default` (desc), usunięte `order`; etykieta `uwagi` w jednej linii |
| [Web-Pracownicy](https://github.com/IM-UWr/Web-Pracownicy/commit/28ac70c74c51a4ebeb583b798406ad89bd52f9a6) | `e351412b1936` | `28ac70c74c51a4ebeb583b798406ad89bd52f9a6` | Pracownicy: `sort: [imie_nazwisko]` + `default` (asc) |

Komentarze `#` w plikach zostały. Wcięcia i kolejność kluczy są bez zmian. Żaden komentarz nie opisywał zmienianego ustawienia.

## Jak uruchomiłem walidator (do alarmu w zleceniu 72)
1. `git clone https://github.com/hunvreus/pagescms.git` i `git checkout 3.0.1` (drugi klon na `main`).
2. `npx -y pnpm@10.17.1 install --frozen-lockfile --ignore-scripts`. pnpm nie był zainstalowany; wersja jest z pola `packageManager`, a Node musi być ≥ 22.19.
3. Do katalogu głównego klonu kopiuję własny plik testu `walidacja-pages-yml.test.ts`. Importuje on `validateConfigurationSource` z `#/shared/configuration-source` i dla każdego `.pages.yml` zapisuje diagnostykę jako JSON: poziom, kod, linia, komunikat.
4. Uruchomienie: `PAGES_YML_DIR=<katalog z <repo>/.pages.yml> PAGES_YML_WYNIK=<wynik.json> npx vitest run walidacja-pages-yml.test.ts`.

Vitest używa konfiguracji projektu (`vitest.config.ts`, aliasy `#/…` i moduł wirtualny `#pagescms/deployment/client`), więc nie trzeba nic zmieniać w kodzie Pages CMS. Zwykły import w node nie działa właśnie przez ten moduł wirtualny. Plik testu trafi do Web-Core w zleceniu 72.

## A, B, D: tabele
Tabele A, B i D poniżej są wygenerowane skryptem z wyników walidatora i próby zapisu. Linie w B odnoszą się do starych plików `.pages.yml`. Przy każdym złym `sort` walidator zgłasza kilka błędów: sam `sort` oraz błędy wtórne z unii typów zod („'type' must be 'group'”, „'items' must be…”, „'path' is required”). Te błędy wtórne znikają razem z poprawką `sort`.

## A. Inwentarz (stan `main` przed zmianą)

| Repozytorium | SHA `main` przed zmianą | Formularze (`content`) | `media` | `settings` |
|---|---|---|---|---|
| Web-Aktualnosci | `0e7a77130e1f` | `aktualnosci` (collection), `obrony` (collection), `strony` (collection) | `aktualnosci`: public/pliki/aktualnosci → /pliki/aktualnosci, rename safe | `{commit:{identity:user}}` |
| Web-Instytut | `1dd5806cf792` | `strona-dzialu` (file), `zaklady` (collection), `strony` (collection), Warto wiedzieć › [`ww_sylwetki` (collection), `ww_nagrody` (collection), `ww_historie` (collection)], `wladze` (file), `katalog-pracownikow` (collection) | `instytut`: public/pliki/instytut → /pliki/instytut, rename safe | `{commit:{identity:user}}` |
| Web-Nauka | `c7c9f11031a1` | `strona-dzialu` (file), `konferencje` (collection), `granty` (collection), `publikacje` (file), `publikacje-wykazy` (collection), `strony` (collection), `katalog-pracownikow` (collection) | `nauka`: public/pliki/nauka → /pliki/nauka, rename safe | `{commit:{identity:user}}` |
| Web-Popularyzacja | `5f4d9be9e4f6` | `popularyzacja` (file), `strony` (collection) | `popularyzacja`: public/pliki/popularyzacja → /pliki/popularyzacja, rename safe | `{commit:{identity:user}}` |
| Web-Pracownicy | `e351412b1936` | `pracownicy` (collection), `strony` (collection) | `pracownicy`: public/pliki/pracownicy → /pliki/pracownicy, rename safe | `{commit:{identity:user}}` |
| Web-Sem-Analiza-Harmoniczna | `349a8e9b8608` | `seminarium` (file), `referaty` (collection), `katalog-pracownikow` (collection) | `seminarium`: public/pliki/seminaria/analiza-harmoniczna → /pliki/seminaria/analiza-harmoniczna, rename safe | `{commit:{identity:user}}` |
| Web-Sem-Dydaktyka | `d82d5a791cde` | `seminarium` (file), `referaty` (collection), `katalog-pracownikow` (collection) | `seminarium`: public/pliki/seminaria/dydaktyka → /pliki/seminaria/dydaktyka, rename safe | `{commit:{identity:user}}` |
| Web-Sem-Dyskretna-Analiza-Harmoniczna | `3a9b843a26ee` | `seminarium` (file), `referaty` (collection), `katalog-pracownikow` (collection) | `seminarium`: public/pliki/seminaria/dyskretna-analiza-harmoniczna → /pliki/seminaria/dyskretna-analiza-harmoniczna, rename safe | `{commit:{identity:user}}` |
| Web-Sem-Geometria | `4e19b6407140` | `seminarium` (file), `referaty` (collection), `katalog-pracownikow` (collection) | `seminarium`: public/pliki/seminaria/geometria → /pliki/seminaria/geometria, rename safe | `{commit:{identity:user}}` |
| Web-Sem-Prawdopodobienstwo | `4bf83080206d` | `seminarium` (file), `referaty` (collection), `katalog-pracownikow` (collection) | `seminarium`: public/pliki/seminaria/prawdopodobienstwo → /pliki/seminaria/prawdopodobienstwo, rename safe | `{commit:{identity:user}}` |
| Web-Sem-Rownania-Rozniczkowe | `1f29a73d00a1` | `seminarium` (file), `referaty` (collection), `katalog-pracownikow` (collection) | `seminarium`: public/pliki/seminaria/rownania-rozniczkowe → /pliki/seminaria/rownania-rozniczkowe, rename safe | `{commit:{identity:user}}` |
| Web-Sem-Statystyka | `3414bfba18de` | `seminarium` (file), `referaty` (collection), `katalog-pracownikow` (collection) | `seminarium`: public/pliki/seminaria/statystyka → /pliki/seminaria/statystyka, rename safe | `{commit:{identity:user}}` |
| Web-Sem-Teoria-Modeli | `40f4f60d04c1` | `seminarium` (file), `referaty` (collection), `katalog-pracownikow` (collection) | `seminarium`: public/pliki/seminaria/teoria-modeli → /pliki/seminaria/teoria-modeli, rename safe | `{commit:{identity:user}}` |
| Web-Sem-Topologia | `3f5135d5af60` | `seminarium` (file), `referaty` (collection), `katalog-pracownikow` (collection) | `seminarium`: public/pliki/seminaria/topologia → /pliki/seminaria/topologia, rename safe | `{commit:{identity:user}}` |
| Web-Spec-Aktuarialno-Finansowa | `12b508b3d95e` | Specjalność: Matematyka aktuarialno-finansowa › [`specjalnosc-tresc` (file), `specjalnosc-baner` (file)] | {"input":"public/pliki","output":"/pliki","rename":"safe"} | `{commit:{identity:user}}` |
| Web-Spec-Analiza-Danych | `5d6624ee2dc1` | Specjalność: Analiza danych › [`specjalnosc-tresc` (file), `specjalnosc-baner` (file)] | {"input":"public/pliki","output":"/pliki","rename":"safe"} | `{commit:{identity:user}}` |
| Web-Spec-Nauczycielska | `15be5f021a7e` | Specjalność: Matematyka nauczycielska › [`specjalnosc-tresc` (file), `specjalnosc-baner` (file)] | {"input":"public/pliki","output":"/pliki","rename":"safe"} | `{commit:{identity:user}}` |
| Web-Spec-Stosowana | `984d23412e13` | Specjalność: Matematyka stosowana › [`specjalnosc-tresc` (file), `specjalnosc-baner` (file)] | {"input":"public/pliki","output":"/pliki","rename":"safe"} | `{commit:{identity:user}}` |
| Web-Spec-Teoretyczna | `8f2a09c37621` | Specjalność: Matematyka teoretyczna › [`specjalnosc-tresc` (file), `specjalnosc-baner` (file)] | {"input":"public/pliki","output":"/pliki","rename":"safe"} | `{commit:{identity:user}}` |
| Web-Studia | `693aac9857b7` | `strona-dzialu` (file), `kierunki` (collection), `specjalnosci` (collection), `przypomnienia` (file), `strony` (collection), `rok-akademicki` (file), `kolory-dni` (file), `katalog-pracownikow` (collection) | `studia`: public/pliki/studia → /pliki/studia, rename safe | `{commit:{identity:user}}` |
| Web-Tutornia | `99ba1b0bd474` | `tutornia` (file) | `tutornia`: public/pliki/tutornia → /pliki/tutornia, rename safe | `{commit:{identity:user}}` |
| Web-Ustawienia | `76a9218e92f9` | Ustawienia strony › [`ustawienia` (file), `skroty` (file), `nawigacja` (file)], `deklaracja` (file), `prywatnosc` (file), `o-stronie` (file) | `ustawienia`: public/pliki/ustawienia → /pliki/ustawienia, rename safe | `{commit:{identity:user}}` |

## B. Walidator 3.0.1, stare `.pages.yml`: 23 błędy, 3 ostrzeżenia

| Repozytorium | Linia | Poziom | Początek wskazanego miejsca | Komunikat |
|---|---|---|---|---|
| Web-Instytut | 117 | error | `kolejnosc` | 'sort' must be an array of strings. |
| Web-Instytut | 108 | error | `collection` | 'type' must be 'group'. |
| Web-Instytut | 105 | error | `name: zaklady` | 'items' must be an array of content entries. |
| Web-Instytut | 308 | error | `group` | 'type' must be either 'collection' or 'file'. |
| Web-Instytut | 306 | error | `name: warto_wiedziec` | 'path' is required. |
| Web-Instytut | 324 | error | `tytul` | 'sort' must be an array of strings. |
| Web-Instytut | 312 | error | `collection` | 'type' must be 'group'. |
| Web-Instytut | 310 | error | `name: ww_sylwetki` | 'items' must be an array of content entries. |
| Web-Instytut | 486 | error | `kolejnosc` | 'sort' must be an array of strings. |
| Web-Instytut | 474 | error | `collection` | 'type' must be 'group'. |
| Web-Instytut | 472 | error | `name: ww_nagrody` | 'items' must be an array of content entries. |
| Web-Instytut | 627 | error | `karta.rok` | 'sort' must be an array of strings. |
| Web-Instytut | 615 | error | `collection` | 'type' must be 'group'. |
| Web-Instytut | 613 | error | `name: ww_historie` | 'items' must be an array of content entries. |
| Web-Nauka | 210 | error | `rok_od` | 'sort' must be an array of strings. |
| Web-Nauka | 211 | warning | `order` | Property 'order' isn't valid and will be ignored. |
| Web-Nauka | 198 | error | `collection` | 'type' must be 'group'. |
| Web-Nauka | 195 | error | `name: granty` | 'items' must be an array of content entries. |
| Web-Nauka | 398 | error | `rok` | 'sort' must be an array of strings. |
| Web-Nauka | 399 | warning | `order` | Property 'order' isn't valid and will be ignored. |
| Web-Nauka | 470 | warning | `„w druku”)` | Property '„w druku”)' isn't valid and will be ignored. |
| Web-Nauka | 390 | error | `collection` | 'type' must be 'group'. |
| Web-Nauka | 387 | error | `name: publikacje-wykazy` | 'items' must be an array of content entries. |
| Web-Pracownicy | 33 | error | `imie_nazwisko` | 'sort' must be an array of strings. |
| Web-Pracownicy | 21 | error | `collection` | 'type' must be 'group'. |
| Web-Pracownicy | 18 | error | `name: pracownicy` | 'items' must be an array of content entries. |

Bez błędów i ostrzeżeń: 19 repozytoriów (Web-Aktualnosci, Web-Popularyzacja, Web-Sem-Analiza-Harmoniczna, Web-Sem-Dydaktyka, Web-Sem-Dyskretna-Analiza-Harmoniczna, Web-Sem-Geometria, Web-Sem-Prawdopodobienstwo, Web-Sem-Rownania-Rozniczkowe, Web-Sem-Statystyka, Web-Sem-Teoria-Modeli, Web-Sem-Topologia, Web-Spec-Aktuarialno-Finansowa, Web-Spec-Analiza-Danych, Web-Spec-Nauczycielska, Web-Spec-Stosowana, Web-Spec-Teoretyczna, Web-Studia, Web-Tutornia, Web-Ustawienia).

## B. Walidator main (ece5549), stare `.pages.yml`: 23 błędy, 3 ostrzeżenia

| Repozytorium | Linia | Poziom | Początek wskazanego miejsca | Komunikat |
|---|---|---|---|---|
| Web-Instytut | 117 | error | `kolejnosc` | 'sort' must be an array of strings. |
| Web-Instytut | 108 | error | `collection` | 'type' must be 'group'. |
| Web-Instytut | 105 | error | `name: zaklady` | 'items' must be an array of content entries. |
| Web-Instytut | 308 | error | `group` | 'type' must be either 'collection' or 'file'. |
| Web-Instytut | 306 | error | `name: warto_wiedziec` | 'path' is required. |
| Web-Instytut | 324 | error | `tytul` | 'sort' must be an array of strings. |
| Web-Instytut | 312 | error | `collection` | 'type' must be 'group'. |
| Web-Instytut | 310 | error | `name: ww_sylwetki` | 'items' must be an array of content entries. |
| Web-Instytut | 486 | error | `kolejnosc` | 'sort' must be an array of strings. |
| Web-Instytut | 474 | error | `collection` | 'type' must be 'group'. |
| Web-Instytut | 472 | error | `name: ww_nagrody` | 'items' must be an array of content entries. |
| Web-Instytut | 627 | error | `karta.rok` | 'sort' must be an array of strings. |
| Web-Instytut | 615 | error | `collection` | 'type' must be 'group'. |
| Web-Instytut | 613 | error | `name: ww_historie` | 'items' must be an array of content entries. |
| Web-Nauka | 210 | error | `rok_od` | 'sort' must be an array of strings. |
| Web-Nauka | 211 | warning | `order` | Property 'order' isn't valid and will be ignored. |
| Web-Nauka | 198 | error | `collection` | 'type' must be 'group'. |
| Web-Nauka | 195 | error | `name: granty` | 'items' must be an array of content entries. |
| Web-Nauka | 398 | error | `rok` | 'sort' must be an array of strings. |
| Web-Nauka | 399 | warning | `order` | Property 'order' isn't valid and will be ignored. |
| Web-Nauka | 470 | warning | `„w druku”)` | Property '„w druku”)' isn't valid and will be ignored. |
| Web-Nauka | 390 | error | `collection` | 'type' must be 'group'. |
| Web-Nauka | 387 | error | `name: publikacje-wykazy` | 'items' must be an array of content entries. |
| Web-Pracownicy | 33 | error | `imie_nazwisko` | 'sort' must be an array of strings. |
| Web-Pracownicy | 21 | error | `collection` | 'type' must be 'group'. |
| Web-Pracownicy | 18 | error | `name: pracownicy` | 'items' must be an array of content entries. |

Bez błędów i ostrzeżeń: 19 repozytoriów (Web-Aktualnosci, Web-Popularyzacja, Web-Sem-Analiza-Harmoniczna, Web-Sem-Dydaktyka, Web-Sem-Dyskretna-Analiza-Harmoniczna, Web-Sem-Geometria, Web-Sem-Prawdopodobienstwo, Web-Sem-Rownania-Rozniczkowe, Web-Sem-Statystyka, Web-Sem-Teoria-Modeli, Web-Sem-Topologia, Web-Spec-Aktuarialno-Finansowa, Web-Spec-Analiza-Danych, Web-Spec-Nauczycielska, Web-Spec-Stosowana, Web-Spec-Teoretyczna, Web-Studia, Web-Tutornia, Web-Ustawienia).

Po poprawkach, walidator 3.0.1: 22 pliki, 0 błędów, 0 ostrzeżeń.

Po poprawkach, walidator main (ece5549): 22 pliki, 0 błędów, 0 ostrzeżeń.


## C. Ustawienia `.pages.yml`: jak w 2.x, jak w 3.0, co robimy

Źródła: 2.1.8 czytane przez `git show 2.1.8:<ścieżka>` w `pcms/main` (ścieżki poniżej oznaczone „2.x”). 3.0.1 to `pcms/v301/src` (oznaczone „3.0”). Konfiguracje sprzed poprawek leżą w `przed/*.pages.yml`. Zachowanie 3.0 sprawdziłem testem (vitest) na kodzie 3.0.1, na naszych 22 konfiguracjach i lokalnych kopiach treści w Web-Core (`src/content`, `src/data`). Kodu 2.x nie uruchamiałem; wnioski o 2.x pochodzą z czytania kodu.

| Ustawienie | Jak działało w 2.x | Jak działa w 3.0 | Ocena / co robimy |
|---|---|---|---|
| **Typ `string`** | Pole tekstowe w jednej linii, zapis jako tekst (2.x `fields/core/string/index.tsx:9-13`). | To samo (3.0 `features/editor/fields/core-field-renderers.tsx:31-62`). | działa tak samo |
| **Typ `text`** | Pole wielowierszowe (Textarea), zapis jako tekst (2.x `fields/core/text/edit-component.tsx:13`). | To samo (3.0 `core-field-renderers.tsx:64-86`). | działa tak samo |
| **Typ `number`** | `z.coerce.number`, zapis jako liczba (2.x `fields/core/number/index.tsx:5-12`). | Pole liczbowe; tekst liczbowy zamieniany na liczbę (3.0 `core-field-renderers.tsx:88-125`, `lib/field-value-shapes.ts:52-59`). | działa tak samo |
| **Typ `boolean` z `default`** | Przełącznik; `default` przy braku klucza, bez `default` wartość `false` (2.x `fields/core/boolean/index.tsx:6-12`, `lib/schema.ts:112-125`). | To samo, także dla brakującego klucza w istniejącym pliku (3.0 `core-field-renderers.tsx:167-186`, `lib/field-values.ts:394-401,422`, `lib/content-field-values.ts:47-56`). | działa tak samo |
| **Typ `object`** | Grupa podpól zapisywana jako obiekt (2.x `lib/schema.ts:115-116`). | To samo (3.0 `lib/field-values.ts:425-428`). | działa tak samo |
| **Typ `code`, `options.format: markdown`** | Edytor CodeMirror z podświetlaniem Markdown, zapis jako zwykły tekst (2.x `fields/core/code/edit-component.tsx:23-56,65-80`). | To samo, domyślnie markdown (3.0 `components/code-field.tsx:22-39`, `components/code-editor-language.ts:8-28`). | działa tak samo |
| **Linki do mediów w polu `code`** | Brak przycisku „wstaw plik”; ścieżkę `/pliki/...` wpisuje się ręcznie (2.x `fields/core/code/edit-component.tsx:65-80`). | Też brak, renderer `code` nie ma wyboru mediów (3.0 `components/structured-content-field.tsx:201-224,256`). | działa tak samo |
| **`date` z `options.format` (`yyyy-MM-dd`, `yyyy-MM-dd'T'HH:mm`)** | Odczyt i zapis w podanym formacie (2.x `fields/core/date/index.ts:13-43`). | To samo; test: obie postaci przechodzą odczyt i zapis bez zmian (3.0 `lib/date-field.ts:7-9,36-53`). | działa tak samo (przy poprawnych datach; o błędnej dacie patrz „Ryzyka”) |
| **`date` z `options.time: true`** | Pole `datetime-local` (2.x `fields/core/date/edit-component.tsx:16`). | `datetime-local`; gdy wartości nie da się odczytać, zwykłe pole tekstowe (3.0 `core-field-renderers.tsx:154-160`). | działa tak samo |
| **`date` z `default: ""`** | Puste pole nie jest zapisywane; bez `default` pole dostaje dzisiejszą datę (2.x `fields/core/date/index.ts:7-11`, `lib/schema.ts:112-115`). | To samo; test: `default: ''` daje `""`, brak `default` daje datę dzisiejszą (3.0 `lib/date-field.ts:11-16`, `lib/field-values.ts:363-364,424`). | działa tak samo |
| **`select` z `values: {name, label}`** | Lista pokazuje `label`, zapisywane jest `name`; wartość spoza listy jest błędem (2.x `fields/core/select/index.tsx:5-18`). | To samo (`value ?? name`) (3.0 `lib/select-options.ts:56-76`, `lib/field-values.ts:137-142`). | działa tak samo |
| **`select` z `default`** | Wartość startowa nowego wpisu i brakującego klucza (2.x `lib/schema.ts:112-115`). | To samo (3.0 `lib/field-values.ts:394-401`). | działa tak samo |
| **`select` z `options.multiple: true`** | Pusta lista usuwana z pliku przy zapisie (2.x `lib/schema.ts:266-271`). | Pusta lub brakująca wartość zapisywana jako `dla: []` (3.0 `lib/field-value-shapes.ts:39-41`, `lib/content-field-values.ts:76-82`); test potwierdza. | zmiana — pytanie: przyjmujemy, bo Web-Core traktuje `[]` jak brak wartości (`src/content.config.ts:24-27,166`); w `.pages.yml` nie ma ustawienia, które to wyłącza. |
| **`image`/`file`: `options.media`, `options.path`, postać zapisu** | `media` wybiera bibliotekę, `path` folder startowy; zapisywana ścieżka `output` (np. `/pliki/aktualnosci/x.pdf`) (2.x `fields/core/image/index.tsx:10-47`, `image/edit-component.tsx:158-177`, `file/edit-component.tsx:169-188`). | To samo (3.0 `lib/media-field-values.ts:33-39,130-163`, `components/structured-content-field.tsx:1463-1469`). | działa tak samo |
| **`image`/`file`: wartość spoza biblioteki (link `https://…`, ścieżka innego działu)** | Sprawdzanie folderu istniało, ale nigdy nie działało, bo nie przekazywano konfiguracji (2.x `fields/core/image/index.tsx:139-142`, `lib/schema.ts:197-200`), więc zapis przechodził. | Zapis jest zablokowany błędem „must be inside public/pliki/…” (3.0 `lib/media-field-values.ts:251-281`, `270-274`). Test: 50 z 52 obron, 5 aktualności i 3 nagrody Instytutu. | zmiana — pytanie: linki do Obrony-Archiwum przenieść do pola `type: string` (np. osobnego pola „link”); ścieżki `/pliki/studia/...` i `/pliki/aktualnosci/...` przenieść do właściwej biblioteki. `media: false` nie jest odpowiednikiem, bo wyłącza wybór pliku. |
| **`reference`: `collection`, `value: "{path}"`, `label: "{etykieta}"`** | Opcje z kolekcji; `{path}` to pełna ścieżka w repo (`_cms/pracownicy/x.yml`), `{etykieta}` brane z pól (2.x `app/api/[owner]/[repo]/[branch]/references/[name]/route.ts:86-92`). | To samo (`name`/`path`/`primary` z wpisu, reszta z pól) (3.0 `server/content/reference.ts:53-68,297-306`). | działa tak samo |
| **`reference`: `search: "etykieta,name"`** | Szuka podciągu bez rozróżniania wielkości liter, bez zrównywania polskich znaków (2.x `references/[name]/route.ts:110-139`). | To samo; opcje przychodzą po 100 z przyciskiem „więcej” (3.0 `server/content/reference.ts:29-30,309-322`, `components/structured-content-field.tsx:1830-1837`). | działa tak samo |
| **`reference` z `multiple: true`** | Lista ścieżek; pusta lista usuwana z pliku (2.x `lib/schema.ts:266-271`). | Lista ścieżek; pusta lub brakująca zapisywana jako `[]` (np. `kierownik_ze_spisu`, `seminaria`) (3.0 `lib/field-value-shapes.ts:39-41`). | zmiana — pytanie: przyjmujemy jak przy `select` (Web-Core traktuje `[]` jak brak); nie ma równoważnego ustawienia. |
| **`reference` do `kierunki` z `label: "{nazwa}"` (bez `search`)** | Etykieta z pola `nazwa`; bez `search` szuka po `name`, czyli nazwie pliku (2.x `reference/edit-component.tsx:83`, `references/[name]/route.ts:44-46`). | To samo: domyślnie `{path}`, `{name}`, a wyszukiwanie po `name` (3.0 `components/structured-content-field.tsx:1826-1833`). | działa tak samo |
| **`list: true`** | Dodawanie i przesuwanie wierszy; puste wiersze `""` po cichu usuwane przy zapisie (2.x `lib/schema.ts:250-253`). | Dodawanie i przesuwanie jak wcześniej, ale pusty wiersz blokuje zapis („is empty; enter a value or remove this item”) (3.0 `lib/field-values.ts:239-243`). | zmiana — pytanie: przyjmujemy (nic nie ginie po cichu); można dopisać w `description` listy „usuń puste wiersze przed zapisem”. |
| **`list: {max: 1}`** | Przycisk dodawania znika po osiągnięciu limitu (2.x `components/entry/entry-form.tsx:540-541`). | To samo, a walidacja pilnuje limitu (3.0 `features/editor/fields/structured-field-options.ts:44`, `lib/field-values.ts:226-227`). | działa tak samo |
| **`list.collapsible` z `summary` (`{index}`, `{pole}`)** | `{index}` liczony od 1, `{pole}` z pól wiersza (2.x `components/entry/entry-form.tsx:136-154`). | To samo (3.0 `features/editor/fields/structured-field-options.ts:19-33,59-66`). | działa tak samo |
| **`default`** | Nowe wpisy i brakujące klucze (2.x `lib/schema.ts:85-125`). | To samo, przy odczycie także dla `null` (3.0 `lib/field-values.ts:394-401`, `lib/content-field-values.ts:47-56`). | działa tak samo |
| **`required`** | Puste pole blokuje zapis (2.x `lib/schema.ts:160,217-226`). | To samo (3.0 `lib/field-values.ts:209-219`). | działa tak samo |
| **`hidden`** | Pole niewidoczne, wartość zostaje i jest zapisywana (2.x `components/entry/entry-form.tsx:1089`, `lib/schema.ts:153`). | To samo: pole nie jest pokazywane, ale zostaje w zapisywanej treści (3.0 `components/structured-content-field.tsx:1074`, `lib/content-field-values.ts:118-157`); test potwierdza. | działa tak samo |
| **`readonly`** | Pole zablokowane do edycji (2.x `components/entry/entry-form.tsx:345,857`). | To samo, z oznaczeniem „Readonly” (3.0 `components/structured-content-field.tsx:1037,1122`). | działa tak samo |
| **`pattern: {regex, message}`** | Wyrażenie sprawdzane dla `string`/`text`, z komunikatem `message` (2.x `fields/core/string/index.tsx:9-13`). | To samo dla wartości tekstowych (3.0 `lib/field-values.ts:143-156`). | działa tak samo |
| **`description` pola** | Tekst pod etykietą pola (2.x `components/entry/entry-form.tsx:1017-1019`). | To samo (3.0 `components/structured-content-field.tsx:1138-1140`). | działa tak samo |
| **`label` pola** | Etykieta; bez niej używana `name` (2.x `components/entry/entry-form.tsx:470-472`). | To samo (3.0 `components/structured-content-field.tsx:1032`). | działa tak samo |
| **`filename`: `{primary}.md`, `'{primary}.yml'`** | Slug przez `slugify`, wyłącznie ASCII (np. „Łódź” → `lodz`) (2.x `lib/schema.ts:436`; nie uruchamiane, wynika z tabeli znaków slugify). | Slug zachowuje `ł`/`Ł`, inne znaki diakrytyczne usuwa (test: „Łódź 2026” → `łodz-2026`) (3.0 `lib/content-filename.ts:49-56`). | zmiana — pytanie: dotyczy tylko nowych plików, w tym pracowników `{primary}.yml`. Propozycja: przyjąć albo sprawdzać/poprawiać nazwy w CI Web-Core. `filename.field` (nazwa wpisywana ręcznie) nie daje tego samego. |
| **`filename`: `{year}-{month}-{day}-{primary}.md`, `{year}-{primary}.md`** | Data z czasu lokalnego przeglądarki redaktora (2.x `lib/schema.ts:418-424`). | Data w UTC na serwerze; między 00:00 a 01:00 (zimą) lub 02:00 (latem) czasu polskiego wychodzi dzień wcześniej, a 1 stycznia rok wcześniej (3.0 `lib/content-filename.ts:96-101`). Do tego zmiana slugu jak wyżej. | zmiana — pytanie: przyjąć (rzadki przypadek, plik można przemianować); w `.pages.yml` nie ma ustawienia strefy czasowej. |
| **`filename`: `'{fields.rok}.json'`, postać `{template: …}`** | Wartość pola wstawiana do nazwy; obiekt zamieniany na tekst (2.x `lib/schema.ts:434`, `lib/config.ts:254-276`). | To samo; test: `2025.json` (3.0 `lib/content-filename.ts:87-116`, `shared/configuration.ts:112-125`). | działa tak samo |
| **`subfolders: true`** | Kolekcja pokazuje podfoldery (2.x `lib/config-schema.ts:701`). | To samo (3.0 `shared/configuration-schema.ts:884-889`). | działa tak samo |
| **`operations`** | Włącza lub wyłącza tworzenie, usuwanie i zmianę nazwy (2.x `lib/operations.ts:24-56`). | To samo (3.0 `lib/content-operations.ts:25-42`, `server/content/entry-editor.ts:502,961`). | działa tak samo |
| **`format: json`** | `JSON.stringify` (2.x `lib/serialization.ts:100`). | To samo (3.0 `shared/content-serialization.ts:114,218`). | działa tak samo |
| **`format: yaml-frontmatter` / `yaml`** | Biblioteka `yaml` 2.x (2.x `lib/serialization.ts:57,98`). | `js-yaml` 5 (schemat CORE): dane identyczne (test: odczyt po zapisie zgodny), ale inaczej zawijane są długie teksty (`>-` zamiast wielu linii lub `\|`) (3.0 `shared/content-serialization.ts:63-66,102-113,226-251`). | zmiana — pytanie: przyjąć; pierwszy zapis wpisu w 3.0 da większy diff w git, bez zmiany danych na stronie. |
| **`view.fields` (także `a.b`)** | Kolumny tabeli, w tym zagnieżdżone pola (2.x `components/collection/collection.tsx:198-246`). | To samo (3.0 `features/collections/collection-model.ts:52-64,97-114`). | działa tak samo |
| **`view.primary` (także `etykieta` spoza `view.fields`)** | Kolumna-link tylko gdy `primary` jest w kolumnach; w przeciwnym razie wpis otwiera przycisk „Edit” (2.x `components/collection/collection.tsx:248-251,488-530,540-555`). | To samo (3.0 `features/collections/collection-model.ts:129`, `collection-table.tsx:305,398-418,459-469`). | działa tak samo |
| **`view.sort` (tekst lub lista) i `view.order`** | Nie były czytane; każda kolumna dawała się sortować (2.x `components/collection/collection.tsx:674-699`). | `sort` to lista kolumn do sortowania kliknięciem. Zapisany jako tekst daje błąd konfiguracji (Web-Instytut 14, Web-Nauka 6, Web-Pracownicy 3 błędy), a `order` jest pomijane z ostrzeżeniem (3.0 `shared/configuration-schema.ts:725-847`, `features/collections/collection-model.ts:131-164`). | zmiana — poprawka: usunąć `sort:` i `order:` z `view`, zostawić `view.default`; wtedy, jak w 2.x, sortować można po każdej kolumnie. |
| **`view.default.sort` / `.order`** | Sortowanie początkowe: `default.sort`, potem kolumna `date`, potem `primary` (2.x `components/collection/collection.tsx:674-699`). | Sortowanie początkowe z `view.default`; pole spoza `view.fields` jest po cichu pomijane (3.0 `features/collections/collection-model.ts:131-164`). | działa tak samo (u nas pola `default.sort` są w `view.fields`) |
| **`type: group` z `items`** | Grupa w menu (2.x `lib/config-schema.ts:744`). | To samo (3.0 `shared/configuration-schema.ts:945-968`). | działa tak samo |
| **`description` wpisu `content`/grupy** | Przyjmowane, ale nigdzie niewyświetlane (2.x `lib/config-schema.ts:526,744`). | Przyjmowane (3.0 `shared/configuration-schema.ts:687`); w interfejsie nie znalazłem miejsca, które je pokazuje (grep po `src/`). | działa tak samo |
| **`type: file`** | Pojedynczy plik edytowany formularzem (2.x `lib/config.ts:16`). | To samo (3.0 `shared/configuration-schema.ts:673-943`). | działa tak samo |
| **Kotwice YAML (`&id001` / `*id001`) w `.pages.yml`** | Rozwijane przez `parseDocument` (2.x `lib/config.ts:47`). | Rozwijane z limitem wagi 100 (3.0 `shared/configuration-yaml.ts:59-77`, `shared/yaml-aliases.ts:1-25`); test: Web-Aktualnosci i Web-Nauka bez błędów. | działa tak samo |
| **`media`: `name`, `label`, `input`, `output`** | Biblioteki mediów; `input` w repo, `output` w treści (2.x `lib/config.ts:109-`). | To samo (3.0 `shared/configuration-schema.ts:245-338`, `lib/media-field-values.ts:130-163`). | działa tak samo |
| **`media`: `rename: safe`** | `slugify`: „Plakat Łódź Żółć.PDF” → `plakat-lodz-zolc.pdf` (2.x `lib/utils/file.ts:130-145`; nie uruchamiane). | NFKD i `[^a-z0-9]` → `-`, więc `ł` znika; test: `plakat-odz-zo-c.pdf` (3.0 `lib/media-upload-name.ts:33-40`). | zmiana — pytanie: przyjąć i poprosić redaktorów, żeby nie używali „ł” w nazwach plików (albo zmieniali je przed wgraniem); `rename: random` zmienia nazwę bardziej. |
| **Wgranie pliku o istniejącej nazwie** | Automatyczny dopisek `-1`, `-2`… (2.x `app/api/[owner]/[repo]/[branch]/files/[path]/route.ts:396-408`). | Okno wyboru: Stop / Skip / Replace / Keep Both (Keep Both daje `-1`) (3.0 `features/media/upload-conflict-dialog.tsx:81-120`, `features/media/upload-conflicts.ts:25-30`). | zmiana — pytanie: przyjąć i zmienić opisy pól „CMS dopisze -1” na „wybierz Keep Both (CMS dopisze -1)”; „Replace” nadpisuje plik używany gdzie indziej. |
| **`settings.commit.identity: user` (także redaktorzy zaproszeni e-mailem)** | Committer = `{name: name lub e-mail, email}` (2.x `app/api/[owner]/[repo]/[branch]/files/[path]/route.ts:198-209,330-341`). | To samo: `name: user.name \|\| user.email`; u osób zaproszonych e-mailem bez imienia w nazwie widać e-mail (3.0 `server/content/entry-editor.ts:834-841`, `server/media/media.ts:290-296`, `lib/commit-message.ts:122-136`). | działa tak samo |

### Ryzyka dla treści przy zapisie

- **Pola ukryte (`hidden`).** Wartości zostają i są zapisywane w obu wersjach (3.0 `lib/content-field-values.ts:118-157`). Brakujący ukryty boolean (np. `pozycja`, `bloki`, `odwolana`) zapisuje się jako `false`, tak samo jak w 2.x.
- **Puste wartości usuwane.** `""`, `null`, puste obiekty i puste listy znikają przy zapisie w obu wersjach (3.0 `lib/field-values.ts:445-467`, 2.x `lib/schema.ts:247-279`). Wyjątek 3.0: `select` i `reference` z `multiple: true` zapisują `[]` (np. `dla`, `kierownik_ze_spisu`, `seminaria`), co Web-Core znosi.
- **Brakujące klucze uzupełniane przy odczycie.** Dotyczy obu wersji. Wstawiana jest wartość `default`, a bez niej boolean `false` i data dzisiejsza (3.0 `lib/content-field-values.ts:47-56`, `lib/field-values.ts:422-424`). Pole `date` bez `default: ""` w starym pliku bez daty dostanie więc dzisiejszą datę.
- **Klucze spoza konfiguracji usuwane.** Dotyczy obu wersji, np. `opublikowany` w obronach, konferencjach, grantach i u pracowników (3.0 `lib/content-field-values.ts:118-157`, 2.x `files/[path]/route.ts:55-149`). Strona traktuje brak tego klucza jak `true`.
- **Daty.** Poprawne `yyyy-MM-dd` i `yyyy-MM-dd'T'HH:mm` zapisują się bez zmian. Nieprawidłowa data (np. `2026-12-05 14:30`) w 3.0 zostaje w pliku i blokuje zapis błędem „must be a valid date” (3.0 `lib/date-field.ts:43`, `lib/field-values.ts:111-122`). 2.x czyściło ją po cichu (2.x `fields/core/date/index.ts:13-28`). W sprawdzonych kopiach takich dat nie ma.
- **Liczby i wartości logiczne.** 3.0 zamienia na liczbę tylko tekst liczbowy, a na boolean tylko `"true"`/`"false"`/`1`/`0` (3.0 `lib/field-value-shapes.ts:52-63`). 2.x używało `z.coerce`, przez co np. `"false"` dawało `true` (2.x `fields/core/boolean/index.tsx:6-12`). Liczba w YAML w polu tekstowym (`string`, `select`, `date`) blokuje w 3.0 zapis błędem „must be text” (3.0 `lib/field-values.ts:130-135`). W sprawdzonych kopiach takich wartości nie ma; jak to wyglądało w 2.x: nie sprawdzone.
- **Reference: obiekt → wartość skalarna.** Zapisany obiekt `{value, label}` zamienia się przy zapisie na samą wartość, w obu wersjach (3.0 `lib/field-value-shapes.ts:37-43`, 2.x `fields/core/select/edit-component.tsx:40-41`). W 3.0 etykieta zostaje widoczna w formularzu do czasu wczytania opcji (3.0 `lib/content-field-values.ts:76`).
- **Wiersze list.** Kolejność zostaje. Pusty wiersz w 3.0 blokuje zapis (3.0 `lib/field-values.ts:239-243`), a w 2.x był po cichu usuwany.
- **Media spoza biblioteki.** 58 plików z kopii lokalnych nie da się zapisać bez zmiany tych wartości: 50 obron (linki do Obrony-Archiwum), 5 aktualności (`zalaczniki.N.plik` w `/pliki/studia/...`) i 3 nagrody Instytutu (`karta.obraz` w `/pliki/aktualnosci/...`). Nic nie ginie po cichu, ale redaktor zobaczy błąd.
- **Tekst YAML.** Inaczej zawijane są długie linie, więc pierwszy zapis da większy diff w git. Dane się nie zmieniają (test: odczyt po zapisie zgodny w obu bibliotekach).
- **Końce linii CRLF.** W lokalnych kopiach część plików ma CRLF, a zapis daje LF (np. `body` `"\r\n"` → `""`). W repozytoriach źródłowych: nie sprawdzone.

### Uwagi

- Test zapisu bez zmian uruchomiłem na lokalnych kopiach treści w Web-Core, nie na repozytoriach działów. Różnice w Web-Spec-*/`specjalnosc-tresc` i `haslo_podstron` biorą się z tego, że Web-Core trzyma jedną scaloną kopię, więc dla tych plików wynik jest nie sprawdzony.
- `przed/Web-Nauka.pages.yml:469-470` ma rozbitą etykietę `label: Uwagi (np. język` / `„w druku”): null`. 3.0 zgłasza ostrzeżenie „Property '„w druku”)' isn't valid”, a etykieta jest ucięta. Etykietę trzeba ująć w cudzysłów, niezależnie od wersji CMS.
- Nieznane klucze są w 3.0 tylko ostrzeżeniem i są pomijane (np. `view.order`: Web-Nauka:211, 399).

**Uwaga do wiersza `view.sort`.** Agent proponuje usunąć `sort:` i zostawić `view.default`. Zrobiłem według punktu E zlecenia (`sort: [X]` + `default`); wariant agenta jest w pytaniu 2.

## D. Cykl odczyt → zapis bez zmian (Pages CMS 3.0.1, nowe `.pages.yml`, domyślnie bez `merge`)

| Repozytorium | Formularz | Format | Plików | Identyczne | Tylko formatowanie | Zmiany danych* | Zapis zablokowany | Rodzaje zmian (liczba plików) |
|---|---|---|---|---|---|---|---|---|
| Web-Aktualnosci | `aktualnosci` | yaml-frontmatter | 165 | 1 | 137 | 27 | 5 | formatowanie: data bez cudzysłowu (strona czyta tak samo) (164); formatowanie: długie teksty zawijane (styl >) (163); formatowanie: bez pustej linii po --- (158); kolejność kluczy (158); tylko formatowanie (cudzysłowy, wcięcia, zawijanie) (137); dodane dla (16); dodane zalaczniki[].pozycja (10); zapis zablokowany (walidacja) (5); dodane termin[].pozycja (5) |
| Web-Aktualnosci | `obrony` | yaml-frontmatter | 52 | 2 | 1 | 49 | 50 | dodane recenzje[].pozycja (115); zapis zablokowany (walidacja) (50); kolejność kluczy (49); usunięte opublikowany (49); formatowanie: długie teksty zawijane (styl >) (16); tylko formatowanie (cudzysłowy, wcięcia, zawijanie) (1) |
| Web-Aktualnosci | `strony` | yaml-frontmatter | 3 | 0 | 0 | 3 | 0 | kolejność kluczy (3); dodane bloki (3); formatowanie: długie teksty zawijane (styl >) (2) |
| Web-Instytut | `strona-dzialu` | yaml-frontmatter | 1 | 0 | 0 | 1 | 0 | dodane o_instytucie_fakty[].pozycja (4); formatowanie: długie teksty zawijane (styl >) (1); kolejność kluczy (1) |
| Web-Instytut | `zaklady` | yaml-frontmatter | 9 | 0 | 9 | 0 | 0 | formatowanie: bez pustej linii po --- (9); formatowanie: długie teksty zawijane (styl >) (9); kolejność kluczy (9); tylko formatowanie (cudzysłowy, wcięcia, zawijanie) (9) |
| Web-Instytut | `strony` | yaml-frontmatter | 12 | 0 | 0 | 12 | 0 | formatowanie: długie teksty zawijane (styl >) (12); kolejność kluczy (12); dodane bloki (12) |
| Web-Instytut | `ww_sylwetki` | yaml-frontmatter | 18 | 0 | 0 | 18 | 0 | usunięte liczby[].n_en (54); dodane liczby[].pozycja (54); formatowanie: długie teksty zawijane (styl >) (18); kolejność kluczy (17); usunięte dodano (14); usunięte rocznica_urodzin (5); formatowanie: data bez cudzysłowu (strona czyta tak samo) (4); usunięte karta.obraz (2); usunięte karta.obraz_zrodlo (2) |
| Web-Instytut | `ww_nagrody` | yaml-frontmatter | 6 | 0 | 0 | 6 | 3 | formatowanie: długie teksty zawijane (styl >) (6); kolejność kluczy (6); usunięte dodano (6); usunięte zrodla (5); zapis zablokowany (walidacja) (3) |
| Web-Instytut | `ww_historie` | yaml-frontmatter | 9 | 0 | 0 | 9 | 0 | formatowanie: długie teksty zawijane (styl >) (9); kolejność kluczy (9); usunięte dodano (9); usunięte rocznica (7); usunięte zrodla (7) |
| Web-Instytut | `wladze` | json | 1 | 0 | 0 | 1 | 0 | usunięte osoby[].dyzur (5); usunięte osoby[].dyzur_en (5); dodane osoby[].pozycja (5); usunięte osoby[].zakres (4); usunięte osoby[].zakres_en (4); dodane linki[].pozycja (4); dodane wydzial.osoby[].pozycja (2); kolejność kluczy (1); usunięte sekretariat.opis (1); usunięte sekretariat.opis_en (1); usunięte sekretariat.pokoj (1); usunięte sekretariat.godziny (1); usunięte sekretariat.godziny_en (1) |
| Web-Instytut | `katalog-pracownikow` | yaml | 128 | 128 | 0 | 0 | 0 |  |
| Web-Nauka | `strona-dzialu` | yaml-frontmatter | 1 | 0 | 0 | 1 | 0 | dodane badania_fakty[].pozycja (4); formatowanie: długie teksty zawijane (styl >) (1); kolejność kluczy (1) |
| Web-Nauka | `konferencje` | yaml-frontmatter | 61 | 0 | 0 | 61 | 0 | formatowanie: data bez cudzysłowu (strona czyta tak samo) (61); usunięte opublikowany (61); dodane odwolana (52); kolejność kluczy (22); formatowanie: długie teksty zawijane (styl >) (20); formatowanie: bez pustej linii po --- (17) |
| Web-Nauka | `granty` | yaml-frontmatter | 94 | 0 | 1 | 93 | 0 | kolejność kluczy (94); usunięte opublikowany (93); formatowanie: długie teksty zawijane (styl >) (20); dodane kierownik_ze_spisu (14); formatowanie: bez pustej linii po --- (1); tylko formatowanie (cudzysłowy, wcięcia, zawijanie) (1) |
| Web-Nauka | `publikacje` | json | 1 | 0 | 0 | 1 | 0 | dodane lata[].pozycja (23); dodane czasopisma[].pozycja (3) |
| Web-Nauka | `publikacje-wykazy` | json | 23 | 0 | 23 | 0 | 0 | tylko formatowanie (cudzysłowy, wcięcia, zawijanie) (23); kolejność kluczy (10) |
| Web-Nauka | `strony` | yaml-frontmatter | 6 | 0 | 0 | 6 | 0 | formatowanie: długie teksty zawijane (styl >) (6); kolejność kluczy (6); dodane bloki (6); dodane liczby[].pozycja (3) |
| Web-Nauka | `katalog-pracownikow` | yaml | 128 | 128 | 0 | 0 | 0 |  |
| Web-Popularyzacja | `popularyzacja` | yaml-frontmatter | 1 | 0 | 1 | 0 | 0 | tylko formatowanie (cudzysłowy, wcięcia, zawijanie) (1) |
| Web-Popularyzacja | `strony` | yaml-frontmatter | 4 | 0 | 4 | 0 | 0 | tylko formatowanie (cudzysłowy, wcięcia, zawijanie) (4); formatowanie: długie teksty zawijane (styl >) (3) |
| Web-Pracownicy | `pracownicy` | yaml | 128 | 36 | 0 | 92 | 0 | usunięte opublikowany (92); kolejność kluczy (85) |
| Web-Pracownicy | `strony` | yaml-frontmatter | 1 | 0 | 0 | 1 | 0 | formatowanie: długie teksty zawijane (styl >) (1); kolejność kluczy (1); dodane bloki (1) |
| Web-Sem-Analiza-Harmoniczna | `seminarium` | yaml-frontmatter | 1 | 0 | 0 | 1 | 0 | formatowanie: bez pustej linii po --- (1); kolejność kluczy (1); usunięte prowadzacy_spoza (1) |
| Web-Sem-Analiza-Harmoniczna | `referaty` | yaml-frontmatter | 233 | 0 | 104 | 0 | 129 | kolejność kluczy (104); tylko formatowanie (cudzysłowy, wcięcia, zawijanie) (104); formatowanie: długie teksty zawijane (styl >) (28); formatowanie: bez pustej linii po --- (8) |
| Web-Sem-Analiza-Harmoniczna | `katalog-pracownikow` | yaml | 128 | 128 | 0 | 0 | 0 |  |
| Web-Sem-Dydaktyka | `seminarium` | yaml-frontmatter | 1 | 0 | 1 | 0 | 0 | formatowanie: bez pustej linii po --- (1); kolejność kluczy (1); tylko formatowanie (cudzysłowy, wcięcia, zawijanie) (1) |
| Web-Sem-Dydaktyka | `referaty` | yaml-frontmatter | 0 | 0 | 0 | 0 | 0 |  |
| Web-Sem-Dydaktyka | `katalog-pracownikow` | yaml | 128 | 128 | 0 | 0 | 0 |  |
| Web-Sem-Dyskretna-Analiza-Harmoniczna | `seminarium` | yaml-frontmatter | 1 | 0 | 1 | 0 | 0 | formatowanie: bez pustej linii po --- (1); kolejność kluczy (1); tylko formatowanie (cudzysłowy, wcięcia, zawijanie) (1) |
| Web-Sem-Dyskretna-Analiza-Harmoniczna | `referaty` | yaml-frontmatter | 259 | 0 | 250 | 9 | 0 | kolejność kluczy (259); tylko formatowanie (cudzysłowy, wcięcia, zawijanie) (250); formatowanie: bez pustej linii po --- (250); formatowanie: długie teksty zawijane (styl >) (53); dodane pliki[].pozycja (9) |
| Web-Sem-Dyskretna-Analiza-Harmoniczna | `katalog-pracownikow` | yaml | 128 | 128 | 0 | 0 | 0 |  |
| Web-Sem-Geometria | `seminarium` | yaml-frontmatter | 1 | 0 | 1 | 0 | 0 | formatowanie: bez pustej linii po --- (1); kolejność kluczy (1); tylko formatowanie (cudzysłowy, wcięcia, zawijanie) (1) |
| Web-Sem-Geometria | `referaty` | yaml-frontmatter | 243 | 0 | 56 | 186 | 1 | kolejność kluczy (242); dodane pliki[].pozycja (186); tylko formatowanie (cudzysłowy, wcięcia, zawijanie) (56); formatowanie: bez pustej linii po --- (45); formatowanie: długie teksty zawijane (styl >) (19) |
| Web-Sem-Geometria | `katalog-pracownikow` | yaml | 128 | 128 | 0 | 0 | 0 |  |
| Web-Sem-Prawdopodobienstwo | `seminarium` | yaml-frontmatter | 1 | 0 | 1 | 0 | 0 | formatowanie: bez pustej linii po --- (1); kolejność kluczy (1); tylko formatowanie (cudzysłowy, wcięcia, zawijanie) (1) |
| Web-Sem-Prawdopodobienstwo | `referaty` | yaml-frontmatter | 146 | 0 | 136 | 10 | 0 | kolejność kluczy (146); formatowanie: bez pustej linii po --- (141); tylko formatowanie (cudzysłowy, wcięcia, zawijanie) (136); formatowanie: długie teksty zawijane (styl >) (33); dodane pliki[].pozycja (11) |
| Web-Sem-Prawdopodobienstwo | `katalog-pracownikow` | yaml | 128 | 128 | 0 | 0 | 0 |  |
| Web-Sem-Rownania-Rozniczkowe | `seminarium` | yaml-frontmatter | 1 | 0 | 1 | 0 | 0 | tylko formatowanie (cudzysłowy, wcięcia, zawijanie) (1) |
| Web-Sem-Rownania-Rozniczkowe | `referaty` | yaml-frontmatter | 157 | 0 | 146 | 11 | 0 | kolejność kluczy (156); tylko formatowanie (cudzysłowy, wcięcia, zawijanie) (146); formatowanie: bez pustej linii po --- (95); formatowanie: długie teksty zawijane (styl >) (40); dodane pliki[].pozycja (12) |
| Web-Sem-Rownania-Rozniczkowe | `katalog-pracownikow` | yaml | 128 | 128 | 0 | 0 | 0 |  |
| Web-Sem-Statystyka | `seminarium` | yaml-frontmatter | 1 | 0 | 1 | 0 | 0 | formatowanie: bez pustej linii po --- (1); kolejność kluczy (1); tylko formatowanie (cudzysłowy, wcięcia, zawijanie) (1) |
| Web-Sem-Statystyka | `referaty` | yaml-frontmatter | 24 | 0 | 22 | 2 | 0 | kolejność kluczy (24); tylko formatowanie (cudzysłowy, wcięcia, zawijanie) (22); formatowanie: bez pustej linii po --- (17); formatowanie: długie teksty zawijane (styl >) (16); dodane pliki[].pozycja (2) |
| Web-Sem-Statystyka | `katalog-pracownikow` | yaml | 128 | 128 | 0 | 0 | 0 |  |
| Web-Sem-Teoria-Modeli | `seminarium` | yaml-frontmatter | 1 | 0 | 1 | 0 | 0 | formatowanie: bez pustej linii po --- (1); kolejność kluczy (1); tylko formatowanie (cudzysłowy, wcięcia, zawijanie) (1) |
| Web-Sem-Teoria-Modeli | `referaty` | yaml-frontmatter | 97 | 0 | 97 | 0 | 0 | formatowanie: bez pustej linii po --- (97); kolejność kluczy (97); tylko formatowanie (cudzysłowy, wcięcia, zawijanie) (97); formatowanie: długie teksty zawijane (styl >) (8) |
| Web-Sem-Teoria-Modeli | `katalog-pracownikow` | yaml | 128 | 128 | 0 | 0 | 0 |  |
| Web-Sem-Topologia | `seminarium` | yaml-frontmatter | 1 | 0 | 0 | 1 | 0 | formatowanie: bez pustej linii po --- (1); kolejność kluczy (1); usunięte prowadzacy_spoza (1) |
| Web-Sem-Topologia | `referaty` | yaml-frontmatter | 156 | 0 | 156 | 0 | 0 | kolejność kluczy (156); tylko formatowanie (cudzysłowy, wcięcia, zawijanie) (156); formatowanie: bez pustej linii po --- (136); formatowanie: długie teksty zawijane (styl >) (9) |
| Web-Sem-Topologia | `katalog-pracownikow` | yaml | 128 | 128 | 0 | 0 | 0 |  |
| Web-Spec-Aktuarialno-Finansowa | `specjalnosc-tresc` | yaml-frontmatter | 1 | 0 | 1 | 0 | 0 | formatowanie: bez pustej linii po --- (1); formatowanie: długie teksty zawijane (styl >) (1); tylko formatowanie (cudzysłowy, wcięcia, zawijanie) (1) |
| Web-Spec-Aktuarialno-Finansowa | `specjalnosc-baner` | json | 1 | 0 | 0 | 1 | 0 | kolejność kluczy (1); dodane na_stronie_kierunku (1); dodane bez_podstrony (1) |
| Web-Spec-Analiza-Danych | `specjalnosc-tresc` | yaml-frontmatter | 1 | 0 | 1 | 0 | 0 | formatowanie: bez pustej linii po --- (1); formatowanie: długie teksty zawijane (styl >) (1); tylko formatowanie (cudzysłowy, wcięcia, zawijanie) (1) |
| Web-Spec-Analiza-Danych | `specjalnosc-baner` | json | 1 | 0 | 0 | 1 | 0 | kolejność kluczy (1); dodane na_stronie_kierunku (1); dodane bez_podstrony (1) |
| Web-Spec-Nauczycielska | `specjalnosc-tresc` | yaml-frontmatter | 1 | 0 | 1 | 0 | 0 | formatowanie: bez pustej linii po --- (1); formatowanie: długie teksty zawijane (styl >) (1); tylko formatowanie (cudzysłowy, wcięcia, zawijanie) (1) |
| Web-Spec-Nauczycielska | `specjalnosc-baner` | json | 1 | 0 | 0 | 1 | 0 | kolejność kluczy (1); dodane na_stronie_kierunku (1); dodane bez_podstrony (1); dodane seminaria (1) |
| Web-Spec-Stosowana | `specjalnosc-tresc` | yaml-frontmatter | 1 | 0 | 1 | 0 | 0 | formatowanie: bez pustej linii po --- (1); formatowanie: długie teksty zawijane (styl >) (1); tylko formatowanie (cudzysłowy, wcięcia, zawijanie) (1) |
| Web-Spec-Stosowana | `specjalnosc-baner` | json | 1 | 0 | 0 | 1 | 0 | kolejność kluczy (1); dodane na_stronie_kierunku (1); dodane bez_podstrony (1) |
| Web-Spec-Teoretyczna | `specjalnosc-tresc` | yaml-frontmatter | 1 | 0 | 1 | 0 | 0 | formatowanie: bez pustej linii po --- (1); formatowanie: długie teksty zawijane (styl >) (1); tylko formatowanie (cudzysłowy, wcięcia, zawijanie) (1) |
| Web-Spec-Teoretyczna | `specjalnosc-baner` | json | 1 | 0 | 0 | 1 | 0 | kolejność kluczy (1); dodane na_stronie_kierunku (1); dodane bez_podstrony (1) |
| Web-Studia | `strona-dzialu` | yaml-frontmatter | 1 | 0 | 0 | 1 | 0 | dodane o_studiach_fakty[].pozycja (4); formatowanie: długie teksty zawijane (styl >) (1); kolejność kluczy (1) |
| Web-Studia | `kierunki` | yaml-frontmatter | 5 | 0 | 0 | 5 | 0 | dodane baner.liczby[].pozycja (19); formatowanie: długie teksty zawijane (styl >) (5); kolejność kluczy (2) |
| Web-Studia | `specjalnosci` | yaml-frontmatter | 6 | 0 | 0 | 6 | 0 | dodane baner.liczby[].pozycja (15); dodane opiekunowie[].pozycja (7); formatowanie: długie teksty zawijane (styl >) (6); kolejność kluczy (6); dodane bez_podstrony (5); dodane seminaria (2); usunięte opiekunowie (1); usunięte baner.liczby (1) |
| Web-Studia | `przypomnienia` | json | 1 | 0 | 1 | 0 | 0 | tylko formatowanie (cudzysłowy, wcięcia, zawijanie) (1) |
| Web-Studia | `strony` | yaml-frontmatter | 14 | 0 | 11 | 3 | 0 | kolejność kluczy (14); formatowanie: długie teksty zawijane (styl >) (13); tylko formatowanie (cudzysłowy, wcięcia, zawijanie) (11); dodane liczby[].pozycja (9) |
| Web-Studia | `rok-akademicki` | yaml-frontmatter | 1 | 0 | 1 | 0 | 0 | formatowanie: długie teksty zawijane (styl >) (1); kolejność kluczy (1); tylko formatowanie (cudzysłowy, wcięcia, zawijanie) (1) |
| Web-Studia | `kolory-dni` | json | 1 | 0 | 0 | 1 | 0 | dodane semestry[].wolne[].pozycja (6); usunięte semestry[].wolne[].do (4); dodane semestry[].zamiany[].pozycja (4); usunięte semestry[].wyjatki (2); dodane semestry[].terminy.przerwy[].pozycja (2); kolejność kluczy (1); usunięte semestry[].uwagi (1); usunięte semestry[].uwagi_en (1); usunięte semestry[].terminy.przerwy (1); usunięte semestry[].pdf (1); usunięte semestry[].terminy.inauguracja (1) |
| Web-Studia | `katalog-pracownikow` | yaml | 128 | 128 | 0 | 0 | 0 |  |
| Web-Tutornia | `tutornia` | yaml-frontmatter | 1 | 0 | 1 | 0 | 0 | formatowanie: długie teksty zawijane (styl >) (1); kolejność kluczy (1); tylko formatowanie (cudzysłowy, wcięcia, zawijanie) (1) |
| Web-Ustawienia | `ustawienia` | json | 1 | 0 | 0 | 1 | 0 | dodane studia.kierunki[].pozycja (5); kolejność kluczy (1); usunięte logo (1); usunięte partnerzy (1); usunięte powiadomienia (1); usunięte baner.podpis_telefon (1); usunięte baner.podpis_telefon_en (1) |
| Web-Ustawienia | `skroty` | json | 1 | 0 | 0 | 1 | 0 | dodane kafelki[].pozycja (5) |
| Web-Ustawienia | `nawigacja` | json | 1 | 0 | 0 | 1 | 0 | dodane menu[].grupy[].linki[].pozycja (31); usunięte menu[].grupy[].linki (1) |
| Web-Ustawienia | `deklaracja` | yaml-frontmatter | 1 | 0 | 0 | 1 | 0 | formatowanie: długie teksty zawijane (styl >) (1); kolejność kluczy (1); usunięte opublikowany (1); dodane bloki (1) |
| Web-Ustawienia | `prywatnosc` | yaml-frontmatter | 1 | 0 | 0 | 1 | 0 | formatowanie: długie teksty zawijane (styl >) (1); kolejność kluczy (1); usunięte opublikowany (1); dodane bloki (1) |
| Web-Ustawienia | `o-stronie` | yaml-frontmatter | 1 | 0 | 0 | 1 | 0 | formatowanie: długie teksty zawijane (styl >) (1); kolejność kluczy (1); usunięte opublikowany (1); dodane bloki (1) |

Razem bez `merge`: 3502 plików, identyczne 1575, tylko formatowanie 1169, „zmiany danych” 628, zablokowane 188.
Razem z `settings.content.merge: true`: 3502 plików, identyczne 1537, tylko formatowanie 54, „zmiany danych” 1781, zablokowane 188.

**Jak liczyłem D.** Plik testu `cykl-zapisu.test.ts` w klonie 3.0.1 (vitest) przepuszcza każdy plik treści przez kod Pages CMS: odczyt jak w edytorze, potem ta sama ścieżka co przycisk zapisu. Dokładniej: `projectContentFields` → `contentValidationIssues` → `sanitizeStructuredContent` → transformacje pól → `serializeContent` (`server/content/entry-editor.ts`). Sprawdzałem wszystkie pliki każdego formularza, nie próbkę, w obu wariantach (`merge` wyłączone i włączone). Wynik porównywałem z oryginałem:
- **identyczne:** te same bajty;
- **tylko formatowanie:** po wczytaniu YAML/JSON te same dane;
- **zmiany danych\*:** po wczytaniu dane różne;
- **zablokowane:** zapis kończy się błędem walidacji.

\* „Zmiany danych” to każda różnica w danych, także dopisane ukryte pole `pozycja: false` czy usunięta pusta wartość. Co z tego wynika dla strony, opisuję niżej. Rozstrzyga budowa B.

**Co robi zapis w 3.0 (punkty z zlecenia):**
- **Pola spoza formularza.** Usuwane. Jedyna usunięta niepusta wartość w całej próbie to `opublikowany: true` (298 plików: obrony, konferencje, granty, pracownicy, 3 strony Ustawień). Strona traktuje brak tego klucza jak `true`. W tych formularzach nie ma żadnego `opublikowany: false`. Inne usunięte klucze (`dodano`, `rocznica`, `zrodla`, `n_en`, `dyzur`, `prowadzacy_spoza`, `wolne[].do`, `wyjatki`, `logo`, `partnerzy`…) miały wartości puste (`""`, `null`, `[]`). Według kodu 2.1.8 wersja 2 też usuwała klucze spoza formularza i puste wartości (tabela C, „Ryzyka”).
- **Dopisywane pola.** Ukryte i domyślne wartości formularza: `pozycja: false` w wierszach list (559), `bloki`, `odwolana: false`, `bez_podstrony`, `na_stronie_kierunku`, `opublikowany: true` tam, gdzie pole jest w formularzu. Pola wielokrotnego wyboru (`dla`, `seminaria`, `kierownik_ze_spisu`) dostają `[]`. Strona czyta to tak samo jak brak pola.
- **Daty.** Poprawne daty się nie zmieniają. Znika tylko cudzysłów (`data: "2015-01-01"` → `data: 2015-01-01`, 229 plików), a strona zamienia datę z YAML na ten sam tekst. Termin bez godziny w polu z godziną blokuje zapis (pytanie 5).
- **Listy.** Kolejność wierszy zostaje.
- **Cudzysłowy.** Zdejmowane tam, gdzie YAML ich nie wymaga (styl biblioteki js-yaml).
- **Końce linii.** Bez zmian. Wszystkie pliki 22 repozytoriów mają LF (`git ls-files --eol`), a 3.0 zapisuje LF.
- **Kolejność kluczy.** Według kolejności pól w formularzu (1711 plików).
- **Markdown w polach `code`.** Tekst się nie zmienia. Inny jest tylko zapis długich tekstów w YAML (styl `>` z zawijaniem zamiast `|` albo cudzysłowów, 528 plików), a dane po wczytaniu są identyczne. W treści pod frontmatterem znika pusta linia zaraz po `---` (987 plików); Markdown wygląda tak samo.
- **JSON.** Wcięcie 2 spacje jak dotąd. Klucze są w kolejności pól formularza, a na końcu pliku nie ma znaku nowej linii.

**Budowa B (wszystkie pliki po zapisie bez `merge` zamiast oryginałów).** Budowa Podglądu wywraca się na menu (`Cannot read properties of undefined (reading 'filter')` w `src/lib/menu.ts`). Powód: w `nawigacja.json` grupa „Studia” (z `"kierunki": true`) ma `"linki": []`, a zapis usuwa pustą listę.

Z tymczasową łatką w lokalnej kopii Web-Core (`g.linki ?? []`, nie zatwierdzona, cofnięta) budowa przechodzi. `dist` różni się wtedy od budowy A tylko danymi kalendarza „kolory dni” wbudowanymi w skrypt `_astro/kolory-dni.*.js`: brak pustych pól, dopisane `pozycja: false`, inna kolejność kluczy. Skrypt czyta te pola przez `?? []` i `w?.do`, więc kalendarz działa tak samo. Poza tym zmieniają się identyfikatory treści (`data-skrot`) na 6 stronach, które ten skrypt ładują, i `podglad/skroty.json`. Reszta (7737 plików) jest identyczna. Poza Menu zapis w 3.0 niczego więc nie zmienia na stronie (pytanie 1).

**`settings.content.merge`.** Próbowałem z nim i bez niego:
- **Bez `merge`:** identyczne 1575 plików, tylko formatowanie 1169, zmiany danych 628, zablokowane 188.
- **Z `merge: true`:** identyczne 1537, tylko formatowanie 54, zmiany danych 1781, zablokowane 188.

Z `merge` zostają klucze spoza formularza (`opublikowany`) i pusta lista `linki` w Menu. Za to do każdego pliku dopisywane są wszystkie pola formularza z pustymi wartościami (`pliki: []`, `galeria: []`, `termin: ""`, `data_odejscia: ""`…), czyli zmienia się więcej niż bez niego. Zlecenie każe włączyć `merge` tylko wtedy, gdy różnice bez niego zmieniają dane. Bez `merge` dane strony się nie zmieniają, poza Menu, które lepiej naprawić w Web-Core (pytanie 1). Dlatego **`merge` zostaje wyłączone**.

**Zapis zablokowany (188 plików).** 3.0 sprawdza przy zapisie to, czego 2.x nie sprawdzał. Według tabeli C sprawdzanie folderu mediów było w 2.x w kodzie, ale nigdy nie działało, a złą datę 2.x po cichu czyścił.
- **Obrony 50 z 52:** „zawiadomienie / streszczenie_pl / streszczenie_en must be inside public/pliki/aktualnosci”, bo to linki `https://…` do archiwum obron (pytanie 3).
- **Aktualności 5 ze 165:** załącznik w `/pliki/studia/oferty-pracy/…` zamiast w bibliotece Aktualności (pytanie 4). Wpisy:
  - `2025-12-15-praca-w-centrum-edukacyjnym-chowaniak`;
  - `2026-03-31-staze-w-firmie-efl`;
  - `2026-05-12-ksztalcenie-w-krajowej-szkole-administracji-publicznej`;
  - `2026-06-26-praca-na-uniwersytecie-przyrodniczym-w-poznaniu`;
  - `2026-10-16-praca-dla-korepetytora-z-matematyki`.
- **Nagrody Instytutu 3 z 6:** zdjęcie karty w `/pliki/aktualnosci/…` zamiast `/pliki/instytut/…` (pytanie 4). Wpisy: `kategoria-a-plus`, `medal-sierpinskiego`, `nagroda-ptm-steinhausa`.
- **Referaty 130:** „termin has an invalid date or date format”, bo termin ma samą datę (`"2014-01-15"`), a pole wymaga `yyyy-MM-dd'T'HH:mm`. To 129 referatów Analizy harmonicznej z lat 2014–2024 i 1 referat Geometrii (`2021-03-30-varghese`). Pytanie 5.

## E. Poprawki
| Lista (repozytorium) | Było | Jest | Kolejność w 2.x naprawdę* | Kolejność teraz (3.0) |
|---|---|---|---|---|
| Zakłady (Web-Instytut) | `sort: kolejnosc` | `sort: [kolejnosc]`, `default: {sort: kolejnosc, order: asc}`, kolumna `kolejnosc` w `view.fields` | nazwa rosnąco | kolejność rosnąco |
| Sylwetki (Web-Instytut) | `sort: tytul` | `sort: [tytul]`, `default: {sort: tytul, order: asc}` | tytuł rosnąco | tytuł rosnąco |
| Nagrody i wyróżnienia (Web-Instytut) | `sort: kolejnosc` | `sort: [kolejnosc]`, `default: {sort: kolejnosc, order: asc}` | tytuł rosnąco | kolejność rosnąco |
| Historie (Web-Instytut) | `sort: karta.rok` | `sort: [karta.rok]`, `default: {sort: karta.rok, order: asc}` | tytuł rosnąco | rok rosnąco |
| Projekty i granty (Web-Nauka) | `sort: rok_od`, `order: desc` | `sort: [rok_od]`, `default: {sort: rok_od, order: desc}` | tytuł rosnąco | rok rozpoczęcia malejąco |
| Publikacje — wykazy (Web-Nauka) | `sort: rok`, `order: desc` | `sort: [rok]`, `default: {sort: rok, order: desc}` | rok rosnąco | rok malejąco |
| Pracownicy (Web-Pracownicy) | `sort: imie_nazwisko` | `sort: [imie_nazwisko]`, `default: {sort: imie_nazwisko, order: asc}` | imię i nazwisko rosnąco | imię i nazwisko rosnąco |
| Pole `uwagi` (Web-Nauka, Publikacje — wykazy › grupy › prace) | `label: Uwagi (np. język` + `„w druku”): null` | `label: 'Uwagi (np. język, „w druku”)'` | etykieta ucięta | etykieta pełna |

\* **Jak 2.x rozumiał `sort` jako tekst.** Nie rozumiał wcale. Kod 2.1.8 (`components/collection/collection.tsx`, `initialState`) nie czyta ani `view.sort`, ani `view.order`. Sortowanie początkowe w 2.x to `view.default.sort`, potem kolumna `date`, potem `primary`, zawsze rosnąco (malejąco tylko po `date`). Kliknięciem dało się sortować po każdej kolumnie. Pięć z siedmiu list miało więc w 2.x inną kolejność niż zapisana w konfiguracji. Zgodnie ze zleceniem przyjąłem zapisany zamiar (pole i kierunek).

**Dlaczego w Zakładach dopisana kolumna.** W 3.0 sortowanie początkowe działa tylko po kolumnie listy (`view.fields`). Pole `kolejnosc` w Zakładach nie było kolumną, więc bez dopisania lista nie byłaby sortowana po kolejności. W pozostałych listach pole sortowania już było kolumną.

**Inne ustawienia z C.** Żadne nie wymagało zmiany `.pages.yml`, żeby działało jak w 2.x. Zmiany zachowania 3.0, których nie da się wyłączyć w konfiguracji, są w pytaniach 6–9.

## F. Sprawdzenie
1. **Walidator po poprawkach:** 3.0.1 i `main` (`ece5549`): 22 pliki, 0 błędów, 0 ostrzeżeń.
2. **Porównanie znaczeniowe.** Oba pliki wczytane jako dane, stare `sort`/`order` sprowadzone do `sort: [X]` + `default`. Porównywane były: formularze i ich kolejność, pola i ich kolejność, nazwy, etykiety, opisy, typy, `default`, `required`/`hidden`/`readonly`, `list`, opcje, `filename`, `media`, `settings` i kolejność kluczy. Wynik: 19 repozytoriów bez różnic, 3 różnice, wszystkie zamierzone:
   - Web-Instytut, `zaklady.view.fields[2]`: dopisana kolumna `kolejnosc` (E);
   - Web-Nauka, `uwagi.label`: `Uwagi (np. język` → `Uwagi (np. język, „w druku”)` (E);
   - Web-Nauka, `uwagi`: zniknął błędny klucz `„w druku”)` (E).
3. **Treści bez zmian:** `git diff --stat` w każdym z trzech repozytoriów pokazuje wyłącznie `.pages.yml`. W pozostałych 19 nic się nie zmieniło.
4. **Web-Core** (worktree na `origin/main`, treści z lokalnych klonów przez `pobierz_tresci.py --lokalnie`):
   - `sprawdz_pola_cms.py` na starych i nowych `.pages.yml`: 3492 pliki w 17 repozytoriach, 0 problemów, wynik identyczny;
   - budowa Podglądu przed (A0) i po (A) przechodzi; `dist` 7737 plików, po usunięciu znaczników czasu (`DTSTAMP` w `.ics`, czas generowania w `seminaria/powiadomienia.json`) identyczny.
   - po pushu Podgląd przebudował się z nowych `.pages.yml`: Web-Podglad 47566470943 „success” (wcześniejsze uruchomienie 47566458876 anulowane przez nowsze, jak zwykle przy kilku pushach naraz).
5. **Zapis bez zmian treści (D):** dane strony bez zmian poza Menu. Różnice formatowania i dopisane domyślne pola opisane wyżej.

## F6. Lista kontrolna dla właściciela (po pushu)
W każdym repozytorium najpierw sprawdź, czy na stronie „Configuration” nie ma „Invalid”, a panel z formularzami po lewej jest pełny. Ostatnia kolumna mówi, czego się spodziewać po „Save” bez zmian. Jeśli powstanie commit, zmienia on tylko formatowanie (cudzysłowy, zawijanie, kolejność kluczy, ukryte pola domyślne), a strona się nie zmienia.

| Repozytorium | Lista i oczekiwana kolejność | Wybór osoby (`reference`) | Lista wyboru (`select`) | Zapis bez zmian |
|---|---|---|---|---|
| [Web-Aktualnosci](https://app.pagescms.org/github/IM-UWr/Web-Aktualnosci/main) | Aktualności: data malejąco (najnowsza na górze; bez zmian) | brak w tym repozytorium | Aktualności → Rodzaj | „Nagroda im. Sierpińskiego dla prof. Błażeja Wróbla” (5.12): plik po zapisie identyczny, commita nie powinno być |
| [Web-Instytut](https://app.pagescms.org/github/IM-UWr/Web-Instytut/main) | Zakłady: według kolumny „kolejnosc” rosnąco (nowa kolumna; w 2.x było alfabetycznie) | Zakłady → Karta › Kierownik | Strony Instytutu → Prawy pasek | Zakład „Analiza funkcjonalna”: commit tylko z formatowaniem |
| [Web-Nauka](https://app.pagescms.org/github/IM-UWr/Web-Nauka/main) | Konferencje: początek malejąco (bez zmian); Projekty i granty: rok rozpoczęcia malejąco (w 2.x tytuł rosnąco) | Projekty i granty → Kierownik ze spisu pracowników | Projekty i granty → Źródło finansowania | Publikacje — wykazy, rok 2003: commit tylko z formatowaniem (kolejność kluczy, brak końcowego entera) |
| [Web-Popularyzacja](https://app.pagescms.org/github/IM-UWr/Web-Popularyzacja/main) | Strony Popularyzacji: tytuł rosnąco (bez zmian) | brak | Strony Popularyzacji → Prawy pasek | dowolna strona: commit tylko z formatowaniem |
| [Web-Pracownicy](https://app.pagescms.org/github/IM-UWr/Web-Pracownicy/main) | Pracownicy: imię i nazwisko rosnąco (bez zmian) | brak | Pracownicy → Grupa | „Alicja Kołodziejska”: plik po zapisie identyczny, commita nie powinno być |
| [Web-Sem-Analiza-Harmoniczna](https://app.pagescms.org/github/IM-UWr/Web-Sem-Analiza-Harmoniczna/main) | Referaty: termin malejąco (bez zmian) | Seminarium (opis) → Koordynatorzy ze spisu pracowników | Referaty → Język referatu | referat z 20.01.2027 (Plewa): commit tylko z formatowaniem. Referaty z lat 2014–2024 mają termin bez godziny i 3.0 każe ją wpisać (pytanie 5) |
| [Web-Sem-Dydaktyka](https://app.pagescms.org/github/IM-UWr/Web-Sem-Dydaktyka/main) | Referaty: termin malejąco (lista pusta) | Seminarium (opis) → Koordynatorzy ze spisu pracowników | Seminarium (opis) → Zakład | opis seminarium: commit tylko z formatowaniem |
| [Web-Sem-Dyskretna-Analiza-Harmoniczna](https://app.pagescms.org/github/IM-UWr/Web-Sem-Dyskretna-Analiza-Harmoniczna/main) | Referaty: termin malejąco | jak wyżej | Referaty → Język referatu | najnowszy referat: commit tylko z formatowaniem |
| [Web-Sem-Geometria](https://app.pagescms.org/github/IM-UWr/Web-Sem-Geometria/main) | Referaty: termin malejąco | jak wyżej | Referaty → Język referatu | najnowszy referat: commit z formatowaniem i `pozycja: false` przy plikach. Wyjątek: referat 30.03.2021 (Varghese), bez godziny |
| [Web-Sem-Prawdopodobienstwo](https://app.pagescms.org/github/IM-UWr/Web-Sem-Prawdopodobienstwo/main) | Referaty: termin malejąco | jak wyżej | Referaty → Język referatu | najnowszy referat: commit tylko z formatowaniem |
| [Web-Sem-Rownania-Rozniczkowe](https://app.pagescms.org/github/IM-UWr/Web-Sem-Rownania-Rozniczkowe/main) | Referaty: termin malejąco | jak wyżej | Referaty → Język referatu | najnowszy referat: commit tylko z formatowaniem |
| [Web-Sem-Statystyka](https://app.pagescms.org/github/IM-UWr/Web-Sem-Statystyka/main) | Referaty: termin malejąco | jak wyżej | Referaty → Język referatu | najnowszy referat: commit tylko z formatowaniem |
| [Web-Sem-Teoria-Modeli](https://app.pagescms.org/github/IM-UWr/Web-Sem-Teoria-Modeli/main) | Referaty: termin malejąco | jak wyżej | Referaty → Język referatu | najnowszy referat: commit tylko z formatowaniem |
| [Web-Sem-Topologia](https://app.pagescms.org/github/IM-UWr/Web-Sem-Topologia/main) | Referaty: termin malejąco | jak wyżej | Referaty → Język referatu | najnowszy referat: commit tylko z formatowaniem |
| [Web-Spec-Aktuarialno-Finansowa](https://app.pagescms.org/github/IM-UWr/Web-Spec-Aktuarialno-Finansowa/main) | brak list (formularze plikowe) | brak | Baner i kafelek → Kierunek | treść specjalności: commit tylko z formatowaniem (repozytorium nie zasila strony) |
| [Web-Spec-Analiza-Danych](https://app.pagescms.org/github/IM-UWr/Web-Spec-Analiza-Danych/main) | jak wyżej | brak | Baner i kafelek → Kierunek | jak wyżej |
| [Web-Spec-Nauczycielska](https://app.pagescms.org/github/IM-UWr/Web-Spec-Nauczycielska/main) | jak wyżej | brak | Baner i kafelek → Kierunek | jak wyżej |
| [Web-Spec-Stosowana](https://app.pagescms.org/github/IM-UWr/Web-Spec-Stosowana/main) | jak wyżej | brak | Baner i kafelek → Kierunek | jak wyżej |
| [Web-Spec-Teoretyczna](https://app.pagescms.org/github/IM-UWr/Web-Spec-Teoretyczna/main) | jak wyżej | brak | Baner i kafelek → Kierunek | jak wyżej |
| [Web-Studia](https://app.pagescms.org/github/IM-UWr/Web-Studia/main) | Kierunki: nazwa rosnąco (bez zmian) | Specjalności → Opiekunowie › Osoba | Specjalności → Zakład | Rok akademicki: commit tylko z formatowaniem |
| [Web-Tutornia](https://app.pagescms.org/github/IM-UWr/Web-Tutornia/main) | brak list | brak | Tutornia → Prawy pasek | Tutornia: commit tylko z formatowaniem |
| [Web-Ustawienia](https://app.pagescms.org/github/IM-UWr/Web-Ustawienia/main) | brak list | brak | Strona główna i kontakt → Tło strony | Skróty: commit z `"pozycja": false` w kafelkach. Menu (nawigacja): od 6.12 można zapisywać (poprawka `f90f2892`, pytanie 1) |

**Zakładka „Collaborators”** (zaproszenia redaktorów w 3.0): [Web-Aktualnosci → Collaborators](https://app.pagescms.org/github/IM-UWr/Web-Aktualnosci/main/collaborators). Sprawdź, czy lista zaproszonych redaktorów jest taka jak w 2.x.

**Potwierdzone przez właściciela 6.12:** „Configuration” bez „Invalid” w sprawdzonych repozytoriach, formularze otwierają się, Collaborators w porządku.

## Pytania do właściciela
1. **Menu (Web-Ustawienia → Nawigacja) wywraca budowę po zapisie w CMS.** Zapis usuwa pustą listę `"linki": []` z grupy „Studia”, a `src/lib/menu.ts` zakłada, że lista jest. Według kodu 2.1.8 tak samo było w 2.x. Do czasu poprawki nie zapisuj Menu w CMS (formularz jest tylko dla właściciela). Jeśli zapis się zdarzy, budowa Podglądu i strony stanie, a strona zostanie w ostatniej dobrej wersji.
   - Propozycja: jedna linia w Web-Core, `g.linki ?? []` w `menuGlowne()`. Sprawdziłem ją lokalnie: z nią budowa B przechodzi.
   - To zmiana kodu Web-Core, więc poza zakresem 71. Mogę ją dołączyć osobnym commitem do zlecenia 70 albo 72. Decyzja?
   - **Decyzja właściciela 6.12: „Tak, dołącz”.** Zrobione w Web-Core `f90f2892` (`src/lib/menu.ts`: brak `linki` w grupie = pusta lista). Sprawdzone lokalnie: z Menu bez `"linki": []` budowa bez poprawki pada („Cannot read properties of undefined (reading 'filter')”), z poprawką przechodzi (955 stron, kierunki w menu Studiów); `astro check` 0 błędów. Menu można już zapisywać w CMS.
2. **Sortowanie kliknięciem w kolumnę.** W 3.0 `sort: [X]` oznacza, że redaktor może sortować listę tylko po kolumnie X. W 2.x mógł po każdej kolumnie, bo 2.x `sort` nie czytał. Dotyczy 7 poprawionych list i Konferencji (tam ten zapis był już wcześniej). Można przywrócić zachowanie z 2.x, nie zmieniając kolejności początkowej, na dwa sposoby:
   - (a) usunąć `sort:` i zostawić samo `view.default`; wtedy wszystkie kolumny są sortowalne. To propozycja agenta z punktu C.
   - (b) wpisać do `sort` wszystkie kolumny listy.

   Polecam (a). Wymaga drugiego commita w Web-Instytut, Web-Nauka i Web-Pracownicy. Zostawić jak jest czy zmienić?
3. **Obrony z archiwum (50 z 52) nie dadzą się zapisać w CMS.** Pola `zawiadomienie` i `streszczenie_*` są typu `file`, a mają linki `https://…` do archiwum, których 3.0 nie przyjmuje. Do wyboru:
   - (a) zostawić, bo archiwum się nie edytuje;
   - (b) dodać obok pola tekstowe na link (zmiana formularza i strony);
   - (c) przenieść pliki do biblioteki Aktualności.

   Proponuję (a), z dopiskiem w opisie formularza.
4. **5 aktualności i 3 nagrody Instytutu mają pliki z innej biblioteki** (`/pliki/studia/oferty-pracy/…`, `/pliki/aktualnosci/…`). Zapis w 3.0 jest zablokowany, dopóki redaktor nie wybierze pliku z biblioteki swojego działu. Proponuję osobne małe zlecenie: skopiować te 3 zdjęcia i 6 PDF do właściwych bibliotek i podmienić ścieżki (zmiana treści, więc nie w 71).
5. **130 referatów ma termin bez godziny** (Analiza harmoniczna 2014–2024 i 1 w Geometrii). 3.0 nie zapisze ich bez wpisania godziny. W 2.x pole było po cichu czyszczone. Propozycja: zostawić, bo to archiwum; przy edycji redaktor wpisze godzinę. Można też jednorazowo dopisać godzinę w danych, ale to zmiana treści.
6. **Puste wiersze list blokują zapis w 3.0** („is empty; enter a value or remove this item”), a w 2.x znikały po cichu. Przyjąć? Można dopisać w opisach list „usuń puste wiersze przed zapisem”.
7. **Nazwy nowych plików.**
   - 3.0 przy `{primary}` zostawia „ł” w nazwie pliku (`łodz-2026.md`), 2.x dawał ASCII. Przy `rename: safe` w Media 3.0 usuwa „ł” całkiem (`plakat-odz-zo-c.pdf`).
   - Daty w nazwach (`{year}-{month}-{day}`) 3.0 bierze w UTC, więc wpis utworzony po północy czasu polskiego dostaje datę dnia poprzedniego.

   Propozycja: przyjąć. Ewentualnie sprawdzanie nazw w CI Web-Core (osobne zlecenie) i prośba do redaktorów o nazwy plików bez „ł”.
8. **Plik o istniejącej nazwie w Media.** 3.0 pokazuje okno Stop / Skip / Replace / Keep Both zamiast dopisywać `-1`. Opisy pól mówiące „CMS dopisze -1” warto zmienić na „wybierz Keep Both”, bo „Replace” nadpisze plik używany gdzie indziej. To zmiana opisów w `.pages.yml`; nie robiłem jej, bo F2 wymaga tych samych opisów. Zmienić?
9. **Pierwszy zapis wpisu w 3.0 da większy diff w git** (formatowanie YAML: zawijanie, cudzysłowy, kolejność kluczy), choć dane strony się nie zmieniają. To tylko informacja; nie ma ustawienia, które by to wyłączało.

## Pliki robocze
Klony, wyniki walidatora (JSON), skrypty prób (`walidacja-pages-yml.test.ts`, `cykl-zapisu.test.ts`, porównanie znaczeniowe, porównanie `dist`) i pliki po zapisie leżą w katalogu roboczym sesji, poza repozytoriami. `walidacja-pages-yml.test.ts` przeniosę do Web-Core w zleceniu 72.
