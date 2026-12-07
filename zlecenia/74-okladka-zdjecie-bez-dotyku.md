# Zlecenie 74 (7.12.2026): okładka — zdjęcie bez dotyku, poprawka położenia po ciągnięciu (Firefox na Androidzie) — WYKONANE

*Wykonał czat claude.ai po zgłoszeniu właściciela 7.12, 15:19. Decyzja 15:26: „rezygnujmy z odświeżania gestem na okładce”. „Push” potwierdzony 15:40.*

**Objaw.** Ciągnięcie palcem na tekście albo pustym polu okładki działało płynnie, a na zdjęciu nie. Strona przesuwała się nierówno i zostawała w połowie okładki. Gest w dół odświeżał stronę tylko na zdjęciu.

**Przyczyna (mapa dotyku `elementFromPoint`, telefon 412×839).**
- Na pasie 61–ok. 490 px palec trafiał w `img.z-okl-foto` (obrazek w `<picture>`, absolutny, z-index −2, transform, maska).
- Pozostałe warstwy ozdobne (`::after`, `.z-skos`, `.z-barwa`) mają `pointer-events: none`, więc nie przechwytują dotyku.
- Firefox nie stosował do tego obrazka blokady `touch-action: pinch-zoom` z okładki. Zdjęcie zachowywało się jak zwykła strona: przewijanie, odświeżanie gestem, wysuwanie paska.
- `wSpoczynku()` trafiało w powrót okładki (animacja 0,3 s), rezygnowało i już się nie ponawiało.

## Wykonanie
Web-Core `main` 0635bba:
- `src/styles/zalozyciele-strony.css`: `.z-okladka .z-okl-foto { pointer-events: none; }`;
- `src/scripts/zal/przejazd.ts`: przy trwającym ciągnięciu, animacji albo wciśniętej myszy `wSpoczynku()` wywołuje `spokoj()`, czyli ponawia się zamiast rezygnować.

Odświeżanie gestem na okładce znika, tak jak w Chrome (zlecenie 73, punkt D, wycofane wcześniej, jest teraz nieaktualne). W Szybkim dostępie i na podstronach odświeżanie zostaje. Na komputerze zdjęcie okładki nie ma już menu „Zapisz obraz”.

## Kryteria odbioru
1. Firefox Android: palec na zdjęciu okładki daje to samo płynne ciągnięcie co na tekście; nie przewija strony i nie odświeża.
2. Strona nigdy nie zostaje w połowie okładki.
3. Chrome i komputer bez zmian (poza menu obrazka).

Sprawdzenie w Chromium z emulacją telefonu:
- mapa dotyku: pas zdjęcia trafia w `section.z-okladka`;
- przewinięcie w trakcie ciągnięcia: dotychczasowa wersja zostaje na 120 px, poprawiona wraca na górę;
- 13/13 wcześniejszych sprawdzeń zachowania OK, astro check 0 błędów.

Kryterium 1 może sprawdzić tylko właściciel na telefonie.
