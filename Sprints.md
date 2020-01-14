## 1. Sprint(15.10.19 - 29.10.19):
Der erste Sprint verläuft noch ohne Punkteplanung.<br>
### Ziele:<br>
* Wiki erstellen.
* Kanban-Board einrichten.
* Recherche zu Netzwerk Assets.
* Git Workflow ausarbeiten.
* Mit benötigten Technologien auseinandersetzen.
* Mockup erstellen.<br>
### Ergebnisse:
* Mockup: <br>
![](images/Mockup1.png)
![](images/Mockup2.png)
![](images/Mockup3.png)


* Recherche zu Netzwerk Assets:<br>
Unter Absprache mit dem Framework Team wird Mirror als Netzwerk Asset verwendet.
Zunächst kam noch DarkRift2 in als Netzwerk Asset in Betracht, dieses wurde allerdings unteranderem aufgrund dessen ausgeschlossen, das es mit der aktuellen Version Probleme gab.<br>
Mirror: Die Transportschicht lässt sich unter Mirror laut Dokumentation flexibel austauschen( Telepathie wird hier für TCP verwendet).<br> Besonders für Multiroom Anwendungen soll Mirror gut geeignet sein.
* Git-Workflow:<br>
  1.Repository geclonen:<br>
  ```https://github.com/thm-mni-ii/SWTP_WS19-20_game.git```
  2.Nach updates suchen:<br>
  ```git pull```<br>
  3.Issue-Branch erstellen und auf diesen wechseln:<br>
  ```git checkout -b issue-branch```<br>
  4.Auf Issue-Branch veränderungen adden, commiten und pushen:<br>
  ```git add *```<br>
  ```git commit -m "small changes"```<br>
  ```git push```<br>
  5.pull request zum Master Branch im Browser erstellen
## 2. Sprint(29.10.19 - 12.11.19):
### Ziele:<br>
* Finden passender Assets für das Spiel. Sollten in angemessener Zeit keine Assets zu finden sein, sollten vorläufig Platzhalter Assets verwendet werden.<br>
Punkteplanung: 3

* Erstellung eines Sprint Backlogs anhand des SWTP GoogleDocs.<br>
Punkteplanung: 13

* Erstellung eines Domänen Diagramms unter besonderer Beachtung, welche Daten überdas Netzwerk transportiert werden müssen. <br>
Punkteplanung: 8

* Auseinandersetzen mit den zuverwendenden Netzwerkassets.<br>
Punkteplanung: 13

* Datenbankanforderungen definieren.<br>
Punkteplanung: 8


### Ergebnisse:
* [Sprint Backlog & UML Diagramm](https://github.com/thm-mni-ii/SWTP_WS19-20_game/wiki/Sprint-Backlog)
* Datenbankanforderungen: Die ersten Anforderungen an die Datenbank halten sich recht überschaubar.<br> Es werden Fragensätze im JSON Format benötigt. Weiterhin wird ein Player Objekt benötigt, welches eine Umsetzung des Players aus dem UML Diagramm des Pflichtenheftes darstellt.
## 3. Sprint(12.11.19 - 26.11.19):<br>
### Ziele:<br>
* Erstellung des HUD für das Spiel: Dieses beinhaltet unteranderem den Score der Spieler, einen Timer, die gestellte Frage und die Spielernamen.<br>
Punkteplanung: 8

* Erstellung des Graphical User Interfaces: Dieses soll ein Menü, die Texteingabe, das Spielfeld bzw. den Tisch und die Karten beinhalten. <br> Punkteplanung: 13

* Umsetzen des UML Domänen Diagramms: Erstellen der grundlegenden Skripte aus Basis des zuvorgefertigten Domänen Diagramms.<br>Punkteplanung: 20

### Ergebnisse: 

* Umsetzen des UML Domänen Diagramms:
  * Probleme : Da als Format für die Fragensätze JSON gewählt wurde, muss dieses auch serialisiert und deserialisiert werden. Hier traten einige Probleme auf, die auf die nicht korrekte Dokumentation einiger Assets zurück zuführen sind. In der Dokumentation wurde vermerkt das die Namen der JSON Felder nicht mit denen des Objekts als das Deserialisiert werden soll übereinstimmen müssen, sondern das hier lediglich die Reihenfolge eine Rolle spielt. Genau dies ist allerdings nicht der Fall gewesen. Die Namen der Felder spielen sehr wohl eine Rolle.
  * Player-Klasse: Der Klasse wurden die im URL Diagramm vorgegebenen Felder zugewiesen. Weiterhin wurden Methoden zum Laden von Spieler Daten aus eineer JSON Datei als auch Getter und Setter definiert. 
  * Card-Klasse:  Der Klasse wurden die im URL Diagramm vorgegebenen Felder zugewiesen. Weiterhin wurden Getter/Setter, eine Methode zum hinzufügen von playerGuesses und Methoden zum serialisieren/deserializieren von Karten hinzugefügt.
  * QuestionSet-Klasse: Der Klasse wurden die im URL Diagramm vorgegebenen Felder zugewiesen. Weiterhin wurden Getter/Setter, eine Methode zum Mischen der Karten innerhalb des Sets, eine Methode zum löschen einer Karte aus dem Set und Methoden zum serialisieren/deserializieren von Karten hinzugefügt. 
  * Anmerkungen: Die Methoden zum Serialiseren/Deserialisieren sind noch nicht endgültig. Diese verwenden momentan noch einen genauen Pfad zu einer JSON Datei. Später solle diese in Verbindung mit Mirror genutzt werden.
## 4. Sprint(26.11.19 - 10.12.19):<br>
### Ziele:<br>
* Erstellung eines Gamemanagers: Dieser ist unter anderem verantwortlich für den Start des Spiels.<br>
Punkteplanung: 20
* Erstellung des Playermanagers: Der Playermanager ist unteranderem für die Spielerverwaltung zuständig.<br>
Punkteplanung: 13
* Präsentation: Die Präsentation soll in der Woche vom 09 bis zum 15.12.19 stattfinden ( für die Präsentation ist aufgrund des von der Gruppe selbst zudefinierenden Umfangs nicht in der Punkteplanung mit inbegriffen).


### Ergebnisse:
Die Funktionen für den GameManager und PlayerManager wurden zunächst gemäß des Spielsablaufs wie folgt festgelegt:
* GM lädt Fragenset

**Startphase:**<br>
* GM lädt Frage und schickt sie an PM
  * void NextQuestion()
  * pm.BroadcastQuestion()
* PM verteilt Frage an Player
  * void BroadcastQuestion(Question question, float time)
* Spieler antworten
  * pm.RegisterAnswer(Card answer)
  * wenn timer = 0: Antwort = Input auf Karte
* PM leitet Antworten an GM weiter
  * wenn alle Spieler geantwortet haben oder timer = 0
  * gm.HandleAnswers(Card answer)
* GM speichert Antworten mit PID
  * void HandleAnswers(Card answer)
* Bei Ablauf des Timers oder vollzähliger Antworten:
  * Timer = 0
  * Nächste Phase
 
**Antwortphase:**
 
* GM verteilt über PM alle Antworten
  * pm.BroadcastAnswers(List<Card> answers)
* Antworten werden lokal dargestellt
  * player.ShowAnswers(List<Card> answers)

* Spieler stimmen ab ob Karten gleichwertig sind:
  * pm.RegisterEqualVote(List<Card> vote);
* PM leitet votes an GM weiter:
  * gm.RegisterEqualVotes(List<Card> votes);
* Spieler voten
  * pm.RegisterVote(Player player, Card answer)
* PM leitet Playervotes an GM weiter
  * gm.RegisterVotes(List<Card> answers)


**Punktephase:**<br>
* GM verteilt abhängig von Votes Punkte
  * void GiveOutPoints()
* GM schickt neues Scoreboard an PM
  * pm.BroadcastScores(List<Player> players)
* GM checkt, ob Frage(n) übrig, GM checkt, ob Rundenanzahl erreicht
  * löscht Frage aus dem Set
  * löscht Frage aus dem Set
  * void RoundEnd()

Beim zusammenfügen der einzelnen Branches, traten jedoch einige Probleme auf, was die Funktionalität anbelangt.<br>Dadurch das jeder auf seinem eigenen Branch kleine Eigenheiten hatte, vorallem was die Klassen betrifft die Serialisiert werden müssen, kam es zu einigen Problemen. Hier wäre es eventuell besser gewesen, PlayerManager und GameManager in kleineren Abschnitten vorher schon zu mergen und zu testen.

## 5. Sprint(10.12.19 - 14.01.20):<br>
### Ziele:<br>

* Erstellung einer Singleplayer Betaversion des Spiels<br>
Punkteplanung: 20
* Einbinden der Netzwerkkomponenten mit Mirror.<br>
Punkteplanung: 20
* Einbinden von Firebase:
Punkteplanung: 8
* Moodboard<br>
(Kam während der Zwischenpräsentation auf, deswegen nicht in der Punkteplanung berücksichtigt).
### Ergebnisse:

**Singleplayer Betaversion:**<br>
Die Singleplayer Betaversion ist für Windows und Linux absofort als Release verfügbar (Stand 13.01.2020). Hierbei wird ein vorgefertigtes Fragenset mit 5 Fragen aus einer JSON Datei geladen und dem Spieler vorgelegt. Nach Ablauf der 5 Fragen wird dem Spieler ein das Scoreboard ausgegeben. Da es sich um die Singleplayer Version handelt wurde zunächst nur der erste Timer zum Abgabe der flaschen Anwtort zum Testen der Funktionalität verwendet. Beim builden des Spiels traten einige Fehler auf die im Zusammenhang mit dem Json.Net Asset standen. Dieses erfordert nämlich, das man in Unity unter Project Settings->Player->Other Settings-> Configuration -> Api Compatability Level* das Projekt auf .NET 4.x einstellt.<br>Ein Problem welches nicht sofort ersichtlich ist.

**Moodboard Version 1**:<br>
![](images/20200113_Dixit_Moodboard.png)

**Integration von Firebase:**<br>
Es wurde eine auf Firebase basierende Datenbank angelegt. Diese beinhaltet zum Zeitpunkt des Sprintendes ein QuestionSet mit fünf verschiedenen Fragen sowie einige User, die derzeit jedoch noch keine Verwendung finden.
Zum Auslesen der Datenbank wird der [Rest Client for Unity](https://github.com/proyecto26/RestClient) verwendet. Damit wird ein GET-Request an die Datenbank geschickt, die das gewünschte QuestionSet als JSON-Datei zurückgibt. Im Programm wird dieses dann weiterverwendet.

## 6. Sprint(14.01.20 - 11.02.20):<br>
### Ziele:<br>

* Synchronisation des Spiels(Client-Server)<br>
Punkteplanung: 8
* Spiel für 3-5 Spieler anpassen<br>
Punkteplanung: 8
* Unterfunktionen für den Mehrspielermodus anpassen/hinzufügen (z.B Timer in Voting+ Answerphase)<br>
Punkteplanung: 5
* Visuelle Hervorhebung und verschönern des Spiels<br>
Punkteplanung: 5
