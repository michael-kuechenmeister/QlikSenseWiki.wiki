In dieser Anleitung erfahren Sie, wie Sie eine Alterspyramide in QlikSense aus einem Balkendiagramm erstellen können. Eine Alterspyramide ist nützlich, um beispielsweise die Altersstruktur einer Bevölkerung oder einer bestimmten Gruppe zu visualisieren und dabei die Verteilung nach Geschlecht zu vergleichen.

## Daten vorbereiten
Für dieses Tutorial verwenden wir die folgende Beispieltabelle:
Altersgruppe | Geschlecht | Anzahl 
------- | ---------- | -------- 
0-4 Jahre | Männlich | 500
0-4 Jahre | Weiblich | 480
5-9 Jahre | Männlich | 520
5-9 Jahre | Weiblich | 510

Diese Tabelle stellt die Anzahl der weiblichen und männlichen Personen in den Altersgruppen von 0-4 Jahren und 5-9 Jahren dar.

## Schritt-für-Schritt Anleitung

### Schritt 1: Balkendiagramm hinzufügen
1. Klicken Sie auf das Symbol für Diagramme in der linken Seitenleiste.
2. Suchen Sie "Balkediagramm" in der Seitenleiste
3. Ziehen Sie das Balkendiagramm-Symbol aus der Seitenleiste auf das Arbeitsblatt.
![Balkendiagram](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/alterspyramide/Folie34.JPG?raw=true)

### Schritt 2: Datenfelder zuweisen
1. Dimension hinzufügen:
   - Klicken Sie auf "Dimension hinzufügen" (y-Achse).
   - Wählen Sie das Feld aus, das Sie als Dimension verwenden möchten. In unserem Beispiel ist es das Feld `Altersgruppe`, um die Altersverteilung auf der Y-Achse darzustellen.
![Dimension](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/alterspyramide/Folie44.JPG?raw=true)

2. Erste Kennzahl hinzufügen:
   - Wechseln Sie an der rechten Bearbeitungsseitenleiste für das Balkendiagramm in den Reiter `Daten` und fügen Sie eine neue Formel als Kennzahl hinzu. Klicken Sie hierzu auf das `fx`-Symbol.
![Funktion](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/alterspyramide/Folie45.JPG?raw=true)
   - Tragen Sie im Formeleditor nun die Formel ein, welche den ersten Teil der Alterspyramide berechnet und klicken Sie anschließend auf `Übernehmen`. In unserem Beispiel ist das die Summe aus der Spalte "Anzahl", wobei nur die Zeilen berücksichtigt werden, bei denen das Geschlecht "Männlich" eingetragen ist. Die entsprechende Formel dazu sieht demnach folgendermaßen aus:
```sql
-sum(if(Geschlecht = 'Männlich', Anzahl))
```
![Funktionseditor](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/alterspyramide/Folie46.JPG?raw=true)
Das negative Vorzeichen bei dieser Formel bewirkt, dass die Balken für die Männer in der Pyramide nach links zeigen. Ein positives bzw. kein Vorzeichen bewirkt, dass die Balken rechts stehen würden. 

3. Zweite Kennzahl hinzufügen:
   - Wechseln Sie wieder an der rechten Bearbeitungsseitenleiste für das Balkendiagramm in den Reiter `Daten` und fügen Sie eine weitere neue Formel als Kennzahl hinzu. Klicken Sie hierzu wieder auf das `fx`-Symbol.
![Funktion](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/alterspyramide/Folie45.JPG?raw=true)
   - Tragen Sie im Formeleditor nun die Formel ein, welche den zweiten Teil der Alterspyramide berechnet und klicken Sie anschließend auf `Übernehmen`. In unserem Beispiel ist das die Summe aus der Spalte "Anzahl", wobei nur die Zeilen berücksichtigt werden, bei denen das Geschlecht "Weiblich" eingetragen ist. Die entsprechende Formel dazu sieht demnach folgendermaßen aus:
```sql
sum(if(Geschlecht = 'Weiblich', Anzahl))
```
![Funktionseditor](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/alterspyramide/Folie47.JPG?raw=true)

4. Bezeichnung der Kennzahlen ändern:
   - Wechseln Sie wieder an der rechten Bearbeitungsseitenleiste für das Balkendiagramm in den Reiter `Daten` und ändern Sie die Bezeichnung für die Kennzahlen jeweils auf 'männlich' und 'weiblich'
![Kennzahlbezeichnung](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/alterspyramide/Folie48.JPG?raw=true)

### Schritt 3: Diagramm anpassen
- Wechseln Sie an der rechten Bearbeitungsseitenleiste für das Balkendiagramm in den Reiter `Darstellung` und öffnen Sie das Menü `Präsentation`. Achten Sie darauf, dass das Balkendiagramm `Gruppiert` dargestellt wird.
- Sie können außerdem anpassen, ob ihre Alterspyramide vertikal oder horizontal dargestellt werden soll. In der Regel wird eine Alterspyramide immer horizontal dargestellt.
![Darstellung](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/alterspyramide/Folie50.JPG?raw=true)

## Schlussbemerkung

Dieses Tutorial dient Ihnen als Anleitung, um aus einem Balkendiagramm eine Alterspyramide zu erzeugen. Eine Alterspyramide kann beispielsweise nützlich sein, um die Altersstruktur einer Bevölkerung oder einer bestimmten Gruppe zu visualisieren und dabei die Verteilung nach Geschlecht zu vergleichen.

Viel Erfolg bei der Arbeit mit Ihrer Alterspyramide!