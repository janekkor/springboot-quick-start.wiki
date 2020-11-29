# Schritte zu einer sehr einfachen aber funktionierenden Full Stack Anwendung 

## Etape 1

### Was muss ich haben:
* Java 1.8 oder höher
* Maven 
* Eclipse (oder andere IDE)

### Schritte zur Anwendung
1. Erstelle ein Maven-Projekt in Eclipse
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
  <version>2.3.2.RELEASE</version>
  <relativePath/> <!-- lookup parent from repository -->
</parent>
```

- Dependencies:
```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

- Build (direkt unter build, nicht in pluginManagement - benötigt für excecutable jar):
```xml
<plugins>
  <plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
  </plugin>
</plugins>
```
Die excecutable jar wird mitgebaut und in target-Unterverzeichnis abgelegt (größer als 10 MB), wenn <code>mvn clean install</code> ausgeführt wird.

3. Anpassung von App.java
- <code>@SpringBootApplication</code> - Annotation hinzufügen
- <code>SpringApplication.run(App.class, args);</code> - Inhalt von main()-Methode ersetzen

4. Packages unter <code>src/main/java/de/onsite/quickstart</code> hinzufügen 
(Kontextmenu von de.onsite.quickstart: New -> Package)
- <code>controller</code>
- <code>model</code>
- <code>repository</code>
- <code>service</code>

5. Controller hinzufügen
- <code>HomeController.java</code> mit <code>@RestController</code> Annotation
- Methode mit Mapping-Annotation hinzufügen
<pre>
@RequestMapping("/")
public String home() {
  return "Hello Onsite!";
}
</pre>

6. Anwendung starten
- Kontextmenu von App.java: Run As -> Java Application
- Im Browser <code>http://localhost:8080</code> aufrufen