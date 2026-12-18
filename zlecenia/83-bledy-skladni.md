# Zlecenie 83: błędy składni w treści — zabezpieczenie (18.12.2026) — WYKONANE

*Wykonał Claude (rozmowa claude.ai, praca w chmurze) 18.12.2026. Raport: wpis „83-bledy-skladni” w `dziennik.md`. Web-Core 0cfdefe, Web-Podglad 6fa5c7e. Naprawa treści, od której się zaczęło: Web-Studia 38855c0.*

## Skąd zlecenie
18.12.2026 o 7:46 zapis w CMS (Web-Studia, „Zajęcia i egzaminy”, `src/content/strony/studia/zajecia.md`) zostawił samotne `:::` nad „## Kontakt”. Od 7:47 do 11:48 żadna budowa Podglądu ani strony na serwer nie przeszła, a adnotacja mówiła tylko „Budowa zakończyła się błędem; szczegóły w dzienniku budowy” (Markdown renderowany z tekstu, bez nazwy pliku). Redaktorzy nie wiedzieli, że strona stoi ani co poprawić.

## Decyzje właściciela (18.12.2026, czat claude.ai)
Z planu pięciu punktów: 1, 2, 3 i 5 — tak; 4 (mail po dłuższej awarii) — niepotrzebny.
1. **Kontrola składni przed budową** w `podglad.yml` i w budowie strony publicznej, wszystkie błędy naraz, z plikiem, polem, linią i linkiem do CMS; reguły z wtyczki budowy, żeby się nie rozjechały.
2. **Plik i pole w każdym błędzie Markdownu** (siatka bezpieczeństwa dla błędów, których kontrola nie zna).
3. **Wyraźny komunikat na Podglądzie**: czerwony pasek u góry każdej strony, rozwinięty: „Błąd składni w treści — kompilacja wstrzymana… Napraw: … [Popraw w CMS]”.
5. **Tolerancyjny Podgląd**: strona z błędem buduje się z czerwoną ramką w miejscu błędu, reszta strony aktualizuje się dalej; budowa strony publicznej zostaje ścisła.
