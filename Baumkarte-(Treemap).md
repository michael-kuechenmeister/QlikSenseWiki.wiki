# Treemap (Baumkarte)

Eine Treemap visualisiert **hierarchische Daten** in **verschachtelten Rechtecken**:
- **Fläche** eines Rechtecks = **Kennzahl** (z. B. Umsatz)
- **Farbe** = zusätzliche Information (z. B. Marge per Ausdruck)

## Voraussetzungen

**Technisch**
- Qlik Sense (Hub) Zugriff, ein Arbeitsblatt zum Bearbeiten

**Datenanforderungen**
- Mindestens **1 Dimension** und **1 Kennzahl**
- **Genau 1 Kennzahl** ist zulässig; bis zu **15 Dimensionen** möglich  
  (Empfehlung: **2–3 Dimensionen** für Lesbarkeit)
- **Hierarchie:** Die **letzte** hinzugefügte Dimension bildet die **Rechtecke (Blätter)**; die zuvor liegenden Dimensionen gruppieren (Zweige)
- **Kennzahlwerte dürfen nicht negativ** sein (negative Flächen werden nicht dargestellt)

**Sortierung & Farben**
- Standard-Sortierung: **nach Größe (Kennzahl)**
- Standard-Färbung: **nach Dimension**
- Alternativ: **Färbung nach Ausdruck** (z. B. Ampel-Logik basierend auf Marge)

**Performance/Anzeige**
- Sehr viele Ausprägungen können zu **schraffierten Sammelbereichen** führen  
  → über **Auswahlen** oder **Dimensionsbegrenzungen (Top-N)** reduzieren
- Bei Färbung „nach Dimension“ ist die Legende auf eine begrenzte Anzahl unterscheidbarer Farben ausgelegt

---

## 2) Schritt-für-Schritt-Anleitung

**Zielbeispiel:**  
Dimensionen = `Region → Kategorie → Produkt`  
Kennzahl = `Sum(Umsatz)`  
Farbe nach Ausdruck = `Avg(Marge)` (Ampel-Logik)

1. **Treemap einfügen**  
   - Blatt → **Bearbeiten** → **Objekt „Treemap“** aus dem Assets-Panel aufs Blatt ziehen

2. **Oberste Dimension hinzufügen**  
   - **Dimension hinzufügen** → `Region` (oberste Hierarchieebene)

3. **Kennzahl definieren (Fläche)**  
   - **Kennzahl hinzufügen** → `Sum(Umsatz)`  
     > Die Kennzahl bestimmt die **Fläche** jeder Kachel

4. **Weitere Dimensionen in Hierarchie-Reihenfolge**  
   - `Kategorie` hinzufügen  
   - `Produkt` hinzufügen  
     > **Die letzte Dimension** (`Produkt`) bildet die **einzelnen Rechtecke (Blätter)**

5. **Farblogik einstellen (optional, empfohlen)**  
   - Eigenschaften → **Darstellung → Farben & Legende**  
   - **Benutzerdefiniert** aktivieren → **Nach Ausdruck**  
   - Beispiel (Ampel nach Marge):
     ```qlik
     If( Avg([Marge]) >= 0.20, RGB(0,140,0),
         If( Avg([Marge]) >= 0.10, RGB(230,180,0), RGB(180,0,0) ) )
     ```
     > Grün = ≥20 % Marge, Gelb = 10–19.9 %, Rot = <10 %

6. **Beschriftung & Styling (optional)**  
   - Eigenschaften → **Darstellung → Präsentation/Styling**  
   - Titel/Untertitel, Header-Hintergrund (bei ≥2 Dimensionen), Rahmen, Schatten, Eckradius, Wertelabels

7. **Interaktiv nutzen & prüfen**  
   - **Drill-down**: Klick auf Gruppen → nächster Level  
   - Prüfe, dass **keine negativen Werte** in der Kennzahl enthalten sind

---

## 3) Best Practices

- **2–3 Dimensionen** reichen meist – zu viele Ebenen mindern Lesbarkeit
- Bei stark streuenden Größenordnungen: **Top-N**, **Filter** oder alternative Visualisierung erwägen
- **Farbe nach Ausdruck** nutzen, um Leistungsunterschiede (z. B. Marge) sofort sichtbar zu machen
- **Dimensionsbegrenzungen** (Top-N nach Umsatz) helfen gegen schraffierte Sammelbereiche

---

## 4) Beispieldatensatz (CSV & Lade-Snippet)

> Felder: `Region`, `Kategorie`, `Produkt`, `Umsatz`, `Marge`  
> *Marge als Dezimalzahl (0.18 = 18 %)*

**CSV (zum Drag-&-Drop oder als Datei laden)**
```csv
Region,Kategorie,Produkt,Umsatz,Marge
EMEA,Elektronik,Laptop A,120000,0.18
EMEA,Elektronik,Tablet B,80000,0.15
EMEA,Elektronik,Smartphone C,150000,0.22
EMEA,Haushaltswaren,Staubsauger D,60000,0.12
EMEA,Haushaltswaren,Wasserkocher E,30000,0.10
EMEA,Lebensmittel,Snacks F,40000,0.25
EMEA,Lebensmittel,Getränk G,55000,0.20
AMER,Elektronik,Laptop H,110000,0.17
AMER,Elektronik,Tablet I,70000,0.14
AMER,Elektronik,Smartphone J,130000,0.21
AMER,Haushaltswaren,Staubsauger K,50000,0.11
AMER,Haushaltswaren,Wasserkocher L,32000,0.09
AMER,Lebensmittel,Snacks M,38000,0.24
AMER,Lebensmittel,Getränk N,62000,0.19
APAC,Elektronik,Laptop O,90000,0.16
APAC,Elektronik,Tablet P,65000,0.13
APAC,Elektronik,Smartphone Q,140000,0.23
APAC,Haushaltswaren,Staubsauger R,45000,0.10
APAC,Haushaltswaren,Wasserkocher S,28000,0.08
APAC,Lebensmittel,Snacks T,36000,0.21
APAC,Lebensmittel,Getränk U,58000,0.18
