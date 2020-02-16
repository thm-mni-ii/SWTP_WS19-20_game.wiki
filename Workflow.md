## Branches:
Innerhalb des Projekts werden 3 verschiedene Branch Arten verwendet:
* Master Branch
* Issue Branch

Auf dem Master Branch soll sich, sofern schon vorhanden, immer eine funktionsfähige Version des Spiels befinden. 
Für das Bearbeiten von Issues wird ausgehend vom Issue ein neuer Branch erstellt. Auf diesem Branch wird dann das jeweilige Issue bearbeitet. Issues werden mit dem Masterbranch nur mittels pull-request gemergt.


## Git-Workflow:<br>
  1.Repository clonen:<br>
  ```https://github.com/thm-mni-ii/SWTP_WS19-20_game.git```<br>
  2.Nach Updates suchen:<br>
  ```git pull```<br>
  3.Issue-Branch erstellen und auf diesen wechseln:<br>
  ```git checkout -b issue-branch```<br>
  4.Auf Issue-Branch veränderungen adden, commiten und pushen:<br>
  ```git add *```<br>
  ```git commit -m "small changes"```<br>
  ```git push```<br>
  5.pull request zum Master Branch im Browser erstellen