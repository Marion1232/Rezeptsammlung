# 🍲 Rezeptesammlung

Eine einzige HTML-Datei zum Verwalten eigener Rezepte – ohne Build, ohne Server, ohne Installation. Einfach `index.html` im Browser öffnen (Doppelklick genügt).

## Features

- **Rezepte anlegen, bearbeiten, löschen** – Zutaten, Schritte, Zeit, Portionen, optionales Foto
- **🍰 Süß / 🍽️ Herzhaft** – drei Buttons direkt über der Tag-Filterleiste filtern die Rezepte nach Kategorie (Süß, Herzhaft, Keine); die Zuordnung machst du im Rezept-Formular (Kategorie-Schalter bei den Tags). Beim Neuanlegen wird die Kategorie automatisch aus den Tags „Süß“/„Herzhaft“ übernommen (exakter Tag-Match) und ist manuell korrigierbar; der „Keine“-Filter hilft beim nachträglichen Zuordnen bestehender Rezepte
- **Tags statt Kategorien** – freie Tags mit Komma trennen (Vorschläge vorhanden), Filter über Tag-Chips (nur 5 sichtbar, Rest per „+N mehr"); aktiver Filter (Tags/Suche) wird mit Trefferzahl über der Liste angezeigt und per „✕ Filter löschen" zurückgesetzt
- **Rezeptbilder** – mehrere Fotos pro Rezept (bis 10), verkleinert gespeichert; Galerie in der Detailansicht (Klick = Vollbild), Vorschau in der Übersicht; ohne Foto ist der Platzhalter in der Rezeptansicht ein Button „Foto hinzufügen“ – ohne Bearbeiten-Formular
- **Foto-Import ohne Bild-Übernahme** – der Text-Import per Screenshot hängt das Bild nicht als Rezeptfoto an; eigene Fotos fügst du im Formular hinzu
- **Tags** – freie Tags, vorhandene Tags erscheinen im Formular als anklickbare Chips (aktive Tags immer sichtbar, Vorschläge eingeklappt); auf Karten und in der Rezeptansicht sind alle Tags sichtbar; Klick auf ein Tag in der Rezeptansicht filtert das Hauptmenü auf diesen Tag
- **Dazu passt** – im Formular per Dropdown-Auswahl: gewählte Rezepte erscheinen als entfernbare Chips, Verlinkungen gelten automatisch in beide Richtungen
- **Mengen-Umrechnung** – Portionsangabe optional; ist sie gesetzt, rechnet die Detailansicht Mengen automatisch um
- **📅 Wochenplan** – Mo–So mit Rezept und Portionen füllen, per Knopfdruck daraus eine Einkaufsliste bauen
- **🛒 Einkaufsliste** – Rezepte mit Portionen zusammenfassen, gleiche Zutaten werden addiert; abhakbar und druckbar; automatisch nach Laden-Abteilungen sortiert (Obst & Gemüse, Milchprodukte, …)
- **Rezept per Foto/Screenshot hinzufügen** – Bild reinziehen oder Strg+V; Texterkennung (OCR, Deutsch) läuft direkt im Browser. Zeilen werden bereinigt und auf Plausibilität geprüft; ist die Erkennung insgesamt zu unsicher (z. B. dunkle, gestylte Rezeptkarten), bleiben die Felder leer statt Müll einzutragen
- **👨‍🍳 Kochansicht** – Button im Rezept: blendet alles Unwichtige aus und zeigt Zutaten plus Zubereitung in großen Schritten zum Abhaken (Häkchen bleiben gespeichert, per „🔄 Zurücksetzen“ wieder löschen); Zeitangaben wie „30 Min.“ oder „2-3 Min.“ erscheinen als klickbarer Timer unterhalb des Schritts – mit Countdown, ±1/±5-Minuten-Korrektur, Stopptaste, Klingeln, Übersichtsleiste, per ✏️ änderbarer Zeit und Fortlauf beim Verlassen der Ansicht; der Bildschirm geht beim Kochen nicht mehr aus (sofern der Browser das unterstützt)
- **Koch-Zähler & Vorschläge** – „🍳 Gekocht!"-Button zählt mit; „💡 Vorschläge" zeigt, was lange nicht mehr gekocht wurde
- **🌍 Web-Ideen (täglich)** – täglich wechselnde Rezept-Ideen aus einem eingebauten Katalog, passend zu Tags und Zutaten der eigenen Rezepte; „Rezepte finden" öffnet die Suche auf Chefkoch (frei zugänglich), dazu ein Google-Link
- **✍️ Eigene Ideen** – in der Merkliste selbst Rezept-Ideen eintragen („+ Eigene Idee“), mit einem Klick als Rezept anlegen
- **Suche & Sortierung** – Volltextsuche über Titel, Tags, Zutaten und Zubereitungsschritte; Treffer in einem Schritt werden auf der Karte angezeigt; Sortierung u. a. nach „häufig gekocht"
- **🔗 Link-Import** – Rezept-URL einfügen; die Seite wird ausgewertet (strukturierte Rezeptdaten wie JSON-LD bevorzugt, sonst Text-Heuristik) und als ausfüllbares Formular angezeigt. Je nach Seite kann der Abruf blockiert sein – dann funktioniert immer Screenshot + Foto-Import
- **📸 Text aus Bild ergänzen** – im Rezept-Formular: erkannte Zeilen an Zutaten oder Zubereitung anhängen oder in die Notiz einfügen
- **Zutaten** – im Formular ein freies Textfeld: eine Zeile = eine Zutat, Menge und Einheit am Zeilenanfang werden automatisch erkannt (z. B. „200 g Mehl“ oder „2 EL Öl“, „Salz“ reicht); die Reihenfolge lässt sich per „↑/↓ Zutat“-Buttons verschieben (die Zeile, in der der Cursor steht, wandert); Portionen-Umrechnung und Einkaufsliste funktionieren wie bisher
- **Zubereitung** – vorhandene Nummerierung (z. B. aus Import) wird übernommen statt doppelt nummeriert; Rezeptansicht schließt auch per Klick daneben
- **Rezeptansicht** – auf dem Handy fast ganzer Bildschirm, deutlicher „✕ Schließen"-Button, Anzeige des Datums, an dem das Rezept hinzugefügt wurde
- **📤 Rezept teilen** – Button in der Rezeptansicht: Titel, Zutaten und Zubereitung als lesbaren Text über den System-Teilen-Dialog (z. B. WhatsApp) teilen oder in die Zwischenablage kopieren
- **🔗 Originalrezept-Link** – optionales Feld in jedem Rezept; beim Link-Import wird die Quell-URL automatisch eingetragen, in der Detailansicht öffnet ein Klick die Original-Seite
- **Notizen** – freies Notizfeld pro Rezept für Anpassungen und Erfahrungen
- **📄 Word/PDF übernehmen** – im Formular „Neues Rezept": Word- (.docx) oder PDF-Datei auswählen, Titel, Portionen, Zutaten und Zubereitung werden automatisch ins Formular gefüllt (gescannte PDFs laufen durch die Bild-Texterkennung); danach kurz prüfen und speichern
- **→ Bring! senden** – fertige Einkaufsliste auf einen Rutsch kopieren/teilen oder **Artikel-für-Artikel-Modus**: jeder Artikel ist ein Button, ein Tipp kopiert genau ihn – zum schnellen Nacheinander-Einfügen in Bring!
- **Versionszeile** – unten auf der Seite steht der aktuelle Stand („PR #86 · Datum“), verlinkt auf die Merge-Historie auf GitHub – so sieht man auf einen Blick, welche PRs auf der Seite live sind
- **Export/Import** – alles als JSON-Datei sichern oder übertragen

## Datenhaltung

- Rezepte liegen im `localStorage` unter `rezeptesammlung.v1`, der Wochenplan unter `rezeptesammlung.plan.v1` – dauerhaft pro Gerät, kein Account nötig
- Alte Daten mit `category`-Feld werden beim Laden automatisch zu `tags` migriert
- Fotos füllen den Browser-Speicher; regelmäßiger **Export** als JSON ist die Sicherung

## Hinweise

- **Bring!-Anbindung:** Bring! hat keine öffentliche Schnittstelle und blockiert direkte Zugriffe aus Webseiten (CORS). Die App übergibt die Liste deshalb per Zwischenablage bzw. mobilen Teilen-Dialog – zuverlässig, ohne dein Bring!-Konto preiszugeben.
- Die **Foto-Texterkennung** lädt einmalig eine OCR-Bibliothek (Tesseract.js) – dafür wird kurz eine Internetverbindung benötigt. Alles andere läuft komplett offline.
- Für eine Online-Bereitstellung (z. B. GitHub Pages) funktioniert die Datei unverändert.
