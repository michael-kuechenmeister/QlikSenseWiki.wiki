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
1. Klicken Sie an der linken Seitenleiste auf `Master-Elemente`.
2. Öffnen Sie im Menü den Reiter `Kennzahlen` und klicken Sie auf `Neu erstellen`.
![Master-Elemente](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/gantt-diagram/Folie31.JPG?raw=true)

3. Geben sie der ersten Kennzahl den Namen Start
4. Fügen Sie als Formel `min(Startdatum)` ein. Das Attribut `Startdatum` bezieht sich dabei auf die Tabellenspalte, in der das Datum für den Projektstart vermerkt ist.
5. Geben Sie der Kennzahl eine Farbe.
6. Klicken Sie auf `Erstellen`.
![Kennzahl-Start](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/gantt-diagram/Folie32.JPG?raw=true)

7. Wiederholen Sie die Schritte 2 - 6 mit der Kennzahl `Projektdauer`.
   - Vergeben Sie den Namen `Projektdauer` für diese Kennzahl.
   - Fügen Sie als Formel `sum(Dauer)` ein. Das Attribut `Dauer` bezieht sich dabei auf die Tabellenspalte, in der die Projektdauer als Zahl angegeben ist.
![Kennzahl-Dauer](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/gantt-diagram/Folie33.JPG?raw=true)

### Schritt 2: Balkendiagramm hinzufügen
1. Klicken Sie auf das Symbol für Diagramme in der linken Seitenleiste.
2. Suchen Sie "Balkediagramm" in der Seitenleiste
3. Ziehen Sie das Balkendiagramm-Symbol aus der Seitenleiste auf das Arbeitsblatt.
![Balkendiagram](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/gantt-diagram/Folie34.JPG?raw=true)

### Schritt 3: Datenfelder zuweisen
1. Dimension hinzufügen:
   - Klicken Sie auf "Dimension hinzufügen" (x-Achse).
   - Wählen Sie das Feld aus, das Sie als Dimension verwenden möchten. In unserem Beispiel ist es das Feld `Projekt`.
![Dimension](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/gantt-diagram/Folie35.JPG?raw=true)

2. Kennzahl hinzufügen:
   - Klicken Sie auf "Kennzahl hinzufügen" (y-Achse).
   - Wählen Sie das Feld aus, das Sie als Kennzahl verwenden möchten. In unseren Beispiel ist es das in Schritt 1 erzeugte Master-Feld `Start`.
![Kennzahl](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/gantt-diagram/Folie36.JPG?raw=true)

3. Weitere Kennzahl hinzufügen:
   - Klicken Sie auf "Daten" in der rechten Seitenleiste und suchen Sie den Reiter "Kennzahlen".
   - Fügen Sie eine weiteres Feld als Kennzahl hinzu, welches die Dauer des jeweiligen Projektes angibt. In unserem Beispiel ist es das Feld `Projektdauer`.
![Weitere Kennzahl](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/gantt-diagram/Folie37.JPG?raw=true)

### Schritt 4: Achsen und Formatierung anpassen
1. Formatierung der Kennzahl Start:
   - Deaktivieren Sie die Formatierung der Master-Kennzahl.
   - Wählen Sie als Zahlenformat `Datum`. Sie können außerdem im folgenden Drop-Down-Menü eine spezifischere Angabe über das Datumformat machen.
![Formattierung Start](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/gantt-diagram/Folie38.JPG?raw=true)

2. Formatierung des Balkendiagramms zu einem Gantt-Diagramm
   - Wechseln Sie in der rechten Seitenleiste in das Menü "Darstellung" und weiter in das Untermenü "Präsentation".
   - Ändern Sie die Darstellung der Balken in `Gestapelt` und `Horizontal`.
![Formatierung Balken](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/gantt-diagram/Folie39.JPG?raw=true)

3. Farben anpassen
   - Wechseln Sie in der rechten Seitenleiste in das Menü "Darstellung" und weiter in das Untermenü "Farben und Legende".
   - Legen Sie `Farben` von `Automatisch` auf `Benutzerdefiniert` fest.
   - Wählen Sie auf dem Drop-Down-Menü `Mehrfarbig` aus.
   - Wählen Sie unter dem Menüpunkt `Bibliotheksfarben verwenden` den Wert `Kennzahl` fest.
![Formatierung Balken](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/gantt-diagram/Folie40.JPG?raw=true)

4. X-Achse anpassen
   - Wechseln Sie in der rechten Seitenleiste in das Menü "Darstellung" und weiter in das Untermenü "X-Achse".
   - Ändern Sie den Punkt `Abschnitt` auf Benutzerdefiniert.
   - Wählen Sie im Drop-Down-Menü `Min./Max.` aus.
   - Geben Sie im Textfeld `Min` die Formel `=min(Startdatum)` an. Das Attribut Startdatum bezieht sich dabei auf die Spalte aus Ihrem Datensatz, worin sich das Startdatum der Projekte befindet.
   - Geben Sie im Textfeld `Max` die Formel `=max(Enddatum)` an. Das Attribut Enddatum bezieht sich dabei auf die Spalte aus Ihrem Datensatz, worin sich das Enddatum der Projekte befindet.
![X-Achse](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/gantt-diagram/Folie41.JPG?raw=true)

5. Sortierung anpassen
   - Wechseln Sie in der rechten Seitenleiste in das Menü "Sortieren" und achten Sie darauf, dass das Feld, wo ihre Bezeichnungen für das Projekt enthalten sind an erster Stelle stehen.
![Sortierung](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/gantt-diagram/Folie42.JPG?raw=true)

6. Wertebezeichnungen aktivieren
   - Wechseln Sie in der rechten Seitenleiste in das Menü "Darstellung" und schalten Sie die Wertebezeichnungen an.
![Wertebezeichnungen](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/gantt-diagram/Folie43.JPG?raw=true)

## Tipps und Tricks

1. **Kann ich das Enddatum statt der Dauer verwenden?**
Ja, Sie können das Enddatum verwenden. In diesem Fall müssen Sie die Dauer berechnen, indem Sie das Enddatum vom Startdatum abziehen.

2. **Wie kann ich die Balken in Bezug auf den Zeitverlauf anpassen?**
Stellen Sie sicher, dass das Startdatum und die Dauer korrekt als Messwerte definiert sind. Passen Sie bei Bedarf die Sortier- und Skalenoptionen der Achsen an.

3. **Wie kann ich Meilensteine darstellen?**
Meilensteine können als besondere Punkte oder einzelne Balken mit einer sehr kurzen Dauer dargestellt werden, beispielsweise durch eine farbliche Unterscheidung.

## Schlussbemerkung

Dieses Tutorial dient Ihnen als Anleitung, um aus einem Balkendiagramm ein Gantt-Diagramm zu erzeugen. Dies kann z.B. nützlich sein, um Projektpläne oder Zeitpläne zu visualisieren.

Viel Erfolg bei der Arbeit mit Ihren Gantt-Diagramm!