# Wunschzettel

Eine einzelne Seite (`index.html`) ohne Abhängigkeiten, die nur im Browser läuft.

## Wünsche ändern

Alle Wünsche stehen in `index.html` in dem Block, der mit
`<script type="application/json" id="wishdata">` beginnt. Jeder Wunsch ist eine Zeile:

    {"name":"Beispiel","price":25,"cat":"Küche","note":"Rot","link":"https://..."}

- `price`: Zahl ohne Euro-Zeichen, oder `null`, wenn der Betrag offen ist
- `plabel`: optionaler Preistext, zum Beispiel `"ab 999 €"`
- `done`: `true` ergänzen, um einen Wunsch als „Schon besorgt“ auszugrauen
- Zwischen zwei Wünschen steht ein Komma, nach dem letzten keines.
