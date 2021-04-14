# Erkennung Algorithmus

## Problem

Der Nutzer soll Magie per Mauszeiger ala Black & White nutzen können. Dafür müssen wir erkennen ob ein Nutzer ein Zeichen nachgemalt hat. Es muss als ein Pfad geben der zu einen Zauber gehört.

![Pfad](https://github.com/ogt-team/GameJam21/blob/main/002_BWMagic/wiki/bw_magic_001.png)

## Idee 1:

Wir erstellen Polygon um den Pfad. Dann können wir testen, ob der Nutzer in dieser Fläche gemalt hat. 

![Shape around the path](https://github.com/ogt-team/GameJam21/blob/main/002_BWMagic/wiki/bw_magic_002.png)

### Wie erstellen wir diese Fläche?

Gehe alle Punkte des Pfades durch

![Shape around the path](https://github.com/ogt-team/GameJam21/blob/main/002_BWMagic/wiki/bw_magic_003.png)

Beim ersten Punkt, finde den Richtungsvektor (R_V) zum nächsten Punkt und normaliziere diesen.

![Shape around the path](https://github.com/ogt-team/GameJam21/blob/main/002_BWMagic/wiki/bw_magic_004.png)

Flippe den Vector R_V um 180°, multipliziere mit dem Threshold (Mindestabstand von Pfad zum Rand, für leichtere Erkennung) und addiere diese neue Richtung auf den ersten Punkt der Ausgangslinie. Man erhält den ersten Punkt des Polygons.

![Shape around the path](https://github.com/ogt-team/GameJam21/blob/main/002_BWMagic/wiki/bw_magic_005.png) 

Drehe den Richtungsvektor R_V um -90° nach Links und addiere den Vektor auf den ersten Punkt der Ausgangslinie. 
Drehe den Richtungsvektor R_V um 90° nach Rechts und addiere den Vektor auf den ersten Punkt der Ausgangslinie.

Wir erhalten zwei weitere Punkte der Hülle.

![Shape around the path](https://github.com/ogt-team/GameJam21/blob/main/002_BWMagic/wiki/bw_magic_006.png) 

Für alle weitern Punkte der Ausgangslinie aber nicht dem letzten Punkt führe folgende Schritte aus:

- Finde den Richtungsvektor R_V zum nächsten Punkt und normaliziere diesen.

![Shape around the path](https://github.com/ogt-team/GameJam21/blob/main/002_BWMagic/wiki/bw_magic_007.png) 

- Erstelle aus den vorherigen Punkt und dem aktuellen Punkt eine Linie L1
- Erstelle aus dem nächsten Punkt und dem aktuellen Punkt eine Linie L2
- Finde den inneren Winkel ⍺ der beiden Linien

![Shape around the path](https://github.com/ogt-team/GameJam21/blob/main/002_BWMagic/wiki/bw_magic_008.png) 

- Halbiere den Winkel ⍺ und drehe den Richtungsvektor R_V um ⍺/2 links. Addiere den neuen Vector auf den aktuellen Punkt.
- Halbiere den Winkel ⍺ und drehe den Richtungsvektor R_V um ⍺/2 rechts. Addiere den neuen Vector auf den aktuellen Punkt.

Wir erhalten zwei weitere Punkte der Hülle.

![Shape around the path](https://github.com/ogt-team/GameJam21/blob/main/002_BWMagic/wiki/bw_magic_009.png) 

