# Arbeitsweise

## Board

GitHub Project mit den Spalten:
**Backlog → To-Do → In Progress → Ready for Review → Done**

- Jedes Ticket hat eine Story („Als … möchte ich …, damit …“) und Akzeptanzkriterien als Checkliste
- Aufgaben, die jede Person selbst erledigt (z. B. Einarbeitung), bekommen ein Parent-Ticket (Epic) mit einem Sub-Issue pro Person
- Ein Ticket muss in einem Sprint fertig werden können, sonst wird es geteilt
- Bugs werden sowohl von Entwicklern als auch von Produktmanagern erstellt

---

## Definition of Done

Ein Ticket ist **Done**, wenn:

- [ ] alle Akzeptanzkriterien erfüllt sind
- [ ] Tests lokal und in der GitHub Actions CI grün sind
- [ ] neue Endpunkte in Swagger/OpenAPI sichtbar und beschrieben sind *(nur Backend)*
- [ ] öffentliche Klassen und Methoden JavaDoc haben *(nur Backend)*
- [ ] betroffene Doku (README, `docs/`, Wiki) aktualisiert ist
- [ ] der PR per **Squash and merge** in `main` gemergt und das Ticket verknüpft ist (`Closes #…`)
- [ ] Für jede Story sind passende Tests vorhanden und erfolgreich.
- [ ] Die Testabdeckung ist durch die Änderung nicht gesunken.

---

## Git & Branches

**Branch-Namen**
- `feature/<ticket>-<kurzbeschreibung>`, z. B. `feature/E1.2-flyway`
- `fix/<kurzbeschreibung>`, z. B. `fix/env-example`
- `chore/<ticket>-<kurzbeschreibung>`, z. B. `chore/E1.1-frontend-ci`
- `refactor/<ticket>-<kurzbeschreibung>`, z.B. `refactor/SemesterService.parse-aufteilen`

**Commits**
- Format: `<Ticket>: <was wurde gemacht>`, z. B. `E1.2: V1 Tabellen für Nutzende und Leistungen`
- Kleine Commits mit einer logischen Sache pro Commit
- Git-Identität: Vor- und Nachname, HTW-E-Mail-Adresse

---

## Pull-Request-Workflow

1. Früh als **Draft PR** öffnen und Ticket verknüpfen (`Closes #<nr>`)
2. Vor „Ready for Review“: `main` in den Branch holen und lokal testen
3. Code-Review: Mindestens eine Person prüft („Request changes“ für Pflichtänderungen, Kommentare für optionale Hinweise)
4. Nach erfolgreichem Review und grünem CI-Check: **Squash and merge**

---

## Repository-Regeln & CI-Checks

Gilt für `projekt-backend` und `projekt-frontend` (Settings → Rules → Rulesets):

#### 1. Automatisierte Statusprüfungen (GitHub Actions)
Jeder Push und PR wird automatisch geprüft. Der jeweilige Check ist Pflicht vor dem Merge:

| Repository | Pflicht-Check | Was wird geprüft? | Lokaler Befehl |
|---|---|---|---|
| **`projekt-backend`** | `backend` | Java 21, Maven-Build, Tests via Testcontainers (PostgreSQL), Flyway, JaCoCo | `./mvnw test` |
| **`projekt-frontend`** | `frontend` | Node.js 24, saubere Installation via `npm ci`, Angular-Build, Vitest/jsdom (headless) | `npm test -- --watch=false` |

#### 2. Schutz des `main`-Branches (Branch Protection)
- [x] Kein direkter Push auf `main` (Änderungen ausschließlich via PR)
- [x] Kein Force-Push und kein Löschen von `main`
- [x] Mindestens **1 Approval** (Review) vor dem Merge
- [x] Neue Commits nach einem Approval erfordern ein erneutes Review
- [x] Alle Review-Kommentare müssen aufgelöst sein (*Conversation resolution*)
- [x] Branches müssen vor dem Merge auf dem aktuellen Stand von `main` sein
- [x] Erfordert das Bestehen der jeweiligen Statusprüfung (`backend` bzw. `frontend`)
- [x] Erlaubte Merge-Methode: **Squash and merge**
- [x] Feature-Branches werden nach dem Merge automatisch gelöscht

---

## Datenbank-Migrationen

- Eine gemergte Migration wird **nie** geändert, Änderungen kommen als neue Datei (`V3__…`, `V4__…`)
- Vor dem Anlegen einer neuen Migration im Team abstimmen, wer welche Nummer nimmt
- Details: [[Datenbank und HTW-Server]]

---

## Termine

- Sprints dauern 3 Wochen, Review jeweils am Sprint-Ende (siehe [[Sprints]])
- Retro mit Konfliktmanagement, Termin pro Team