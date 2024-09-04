In dieser Anleitung erfahren Sie, wie Sie mehrere Datensätze in QlikSense verknüpfen können. Das Verknüpfen von Datensätzen ermöglicht es Ihnen, umfassendere Analysen durchzuführen, indem Sie Daten aus verschiedenen Quellen zusammenführen. Dies ist besonders nützlich, wenn Sie Daten aus verschiedenen Abteilungen oder Systemen kombinieren möchten.

## Voraussetzungen

Bevor Sie mit dem Verknüpfen von Datensätzen beginnen, stellen Sie bitte sicher, dass Sie Folgendes haben:

- Zwei oder mehr Datensätze, die Sie verknüpfen möchten (z.B. Excel-Dateien, CSV-Dateien)
- Grundkenntnisse im Umgang mit QlikSense, einschließlich des Datenimports

## Schritt-für-Schritt Anleitung

### Schritt 1: Daten importieren

1. Melden Sie sich bei QlikSense an und öffnen Sie Ihre App.
2. Importieren Sie die ersten Datenquellen wie in der Anleitung zum [Datenimport](Datenimport) beschrieben.
3. Wiederholen Sie den Vorgang für alle weiteren Datensätze, die Sie verknüpfen möchten.

### Schritt 2: Datenmanager öffnen

1. Klicken Sie auf **"Datenmanager"** in der Navigationsleiste.
2. Hier sehen Sie eine Übersicht aller importierten Datensätze.

![Datenmanager öffnen](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/datens%C3%A4tze_verkn%C3%BCpfen/Folie7.JPG)

### Schritt 3: Datensätze verknüpfen

1. Ziehen Sie die Tabellenfelder, die Sie verknüpfen möchten, aufeinander. Es wird ein Indikator erscheinen, der Ihnen abgibt, wie gut die Tabellen miteinander verknüpfbar sind. Grün = gut, Rot = schlecht

![Datensätze verknüpfen](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/datens%C3%A4tze_verkn%C3%BCpfen/Folie8.JPG)

### Schritt 4: Verknüpfung überprüfen und anpassen

1. Überprüfen Sie die Verknüpfungen, die QlikSense automatisch erstellt hat und stellen Sie sicher, dass die richtigen Felder verknüpft sind.
2. Passen Sie bei Bedarf die Verknüpfung an, indem Sie auf die erzeugte Verknüpfung klicken.
3. Klicken Sie auf **"Benutzerdefinierte Verknüpfung"**
4. Wählen Sie Ihre Felder aus beiden Tabellen, die Sie miteinander verknüpfen möchten.
5. Der Indikator zeigt Ihnen, wie gut die gewählten Felder miteinander verknüpfbar sind. Grün = gut, Rot = schlecht.
6. Geben Sie Ihrer Verknüpfung einen Namen
7. Führen Sie die Verknüpfung aus.

![Verknüpfung überprüfen](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/datens%C3%A4tze_verkn%C3%BCpfen/Folie9.JPG)
![Verknüpfung anpassen](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/datens%C3%A4tze_verkn%C3%BCpfen/Folie10.JPG)

### Schritt 5: Verknüpfte Daten analysieren

1. Wechseln Sie in den **"Arbeitsblatt"**-Modus.
2. Erstellen Sie Ihre Diagramme und Visualisierungen basierend auf den verknüpften Datensätzen.

![Verknüpfung überprüfen](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/datens%C3%A4tze_verkn%C3%BCpfen/Folie6.JPG)

## Tipps und Tricks

- **Datenbereinigung:** Stellen Sie sicher, dass die Felder, die Sie verknüpfen möchten, konsistent und frei von Tippfehlern sind.
- **Datentypen:** Überprüfen Sie, ob die Datentypen der zu verknüpfenden Felder übereinstimmen (z.B. beide Felder sollten vom Typ "Text" oder "Zahl" sein).
- **Schlüsselspalten:** Verwenden Sie eindeutige Schlüsselspalten für die Verknüpfung, um Dopplungen und Fehler zu vermeiden.

## Häufige Probleme und Lösungen

### Problem: Verknüpfte Daten erscheinen nicht korrekt

- **Lösung:** Überprüfen Sie, ob die richtigen Felder verknüpft sind und die Datentypen übereinstimmen.

### Problem: Zu viele oder zu wenige Verknüpfungen

- **Lösung:** Passen Sie die Verknüpfung an, indem Sie unnötige Verknüpfungen entfernen oder fehlende hinzufügen.

### Problem: Leistungseinbußen bei großen Datensätzen

- **Lösung:** Optimieren Sie Ihre Datensätze, indem Sie nur die benötigten Felder importieren und unnötige Daten entfernen.

## Schlussbemerkung

Das Verknüpfen von Datensätzen in QlikSense ermöglicht es Ihnen, umfangreiche und detaillierte Analysen durchzuführen. Indem Sie Daten aus verschiedenen Quellen zusammenführen, können Sie tiefere Einblicke gewinnen und fundierte Entscheidungen treffen.

Viel Erfolg bei der Arbeit mit Ihren verknüpften Daten in QlikSense!
