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

Gerichte mit Erdnüssen (z.B. Massaman Curry) bekommen in `menu.json` den Eintrag `"peanuts": true`. Dann erscheint beim Bestellen die Wahl «mit / ohne Erdnüsse» (Standard: mit). In der Nachricht steht nur die Abweichung, also «ohne Erdnüsse».
