## Beschreibung
Als Proof Of Concept entwickeln wir einen Prototypen für eine Webapp. Der Prototyp soll ein Menü und zwei Beispielaufgaben enthalten. Mit dem Menü kann interagiert, und eine Aufgabe gestartet werden. Die Aufgabe wird dann angezeigt und kann bearbeitet werden. Beim richtigen beantworten der Frage wird eine entsprechende Punktzahl zum Score hinzugefügt. Wenn eine Frage falsch beantwortet wurde, wird eine Erklärung angezeigt. 

Wenn die letzte Aufgabe erfolgreich bearbeitet wurde, wird ein finaler Score ausgegeben. Je nachdem, wie gut die Fragen beantwortet wurden, wird entsprechend Feedback an den Nutzer ausgegeben. Bei <50% richtig beantworteten Fragen wird ein negatives Feedback gegeben. Bei >=50% wird ein gutes Feedback gegeben. Bei 100% wird ein perfektes Feedback gegeben.

## Exit-Kriterien
Die Aufgabe kann erfolgreich abgeschlossen werden. Es wird ein Endergebnis angezeigt.

## Fail-Kriterien
Daten aus der Datenbank können nicht richtig interpretiert werden.<br>
Gespeicherte Daten werden beschädigt.<br>
Verbindung zum Server kann nicht hergestellt werden.<br>
Verbindung zum Server dauert länger als 10 Sekunden.<br>
Verbindung zum Server bricht während des Bearbeiten der Aufgaben ab.<br>
Die Schüler verlieren während der Bearbeitens der Aufgabe die Motivation, und brechen während des bearbeitens ab.<br>
Die Schüler werden währene des Schulalltages nicht fertig und haben keine Möglichkeit, die Aufgaben zu Hause weiter zu bearbeiten.

## Fallbacks
Der Fortschritt wird zwischengespeichert, damit bei Verlust der Verbindung nicht immer alle Aufgaben neu bearbeitet werden müssen.<br>
Das System erzählt eine Geschichte, die die Schüler nur zuende erleben können, wenn sie alle Aufgaben bearbeiten.