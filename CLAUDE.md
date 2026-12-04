# Kalorien Buddy (mampfi-pal)

Persönliche Kalorien-Tracker-Web-App, gehostet auf GitHub Pages: https://baalballss.github.io/mampfi-pal/
Die Nutzerin nutzt sie auf dem iPhone als Home-Bildschirm-App (Safari). Sprache der App und der Kommunikation: **Deutsch**, locker und freundlich, kurze Antworten, keine Fachbegriffe ohne Erklärung. Sie hat ADHS: Bedienung muss einfach sein, große Buttons, wenig Tippen, nie schimpfen.

## Arbeitsweise

- Nach jeder Änderung: committen und auf `main` pushen. GitHub Pages baut die Seite dann automatisch neu (1–2 Min.).
- Danach sagen, dass sie die App mit `https://baalballss.github.io/mampfi-pal/?v=<neue Zahl>` in Safari frisch laden soll (iOS cached sonst die alte Version).
- Vor dem Push immer die JS-Syntax prüfen, z. B. Script aus `index.html` extrahieren und `node --check` laufen lassen.
- **Niemals** einen API-Schlüssel ins Repository schreiben. Der Gemini-Schlüssel liegt nur im localStorage ihres Handys.
- Gespeicherte Daten der Nutzerin dürfen durch Updates nie verloren gehen. Speicherformat (localStorage-Keys) nur abwärtskompatibel ändern.

## Aufbau

- `index.html`: die komplette App in einer Datei (HTML, CSS, JS, kein Build-Schritt). Ein großer `<script>`-Block am Ende, in `{ }` gekapselt.
- `db/s0.csv` … `db/s6.csv`: Produktsuche, ~335.000 Produkte aus Open Food Facts (DE/AT/CH, Lizenz ODbL), nach Beliebtheit sortiert. Format pro Zeile: `barcode|name|marke|kcal|eiweiß|kh|fett|portion_g` (Werte pro 100 g).
- `db/b/0.csv` … `db/b/9.csv`: dieselben Produkte nach letzter Barcode-Ziffer aufgeteilt, für schnelles Nachschlagen.
- `manifest.webmanifest`, `icon-*.png`: PWA-Icon und Name („Buddy“).

## Wichtige Teile im Code

- **Speicher**: `S.cache` + `save(key)` / `loadLocal()`. Daten-Keys in localStorage mit Präfix `kb:`: `profile`, `weights`, `products`, `myrecipes`, `log-YYYY-MM` (Tagebuch pro Monat: Mahlzeiten fr/mi/ab/sn, Wasser, Stimmung, Notiz). Einstellungs-Keys (`kb:gkey`, `kb:gmodel`, `kb:gauto`) sind **keine** JSON-Daten. `loadLocal()` lädt deshalb nur die Daten-Keys (ein früherer Bug hat beim Parsen des Schlüssels alle Daten nicht geladen).
- **Läuft in zwei Umgebungen**: Als Claude-Artefakt (dann `window.claude` vorhanden, `IN_CLAUDE=true`, Claude-Datenbank und Claude-KI über `claude.use('db'|'sample')`) und als normale Webseite (GitHub Pages, localStorage, Gemini). Code muss in beiden funktionieren.
- **KI**: `askAI(prompt, blob)` → in Claude `askClaudeOnly`, sonst `askGemini`. Gemini: REST `generativelanguage.googleapis.com/v1beta/models/{m}:generateContent?key=…` mit `Content-Type: text/plain` (kein CORS-Preflight). Neue Google-Schlüssel beginnen mit `AQ.` (mit Punkt!), alte mit `AIza`. `geminiModels()` holt die erlaubten Modelle und wählt automatisch Flash-Modelle. Bei 5xx/leer/ungültig wird das nächste Modell probiert, danach eine zweite Runde nach 2,5 s.
- **Prompts**: `P_FOOD` (Essensfoto), `P_TEXT` (Text-Schätzung aus der Suche), `P_LABEL` (Nährwerttabelle), `P_CODE` (Barcode-Ziffern), `P_RECIPE`. Alle verlangen nur JSON.
- **Barcode**: Live-Scanner mit ZXing (`liveScan`, nur außerhalb von Claude), sonst Foto + Dekodierung. Nachschlagen: eigene Produkte → `db/b/*.csv` → Open-Food-Facts-API live → Nährwerttabelle fotografieren.
- **Plan**: `plan()` nach Mifflin-St-Jeor, max. 1 % Körpergewicht/Woche, max. 25 % Defizit, Untergrenze 1200/1500 kcal, Warnung unter BMI 18,5, keine Diät unter 18 Jahren. Diese Sicherheitsgrenzen nicht entfernen.
- **Buddy**: `buddySVG()` ist ein SVG-Generator mit 26 Tierarten (`SP`), Rassen-Vorlagen, Farben, Ohren, Fell, Muster usw. Accessoires werden mit Sternen freigeschaltet (`ACCS`).
- **Design**: Akzentfarbe, Hell/Dunkel, Hintergrundmuster, Schrift, Größe, Startseiten-Bereiche ein/aus (`applyLook()`, `renderMe()`).
- **Rezepte**: 42 eingebaute (`RECIPES`), eigene, und Import per JSON-„Rezept-Code“ (`importRecipes`).

## Offene Punkte / Stand

- Gemini-Test: Schritt 1 (Modellliste) klappte, Schritt 2 lieferte „unavailable“ (Google überlastet). Die neueste Version probiert andere Modelle + zweite Runde. Testen und bei Bedarf weiter verbessern.
- Im WLAN der Nutzerin wurden Gemini-Anfragen blockiert (Load failed), mit mobilen Daten nicht.
- Mögliche nächste Features: eigenes App-Icon gestalten, Wochenübersicht, Export als Datei, Erinnerungen.
