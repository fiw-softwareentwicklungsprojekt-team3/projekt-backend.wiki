# Studyplanner – Team 3

Web-Anwendung zur Planung des Studiums in (Frauen) Informatik und Wirtschaft (FIW, HTW Berlin).
Studierende stellen ihren Studienverlauf zusammen und dokumentieren ihren Fortschritt.
Professor_innen sehen anonymisierte Statistiken pro Kohorte.

Softwareentwicklungsprojekt (B34), WiSe 2026/27.

## Schnellzugriff

| | |
|---|---|
| Backend-Repo | https://github.com/fiw-softwareentwicklungsprojekt-team3/projekt-backend |
| Frontend-Repo | https://github.com/fiw-softwareentwicklungsprojekt-team3/projekt-frontend |
| Board (GitHub Project) | https://github.com/orgs/fiw-softwareentwicklungsprojekt-team3/projects/1 |
| Swagger UI (lokal) | http://localhost:8080/swagger-ui.html |
| Moodle-Kurs | https://moodle.htw-berlin.de/course/view.php?id=61721 |

## Inhalt

**Team und Organisation**
- [[Team und Rollen]]
- [[Vision]]
- [[Arbeitsweise]] (Board, Definition of Done, Git- und PR-Regeln)
- [[Sprints]] (Ziele, Reviews, Retros)

**Technik**
- [[Grob Architektur]]
- [[REST-Konventionen]]
- [[Datenmodell]]
- [[Datenbank und HTW-Server]]
- [[Entscheidungen]]

**Sonstiges**
- [[Ressourcen]]
- [[Glossar]]

## Projekt lokal starten

Kurzfassung, Details im [README](https://github.com/fiw-softwareentwicklungsprojekt-team3/projekt-backend#readme):

```bash
cp .env.example .env
docker compose up -d
./mvnw spring-boot:run
```