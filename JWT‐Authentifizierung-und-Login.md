# JWT-Authentifizierung

## Login

Der Login erfolgt über:

```http
POST /api/auth/login
Content-Type: application/json
```

Beispiel-Request:

```json
{
  "email": "user@example.com",
  "password": "password"
}
```

Bei erfolgreichem Login wird ein JWT zurückgegeben.

## Verwendung des Tokens

Das Token muss bei geschützten Endpunkten im Header mitgesendet werden:

```http
Authorization: Bearer <JWT_TOKEN>
```

## JWT-Konfiguration

Für den Betrieb werden folgende Umgebungsvariablen benötigt:

```env
JWT_SECRET=ein-langes-geheimes-secret-mit-mindestens-32-zeichen
JWT_EXPIRATION_SECONDS=3600
```

`JWT_SECRET` muss mindestens 32 Zeichen lang sein und darf nicht ins Repository eingecheckt werden.

`JWT_EXPIRATION_SECONDS` bestimmt die Gültigkeitsdauer des Tokens in Sekunden. Der Standardwert beträgt 3600 Sekunden, also eine Stunde.

## Testkonfiguration

Für automatisierte Tests werden die Werte in
`src/test/resources/application.properties` gesetzt:

```properties
jwt.secret=test-jwt-secret-for-ci-at-least-32-chars
jwt.expiration-seconds=3600
```

## Öffentliche Endpunkte

Ohne Token erreichbar sind:

- `POST /api/auth/register`
- `POST /api/auth/login`
- Swagger/OpenAPI-Endpunkte

Andere Endpunkte benötigen ein gültiges JWT.

## Fehler

Bei fehlenden oder ungültigen Zugangsdaten beziehungsweise Tokens antwortet das Backend mit:

```http
401 Unauthorized
```

## Swagger

In Swagger UI kann das JWT über **Authorize** eingetragen werden. Verwende dabei:

```text
Bearer <JWT_TOKEN>
```