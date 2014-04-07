##Scrum
Um das Projekt zu managen nutzen wir Scrum. Hierfür haben wir folgende Regeln definiert.

###User Stories
Jedes `Feature` wird `als User Story` in unser Ticketsystem eingepflegt. Dieses folgt folgendem Schema:

```
{Kategorie}-{Index}_{Kurztitel in Englisch}: {User Story Titel}
```

Zum Beispiel:
```
PS-1_Authorization: Als Nutzer möchte Ich...
```

`PS` steht hier für `P`ublizice `S`erver. Die '1', sprich der Index zählt je nach Kategorie hoch. Die nächste PS User Story enthält also eine 2 als Index.

Jede User Story enthält eine ausführliche Beschreibung, sowie Akzeptanz Kriterien 'AC'. Wie z.B.  

```
AC1: Der Nutzer muss sich ...
```

###Git Branches
Jede User Story bekommt ihren eigenen Branch. Dieser bekommt den Namen der User Story ID, also

```
{Kategorie}-{Index}_{Kurztitel in Englisch}
```

In diesem Beispiel also

```
PS-1_Authorization
```

###Commits
Um die Übersicht der Änderungen zu wahren, sollte sooft commited werden wie möglich. Am besten erledigt man einen AC und macht darauf hin einen Commit mit eindeutiger Beschreibung (Deutsch möglich)

###Pull Request
Nach dem Fertigstellen der User Story wird ein Pull Request geöffnet. Dieser wird von einem anderen Entwickler auf Fehler und Qualität geprüft. Wenn alle Dinge ausdiskutiert und verbessert wurden, wird der branch in den `develop` branch gemerged.

