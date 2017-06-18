Braucht man verschiedene Strategien um zusammenliegende Bereich mit den Außenkonturen abzugrenzen. 

1. von oben nach unten teilen die Bereiche bis zu einzigem Sensor.
1. von unten nach oben die Sensoren in gruppen und dann die zusammenführen.
1. jeder einer nach einander


___Kontur beinhaltet:___
* Histogramm, 
* nacheinander folgende Punkte (was ist besser Koordinaten speichern oder verweis auf Sensor? 
Wenn grenzen gehen durch Sensoren dann Verweise sind besser.) Punkt Reihenfolge in **Uhrzeigersinn**

___Block beinhaltet:___ 
* Vektor von Konturen
* Grenzpunkte an Seiten mit Konturnummer (gehört zu Block?, kann über mehrere Seiten durchgehen, auch verweise auf Sensor?). Grenzpunkte erhöhen Geschwindigkeit und es ist nicht notwendig alle punkte durchzugehen.

Konturen zusammenführen:
1. Histogrammen vergleichen;
1. Wenn ja, gleiche Verweise auf Sensoren suchen;
1. Dann die Grenzbereiche vergleichen, oder verweise vergleichen;
1. Verbinden nur wenn mehr ein punkt an grenze liegt.
1. und ab erstes gleiches Verweis (gleiches Punkt), dann punkte vom Zweiten Kontur nehmen;
1. bis wieder gleiches Sensor in Kontur 1 wird gefunden, dann
1. Punkte vom ersten Kontur nehmen
1. und so abwechselnd.

Als erstes Schritt ist die Listen zu zusammenliegenden Sensoren mit gleichen Histogrammen zu erstellen. So zusagen die Pyramide, die in Sensors Set soll schon aufgebaut sein. die hat Position und Level. Positionen (Mitte, links, rechts, oben, unten, oben-links, oben-rechts, unten-links, unten-rechts) eigentlich als Matrix kann man betrachten. 3x3. Berührende Punkte wachsen immer mal 3 mit jedem Level.

Gibt es grenzen und gibt es interne Punkten. Die grenzende Punkte dann kommen zusammen und sollen zusammengeführt werden.
Jedes Grenzbereich wird zusammengeführt. Zusammenkommen Begrenzung und Konturgrenze. Die Stücke zwischen den Punkten mit gleiches Histogramm werden gelöscht und die zwei enden vom Kontur werden zusammengebunden.

__Daten:__

 - Konturen

**Prozeduren:**

- Zusammenführen mit Mitte 8 grenzenden Bereiche (Anzahl den Grenzpunkten variiert).
