# Schritte zu einer sehr einfachen aber funktionierenden Full Stack Anwendung 

## Etape 3: Client - GUI

### Erweiterung der Anwendung aus Etape 3 um die GUI
1. Client Projekt anlegen
2. pom.xml um Primefaces erweitern
```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
  <groupId>org.joinfaces</groupId>
  <artifactId>primefaces-spring-boot-starter</artifactId>
</dependency>
```
3. xhtml-Datei mit Studentenliste anzeigen
4. StudentBean.java als Backing Bean anlegen
5. StudentService.java / StudentServiceImpl.java anlegen
6. application.properties (client)
7. Anwendung neu starten