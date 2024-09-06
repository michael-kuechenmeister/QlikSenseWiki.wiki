Willkommen zu unserer Anleitung zum Datenimport mit SQL in QlikSense! 
Um mit QlikSense arbeiten zu können, müssen Sie zunächst Ihre Daten in das System importieren. Diese Anleitung zeigt Ihnen Schritt für Schritt, wie das mit einer SQL-Datenbank funktioniert.

## Voraussetzungen

Bevor Sie mit dem Datenimport beginnen, stellen Sie bitte sicher, dass Sie Folgendes haben:

- Zugriff auf QlikSense.
- Zugriff auf eine SQL-Datenbank (z.B. MySQL, PostgreSQL)
- Grundkenntnisse in der Navigation von QlikSense.

## Schritt-für-Schritt Anleitung

### Schritt 1: QlikSense öffnen und neue App erstellen

1. Melden Sie sich bei QlikSense an.
2. Klicken Sie auf **"Neue App erstellen"**.
3. Geben Sie Ihrer App einen Namen.
4. Klicken Sie auf **"Erstellen"**.

![App erstellen](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/datenimport/Folie1.JPG)

### Schritt 2: Daten importieren
1. Öffnen Sie die neu erstellte App.
2. Wechseln Sie in den Dateimanager.
3. Klicken Sie auf **"Daten hinzufügen"**.

![Daten hinzufügen](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/datenimport/Folie2.JPG)

### Schritt 3: Auswahl der Datenquelle
1. Wählen Sie aus den vorgeschlagenen Verbindungen die passende aus. 

![Datenquelle auswählen](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/datenimport_sql/Folie23.JPG)

### Schritt 4: Verbindung zur SQL-Datenbank herstellen
1. Geben Sie Ihre Verbindungsdaten ein:
   - Servername: `my-database-server.com`
   - Port: `5432`
   - Benutzername: `meinBenutzername`
   - Passwort: `meinPasswort`
2. Klicken Sie auf "Erstellen", um die Verbindung zu erzeugen.

![Verbindungsdaten](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/datenimport_sql/Folie24.JPG)

### Schritt 5: Datenbank und Tabellen wählen
1. Wählen Sie Ihre Datenbank aus dem DropDown-Menü aus, wovon Sie Ihre Daten wünschen.
2. Wählen Sie ggf. einen Besitzer (Owner) der Tabellen, die Sie visualisieren möchten.
3. Wählen Sie Ihre Tabellen aus, wovon Sie die Daten wünschen.
4. Klicken Sie auf "Weiter" bzw. "Add data".
5. Klicken Sie auf "Daten laden".

![Wähle Datensätze](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/datenimport_sql/Folie25.JPG)
![Daten laden](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/datenimport/Folie5.JPG)

### Schritt 5: Daten visualisieren

1. Wechseln Sie in den **"Arbeitsblatt"**-Modus.
2. Erstellen Sie auf Ihrem Arbeitsblatt die ersten Diagramme und Visualisierungen basierend auf den importierten Daten.

![Daten visualisieren](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/datenimport/Folie6.JPG)

## Häufige Probleme und Lösungen

### Problem: Fehler bei der Verbindung

- **Lösung:** Überprüfe die eingegebenen Verbindungsdaten und prüfe, ob die Datenbank erreichbar ist.

### Problem: SQL-Syntaxfehler

- **Lösung:** Überprüfe die Abfrage auf Tippfehler oder falsche Tabellen-/Spaltennamen.

## Schlussbemerkung

Der Datenimport in QlikSense ist ein wichtiger erster Schritt, um Ihre Daten zu analysieren und wertvolle Erkenntnisse zu gewinnen. Wenn Sie den oben beschriebenen Schritten folgen, sollte der Prozess reibungslos verlaufen.

Viel Erfolg mit Ihren Datenanalysen in QlikSense!
