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

  
