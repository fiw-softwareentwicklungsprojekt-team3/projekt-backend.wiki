# REST-Konventionen

Diese Seite definiert die gemeinsamen Standards für unsere Client-Server-Kommunikation. Die generelle Architektur und Paketstruktur ist in der [Architektur-Dokumentation](https://github.com/fiw-softwareentwicklungsprojekt-team3/projekt-backend/wiki/Grob-Architektur) beschrieben.

## 1. Generelle Konventionen
* **Basis-Pfad:** Alle Endpunkte beginnen mit dem Präfix `/api`.
* **Naming (Ressourcen):** Ressourcen werden grundsätzlich im **Plural** auf Englisch geschrieben.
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
* **200 OK:** Die Anfrage war erfolgreich, zum Beispiel beim Abrufen oder Ändern von Daten.
* **201 Created:** Eine neue Ressource wurde erfolgreich erstellt.

**Client-Fehler:**
* **400 Bad Request:** Die Anfrage enthält ungültige Daten, zum Beispiel eine negative Note.
* **401 Unauthorized:** Eine gültige Anmeldung fehlt oder ist ungültig.
* **403 Forbidden:** Die Person ist angemeldet, hat aber keine Berechtigung für die angeforderte Aktion.
* **404 Not Found:** Die angefragte Ressource wurde nicht gefunden.
* **409 Conflict:** Die Anfrage steht im Konflikt mit dem bestehenden Datenzustand oder einer fachlichen Regel, zum Beispiel einer nicht     
                    erfüllten Modulvoraussetzung.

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
