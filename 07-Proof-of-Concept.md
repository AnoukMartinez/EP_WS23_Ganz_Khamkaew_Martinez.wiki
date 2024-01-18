# PoC 1 : Aufgabenprototyp mit Feedback Funktion
## Risiken die wir behandeln möchten
Schüler\*innen werden nicht genügend vom System motiviert, und brechen die Aufgabe während des Bearbeitens ab.<br>
Lehrer\*innen fehlt fachliches Wissen um Schüler*innen bei Fragen/Problemen zu unterstützen.<br>
Fortschritt ist unübersichtlich für Lehrkräfte und führt dazu, dass das System ungeeignet für eine Bewertung der Schüler\*innen ist.

## Beschreibung
Der Proof of Concept besteht einer sehr simplen Beispielaufgabe. Die Aufgabe besteht aus einem Textfeld in dem eine bestimmte Eingabe gemacht werden soll.

Nach dem Bearbeiten wird ein Feedback ausgegeben, je nachdem ob die Aufgabe richtig oder falsch beantwortet wurde. Beim richtigen Beantworten der Frage wird ein positives Feedback angezeigt. Wenn die Frage falsch beantwortet wurde, wird eine Erklärung angezeigt. 

## Exit Kriterium
Die Aufgabe konnte erfolgreich abgeschlossen werden, und es wird ein positives Feedback oder eine Erklärung angezeigt.

## Fail-Kriterien
Die Applikation crasht während des Bearbeiten der Aufgabe.<br>
Der Nutzer verliert während des Bearbeitens der Aufgabe die Motivation, und bricht die Bearbeitung ab.<br>
Es wird kein Feedback an den Nutzer zurückgegeben.<br>
Der Nutzer ändert seine Lösung noch nachträglich um ein positives Feedback zu erhalten.

## Fallbacks
Der Nutzer kann ohne das Bearbeiten der Aufgabe nicht mit der Story fortfahren. Um die Motivation zu unterstützen geben die Hinweise sehr großzügige Tipps, damit die Bearbeitung nicht frustrierend ist.<br>
Ein Feedback wird immer konstant angezeigt, sobald der Nutzer sich entscheidet, seine Lösung prüfen zu lassen.<br>
Der Nutzer kann seine Lösung nicht mehr ändern, nachdem er sich entscheidet, diese abzuschicken.

## Implementierung im Code
[Test Task Composable](https://github.com/AnoukMartinez/EP_WS23_Ganz_Khamkaew_Martinez/blob/main/composeApp/src/commonMain/kotlin/Views/LevelView.kt#L175-L263)<br>
[Hier ist der Test Task Button im Worldmap View](https://github.com/AnoukMartinez/EP_WS23_Ganz_Khamkaew_Martinez/blob/main/composeApp/src/commonMain/kotlin/Views/Oberwelt.kt#L59-L63)

Hier ein Screen mit einem Textfeld und einem Button. Wenn man Hello World eingibt und auf Prüfen tippt, wird angezeigt ob die Eingabe richtig oder falsch war. Man kann die Eingabe dann nicht mehr verändern, wie im PoC beschrieben

# PoC 2 : Levelauswahl

## Risiken die wir behandeln möchten
Keine Risiken werden behandelt, aber es wird eine wichtige Kernfunktionalität validiert (In diesem Fall die Levelauswahl).

## Beschreibung
Als zweiter Proof of Concept fungiert ein Prototyp für die Levelauswahl. Es wird ein Bild mit drei Häusern, die jeweils noch einen Titel haben, und einer Überschrift angezeigt.<br>
Wenn auf einen der Titel geklickt wird, wird ein Level mit einigen Dialoglinien angezeigt.
Wenn der Nutzer dann wieder zur Worldmap zurückkehrt, ist neben dem Level ein grüner Haken (die Location wurde besichtigt) und ein OK (Die Location wurde komplett durchgespielt, Funktion muss allerdings nicht vollständig implementiert werden/Ist für den PoC nicht relevant).

## Exit Kriterium
Alle Locations wurden besichtigt, und die vier Locations haben alle ein grünes Häkchen neben dem Haus.

## Fail Kriterium
Der Nutzer klickt außerhalb von dem Bereich, der auf das Level leiten soll.<br>
Das System reagiert nicht aus das Klicken bestimmter Locations.<br>
Die Location die angezeigt wird, passt nicht zu der Location Beschreibung.<br>
Das Bild für die entsprechende Location wird nicht gefunden.

## Fallbacks
Der ganze Bereich (Haus und Titel) sind clickable, damit der Nutzer nicht daneben klicken kann.<br>
Der Bereich außerhalb ist nicht clickable und reagiert daher auch nicht auf antippen durch den Nutzer.<br>
<del>Der Fortschritt wird zwischengespeichert, damit bei Verlust der Verbindung nicht immer alle Aufgaben neu bearbeitet werden müssen.</del><br>
<del>Falls das Bild im System nicht gefunden wird, oder das Gerät zu alt ist um bestimmte Bibliotheken aufzurufe, wird stattdessen ein Text mit einem entsprechendem Hinweis auf den Fehler angezeigt.</del>

## Implementierung im Code
[Hier der Worldmap/Oberwelt View](https://github.com/AnoukMartinez/EP_WS23_Ganz_Khamkaew_Martinez/blob/main/composeApp/src/commonMain/kotlin/Views/Oberwelt.kt)<br>
[Hier sind die Level Buttons (Klickbares Haus mit Titel)](https://github.com/AnoukMartinez/EP_WS23_Ganz_Khamkaew_Martinez/blob/main/composeApp/src/commonMain/kotlin/LocationHandler.kt#L24-L25) || [Konkret für Desktop](https://github.com/AnoukMartinez/EP_WS23_Ganz_Khamkaew_Martinez/blob/main/composeApp/src/desktopMain/kotlin/LocationHandler.jvm.kt) || [Konkret für Android](https://github.com/AnoukMartinez/EP_WS23_Ganz_Khamkaew_Martinez/blob/main/composeApp/src/androidMain/kotlin/LocationHandler.android.kt)

# PoC 3 : Erklärungen

## Risiken die wir behandeln möchten
Fragen/Aufgabenstellungen werden nicht von allen verstanden.

## Beschreibung
Der Nutzer kann ein kleines Fragezeichen anklicken, um eine Erklärung zum Bearbeiten eines spezifischen Teilaufgabentypens zu bekommen.

## Exit Kriterium
Der Nutzer konnte erfolgreich auf das Fragezeichen tippen, und es wurde eine Erklärung in einem neuen Popup ausgegeben.

## Fail Kriterien
Das System reagiert nicht auf das Klicken des Fragezeichen Symbols.<br>
Es wird nach dem Klicken keine Erklärung an den Nutzer ausgegeben, und das Popup ist leer.<br>

## Fallbacks
Eine Fehler wird dem Nutzer angezeigt, in dem der Nutzer darauf hingewiesen wird, dass die Funktion nicht ordnungsgemäß funktioniert, und dass er bitte versuchen soll, das System neu zu starten.

## Implementierung im Code
[Hier ist der Hilfe Button im Level View](https://github.com/AnoukMartinez/EP_WS23_Ganz_Khamkaew_Martinez/blob/main/composeApp/src/commonMain/kotlin/Views/LevelView.kt#L73-L90) mit einem [Platzhalter Beispiel](https://github.com/AnoukMartinez/EP_WS23_Ganz_Khamkaew_Martinez/blob/main/composeApp/src/commonMain/kotlin/Views/LevelView.kt#L79-L84) dafür welcher Text dort stehen könnte<br>
[Hier das Help Overlay selber](https://github.com/AnoukMartinez/EP_WS23_Ganz_Khamkaew_Martinez/blob/main/composeApp/src/commonMain/kotlin/Views/HelpOverlay.kt).
Wenn etwas schief geht, und der Text mit der Hilfestellung leer sein sollte, wird [hier ein konkreter Hinweis gegeben](https://github.com/AnoukMartinez/EP_WS23_Ganz_Khamkaew_Martinez/blob/main/composeApp/src/commonMain/kotlin/Views/HelpOverlay.kt#L17-L22).

# PoC 4 : Remote Abfrage von Daten für die App
## Beschreibung
Der Proof of Concept soll zeigen, dass die die in PoC 1, 2 und 3 genannten Elemente von einer Remoten Quelle abgerufen werden können, um die App nicht ständig zu aktualisieren, sondern effizienter auf dem Neuesten Stand halten zu können.

## Exit-Kriterium
Es kann auf die benötigten Daten zugegriffen werden, und die neuen Skripts werden in der Applikation gerendert.

## Fail-Kriterium
Es besteht keine Internetverbindung und es kann nicht auf die remote Daten zugegriffen werden. 

## Fall-Backs
Es werden lokale Skripts zur Verfügung gestellt, die beim letzten Update der App aktualisiert wurden. Diese sind möglicherweise nicht auf dem aktuellstem Stand, aber bieten dem Nutzer weiterhin die Möglichkeit, die App ordnungsgemäß zu benutzen. Der Nutzer wird darauf hingewiesen, dass die Daten möglicherweise veraltet sind.

## Implementierung im Code
[Hier ist der sehr simple Webserver](https://github.com/AnoukMartinez/EP_WS23_Ganz_Khamkaew_Martinez/tree/main/Webserver)<br>
[Hier die Skripts die idealerweise vom Webserver geholt werden sollen](https://github.com/AnoukMartinez/EP_WS23_Ganz_Khamkaew_Martinez/tree/main/Webserver/scripts)<br>

[Hier werden die Skripts entweder vom Webserver abgerufen oder lokal verarbeitet](https://github.com/AnoukMartinez/EP_WS23_Ganz_Khamkaew_Martinez/blob/main/composeApp/src/commonMain/kotlin/Models/Level.kt#L18-L50) || [Bei Interesse hier die buildScript Funktion, aber für den PoC nicht so wichtig](https://github.com/AnoukMartinez/EP_WS23_Ganz_Khamkaew_Martinez/blob/main/composeApp/src/commonMain/kotlin/Models/Script.kt#L40-L51) || Sonst noch bei Interesse aber nicht so wichtig, hier nochmal die konkreten Abrufe vom Server [Abstrakt](https://github.com/AnoukMartinez/EP_WS23_Ganz_Khamkaew_Martinez/blob/main/composeApp/src/commonMain/kotlin/GetScriptFromServer.kt), [mit Desktop](https://github.com/AnoukMartinez/EP_WS23_Ganz_Khamkaew_Martinez/blob/main/composeApp/src/desktopMain/kotlin/GetScriptFromServer.kt) und [mit Android](https://github.com/AnoukMartinez/EP_WS23_Ganz_Khamkaew_Martinez/blob/main/composeApp/src/androidMain/kotlin/GetScriptFromServer.kt).

Wenn keine Verbindung zum Server aufgebaut werden kann, wird der Nutzer [hier darüber informiert.](https://github.com/AnoukMartinez/EP_WS23_Ganz_Khamkaew_Martinez/blob/main/composeApp/src/commonMain/kotlin/Views/HomeView.kt#L98-L105) Er kann dann trotzdem mit möglicherweise veralteten Skripts spielen falls gar keine Internetverbindung möglich ist, oder noch einmal die App neu starten.

[Hier sind die Skripts auf die zurückgegriffen wird, falls die Verbindung zum Webserver nicht aufgebaut werden kann](https://github.com/AnoukMartinez/EP_WS23_Ganz_Khamkaew_Martinez/tree/main/composeApp/src/commonMain/kotlin/Models/Scripts)

# PoC 5 : Funktionalitäten des Systems bleiben erhalten, nachdem die Internetverbindung abgebrochen wurde.
Dieser Proof of Concept testet die Lauffähigkeit der App bei einem plötzlichen Internetabbruch. 

## Exit-Kriterium
Aufgaben und Erklärungen konnten abgerufen werden, selbst wenn keine Internetverbindung besteht.

## Fail-Kriterium
Es befinden sich keine Daten im Cache und Aufgaben können nicht beendet bzw. Erklärungen abgerufen werden

## Fallbacks
Es wird eine Fehlermeldung angezeigt, indem darauf hingewiesen wird, dass man eine Internet Verbindung aufbauen soll oder die App neu starten soll.

## Implementierung im Code

Wenn das Skript aus irgendeinem Grund leer sein sollte, wird [hier](https://github.com/AnoukMartinez/EP_WS23_Ganz_Khamkaew_Martinez/blob/main/composeApp/src/commonMain/kotlin/Views/LevelView.kt#L117-L123) ein Fehler ausgegeben, mit dem FalseLoad Composable, was immer ein Problem und eine Antwort schildert.

