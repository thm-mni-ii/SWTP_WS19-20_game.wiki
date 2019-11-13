## Spielprinzip:
Das Lern-MMO folgt einem einfachen Spielprinzip, welches sich an Gesellschaftsspielen wie **Dixit** oder **der wahre Walter** orientiert. <br>Dabei wird eine Frage gestellt bzw. ein Satz mit Aussparungen vorgegeben. Jeder Mitspieler muss nun darauf eine passende Antwort geben, die zwar richtig klingt, jedoch nicht korrekt ist.<br> Hat jeder Spieler seine Antwort abgeben werden nun die gesammelten Antworten aufgedeckt. Ab diesem Punkt ist nun das Wissen der Spieler gefragt. Nun hat jeder die Chance, auf diejenige Antwort zu tippen, die vermeintlich richtig ist. <br>Nur bei einem richtigen Tipp gibt es Punkte.


## Unity & Git:
Bei der Verwendung von Git und Unity können einige Probleme auftreten, unteranderem spezifische Merge Conflicts oder fehlende Szenen. Um diesen Problemen aus dem Weg zugehen, bieten es sich an : 

* Ein unityspezifisches **.gitignore** file zu erstellen.
* Die Speicherung von Unity Dateien von binär auf textbasiert umzustellen.
* **Git LFS** zuverwenden, wenn innerhalb der Projektes große Dateien vorhanden sind (z.B. 3D Modelle).


Welche Probleme es noch gibt und wie man diese vermeidet findet man [hier.](https://thoughtbot.com/blog/how-to-git-with-unity)
## Branches:
Innerhalb des Projekts werden 3 verschiedene Branch Arten verwendet:
* Master Branch
* Issue Branch

Auf dem Master Branch soll sich, sofern schon vorhanden, immer eine funktionsfähige Version des Spiels befinden. 
Für das Bearbeiten von Issues wird ausgehend vom Issue ein neuer Branch erstellt. Auf diesem Branch wird dann das jeweilige Issue bearbeitet. Issues werden mit dem Masterbranch nur mittels pull-request gemergt.


## 1.Sprint(15.10.19 - 29.10.19):
Der erste Sprint verläuft noch ohne Punkteplanung.<br>
Ziele:
* Wiki erstellen.
* Kanban-Board einrichten.
* Recherche zu Netzwerk Assets.
* Git Workflow ausarbeiten.
* Mit benötigten Technologien auseinandersetzen.
* Mockup erstellen.
Ergebnisse:
* Mockup: <br>
![](images/Mockup1.png)
![](images/Mockup2.png)
![](images/Mockup3.png)
## 2.Sprint(29.10.19 - 12.11.19):
Ziele:
* Finden passender Assets für das Spiel. Sollten in angemessener Zeit keine Assets zu finden sein, sollten vorläufig Platzhalter Assets verwendet werden.<br>
Punkteplanung: 3

* Erstellung eines Pflichtenhefts anhand des SWTP GoogleDocs.<br>
Punkteplanung: 13

* Erstellung eines Domänen Diagramms unter besonderer Beachtung, welche Daten überdas Netzwerk transportiert werden müssen. <br>
Punkteplanung: 8

* Auseinandersetzen mit den zuverwendenden Netzwerkassets.<br>
Punkteplanung: 13

* Datenbankanforderungen definieren.<br>
Punkteplanung: 8

## 3.Sprint(12.11.19 - 26-11-19):

* Erstellung des HUD für das Spiel: Dieses beinhaltet unteranderem den Score der Spieler, einen Timer, die gestellte Frage und die Spielernamen.<br>
Punkteplanung: 8

* Erstellung des Graphical User Interfaces: Dieses soll ein Menü, die Texteingabe, das Spielfeld bzw. den Tisch und die Karten beinhalten. <br> Punkteplanung: 13

* Umsetzen des UML Domänen Diagramms: Erstellen der grundlegenden Skripte aus Basis des zuvorgefertigten Domänen Diagramms.<br>Punkteplanung: 20