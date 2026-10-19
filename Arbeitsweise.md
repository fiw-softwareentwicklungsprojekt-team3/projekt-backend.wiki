# Arbeitsweise

## Board

GitHub Project mit den Spalten:

**Backlog → To-Do → In Progress → Ready for Review → Done**

- Jedes Ticket hat eine Story („Als … möchte ich …, damit …“) und Akzeptanzkriterien als Checkliste
- Aufgaben, die jede Person selbst erledigt (z. B. Einarbeitung), bekommen ein Parent-Ticket (Epic) mit einem Sub-Issue pro Person
- Ein Ticket muss in einem Sprint fertig werden können, sonst wird es geteilt
- Bugs werden sowohl von Entwicklern als auch von Produktmanagern erstellt

## Definition of Done

Ein Ticket ist **Done**, wenn:

- [ ] alle Akzeptanzkriterien erfüllt sind
- [ ] der Code per Pull Request von mindestens einer anderen Person reviewt wurde
- [ ] `./mvnw test` lokal grün ist
- [ ] neue Endpunkte in Swagger/OpenAPI sichtbar und beschrieben sind
- [ ] öffentliche Klassen und Methoden JavaDoc haben
- [ ] betroffene Doku (README, `docs/`, Wiki) aktualisiert ist
- [ ] der PR in `main` gemergt ist und das Ticket verknüpft (`Closes #…`)

## Git

**Branches**
- `feature/<ticket>-<kurzbeschreibung>`, z. B. `feature/E1.2-flyway`
- `fix/<kurzbeschreibung>`, z. B. `fix/env-example`
- `main` ist geschützt: Änderungen nur über Pull Requests

**Commits**
- Format: `<Ticket>: <was wurde gemacht>`, z. B. `E1.2: V1 Tabellen für Nutzende und Leistungen`
- Kleine Commits mit einer Sache pro Commit
- Git-Identität: Vor- und Nachname, HTW-E-Mail-Adresse

## Pull Requests

1. Früh als **Draft PR** öffnen, Ticket verknüpfen (`Closes #<nr>`)
2. Vor „Ready for Review“: `main` in den Branch holen (`git pull origin main`) und `./mvnw test` laufen lassen
3. Eine andere Person reviewt: „Request changes“ für Pflichtänderungen, optionale Hinweise als Kommentar
4. Mergen mit **Squash and merge** und sauberer Commit-Nachricht
5. Hat sich `main` inzwischen geändert: Branch aktualisieren, Tests erneut laufen lassen, dann mergen

## Datenbank-Migrationen

- Eine gemergte Migration wird **nie** geändert, Änderungen kommen als neue Datei (`V3__…`, `V4__…`)
- Vor dem Anlegen einer neuen Migration im Team ansagen, wer welche Nummer nimmt
- Details: [[Datenbank und HTW-Server]]

## Repository-Regeln

Gilt für `projekt-backend` und `projekt-frontend` (Settings → Rules → Rulesets):

- [x] Kein direkter Push auf `main`, Änderungen nur per Pull Request
- [x] Mindestens **1 Approval** von einer anderen Person vor dem Merge
- [x] Neue Commits nach einem Approval erfordern ein neues Review
- [x] Alle Review-Kommentare müssen aufgelöst sein (Conversation resolution)
- [x] Kein Force-Push und kein Löschen von `main`
- [x] Erlaubte Merge-Methode: **Squash and merge**
- [x] Branches werden nach dem Merge automatisch gelöscht
- [x] Erfordert das Bestehen von Statusprüfungen
- [x] Voraussetzen dass Branches vor dem Merge auf dem neuesten Stand sind

## Termine

- Sprints dauern 3 Wochen, Review jeweils am Sprint-Ende (siehe [[Sprints]])
- Retro mit Konfliktmanagement, Termin pro Team