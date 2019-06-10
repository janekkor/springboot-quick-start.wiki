# Schritte zu einer sehr einfachen aber funktionierenden Full Stack Anwendung 

## Etape 3: Client - GUI

### Erweiterung der Anwendung aus Etape 2 um die GUI
1. Erstelle ein weiteres Maven-Projekt in Eclipse
- New -> Maven Project 
- Default Workspace location
- Archetype: maven-archetype-quickstart
- GroupId: de.onsite
- ArtifactId: quickstart
- Version: 0.0.1-SNAPSHOT
- Package: de.onsite.quickstart

2. Konfiguration (maven pom.xml)
- Parent:

```xml
<parent>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-parent</artifactId>
  <version>1.3.1.RELEASE</version>
</parent>
```

- Dependencies:
```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```
... und noch um Primefaces erweitern ...
```xml
<dependency>
  <groupId>org.joinfaces</groupId>
  <artifactId>primefaces-spring-boot-starter</artifactId>
</dependency>
```

3. Anpassung von App.java
* App.java in ClientApp.java umbenennen 
* <code>@SpringBootApplication</code> - Annotation hinzufügen
* <code>SpringApplication.run(ClientApp.class, args);</code> - Inhalt von main()-Methode ersetzen

4. Packages unter <code>src/main/java/de/onsite/quickstart</code> hinzufügen 
(Kontextmenu von de.onsite.quickstart: New -> Package)
- <code>model</code>
- <code>repository</code>
- <code>service</code>


5. application.properties (client)
* Verzeichnis anlegen
<pre>
src/main/resources
</pre>
* Inhalt füllen
<pre>
### CLIENT ###

server.port=8071
restServer.studentURLWithPort=http://localhost:8070

#The logging config
logging.level=DEBUG
logging.file = D:\\logs\\quickstart.log
</pre>
6. StudentRepository.java anlegen
* Klasse StudentRepository.java anlegen
* Inhalt füllen
<pre>

</pre>
7. StudentBean.java als Backing Bean anlegen
8. xhtml-Datei in resources-Verzeichnis mit Studentenliste anzeigen

9. Anwendung neu starten
- Sicherstellen, dass ServerApp läuft (http://localhost:8070 aufrufen)
- Kontextmenu von ClientApp.java: Run As -> Java Application
- Im Browser <code>http://localhost:8071</code> aufrufen