# Meine Wunschliste

Eine responsive, statische Wunschliste mit HTML, CSS und Vanilla JavaScript.

## Veröffentlichen

Entpacke das Archiv und ziehe den Ordner mit `index.html`, `styles.css`, `app.js`, `wishes.json` und `assets/` auf [Netlify Drop](https://app.netlify.com/drop). Beim Git-Import setzt die enthaltene `netlify.toml` das Veröffentlichungsverzeichnis auf den Projektordner. Ein Build-Kommando entfällt.

## Wünsche pflegen

Öffne die separate Datei `pastell-wunschlisten-editor.html` im Browser. Wähle die Projektdatei über **JSON öffnen**. Füge Wünsche hinzu oder bearbeite vorhandene Einträge. Mit **JSON speichern** aktualisierst du die ausgewählte Datei, wenn der Browser Schreibzugriff erlaubt. Falls du einen Download erhältst, ersetze damit die `wishes.json` im Website-Ordner. Lade den Ordner anschließend erneut bei Netlify hoch.

Die Wünsche verwenden dasselbe JSON-Format wie die dunkle Variante. Die Reihenfolge der Einträge bestimmt die Standardsortierung. `price` ist eine Zahl, `image` ein relativer Pfad oder Bildlink und `url` der Shop-Link. Felder außer `name` können entfallen. Verwende dieselbe Währung für vergleichbare Preise.

Die acht Beispielwünsche enthalten mit ImageGen erstellte Studioaufnahmen auf Weiß. Preise sind Beispiele und die Links öffnen passende Shopsuchen.

## Lokale Vorschau

Starte im Projektordner einen statischen HTTP-Server, zum Beispiel mit `python -m http.server 8000`. Öffne dann `http://localhost:8000` im Browser. Die Website lädt ihre Daten per HTTP oder HTTPS.

