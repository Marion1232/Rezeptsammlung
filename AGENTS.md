# AGENTS.md – Projektwissen für Agenten-Sitzungen

Diese Datei ist das gesammelte Vorwissen aus den Entwicklungs-Sitzungen zu dieser Rezeptsammlung.
Lies sie, bevor du Änderungen an `index.html` machst. Die Feature-Sicht für die Nutzerin steht im README.md.

## Was dieses Projekt ist

- **Eine einzige `index.html`** (statisch, ~2500 Zeilen): keine Build-Schritte, keine Abhängigkeiten, kein Backend.
- Live unter https://marion1232.github.io/Rezeptsammlung/ – GitHub Pages baut `main` nach jedem Merge in **~1 Minute** neu.
- Die Nutzerin (Marion, nicht-technisch) **merged PRs selbst** mit einem „Merge pull request"-Klick und testet danach. Kommunikation auf Deutsch.
- Wichtig gelernt: **PRs erst als fertig melden, wenn alles committet und gepusht ist.** Nachbesserungen bekommen einen eigenen neuen PR (eigene Nummer, eigener Branch), nie still denselben.

## Architektur & Datenhaltung

- Alle Daten im Browser-`localStorage` (pro Gerät, kein Account). Sicherung über Export/Import als JSON-Datei.
- Wichtige Keys:
  - `rezeptesammlung.v1` – Rezepte; `rezeptesammlung.plan.v1` – Wochenplan
  - `web-ideas-history-v1` – Titel → Tag der letzten Vorschläge (7-Tage-Gedächtnis gegen Wiederholungen)
  - `web-ideas-rating-v1` – nur noch 👎 (Titel → −1); 👍 leben separat
  - `web-ideas-likes-v1` – Merkliste/Gelikte Ideen (Array von Titeln); fließen ins Geschmacksprofil
  - `web-ideas-picks-v1` – das Tageslos (day → Titel); macht die 4 Ideen pro Tag stabil, Likes wirken erst am Folgetag
  - `chefkoch-check-v1` – Ergebnis des Chefkoch-Checks (14 Tage TTL)
  - `commons-img-cache-v2` – Bild-URLs von Wikimedia (7 Tage OK, 24 h für „nichts gefunden")
- Rezept-IDs, Bildverkleinerung (bis 10 Fotos pro Rezept) alles clientseitig.

## 🌍 Web-Ideen (der komplexeste Teil)

- **Pool:** `WEB_IDEAS` (53 kuratierte Einträge: `{ title, q, en, tags }`; q = deutsche Chefkoch-Suche, en = englische Commons-Bildsuche) **+ `generatedIdeas()`**: ausschließlich aus Zutatenwörtern, die in **mind. 2 Rezepten** vorkommen, via Templates (herzhaft: Pfanne/Auflauf/Suppe/Salat/Curry/Toast; süß bei Früchten: Kompott/Muffins/Smoothie/Pancakes). **Tags sind keine Quelle mehr** – freie Tags produzierten Nonsens-Ideen („Ohne-Pfanne", „Kleinigkeits-Toast").
- **Filter gegen Quatsch-Ideen:** `GEN_STOPWORDS` (mit Endungs-Abgleich über `genStopBase`, also „große"→„groß") deckt Füllwörter, Mengenangaben, Grundzutaten (Mehl, Eier, Milch, Zucker …) und Kategorie-Tags (vegetarisch, Nachtisch, Ofen …) ab. Neue unsinnige Ideen → Wort auf die Stopp-Liste.
- **Auswahl in `dailyIdeas()`:** Score = Tag-Übereinstimmung mit Geschmacksprofil (`userFlavorWords()`: Tags/Zutaten der Rezepte + Tags der geliketen Ideen) + Saison-Bonus (`currentSeason()`). 👎-Gefiltert, 7 Tage nicht wiederholt, max. 4/Tag, kein doppelter Haupt-Tag, Zufallsfenster 12 mit `mulberry32(day)`.
- **Chefkoch-Check:** generierte Ideen (Tag „eigene Idee") werden beim Öffnen geprüft: Chefkoch-Suche via `fetchJinaText` (r.jina.ai). Ein Treffer-Slug zählt, wenn er alle Suchwörter enthält – **nur das erste Wort (Zutat) wird gestummt** (`genStopBase`, ab 5 Zeichen), damit Plural („kartoffeln") auf Singular-Slugs („kartoffel") matcht. bestanden = **mind. 2 Treffer UND ≥ 40 % aller Result-Slugs** (Schwelle kalibriert an echten Chefkoch-Seiten: Nonsens „ohne pfanne" 7 %, „ohne auflauf" 30 %; echte Ideen 52–87 %). Chefkoch zeigt bei Quatsch-Suchen populäre Rezepte, und Slugs wie „reispfanne-ohne-vorkochen" täuschen den Ein-Treffer-Check. Nicht bestanden → Karte verschwindet, Idee 14 Tage ausgeschlossen; entfernte Karten werden aus der Bench (`webIdeaBench`) ersetzt. Auch der gespeicherte Tageslos-Pfad (`web-ideas-picks-v1`) respektiert den Bad-Cache. Katalog-Ideen werden nicht geprüft. Google ist nicht prüfbar (blockt automatisierten Zugriff).
- **Bilder:** Wikimedia-Commons-API (`origin=*`, CORS offen). Englische Suchbegriffe (`en`) treffen deutlich besser als deutsche Mehrwort-Suchen. Fallback-Kette en → q → erstes Wort; Fehlversuche werden nicht negativ gecacht; Anfragen gestaffelt. Emoji-Kachel als Fallback, Foto nur bei `onload` darüberlegen.
- **Likes:** eigene Liste (`ideaLikes`/`saveIdeaLikes`), Toggle durch erneutes Klicken; 👎 entfernt den Like. Migration alter 👍-Bewertungen passiert in `ideaLikes()`.

## 📸 OCR-/Screenshot-Import

- Tesseract.js im Browser, Deutsch. **Qualitätsschwelle:** confidence < 55 % oder kein sinnvoller Text → Felder leer + Warnung statt Müll.
- **Bildvorverarbeitung** (`prepareOcrImage`) vor der Erkennung: kleine Bilder bis 2-fach hochskalieren (Ziel ~1400 px lange Seite); bei mittlerer Helligkeit < 140 automatisch invertieren **und** Kontrast verstärken (Faktor 1.4 um 128) – dunkle, gestylte Karten mit heller Schrift werden so deutlich besser gelesen.
- Zeilen-Filter (in dieser Reihenfolge wichtig): `ocrStatusJunk` (Statusleisten „13:41 …", ©/®/™, „Screenshot/Bildschirmfoto", symbol-lastige Zeilen, Portionsangaben wie „Für 1 Portion"/„1 Portion") → `cleanOcrLine` (normalisiert auch OCR-Einheitenfehler nach der Menge: 2EU/2EB/2EC/2EL → „2 EL") → `plausibleIngredient`/`plausibleStep` → Titel nur über `plausibleTitle` und **nur aus dem Kopfbereich vor dem ersten Abschnitts-Header** (kein Sektions-Header, keine Mengen, keine Deko-Zeichen; sonst Feld leer lassen).
- **Fortsetzungszeilen:** kleingeschriebene Zeilen bzw. Zeilen nach einer Fortsetzung werden an die vorherige Zutat angehängt (auch in Layouts ohne Abschnitts-Überschrift). Eine Zeile mit Mengen-Erkennung (`ING_RE` **oder** `AMOUNT_LIKE_RE` – letztere fängt OCR-Sonderzeichen wie „% TL …" ab) startet immer eine **neue** Zutat und beendet die Fortsetzungskette; eigenständige Zutaten ohne Menge (Salz, Pfeffer) bleiben getrennt.
- Einheiten-Wörterbuch `UNIT_WORDS` und `ING_RE` erkennen Mengen + Einheit + Name; vorhandene Schritt-Nummerierung wird übernommen.
- Link-Import nutzt strukturierte Daten (JSON-LD) bevorzugt, sonst Proxys (`PROXIES`-Array) bzw. `fetchJinaText` als Textdienst-Fallback. Beides kann blockiert sein – dann ist Screenshot-Import der Weg.

## Bekannte Stolperfallen (mehrfach gebissen)

1. **CSS-Spezifität:** `.hidden { display: none !important; }` ist global gehärtet, weil spätere `display: flex`-Regeln `.hidden` zweimal überstimmt haben (Lightbox- und Menü-Bug). Neue Regel mit `display:` immer gegen `.hidden` prüfen.
2. **Mobile-Dialoge:** `#detail-dialog` und `#web-dialog` gehen bei max-width 640px auf Vollbild (`100dvh`). Aktions-Buttons in `.sugg`-Karten sind auf Mobil kompakt (`.sugg-actions` in der 640px-Media-Query) und brechen nicht um – die Reihe braucht nur ~250 px.
3. **Zeit/Portionen sind optional** – keine Defaultwerte (30 min / 2 Portionen) setzen; Umrechnungen mit Factor-1-Guards. „Hinzugefügt am"-Datum ist editierbar, kein Auto-„heute" beim Import alter Rezepte.
4. **Doppelte Definitionen beim Ausschneiden von Codeblöcken für Tests:** Funktionen wie `currentSeason`/`GEN_TEMPLATES` liegen zwischen anderen Markern – beim Extrahieren für Node-Simulationen auf Doppel-Vorkommen achten.
5. **Externe Dienste:** Commons und r.jina.ai sind rate-limitiert → Staffelung (Timeouts/`sleepMs`), Retry, keine Negativ-Caches, fehlertolerant bleiben (Karte/idea bleibt stehen, wenn ein Check scheitert).

## Konventionen

- Sprache der UI und Commits: Deutsch. Commit-Stil: kurzer prägnanter Satz, Themenbereich vorangestellt („Web-Ideen: …", „OCR-Import: …").
- Branches: `vibe/<slug>-<suffix>` (Suffix der jeweiligen Sitzung, z. B. `04b7f4`).
- Keine neuen Dependencies ohne zwingenden Grund – das Projekt lebt davon, eine einzige Datei zu sein.
- Alles, was dauerhaft sein soll, gehört in `main` (gemergte PRs) oder in diese Datei – nicht in Sitzungs-Sandkästen.
