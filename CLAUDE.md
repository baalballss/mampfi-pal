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
- Seit Dez. 2026 (DB-Version `DBV='2'`): Zeilen haben zusätzlich `|zucker|ballaststoffe|ges_fett|salz` (pro 100 g, leer = unbekannt). Neu gebaut aus `openfoodfacts/product-database` (Hugging Face, `food.parquet`) mit allen alten Barcodes plus neuen DE/AT/CH-Produkten. Bei neuem Datenstand `DBV` erhöhen (iOS-Cache).
- `db/r/idx.json` + `db/r/d0.json` … `d24.json`: 25.000 Rezepte aus Food.com (Hugging Face: `Karo8870/food.com-parsed-dataset` für Zutaten/Nährwerte pro Portion + `Cassiedu66/ai-blessed_raw_recipes` für die Schritte, über den Namen verbunden). idx: `[n,name,küche,mahlzeiten,kcal,p,c,f,zucker,ballast,min,tags]`, dN: `{n:[portionen,zutaten[[menge,einheit,name,info]],schritte,ges_fett,salz,mahlzeiten]}`. Englisch; KI übersetzt auf Wunsch (`P_TRANS`, Cache `kb:rtr`). Version `RV`.
- `manifest.webmanifest`, `icon-*.png`: PWA-Icon und Name („Buddy“).

## Wichtige Teile im Code

- **Speicher**: `S.cache` + `save(key)` / `loadLocal()`. Daten-Keys in localStorage mit Präfix `kb:`: `profile`, `weights`, `products` (auch `favs` = Lieblingsmahlzeiten), `myrecipes`, `workouts`, `log-YYYY-MM` (Tagebuch pro Monat: Mahlzeiten fr/mi/ab/sn, Wasser, Stimmung, Notiz, `act` = Aktivitäten). Neue Daten-Keys müssen in **beiden** Regexen (`loadLocal`, `restoreJSON`) ergänzt werden. Einstellungs-Keys (`kb:gkey`, `kb:gmodel`, `kb:gauto`, `kb:icon` = PNG-Data-URL des App-Icons) sind **keine** JSON-Daten. `loadLocal()` lädt deshalb nur die Daten-Keys (ein früherer Bug hat beim Parsen des Schlüssels alle Daten nicht geladen).
- **Läuft in zwei Umgebungen**: Als Claude-Artefakt (dann `window.claude` vorhanden, `IN_CLAUDE=true`, Claude-Datenbank und Claude-KI über `claude.use('db'|'sample')`) und als normale Webseite (GitHub Pages, localStorage, Gemini). Code muss in beiden funktionieren.
- **KI**: `askAI(prompt, blob)` → in Claude `askClaudeOnly`, sonst `askGemini`. Gemini: REST `generativelanguage.googleapis.com/v1beta/models/{m}:generateContent?key=…` mit `Content-Type: text/plain` (kein CORS-Preflight). Neue Google-Schlüssel beginnen mit `AQ.` (mit Punkt!), alte mit `AIza`. `geminiModels()` holt die erlaubten Modelle (nur Flash, keine Pro). Reihenfolge: bestes Flash, dann ein Flash-Lite, dann Rest. `thinkCfg()` schaltet Denken ab (2.5: `thinkingBudget:0`, 3.x: `thinkingLevel:'minimal'`); bei 400 mit „think“ wird ohne wiederholt (`NOTHINK`). 20 s pro Modell (Foto 28 s), Gesamtlimit 75/100 s, zweite Runde nur bei Überlastung. Fortschritt über `aiProg()`, Abbrechen über `st.job` (`loading()` legt es an, `closeSheet()` bricht ab, Fehler-Code `cancel` stillschweigend ignorieren). `blob.type` wird als mime_type geschickt (auch Audio/WAV).
- **Prompts**: `P_FOOD` (Essensfoto), `P_TEXT` (Text-Schätzung), `P_LABEL` (Nährwerttabelle), `P_CODE` (Barcode-Ziffern), `P_RECIPE`, `P_VOICE` (Sprache/Text → Lebensmittel mit Mahlzeit), `P_ACT` (Bewegung → MET), `P_PET` (Haustier-Foto → Buddy-Parameter). Alle verlangen nur JSON.
- **Sprache**: `voiceSheet(meal)`, `micGo()` (Safari `webkitSpeechRecognition`, sonst `MediaRecorder` → `toWav()` → Gemini), `voiceRun()`, `localMatch()` (eigene Produkte → FOODS → DB nur bei Marke, nur wenn kcal plausibel). Ergebnis in `aiSheet()` mit `st.ai.voice` (Mahlzeit pro Eintrag).
- **Bewegung**: `ACTS` (MET-Liste), `WORKOUTS`, `actSheet()`, `addAct()`, kcal = MET × kg × h. `p.sportAdd` addiert nur Netto (MET−1) zum Ziel (`dayGoal()`), Standard aus.
- **Design**: `THEMES`, `GRADS`, `PATS`/`patCSS()`, `STK` (Sticker), `ICSTYLE`/`KFACE` (Kawaii-Icons), `p.deco`, `iconSVG()`/`iconPNG()` (App-Icon), `?icon=<base64url>` setzt Icon in frischem Safari-Kontext. Alles selbst gezeichnet, keine fremden Figuren.
- **Apple Health**: Web-Apps können HealthKit nicht lesen. Automatisch: Kurzbefehl-Automation POSTet JSON `{"w":ml,"s":Schritte}` an `https://ntfy.sh/<p.hsync.topic>` (geheime Zufallsadresse, Nutzerin hat dem Fremddienst zugestimmt). `healthSync()` pollt `/json?poll=1&since=12h` beim Start, bei Sichtbarkeit und alle 5 Min., nimmt die neueste Nachricht von heute, übernimmt nur größere Werte (`d.water`, `d.steps`, optional `k` → `d.akcal`). Einrichtung in `healthAutoSheet()` mit „Test senden“. Manuell: `?water=` und Zwischenablage (`healthSheet()`). iOS-Aktionsnamen (Deutsch): „Health-Messungen suchen“, „Statistik berechnen“, „Inhalte von URL abrufen“.
- **Buddy-Zuhause (Tab `pet`, virtuelles Haustier, eigene Mechanik, keine Kopie von Pou)**: `renderPet()`. Daten in `prof().pet` = `{coins, fun, funT, album, best, today:{d,meals,good,act,claimed,prot,water,games,treat}, yb}`. `petState()` leitet Satt (heutige kcal vs. Tageszeit), Spaß (zerfällt 5 %/h), Fit (Bewegung/Schritte), Laune und Figur ab. Figur aus Ø der letzten 7 Tage (min. 3 Tage): `petSVG()` skaliert den Buddy breiter/schmaler. **Zu wenig essen wird nie belohnt** (dünn = hungrige Botschaft). Belohnungen ✨ über `afterFood()` (Mahlzeit +5, gute Makros +10 max 3/Tag: Eiweiß ≥ 20 % kcal & Fett ≤ 40 %, Eiweißziel +15), `rewardWater()`, `rewardAct()`, `yesterdayBonus()`, Tagesaufgaben `quests()` (3 aus `QPOOL`, datumsbasiert), Kapsel `capsuleOpen()` (Sticker-Album). Effekt `fx()`. „Aussehen & Einstellungen“ = alter Tab `ich`.
- **Minispiele**: `GAMES` (10) + `GPLAY[id](S,A)` im Vollbild `#gm`; `gStart()` liefert Helfer `S.add/later/every/timed/end`. `?gtest=1` verkürzt Spiele auf 4 s (nur für Tests). Tests mit „richtig spielendem“ Bot (t15) und in voller Länge, nicht nur mit Zufallsklicks.
- **Kalender**: `calSheet()` (Datum oben antippen), Wischen links/rechts auf „Heute“ wechselt den Tag.
- **Zusatz-Nährstoffe**: Einträge haben optional `su` (Zucker), `fi` (Ballaststoffe), `sf` (gesättigte Fettsäuren), `sa` (Salz), alles in g. Fehlend = unbekannt (nicht 0), `totals().miss` zählt fehlende. Helfer `XN`, `xv()`, `xs(obj,faktor)`. Quellen: FOODS (eigene Werte), Open Food Facts live (`offLookup`, auch für DB-Treffer in `amountSheet`, weil `db/*.csv` keinen Zucker hat), KI-Prompts, Nährwerttabelle, manuell, eigene Rezepte. Limits in `plan()`: `su` = `p.sugarMax` oder 10 % kcal/4 (min. 30 g), `fi` 30 g, `sf` 10 % kcal/9, `sa` 6 g. Gute-Makros-Belohnung verlangt auch Zucker ≤ 25 % kcal; Bonus „Gestern Zucker im Limit“.
- **Rezepte**: `ASIAN` (34 eigene, deutsch, kalorienarm, mit Zucker/Ballaststoffen, Feld `cu` Küche), `RECIPES` (42), DB (`loadRDB`, `rdbDetail`, `dbRecipeSheet`). Filter: Küche `st.rf.cu` (`CUIS`), `st.rf.kmax`, deutsche Suchwörter über `DE2EN`. Liste zeigt 60, „Mehr zeigen“.
- **Abnehm-Plan**: Grundbedarf = Mifflin-St-Jeor × `p.pal` (Alltag OHNE Sport, Standard 1,2, `PALS`). Eingetragener Sport wird netto addiert (`p.sportAdd !== false`, Standard an). Alte Profile ohne `pal` bekommen 1,2 und einmalig die Karte „Neu berechnet“ (`p.palSeen`).
- **Fasten**: `FASTS` (12:12 … 23:1), `p.fast={on,h,win,start}`, `fastWin()`; 5:2/Eat-Stop-Eat nur als Info (unter Sicherheitsgrenze).
- **Erinnerungen**: Web-Apps können ohne Server nicht benachrichtigen, wenn sie zu sind. Daher `remSheet()`: Kalender-Datei (`icsText()`, tägliche VEVENTs mit VALARM) und Push über ntfy (`remSchedule()`, Thema `p.rem.topic`, `?at=` max. 3 Tage im Voraus, schon geplante in `kb:remsched`). In der App: Wasser- und Mahlzeiten-Hinweise.
- **Video-Workouts**: `VIDEOS` (108 geprüfte, einbettbare YouTube-Videos, `[id,titel,kanal,min,met,kat]`), eigene in `workouts().videos`. Player über YouTube-IFrame-API (`videoOpen`), zählt nur echte Abspielzeit, trägt beim Ende/„Fertig“ ein (`videoFinish`, min. 2 Min.). KI-Analyse: Gemini mit `file_data.file_uri` = YouTube-Link (`videoAnalyze`, `P_VIDEO`, MET-Cache `kb:vmet`). `askAI/askGemini(prompt, blob, opt)` mit `opt.fileUri/per/total`.
- **Zucker nachtragen**: `backfillX()` trägt fehlende Werte alter Einträge aus DB/FOODS nach (nur wenn kcal zur Menge passen); `xEst` schätzt den Rest per KI.
- **Extras**: `weekCard()`, `nutriSheet()`, `mealMenu()`/`copyEntries()`, Favoriten in `products().favs`, Fasten-Timer `p.fast`.
- **Barcode**: Eigener Live-Scan-Loop (`liveScan`: getUserMedia 1920×1080, Autofokus, Zoom/Licht falls `getCapabilities`, BarcodeDetector falls vorhanden, sonst ZXing auf Ausschnitten/gedreht/Kontrast via `frameCanvas`), Foto: `decodeImage()` mit vielen Varianten, dann KI. Nachschlagen: eigene Produkte → `db/b/*.csv` → Open-Food-Facts-API live → Nährwerttabelle fotografieren.
- **Plan**: `plan()` nach Mifflin-St-Jeor, max. 1 % Körpergewicht/Woche, max. 25 % Defizit, Untergrenze 1200/1500 kcal, Warnung unter BMI 18,5, keine Diät unter 18 Jahren. Diese Sicherheitsgrenzen nicht entfernen.
- **Buddy**: `buddySVG()` ist ein SVG-Generator mit 26 Tierarten (`SP`), Rassen-Vorlagen, Farben, Ohren, Fell, Muster usw. Accessoires werden mit Sternen freigeschaltet (`ACCS`).
- **Design**: Akzentfarbe, Hell/Dunkel, Hintergrundmuster, Schrift, Größe, Startseiten-Bereiche ein/aus (`applyLook()`, `renderMe()`).
- **Rezepte**: 42 eingebaute (`RECIPES`), eigene, und Import per JSON-„Rezept-Code“ (`importRecipes`).

## Testen

- Umgebung `mampfi-pal` (Claude-Code-Cloud) hat Zugriff auf huggingface.co (+ CDN), static/world.openfoodfacts.org und www.youtube.com, für Daten-Updates.
- Kein lokaler Server erlaubt: Playwright liefert Dateien per `page.route` aus (Host `app.test`), Gemini wird gemockt, ZXing aus `npm pack @zxing/library@0.21.3`. iPhone-13-Emulation.
- Nach dem Laden ~1,5 s warten (die App wartet auf `window.claude`).

## Offene Punkte / Stand

- Stand Dez. 2026: siehe CHANGELOG.md. Noch nicht auf echtem iPhone geprüft: Kamera-Scanner (Zoom/Licht), Spracherkennung in der Home-Bildschirm-App, Kurzbefehl-Anleitung (Aktionsnamen), Icon per Data-URL.
- Im WLAN der Nutzerin wurden Gemini-Anfragen blockiert (Load failed), mit mobilen Daten nicht. Fehlermeldung weist darauf hin.
- Mögliche nächste Features: Erinnerungen per Kurzbefehl, Export als CSV, Rezepte aus Fotos.
