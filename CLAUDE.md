# Zasady pracy nad tą stroną (StronaW48h)

Projekt Astro — strona klienta StronaW48h. Zanim cokolwiek zmienisz:

## Twarde reguły

1. Treść strony edytuj WYŁĄCZNIE w `src/content/content.json`. Komponenty tylko renderują.
2. Wygląd: `src/styles/global.css` i `src/pages/index.astro`.
3. Nie wymyślaj danych: cen, godzin, adresów, opinii. Brak danej = pusty string lub brak sekcji.
4. Po każdej zmianie: `npm run build` musi przechodzić.
5. Zasady designu i anty-AI checklist: przeczytaj `DESIGN.md` w tym katalogu i stosuj bezwzględnie.

## Styl treści

- Polski, konkretny, bez frazesów ("zespół pasjonatów", "kompleksowe usługi" — zakazane).
- Liczby, nazwy ulic, imiona zamiast ogólników.
