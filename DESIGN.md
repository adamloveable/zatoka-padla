# Zasady designu StronaW48h — żeby nie wyglądało jak AI

Checklista dla ludzi i agentów (docelowo: system prompt agenta-krytyka).

## Sygnatury "strony z AI" — zakazane

1. **Grid 3xN identycznych kart z zaokrąglonymi rogami** na każdą sekcję.
   Każda sekcja strony powinna mieć INNY layout.
2. **Wszystko wyśrodkowane.** Symetria = szablon. Używaj asymetrii:
   tekst z lewej, zdjęcie wystające z siatki, nagłówek łamany na dwie linie.
3. **Fioletowo-niebieskie gradienty, glassmorphism, glow.** Klasyczny AI-tell.
4. **Emoji jako ikony** (✂ 💈 ⭐). Albo prawdziwe SVG, albo nic — typografia
   i numeracja (01/02/03) starzeją się lepiej niż ikonki.
5. **Frazesy:** "Witamy na naszej stronie", "Jesteśmy zespołem pasjonatów",
   "kompleksowe usługi na najwyższym poziomie". Zamiast tego konkret:
   liczby, nazwy ulic, ceny, imiona, lata.
6. **Generyczne stocki** (uśmiechnięci ludzie w garniturach przybijający
   piątkę). Zdjęcia klienta > dobry stock w spójnej tonacji > brak zdjęcia
   > zły stock.
7. **Za dużo sekcji.** 8 płytkich sekcji wygląda jak wygenerowane. 5 głębokich
   wygląda jak zaprojektowane.
8. **Przesuwany pasek (marquee)** z usługami/hasłami zapętlonymi w nieskończoność.
   Klisza. Nie używać.

## Co robić zamiast tego

1. **Typografia robi 70% roboty.** Duży kontrast skali (nagłówek 6-8x większy
   od tekstu), charakterna para fontów dobrana pod branżę, nie Inter+Inter.
   Serif/display w nagłówkach natychmiast zdejmuje "szablonowość".
2. **Jedna paleta wyprowadzona ze zdjęć/brandu klienta**, nie z domyślnych
   kolorów. Max 1 kolor akcentowy, używany oszczędnie.
3. **Rytm sekcji:** ciemna / jasna / ze zdjęciem w tle / wąska — strona ma
   mieć dramaturgię przy scrollu, nie taśmę identycznych bloków.
4. **Jeden element "hand-made" na stronę:** zdjęcie w ramce przesuniętej
   o 20px, kursywa serif w środku bezszeryfowego nagłówka, nietypowy hover.
   To detale, których szablon by nie miał.
5. **Mikrotypografia:** prawdziwe pauzy (—), polskie cudzysłowy („"),
   odstępy literowe w nadtytułach. Drobiazgi, które czyta się jako "człowiek".
6. **Treść pisana pod klienta, nie pod branżę.** "Strzyżemy od 2016 przy
   Puławskiej" zamiast "Doświadczony zespół profesjonalistów".
7. **Fotografia w jednej tonacji** — filtr/grading spójny na całej stronie
   (np. lekka desaturacja), wtedy nawet mieszane stocki wyglądają jak sesja.
8. **Szybkość i porządek:** brak layout shift, lazy loading, działający
   klikalny telefon. Wolna, skacząca strona = tania strona.

## Proces per klient (dla agentów)

1. Zanim wygenerujesz treść: określ charakter firmy jednym zdaniem
   (np. "rzemieślniczy i męski" vs "ciepły i rodzinny").
2. Dobierz do charakteru: parę fontów, paletę, tonację zdjęć.
3. Po zbudowaniu: przejdź checklistę "sygnatur AI" punkt po punkcie.
4. Zrób screenshot mobile + desktop; oceń hierarchię przy zmrużonych oczach:
   co widać najpierw? Jeśli wszystko jednakowo ważne — do poprawki.
