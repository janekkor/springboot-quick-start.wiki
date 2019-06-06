# Schritte zu einer sehr einfachen aber funktionierenden Full Stack Anwendung 

## Etape 2

### Erweiterung der Anwendung aus Etape 1
1. application.properties anlegen
- unter src/main Unterverzeichnis resources anlegen
- in resources application.properties anlegen
- Initialinhalt für application.properties

<pre>
### SERVER ###

server.port=8070
</pre>

2. DB (H2) hinzufügen/konfigurieren
- maven (pom.xml)
TODO: Inhalt füllen
- konfiguration (application.properties)
<pre>
spring.datasource.url=jdbc:h2:file:~/start;AUTO_SERVER=TRUE
spring.datasource.username=sa
spring.datasource.password=
spring.datasource.driver-class-name=org.h2.Driver
</pre>
- Web-Zugriffskonsole auf DB (application.properties)
<pre>
spring.h2.console.enabled=true
spring.h2.console.path=/db
spring.h2.console.settings.web-allow-others=true
</pre>