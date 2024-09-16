Die Concat-Funktion in QlikSense wird verwendet, um mehrere Werte aus einem Datensatz in einem einzelnen String zusammenzuführen. Diese Funktion kann nützlich sein, wenn Sie beispielsweise alle Werte einer Spalte zu einer zusammenhängenden Liste kombinieren möchten. In dieser Anleitung zeigen wir Ihnen Schritt für Schritt, wie Sie die Concat-Funktion anwenden.

## Was ist die Concat-Funktion?
Die Concat-Funktion kombiniert Werte aus mehreren Zeilen einer Tabelle zu einem einzelnen Textstring. Sie kann mit einem Trennzeichen (z. B. einem Komma oder Semikolon) verwendet werden, um die Werte zu trennen.

```sql
Concat(feldname, [trennzeichen], [sortierung])
```
- feldname: Das Feld, dessen Werte Sie zusammenführen möchten.
- trennzeichen (optional): Ein Zeichen, das zwischen den Werten eingefügt wird (z. B. , oder ;).
- sortierung (optional): Ein numerischer Ausdruck, um die Reihenfolge der Werte zu bestimmen.

Angenommen Sie haben eine Tabelle mit den folgenden Werten:
ID | Produkt
-------- | --------
1 | Apfel
2 | Banane
3 | Orange 

Möchten Sie nun alle Produkte in einem String zusammenführen, können Sie die Concat-Funktion dafür verwenden:
```sql
Concat(Produkt, ', ', ID)
```
Das resultierende Ergebnis ist dann:
```plaintext
Apfel, Banane, Orange
```
Aus dem Feld mit dem Namen `Produkt` werden alle Strings entnommen und mittels dem Trennzeichen `,` getrennt. Außerdem werden die einzelnen Strings anhand des Feldes `ID` sortiert.

## Schritt-für-Schritt Anleitung

## Schritt 1: Daten laden
1. Öffnen Sie QlikSense und erstellen Sie eine neue App oder öffnen Sie eine bestehende App.
2. Gehen Sie zum Daten-Manager und laden Sie eine Tabelle [Datenimport mit Datenmanager](Datenimport mit Datenmanager). In diesem Beispiel nehmen wir eine Tabelle names TeamData mit den folgenden spalten an:
- SalesGroup (z. B. North, South, etc.)
- Team (z. B. Alpha, Beta, etc.)
- Date (z.B. 01/05/2013)
- Amount (z.B. 20000)

3. Sie können diese Daten auch manuell über die Funktion `Inline Load` über den Dateneditor hinzufügen:
```sql
TeamData:

LOAD * inline [
SalesGroup|Team|Date|Amount
East|Gamma|01/05/2013|20000
East|Gamma|02/05/2013|20000
West|Zeta|01/06/2013|19000
East|Alpha|01/07/2013|25000
East|Delta|01/08/2013|14000
West|Epsilon|01/09/2013|17000
West|Eta|01/10/2013|14000
East|Beta|01/11/2013|20000
West|Theta|01/12/2013|23000
] (delimiter is '|');
```

3.1. Wechseln Sie hierzu zum Dateieditor

![Dateneditor](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/concat/Folie26.JPG?raw=true)

3.2. Erstellen Sie einen neuen Abschnitt

3.3. Geben Sie ihrem Abschnitt einen Namen

3.4. Geben Sie nun in das Textfeld ihre Tabellendaten an. 

3.5. Laden Sie die Daten

![Dateneditor](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/concat/Folie27.JPG?raw=true)

3.6. Wechseln Sie in den Dateimanager

3.7. In der Tabellenansicht sehen Sie nun Ihre geladenen Datensätze

![Dateneditor](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/concat/Folie28.JPG?raw=true)

## Schritt 2: Concat-Funktion im Skript anwenden
1. Gehen Sie zum Dateneditor
2. Bearbeiten Sie ihr Skript.
3. Laden Sie die Daten mit der `Concat`-Funktion:
```sql
concat:
Load SalesGroup,
     Concat(Team) as Concat_Team
Resident TeamData
Group By SalesGroup;
```
Dieses Skript kombiniert alle Teams, die der gleichen SalesGroup angehören, in einer neuen Spalte namens Concat_Team.

4. Klicken Sie auf `Daten laden`, um das Skript auszuführen.

![Dateneditor](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/concat/Folie29.JPG?raw=true)

## Schritt 3: Ergebnis überprüfen
Gehen Sie zurück zum Datenmanager und prüfen Sie die neu erstellte Tabelle. Sie sollten nun eine Tabelle auffinden, in der die Spalte `Concat_Team` alle Teams in einer SalesGroup kombiniert:

SalesGroup | Concat_Team
-------- | --------
North | Team A, Team B
South | Team C, Team D, Team E

![Dateneditor](https://github.com/michael-kuechenmeister/QlikSenseWiki/blob/main/Screenshots/concat/Folie30.JPG?raw=true)