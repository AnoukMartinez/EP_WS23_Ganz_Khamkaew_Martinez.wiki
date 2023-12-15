# PoC 1 : Aufgabenprototyp mit Feedback Funktion
## Risiken die wir behandeln möchten
Schüler\*innen werden nicht genügend vom System motiviert, und brechen die Aufgabe während des Bearbeitens ab.<br>
Lehrer\*innen fehlt fachliches Wissen um Schüler*innen bei Fragen/Problemen zu unterstützen.<br>
Fortschritt ist unübersichtlich für Lehrkräfte und führt dazu, dass das System ungeeignet für eine Bewertung der Schüler\*innen ist.

## Beschreibung
Der Proof of Concept besteht einer sehr simplen Beispielaufgabe. Die Aufgabe besteht aus einem Textfeld in dem eine bestimmte Eingabe gemacht werden soll.

Nach dem Bearbeiten wird ein Feedback ausgegeben, je nachdem ob die Aufgabe richtig oder falsch beantwortet wurde. Beim richtigen Beantworten der Frage wird eine entsprechende Punktzahl zum Score hinzugefügt. Wenn die Frage falsch beantwortet wurde, wird eine Erklärung angezeigt. 

## Exit Kriterium
Die Aufgabe konnte erfolgreich abgeschlossen werden, und es wird ein Feedback angezeigt.

## Fail-Kriterien
Die Applikation crasht während des Bearbeiten der Aufgabe.<br>
Der Nutzer verliert während des Bearbeitens der Aufgabe die Motivation, und bricht die Bearbeitung ab.<br>
Das falsche Feedback wird an den Nutzer zurückgegeben.

## Fallbacks
Eine Fehler wird dem Nutzer angezeigt, in dem der Nutzer darauf hingewiesen wird, dass die Funktion nicht ordnungsgemäß funktioniert, und dass er bitte versuchen soll, das System neu zu starten.

# PoC 2 : Levelauswahl

## Risiken die wir behandeln möchten
Keine Risiken werden behandelt, aber es wird eine wichtige Kernfunktionalität validiert (In diesem Fall die Levelauswahl).

## Beschreibung
Als zwiter Proof of Concept fungiert ein Prototyp für die Levelauswahl. Es wird ein Bild mit drei roten Punkten mit Ausrufezeichen und einem Titel angezeigt. Wenn auf einen der Punkte geklickt wird, wird ein neues Bild passend zu dem Titel angezeigt. Danach wird das Aufrufezeichen von der Übersicht entfernt und durch einen Haken ersetzt.

## Exit Kriterium
Alle Locations wurden besichtigt, und die drei Punkte haben alle einen Haken statt dem Ausrufezeichen.

## Fail Kriterium
Das System reagiert nicht aus das Klicken bestimmter Locations.<br>
Die Location die angezeigt wird, passt nicht zu der Location Beschreibung.<br>
Das Bild für die entsprechende Location wird nicht gefunden.

## Fallbacks
Der Fortschritt wird zwischengespeichert, damit bei Verlust der Verbindung nicht immer alle Aufgaben neu bearbeitet werden müssen.
Eine Fehler wird dem Nutzer angezeigt, in dem der Nutzer darauf hingewiesen wird, dass die Funktion nicht ordnungsgemäß funktioniert, und dass er bitte versuchen soll, das System neu zu starten.<br>
Falls das Bild im System nicht gefunden wird, oder das Gerät zu alt ist um bestimmte Bibliotheken aufzurufe, wird stattdessen ein Text mit einem entsprechendem Hinweis auf den Fehler angezeigt.

# PoC 3 : Erklärungen

## Risiken die wir behandeln möchten
Fragen/Aufgabenstellungen werden nicht von allen verstanden.

## Beschreibung
Der Nutzer kann ein kleines Fragezeichen anklicken, um eine Erklärung zum Bearbeiten eines spezifischen Teilaufgabentypens zu bekommen.

## Exit Kriterium
Der Nutzer konnte erfolgreich auf das Fragezeichen tippen, und es wurde eine Erklärung in einem neuen Popup ausgegeben.

## Fail Kriterien
Das System reagiert nicht auf das Klicken des Fragezeichen Symbols.<br>
Es wird nach dem Klicken keine Erklärung an den Nutzer ausgegeben.<br>
Das Popup mit den Erklärungen ist nach dem Klicken leer.

## Fallbacks
Eine Fehler wird dem Nutzer angezeigt, in dem der Nutzer darauf hingewiesen wird, dass die Funktion nicht ordnungsgemäß funktioniert, und dass er bitte versuchen soll, das System neu zu starten.

