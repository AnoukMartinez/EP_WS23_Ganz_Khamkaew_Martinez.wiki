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

