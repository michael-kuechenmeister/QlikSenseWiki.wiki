Willkommen in unserer Anleitung zur Datenaufbereitung in Qlik Sense! In diesem Tutorial erfahren Sie, wie Sie Ihre Daten für die Analyse vorbereiten, transformieren und transponieren können. Diese Schritte sind besonders wichtig, wenn Sie Daten aus verschiedenen Quellen zusammenführen oder inkonsistente Daten aus einer Excel-Datei bereinigen müssen.

# Voraussetzungen

Um die folgenden Schritte nachvollziehen zu können, sollten Sie bereits mit den grundlegenden Dateiformaten und den Konzepten von Dimensionen und Kennzahlen vertraut sein. Die Grundlagen dazu werden im Artikel [Geeignete Dateien und Daten](https://github.com/michael-kuechenmeister/QlikSenseWiki/wiki/Geeignete-Dateien-und-Daten) beschrieben. 
Eine vorhandene Excel-Datei, die Sie in Qlik Sense importieren möchten, dient als Ausgangspunkt für diese Anleitung.

# Datenaufbereitung

Bevor Sie Ihre Daten in Qlik Sense importieren, ist es wichtig, sicherzustellen, dass sie konsistent und bereinigt sind. Inkonsistente Daten können zu fehlerhaften Analysen führen. In den folgenden Schritten zeigen wir Ihnen, wie Sie typische Probleme in einer Excel-Datei identifizieren und beheben können.

## Überprüfen der Daten auf Inkonsistenzen

Öffnen Sie Ihre Excel-Datei und prüfen Sie die Daten auf Inkonsistenzen. Typische Probleme können fehlende Werte, doppelte Einträge oder uneinheitliche Formatierungen (z. B. unterschiedliche Datumsformate) sein.

```plaintext
| Jahr | Produktname | Umsatz   | Region  |
|------|-------------|----------|---------|
| 2022 | Produkt A   | 10000,50 | Nord    |
| 2022 | Produkt B   | 8500,00  | Süd     |
| 2023 | Produkt A   |          | Nord    |
| 2023 | Produkt B   | 9000,75  | Sued    |
```

In diesem Beispiel gibt es mehrere Inkonsistenzen:
- Ein fehlender Umsatzwert für das Jahr 2023.
- Unterschiedliche Schreibweisen für die Region "Süd".

## Bereinigung der Daten

Um solche Probleme zu beheben, sollten Sie die Daten vor dem Import in Qlik Sense bereinigen. Das kann bedeuten, fehlende Werte zu ergänzen, doppelte Einträge zu entfernen oder uneinheitliche Formatierungen zu vereinheitlichen.

```plaintext
| Jahr | Produktname | Umsatz   | Region |
|------|-------------|----------|--------|
| 2022 | Produkt A   | 10000,50 | Nord   |
| 2022 | Produkt B   | 8500,00  | Süd    |
| 2023 | Produkt A   | 9000,00  | Nord   |
| 2023 | Produkt B   | 9000,75  | Süd    |
```

Nachdem die Daten bereinigt wurden, sind sie konsistent und bereit für den Import in Qlik Sense.

# Daten transformieren

Die Transformation von Daten bedeutet, sie in ein Format zu bringen, das besser für die Analyse geeignet ist. Dies kann das Zusammenführen von Daten aus mehreren Tabellen, die Umbenennung von Spalten oder die Umwandlung von Daten in andere Formate beinhalten.

## Spalten umbenennen

In Qlik Sense können Sie Spalten während des Imports umbenennen, um sie besser verständlich zu machen. Dies ist besonders nützlich, wenn die ursprünglichen Spaltennamen nicht aussagekräftig sind.

```sql
LOAD 
    Jahr as Jahr,
    Produktname as Produkt,
    Umsatz as Gesamtumsatz,
    Region as Verkaufsregion
FROM [Pfad_zur_Datei.xlsx];
```

### Berechnete Felder erstellen

Ein weiteres Beispiel für die Transformation ist die Erstellung berechneter Felder, z. B. zur Berechnung des Umsatzes in Tausendern.

```sql
LOAD 
    Jahr,
    Produktname,
    Umsatz/1000 as Umsatz_in_Tausend,
    Region
FROM [Pfad_zur_Datei.xlsx];
```

# Daten transponieren

Manchmal liegen die Daten in einer Struktur vor, die nicht ideal für die Analyse ist, z. B. wenn Dimensionen und Kennzahlen in Zeilen statt in Spalten angeordnet sind. In solchen Fällen kann das Transponieren der Daten hilfreich sein.

## Daten in Excel transponieren

Bevor Sie die Daten in Qlik Sense importieren, können Sie sie direkt in Excel transponieren:

1. Markieren Sie die Daten, die transponiert werden sollen.
2. Kopieren Sie die markierten Daten.
3. Klicken Sie mit der rechten Maustaste auf die Zelle, in der die transponierten Daten eingefügt werden sollen.
4. Wählen Sie **Inhalte einfügen** > **Transponieren**.

## Daten in Qlik Sense transponieren

Falls Sie die Transponierung in Qlik Sense vornehmen möchten, können Sie dies mit Skripten tun:

```sql
LOAD * INLINE [
    Jahr, Produktname, Umsatz, Region
    2022, Produkt A, 10000, Nord
    2022, Produkt B, 8500, Süd
    2023, Produkt A, 9000, Nord
    2023, Produkt B, 9000, Süd
];

CROSSTABLE(Jahr, Umsatz, 2)
LOAD Produktname, Jahr, Umsatz FROM [Pfad_zur_Datei.xlsx];
```

# Schlussbemerkung

Das Aufbereiten, Transformieren und Transponieren von Daten ist ein essenzieller Schritt, um das volle Potenzial von Qlik Sense auszuschöpfen. Durch die sorgfältige Vorbereitung Ihrer Daten können Sie sicherstellen, dass Ihre Analysen präzise und aussagekräftig sind.