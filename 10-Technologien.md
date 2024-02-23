# Initiale Überlegungen
Zunächst wurde überlegt, Kotlin für die Entwicklung des Systems zu nutzen, da wir alle bereits mit der Sprache vertraut waren. Wir hatten überlegt, ob wir eine Android App oder eine Webseite entwickeln wollen.

Hierbei hatten wir Springboot in Betracht gezogen, da das Framework als robustes Tool galt, in dem auch Kotlin für die Entwicklung von Web Applikationen genutzt werden kann.

Wir stießen dann allerdings auf Compose Multiplatform, welche uns die Entscheidung einer Plattform möglicherweise abnehmen kann, und die Applikation möglichst zugänglich für alle zu machen. Wir haben uns dann vollständig auf die Implementierung mit Compose Multiplatform konzentriert.

# Weitere Tools
## JSON Parser
Als JSON Parser wurde [Jackson](https://github.com/FasterXML/jackson) benutzt.
## Webserver und HTTP Requests
Für den Webserver, der die externen Daten zur Verfügung stellt, haben wir NodeJS, Javascript und Express benutzt. Zur Abfrage an den Server durch das Kotlin Backend wurde [Ktor](https://ktor.io/) benutzt.
## NavController
Als Alternative für den Compose NavController haben wir die [PreCompose Bibliothek](https://github.com/Tlaster/PreCompose) genutzt, die in der offiziellen Android Dokumentation verlinkt war.