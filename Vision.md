# Vision

## Problem

Im LSF sehen Studierende nur ihre bisherigen Leistungen, aber keinen Überblick über fehlende Module.
Die Planung des Studiums passiert oft analog oder mit Werkzeugen, die nicht dafür gemacht sind.

## Idee

Eine Web-Anwendung, mit der Studierende ihren Studienverlauf planen und ihren Fortschritt sehen.
Grundlage ist die aktuelle StuPO Informatik und Wirtschaft.

## Nutzende

- **Studierende:** planen Module pro Semester, tragen Leistungen ein (belegt, bestanden mit Note, nicht bestanden) und sehen, was noch fehlt
- **Professor_innen:** sehen anonymisierte, zusammengefasste Statistiken pro Kohorte (z. B. mittlerer Fortschritt)

## Mindestanforderungen

- Registrierung und Login für Studierende und Professor_innen
- Studienplan aus den Modulen der StuPO für das aktuelle und die kommenden Semester
- Prüfung des Plans gegen die StuPO (z. B. notwendige Voraussetzungen)
- Fortschritt pro Modul erfassen
- Anonymisierte Statistiken pro Kohorte für Professor_innen

## Erweiterungen (Nice-to-have)

- Vorschlagsalgorithmus für einen „optimalen“ Plan (z. B. nach SWS pro Semester oder maximaler Studiendauer)
- Prognose für Studiendauer und Notendurchschnitt
- Zusätzliche Informationen, z. B. empfohlene Voraussetzungen oder mehrere StuPO-Versionen
- Frontend: Drag-and-Drop, einheitliches Design, Responsiveness

## Technik

Spring Boot (Backend), Angular (Frontend), PostgreSQL, OpenAPI/Swagger, GitHub