# Erfahrungen und Milestones mit Compose Multiplatform

## Einarbeitung in Compose Multiplatform und Implementierung der PoCs
### 08.12.23
- Anfang unserer Multiplattform Recherche und Tutorial 
    - [Multiplatform Get Started!](https://www.jetbrains.com/help/kotlin-multiplatform-dev/compose-multiplatform-getting-started.html)
- Funktion callImage funktionierte nicht, da paintersResource unterschiedliche Argumente je nach Plattform nimmt 
    - [Library für Android](https://developer.android.com/reference/kotlin/androidx/compose/ui/res/package-summary#painterResource(kotlin.Int)) und [Library für Desktop](https://developer.android.com/reference/kotlin/androidx/compose/ui/res/package-summary#painterResource(kotlin.String))

### 14.12.23
* **expect** and **actual** Tipp von David Petersen
    * [In der Dokumentation](https://kotlinlang.org/docs/multiplatform-expect-actual.html)
    * [Beschreibung der Architektur](https://medium.com/@KaushalVasava/expect-and-actual-functions-in-kotlin-for-kotlin-multi-platform-19a3ba08d4c1)
    * funktionierte dann aber noch nicht, weil expect und actual experimentelle Features sind die speziell erlaubt werden müssen. 
        * [Problem war hier näher beschrieben](https://youtrack.jetbrains.com/issue/KTIJ-18408)
* Installation der Kotlin experimental Version

### 12.01.2024
* Navcontroller funktioniert noch nicht in Compose Multiplatform
    * [Recherche nach Alternativen](https://www.jetbrains.com/help/kotlin-multiplatform-dev/compose-navigation-routing.html)
    * [PreCompose](https://tlaster.github.io/PreCompose/) sah passend aus (Simple Funktionalitäten, Scene System ist einfach zu verstehen und zu implementieren)
        * Zunächst Schwierigkeiten bei der Integrierung, dann allerdings sehr einfache Implementierung

### 14.01.2024
* JSON Deserialization
    * Plan, Scripts und Aufgaben als JSON zu speichern
    * Zuerst Versuch interne Bibliothek und kotlinx Serialisation zu benutzen, aber ließ sich nicht importieren, und die meisten Online Tutorials waren auf Java oder Maven bezogen
    * Versuch GSON zu benutzen, allerdings Probleme den Dateipfad für die JSON zu finden
    * Dann Tipp für Jackson
        * Zunächst Schwierigkeiten, aber dann Tutorial speziell für [Kotlin Integration](https://github.com/FasterXML/jackson-module-kotlin) gefunden
        * Funktionierte ohne Probleme wenn JSON als String Variable im Code ist

### 17.01.2024
* Webserver statt Datenbank
    * Datenbank funktioniert nicht, also stattdessen kleiner lokaler Server mit NodeJS und Express
    * Simple HTTP Requests vom Kotlin Backend 
        * mit [Ktor](https://ktor.io/)
        * JSON wird vom Server geschickt dann mit Jackson verarbeitet
    * Schwierigkeiten, funktionierte zunächst nur auf Android, und dort ließ die App keine Klartextkommunikation vom Server zu
        * Ändern des Android Manifests
        * Einfügen der Line ```android:usesCleartextTraffic="true"```, funktionierte dann einwandfrei
    * Auf Desktop nutzen eines geeigneten Http Clients
        * CIO funktionierte zuerst nicht
        * Stattdessen Java, funktionierte dann einwandfrei

### 22.01.2024
* Gedanken zur Architektur der App
* https://miro.com/app/board/uXjVNbIlvko=/
![image](https://github.com/AnoukMartinez/EP_WS23_Ganz_Khamkaew_Martinez/assets/22712239/193b4d6d-8606-42ee-b4d3-c79e9b4a8060)

