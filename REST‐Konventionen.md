# REST-Konventionen

Diese Seite definiert die gemeinsamen Standards für unsere Client-Server-Kommunikation. Die generelle Architektur und Paketstruktur ist in der [Architektur-Dokumentation](https://github.com/fiw-softwareentwicklungsprojekt-team3/projekt-backend/wiki/Grob-Architektur) beschrieben.

## 1. Generelle Konventionen
* **Basis-Pfad:** Alle Endpunkte beginnen mit dem Präfix `/api`.
* **Naming (Ressourcen):** Ressourcen werden grundsätzlich im **Plural** auf Englisch geschrieben.*
* **Datenformat:** Der Austausch von Daten (Request und Response) erfolgt immer als `application/json`.
* **Einheitliches Fehlerformat:** Tritt ein Fehler auf, antwortet die API mit einer standardisierten JSON-Struktur (siehe unten).

## 2. HTTP-Methoden
Wir nutzen die folgenden Methoden für unsere Ressourcen:
* **GET:** [Team-Aufgabe: Hier kurze Erklärung eintragen, wofür GET genutzt wird und ob es Daten verändert]
* **POST:** [Team-Aufgabe: Hier eintragen, wofür POST genutzt wird]
* **PUT / PATCH:** [Team-Aufgabe: Hier eintragen, was der Unterschied zwischen PUT und PATCH ist]
* **DELETE:** [Team-Aufgabe: Hier eintragen, wofür DELETE genutzt wird]

## 3. HTTP Statuscodes
Unsere API antwortet zielgerichtet mit diesen Statuscodes:

**Erfolgreich:**
* **200 OK:** [Erklärung einfügen]
* **201 Created:** [Erklärung einfügen]

**Client-Fehler:**
* **400 Bad Request:** [Erklärung einfügen, z. B. bei Validierungsfehlern]
* **401 Unauthorized:** [Erklärung einfügen, z. B. fehlender Login]
* **403 Forbidden:** [Erklärung einfügen, z. B. falsche Rolle (Studierende vs. Prof)]
* **404 Not Found:** [Erklärung einfügen, z. B. gesuchte ID existiert nicht]
* **409 Conflict:** [Erklärung einfügen, z. B. Voraussetzung für Modul nicht erfüllt]

## 4. Einheitliches Fehlerformat (JSON)
Damit das Frontend Fehler automatisiert verarbeiten kann, sehen Fehler-Responses immer gleich aus. 
*[Team-Aufgabe: Dieses Beispiel überprüfen und die Felder ggf. anpassen]*
```json
{
  "timestamp": "2026-10-15T09:00:00Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Die eingegebene Note darf nicht negativ sein."
}
```

## 5. Praxis-Beispiel: Ressourcen anlegen und abrufen (Module)

Definition für die Kommunikation zwischen Frontend und Backend.

### 5.1 Ein Modul abrufen (GET)
**Request:**
Frontend sendet einen HTTP GET Request an den Endpunkt.

[Beispiel einfügen]

**Response (Erfolgsfall - 200 OK):**
Das Backend antwortet mit den Details des Moduls im JSON-Format.

[Beispiel einfügen]
