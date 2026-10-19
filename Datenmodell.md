# Datenmodell

Das vollständige Modell mit ER-Diagramm, Tabellen, Regeln und Klassenentwurf liegt im Repo:
**[BD-modell-klassenentwurf-v2.md](https://github.com/fiw-softwareentwicklungsprojekt-team3/projekt-backend/blob/main/BD-modell-klassenentwurf-v2.md)**

Umgesetzt in den Flyway-Migrationen unter
[`src/main/resources/db/migration`](https://github.com/fiw-softwareentwicklungsprojekt-team3/projekt-backend/tree/main/src/main/resources/db/migration).

## Überblick: 9 Tabellen

| Tabelle | Inhalt |
|---|---|
| `modul` | Module der StuPO mit LP, SWS, Fachsemester, Art (P/WP), Turnus |
| `modul_teil` | Teile eines Moduls (z. B. B34.1, B34.2) |
| `voraussetzung` | notwendige (NV) und empfohlene (EV) Voraussetzungen, auch Mindest-LP |
| `wahlangebot` | Auswahl für Wahlpflichtmodule (WP1–WP15) und Fremdsprachen |
| `semester` | Semester als Jahr + WS/SS |
| `nutzende` | Konten mit E-Mail, Passwort-Hash und Rolle (`STUDIERENDE`, `PROFESSOR_IN`) |
| `studierende` | Studierende mit Startsemester (bestimmt die Kohorte) |
| `plan_eintrag` | geplante Module pro Person und Semester |
| `leistung` | Ergebnisse pro Person und Modul: Status, Note, Anzahl Versuche |

## Wichtige Regeln

- Tabellen und Spalten heißen deutsch, Pakete und API-Pfade englisch (siehe [[Entscheidungen]])
- Plan und Leistungen gehören zu `studierende`, nicht zu `nutzende`: Professor_innen haben keinen Plan
- Erlaubte Noten: 1,0 / 1,3 / … / 4,0 / 5,0
- Semester werden nie über ihre ID verglichen, sondern über Jahr und WS/SS
- Die Daten aus der StuPO (Module, Voraussetzungen, Wahlangebote) kommen per Migration `V2`

Alle Modellentscheidungen mit Begründung stehen in Abschnitt 8 des Modells.