# AGENTS.md – Projektwissen für Agenten-Sitzungen

Diese Datei ist das gesammelte Vorwissen aus den Entwicklungs-Sitzungen zu dieser Rezeptsammlung.
Lies sie, bevor du Änderungen an `index.html` machst. Die Feature-Sicht für die Nutzerin steht im README.md.

## Was dieses Projekt ist

- **Eine einzige `index.html`** (statisch, ~2700 Zeilen): keine Build-Schritte, keine Abhängigkeiten, kein Backend.
- Live unter https://marion1232.github.io/Rezeptsammlung/ – GitHub Pages baut `main` nach jedem Merge in **~1 Minute** neu.
- Die Nutzerin (Marion, nicht-technisch) **merged PRs selbst** mit einem „Merge pull request"-Klick und testet danach. Kommunikation auf Deutsch.

## PR-Disziplin (gelernt Dez. 2026)
- **PRs erst als fertig melden, wenn alles committet und gepusht ist.** Nachbesserungen bekommen einen eigenen neuen PR (eigene Nummer, eigener Branch), nie still denselben.
- **Vor jedem Push auf einen bestehenden Branch den PR-Status prüfen**: `gh pr view <Nr> --json state`. Ist der PR gemerged/geschlossen, ist der Branch beendet – neue Änderungen immer auf einem **neuen Branch von `origin/main`**, niemals auf den alten Branch pushen.
- Nach einem Merge gehört kein Commit mehr auf den alten Branch (wäre verwaist: nicht in `main`, nicht in einem offenen PR).
- Jede Push-/PR-Aktion vorher ankündigen und danach explizit melden, was gepusht wurde. Bei Unsicherheit über den PR-Status kurz nachfragen statt raten.

## Architektur & Datenhaltung

- Alle Daten im Browser-`localStorage` (pro Gerät, kein Account). Sicherung über Export/Import als JSON-Datei.
- Wichtige Keys:
  - `rezeptesammlung.v1` – Rezepte; `rezeptesammlung.plan.v1` – Wochenplan
  - `web-ideas-history-v1` – Titel → Tag der letzten Vorschläge (7-Tage-Gedächtnis gegen Wiederholungen)
  - `web-ideas-rating-v1` – nur noch 👎 (Titel → −1); 👍 leben separat
  - `web-ideas-likes-v1` – Merkliste/Gelikte Ideen (Array von Titeln); fließen ins Geschmacksprofil
  - `web-ideas-own-v1` – eigene Ideen der Merkliste (Array `{ title }`); nichts für Score/Profil, nur Sammlung
  - `web-ideas-picks-v1` – das Tageslos (day → Titel); macht die 4 Ideen pro Tag stabil, Likes wirken erst am Folgetag
  - `rezeptesammlung.kochansicht.v1` – abgehakte Kochansicht-Schritte (Rezept-ID → Index-Array); wird beim nächsten Kochen wieder angezeigt
  - `commons-img-cache-v3` – Bild-URLs von Wikimedia (7 Tage OK, 24 h für „nichts gefunden“); wird nur noch von den Web-Ideen-Bildern genutzt (`fetchCommonsImage`)
- Rezept-IDs, Bildverkleinerung (bis 10 Fotos pro Rezept) alles clientseitig.

## 🌍 Web-Ideen

- **Pool:** ausschließlich `WEB_IDEAS` (**100 kuratierte, ausschließlich vegetarische/vegane Einträge**: `{ title, q, en, tags }`; q = deutsche Chefkoch-Suche, en = englische Commons-Bildsuche). Auf Nutzerwunsch sind Fleisch-/Fischgerichte entfernt und durch vegetarische Alternativen ersetzt; bei Gerichten, die klassisch Fleisch enthalten (Eintöpfe, Suppen, gefüllte Paprika …), steht „vegetarisch" in `q`, damit die Chefkoch-Links vegetarische Treffer bevorzugen. **Keine Generierung mehr** – das Prinzip „Zutat/TAG-Wort + Gericht-Template" erzeugte immer wieder Nonsens („Ohne-Pfanne", „Rapsöl-Toast"), und auch Filter/Chefkoch-Checks konnten das nicht zuverlässig abfangen. Neue Ideen immer als kuratierte Katalogeinträge pflegen.
- **Auswahl in `dailyIdeas()`:** Score = Tag-Übereinstimmung mit Geschmacksprofil (`userFlavorWords()`: Tags/Zutaten der Rezepte + Tags der geliketen Ideen) + Saison-Bonus (`currentSeason()`). 👎-Gefiltert, 7 Tage nicht wiederholt, max. 4/Tag, kein doppelter Haupt-Tag, Zufallsfenster 12 mit `mulberry32(day)`. Das gespeicherte Tageslos (`web-ideas-picks-v1`) wird nur wiederverwendet, solange **alle** gespeicherten Titel noch im Katalog existieren und nicht 👎-gefiltert sind – sonst wird neu gewählt (aufräumt alte generierte Titel aus dem Speicher).
- **Bilder:** Wikimedia-Commons-API (`origin=*`, CORS offen). Englische Suchbegriffe (`en`) treffen deutlich besser als deutsche Mehrwort-Suchen. Fallback-Kette en → q → erstes Wort; Fehlversuche werden nicht negativ gecacht; Anfragen gestaffelt. Emoji-Kachel als Fallback, Foto nur bei `onload` darüberlegen.
- **Likes:** eigene Liste (`ideaLikes`/`saveIdeaLikes`), Toggle durch erneutes Klicken; 👎 entfernt den Like. Migration alter 👍-Bewertungen passiert in `ideaLikes()`. Gelikte Titel, die nicht mehr im Katalog sind, werden in der Merkliste still übersprungen. Likes gewichten außerdem den Score **ähnlicher Kataloggerichte**: `likedIdeaWords()` sammelt Tags + Suchwörter der gelikten Ideen, deren Matches in `dailyIdeas()` als Bonus zählen. Bewusst **keine** vollautomatische Katalog-Erweiterung per Like (Nonsens-Risiko) – der Katalog wird manuell kuratiert.

## 🍰 Süß/Herzhaft-Kategorien

- Zwei Badge-Buttons in eigener Leiste (`#catbar`, `renderCatBar()`) **direkt über der Tag-Filterleiste** auf der Startseite filtern die Rezepte; Klick aktiviert, erneuter Klick löst. Zustand in `activeCategory` ('' | 'suess' | 'herzhaft'), „✕ Filter löschen“ setzt mit zurück.
- **Kategorie rein manuell (Marions Entscheidung, Dez. 2026):** Tags haben KEINEN Einfluss mehr auf die Kategorie – keine automatische Tag-Erkennung mehr (`SWEET_TAG_WORDS`/`SAVORY_TAG_WORDS`/`normTag`/`tagMatches` entfernt, wegen Fehlern wie „Süßkartoffel“ → Süß). Einzige Quelle: der Schalter im Rezept-Formular (`form.category`) speichert `category: 'suess'|'herzhaft'` am Rezept; leer = keine Kategorie (Rezept nur in „Alle“). `recipeCategory(r)` liest nur noch `r.category`.
- **Einmal-Migration (`migrateCategories`, Key `rezeptesammlung.kategorien-migration.v1`):** beim ersten Laden nach dem Update werden die alten Tag-Regeln (Listen `CAT_SWEET_WORDS`/`CAT_SAVORY_WORDS` + `catTagMatch` mit exakt/Endungs-Match) einmalig in `r.category` gespeichert (Key `done`), danach nie wieder – ab dann zählt nur der Schalter. Manuell gesetzte Kategorien werden nicht überschrieben.
- Bestehende Rezepte ohne Kategorie erscheinen in keiner Kategorie, bis Marion sie per „Bearbeiten“ zuordnet.

## 👨‍🍳 Kochansicht

- Button „👨‍🍳 Kochansicht“ im Rezept-Detail öffnet ein Vollbild-Overlay (`#cook-view`, KEIN `<dialog>` – das läge über dem Dialog im Top-Layer; deshalb schließt `openCookView` den Detail-Dialog). „✕ Schließen“ zurück zur App. Kopf: eigene Button-Zeile (`#cook-reset`, `#cook-close`, klein, rechtsbündig, sticky) **über** dem Titel (`#cook-title`) – auf dem Handy passen sonst „Schließen“ und „Zurücksetzen“ nicht neben den Titel.
- Zutaten als Liste mit **umgerechneten Mengen** (Faktor aus `detailServings`, wie in der Rezeptansicht – seit PR #76/#79; früher Original-Mengen), darunter die Portionsanzeige `#cook-servings` („🍽 X Portionen“, nur wenn `r.servings` gesetzt – PR #80). Zubereitungsschritte als große abhakbare Zeilen (Checkbox + Durchstreichen). Häkchen bleiben pro Rezept im `localStorage` (`COOK_KEY`) gespeichert; „🔄 Zurücksetzen“ (Reset-Button im Kopf, `#cook-reset`) löscht alle Häkchen des Rezepts und rendert neu (ruft `openCookView` erneut auf).
- „✕ Schließen“ (**`closeCookView`**) kehrt seit PR #76 zurück in die **Rezeptansicht** (`openDetail(id)`), nicht zur App. `openCookView` setzt nur dann `detailServings`, wenn keiner gesetzt ist; die Umrechnung bleibt über Kochansicht ↔ Rezeptansicht erhalten (`detailServings` wird pro Rezept getrackt, Reset nur beim Schließen des Rezept-Dialogs bzw. über den ↺-Button im Mengenumrechner – PR #79).
- **Koch-Timer v2 (PR #90):** Zeitangaben in Schritten stehen als eigene Zeile **unterhalb des Schritts**: `cookStepTime()` liefert pro Schritt die **niedrigste** erkannte Zeit, `COOK_TIME_RE` erkennt auch **Bereiche** wie „2-3 Min“ / „2 bis 3 Minuten“, nimmt die untere Grenze und zeigt sie als Label an („2 Min“, nicht „2-3 Min“); nur ab 30 Sek. Daraus baut `openCookView` eine `.cook-timer-row` (`flex-wrap: wrap` auf `.cook-step`, Row mit `flex-basis: 100%`) mit ⏱-Chip, ✏️-Button und – laufend – den Buttons `−5′ −1′ +1′ +5′` + `⏹` (`cookTimerCtrlSpan`). Läuft über die Registry `cookTimers` (Key `rezeptId:stepIdx`) mit **absoluten Endzeiten** (`endAt`), einen globalen 1-s-Loop (`cookTimerEnsureLoop`/`cookTimerTick`, kein pro-Timer-Intervall mehr; das alte `cookTimerIntervals` ist entfernt) und Persistenz in `cook-timers-v1` – Timer überleben Verlassen der Kochansicht, Sperren und Neuladen; beim Öffnen hängen sich die Chips via Registry wieder ein. Bei 0: Chip grün „⏰ Fertig!“ + dreifacher Piepton (`cookBeep`, WebAudio), nach 30 s Rücksetzen. **Timer-Übersichtsleiste** `#cook-timer-bar` (`renderCookTimerBar`) unter dem Titel zeigt alle laufenden Timer mit Restzeit und eigenem ⏹, auch die anderer Rezepte; Zeilen fremder Rezepte sind anklickbar (`.jump`) und springen per `openCookView(rezeptId)` in deren Kochansicht (Rezept-ID aus dem Timer-Key vor dem Doppelpunkt). ✏️ (`cookTimerEditBtn`) überschreibt die Schrittzeit dauerhaft (Key `cook-timer-overrides-v1`, `rezeptId:stepIdx`) und setzt einen laufenden Timer sofort neu. `e.stopPropagation()` auf Row und Buttons, damit weder Zeile abgehakt noch Checkbox umgeschaltet wird.
- Bildschirm-Wachhalten über die **Wake Lock API** (`navigator.wakeLock.request('screen')`) in `keepScreenAwake()`; nach Tab-Wechsel wird sie über `visibilitychange` neu angefordert. Browser ohne Wake Lock (z. B. älteres iOS-Safari) ignorieren das still – Feature funktioniert trotzdem.

## 💡 Vorschläge (Rezept-Dialog)

- „💡 Vorschläge“ schlägt Rezepte vor, die lange nicht gekocht wurden – **seit PR #77 nur Herzhaft-Rezepte** (Kategorie `herzhaft`); Süß-Rezepte werden nicht vorgeschlagen.

## 📸 OCR-/Screenshot-Import

- Tesseract.js im Browser, Deutsch. **Qualitätsschwelle:** confidence < 55 % oder kein sinnvoller Text → Felder leer + Warnung statt Müll.
- **Bildvorverarbeitung** (`prepareOcrImage`) vor der Erkennung: kleine Bilder bis 2-fach hochskalieren (Ziel ~1400 px lange Seite); bei mittlerer Helligkeit < 140 automatisch invertieren **und** Kontrast verstärken (Faktor 1.4 um 128) – dunkle, gestylte Karten mit heller Schrift werden so deutlich besser gelesen.
- Zeilen-Filter (in dieser Reihenfolge wichtig): `ocrStatusJunk` (Statusleisten „13:41 …", ©/®/™, „Screenshot/Bildschirmfoto", symbol-lastige Zeilen, Portionsangaben wie „Für 1 Portion"/„1 Portion") → `cleanOcrLine` (normalisiert auch OCR-Einheitenfehler nach der Menge: 2EU/2EB/2EC/2EL → „2 EL") → `plausibleIngredient`/`plausibleStep` → Titel nur über `plausibleTitle` und **nur aus dem Kopfbereich vor dem ersten Abschnitts-Header** (kein Sektions-Header, keine Mengen, keine Deko-Zeichen; sonst Feld leer lassen).
- **Fortsetzungszeilen:** kleingeschriebene Zeilen bzw. Zeilen nach einer Fortsetzung werden an die vorherige Zutat angehängt (auch in Layouts ohne Abschnitts-Überschrift). Eine Zeile mit Mengen-Erkennung (`ING_RE` **oder** `AMOUNT_LIKE_RE` – letztere fängt OCR-Sonderzeichen wie „% TL …" ab) startet immer eine **neue** Zutat und beendet die Fortsetzungskette; eigenständige Zutaten ohne Menge (Salz, Pfeffer) bleiben getrennt.
- Einheiten-Wörterbuch `UNIT_WORDS` und `ING_RE` erkennen Mengen + Einheit + Name; vorhandene Schritt-Nummerierung wird übernommen.
- Link-Import nutzt strukturierte Daten (JSON-LD) bevorzugt, sonst Proxys (`PROXIES`-Array) bzw. `fetchJinaText` als Textdienst-Fallback. Beides kann blockiert sein – dann ist Screenshot-Import der Weg.

## 🧾 Formular & Ansichten (Stand: Dez. 2026)

- **„Dazu passt“ im Formular:** Auswahl über Dropdown (`#related-select`) statt Chip-Reihe; gewählte Rezepte erscheinen als entfernbare Chips („✕“) in `renderRelatedChips()`. Bereits verlinkte Rezepte erscheinen beim Öffnen des Formulars und tauchen im Dropdown nicht doppelt auf. Die Verlinkung wirkt weiterhin beidseitig (`syncRelated`).
- **„Dazu passt“ in der Rezeptansicht** (`relatedLinks`): nur 5 Links sichtbar, Rest per „+N mehr“ (gleiche `toggleTags`-Mechanik wie bei Tags).
- **Tags-Regeln:** Formular – aktive (zugewiesene) Tags immer vollständig sichtbar (`renderTagChips`), Vorschläge ergänzen bis 5 gesamt, Rest eingeklappt. Rezeptansicht (`openDetail`) und Karten im Hauptmenü (`render()`): **alle** Tags sichtbar. Tag-Filterleiste Startseite (`renderTagBar`): „Alle“ + 5 Tags, Rest per „+N mehr“; der Zustand `tagBarExpanded` bleibt über Filter-Renderings hinweg erhalten, damit aktive Filter nicht einspringen.
- **Foto-Import:** nur noch über die Startseite („📸 Foto-Import“, Modus `'new'`) und das Bearbeiten-Formular („📸 Text aus Bild ergänzen“, Modus `'append'`). Der frühere Button „📸 Ergänzen“ in der Rezeptansicht und der `'detail'`-Modus des OCR-Dialogs sind entfernt – nicht ohne ausdrücklichen Wunsch wieder einbauen.
- **Eigene Ideen in der Merkliste (Dez. 2026):** Merkliste (`renderLikes`) zeigt über der Eingabezeile „+ Eigene Idee“ auch selbst eingetragene Ideen (`web-ideas-own-v1`, ✍️-Marker, Duplikatschutz gegen Katalog+Likes, case-insensitiv). Aktionen: „🔗 Rezepte“ (Chefkoch-Suche mit dem Titel), „Google“, „🍳 Als Rezept anlegen“ (schließt Merkliste-Dialog, `openForm(null)` + Titel vorbefüllt) und „❌ Weg“. Merkliste-Rendern liegt in `renderLikes()`.
- **Merkliste eigener Dialog im Hauptmenü (Dez. 2026):** Die Merkliste hängt nicht mehr im Web-Ideen-Dialog (kein Toggle mehr, `#btn-likes-view`/`#likes-list` im `#web-dialog` entfernt). Sie ist ein eigener Dialog `#likes-dialog`, geöffnet über den Button `#btn-likes` („⭐ Merkliste“) im Header-Hauptmenü; Öffnen ruft immer `renderLikes()` auf und `likesDialog.showModal()`.
- **Bildvorschlag im Formular ENTFERNT (Dez. 2026):** Das Feature „💡 Beispielbild von Wikimedia Commons“ (automatische Bildvorschläge passend zum Titel) ist auf ausdrücklichen Wunsch von Marion komplett entfernt – die Commons-Suche war für deutsche/regionale Gerichtsnamen (z. B. „Sprudelkuchen“, „Linzer Törtchen“) unzuverlässig, die API dazu rate-limitiert. Fotos kommen weiterhin nur per Upload/Import; **nicht wieder einbauen** ohne neuen Ansatz. Die Commons-Infrastruktur (`commonsSearch`, `fetchCommonsCandidates`, `cacheGet`/`cacheSet`) bleibt für die Web-Ideen-Bilder (`fetchCommonsImage`) erhalten. Auch die „Kein Bild“-Merkliste (`img-suggest-dismissed`) existiert nicht mehr.
- **Einkaufsliste nach Abteilungen (PR #89):** `renderShopItems()` gruppiert die Liste nach Abteilungen (🥬 Obst & Gemüse, 🥛 Milchprodukte & Eier, 🥩 Fleisch/Fisch & Tofu, 🥫 Trockenware & Vorrat, 🧺 Sonstiges). Zuordnung per `shopAisle(item)`:Substring-Match des Zutatennamens gegen `SHOP_AISLES`-Wortlisten (erste Abteilung in Reihenfolge gewinnt), davor greifen `SHOP_AISLE_OVERRIDES` für mehrdeutige Wörter („Paprikapulver", „Passata", „Passierte Tomaten", „Kokosmilch", „Erdnussbutter", … → Trockenware). Nicht erkanntes landet in „Sonstiges". Die Bring!-Übergabe bleibt unverändert (Reihenfolge wie bisher).
- **Zutaten im Formular als freies Textfeld (Dez. 2026, #66):** Ein `<textarea name="ingredients">` statt einzelner Felder/Zeilen – eine Zeile = eine Zutat. Beim Speichern zerlegt `parseIngredientLine` (nutzt `ING_RE` + `UNIT_WORDS`) jede Zeile in `{amount, unit, name}`; das interne Modell bleibt unverändert, damit Umrechnung/Einkaufsliste/OCR weiterlaufen. Rückrichtung: `ingredientsToText()` füllt das Textfeld beim Bearbeiten. Reihenfolge ändern: „↑ Zutat nach oben“/„↓ Zutat nach unten“ (`moveIngredientLine(dir)`) verschiebt die Zeile, in der der Cursor steht (Caret-Position → Zeilen-Index), und setzt den Cursor anschließend auf die verschobene Zeile. OCR-„An Zutaten anhängen“ hängt Zeilen ans Textfeld an. Das alte `.ing-row`-Grid samt `addIngRow`/`parseAmountUnit`/`#btn-add-ing` ist entfernt.

## Bekannte Stolperfallen (mehrfach gebissen)

1. **CSS-Spezifität:** `.hidden { display: none !important; }` ist global gehärtet, weil spätere `display: flex`-Regeln `.hidden` zweimal überstimmt haben (Lightbox- und Menü-Bug). Neue Regel mit `display:` immer gegen `.hidden` prüfen. Gleiches gilt für Media-Query-Overrides gleicher Spezifität: Steht die `@media`-Regel **vor** der Basisregel, gewinnt die Basisregel (bug bei der früheren `.ing-row`-Zeile, PR #45/#46) – Overrides immer **nach** der Basisregel platzieren.
2. **Mobile-Dialoge:** `#detail-dialog` und `#web-dialog` gehen bei max-width 640px auf Vollbild (`100dvh`). Menü-Dropdowns (` .menu-items`) öffnen mit `right: 0` am Button – landet der Button auf Mobil am linken Viewport-Rand („📦 Daten“ als letzte Action in eigener Zeile), läuft das Menü aus dem Bildschirm; deshalb hat es `.menu-left` (`left: 0; right: auto;` in der 640px-Media-Query). Neue Dropdown-Menüs mit diesem Risiko ebenfalls `.menu-left` geben. Aktions-Buttons in `.sugg`-Karten sind auf Mobil kompakt (`.sugg-actions` in der 640px-Media-Query) und brechen nicht um – die Reihe braucht nur ~250 px.
3. **Zeit/Portionen sind optional** – keine Defaultwerte (30 min / 2 Portionen) setzen; Umrechnungen mit Factor-1-Guards. „Hinzugefügt am"-Datum ist editierbar, kein Auto-„heute" beim Import alter Rezepte.
4. **Doppelte Definitionen beim Ausschneiden von Codeblöcken für Tests:** Funktionen wie `currentSeason` liegen zwischen anderen Markern – beim Extrahieren für Node-Simulationen auf Doppel-Vorkommen achten (Brace-Matching-Extraktor statt fester Zeilenzahlen verwenden).
5. **Externe Dienste:** Commons und r.jina.ai sind rate-limitiert → Staffelung (Timeouts/`sleepMs`), Retry, keine Negativ-Caches, fehlertolerant bleiben (Link-Import meldet einen blockierten Abruf statt Müll zu liefern; r.jina.ai wird nur noch für den Link-Import genutzt).

6. **CSS-Klammer-Balance prüfen (Standard-Check nach jeder CSS-Änderung!):** Eine vergessene `}` macht alle Folge-Regeln zu „nur mobil" oder lässt sie komplett fallen – auf dem Handy fiel es tagelang nicht auf, am Desktop fehlten plötzlich `.menu-items`-Verstecken und das ganze `#cook-view`-Styling (Bug Dez. 2026: leere `@media`-Zeile aus PR #68). Check: Python über den `<style>`-Block, `style.count('{') - style.count('}')` muss **0** sein.

## Konventionen

- Sprache der UI und Commits: Deutsch. Commit-Stil: kurzer prägnanter Satz, Themenbereich vorangestellt („Web-Ideen: …", „OCR-Import: …").
- Branches: `vibe/<slug>-<suffix>` (Suffix der jeweiligen Sitzung, z. B. `04b7f4`).
- Keine neuen Dependencies ohne zwingenden Grund – das Projekt lebt davon, eine einzige Datei zu sein.
- **Versionszeile pflegen:** Jeder PR setzt die `.version-line` am Ende von `<main>` auf seine eigene PR-Nummer + Datum („Stand: PR #86 · 27.12.2026“). Der Link dahinter zeigt auf die Commit-Historie – so sieht Marion direkt, welche PRs auf der Seite live sind. Nach jeder CSS-Änderung: Brace-Balance-Check (Stolperfalle „CSS-Klammer-Balance“).
- Alles, was dauerhaft sein soll, gehört in `main` (gemergte PRs) oder in diese Datei – nicht in Sitzungs-Sandkästen.
