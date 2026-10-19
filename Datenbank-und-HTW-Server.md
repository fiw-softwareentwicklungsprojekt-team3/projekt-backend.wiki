# Datenbank und HTW-Server

Ausführliche Anleitung im Repo: **[docs/datenbank.md](https://github.com/fiw-softwareentwicklungsprojekt-team3/projekt-backend/blob/main/docs/datenbank.md)**

## Kurzfassung

- **PostgreSQL 12**, lokal per Docker Compose (gleiche Version wie der HTW-Server)
- **Flyway** legt beim Start der App alle Tabellen an und spielt neue Migrationen ein
- **Zugangsdaten** stehen in der `.env` (nie committen). Vorlage: `.env.example`
- **Tests** starten automatisch eine eigene, leere PostgreSQL per Testcontainers. Docker Desktop muss laufen

## Lokal

```bash
cp .env.example .env      # Passwort in .env setzen
docker compose up -d
./mvnw spring-boot:run
```

## HTW-Server

| | |
|---|---|
| Zugang | nur vor Ort oder mit **VPN** |
| Verwaltung | https://ocean.f4.htw-berlin.de/ |
| Host / Port | `psql.f4.htw-berlin.de` / `5432` |
| Datenbank | `studyplanner_team3` |
| Verantwortlich | Adna Musa |

- Die Zugangsdaten sind die persönlichen Moodle-Daten der verantwortlichen Person und werden **nicht geteilt**
- **Nur die verantwortliche Person** startet die App gegen den HTW-Server. Flyway führt dabei neue Migrationen aus
- Alle anderen entwickeln und testen lokal mit Docker

## Regeln für Migrationen

1. Eine gemergte Migration wird nie geändert
2. Jede Änderung ist eine neue Datei mit der nächsten Nummer, z. B. `V3__beschreibung.sql`
3. Vorher im Team absprechen, wer welche Nummer nimmt
4. Bei „checksum mismatch“ lokal: `docker compose down -v`, neu starten