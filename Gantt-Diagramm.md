In dieser Anleitung erfahren Sie, wie Sie aus einem Balkendiagramm in QlikSense ein Gantt-Diagramm erstellen können. Dies kann nützlich sein, um Projektpläne oder Zeitpläne zu visualisieren.

## Voraussetzungen
Bevor Sie beginnen, stellen Sie sicher, dass Sie folgende Daten besitzten:
- Projektnamen: Die Bezeichnung für jedes Projekt oder jede Aufgabe.
- Startdatum: Das Datum, an dem das Projekt oder die Aufgabe beginnt.
- Enddatum oder Dauer: Das Datum, an dem das Projekt endet, oder die Dauer in Tagen.

## Daten vorbereiten
Bevor Sie ein Gantt-Diagramm erstellen, müssen Ihre Daten die entsprechenden Felder enthalten:
- Projekt/Task: Die verschiedenen Aufgaben oder Projekte
- Startdatum: Das Startdatum für jede Aufgabe
- Dauer oder Enddatum: Entweder das Enddatum oder die Dauer der Aufgabe, Falls Sie das Enddatum wissen, können Sie die Dauer berechnen, indem Sie das Startdatum vom Enddatum abziehen.

Für dieses Tutorial nutzen wir folgende Beispieltabelle:
Projekt | Startdatum | Enddatum | Dauer
------- | ---------- | -------- | ------
Projekt A | 01.01.2024 | 10.01.2024 | 9
Projekt B | 05.01.2024 | 15.01.2024 | 10
Projekt C | 08.01.2024 | 12.01.2024 | 4
Projekt D | 15.01.2024 | 29.01.2024 | 14

## Schritt-für-Schritt Anleitung

### Schritt 1: Master Elemente hinzufügen

