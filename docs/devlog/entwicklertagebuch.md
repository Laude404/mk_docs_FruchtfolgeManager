# Entwicklertagebuch

## 29-12-2026 – Version 0.1.4: Regeln, Erntedauer und Humus

Verbesserungen aus meinem eigenen Test, bevor andere die App bekommen.

- **Mehrere Kulturen pro Saison** mit neuen Regeln: volle Anbaupause nur nach Hauptkulturen, Starkzehrer frühestens nach 3 Jahren wieder, Kulturen über den Winter in beiden Jahren sichtbar
- **Erntedauer** je Pflanze, für jedes Beet einstellbar
- **Tab Regeln** mit Begründung und Quelle, ein rotes Ausrufezeichen in der Tabelle führt dorthin
- **Tab Auswertung** mit Humus-Bilanz und Kompost-Vorschlag, siehe [Humus und Kompost](../dokumentation/auswertung.md)
- Neue Pflanzen: Pflücksalat und Sommerporree

## 27-12-2026 – Funktionen für die Testversion fertig

Seit dem letzten Eintrag wurde die App neu aufgebaut. Die früheren Bereiche „Fruchtfolge Verteilung“, „Beetplanung“ und „Zyklustabelle“ gibt es nicht mehr, ihre Aufgaben übernehmen Fruchtfolgetabelle und Saisonplanung.

- **Fruchtfolgetabelle:** Vorschläge und Hinweise direkt in der Tabelle, drei Aufbauarten, versetzt anlegen, mehrere Tabellenblätter
- **Mehrere Kulturen pro Saison** mit Monaten und Anbaupausen
- **Mischfrucht Vorschläge** mit Angabe, wie gut eine Kombination belegt ist
- **Saisonplanung** mit Mengen je Beet und Ausgabe als PDF
- **Arbeitskalender** mit eigenen Aufgaben und Export für andere Kalender
- **Projekte** speichern und öffnen
- Neue Gestaltung, hell und dunkel

Nächster Schritt ist die Testversion, siehe [Ausblick](ausblick.md).

## 31-05-2025 – Fruchtfolgeplanung ausgebaut: Pflanzenliste, Tabellenstruktur & Regelwerk-Vorbereitung

### **Kurzbeschreibung**

Die Erstellung und Verwaltung von Fruchtfolgen wurde deutlich erweitert. Eine Tab-Ansicht  sorgt  für eine klarere Übersicht, vereinfacht die Bedienung und schafft die Grundlage für individuelle Planung nach Zehrertypen und Pflanzenfamilien.

---

### **Details zur Umsetzung**

- **Neuer Fruchtfolge-Bereich mit Tab-Ansicht**  
  → Pflanzenliste, Fruchtfolgetabelle, Zehrerzyklus-Erstellung und Familienregelwerk sind jeweils über eigene Tabs zugänglich.

- **Pflanzenliste eingeführt**  
  → Tabellarische Übersicht über alle selbst hinzugefügten Pflanzen, inklusive Familienzuordnung, Zehrertyp und Verwendungsanzahl in bestehenden Fruchtfolgen.

- **Dialoggeführte Fruchtfolgetabellen-Erstellung**  
  → Neue Fruchtfolgen werden über einen Eingabedialog erstellt: inklusive Namensvergabe, Auswahl von Zehrerzyklus und Familienregelwerk.

- **Automatische Filterung bei Pflanzenauswahl**  
  → Dropdowns zeigen nur Pflanzen, die zu den definierten Regeln (Zehrer & Familie) passen.

- **Mehrere Fruchtfolgen parallel erstellbar und speicherbar**  
  → Gleichzeitiges Arbeiten an mehreren Tabellen möglich, alle Einträge werden synchronisiert.

- **Vorbereitete, aber noch leere Bereiche:**
  - Benutzerdefinierte **Zehrerzyklen**
  - Eigene **Pflanzenfamilienregelwerke**

---

### **Nutzen für die Nutzer*innen**

Diese Erweiterungen schaffen mehr Struktur und Planbarkeit beim Umgang mit vielfältigen Kulturwünschen. 

---

### **nächste Geplante Weiterentwicklungen**

- Freie Erstellung eigener Zehrerzyklen und Familienlogiken  



## 09-05-2025 – Neues UI-Styling: Farben, Struktur & visuelle Klarheit
### **Kurzbeschreibung**

Die Anwendung hat ein durchgängiges visuelles Design erhalten. Farben, Abstände und Komponenten sind nun klar definiert und verleihen der App ein modernes, ruhiges und strukturiertes Erscheinungsbild.
Details zur Umsetzung

- Einheitliches Farbschema  eingeführt.

- Optische Hierarchie zur besseren Orientierung: Sidebar, Hauptinhalte und interaktive Elemente (Buttons, Dropdowns) sind klar voneinander getrennt.

- Hintergrundfarben und Borders sorgen für visuelle Tiefenstruktur.

- Modular aufgebautes QSS-Styling ermöglicht zukünftige Anpassungen.

### Nutzen für die Nutzer*innen

Die neue Gestaltung verbessert Lesbarkeit, Orientierung und Bedienkomfort. Nutzer*innen können Informationen schneller erfassen und sich leichter in der App bewegen – besonders bei umfangreichen Planungen.
Geplante Weiterentwicklungen

- Hell/Dunkel-Modus
- Verbesserte Kontraste für Barrierefreiheit
- Visuelle Rückmeldungen für Eingaben und Validierungen (z. B. Fehlerhinweise bei falschen Eingaben)