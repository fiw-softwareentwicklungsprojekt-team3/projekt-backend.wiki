# Demo – Studyplanner (3–5 Minuten)

## Demo-Zugänge

| Rolle | E-Mail | Passwort | Wofür in der Demo? |
|---|---|---|---|
| **Studierende (im Studium)** | `demo.studierende@student.htw-berlin.de` | `DemoStudierende2026!` | Hauptteil: Leistungen, Fortschritt, gesperrte Module, Plan mit Überlast & Verstoß |
| **Erstsemester** | `demo.ersti@student.htw-berlin.de` | `DemoErsti2026!` | Kurzer Blick auf leeren Studienstart (`WS 2026`) |
| **Professor:in** | `demo.prof@htw-berlin.de` | `DemoProf2026!` | Kohorten-Dashboard (`2021–2025`) |

> **Voraussetzung:** App läuft über `docker compose up -d --build` mit aktivem Profil `demo` und `generator` (`SPRING_PROFILES_ACTIVE=generator,einladungscode,demo`).  
> **App-URL:** http://localhost:4200

---

## Demo-Story (Schritt für Schritt, ca. 3–5 Minuten)

### 1. Einstieg: Erstsemester (ca. 30 Sek.)
1. App unter http://localhost:4200 öffnen.
2. Anmelden als **Erstsemester** (`demo.ersti@student.htw-berlin.de` / `DemoErsti2026!`).
3. Kurz zeigen: Startsemester `WS 2026`, noch keine Leistungen und noch kein Plan – idealer Einstieg zu Studienbeginn.
4. Abmelden.

### 2. Hauptteil: Studierende mitten im Studium (ca. 2–3 Min.)
1. Anmelden als **Studierende** (`demo.studierende@student.htw-berlin.de` / `DemoStudierende2026!`).
2. **Fortschritt & Leistungen zeigen:**
   - Bereits bestandene Module (FS 1–4, 84 LP) und aktuell belegtes Modul (`B34` Softwareentwicklungsprojekt).
   - Nicht bestandenes Modul zeigen: `B22` (Mathematik 2) mit Status `NICHT_BESTANDEN` und `2` Versuchen.
   - Offene, noch nicht eingeplante Module zeigen (`B63`, `B64`, `B65`).
3. **Modulkatalog & gesperrte Module zeigen:**
   - Modul `B56` (Projekte in der Wirtschaft) oder `B66` (Bachelorarbeit) öffnen → ist **gesperrt** mit Begründung (z. B. fehlendes bestandenes `B34` bzw. fehlende LP).
4. **Studienplan bis zum Abschluss zeigen:**
   - Im aktuellen Semester `WS 2026` liegt eine **Überlast-Warnung** vor (42 LP > 30 LP-Limit).
   - Bei `B56` in `WS 2026` wird ein **Voraussetzungs-Verstoß** angezeigt (weil `B34` im selben Semester statt vorher liegt).
   - Ausblick auf `SS 2027` und `WS 2027` bis zur Bachelorarbeit (`B66`).
5. Abmelden.

### 3. Abschluss: Professor:innen-Sicht (ca. 1 Min.)
1. Anmelden als **Professor:in** (`demo.prof@htw-berlin.de` / `DemoProf2026!`).
2. **Dashboard zeigen:** Übersicht über die generierten Kohorten (`2021–2025`) mit realistischen Studierendenzahlen und Fortschritts-/Modulstatistiken.

---

## Demo zurücksetzen (falls Besucher:innen Daten verändert haben)

Im Ordner `projekt-backend` ausführen:

```bash
docker compose down -v && docker compose up -d --build
```

Danach sind alle Änderungen verworfen und die drei Demo-Konten sowie alle Kohorten wieder im Ausgangszustand.

---

## Notfallplan (falls Live-Demo ausfällt)
1. **Plan A – Schneller Neustart:** `docker compose down -v && docker compose up -d --build` (dauert ca. 30–60 Sek.).
2. **Plan B – Einzelnen Container prüfen:** `docker compose logs backend` / `docker compose logs frontend`.
3. **Plan C – Offline-Backup:** Screenshots / Demo-Video aus dem Backup-Ordner des Teams zeigen *(hier Link/Pfad zu euren Screenshots oder dem Video ergänzen)*.