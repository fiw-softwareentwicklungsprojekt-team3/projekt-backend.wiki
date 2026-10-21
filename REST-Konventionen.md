# REST-Konventionen

Diese Seite definiert die gemeinsamen Standards für unsere Client-Server-Kommunikation. Die generelle Architektur und Paketstruktur ist in der [Architektur-Dokumentation](https://github.com/fiw-softwareentwicklungsprojekt-team3/projekt-backend/wiki/Grob-Architektur) beschrieben.

## 1. Generelle Konventionen
* **Basis-Pfad:** Alle Endpunkte beginnen mit dem Präfix `/api`.
* **Naming (Ressourcen):** Ressourcen werden grundsätzlich im **Plural** auf Englisch geschrieben.
* **Datenformat:** Der Austausch von Daten (Request und Response) erfolgt immer als `application/json`.
* **Einheitliches Fehlerformat:** Tritt ein Fehler auf, antwortet die API mit einer standardisierten JSON-Struktur (siehe unten).

## 2. HTTP-Methoden
Wir nutzen die folgenden Methoden für unsere Ressourcen:
* **GET:** Wird genutzt, um Ressourcen vom Server abzurufen. Es ist eine "sichere" Methode, da sie keine Daten auf dem Server verändert.
* **POST:** Wird genutzt, um eine neue Ressource auf dem Server zu erstellen (z. B. einen neuen Studierenden anlegen).
* **PUT / PATCH:** PUT ersetzt eine komplette Ressource mit neuen Daten. PATCH aktualisiert nur Teile einer bestehenden Ressource (partielles Update).
* **DELETE:** Wird genutzt, um eine bestehende Ressource vom Server zu löschen.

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
  "path": "/api/modules/42/grades"
}
```
<h4 dir="ltr">Legende</h4>

| Feld | Typ | Pflicht | Beschreibung | Beispiel |
|---|---|---|---|---|
| `timestamp` | String (ISO 8601, UTC) | ja | Zeitpunkt, an dem der Fehler aufgetreten ist | `"2026-10-15T09:00:00Z"` |
| `status` | Integer | ja | HTTP-Statuscode (identisch mit dem Status der Response) | `400` |
| `error` | String | ja | Standard-Bezeichnung des HTTP-Statuscodes | `"Bad Request"` |
| `message` | String | ja | Verständliche Fehlerbeschreibung auf Deutsch, kann direkt im Frontend angezeigt werden | `"Die eingegebene Note darf nicht negativ sein."` |
| `path` | String | ja | Pfad der Anfrage, die den Fehler ausgelöst hat (ohne Host) | `"/api/modules/42/grades"` |
| `errors` | Array | nein | Nur bei Validierungsfehlern: Liste mit `field` und `message` pro ungültigem Feld | siehe unten |

<h4 dir="ltr">Beispiel</h4>

```json
{
  "timestamp": "2026-10-15T09:00:00Z",
  "status": 404,
  "error": "Not Found",
  "message": "Modul mit der ID 42 wurde nicht gefunden.",
  "path": "/api/modules/42"
}
```


## 5. Praxis-Beispiel: Ressourcen anlegen und abrufen (Module)

Definition für die Kommunikation zwischen Frontend und Backend.

### 5.1 Ein Modul abrufen (GET)
**Request:**
Frontend sendet einen HTTP GET Request an den Endpunkt.

```http
GET /api/module/B12
Accept: application/json
```

**Response (Erfolgsfall - 200 OK):**
Das Backend antwortet mit den Details des Moduls im JSON-Format.

```json
{
  "code": "B12",
  "name": "Software Engineering",
  "ects": 5,
  "semester": 4
}
```

### 5.2 Ein Modul anlegen (POST)
**Request:**
Frontend sendet einen HTTP POST Request an den Endpunkt. Die Daten des neuen Moduls stehen als JSON im Body.

```http
POST /api/module
Content-Type: application/json

{
  "code": "B12",
  "name": "Software Engineering",
  "ects": 5,
  "semester": 4
}
```

**Response (Erfolgsfall - 201 Created):**
Das Backend speichert das Modul und antwortet mit dem angelegten Modul im JSON-Format. Im `Location`-Header steht die URL, unter der das Modul ab jetzt abrufbar ist.

```http
HTTP/1.1 201 Created
Location: /api/module/B12
```

```json
{
  "code": "B12",
  "name": "Software Engineering",
  "ects": 5,
  "semester": 4
}
```

### 5.3 Fehlerfälle
**Response (404 Not Found):**
Das angefragte Modul existiert nicht (z. B. `GET /api/module/XYZ`).

**Response (400 Bad Request):**
Der Request-Body ist ungültig, z. B. fehlt ein Pflichtfeld oder `ects` ist keine Zahl.

**Response (409 Conflict):**
Beim Anlegen existiert schon ein Modul mit diesem `code`.

### 5.4 Eine:n Studierende:n abrufen (GET)
**Request:**
Frontend sendet einen HTTP GET Request an den Endpunkt, mit der ID der/des Studierenden in der URL.

```http
GET /api/studierende/42
Accept: application/json
```

**Response (Erfolgsfall - 200 OK):**
Das Backend antwortet mit den Stammdaten der/des Studierenden im JSON-Format.

```json
{
  "id": 42,
  "vorname": "Lena",
  "nachname": "Schmidt",
  "studiengang": "Informatik und Wirtschaft",
  "fachsemester": 3
}
```

### 5.5 Leistungen einer/eines Studierenden abrufen (GET)
**Request:**
Frontend sendet einen HTTP GET Request, um alle Modul-Leistungen dieser Person zu bekommen (z. B. für die Notenübersicht).

```http
GET /api/studierende/42/leistungen
Accept: application/json
```

**Response (Erfolgsfall - 200 OK):**
Das Backend antwortet mit einer Liste der Leistungen im JSON-Format. Pro Modul gibt es genau einen Eintrag.

```json
[
  {
    "modulCode": "B7",
    "note": 1.7,
    "status": "BESTANDEN",
    "anzahlVersuche": 1
  },
  {
    "modulCode": "B12",
    "note": 5.0,
    "status": "NICHT_BESTANDEN",
    "anzahlVersuche": 2
  }
]
```

**Hinweise:**
- Pro Studierende:r und Modul gibt es nur **einen** Eintrag. Bei einer Wiederholung wird dieser Eintrag aktualisiert (`anzahlVersuche` geht hoch, `note` und `status` werden überschrieben).
- Ein nicht bestandenes Modul hat `note: 5.0` (nicht `null`).

**Response (404 Not Found):**
Es gibt keine:n Studierende:n mit dieser ID.

