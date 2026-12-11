# Zlecenie 77: IM Home w menu z hamburgera i w stopce (11.12.2026) — WYKONANE

*Wykonał Claude Code 11.12.2026. Raport: wpis „77-im-home-menu-stopka” w `dziennik.md`. Zlecenie przyszło, gdy zlecenie 76 trwało w drugim oknie; decyzja właściciela: poczekać na jego koniec (Web-Core 68595cc4), potem 77.*

Masz zgodę właściciela na push na `main` w Web-Core i Web-Ustawienia (to jest słowo „push”). Pushuj dopiero, gdy wszystkie testy przejdą.

## Decyzja właściciela (11.12.2026)
Portal usług Instytutu **IM Home** (https://im-math.pl) ma być widoczny na całej stronie:
- w menu z hamburgera: duża pozycja pod „Aktualności”, przed „Rekrutacja ↗”;
- w stopce, na każdej stronie.

## Krok 0
1. Folder `C:\Users\Szymek\Documents\GitHub\IM Strona\`. Potrzebne: `Web-Core` (z `.przekazanie`) i `Web-Ustawienia`. Brakujące sklonuj pełnym klonem.
2. W każdym repozytorium: `main` i `git pull --ff-only`. Niezacommitowane zmiany albo lokalne commity: zatrzymaj się i zapytaj. Jeśli trwa albo nie jest wypchnięte zlecenie 76, najpierw je dokończ albo zapytaj.
3. Przeczytaj `.przekazanie\zlecenia\zasady.md`. Web-Core: lokalna gałąź `praca/77-im-home-menu-stopka`. Zanotuj HEAD Web-Ustawienia jako bazę.

## A. Dane w Web-Ustawienia (edytowalne w CMS)
- W `src/data/ustawienia.json` dodaj pole `portal`:
  `{"etykieta": "IM Home", "etykieta_en": "IM Home", "adres": "https://im-math.pl", "opis": "Portal usług Instytutu", "opis_en": "Institute services portal"}`.
- W `.pages.yml` dodaj to pole w formularzu „Strona główna i kontakt”, obok pól Facebook i YouTube. Opis pola: „Portal usług Instytutu: duża pozycja w menu z hamburgera (pod Aktualnościami) i link w stopce. Puste »Adres« = nie pokazuj.”
- `skrypty/sprawdz_pola_cms.py` musi przejść.

## B. Web-Core
- **Typ danych:** w miejscu, gdzie jest typ ustawień, pole `portal` opcjonalne. Pusty `adres` oznacza, że pozycji nie ma ani w menu, ani w stopce.
- **`src/components/zal/PanelMenu.astro`:** między sekcjami `duza` „Aktualności” i „Rekrutacja” dodaj trzecią `section class="duza"` z linkiem zewnętrznym do portalu, zbudowanym tak jak Rekrutacja (komponent `Link`, strzałka ↗). Pod nazwą mała linia z `opis` / `opis_en`, jeśli styl sekcji `duza` da się tak rozszerzyć bez psucia wysokości. Jeśli nie, sama nazwa z `title` = opis.
- **`src/components/zal/StopkaZ.astro`:** link do portalu w drugim wierszu (`nav`), jako pierwsza pozycja przed „Deklaracja dostępności”. Tekst „IM Home ↗” (ikona linku zewnętrznego jak w menu), `title` = opis. Na telefonie (`zal-telefon.css`) zawija się jak pozostałe linki.
- Zaktualizuj komentarze na górze obu plików (opisują zawartość panelu i stopki) i `README`/`dok`, jeśli wymieniają pozycje menu lub stopki.

## Sprawdzenie przed pushem
- `npx astro check` (0 błędów), testy (`npm run test:jawne`, testy Pythona), `npm run build`.
- W `dist`: link do `https://im-math.pl` w panelu menu i w stopce na każdej stronie (PL i EN). Kolejność w panelu: Aktualności, IM Home, Rekrutacja.
- Test pustego pola: w kopii testowej wyczyść `portal.adres`. Pozycja ma zniknąć z menu i ze stopki, budowa bez błędów. Nie commituj tego.
- Zrzuty (katalog tymczasowy, bez commitowania): otwarte menu z hamburgera i stopka. Komputer 1440 px i telefon 390 px, menu w obu kolorach (granatowy i jasny `.z-menu-jasny`), tryb jasny i ciemny.

## Push (zgodnie ze sztuką)
- Kolejność: najpierw Web-Core (gałąź robocza scalona lokalnie do `main`), potem Web-Ustawienia.
- Przed każdym pushem: `git fetch`, sprawdź zapisy redaktorów od bazy, potem `git pull --rebase`. Nigdy force-push. Gałęzi roboczych nie wypychaj.
- Commity z dopiskiem `Co-Authored-By`, jak dotąd.
- Po pushu sprawdź na Podglądzie menu i stopkę.

## Dziennik
- Wpis w `.przekazanie\dziennik.md`. Zlecenie zapisz jako `.przekazanie\zlecenia\77-im-home-menu-stopka.md` z „WYKONANE” w tytule. Commit i push `.przekazanie`.
- Na koniec podaj mi: listę commitów (repozytorium + SHA), wyniki testów, odstępstwa i pytania.

## Uzupełnienie 1 (11.12.2026, uwaga właściciela po pierwszym pushu)
„Dlaczego IM home w hamburgerze ma podpis. Bez podpisu” — w menu z hamburgera IM Home jest samą nazwą ze strzałką ↗, jak Rekrutacja; opis zostaje tylko w podpowiedzi (`title`), także w stopce.

## Uzupełnienie 2 (11.12.2026, odpowiedzi właściciela na pytania z dziennika)
- Etykieta nawigacji w stopce dla czytników ekranu „Linki w stopce” / „Footer links”: „Może zostać”.
- „Popraw też zasady.md”: w `zlecenia/zasady.md` aktualny folder roboczy i gałąź zamiast `C:\Users\Szymek\…\Web-Core` i `agent-nauka-podglad`.
