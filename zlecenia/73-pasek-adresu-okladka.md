# Zlecenie 73 (7.12.2026): okładka a pasek adresu przeglądarki (Firefox na Androidzie) — WYKONANE

*Wykonał czat claude.ai (decyzja właściciela 7.12, 14:28: „A, B D możesz dodać. Możesz dać zmiany na repo czy muszę wzywać code?”). Analiza: dokument projektu `claude/pasek-adresu-okladka.md`.*

**Skąd to zlecenie.** W Firefoksie na Androidzie, po powrocie na okładkę z Szybkiego dostępu, pasek adresu zostawał schowany. Strona potrafiła stanąć przewinięta w połowie okładki: na zrzucie ok. 85 px, u dołu był widoczny pas Szybkiego dostępu. Ścieżka: Szybki dostęp → przewinięcie (pasek znika) → link do strony głównej w pasku strony → gest „pokaż pasek”. Powrót z podstrony był zawsze dobry, bo to zwykłe wczytanie strony, a przy nim Firefox wysuwa pasek. W Chrome nie było problemu.

**Przyczyny.**
- Powrót z Szybkiego dostępu robi skrypt (`naOkladke()`), bez wczytania strony, więc Firefox nie wysuwa paska. Strona nie ma sposobu, żeby go wysunąć.
- Firefox obsługuje pasek i odświeżanie gestem poza stroną. Działają one także na okładce, mimo `touch-action: pinch-zoom`, i zmieniają wysokość okna, choć strona się nie przewija.
- `miesci()` porównywało dół działów, ustawiony w CSS przez `dvh` (`--z-nadmiar`), z `window.innerHeight`. Firefox zmienia `innerHeight` skokowo, w innej chwili niż `dvh`. Przy rozjeździe ponad 53 px okładka „nie mieściła się”: skrypt zdejmował `z-prog` i celowo nie wracał na górę (hipoteza, zgodna ze zrzutem).

## Zakres (decyzja właściciela)
- **A.** Gdy pasek przeglądarki jest schowany, link do strony głównej w pasku Szybkiego dostępu wczytuje stronę zwyczajnie, jak z podstrony. Przy wysuniętym pasku zostaje dotychczasowy zjazd okładki.
- **B.** Na telefonie `miesci()` liczy z `100dvh` (z tej wartości CSS układa okładkę), a nie z `innerHeight`. `resize` i `pageshow` uruchamiają tę samą poprawkę położenia co przewinięcie (`wSpoczynku`).
- **D (bez odświeżania gestem na okładce)** — wycofane decyzją właściciela 7.12, 14:34 („czy możemy jednak zostawić odświeżanie na stronie głównej?”). W Firefoksie gest w dół przywraca też pasek, a B pilnuje położenia.
- Komputer bez zmian.

## Wykonanie
Web-Core `main`, commit `28319f6` (wypchnięty 7.12 po „push” właściciela: „na maina poproszę”; gałąź robocza usunięta), plik `src/scripts/zal/przejazd.ts`:
- dwie niewidoczne sondy (`position: fixed`, `aria-hidden`): `100dvh` i `100svh`. Bez obsługi tych jednostek sondy nie powstają i zostaje dawne liczenie;
- `wysokoscOkna()`: na telefonie (`MQ_TELEFON`) sonda `100dvh`, na komputerze `window.innerHeight` jak dotąd (tam działa CSS zoom `--z-k`);
- `pasekSchowany()`: `innerHeight` większe od `100svh` o ponad 20 px. Na komputerze nigdy;
- przechwycenie linku do tej samej strony: przy `schowana && pasekSchowany()` skrypt zdejmuje znacznik `zBezOkladki` i ustawia `history.scrollRestoration = 'manual'` (przy tym samym adresie), bez `preventDefault`. Przeglądarka wczytuje stronę;
- wspólny zegar spoczynku `spokoj()` dla `scroll`, `resize` i `pageshow`. W czasie przewijania poprawka czeka na jego koniec.

## Kryteria odbioru
1. Firefox Android: Szybki dostęp → przewiń (pasek znika) → link do głównej: strona wczytuje się, pasek wysunięty, okładka od samej góry.
2. Firefox Android: na okładce gest w dół odświeża stronę albo pokazuje pasek, a strona nie zostaje przewinięta w połowie okładki.
3. Chrome Android: przy wysuniętym pasku zjazd okładki jak dotąd. Przy schowanym pasku wczytanie strony zamiast zjazdu (koszt zaakceptowany w A).
4. Komputer: bez zmian (powrót zjazdem, bez wczytania).
5. „Wstecz” z okładki po powrocie wraca tam, skąd się przyszło. Adres `#szybki-dostep` nadal otwiera Szybki dostęp.

Sprawdzenie w chmurze (Chromium 1.63 z emulacją telefonu 412×839 i komputera 1920×1080, budowa 955 stron, `astro check` 0 błędów): kryteria 3–5 spełnione, 13/13 sprawdzeń zachowania. Schowany pasek symulowany podmianą `innerHeight` lub sondy. Kryteria 1–2 wymagają telefonu z Firefoksem, bo emulacja nie ma chowanego paska.
