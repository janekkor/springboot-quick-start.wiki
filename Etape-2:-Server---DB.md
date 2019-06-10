# Schritte zu einer sehr einfachen aber funktionierenden Full Stack Anwendung 

## Etape 2

### Erweiterung der Anwendung aus Etape 1 um die Datenbank
1. application.properties anlegen
* Unterverzeichnis anlegen
<pre>
src/main/resources
</pre>
* in resources application.properties anlegen
* Initialinhalt für application.properties

<pre>
### SERVER ###

server.port=8070
</pre>

2. DB (H2) hinzufügen/konfigurieren
* maven (pom.xml)
```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
```
```xml
<dependency>
  <groupId>com.h2database</groupId>
  <artifactId>h2</artifactId>
</dependency>
```
* Konfiguration (application.properties)
<pre>
spring.datasource.url=jdbc:h2:file:~/start;AUTO_SERVER=TRUE
spring.datasource.username=sa
spring.datasource.password=
spring.datasource.driver-class-name=org.h2.Driver
</pre>
* Web-Zugriffskonsole auf DB (application.properties)
<pre>
spring.h2.console.enabled=true
spring.h2.console.path=/db
spring.h2.console.settings.web-allow-others=true
</pre>

3. Flyway hinzufügen/konfigurieren
* maven (pom.xml)
```xml
<dependency>
  <groupId>org.flywaydb</groupId>
  <artifactId>flyway-core</artifactId>
</dependency>
```
* Konfiguration (application.properties)
<pre>
flyway.baseline-on-migrate=true
spring.jpa.hibernate.ddl-auto=validate
</pre>
* Verzeichnis für SQL-Skripte anlegen: In
<pre>
src\main\resources
</pre>
das Verzeichnis anlegen
<pre>
db\migration
</pre>
* SQL-Skript mit dem Namen V02__create_and_populate_my_table.sql und dem Inhalt
<pre>
CREATE TABLE STUDENT(
ID BIGINT AUTO_INCREMENT not null,
FIRST_NAME VARCHAR(20) not null,
LAST_NAME VARCHAR(20) not null
);

INSERT INTO STUDENT (ID, FIRST_NAME, LAST_NAME) VALUES (0, 'Andrea', 'Berger');
INSERT INTO STUDENT (ID, FIRST_NAME, LAST_NAME) VALUES (1, 'Adam', 'Schmidt');
INSERT INTO STUDENT (ID, FIRST_NAME, LAST_NAME) VALUES (2, 'Alex', 'Hinz');
</pre>

4. Student-Bean mit DB-Mapping
* Eine neue Klasse Student anlegen
* Mit dem Inhalt füllen:
<pre>
package de.onsite.quickstart.model;

import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.Table;

/**
 * Student Bean class
 *
 */
@Entity
@Table(name="STUDENT")
public class Student
{
	
	@Id
	@GeneratedValue(strategy=GenerationType.IDENTITY)
	@Column(name="ID")
	private Long id;
	
	@Column(name="FIRST_NAME")
	private String firstName;
	
	@Column(name="LAST_NAME")
	private String lastName;
	
	public Student() {
		//empty for hibernate
	}
	
	public Student(String firstName, String lastName) {
		super();
		this.firstName = firstName;
		this.lastName = lastName;
	}
	
	public Long getId() {
		return id;
	}

	public void setId(Long id) {
		this.id = id;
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
		return "Student [id=" + id + ", firstName=" + firstName + ", lastName=" + lastName + "]";
	}
}

</pre> 

5. Repository zum Lesen aus DB
<pre>
package de.onsite.quickstart.repository;

import org.springframework.data.jpa.repository.JpaRepository;

import de.onsite.quickstart.model.Student;

public interface StudentRepository extends JpaRepository<Student, Long> {
	
}
</pre>

6. Erweiterung von HomeController.java
<pre>
@Autowired
StudentRepository studentRep;
	
...	

@RequestMapping("/students")
public List<Student> students() {
  return studentRep.findAll();
}
</pre>

7. App.java in ServerApp.java umbenennen (davor Anwendung anhalten, falls sie läuft)

8. Anwendung starten
* Anwendung in Kontextmenu von ServerApp.java: Run As -> Java Application starten
* Im Browser <code>http://localhost:8070/students</code> aufrufen