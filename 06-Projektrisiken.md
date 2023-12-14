Wir haben unsere Projektrisiken zunächst in Kategorien unterteilt, und dann je nach Einflussgrad bewertet. Mit kleineren Zahlen bewertete Risiken sind von uns demnach realistisch behandelbar, höhere Zahlen liegen eventuell eher außerhalb unseres Aufgabenbereiches.

# Architekturiell
- (7) Die Aufgaben des Systems werden nicht in der vorhergesehenen Reihenfolge gestellt
- (5) Fortschritte der Schüler werden nicht ordnungsgemäß abgespeichert
- (6) Es kommt zu Problemen bei der Synchronisation des aktuellen Fortschritts
- (2) Fehlerhafte / Ungenaue Darstellung an einem zu kleinen Display
# Interaktion von Anwendungsobjekten
- (3) Aufgaben können nicht korrekt aus der Datenbank gelesen werden 
- (8) Gespeicherte Daten werden beschädigt
- (18) Verbindung zum Server kann aufgrund einer mangelhaften Internetverbindung nicht hergestellt werden
# Technisch
- (15) Crashes durch fehlende Systemanforderungen
- (16) Der Ausfall eines Endgerätes macht es unmöglich, den aktuellen Fortschritt am System wiederzuerlangen
- (20) Schüler haben keine Smartphones, und zusätzlich reicht die Menge der PCs ebenfalls nicht aus (Technische Mangel)
- (19) Schüler*innen haben privat eine instabile Internetverbindung
- (17) Grafiken können nicht richtig geladen werden
- (4) Abschluss eines Kapitels ist nicht möglich (abschicken Button zB. klappt nicht)
# Personell
- (9) Lehrkräfte installieren System falsch oder schaffen es gar nicht das System zu installieren
- (21) Es besteht keinerlei Interesse der Schulministerien, das System in den Schulalltag zu integrieren
- (1) Schüler*innen werden nicht genügend vom System motiviert und brechen die Aufgaben beim Bearbeiten ab
- (11) Fortschritt ist unübersichtlich für Lehrkräfte, und führt dazu, dass das System ungeeignet für eine Bewertung der Schüler ist
- (13) Mögliche körperliche Beeinträchtigung bei Schüler*innen, beispielweise durch Schreib-/Leseschwächen
- (14) System setzt gewisse Basismedienkompetenz voraus, die bei Schüler*innen oder Lehrkräften eventuell nicht vorhanden sein könnte
- (12) Lehrer*innen fehlt fachliches Wissen um Schüler*innen bei Fragen/ Problemen zu unterstüzen
- (10) Fragen / Aufgabestellungen werden nicht von allen verstanden

---

## Wie realistisch ist die Lösung der Probleme in unserem Einflussbereich in dem Prototypen?

- Schüler*innen werden nicht genügend vom System motiviert und brechen die Aufgaben beim Bearbeiten ab<br>
-> Schlechtes Feedback nach einer nicht richtig beantworteten Aufgabe wird ersetzt durch neutralere Erklärungen und Tipps mit einem Tippmünzen System
- Lehrer*innen fehlt fachliches Wissen um Schüler*innen bei Fragen/ Problemen zu unterstüzen<br>
-> Das Spiel hat selber interne Erklärungen zu den Aufgaben, um den Lehrern diese Aufgabe im schlimmsten Fall "abzunehmen". Lehrer sollen auch in der Lage sein, das Spiel zu spielen und zu lernen
- Fehlerhafte / Ungenaue Darstellung an einem zu kleinen Display<br>
-> In der Implementierung könnten wir genauer auf Plattformspezifische Schwierigkeiten achten
- Fragen / Aufgabestellungen werden nicht von allen verstande<br>
-> Kleine Tooltips sind mit einem Klick auf ein Fragezeichen bei jeder Aufgabe erhältlich, falls der Aufgabentyp für manche Schüler nicht intuitiv genug ist
- Fortschritt ist unübersichtlich für Lehrkräfte, und führt dazu, dass das System ungeeignet für eine Bewertung der Schüler ist<br>
-> Sollten wir bei der Implementierung drauf achten, dass das Design des UI einfach verständlich ist
- Die Aufgaben des Systems werden nicht in der vorhergesehenen Reihenfolge gestellt<br>
-> Sollten wir bei der Implementierung drauf achten, dass man sich nicht selbst "softlocken" kann
- Aufgaben können nicht korrekt aus der Datenbank gelesen werden<br>
-> 
- Abschluss eines Kapitels ist nicht möglich (abschicken Button zB. klappt nicht)<br>
-> 
- Fortschritte der Schüler werden nicht ordnungsgemäß abgespeichert
-> Lokales Backup könnte erstellt werden, um Datenverlust hervorzubeugen
- Es kommt zu Problemen bei der Synchronisation des aktuellen Fortschritts
-> 
- Gespeicherte Daten werden beschädigt
-> Vielleicht einen Backup einbauen falls Daten beschädigt werden, damit Schüler ihr zuletzt bearbeitetes Level auswählen können
- Lehrkräfte installieren System falsch oder schaffen es gar nicht das System zu installieren
-> Da haben wir generell nicht so viel Einfluss drauf, aber das mindeste dass wir machen könnten ist dass wir eine kleine Erklärung bei der Anmeldung mit einem Lehreraccount beilegen


## Projektrisiken äbgewägt nach Eintrittswahrscheinlichkeit und den potentiellen Schaden

![image](https://github.com/AnoukMartinez/EP_WS23_Ganz_Khamkaew_Martinez/assets/22712239/f80655e7-3a06-4e5e-95da-ceb8f6173973)


Die Projektrisiken erhielten jeweils einen Wert von 1-12 für die Eintrittswahrscheinlichkeit und den potentiellen Schaden. Wir multiplizieren die beiden Werte und finden hierdurch heraus, welche Projektrisiken wir bei der Entwicklung priorisieren sollen. Z.B. wurde das Risiko "Aufgaben können nicht korrekt von der Datenbank gelesen werden" mit 4 und 8 bewertet und ist mit 32 ein Projektrisiko, welches eine geringe Prioriät besitzt.

Eintrittswahrscheinlichkeit x Potentieller Schaden = Risiko

![image](https://github.com/AnoukMartinez/EP_WS23_Ganz_Khamkaew_Martinez/assets/22712239/b0d97ef2-d044-4b9c-bd41-1f1e90b88362)

Bei der Implementierung des Prototyps möchten wir alle Projektrisiken berücksichtigen. Aus den 5 Projektrisiken mit dem höchsten Wert definieren wir unsere POCs.