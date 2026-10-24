# Projekt lokal starten (Schnellstart-Anleitung)

## 1. Voraussetzungen

Folgende Werkzeuge müssen lokal installiert sein:

* **Docker & Docker Compose** (z. B. über Docker Desktop)
* **Java JDK 21** (für das Spring-Boot-Backend)
* **Node.js `v24.x`** & **npm `11.x`** (für das Angular-Frontend)
* **Git**

---

## 2. Schritt-für-Schritt-Start

Das System besteht aus drei Teilen, die idealerweise in **zwei getrennten Terminal-Fenstern** gestartet werden:

### Schritt 1: Datenbank starten (Docker)
Ins Backend-Verzeichnis wechseln, beim ersten Mal eine `.env`-Datei anlegen und die PostgreSQL-Datenbank im Hintergrund starten:

```bash
cd projekt-backend

# Nur beim allerersten Mal nötig:
cp .env.example .env

# Datenbank-Container im Hintergrund starten:
docker compose up -d
```

---

### Schritt 2: Backend starten (Spring Boot)
Im selben Terminal (`projekt-backend`) den Spring-Boot-Server über den mitgelieferten Maven-Wrapper starten:

```bash
# Linux / macOS:
./mvnw spring-boot:run

# Windows (PowerShell / CMD):
.\mvnw.cmd spring-boot:run
```
*Kurz warten, bis im Log `Started BackendApplication` erscheint. Das Backend läuft nun auf Port `8080`.*

---

### Schritt 3: Frontend starten (Angular)
Ein **zweites Terminal-Fenster** öffnen, in das Frontend-Verzeichnis wechseln, (falls noch nicht geschehen) die Pakete installieren und den Entwicklungsserver starten:

```bash
cd projekt-frontend

# Abhängigkeiten installieren (beim ersten Mal oder nach Änderungen an package.json):
npm ci

# Angular Dev-Server inkl. Proxy starten:
npm start
```
*Sobald `Application bundle generation complete` erscheint, ist die Anwendung einsatzbereit.*

## 4. Anwendung beenden

* **Frontend & Backend stoppen:** Im jeweiligen Terminal `Strg + C` drücken.
* **Datenbank-Container stoppen:**
  ```bash
  cd projekt-backend
  docker compose down
  ```