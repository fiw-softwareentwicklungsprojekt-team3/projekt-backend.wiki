# Grob-Architektur
 
Diese Seite gibt einen Überblick über die Schichten und Zuständigkeiten des Projekts.
 
## Diagramm
 
```mermaid
flowchart LR
    S(["Rolle: STUDIERENDE"])
    P(["Rolle: PROFESSOR_IN"])
 
    subgraph FE["Frontend"]
        A["Angular"]
    end
 
    subgraph BE["Backend (Spring Boot)"]
        C["REST-API<br/>(Controller)"]
        subgraph SV["Service-Schicht"]
            SL["Semesterlogik"]
            PP["Planprüfung<br/>(Voraussetzungen)"]
            FO["Fortschritt"]
            ST["Statistik<br/>(anonymisiert)"]
        end
        R["Repository<br/>(Spring Data JPA)"]
    end
 
    DB[("PostgreSQL")]
 
    S -->|"eigener Plan, Fortschritt"| A
    P -->|"nur anonymisierte Statistik"| A
    A -->|"HTTP/JSON"| C
    C --> SL
    C --> PP
    C --> FO
    C --> ST
    SL --> R
    PP --> R
    FO --> R
    ST --> R
    R --> DB
```
 
Die Diagramm-Quelle liegt im Repo unter `docs/architektur.mmd`.
 
## Schichten
 
| Schicht | Technologie | Aufgabe |
|---|---|---|
| Frontend | Angular | Oberfläche für Studierende und Professor:innen |
| REST-API | Spring Boot (Controller) | Nimmt Anfragen entgegen, prüft Rolle und Zugriff |
| Service | Spring Boot | Fachlogik (Hauptbausteine siehe unten) |
| Repository | Spring Data JPA | Datenzugriff |
| Datenbank | PostgreSQL | Persistenz |
 
## Pakete und Schichtennamen
 
Passend zur Entscheidung E7 (deutsche Namen für Tabellen und Entities):
 
| Schicht | Paketname |
|---|---|
| REST-API | `controller` |
| Service | `service` |
| Repository | `repository` |
| Entities | `entity` |
 
> Hinweis: Basis-Paket und Entity-Namen (z. B. `Studierende`, `Modul`, `Semester`) bitte mit dem tatsächlichen Code abgleichen.
 
## Rollen und Zugriffe
 
| Rolle | Zugriff |
|---|---|
| `STUDIERENDE` | Eigener Studienplan, eigene Semesterplanung, eigener Fortschritt |
| `PROFESSOR_IN` | Anonymisierte Statistik, keine personenbezogenen Daten einzelner Studierender |
 
## Hauptbausteine (Service-Schicht)
 
- **Semesterlogik** – Zuordnung und Verwaltung von Modulen pro Semester
- **Planprüfung (Voraussetzungen)** – prüft, ob Voraussetzungen für Module erfüllt sind
- **Fortschritt** – Studienfortschritt der Studierenden
- **Statistik (anonymisiert)** – aggregierte Auswertungen ohne Personenbezug
## Sprache der API-Pfade
 
Siehe Entscheidung E0.11. <!-- Hier die getroffene Entscheidung kurz eintragen, z. B. "deutsch: /api/studienplan" -->
 