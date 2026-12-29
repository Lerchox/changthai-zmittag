# ChangThai-Zmittag

Kleine Handy-App für die Sammelbestellung beim Foodtruck ChangThai.

- Vornamen einmal erfassen, Menüs pro Person ankreuzen (Gericht, Fleisch/Vegi, klein/gross, Schärfe)
- WhatsApp-Bestellung an ChangThai mit einem Tipp öffnen
- Abrechnung mit Sammelkarten-Rabatt (teuerstes Menü gratis, anteilig verteilt, auf 5 Rappen gerundet)
- Betrag pro Person per WhatsApp oder SMS verschicken

Alle Daten bleiben auf dem eigenen Handy (im Browser-Speicher). Es gibt keinen Server.

## Installieren

Seite öffnen, dann:

- **iPhone (Safari):** Teilen → «Zum Home-Bildschirm»
- **Android (Chrome):** ⋮ → «App installieren» bzw. «Zum Startbildschirm hinzufügen»

Danach startet die App per Icon und funktioniert auch offline.

Inoffizielles Hilfsmittel, nicht von ChangThai.

## Wochenmenü aktualisieren

Das Menü steht in `menu.json`. Neue Woche: Gerichte und Preise anpassen und `version` ändern (z.B. Datum des Montags). Beim nächsten Öffnen übernimmt jede App das neue Menü automatisch.

**Erdnüsse:** Die Wahl «mit / ohne Erdnüsse» gibt es bei jedem Gericht, und die Nachricht nennt sie immer. `"peanuts": true` in `menu.json` legt nur fest, dass «mit» vorgewählt ist. Das gilt für Gerichte, die normalerweise Erdnüsse enthalten: gebratene Reisnudeln und Massaman Curry.

**Fester Preis:** Neben Menü 1 (Curry) und Menü 2 (gebratene Reisnudeln) hat jedes weitere Menü einen festen Preis für klein und gross, z.B. Pad Grapau mit `"small": 16, "large": 18` direkt beim Gericht. Dann entfällt die Wahl von Fleisch oder Vegi.
