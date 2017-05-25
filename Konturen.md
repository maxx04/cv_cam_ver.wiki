Braucht man verschiedene Strategien um zusammenliegende Bereich mit den Außenkonturen abzugrenzen. 

1. von oben nach unten teilen die Bereiche bis zu einzigem Sensor.
1.  von unten nach oben die Sensoren in gruppen und dann die zusammenführen.
1. jeder einer nach einander

Örtlichen Zusammenhang soll schon beim Sensoraufbau aufgebaut werden, dann kommen schichten wo mehrere Sensoren werden zusammengeführt. Also steht die Aufgabe das gleiche Konturen aus dem Satz zusammenführen.

Als erste Schritt die Listen zu zusammenliegenden Sensoren mit gleichen Histogrammen erstellen. So zusagen die Pyramide, die in Sensors Set soll schon aufgebaut sein. die hat Position und Level. Positionen (Mitte, links, rechts, oben, unten, oben-links, oben-rechts, unten-links, unten-rechts) eigentlich als Matrix kann man betrachten. 3x3. Berührende Punkte wachsen immer mal 3 mit jedem Level.

Gibt es grenzen und gibt es interne Punkten. Die grenzende Punkte dann kommen zusammen und sollen zusammengeführt werden.
Jedes grenzbereich wird zusammengeführt. Zusammenkommen Begrenzung und Konturgrenze. Die Stücke zwischen den Punkten mit gleiches Histogramm werden gelöscht und die zwei enden vom Kontur werden zusammengebunden.

__Daten:__

 - Konturen

**Prozeduren:**

- Zusammenführen mit Mitte 8 grenzenden Bereiche (Anzahl den Grenzpunkten variiert).
