## Was muss man alles beachten.

* Das Projekt läuft nur mit **Java in der Version 8**.
* Eine Datenbank wird benötigt, hier **HSQLDB**.
* Bei Verwendung einer anderen Datenbank muss die URL und die Anmeldedaten in der `application.properties` angepasst werden.

## Wie bringt man das Programm zum Laufen?

1. Projekt aus Git clonen.
<br>Registerkarte **File** → **Import** → **Git** → **Projects from Git**
2. (wenn nötig) Projekt als Java und Maven Projekt konvertieren
<br>Rechsklick auf **Project** → **Configure** → **Convert to Maven Project**
3. Maven Dependency updaten oder installieren
<p>
<img src="https://github.com/PUMAzubis/AzubiWeb/blob/master/lib/wiki/InstallMavenDependency.png" height="45%" width="45%">
<img src="https://github.com/PUMAzubis/AzubiWeb/blob/master/lib/wiki/UpdateMavenProject.png" height="45%" width="45%">

Rechtsklick auf **pom.xml** → **Run As** → **Maven install**<br>
Rechtsklick auf **AzubiWeb (Projekt)** → **Maven** → **Update Project** → **Force Update of Snapshot/Releases**
</p>

4. HSQLDB Server starten 
<br>**Maven Dependencies** aufklappen → Rechtsklick auf **HSQLDB.jar** →  **Run As** → **Server**

5. AzubiWeb starten (**ApplicationStart.java**)
6. <a href="http://localhost:8080/">localhost:8080</a> aufrufen