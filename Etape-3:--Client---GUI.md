# Schritte zu einer sehr einfachen aber funktionierenden Full Stack Anwendung 

## Etape 3: Client - GUI

### Erweiterung der Anwendung aus Etape 2 um die GUI
1. Erstelle ein weiteres Maven-Projekt in Eclipse
- New -> Maven Project 
- Default Workspace location
- Archetype: maven-archetype-quickstart
- GroupId: de.onsite
- ArtifactId: quickstart-client
- Version: 0.0.1-SNAPSHOT
- Package: de.onsite.quickstart

2. Konfiguration (maven pom.xml)
- Parent:

```xml
<parent>
  <groupId>org.joinfaces</groupId>
  <artifactId>joinfaces-parent</artifactId>
  <version>3.2.1</version>
  <relativePath /> <!-- lookup parent from repository -->
</parent>
```

- Dependencies:
```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework</groupId>
  <artifactId>spring-core</artifactId>
  <version>5.0.8.RELEASE</version> <!-- This version is needed to get ParameterizedTypeReference -->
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

6. Student.java anlegen
* Klasse Student anlegen
* Inhalt füllen
```xml
package de.onsite.quickstart.model;

/**
 * Student class
 *
 */
public class Student
{
	
	private String firstName;
	private String lastName;

        public Student() {
	     //empty
        }

	public Student(String firstName, String lastName) {
		super();
		this.firstName = firstName;
		this.lastName = lastName;
	}
	
	public String getFirstName() {
		return firstName;
	}

	public void setFirstName(String firstName) {
		this.firstName = firstName;
	}

	public String getLastName() {
		return lastName;
	}

	public void setLastName(String lastName) {
		this.lastName = lastName;
	}

	@Override
	public String toString() {
		return "Student [firstName=" + firstName + ", lastName=" + lastName + "]";
	}
}

```

7. StudentRepository.java anlegen
* Klasse StudentRepository.java in repository Package anlegen
* Inhalt füllen
```xml
package de.onsite.quickstart.repository;

import java.util.List;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.core.ParameterizedTypeReference;
import org.springframework.http.HttpMethod;
import org.springframework.http.ResponseEntity;
import org.springframework.stereotype.Component;
import org.springframework.web.client.RestTemplate;

import de.onsite.quickstart.model.Student;


/**
 * My first boot REST client
 *
 */
@Component
public class StudentRepository 
{
        private static final Logger log = LoggerFactory.getLogger(StudentRepository.class);

        @Value("${restServer.studentURLWithPort}")
        private String restServerURLWithPort;
        
        
		public List<Student> retrieveAllStudents() {
        	RestTemplate restTemplate = new RestTemplate();
        	ResponseEntity<List<Student>> studentResponse =
        	        restTemplate.exchange(restServerURLWithPort + "/students",
        	                    HttpMethod.GET, null, new ParameterizedTypeReference<List<Student>>() {
        	            });
        	List<Student> students = studentResponse.getBody();
        	log.debug("Students retrieved from the database: ");
        	log.debug("\n" + students);
        	return students;
        }
		
}
```

8. StudentBean.java als Backing Bean anlegen
```xml
package de.onsite.quickstart;

import java.util.List;

import javax.annotation.PostConstruct;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;
import org.springframework.web.context.annotation.SessionScope;

import de.onsite.quickstart.model.Student;
import de.onsite.quickstart.repository.StudentRepository;


@Component
@SessionScope
public class StudentBean {

	@Autowired
	private StudentRepository studentRep;

	@SuppressWarnings("unused")
	private List<Student> students;
	
	@PostConstruct
	public void init() {
		students = studentRep.retrieveAllStudents();
	}

	public List<Student> getStudents() {
		return students;
	}

	public void setStudents(List<Student> students) {
		this.students = students;
	}	
}

```

9. studentList.xhtml-Datei im src/main/resources/META-INF/resources-Verzeichnis anlegen
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml"
	xmlns:h="http://java.sun.com/jsf/html"
	xmlns:p="http://primefaces.org/ui"
	xmlns:f="http://java.sun.com/jsf/core"
	xmlns:ui="http://java.sun.com/jsf/facelets">

<h:head>
	<title>Alle Studenten</title>
</h:head>
		<h:form id="studentForm">
			<h:outputText value="Alle Studenten aus der Datenbank" style="font-size:20px"/>
		
			<p:panel>
			
				<p:dataTable var="student" value="#{studentBean.students}">
	
					<p:column headerText="Vorname">
						<h:outputText value="#{student.firstName}" />
					</p:column>
	
					<p:column headerText="Nachname">
						<h:outputText value="#{student.lastName}" />
					</p:column>
	
				</p:dataTable>
			</p:panel>
	
		</h:form>
<h:body>

</h:body>
</html>
```

10. Anwendung neu starten
- Sicherstellen, dass ServerApp läuft (http://localhost:8070 aufrufen)
- Kontextmenu von ClientApp.java: Run As -> Java Application
- Im Browser <code>http://localhost:8071/studentList.xhtml</code> aufrufen