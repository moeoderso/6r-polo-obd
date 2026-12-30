[README.md](https://github.com/user-attachments/files/37016352/README.md)
# Polo Bordcomputer

Eine kleine Web-App, die Live-Daten aus dem Auto auf dem Handy anzeigt. Gebaut für den VW Polo 6R 1.4 (63 kW, Benzin).

> **Stand:** Bisher nur mit einem simulierten Adapter getestet, noch nicht im echten Auto.

## Was die App anzeigt

- Durchschnittsverbrauch und Momentanverbrauch
- Kühlmitteltemperatur
- Öltemperatur, falls das Auto sie sendet
- Geschwindigkeit und gefahrene Kilometer

## Was du brauchst

1. **OBD-Adapter:** ELM327-kompatibel und mit **Bluetooth LE**, zum Beispiel Vgate iCar Pro 2S oder OBDLink CX. Adapter mit WLAN oder nur klassischem Bluetooth funktionieren nicht.
2. **Passender Browser:**
   - iPhone: [Bluefy](https://apps.apple.com/de/app/id1492822055) (Safari kann kein Web-Bluetooth)
   - Android: Chrome
3. **Internet** beim Öffnen der Seite. Sie muss über `https://` aufgerufen werden.

## So startest du

1. Adapter in die OBD-Buchse des Autos stecken.
2. Zündung einschalten oder Motor starten.
3. Bluetooth am Handy einschalten. Den Adapter nicht in den Bluetooth-Einstellungen koppeln, die App verbindet sich selbst.
4. Die App-Adresse in Bluefy oder Chrome öffnen.
5. Auf **Verbinden** tippen und den Adapter auswählen.

Der Durchschnittsverbrauch erscheint nach etwa 300 Metern. Ohne Adapter kannst du dir die App mit **Demo** ansehen.

Geht das Display während der Fahrt aus, stell am iPhone unter „Anzeige & Helligkeit“ die automatische Sperre auf „Nie“.

## Verbrauch kalibrieren

Der Verbrauch wird je nach Auto aus Sensorwerten geschätzt. So wird er genauer:

1. Volltanken und in der App den **Tankzähler zurücksetzen**.
2. Die Tankfüllung mit laufender App fahren.
3. Wieder volltanken, dann getankte Liter und Kilometer laut Tacho unter **Verbrauch kalibrieren** eintragen.

## Öltemperatur

Viele VW senden die Öltemperatur nicht als Standardwert. Unter **Öltemperatur suchen** probiert die App im Stand einige VW-eigene Leseabfragen. Ob der Motor darauf antwortet, ist nicht sicher. Prüfe einen Treffer bei kaltem Motor: Er sollte ungefähr zur Außentemperatur passen.

## Wenn etwas nicht klappt

| Problem | Lösung |
|---|---|
| „Dieser Browser kann kein Bluetooth“ | Seite in Bluefy (iPhone) oder Chrome (Android) öffnen |
| Adapter wird nicht gefunden | Bluetooth LE prüfen, Adapter neu einstecken, andere OBD-Apps schließen |
| „Keine Daten. Zündung an?“ | Zündung einschalten und kurz warten |
| Anderes Problem | **Diagnoseprotokoll** öffnen und kopieren, es hilft bei der Fehlersuche |

## Sicherheit

- Die App nur im Stand bedienen, nicht während der Fahrt.
- Handy so befestigen, dass es die Sicht nicht verdeckt.
- Adapter abziehen, wenn das Auto länger steht, sonst kann er die Batterie entladen.
- Die App fragt nur Werte ab. Sie ändert keine Einstellungen am Auto und löscht keine Fehler.

## Datenschutz

Fahrdaten und Kalibrierung bleiben im Browser auf deinem Handy. Die App schickt sie nirgendwohin.

---

Privates Projekt ohne Verbindung zu Volkswagen. Nutzung auf eigene Gefahr.
