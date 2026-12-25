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

## Reservierung (optional)

Die Seite kann Wünsche für einen wählbaren Zeitraum (15, 30, 60 Minuten, 6, 12 oder 24 Stunden) reservieren und als gekauft markieren. Dafür braucht sie
einen kleinen Speicher in einer Google-Tabelle (Programm: `reservierung.gs`).

1. Neue Google-Tabelle anlegen, dann *Erweiterungen → Apps Script*, den Inhalt von `reservierung.gs` einfügen und speichern.
2. *Bereitstellen → Neue Bereitstellung → Web-App*, „Ausführen als: Ich“, „Zugriff: Jeder“, bereitstellen und die Berechtigungen bestätigen.
3. Die angezeigte Web-App-Adresse (endet auf `/exec`) in der Datei `config.js` bei `reservationUrl` zwischen die Anführungszeichen einfügen. Die `config.js` bleibt unverändert, wenn die `index.html` später ausgetauscht wird.

Ein Wunsch lässt sich von Hand wieder freigeben, indem die zugehörige Zeile im Tabellenblatt „Reservierungen“ gelöscht wird.
Wird der Programmcode später geändert, muss unter *Bereitstellen → Bereitstellungen verwalten* eine neue Version veröffentlicht werden.
