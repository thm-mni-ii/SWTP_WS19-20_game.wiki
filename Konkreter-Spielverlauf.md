## Konkreter Spielverlauf :<br>
Der Spielverlauf lässt sich grob in 5 Phasen aufteilen: 
* Vorbereitungsphase
* Startphase
* Votingphase
* Antwortphase
* Endphase / Neue Runde

### Vorbereitungsphase:
Diese Phase findet vor der ersten Interaktion des Spieler mit dem Spiel selbst statt.<br>
Es werden 3 - 5 Spieler benötigt um das Spiel zu starten. Die Spieleranzahl wurde so festgelegt, da man bei 2 Spielern eine 50/50 Chance hätte auf die richtige Karte zu tippen und man bei mehr als 5 Karten für jede Runde zulange bauchen würde, was sich negativ auf die UX auswirken würde.<br>
Weiterhin muss in dieser Phase der passende Fragensatz gewählt werden.<br>
Es gibt 2 verschiedene Spielmodi die zur auswahl stehen, entweder spielt man eine fixe Anzahl von Runden oder man spielt den gesamten Fragensatz durch.<br>
### Startphase: 
Die erste Frage wird an alle Spieler verteilt und angezeigt.<br>Nun müssen alle Spieler auf ihre Karte eine möglichst plausibel klingende, aber falsche Antwort schreiben.<br>Die Karten werden eingesammelt wenn die Spieler manuell abgeben oder der nebenbei laufende Timer abläuft.<br>

### Votingphase: 
Die gesammelten Karten werden nun alle Spieler ausgeliefert und aufgedeckt.<br>Die Votingphase zielt darauf ab, die Spieler zu bestrafen, die sich nicht an das Spielprinzip halten.<br>Werden 2 Karten aufgedeckt die beide als richtige Anwort gelten können, können die Spieler durch das Voting System für die Gleichwertigkeit dieser Karten stimmen.<br>Der Spieler dem die gleichwertige Karte zugeordnet wird, kann innerhalb des aktuellen Runde keine Punkte erspielen.

### Antwortphase: 
In dieser Phase tippen die Spieler auf die ihrer Meinung nach vermeintlich richtige Antwort.<br>Bei einem richtigen Tipp bekommt der jeweilige Spieler Punkte.<br>Bei einem flaschen Tipp bekommt der Spieler Punkte, auf dessen Karte getippt wurde.

### Endphase /Neue Runde: 
Abhängig davon ob noch zuspielende Runden verbleiben bzw. der Fragensatz bereitsdurchgespielt ist, tritt nun die Endphase oder die neue Runde ein.<br>
Bei der neuen Runde geht es wieder ab der Startphase weiter.<br>
Bei der Endphase werden die Daten der Spieler auf der Datenbank abgespeichert und das Spiel wird beendet.
