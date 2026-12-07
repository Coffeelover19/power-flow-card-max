# Power Flow Card Max

Persönlicher Fork der [Power Flow Card Plus](https://github.com/flixlix/power-flow-card-plus) von flixlix (MIT-Lizenz).

Unterschiede zum Original:

- Kartentyp `custom:power-flow-card-max`, damit sie neben dem Original laufen kann.
- Bis zu **10** Einzelgeräte (`entities.individual`) statt 4, alle mit eigener Flusslinie zum Haus.
- **Feste Position** pro Gerät mit `position: 1` bis `10` (1 links oben, 2 links unten, 3 rechts oben, 4 rechts unten, 5 und 6 die nächste Spalte rechts, und so weiter). Geräte ohne `position` füllen die freien Plätze nach Verbrauch: der höchste Verbrauch liegt am nächsten am Haus.
- Auf schmalen Karten werden zuerst nur die Geräte-Kreise rechts vom Haus kleiner. Netz, Solar, Batterie und Haus bleiben so lange wie möglich groß.

Quellcode: [Coffeelover19/flixlix-cards-max](https://github.com/Coffeelover19/flixlix-cards-max). Dieses Repo enthält nur die gebaute Datei für HACS.

Die Konfiguration entspricht der des Originals, siehe dessen Dokumentation.
