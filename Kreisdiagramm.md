In dieser Anleitung erfahren Sie Schritt für Schritt, wie Sie ein Kreisdiagramm in QlikSense erstellen. Ein Kreisdiagramm ist ideal, um eine Verteilung oder Proportionen von Daten zu visualisieren.

## Voraussetzungen
Bevor Sie beginnen, stellen Sie sicher, dass:
- Sie in QlikSense angemeldet sind.
- Sie eine App erstellt und Daten geladen haben, die Sie für das Diagramm verwenden möchten.
- Ihre daten mindestens die folgenden zwei Elemente enthalten:
   - Kategorien: Dies sind die Dimensionen, die Sie vergleichen möchten (z.B. Produktkategorien, Abteilungen, Regionen)
   - Werte: Dies sind die Messwerte, die auf die Kategorien verteilt sind (z.B. Umsatz, Anzahl der Personen, Kosten)

## Daten vorbereiten
Für dieses Tutorial verwenden wir die folgende Beispieltabelle:
Produktkategorie| Umsatz
------- | ----------
Elektronik | 5000
Bekleidung | 3000
Möbel | 2000
Haushaltswaren | 1000

Diese Tabelle stellt den Umsatz der einzelnen Produktkategorien dar.

## Schritt-für-Schritt Anleitung

### Schritt 1: Erstellen eines neuen Arbeitsblatts
1. Gehen Sie in Ihrer App zur Registerkarte "Arbeitsblätter".
2. Klicken Sie auf "Neues Blatt erstellen" und geben Sie dem Arbeitsblatt einen Namen, z.B. "Mein neues Arbeitsblatt".
3. Öffnen Sie das neue Arbeitsblatt durch Doppelklick.
4. Klicken Sie auf "Arbeitsblatt erstellen", um Ihren neuen Arbeitsbereich zu erzeugen.

![Arbeitsblatt erstellen](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/kreisdiagramm/Folie11.JPG?raw=true)

![Arbeitsblatt erstellen](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/kreisdiagramm/Folie12.JPG?raw=true)

### Schritt 2: Kreisdiagramm hinzufügen
1. Klicken Sie auf das Symbol für Diagramme in der linken Seitenleiste.
2. Suchen Sie "Kreisdiagramm" in der Seitenleiste
3. Ziehen Sie das Kreisdiagramm-Symbol aus der Seitenleiste auf das Arbeitsblatt.

![Kreisdiagramm](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/kreisdiagramm/Folie51.JPG?raw=true)

### Schritt 3: Datenfelder zuweisen
1. Dimension hinzufügen:
   - Klicken Sie auf "Neue Dimension"
   - Wählen Sie das Feld aus, das Sie als Dimension verwenden möchten. In unserem Beispiel ist es das Feld `Produktkategorie`

![Dimension hinzufügen](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/kreisdiagramm/Folie52.JPG?raw=true)

2. **Kennzahl hinzufügen:**
   - Klicken Sie auf "Kennzahl hinzufügen".
   - Wählen Sie das Feld aus, das summiert und im Kreisdiagramm visualisiert werden soll. Die Summe des Werts wird proportional auf die Kategorien aufgeteilt. In unserem Beispiel ist es das Feld `Umsatz`. Verwenden Sie hierzu die vorgschlagene Aggregierung `Sum(Umsatz)`

![Kennzahl hinzufügen](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/kreisdiagramm/Folie53.JPG?raw=true)

### Schritt 4: Diagramm formatieren
1. Farben anpassen: Klicken Sie auf "Darstellung" in der rechten Seitenleiste und wechseln Sie in den Unterpunkt "Farben und Legende". Stellen Sie nun den Regler von "Automatisch" auf "Benutzerdefiniert" um. Hier können Sie nun dem Kreisdiagramm entweder eine Farbe, Farben nach Dimensionen, Farben nach Kennzahlen oder Farben nach Formeln zuweisen. 

![Farben anpassen](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/kreisdiagramm/Folie54.JPG?raw=true)

2. Darstellung anpassen: Klicken Sie auf "Darstellung" in der rechten Seitenleiste und wechseln Sie in den Unterpunkt "Präsentation". Hier können Sie die Darstellung zwischen einem Kreis- oder einem Donutdiagramm ändern sowie die Darstellung der Wertebezeichnungen anpassen. Außerdem können Sie die Dimensionsbeschriftung (Überschrift des Diagramms) ein oder ausschalten.

![Darstellung anpassen](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/kreisdiagramm/Folie55.JPG?raw=true)

## Schlussbemerkung
Herzlichen Glückwunsch! Sie haben erfolgreich Ihr erstes Kreisdiagramm in QlikSense erstellt. Mit den in dieser Anleitung erlernten Grundlagen können Sie nun Kreisdiagramme erstellen und anpassen, um Ihre Daten visuell darzustellen und wertvolle Einblicke zu gewinnen.

Viel Erfolg bei der Arbeit in QlikSense!